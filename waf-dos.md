# Stage 3 — WAF and App Protect DoS

Fleet: NGINX Plus nodes 10.40.12.102 and 10.40.1.185; NIM on 10.40.13.118 (group `barq-instances`); bastion 10.40.1.63. Everything air-gapped: the bastion downloads, the nodes install locally, and NIM is the only config writer.

## Part 1 — App Protect WAF

### Installing the WAF (NGINX App Protect), air-gapped — the steps

App Protect WAF v5 for our Plus build: `nginx-plus-module-appprotect 37.3+5.777.6`, with the `app-protect` packages and the signature packages — attack signatures, bot signatures and threat campaigns, date-versioned (ours: 2026.11.26, 2026.12.01, 2026.11.30). The bastion downloads everything; the nodes install from a local repo folder — the same ferry pattern as Plus and DoS.

Step 1 — on the bastion: repository access. The App Protect packages live on pkgs.nginx.com, so the MyF5 repo certificate and key sit in `/etc/ssl/nginx/` with the `90pkgs-nginx` apt config (the same setup as the Plus install), plus two keys: the NGINX signing key (`nginx_signing.key`, fingerprint `573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62`) and the `app-protect-security-updates.gpg` keyring for the security-updates repo that carries the signatures.

Step 2 — on the bastion: **download the packages first** — the module, the engine and the signatures — into the ferry folder, with apt's normal view, plus the dependencies apt names:

```text
nginx-plus-module-appprotect    37.3+5.777.6
app-protect
app-protect-attack-signatures   2026.11.26
app-protect-bot-signatures      2026.12.01
app-protect-threat-campaigns    2026.11.30
```

The module build must match the nodes: WAF 5.777.6, built for Plus 37.3.

Step 3 — scp the whole folder to each node. (No machine in this lab has `dpkg-scanpackages`, so there is no local repo index anywhere in our installs — the .deb files are installed directly, as a set.)

Step 4 — on each node: install the folder's .debs together in one command, `sudo apt install ./*.deb` — apt shows the plan before confirming, so read it first. The folder stays on the node afterwards — it doubles as the permanent signature-update channel: new signature .debs ferry into it and install the same way.

Step 5 — on each node: load the module in `nginx.conf`, test, and check the engine's service:

```nginx
load_module modules/ngx_http_app_protect_module.so;
```

```bash
sudo nginx -t
sudo systemctl is-active nginx-app-protect
```

Step 6 — signatures stay current through the same door: new signature packages are downloaded on the bastion, ferried in and installed from the local repo folder.

### Testing the WAF — the curl test, off and on

The test is the same requests run twice against the main site — once with the WAF off, once with it on — so the only difference between the rounds is the WAF itself. The switch is one word in the main server, published through NIM; the policy and log lines stay in place either way:

```nginx
app_protect_enable off;   # round 1
app_protect_enable on;    # round 2
```

Input — the control request:

```bash
curl -sk https://nginx.lab.local/
```

Output — WAF off: `200`, the Node app page. WAF on: `200`, the same page — no false positive. (In the security log the control is flagged only as bot "curl", `VIOL_BOT_CLIENT`, rating 2 — alerted and passed.)

Input — SQL injection:

```bash
curl -sk "https://nginx.lab.local/?id=1' OR '1'='1"
```

Output — WAF off: the payload reaches the app, which answers its page (`200`). WAF on: the page answers **"Request Rejected"** with support ID `949820584161423468`; the security log shows 7 signatures fired (lead `200002883`, "SQL-INJ expressions like OR 1=1"), violation rating 5, outcome REJECTED.

Input — cross-site scripting (XSS):

```bash
curl -sk "https://nginx.lab.local/?q=<script>alert(1)</script>"
```

Output — WAF off: the payload passes through to the app. WAF on: **"Request Rejected"**, support IDs `949820584161423978` and `949820584161424488`.

Input — path traversal, in the URL path:

