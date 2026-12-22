# NGINX Plus and NIM

Date: 2026-12-06
Fleet: NGINX Plus nodes 10.40.12.102 and 10.40.1.185; NIM on 10.40.13.118 (group `barq-instances`); bastion 10.40.1.63

**The main big difference: in NGINX OSS, a shared-memory zone is shared only between the workers of one instance. In NGINX Plus, the zone is shared between instances — and the runtime state of the zone is saved in a state file as JSON, and that JSON state can be accessed through the Plus API.**

## Where we started

Our servers were working with NGINX OSS. Everything in this record is what we did to move them to NGINX Plus and run the pair under NIM.

## What we did: installed NGINX Plus, air-gapped, on two instances

We installed NGINX Plus on both instances — 10.40.12.102 and 10.40.1.185, both Ubuntu 24.04 — replacing the NGINX OSS they were running. The nodes have no internet path, so every step followed the air-gap pattern: prepare and download on the bastion (ubuntu@ip-10-40-1-63), transfer in, install locally. Plus travels with three subscription files OSS does not have — `nginx-repo.crt`, `nginx-repo.key` and `license.jwt`.

### Step 1 — On the bastion: the subscription files and repository access

We downloaded the three subscription files from the MyF5 portal (My Products & Plans → Subscriptions): the repository certificate `nginx-repo.crt`, the repository key `nginx-repo.key`, and the instance licence `license.jwt`.

We placed the repo certificate and key on the bastion with exactly these names:

```bash
sudo mkdir -p /etc/ssl/nginx
sudo cp nginx-repo.crt /etc/ssl/nginx/nginx-repo.crt
sudo cp nginx-repo.key /etc/ssl/nginx/nginx-repo.key
```

We pointed apt's HTTPS handling for the Plus repository at them, in `/etc/apt/apt.conf.d/90pkgs-nginx`:

```text
Acquire::https::pkgs.nginx.com::SslCert "/etc/ssl/nginx/nginx-repo.crt";
Acquire::https::pkgs.nginx.com::SslKey  "/etc/ssl/nginx/nginx-repo.key";
```

With the Plus repository configured (pkgs.nginx.com, noble) and the NGINX signing key in `/usr/share/keyrings/nginx-archive-keyring.gpg` (fingerprint 573BFD6B3D8FBC641079A6ABABF5BD827BD9BF62), the bastion could see the Plus packages.

### Step 2 — On the bastion: download the exact version and its dependencies

We staged the download in its own folder:

```bash
mkdir -p ~/Downloads/nginx-plus
cd ~/Downloads/nginx-plus
```

We refreshed the indexes and listed the versions on offer:

```bash
sudo apt update
apt-cache madison nginx-plus
```

We downloaded one exact version — ours was 37.3.1:

```bash
apt download 'nginx-plus=37.3.1-1~noble'
```

The .deb is saved in the folder, not installed. Then we captured the complete dependency set into the same folder, without installing anything on the bastion — the targets have no internet, so every dependency has to travel with the main package:

```bash
sudo apt-get install -y --download-only -o Dir::Cache::archives="$PWD" nginx-plus
```

### Step 3 — Transfer: the only door

We copied the whole bundle to each node over SCP with our lab key: the nginx-plus .deb, every dependency .deb, and the three subscription files (`nginx-repo.crt`, `nginx-repo.key`, `license.jwt`).

```bash
scp -i ~/.ssh/nginx-airgap-lab ~/Downloads/nginx-plus/*.deb ubuntu@10.40.12.102:~/Downloads/nginx-plus/
scp -i ~/.ssh/nginx-airgap-lab ~/Downloads/nginx-plus/*.deb ubuntu@10.40.1.185:~/Downloads/nginx-plus/
```

(The subscription files travelled the same way, each to the same folder on each node.)

### Step 4 — On each node: place the subscription files, install, licence

We placed the repo certificate and key with exactly these names:

```bash
sudo mkdir -p /etc/ssl/nginx
sudo cp nginx-repo.crt /etc/ssl/nginx/nginx-repo.crt
sudo cp nginx-repo.key /etc/ssl/nginx/nginx-repo.key
```

We installed the bundle — all the .debs together, so the package and its dependencies land in one operation:

```bash
sudo dpkg -i *.deb
```

We placed the licence with exactly this name:

```bash
sudo cp license.jwt /etc/nginx/license.jwt
```

### Step 5 — On each node: verify

```bash
nginx -v
sudo nginx -t && sudo systemctl enable --now nginx
```

Both instances run NGINX Plus 37.3.1 today — the build string `nginx-plus-r37.3.1` is what the nodes themselves report.

## Advanced load balancing and upstream management

This part of the work ran on the original node, 10.40.11.207, at NGINX Plus R37.0.0 (NGINX 1.29.8) — the node that was later terminated, with 102 promoted in its place. The backend was the same three Express instances on 10.40.13.118 (8081 and 8082 primary, 8083 backup), the app exposes a `/health` endpoint returning 200 with the instance name and health status, and the upstream kept the name `node_backend` throughout, so the existing `proxy_pass http://node_backend` references never had to change.

### Active health checks

OSS health checking is passive: it learns from real client requests (`max_fails`, `fail_timeout`), so a problem is discovered only after a client has hit it. Plus adds active checks — NGINX sends its own probe requests on an interval and judges the responses, with a `match` block when "the port answers" is not enough. Ours, in `https.conf`:

