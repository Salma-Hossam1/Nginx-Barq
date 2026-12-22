# NGINX at BARQ — OSS, Plus, NIM, WAF, DoS and Gateway Fabric Lab

A hands-on lab record of building, testing and operating NGINX in an
air-gapped AWS environment: starting from NGINX Open Source, moving to
F5 NGINX Plus managed by NGINX Instance Manager (NIM), adding F5 App
Protect WAF and DoS, and finishing with NGINX Gateway Fabric on
Kubernetes.

This repository is the evidence, not a tutorial copied from product
documentation. Every phase document records what we actually did, the
commands we ran, and the output we observed — including the options we
studied and deliberately did not implement, and the faults we hit on
the way.

**Authors:** Abdelhameed Nael and Salma Hossam, BARQ Systems.

---

## Table of contents

- [What this lab proves](#what-this-lab-proves)
- [Lab architecture](#lab-architecture)
- [Repository layout](#repository-layout)
- [Phase documents](#phase-documents)
- [Configuration sets](#configuration-sets)
- [High availability](#high-availability)
- [How to reproduce](#how-to-reproduce)
- [Verification approach](#verification-approach)
- [NGINX Open Source vs NGINX Plus in this lab](#nginx-open-source-vs-nginx-plus-in-this-lab)
- [Security notes](#security-notes)
- [Known limitations and open items](#known-limitations-and-open-items)

---

## What this lab proves

Each item below was implemented and verified with real traffic or real
output in this lab, not just configured:

**NGINX Open Source**

- Air-gapped installation of official NGINX packages on isolated nodes,
  staged through a single bastion host
- HTTPS reverse proxy and static web server with TLS termination
- Load balancing across Node.js backends, algorithm comparison, upstream
  retry and failover
- Response caching and gzip compression, benchmarked individually and
  combined with `wrk`
- Rate limiting, connection limiting, structured logging and health checks
- High availability with Keepalived (VRRP) and AWS Elastic IP failover

**F5 NGINX Plus and NGINX Instance Manager**

- Air-gapped NGINX Plus installation and licensing on two instances
- Active health checks, `least_time`, slow start, and API-managed
  (dynamic) upstreams through the NGINX Plus API
- HTTP CONNECT forward proxy (Plus `ngx_http_tunnel_module`)
- Zone synchronization of runtime state between nodes: rate-limit zones,
  key-value blocklist, and dynamic TLS certificates served from a
  key-value store
- Configuration sharing with `nginx-sync`, then superseded by NIM as the
  single configuration writer
- NIM installed air-gapped, Agents connected over mutual TLS, usage
  reporting, staged configurations and config templates
- Metrics pipeline: F5 Prometheus module on each node, scraped by
  Prometheus and visualized in Grafana

**F5 App Protect WAF and DoS**

- App Protect WAF installed air-gapped, tested off and on with the same
  requests: SQL injection and XSS rejected with Support IDs, legitimate
  traffic unaffected
- Security Monitoring wired into NIM so blocked events are searchable in
  the Security Dashboard by Support ID
- Custom WAF policy (`nginx_lab_custom_policy`) built, compiled and
  published from NIM, with parameter exceptions to tune false positives
- App Protect DoS installed, learned a baseline, declared an attack
  under flood traffic, mitigated it, and self-healed after cool-down
- DoS Arbitrator deployed so both nodes share attack state as one pool

**NGINX Gateway Fabric (Kubernetes)**

- Gateway Fabric with F5 WAF on a cloud Kubernetes cluster
- WAF policy sourced from NIM (`WAFPolicy`), programmed and enforced
- Security events from the cluster visible in the NIM Security Dashboard
- Control-plane death test: data plane keeps serving with the last valid
  configuration
- Plus no-reload upstream updates when backend replicas scale
- Response caching at the gateway through snippets

---

## Lab architecture

The lab runs inside an AWS VPC. The NGINX nodes sit in private subnets
with no direct internet access; a single bastion host is the only door
for software, packages and operator access.

```text
                         ┌─────────────────────────────┐
        operator ───────▶│  Bastion host               │
                         │  package staging, wrk tests │
                         └──────────────┬──────────────┘
                                        │ SSH jump
              ┌─────────────────────────┼─────────────────────────┐
              ▼                         ▼                         ▼
   ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────────┐
   │ NGINX node 1     │     │ NGINX node 2     │     │ Backend / NIM host   │
   │ Plus + WAF + DoS │◀───▶│ Plus + WAF + DoS │     │ Node.js apps         │
   │ zone sync 12345  │     │ zone sync 12345  │     │ NIM + ClickHouse     │
   └────────┬─────────┘     └────────┬─────────┘     │ Prometheus / Grafana │
            │      Keepalived VIP    │               └──────────────────────┘
            └───────────┬────────────┘
                        ▼
                   client traffic (HTTPS 443)
```

Key design decisions:

- **NIM is the only configuration writer.** Once NIM managed the nodes,
  `nginx-sync` was retired for those nodes so two writers could never
  fight over the same files.
- **Two different syncs, two different jobs.** NIM publishes
  configuration *files*; zone sync replicates runtime *state* (rate-limit
  counters, key-value data) between the Plus nodes.
- **Air-gapped by design.** Packages, WAF/DoS bundles and signature
  updates are downloaded on the bastion and ferried in. Nothing on the
  nodes reaches the internet directly.
- **One writer per certificate.** The main HTTPS certificate is a
  NIM-managed file certificate; per-site certificates are dynamic,
  served from the synced key-value store through the Plus API.

A separate cloud Kubernetes cluster runs NGINX Gateway Fabric beside
the VM lab, pulling its WAF policy from the same NIM and reporting
security events back to it.

---

## Repository layout

```text
.
├── oss.md                  # Phase 1: NGINX Open Source lab
├── nim-plus.md             # Phase 2: NGINX Plus + Instance Manager
├── waf-dos.md              # Phase 3: App Protect WAF + DoS
├── ngf.md                  # NGINX Gateway Fabric cluster
├── oss-configs/            # Open Source configuration set
│   ├── nginx.conf
│   ├── mime.types
│   └── conf.d/             # logging, backend, cache, compress,
│                           # https, static, health, limits
├── plus-config/            # NGINX Plus configuration set
│   ├── nginx.conf
│   ├── stream.conf         # L4 / zone sync stream configuration
│   └── conf.d/             # parallel set, evolved for Plus, plus
│                           # Plus-only files: API + dashboard,
│                           # blocklist, cache purge, CONNECT proxy,
│                           # DoS monitoring, Prometheus, dynamic SSL
├── agent-conf/             # NGINX Agent configuration (per node)
│   └── nginx-agent.conf    # NIM connection, mTLS, instance group,
│                           # Plus API and metrics collection
├── high-availability/
│   ├── keepalived/         # primary.conf / backup.conf (VRRP)
│   ├── scripts/            # Elastic IP failover script
│   └── aws/                # IAM policy for the failover role
└── ssl/                    # lab CA and server certificate (public parts)
```

---

## Phase documents

Read them in order; each phase builds on the previous one.

### 1. [`oss.md`](oss.md) — NGINX Open Source demo lab

Air-gapped installation, SSL/TLS, static web server, load balancing and
failover, caching and compression benchmarks, traffic protection,
logging and monitoring, Keepalived high availability, and an honest
comparison against other free alternatives and against NGINX Plus
(including when upgrading is worth it).

### 2. [`nim-plus.md`](nim-plus.md) — NGINX Plus and NIM

Air-gapped Plus installation and licensing, advanced load balancing
(active health checks, `least_time`, slow start, API-managed upstreams,
request queue experiment), the HTTP CONNECT forward proxy, zone sync
and dynamic certificates, `nginx-sync`, then NIM: installation, Agents,
mTLS, usage reporting, staged configs, templates, publish behaviour,
and the Prometheus/Grafana metrics pipeline.

### 3. [`waf-dos.md`](waf-dos.md) — App Protect WAF and DoS

WAF installation and off/on attack testing, Security Monitoring in NIM,
the policy compiler and the custom policy. Then DoS: what it is,
installation, configuration, learning and attack testing, and the
Arbitrator deployment for multi-node coordination.

### 4. [`ngf.md`](ngf.md) — NGINX Gateway Fabric

The Kubernetes side: installation, WAF scope (per-Gateway vs global),
NIM-sourced `WAFPolicy`, security-event visibility in NIM, and the
control-plane death, no-reload scaling and gateway cache tests. Also
records what NIM is to Gateway Fabric — visibility, not management —
and the AI edges that were evaluated but not tested.

---

## Configuration sets

Two complete, working configuration sets are kept side by side so the
Open Source and Plus setups can be compared file by file.

**`oss-configs/` (Open Source)** — `00-logging`, `backend`, `cache`,
`compress`, `connection-limit`, `default`, `health`, `https`,
`rate-limit`, `static`.

**`plus-config/` (NGINX Plus)** — a parallel set, not a superset. The
core files share names with the Open Source set but their contents
evolved for the Plus lab (zone sync, API-managed upstreams, NIM-published
configuration), `mime.types` exists only in `oss-configs/`, and
`stream.conf` exists only here. On top of that, the Plus-only pieces:

| File | Purpose |
| --- | --- |
| `api_monitoring.conf` | NGINX Plus API and live activity dashboard |
| `blocklist.conf` | Key-value IP blocklist, synced between nodes |
| `cache-purge-map.conf` | Cache purge support (Plus) |
| `connect-proxy.conf` | HTTP CONNECT forward proxy (Plus, R36+) |
| `dos-monitoring.conf` | App Protect DoS monitoring endpoint |
| `prometheus-metrics.conf` | F5 Prometheus module `/metrics` endpoint |
| `ssl.conf` | Dynamic certificates from the key-value store |
| `stream.conf` | Stream (L4) configuration, incl. zone sync listener |

**`agent-conf/` (NGINX Agent)** — `nginx-agent.conf`, the per-node
Agent configuration that connects each Plus instance to NIM: server
address, mTLS certificates, instance group, and Plus API metrics
collection. Unlike the configuration sets above, this file is
node-specific and is not part of the NIM-published group
configuration; each node carries its own copy at
`/etc/nginx-agent/nginx-agent.conf`.

> These are lab configurations. Addresses, hostnames and certificate
> paths refer to the lab environment and must be adapted before any
> other use.

---

## High availability

Two mechanisms were implemented and tested:

- **Keepalived (VRRP)** — `high-availability/keepalived/primary.conf`
  and `backup.conf` float a virtual IP between the two NGINX nodes,
  with health-check driven failover and recovery.
- **AWS Elastic IP failover** — `high-availability/scripts/eip-failover.sh`
  moves the Elastic IP to the surviving node, using the least-privilege
  IAM policy in `high-availability/aws/iam-policy.json`.

The trade-offs between the two approaches are discussed in
[`oss.md`](oss.md#8-high-availability-with-keepalived-and-elastic-ip).

---

## How to reproduce

The phase documents are the runbooks; each step lists its input command
and the output we observed. The general shape is:

1. Provision a bastion host with internet access and two private NGINX
   nodes plus a backend host (Ubuntu 24.04 LTS in our lab).
2. Stage all packages on the bastion and copy them to the nodes; the
   nodes never reach the internet directly.
3. Apply the configuration set for the phase (`oss-configs/` for Open
   Source, `plus-config/` for Plus), adapting addresses and
   certificate paths.
4. Validate before every reload:

   ```bash
   sudo nginx -t && sudo systemctl reload nginx
   ```

5. Run the verification commands in each phase document and compare
   against the recorded output.

NGINX Plus, NIM, App Protect WAF/DoS and Gateway Fabric WAF require F5
subscriptions and entitlements; the Open Source phase needs none.

---

## Verification approach

- **Same request, feature off and on.** WAF tests, for example, run
  identical requests with the WAF disabled and enabled so the only
  variable is the feature itself.
- **Numbers, not adjectives.** Cache and compression are benchmarked
  with `wrk`; DoS results cite request and mitigation counts from the
  dashboard; load-balancing behaviour is shown from access logs.
- **Negative results are recorded.** Options studied and rejected
  (sticky sessions, DNS service discovery, the NIM-direct metrics
  route) are documented with the reason, so the decision does not need
  to be re-litigated.
- **Faults stay in the record.** Install faults and dead ends are kept
  brief but present, because they are part of operating the system.

---

## NGINX Open Source vs NGINX Plus in this lab

Open Source covered the core edge roles completely: reverse proxy,
load balancing, caching, compression, TLS, rate limiting and HA.
Plus earned its place where the lab needed things Open Source does not
ship:

- Active health checks, slow start, request queueing, API-managed
  upstreams and the live activity dashboard
- Zone synchronization of runtime state between nodes
- Dynamic certificates and key-value data through the Plus API
- HTTP CONNECT forward proxy
- Central management through NIM, and the F5 security modules
  (App Protect WAF and DoS)

The full comparison, including where Open Source is enough, is in
[`oss.md`](oss.md#9-why-nginx-open-source-over-other-free-alternatives-and-nginx-plus).

---

## Security notes

- Private keys, password files, environment files, logs and archives
  are excluded by [`.gitignore`](.gitignore). Only the public lab CA and
  server certificates are in `ssl/`.
- Lab addresses and hostnames appear in the documents and configs
  because this is a lab record. Do not reuse them, or the lab
  certificates, anywhere else.
- The forward proxy, blocklist and DoS monitoring endpoints are
  restricted in configuration; review the `allow`/`deny` rules before
  adapting any file.
- `agent-conf/nginx-agent.conf` references the Agent mTLS material;
  the certificates and keys themselves are not in this repository.

---

## Known limitations and open items

Recorded honestly, as they stand in the phase documents:

- Some features were studied but not implemented (sticky sessions, DNS
  service discovery, ACME) — the documents say why.
- Gateway Fabric AI edges were evaluated, not tested.