```bash
curl -sk "https://nginx.lab.local/..%2f..%2fetc%2fpasswd"
```

Output — `400` in both rounds: NGINX core rejects the path form before the app ever sees it, and the security log records it as `VIOL_HTTP_PROTOCOL` ("Unparsable request content"), rating 5, blocked.

The pattern the four tests prove: ratings 1–3 log only, 4–5 block — and with the WAF off, every payload reaches the app, so the blocking in round 2 is the WAF's work, not the app's. Every log entry named the policy `nms_app_protect_default_policy` — the NIM-compiled bundle was the policy doing the work.

### Enabling Security Monitoring through NIM — the steps

After the test, the blocked attacks existed only in the local log file on each node — NIM's Security Dashboard showed zeros, because the dashboard reads NIM's own event store, and nothing was feeding it. The feed is the Agent's monitoring pipeline, and the log destination is set in the config NIM manages. We enabled both:

Step 1 — on each node, the Agent side, in `/etc/nginx-agent/nginx-agent.conf`: add `nap-monitoring` to the Agent's extensions, with the App Protect reporting block and the monitoring block:

```yaml
extensions:
  - nginx-app-protect
  - nap-monitoring

nginx_app_protect:
  report_interval: 15s
  precompiled_publication: true

# F5 WAF for NGINX Monitoring config
nap_monitoring:
   # Buffer size for collector. Will contain log lines and parsed log lines
   collector_buffer_size: 50000
   # Buffer size for processor. Will contain log lines and parsed log lines
   processor_buffer_size: 50000
   # Syslog server IP address the collector will be listening to
   syslog_ip: "127.0.0.1"
   # Syslog server port the collector will be listening to
   syslog_port: 514
```

Restart the Agent; its collector then listens on TCP 127.0.0.1:514. Loopback works here because the App Protect enforcer runs natively on the node — there is no container bridge in the way — and the same line serves both nodes in one group config.

Step 2 — the config side, through NIM: in the staged group config, point the security log at the Security Monitoring profile over syslog, and publish:

```nginx
app_protect_security_log "/etc/nms/secops_dashboard.tgz" syslog:server=127.0.0.1:514;
```

Step 3 — verify, with the same test:

Input — the SQL injection curl again:

```bash
curl -sk "https://nginx.lab.local/?id=1' OR '1'='1"
```

Output — the request is rejected as before, and this time the event lands in NIM: the Security Dashboard counts the attack, and searching the response's support ID in **Support ID Details** resolves it — the full violation record, in the manager. Events do not backfill: only attacks made after the wiring appear.

This was proven on 102. On 185 the Agent wiring is verified (the three blocks present, the collector listening), but its proof test is blocked behind the 185 WAF incident in Part 2.

### The compiler on the NIM host, the policy, and the publish

The policy and the log profiles in the steps above reached the nodes as NIM-compiled bundles, published from NIM — this is the piece that produced them. NIM does not publish raw policy files: it compiles each policy with its signatures, campaigns and log profile into one bundle (`.tgz`), and that needs the versioned compiler package on the NIM host, matching the nodes' WAF build.

We installed `nms-nap-compiler-v5.777.6` on the NIM host. The host runs Ubuntu 26.04.1 (the `resolute` suite), not noble like the nodes — the noble build failed there on a Perl version mismatch, so we downloaded the resolute build on the bastion, ferried it in and installed it (verified: `ii nms-nap-compiler-v5.777.6 5.777.6-1~resolute`), then restarted `nms-integrations`. The wrong noble build still sits in `~/compiler` on that host — never install from it. NIM also keeps trying to auto-download the compiler and signature updates and failing with "NGINX repo certificates not found" — expected in the air gap; ignore it.

NIM compiled the factory default policy, **NginxDefaultPolicy** (the strict policy stayed Not Compiled), in its factory Blocking enforcement mode. The staged group config we published carries:

```nginx
app_protect_enable on;
app_protect_policy_file "/etc/nms/NginxDefaultPolicy.tgz";
app_protect_security_log_enable on;
app_protect_security_log "/etc/nms/log-default.tgz" /var/log/nginx/security-violations.log;
```

The first publish failed on both nodes — `nginx -t` could not open `/var/log/nginx/security-violations.log` (permission denied). We created the file on both nodes and gave it to the nginx user (`touch` + `chown nginx:nginx`), and the re-publish succeeded.

### The custom policy — nginx_lab_custom_policy

Alongside the factory default, we built a custom policy in NIM on the default template (`POLICY_TEMPLATE_NGINX_BASE`, UTF-8) and ran it in **blocking** enforcement mode. Its block answer is ours, not the factory page: a `response-pages` entry returning **403 Forbidden** as `text/plain` with the body `Blocked by nginx_lab_custom_policy - Support ID: <%TS.request.ID()%>`.

What the policy sets beyond the template:

- **Violations:** blocking enabled on `VIOL_EVASION` and `VIOL_FILETYPE`.
- **File types:** `*.bak` explicitly blocked.
- **URLs:** an explicit disallow entry for `/admin`, alongside the wildcard `*` defaults.
- **Signature sets:** High Accuracy Signatures set to alarm **and** block; the remaining 17 signature sets in staging — alarm only (`block: false`), so their hits are seen before they are enforced.
- **Parameter exceptions:** reviewed for the parameters `comment`, `snippet` and `asset`; the `/login` login-pages / brute-force-protection additions were mapped out from the same policy structure.

Its security logging is the Security Monitoring wiring from the steps above: `app_protect_security_log_enable on;` with `app_protect_security_log "/etc/nms/secops_dashboard.tgz" syslog:server=127.0.0.1:514;` in `https.conf`, into the Agent's nap-monitoring collector.

Test results against the policy (requests to 127.0.0.1 with `Host: nginx.lab.local`):

| Test | Result | Support ID |
|---|---|---|
| Blocked filetype — `GET /backup.bak` | 403, custom block message | `1817389277171060492` |
| XSS payload on `search` — `?search=<script>alert(1)</script>` | 403, custom block message | `11370083612910142253` |
| SQLi payload on `search` — `?search=' OR 1=1--` | 403, custom block message | `11370083612910142763` |
| Phase 5 logging check — `GET /phase5-verify.bak` | 403, custom block message | `9308321931314263957` |
| Blocked URL check — `GET /admin` | 404 (the default NGINX page, not the custom block page) | — |
| Clean baseline — `GET /` (curl) | 200, served by node-app-2 | — |
| Clean request with a Chrome 126 user-agent | 200, served by node-app-1 | — |

Capability findings from the same work:

- **Threat campaigns:** the `app-protect-threat-campaigns` package (2026.11.30-1~noble) is installed on 102 and `/opt/app_protect/` is populated, while NIM's WAF → Threat Campaigns → Deployments screen shows Publish Status **Not Available** for the `Nginx-agents` deployment set (2026.11.17) — installed on the node and publishable from NIM are not the same state.
- **IP Intelligence and Geolocation:** `app-protect-ip-intelligence` is not in apt, and `nginx -V` shows no GeoIP module in this build — both are unsupported in the current lab build without additional modules or feeds.
- The host carries `/opt/app_protect/bin/generate_json_schema.pl`, and NGINX `allow`/`deny` access rules are available for the planned IP-restriction tests.

## Part 2 — App Protect DoS

### What DoS is

App Protect DoS is a separate add-on from the WAF — its own module (`ngx_http_app_protect_dos_module.so`), its own daemon (`admd`, service `nginx-app-protect-dos`), its own entitlement. The WAF asks whether a request is malicious; DoS asks whether the traffic is drowning the service, and who is doing it. It protects a named **Protected Object** behaviorally: it learns a statistical baseline of normal traffic, watches the service's health (response times, failed requests, and its own `app_protect_dos_monitor` probes), declares an attack when traffic deviates from the baseline *and* the service is stressed, then mitigates with real-time signatures, bad-actor identification and global rate limiting.