```nginx
match application_healthy {
    status 200;
    header Content-Type ~ "application/json";
    body ~ "healthy";
}
```

A backend is healthy only when all three hold: status 200, a JSON content type, and "healthy" in the body. The check itself sits in the `/` location:

```nginx
health_check interval=10s jitter=2s fails=3 passes=2 uri=/health match=application_healthy mandatory persistent;
```

Every 10s (with up to 2s of jitter), 3 consecutive failures mark a server unhealthy, 2 consecutive passes bring it back, `mandatory` requires the checks to pass before a server takes traffic at startup, and `persistent` keeps the check state across reloads. One scoping fact worth keeping: the `/secure/` location proxies to the same upstream but carries no `health_check` of its own — the directive belongs to the location where it is written, not to every location using the upstream.

### Load balancing: least_conn in the OSS stage, least_time in Plus

The OSS-stage upstream used `least_conn` — send the new request to the server with the fewest active connections:

```nginx
upstream node_backend {
    zone node_backend 64k;
    least_conn;

    server 10.40.13.118:8081 max_fails=2 fail_timeout=10s slow_start=30s;
    server 10.40.13.118:8082 max_fails=2 fail_timeout=10s slow_start=30s;
    server 10.40.13.118:8083 backup;
}
```

The Plus stage moved to `least_time last_byte` — choose by measured response time (time to last byte) instead of connection counts. The selection strategy changed, not just the syntax: connection counts guess at capacity; response time measures it.

### Sticky sessions — studied, deliberately not implemented