The **Arbitrator** is the central coordinator for the multi-node case: without it, each node learns and fights alone, so Protected Object names must be identical on both nodes. Ours is deployed — its setup and behavior are recorded in the Arbitrator section at the end of this part. L4 accelerated mitigation (handing the blocking to an eBPF/XDP program at the network card) is a "know it" feature for this lab, not a "test it" one; the full L7-vs-L4 comparison is a separate document: `app-protect-dos-l7-vs-l4-comparison/app-protect-dos-l7-vs-l4-comparison.md`.

### Installing App Protect DoS, air-gapped — the steps

Our build is `37+4.14.0-1~noble` for both packages, against Plus 37.3.1 — the two are a matched pair: pin both together, or neither. Every DoS build is welded to one Plus release, so check the build's dependency reads `nginx-plus-r37.3` before downloading (`apt-cache show nginx-plus-module-appprotectdos`). F5's deployment guide assumes the node reaches the repos itself; ours cannot, so the bastion does every download, exactly as for the WAF. The guide's setup steps (repo certs in `/etc/ssl/nginx/`, licence file) already existed on our nodes from the Plus/WAF installs, and its SELinux section is RHEL-only — nothing to do on Ubuntu.

Step 1 — on the bastion: add the DoS repo (`https://pkgs.nginx.com/app-protect-dos/ubuntu noble nginx-plus`) and `apt-get update`. This doubles as the entitlement test — a 403 would mean the subscription does not include DoS. Ours downloaded, so the entitlement is confirmed.

Step 2 — on the bastion: **download the packages first** — `app-protect-dos` and `nginx-plus-module-appprotectdos`, both `37+4.14.0-1~noble` — plus the libraries apt names, using apt's normal view, never a full dependency closure. Sanity gate: if base-system packages (libc6, systemd, python3\*) appear in the folder, the set is contaminated — stop. Matched-pair rule: when a pair error names a version, match the version the node already has; never downgrade the node to fit the ferry.

Step 3 — scp the whole folder to the node, to `/tmp/dos-repo`. (No `dpkg-scanpackages` on any of our machines — the .debs install directly, as a set.)

Step 4 — on the node: install the folder's .debs in one apt command. **Read the plan apt shows before confirming: any&#32;`REMOVED`&#32;line — above all&#32;`app-protect`&#32;or&#32;`nginx-plus`&#32;— means answer N and stop.** The version pinning is enforced by Step 2: the folder holds exactly the pair at `37+4.14.0-1~noble` and nothing else.

```bash
cd /tmp/dos-repo
sudo apt install ./*.deb
```

Step 5 — verify on the node: both packages `ii`, `sudo apt-get check` clean, `sudo admd -v` answers, and the daemon is up:

```bash
sudo systemctl is-active nginx-app-protect-dos
```

Start the daemon **before** testing NGINX: `admd` creates the shared memory the module needs, and without it `nginx -t` fails with `shared_memory_failure` even when the config is right.

Step 6 — prove the WAF survived the install: `sudo nginx -t` passes, and the SQLi curl against the main site still returns "Request Rejected".

Configuration then goes through NIM's staged group config, like everything else; the eBPF/L4 manager stayed uninstalled, per the lab verdict.

### DoS on 102 — the configuration

The configuration we settled, in the main server (through NIM — see Still open for its current state):

```nginx
load_module modules/ngx_http_app_protect_dos_module.so;   # in nginx.conf, main context

app_protect_dos_enable on;
app_protect_dos_name "main-site";
app_protect_dos_monitor uri=https://nginx.lab.local:443/?monitor=1;
app_protect_dos_policy_file "/etc/app_protect_dos/BADOSDefaultPolicy.json";
app_protect_dos_security_log_enable on;
app_protect_dos_security_log "/etc/app_protect_dos/log-default.json" /var/log/nginx/dos-events.log;
```

with `proxy_cache_bypass $http_cookie $arg_monitor;` and `proxy_no_cache $http_cookie $arg_monitor;` in `location /`, so the monitor's probes always reach the real backends. The policy file holds the default values (`mitigation_mode: standard`, signatures / bad actors / automation tools / TLS fingerprint all on). DoS has no view in NIM — its live state is its own API and dashboard, served by a dedicated server on port **8085**. It listens on all interfaces but is fenced by allow/deny to localhost and the lab network (10.40.0.0/16), and non-GET calls to the API additionally require basic auth:

```nginx
server {
    listen 0.0.0.0:8085;
    server_name _;

    location /api {
        app_protect_enable off;
        app_protect_dos_api;

        limit_except GET {
            auth_basic "NGINX DoS API";
            auth_basic_user_file /etc/nginx/.htpasswd;
        }

        allow 127.0.0.1;
        allow 10.40.0.0/16;
        deny all;
    }

    location = /dashboard-dos.html {
        root /usr/share/nginx/html;
        allow 127.0.0.1;
        allow 10.40.0.0/16;
        deny all;
    }

    location = /dashboard.html {
        root /usr/share/nginx/html;
        allow 127.0.0.1;
        allow 10.40.0.0/16;
        deny all;
    }
}
```

The `app_protect_enable off;` in the API location keeps the WAF from inspecting the API's own calls; reads (GET) are open to the allowed networks, writes need the password from `/etc/nginx/.htpasswd`. The same server also serves the Plus `dashboard.html` alongside `dashboard-dos.html`.

### Testing DoS — what we did, and the output

Input — test the config, with the daemon stopped:

```bash
sudo nginx -t
```

Output — the test fails the DoS way: `shared_memory_failure` from the module, because `admd` creates the shared memory and was not running. We started the daemon and tested again:

```bash
sudo systemctl start nginx-app-protect-dos
sudo nginx -t
```

Output — the test is clean. The lesson: a passing `nginx -t` does not prove DoS works — the daemon must be up.

Input — ask the Protected Object API what the engine sees:

```bash
curl -s http://127.0.0.1:8090/api/dos/1/protected_objects
```

Output:

```json
{"main-site":{"attack":false,"health":0.52,"requests":4,"passthrough":4,"mitigations":0,"rps":0,"mps":0,"learning":"not_ready","protocol":"http1","mode":"standard","sig":true,"ba":true,"auto_tools":true,"tls_fp":true}}
```

The object is registered under the exact name we set, all four detectors are on — and `learning: "not_ready"` shows the engine has no baseline yet: only 4 requests seen.

Input — feed it a baseline: steady, varied normal traffic (the home page with query variety, a full browser user-agent) from two sources, the node itself and the bastion, at \~100–126 requests/s, uninterrupted.

Output — about 12 minutes in, the same API and the dashboard show the object armed:

```text
learning: ready — 116,887 requests counted, health good, attack: false
```

A single-pattern baseline (identical curls at 1 req/s) never got there: the engine learns a table — who, how often, asking for what, how fast answered — not a request count. And health 0.50, seen along the way, is the engine's resting value (the dashboard reads it as "good"), not a fault.

Input — put it under attack, round 1: a flood run against the site, ~90 seconds at 253–332 requests/s — about 10× the learned baseline of 30.

Output — the engine's periodic reports through the whole window: `stress_level` 0.5, `attack_event` "No Attack", every mitigation counter at 0. The mid-flood report shows why: `incoming_rps` 270, `successful_tps` 264, `unsuccessful_requests` 0, and the learned rate threshold at 2121.6 dps, ~7× the flood. The service was coping — and an attack needs the anomaly *and* the suffering together, so by design there was nothing to declare. Stopping the traffic settled the reports straight back to rest; the object was never hurt, so there was nothing to heal.