We studied the four persistence forms — IP Hash (client-IP based; breaks behind NAT and when a client's address changes), Sticky Cookie, Sticky Route, and Sticky Learn (built from an application session cookie in responses). The Express app is stateless and keeps no per-backend session state, so persistence would add complexity that solves no problem here. Decision: not implemented.

### Slow start

Both primary servers carry `slow_start=30s` (in the static config, and again when they were registered through the API): a server returning to the pool ramps up to its full share over 30 seconds instead of being hit at full weight while it is still warming up. The backup was registered with `slow_start=0s`.

### Dynamic upstream configuration — the API-managed upstream

The upstream was converted from static `server` lines to API-managed membership:

```nginx
upstream node_backend {
    zone node_backend 64k;
    state /var/lib/nginx/state/node_backend.conf;
    least_time last_byte;
}
```

The first migration attempt kept the static `server` lines alongside `state`, and the configuration test rejected it — the constraint is absolute:

```text
nginx: [emerg] "server" directive is incompatible with "state" in /etc/nginx/conf.d/backend.conf:5
```

We restored the previous file (`/etc/nginx/conf.d/backend.conf.before-dynamic`), converted the upstream to dynamic-only, tested and reloaded; the API then returned an empty list (`[]`), as expected — the static servers were gone and none had been registered yet. Membership is then managed through the same localhost API server described in the zone section below (`API="http://127.0.0.1:8089/api/9"`, upstream endpoint `$API/http/upstreams/node_backend`):

- **Add (POST):** the three backends were registered — 8081 and 8082 with weight 1, `max_fails=2`, `fail_timeout=10s`, `slow_start=30s`; 8083 as backup with `max_fails=1`, `slow_start=0s`. Each POST returned 201 and the IDs 0, 1, 2.
- **Weight (PATCH):** server 0's weight was changed 1 → 3 (200, confirmed by GET) and restored to 1 — a traffic-share change with no file edit and no reload.
- **Drain (PATCH):** `{"drain": true}` was accepted (200, and GET showed `"drain": true`). Cancelling it with `{"drain": false}` was rejected — HTTP 400, `invalid "drain" value`, code `UpstreamConfFormatError` (request_id `27939247548cde649c262a7b9f3f6509`). We did not retry the unsupported value; the server was deleted and re-added to restore normal membership. The test proves the API accepted and exposed the drain state; it does not prove a real long-lived session completed gracefully — the stateless app gives no such workload.
- **Delete and re-add:** server 0 was deleted (200; the list kept IDs 1 and 2), then 8081 was added again and received ID **6** — IDs are not reused.
- **Down (PATCH):** `{"down": true}` then `{"down": false}` on ID 6, each 200 and confirmed by GET. `down` (administrative removal from selection), `drain` (graceful removal), and DELETE (removal from the upstream) are three different operations.
- **Persistence across reload:** the state file held the three servers (omitting defaults such as `weight=1` and `fail_timeout=10s` — the API response shows effective values, the file only what differs). We set 8081's weight to 2, the state file updated in place, and after `nginx -t` and a reload the membership and the new weight survived — but the IDs were reassigned (8082 became 0, 8081 became 1, 8083 stayed 2), and a GET on the old ID 6 returned 404 `UpstreamServerNotFound`. The operating rule: after any reload, identify a server by its address from a fresh GET, never by a remembered ID.

One HA consequence, recorded with this work: these runtime changes were made on the active instance only. Nothing synchronizes dynamic upstream state to the other node — its state file does not follow — so a failover could expose stale membership. Dynamic upstream state has to be treated as desired state applied to both instances (by a controller, a deployment step, or a checked failover procedure), keyed by server address, not by API ID.

### DNS service discovery — studied, not implemented

We studied resolving backend membership through DNS (A/AAAA records, and SRV records carrying endpoint information). Modern OSS also supports dynamic resolution with the `resolve` parameter, so DNS discovery is not a Plus exclusive; the Plus difference is the Runtime API. The two solve the same problem from opposite sides: DNS follows whatever the DNS source says the endpoints are; the API applies changes an operator or controller decides. The current upstream stays API-managed; DNS discovery was not implemented.

### The upstream request queue experiment

An isolated experiment, run without touching `node_backend`: a temporary Python backend on 127.0.0.1:18080 that sleeps 3 seconds per response, behind a temporary listener on 127.0.0.1:8090, with its own upstream:

```nginx
upstream queue_test {
    zone queue_test 64k;
    server 127.0.0.1:18080 max_conns=1;
}

location /queue-test {
    proxy_pass http://queue_test;
    proxy_next_upstream off;
}
```

(`proxy_next_upstream off` so retries could not hide the result.) Five concurrent requests, one connection allowed:

| Without a queue | Status | Time |
|---|---|---|
| Request 1 | 200 | 3.001548s |
| Requests 2–5 | 502 | 0.000423s – 0.002755s |

One request took the single connection; the other four failed almost immediately — at the connection limit with nowhere to wait, NGINX returns 502.

Then the upstream gained one line — `queue 10 timeout=20s;` — and the same five requests all completed: 200s at 3.003231s, 5.997823s, 8.997207s, 11.997205s and 15.022390s, successive 3-second turns on the one connection, all inside the 20-second queue timeout. The queue absorbs a burst by letting requests wait for capacity; it does not add capacity, and a queue sized without regard to backend processing time and acceptable latency only postpones failure. The experiment was cleaned up afterwards — temporary config removed, test and reload clean, the Python backend stopped, and a final request to port 8090 failed to connect, confirming the listener was gone. `node_backend` was never changed by it.

## Phase 1.5 — the HTTP CONNECT forward proxy

A forward proxy built on the Plus tunnel module, on the same node (10.40.11.207, Plus R37): controlled TCP tunneling with the destination and port restricted, CONNECT-only enforcement, and destination-focused logging. The lab is air-gapped — the node could resolve public DNS but outbound TCP to public destinations timed out — so the CONNECT destination was an internal HTTPS service instead of the internet: a temporary Python HTTPS endpoint on the backend host, 10.40.13.118:8443, with a self-signed certificate carrying the IP as its SAN (retained afterwards for future lab testing). The proxy listener is local-only, `127.0.0.1:3128`.

```nginx
map $host $connect_host_allowed {
    default         0;
    10.40.13.118    1;
}

num_map $request_port $connect_port_allowed {
    default         0;
    8443            1;
}

map "$connect_host_allowed:$connect_port_allowed" $connect_allowed {
    default         0;
    "1:1"           1;
}

log_format connect_destination '$host:$request_port status=$status';

server {
    listen 127.0.0.1:3128;
    server_name _;

    access_log /var/log/nginx/connect_access.log connect_destination;

    location / {
        if ($request_method != CONNECT) {
            return 403;
        }

        tunnel_allow_upstream $connect_allowed;
        tunnel_pass;
    }
}
```

The detail that matters: `tunnel_allow_upstream` permits the tunnel when **at least one** supplied variable is nonzero — passing the host and port variables separately would enforce an OR, not the AND the allowlist needs. Combining them into one `"1:1"` map variable first is what makes both conditions mandatory.

Tests, all through `curl --proxy http://127.0.0.1:3128`:

- **Allowed destination** (`https://10.40.13.118:8443/`): CONNECT answered 200, the tunnel established, TLS 1.3 negotiated through it, and the backend returned its page. Log: `10.40.13.118:8443 status=200`.
- **Same IP, unauthorized port** (`10.40.13.118:8081`): 502, `CONNECT tunnel failed`. Log: `10.40.13.118:8081 status=502`.
- **Unauthorized destination IP** (`10.40.13.119:8443`): 502, tunnel failed. Log: `10.40.13.119:8443 status=502`.
- **Non-CONNECT request** (a plain GET through the proxy): 403 from the explicit method check. Log: `example.com: status=403`.

The expectation correction the tests taught: denied CONNECTs return **502**, not 403 — 502 is the tunnel allowlist's denial; 403 belongs only to the explicit method check. Neither 502 opened a tunnel; curl reported the failure and no backend response was received. The log format records destination and status only — no client IP, no headers, and nothing of the tunneled payload, which NGINX never decrypts. Limits of the setup as recorded: the listener serves only local processes on the node (not a shared VPC proxy), trust was not production-grade (self-signed, `curl -k`), and the backend's security group restrictions remain the network-level complement to the proxy's own allowlist.

## What the zone difference meant in our work

- Because a Plus zone can be shared between instances, we built the pair as a cluster: the two nodes replicate their runtime zone state to each other with zone sync (port 12345), so data written on one node — our blocklist and keyval data — appears on the other in about a second for adds and updates. In OSS none of this exists: each instance's zones end at its own workers.
- The zone contents are kept in state files as JSON on each node, so the runtime state survives reloads and restarts instead of living only in worker memory.
- We work with that state through the Plus API on each node (127.0.0.1:8089): it is how we read the zones, write keyval pairs, and check the licence — the API is the handle on the same JSON state the state files hold.
- Zone sync itself runs over TLS, and its certificates were a step of their own. NIM names file-referenced certificates by filename, so the two per-node zone-sync certificates collided in NIM and blocked publishing. We replaced them with one shared cluster certificate: we created a new Zone-Sync CA and minted the shared cert on 102 (the CA key stays in `/root/zs-new/` there). The first version carried the node IPs as IP SANs only and failed name checking; the second added the IPs as DNS SANs as well. We installed the same cert and key on both nodes, and zone sync came up in both directions.

### The synced zones we added

On the nodes, in `/etc/nginx/conf.d/`:

```nginx
keyval_zone zone=blocklist:64k state=/var/lib/nginx/blocklist.json timeout=600s sync;

keyval $remote_addr $blocked zone=blocklist;
```

`rate-limit.conf`:

```nginx
# Per-ip rate limiting zone
limit_req_zone $binary_remote_addr
    zone=perip:10m
    rate=5r/s
    sync;

# Per-user rate limiting zone
limit_req_zone $http_x_api_key
    zone=perkey:10m
    rate=2r/s
    sync;
```

Input — we add an address to the blocklist through the Plus API:

```bash
curl -X POST http://127.0.0.1:8089/api/9/http/keyvals/blocklist -d '{"198.51.100.23":"1"}'
```

Output:

```text
HTTP/1.1 201 Created
```

Input — we read the zone back through the API:

```bash
curl http://127.0.0.1:8089/api/9/http/keyvals/blocklist
```

Output — the same JSON the state file `/var/lib/nginx/blocklist.json` holds, and the same read on the other node returns it too, because the zone is synced:

```json
{"198.51.100.23":"1"}
```

Input — requests from one address, faster than the per-IP zone allows:

```bash
for i in $(seq 1 10); do curl -s -o /dev/null -w "%{http_code}\n" https://nginx.lab.local/; done
```

Output:

```text
200
200
200
200
200
503
503
503
503
503
```

### The dynamic certificates we added

`ssl.conf` on the nodes:

```nginx
ssl_session_cache shared:SSL:10m;
ssl_session_timeout 10m;
ssl_session_tickets on;

keyval_zone zone=ssl_crt:64k state=/var/lib/nginx/ssl_crt.json;  # site1 / site2 on HTTPS, each with its own cert via SNI
server {
    listen 443 ssl;
    server_name site1.lab.local;
    ssl_certificate     data:$site_crt_pem;
    ssl_certificate_key data:$site_key_pem;
    root /var/www/lab/site1;
    index index.html;
}

server {
    listen 443 ssl;
    server_name site2.lab.local;
    ssl_certificate     data:$site_crt_pem;
    ssl_certificate_key data:$site_key_pem;
    root /var/www/lab/site2;
    index index.html;
}

keyval_zone zone=ssl_key:64k state=/var/lib/nginx/ssl_key.json;

map $ssl_server_name $cert_key {
    default nginx.lab.local;
}
keyval $cert_key $crt_pem zone=ssl_crt;
keyval $cert_key $key_pem zone=ssl_key;

keyval $ssl_server_name $site_crt_pem zone=ssl_crt;
keyval $ssl_server_name $site_key_pem zone=ssl_key;
```

These two zones are zone-synced, like the blocklist: a cert pair loaded through the API on one node replicates to the other. And because they are synced, the delete rule applies to them too — a pair removed through the API is removed locally, and the peer drops it only when the zone's `timeout` expires, which is why a synced cert zone takes a long timeout: a pair must never age out while its certificate is still in service.

Input — we load site1's certificate and key into the zones through the Plus API:

```bash
curl -X POST http://127.0.0.1:8089/api/9/http/keyvals/ssl_crt -d '{"site1.lab.local":"-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n"}'
curl -X POST http://127.0.0.1:8089/api/9/http/keyvals/ssl_key -d '{"site1.lab.local":"-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"}'
```

Output:

```text
HTTP/1.1 201 Created
HTTP/1.1 201 Created
```

Input — we ask the same 443 listener for each name, with SNI:

```bash
echo | openssl s_client -connect 10.40.1.185:443 -servername site1.lab.local 2>/dev/null | grep subject=
echo | openssl s_client -connect 10.40.1.185:443 -servername site2.lab.local 2>/dev/null | grep subject=
```

Output — one listener, each name answered with its own certificate, on both nodes:

```text
subject=CN = site1.lab.local
subject=CN = site2.lab.local
```

We add or update a certificate the same way — a new value written into `ssl_crt` / `ssl_key` through the API — and it takes effect on the next TLS handshake, with no reload of NGINX.

The same file caches SSL sessions: a shared 10 MB session cache with a 10-minute timeout and session tickets on, so a returning client resumes its session instead of paying for a full handshake.

### The main HTTPS certificate — a NIM-managed cert

The main site took the opposite route from site1/site2. We generated the main service certificate on 102 (in `/root/main-cert/`): CN `nginx.lab.local`, SANs the name, both node IPs and 127.0.0.1, signed by our Lab Root CA. We added it to NIM as a Managed certificate named `main-lb`, and the main server in the staged config references the files NIM writes:

```nginx
ssl_certificate     /etc/nginx/ssl/main-lb.crt;
ssl_certificate_key /etc/nginx/ssl/main-lb.key;
```

Publishing writes the cert files onto each group member and gracefully reloads NGINX — no downtime. We verified the served certificate live on both nodes (185 on 2026-12-04, 102 on 2026-12-05). The rule the pair of setups follows: exactly one writer per certificate — NIM for the file cert, the Plus API for the keyval certs; NIM cannot write into a keyval zone, and the API never writes files. Renewal of the main cert is the same path: regenerate, edit the `main-lb` object in NIM (never delete-and-re-add — the staged config references the object), publish.

### ACME module — found, not tested

NGINX Plus also ships an ACME module: a new domain obtains its certificate automatically from an ACME CA and renews it automatically, and a renewal can be forced on demand and captured. We recorded it as a Plus feature we found; we did not test it in this lab.

### The API and dashboard server we added

`api_monitoring.conf` on the nodes. This is what adds the Plus API itself — the localhost listener on 8089 with writing enabled, which every API input in the sections above goes through — and it serves the built-in Plus live dashboard:

```nginx
server {
    listen 127.0.0.1:8089;
    server_name _;

    location /api/ {
        api write=on;
        allow 127.0.0.1;
        deny all;
    }

    location = /dashboard.html {
        root /usr/share/nginx/html;
    }
}
```

Input — the dashboard, requested on the node itself:

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8089/dashboard.html
```

Output:

```text
200
```

Opened in a browser, that page is the live cockpit: connections, requests, server zones, upstreams and caches as they are right now — the same API data, drawn. It holds no history; the moment is all it shows.

Input — the API's own index, on the node:

```bash
curl http://127.0.0.1:8089/api/9/
```

Output:

```json
["nginx","processes","connections","slabs","stream","http","resolvers","ssl","license","workers"]
```

The benefit: one address gives the node's whole live state in dashboard form — more than 100 metrics behind those ten endpoints: connections, SSL, upstreams, caches, zones, licence. It is the same data the dashboard draws, and the same door every keyval write in the sections above went through.

Input — the same port, asked from another machine:

```bash
curl http://10.40.1.185:8089/api/9/
```

Output — the listener exists on localhost only, so the network never reaches it:

```text
curl: (7) Failed to connect to 10.40.1.185 port 8089 after 0 ms: Couldn't connect to server
```

## Before NIM: the nginx-sync implementation

The sections above record the decision — NIM is the only config writer, and nginx-sync is retired. This is the record of how nginx-sync itself was implemented and run before that transition, on the two-node HA pair behind the NLB (the pair's membership moved over time: primary 10.40.11.207 → peer 10.40.12.102 at first; after 207 was terminated, 102 was promoted to primary and 10.40.1.185 became the replacement peer).

**Staging, air-gapped:** on the bastion, `apt-get download nginx-sync rsync`; the .debs were copied to both nodes and installed locally — `nginx-sync` and `rsync` on the primary, `rsync` alone on the peer.

**Trust:** nginx-sync runs as root over SSH (port 22) — it transfers files, runs `nginx -t` remotely and reloads. The peer's security group allowed port 22 only from the primary's private IP (/32). The primary's root key (`/root/.ssh/id_rsa`) was placed in the **peer's** `/root/.ssh/authorized_keys`, restricted with a `from="<PRIMARY_IP>"` prefix; `permitrootlogin` and `pubkeyauthentication` were verified with `sshd -T`, and a non-interactive `ssh -o BatchMode=yes root@<PEER_IP> hostname` proved the path. The trap we recorded: Ubuntu populates `/home/ubuntu/.ssh/authorized_keys` by default, but nginx-sync runs as root — the key belongs in `/root/.ssh` on the peer, not in the ubuntu user's file and not on the primary itself.

**Configuration** — `/etc/nginx-sync.conf` on the primary:

```bash
NODES="10.40.1.185"
CONFPATHS="/etc/nginx/nginx.conf /etc/nginx/conf.d"
EXCLUDE="default.conf"
```

Node-specific files stay out of CONFPATHS on purpose: `stream.conf` holds each node's own zone_sync peer target, so syncing it would break the pair it is meant to keep identical.

**Workflow:** back up `/etc/nginx` on both nodes first (`tar -czf /tmp/nginx-backup-$(date +%F-%H%M).tar.gz /etc/nginx`); compare drift with `nginx-sync.sh -C -d`; push with `nginx-sync.sh` — it syncs the files, validates remotely with `nginx -t`, and reloads the peer. The failure path was tested deliberately: an invalid directive in a `broken_test.conf` on the primary made the remote `nginx -t` reject the push, nginx-sync aborted the reload, and the peer kept serving its previous valid configuration uninterrupted; removing the file and re-running restored zero diffs.

**Lessons recorded:** nginx-sync halts in its prerequisite checks if `/etc/nginx-sync.conf` is missing, has CONFPATHS commented out, or carries CRLF line endings. When the original primary (207) was terminated before a push, the drift diff showed the shared files it had modified (`backend.conf`, `compress.conf`, `https.conf`, `rate-limit.conf`, `static.conf`, `nginx.conf`) and the files that existed only on it — the surviving node (102) was promoted and paired with 185. And the closing rule, which the NIM decision above follows: when NIM becomes the configuration manager, nginx-sync must be retired — two writers on the same files cannot coexist.

## NIM

### How we installed NIM, air-gapped

We installed NIM on the backend host, 10.40.13.118, on 2026-11-30, using F5's disconnected bundle script — the air-gapped route. The bastion was only the staging point; the install itself ran on the backend host.

Step 1 — we checked the prerequisites on the target. The script needs 13 OS packages present before it runs (libc6, libcrypt1, libpcre2-8-0, libssl3, zlib1g, lsb-base, openssl, rsyslog, systemd, tar, lsb-release, gawk, libcap2-bin). Anything missing had to arrive as a .deb through the bastion — `lsb-base` was the one we ferried. (One false alarm from that check: `libssl3` showing MISSING is the renamed `libssl3t64` package, not a real gap.)

Step 2 — we staged the bundle on the bastion and prepared the repo certificate and key. The script copies the files given to `-c`/`-k` into `/etc/ssl/nginx/`, so pointing it at the originals failed — it was copying each file onto itself:

```bash
sudo bash install-nim-bundle.sh -c /etc/ssl/nginx/nginx-repo.crt -k /etc/ssl/nginx/nginx-repo.key -m offline
# cp: '/etc/ssl/nginx/nginx-repo.crt' and '/etc/ssl/nginx/nginx-repo.crt' are the same file
```

The fix was to hand it copies from /tmp:

```bash
sudo cp /etc/ssl/nginx/nginx-repo.crt /tmp/nginx-repo.crt
sudo cp /etc/ssl/nginx/nginx-repo.key /tmp/nginx-repo.key
```

Step 3 — we ran the script on the backend host, in offline mode, with the target distribution specified in the command:

```bash
sudo bash install-nim-bundle.sh -c /tmp/nginx-repo.crt -k /tmp/nginx-repo.key -m offline -d ubuntu24.04
```

The `-d` value cost us two attempts first: `ubuntu24.04(noble)` — copied from the script's own `-l` list — broke bash on the parenthesis, and quoted, the script rejected it; it takes the plain ID, `ubuntu24.04`. The script installed three things: NGINX Open Source as NIM's own front-end, NIM itself, and ClickHouse.

Step 4 — we verified on the host:

```bash
curl -sk https://127.0.0.1/
```

Output: `302` — the front-end redirecting to the UI, which is the healthy answer. We reached the UI through the tunnel (`https://192.168.239.132:8443/`) and logged in as `admin` with the password the installer generated.

### Installing the Agents and connecting them

The next step was the NGINX Agent on each node — NIM manages nothing until an instance phones home.

Our first attempt was wrong: we installed the Agent from the public pkgs.nginx.com repository and got Agent 3.12.5, which talks to NGINX One Console, not to a self-hosted NIM — it could never register. We purged it:

```bash
sudo apt purge -y nginx-agent
```

The correct source is NIM itself. On each node we installed the Agent from the NIM host:

```bash
curl -k https://10.40.13.118/install/nginx-agent | sudo sh
```

The `-k` is for NIM's self-signed front-end certificate. The script adds NIM as the apt repository, installs the Agent version paired with this NIM (2.47.3), and writes NIM's address into the Agent config from the download URL itself. We did node 2 (10.40.12.102) first, on 2026-11-30, and 10.40.1.185 after it (enrolled 2026-12-01).

The connection runs one way: the Agent dials out to NIM on port 443 (gRPC over TLS) and NIM never dials the nodes. Each instance appeared on NIM's Instances page once its Agent connected, and we placed both in the instance group `barq-instances`.

### Usage reporting and mTLS between the Agent and NIM

**Usage reporting — the implementation steps.** Each Plus instance reports its usage to NIM through the `mgmt` block in `nginx.conf`. `ssl_verify` is on by default in the management module, so the block needs NIM's CA to trust and the name NIM's certificate carries (`manager-server`).

Step 1 — copy NIM's CA (`/etc/nms/certs/ca.pem` on the NIM host) to each node, as `/etc/nginx/ssl/nim-ca.pem`.

Step 2 — set the `mgmt` block in `nginx.conf` on each node:

```nginx
mgmt {
    usage_report endpoint=10.40.13.118;
    ssl_verify on;
    ssl_trusted_certificate /etc/nginx/ssl/nim-ca.pem;
    ssl_name manager-server;
}
```

Step 3 — test the config and reload, on each node:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

**mTLS between the Agent and NIM — the implementation steps.** NIM ships with mTLS built in but switched off.

Step 1 — on the NIM host, in `/etc/nginx/conf.d/nms-http.conf`: uncomment the `ssl_client_certificate` line and the two `auth_request /check-agent-client-cert;` lines, and set `ssl_verify_client optional;` — not `on`, which would demand a certificate from browsers too; the `auth_request` check enforces the certificate on the Agent's paths only:

```nginx
ssl_client_certificate /etc/nms/certs/ca.pem;
ssl_verify_client optional;
```

Step 2 — create one certificate per Agent, signed by NIM's own CA (the CA in `/etc/nms/certs/` on the NIM host; its key never leaves that host): generate a private key, build a CSR with the agent's name as CN — `agent1` for 10.40.12.102, `agent2` for 10.40.1.185 — and sign it with the CA with clientAuth usage.

Step 3 — on each node: install the certificate, the key and a copy of the CA under `/etc/nginx-agent/`, the key readable only by root; add an `/etc/hosts` entry naming 10.40.13.118 `nim.local`; and set the Agent's `tls:` block, with verification on:

```yaml
server:
  host: nim.local
tls:
  enable: true
  skip_verify: false
  ca: "/etc/nginx-agent/nim-ca.pem"
  cert: "/etc/nginx-agent/agent1.crt"
  key: "/etc/nginx-agent/agent1.key"
```

(agent2's block on 185 is the same shape, with its own cert and key.)

Step 4 — restart the Agent on each node:

```bash
sudo systemctl restart nginx-agent
```

Both parts are implemented and verified working on both nodes: usage reporting healthy on each instance, and each Agent connected under enforcement — CONNECT_OK.

### Making Plus metrics flow into NIM

With the Agents connected, NIM's metrics were still empty: Agent v2 silently ignores a config block written in the v3 format, which is what we had. The fix was one line inside the existing `nginx:` section of `/etc/nginx-agent/nginx-agent.conf` on each node:

```yaml
nginx:
  api_url: "http://127.0.0.1:8089/api"
```

The line went into each node's Agent config, and both instances' Plus metrics flow into NIM. We verified it with NIM's own analytics: a query for the sum of `plus.http.request.count` on 185 returned exactly 30 — the 30 test requests we had just made — and the series carried `instance_group: barq-instances`, proving the data arrived under the right group. (The older stub_status metrics stay blocked by a certificate name mismatch, and are redundant once the Plus metrics flow.)

### The options we found

- **NIM's own front-end: OSS or Plus.** There are two NGINXes in a NIM deployment — the one fronting NIM's own UI and API on the NIM host, and the managed data-plane instances. For the front-end, the disconnected script installs NGINX Open Source, and that is the only choice in disconnected mode: NGINX Plus is not supported there. A Plus front-end exists only through the manual installation process — the same manual route you would take to pin a specific older NIM version. We took the script and the OSS front-end; Plus on the NIM host would only have bought Plus features for NIM's own web page. The managed nodes are unaffected either way: NIM manages our two Plus instances through the Agent regardless of what fronts its UI.
- **ClickHouse: installed, or skipped for lightweight mode.** The script installs ClickHouse unless you choose to skip it. ClickHouse is NIM's memory for metrics — the river of numbers every instance reports lives there, and NIM's dashboards and graphs are windows into it. Skipping it gives lightweight mode: config management without the metrics history. We installed it.
- **What NIM manages.** NIM centrally manages both NGINX OSS and NGINX Plus instances; here it manages the two Plus nodes, over the one-way Agent link described above.
- **HA for NIM.** F5's documented option is an active-passive pair: two NIM servers (two only — three or more are not supported, and active-active is not supported), `keepalived` holding a virtual IP that always points at the active instance, a shared NFS both servers can access, and health checks that move the VIP to the standby when the active fails. Our state: not deployed — NIM runs as a single instance on the backend host, and the high availability in this lab lives at the NGINX Plus layer (zone sync between the nodes, one instance group in NIM, a load balancer in front).

### Found, but not tested — out of scope for this lab

While installing, we found these NIM features in the documentation. None of them are tested, and none are in this lab's scope:

- Installing NIM with Docker, instead of the bundle script on a host.
- Installing NIM on Kubernetes with Helm.
- Infrastructure as code with Ansible — installing and configuring NIM through the NGINX Ansible collection.
- Integration with a key vault — HashiCorp Vault as NIM's secret store, instead of its built-in one.
- Third-party forward proxies — NIM routing its own outbound traffic (licence and telemetry) through a forward proxy.

### The metrics configuration lives in NIM

- We added `prometheus-metrics.conf` to NIM's staged group config for `barq-instances`, not only on the nodes — so a NIM publish carries the metrics server instead of deleting it, the way a publish deleted the local-only DoS config from 102.
- We adapted the file for group publishing: it listens on the port only, with no node IP. One group config lands on both nodes, and a `listen 10.40.1.185:9113` line would fail to bind on 102 and break its publish. The allow list, identical on both nodes, is what restricts access.
- The `load_module` line for the njs module stays in each node's `nginx.conf`: it is per-node plumbing that must exist before the staged file can load, and each node received it with its packages.

### NIM becomes the only config writer

On 2026-12-01 we made the decision the rest of the work follows: we retired the nginx-sync script, and from the first publish onward NIM is the only writer of configuration on the nodes. That does not replace zone sync — NIM publishes config files, and the runtime state inside the zones still replicates between the nodes through zone sync inside NGINX Plus itself, which NIM does not do.

### Two different syncs: config files vs zone state

Config sync and zone sync sound like the same job. They move different things, and this lab uses each for what it actually moves.

**Config sync — the nginx-sync script.** It copies *files*: the whole of `/etc/nginx` from one node to the others, over SSH/rsync, one-way from a primary, run by hand. Config files, certificate files and `license.jwt` all travel this way. It knows nothing about the live data inside the zones — it cannot move a keyval pair. We retired it: NIM's publishing does this job now (below).

**Zone sync — inside NGINX Plus.** It replicates *runtime state*: the contents of the shared zones (the keyval pairs) between the instances, over its own TLS channel (port 12345), full mesh with no master. Adds and updates (POST through the API) land on the peer in about a second. Deletes do not cross. It moves no files at all.

**Why deletes don't cross — and the restart trap.** Zone sync works by the nodes exchanging the entries they hold, each with its timestamp; there is no "deleted" message in that exchange, so a pair deleted through the API is deleted only on the node that received the DELETE. The peers keep their copy until the zone's `timeout` runs out and the pair ages away by itself — the timeout is the only removal mechanism zone sync has. And if the node that deleted the pair restarts (or reconnects) *inside* that timeout window, the state merge on rejoin pulls the pair back from a peer that still holds it: the deleted key resurrects. The safe way to retire a pair is to let the timeout expire on all nodes before restarting any of them.

So the split in this lab: **NIM publishes the files; zone sync replicates the state.** Neither replaces the other.

### The publish behavior we confirmed

- Publishing in NIM does not merge. A staged config is a full snapshot of the group's file set, and publishing replaces the target's configuration with that snapshot — F5's own wording is that existing configs are overwritten and replaced.
- Two people working in two different staged configs for the same group therefore do not combine their work: whoever publishes last wins, and the earlier work survives only inside its own staged draft, to be re-applied by hand. Two people editing the same staged config are writing in one shared draft.
- The working discipline that follows: one staged config per group as the shared draft; before publishing, make sure the draft is based on the group's current config; after a colleague publishes, refresh your draft from the group before publishing yours.

### The NIM-direct metrics route we checked and closed

- We tested whether the monitoring could take the metrics from NIM itself, since NIM already collects them: `curl -sk https://10.40.13.118/metrics/` from a node returned 404, and a grep of `/etc/nginx/conf.d/nms-http.conf` on the NIM host showed no Prometheus endpoint — only an `/install` location for the `nginx-plus-module-metrics` package — the Plus advanced-metrics module. That package feeds API Connectivity Manager, its own documentation says it is not required or necessary for NGINX Instance Manager, and we did not install it; it is not a metrics endpoint.
- NIM 1.x exposed collected metrics at `/metrics/`; NIM 2.x removed it. For a NIM-managed fleet, the per-node endpoint is the route that exists.

## Prometheus and Grafana — the steps we made

The monitoring stack we added on top: F5's own Prometheus module on each Plus node, with Prometheus and Grafana on the backend host (10.40.13.118) as systemd services. ELK and Loki we deferred — the backend host is a 4 GB t3.medium already running NIM, ClickHouse and the Node apps.

### On the nodes — the F5 Prometheus module

Step 1 — on the bastion, download the two packages matched to our Plus build (37.3): `nginx-plus-module-prometheus 37.3+37.2.0.1-1~noble` and the `nginx-plus-module-njs 37.3+1.0.2-1~noble` it depends on. Ferry both to each node and install. (On 185 we first repaired a pre-existing libpython pair — `libpython3.12t64` at 0.17 against the stdlib at 0.18 — by installing the 0.18 .deb over it.)

Step 2 — on each node, add the njs module to `nginx.conf`. The package ships only a script (`prometheus.js`); the module is not auto-loaded:

```nginx
load_module modules/ngx_http_js_module.so;
```

Step 3 — add the metrics server to NIM's staged group config, so a publish carries it, and publish — with `js_import /usr/share/nginx-plus-module-prometheus/prometheus.js;` and `subrequest_output_buffer_size 32k;` in the http context:

```nginx
server {
    listen 9113;
    allow 127.0.0.1;
    allow 10.40.13.118;
    deny all;

    location /api {
        internal;
        api write=off;
    }

    location = /metrics {
        js_content prometheus.metrics;
    }
}
```

The listen line carries no node IP — one group config must bind on both nodes; the allow list is what restricts access.

Step 4 — verify on each node:

```bash
curl -s http://127.0.0.1:9113/metrics
```

Both nodes answer with the `nginxplus_` series: connections, requests, server zones, upstreams, caches, limit zones, zone sync, licence.

### On the backend host — Prometheus and Grafana as services

Step 1 — on the bastion, download the tarballs and verify their checksums: Prometheus 3.16.0 and Grafana 13.3.2 (linux-amd64). Ferry both to 10.40.13.118.

Step 2 — Prometheus: create the `prometheus` user, install the binaries to `/usr/local/bin`, write `/etc/prometheus/prometheus.yml` with a `nginx-plus` job scraping `10.40.1.185:9113` and `10.40.12.102:9113`, check it with `promtool check config`, and run it as the `prometheus.service` systemd unit on port 9090. All three targets — Prometheus itself and both nodes — report up.

Step 3 — Grafana: unpack to `/usr/local/grafana`, create the `grafana` user, config at `/etc/grafana/grafana.ini`, and run it as the `grafana.service` systemd unit. The port is `http_port` in `grafana.ini`; we run it on 3005 (3001 was already held by a Docker-published app port on this host).

Step 4 — in Grafana: add the Prometheus datasource (`http://localhost:9090`) and import the lab dashboard — 15 panels built on the module's real metric names (`nginxplus_http_requests_total`, the `nginxplus_server_zone_*` family, upstreams, caches, limit rejections, zone-sync nodes online, licence).