Input — round 2: the same flood, this time with the backend deliberately degraded for the duration, so the service genuinely suffers — its monitor probes included — while a legitimate probe client keeps requesting the home page from the node.

Output — this time the engine declares it. The dashboard (captured 2026-12-05, 01:01) shows `main-site` with **Under Attack: yes**, **Health: bad**, Learning: ready, and the cumulative counters at **Requests 1,019,619** and **Mitigations 127,670**; the engine's reports show the stress level peaking at **1.4** — round 1 never moved it off 0.5 — and the `admd` log shows dynamic signatures generated and enforced against the attack traffic. The legitimate client, after a brief HTTP 307 challenge window in the first seconds, holds continuous 200s for the remainder of the attack — the flood is throttled, the user is not. At the moment of the capture the live rates already read 0 req/s and 0 mitigations/s — the flood is over, and the object is still holding its attack state, waiting out its cool-down.

Input — teardown and healing: remove the degradation, stop the flood, and send a short run of normal traffic so the monitor probes keep cycling at their working rate.

Output — after the engine's anti-flapping cool-down (about 2–3 minutes), the object is back at rest on its own: `attack: false`, `health` 0.5, `mps` 0, and the security log records `attack_event="Attack ended"`. Natural self-healing — `admd` was never restarted.

The two rounds together are the whole lesson of the test: volume alone declares nothing; volume plus a suffering service declares, mitigates, and heals.

### The Arbitrator — deployed

The coordinator described at the top of this part is running. The Arbitrator runs as a Docker container (`app_protect_dos_arb`) on the backend host, 10.40.13.118, on port 3000, and both nodes point at it in the `http` context:

```nginx
app_protect_dos_arb_fqdn 10.40.13.118;
```

with the same Protected Object name — `main-site` — on both nodes, which is what makes them one pool to coordinate. Each node keeps exposing its own DoS API and dashboard on port 8085 (the server block in the configuration section above), reached by SSH tunnel — 8085 for 185, 8086 for 102 in the side-by-side checks.

How the coordination runs: when a node's `admd` observes a state change worth sharing — attack or mitigation state, risk and behavioral signals for `main-site` — it pushes it to the Arbitrator at `/batch_set_state` ("State updated for VS=main-site"). Nodes also call `/batch_sync` periodically to exchange and pull the current protected-object state in batches, which keeps the pool consistent and doubles as the live reachability proof between each `admd` and the Arbitrator.

What is shared, and what deliberately is not:

| Aspect | Shared via the Arbitrator | Local to each node |
|---|---|---|
| Attack & mitigation state | Coordinated for `main-site` across the pool | The node's own enforcement counters (`mitigations`, `mps`) |
| Risk & behavioral signals | Anomaly, bad-actor, signature and TLS risk state for `main-site` | Per-node traffic observation and request handling |
| Traffic counters | **Not** merged into one sum | `requests`, `passthrough` and `rps` count only that node's traffic |
| Health | Not overwritten by another node | Evaluated locally by that node's own monitor |
| Learning readiness | Not forced to the same second | `ready` vs `not_ready` follows that node's own baseline sampling |

Verification commands. Side by side, from the machine holding the tunnels:

```bash
echo "=== 10.40.1.185 (:8085) ==="
curl -s http://127.0.0.1:8085/api/dos/1/protected_objects/main-site | grep -oE '"(attack|mitigations|health|learning|rps|mps)"[^,}]+'
echo "=== 10.40.12.102 (:8086) ==="
curl -s http://127.0.0.1:8086/api/dos/1/protected_objects/main-site | grep -oE '"(attack|mitigations|health|learning|rps|mps)"[^,}]+'
```

The Arbitrator's own view, on 10.40.13.118:

```bash
docker logs -f app_protect_dos_arb | grep -E "VS=main-site|/batch_sync|/batch_set_state|State updated"
```

And a node's local event log:

```bash
sudo tail -f /var/log/nginx/dos-events.log
```
