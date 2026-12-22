# NGINX Open Source Demo Lab - Implementation and Operational Benefits

## 1. Demo Lab Overview

This demo lab showcases **NGINX Open Source (`1.31.10`)** on **Ubuntu 24.04 LTS (`noble`)** inside an AWS VPC acting as a secure HTTPS reverse proxy, load balancer, caching and compression layer, and static web server.

> **Verification note (2026-11-26):** `1.31.10` is the current mainline release on nginx.org (the stable branch is `1.30.x`). Statements below were checked against official NGINX documentation and release notes and corrected where needed. Results from the follow-up test run (cache-only benchmark, rate limiting, `least_time`, Control API build check) are included.

### Lab Environment Topology

* **Bastion Host:** `10.40.1.63` (used for air-gapped package staging and `wrk` load testing)

* **NGINX Primary (`MASTER`):** `10.40.11.207` (Subnet A — active node)

* **NGINX Secondary (`BACKUP`):** `10.40.12.102` (Subnet B — standby node)

* **Backend Server:** `10.40.13.118`

  * Node.js instance 1: port `8081`

  * Node.js instance 2: port `8082`

  * Node.js instance 3: port `8083` (`backup`)

* **Public & Internal Listeners:** HTTPS on port `443`, static web server on port `8080`, internal health check on `127.0.0.1:8081`

## 2. Air-Gapped Installation

To demonstrate offline deployment in isolated subnets without direct internet access, NGINX packages were staged on the internet-connected bastion host (`10.40.1.63`) and copied to both NGINX lab instances.

### Bastion Staging (Input)

```bash
# 1. Import official NGINX signing key and add APT repository
curl -fsSL https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
  | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null

echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] https://nginx.org/packages/mainline/ubuntu $(lsb_release -cs) nginx" \
  | sudo tee /etc/apt/sources.list.d/nginx.list

sudo tee /etc/apt/preferences.d/99nginx >/dev/null <<'EOF'
Package: *
Pin: origin nginx.org
Pin-Priority: 900
EOF

# 2. Download package and copy to both offline NGINX nodes
sudo apt update
mkdir -p ~/Downloads/nginx && cd ~/Downloads/nginx
apt download "nginx=1.31.10-1~noble"

scp -i ~/.ssh/nginx-airgap-lab ~/Downloads/nginx/*.deb ubuntu@10.40.11.207:~/Downloads/nginx/
scp -i ~/.ssh/nginx-airgap-lab ~/Downloads/nginx/*.deb ubuntu@10.40.12.102:~/Downloads/nginx/
```

### Offline Server Installation & Verification (Input & Output)

**Input:**

```bash
cd ~/Downloads/nginx
sudo dpkg -i nginx_1.31.10-1~noble_amd64.deb
sudo systemctl enable --now nginx
nginx -v && sudo nginx -t
```

**Output:**

```text
nginx version: nginx/1.31.10
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### Operational Benefit

* Demonstrates repeatable, air-gapped installation of verified official NGINX packages (`1.31.10`) across isolated nodes without requiring outbound internet access.

## 3. SSL/TLS - Secure Traffic

NGINX terminates incoming HTTPS connections on port `443` before forwarding requests over the private VPC network to the Node.js backend.

* **Certificate & Key:** `/etc/nginx/ssl/nginx.crt` and `/etc/nginx/ssl/nginx.key`

* **Enabled Protocols:** `TLSv1.2` and `TLSv1.3`

### Operational Benefit

* Encrypts all client-to-proxy traffic in transit.

* Offloads TLS handshake and encryption overhead from the backend application instances onto NGINX.

## 4. Static Web Server (`static.conf`)

NGINX was configured on port `8080` to serve static HTML, CSS, JavaScript, images, and downloadable files directly from disk (`/var/www/lab/`).

### Configuration (`/etc/nginx/conf.d/static.conf`)

```nginx
server {
    listen 8080 default_server;
    server_name _;
    root /var/www/lab/default;
    index index.html;

    gzip on;
    gzip_min_length 256;
    gzip_types text/plain text/css application/json application/javascript application/xml image/svg+xml;

    error_page 404 /404.html;
    error_page 500 502 503 504 /50x.html;

    location /css/ { expires 7d; add_header Cache-Control "public"; }
    location /js/  { expires 7d; add_header Cache-Control "public"; }
    location /img/ { expires 30d; add_header Cache-Control "public"; }
    location /files/ { autoindex on; autoindex_exact_size off; }
    location /downloads/ { add_header Content-Disposition "attachment"; }

    # Block access to hidden dotfiles (e.g., .env, .git)
    location ~ /\. { deny all; }
}

server { listen 8080; server_name site1.lab.local; root /var/www/lab/site1; index index.html; }
server { listen 8080; server_name site2.lab.local; root /var/www/lab/site2; index index.html; }
```

### Verification Commands (Input)

```bash
curl -I http://10.40.11.207:8080/
curl -I -H "Host: site1.lab.local" http://10.40.11.207:8080/
curl -I -H "Host: site2.lab.local" http://10.40.11.207:8080/
```

### Operational Benefit

* Hosts multiple independent virtual sites (`default`, `site1.lab.local`, `site2.lab.local`) on a single port directly from disk without invoking Node.js (zero-copy `sendfile` applies only if `sendfile on;` is set in `nginx.conf`).

* Reduces repeat page-load requests via `7d` (CSS/JS) and `30d` (images) browser caching, enables controlled directory listings (`/files/`) and forced downloads (`/downloads/`), and blocks hidden dotfiles.

> **Verification note:** `expires 7d;` already emits `Cache-Control: max-age=...`, so combining it with `add_header Cache-Control "public";` may send two `Cache-Control` headers; check with `curl -I` on a CSS file and keep one mechanism if duplicated.

## 5. Load Balancing and Upstream Failover

Incoming proxy traffic is distributed across the Node.js instances using an `upstream` pool (`node_backend`) with shared worker memory (`zone node_backend 64k`) and `least_conn` routing.

### Upstream Configuration

```nginx
upstream node_backend {
    zone node_backend 64k;
    least_conn;
    server 10.40.13.118:8081 max_fails=2 fail_timeout=10s;
    server 10.40.13.118:8082 max_fails=2 fail_timeout=10s;
    server 10.40.13.118:8083 backup;
}
```

### Algorithm Verification Tests (Inputs & Outputs)

**Verification Command (Input):**

```bash
for i in {1..5}; do curl -s http://localhost | grep "Served by instance"; done
```

#### Test A: `ip_hash` (Session Persistence)

```nginx
upstream backend {
    ip_hash;
    server backend1.example.com:8081;
    server backend2.example.com:8082;
    server backend3.example.com:8083;
}
```

**Output:**

```html
<p>Served by instance: <span class="highlight">node-app-3</span></p>
<p>Served by instance: <span class="highlight">node-app-3</span></p>
<p>Served by instance: <span class="highlight">node-app-3</span></p>
<p>Served by instance: <span class="highlight">node-app-3</span></p>
<p>Served by instance: <span class="highlight">node-app-3</span></p>
```

#### Test B: `random`

```nginx
upstream backend {
    random;
    server backend1.example.com:8081;
    server backend2.example.com:8082;
    server backend3.example.com:8083;
}
```

**Output:**

```html
<p>Served by instance: <span class="highlight">node-app-1</span></p>
<p>Served by instance: <span class="highlight">node-app-2</span></p>
<p>Served by instance: <span class="highlight">node-app-1</span></p>
<p>Served by instance: <span class="highlight">node-app-3</span></p>
<p>Served by instance: <span class="highlight">node-app-3</span></p>
```

#### Test C: `random two least_conn` (Power of Two Choices)

```nginx
upstream backend {
    random two least_conn;
    server backend1.example.com:8081;
    server backend2.example.com:8082;
    server backend3.example.com:8083;
}
```

**Output:**

```html
<p>Served by instance: <span class="highlight">node-app-1</span></p>
<p>Served by instance: <span class="highlight">node-app-2</span></p>
<p>Served by instance: <span class="highlight">node-app-3</span></p>
<p>Served by instance: <span class="highlight">node-app-1</span></p>
<p>Served by instance: <span class="highlight">node-app-3</span></p>
```

#### Test D: Standby Server (`backup`)

```nginx
upstream backend {
    server backend1.example.com:8081;
    server backend2.example.com:8082;
    server backend3.example.com:8083 backup;
}
```

**Output:**

```html
<p>Served by instance: <span class="highlight">node-app-1</span></p>
<p>Served by instance: <span class="highlight">node-app-1</span></p>
<p>Served by instance: <span class="highlight">node-app-2</span></p>
<p>Served by instance: <span class="highlight">node-app-1</span></p>
<p>Served by instance: <span class="highlight">node-app-2</span></p>
```

#### Test E: `least_time header` (open source since 1.31.0)

```nginx
upstream node_backend {
    zone node_backend 64k;
    least_time header;
    server 10.40.13.118:8081 max_fails=2 fail_timeout=10s;
    server 10.40.13.118:8082 max_fails=2 fail_timeout=10s;
    server 10.40.13.118:8083 backup ;
}
```

`least_time header;` was configured in `node_backend` on `1.31.10`. The `random two least_time=...` form is rejected by `nginx -t` on this build:

```text
nginx: [emerg] invalid parameter "least_time=last_byte" in /etc/nginx/conf.d/backend.conf:3
nginx: configuration file /etc/nginx/nginx.conf test failed
```

Five requests to `https://10.40.11.207/` all returned `node-app-1` because they were served from the proxy cache, so the spread across backends under `least_time` was not visible with caching on.

> **Verification notes:**
>
> * Tests A-D use placeholder hostnames (`backend1.example.com`); the lab itself used `10.40.13.118:8081/8082/8083`.
> * nginx.org documents that `backup` cannot be combined with `hash`, `ip_hash` or `random`.
> * `ip_hash` returning one instance five times only shows persistence for a single client IP (it hashes the first three octets of an IPv4 address).
> * Test D shows `1, 1, 2, 1, 2`, which is not the strict alternation expected from default weighted round-robin with equal weights; other requests were probably interleaved. It shows that `8083` was not used while the primaries were up.
> * **New since this lab was designed:** `least_time` is open source from nginx `1.31.0` (HTTP and stream); see Test E.

### Verified Upstream Retry & Failover Log (Input & Output)

When backend port `8081` was stopped during the lab test, NGINX recorded a `502` connection failure and immediately retried the request against port `8082`:

**Input:**

```bash
curl -k -i https://localhost/rl
sudo grep '09:13:52.*GET /rl' /var/log/nginx/proxy_detailed.log
```

**Output:**

```text
127.0.0.1 [25/Nov/2026:09:13:52 +0000] "GET /rl HTTP/1.1" status=404 upstream_addr=10.40.13.118:8081, 10.40.13.118:8082 upstream_status=502, 404 request_time=0.002 upstream_response_time=0.001, 0.002 cache_status=-
```

### Operational Benefit

* Prevents any single Node.js worker from becoming overloaded under uneven request durations.

* Removes single-instance dependency through `proxy_next_upstream` retries and passive failover (`max_fails=2 fail_timeout=10s`) to standby port `8083`.

  The captured log shows the `8081` -> `8082` retry; `8083` is configured as the last-resort standby.

**Limitation:** NGINX Open Source relies on passive health checks (detecting failures from live client requests) rather than proactive background health probes.

## 6. Reverse Proxy Caching and HTTP Compression

To demonstrate how NGINX reduces backend load and network bandwidth, we tested local response caching (`node_cache`) and HTTP `gzip` compression (`compress.conf`) individually and together.

### Configuration Files

**Compression (`/etc/nginx/conf.d/compress.conf`):**

```nginx
gzip on;
  gzip_min_length 256;
  gzip_proxied any;
  gzip_vary on;
  gzip_comp_level 4;
  gzip_buffers 16 8k;
  gzip_types text/plain text/css application/json application/javascript;
```

**Key Cache Directives (`https.conf`):**

```nginx
proxy_cache node_cache;
proxy_cache_valid 200 1m;
proxy_cache_lock on;
proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
proxy_cache_background_update on;
proxy_cache_revalidate on;
proxy_cache_bypass $http_cookie;
proxy_no_cache $http_cookie;
```

> **Why Level 4 Was Chosen:** `gzip_comp_level` accepts `1`-`9` (default `1`); higher levels spend more CPU for smaller output. Level `4` was used for all compressed stages.

### Cache Header Verification (Input & Output)

**Input:**

```bash
curl -I -k https://10.40.11.207/
```

**Output:**

```text
HTTP/1.1 200 OK
Server: nginx/1.31.10
Content-Type: text/html; charset=utf-8
Content-Length: 1864
Connection: keep-alive
Vary: Accept-Encoding
X-Instance-Name: node-app-2
X-Cache-Status: HIT
```

> **Verification:** a request with `Accept-Encoding: gzip` while `gzip` was off returned `X-Cache-Status: HIT` and no `Content-Encoding` header, confirming the cache-only stage served uncompressed bytes. Plain `curl -I` sends no `Accept-Encoding`, so use `curl -sk -D - -o /dev/null -H 'Accept-Encoding: gzip' https://10.40.11.207/` to check compression.

### Benchmark Command & Captured Terminal Outputs

All lab benchmarks were executed from the bastion host (`10.40.1.63`) against `https://10.40.11.207/` using `wrk` with 4 threads and 200 concurrent connections (`10s` warm-up followed by a `60s` sustained run):

```bash
wrk -t4 -c200 -d10s -H "Accept-Encoding: gzip" https://10.40.11.207/
wrk -t4 -c200 -d60s --latency -H "Accept-Encoding: gzip" https://10.40.11.207/
```

#### Stage A Output: Baseline (Caching OFF, Compression OFF)

```text
Running 1m test @ https://10.40.11.207/
  4 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    28.83ms   41.61ms   1.04s    98.14%
    Req/Sec     2.01k   192.88     2.80k    85.70%
  Latency Distribution
     50%   23.13ms
     75%   28.55ms
     90%   36.26ms
     99%  155.98ms
  479910 requests in 1.00m, 0.95GB read
Requests/sec:   7995.10
Transfer/sec:     16.19MB
```

#### Stage B Output: Compression Only (`gzip` Level 4, Caching OFF)

```text
Running 1m test @ https://10.40.11.207/
  4 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    30.68ms   50.53ms 991.30ms   97.51%
    Req/Sec     2.04k   172.89     2.49k    77.25%
  Latency Distribution
     50%   22.84ms
     75%   27.41ms
     90%   36.81ms
     99%  283.00ms
  485930 requests in 1.00m, 482.22MB read
Requests/sec:   8092.90
Transfer/sec:      8.03MB
```

#### Stage D Output: Combined (`proxy_cache` + Tuned `gzip`)

```text
Running 1m test @ https://10.40.11.207/
  4 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    11.56ms    2.17ms 132.66ms   93.82%
    Req/Sec     4.33k   256.50     5.22k    89.07%
  Latency Distribution
     50%   11.39ms
     75%   12.20ms
     90%   12.78ms
     99%   15.48ms
  1033830 requests in 1.00m, 1.02GB read
Requests/sec:  17220.17
Transfer/sec:     17.42MB
```

#### Stage C Output: Cache Only (`proxy_cache` HIT, `gzip` off)

```text
Running 1m test @ https://10.40.11.207/
  4 threads and 200 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     6.26ms    3.90ms 207.67ms   98.03%
    Req/Sec     8.21k     1.06k   13.83k    91.90%
  Latency Distribution
     50%    5.99ms
     75%    6.47ms
     90%    7.18ms
     99%   15.12ms
  1958975 requests in 1.00m, 3.91GB read
Requests/sec:  32624.15
Transfer/sec:     66.74MB
```

An earlier Stage C capture (17,227 req/s, ~1,060 bytes per response) was taken with `gzip` still enabled and is superseded by this run.


### Summary Scorecard (60-Second Load Test)

| Metric | Stage A: Baseline (No Cache, No Gzip) | Stage B: Compression Only (`gzip` Level 4) | Stage C: Cache Only (`proxy_cache` HIT) | Stage D: Combined (`proxy_cache` + `gzip`) | Overall Impact (Baseline to Combined) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Throughput (Requests/sec)** | `7,995.10 req/s` | `8,092.90 req/s` | **`32,624.15 req/s`** | `17,220.17 req/s` | **+115.4% (2.15×, single-client test)** |
| **Total Requests (1 min)** | `479,910` | `485,930` | **`1,958,975`** | `1,033,830` | **+553,920 more requests** |
| **Transfer Rate (Bandwidth)** | `16.19 MB/s` | `8.03 MB/s` | `66.74 MB/s` | `17.42 MB/s` | **+7.6% total MB/s** (2.15× more requests at about half the bytes each) |
| **Wire Size per Response** | `~2,125 bytes` | `~1,040 bytes` | `~2,145 bytes` | `~1,060 bytes` | **-50.1% per response (~2× smaller)** |
| **Average Latency** | `28.83 ms` | `30.68 ms` | **`6.26 ms`** | `11.56 ms` | **-59.9% faster** |
| **P50 (Median) Latency** | `23.13 ms` | `22.84 ms` | **`5.99 ms`** | `11.39 ms` | **-50.8% faster** |
| **P99 (Tail) Latency** | `155.98 ms` | `283.00 ms` | **`15.12 ms`** | `15.48 ms` | **-90.1% lower tail latency** |

All figures are single 60-second runs from one bastion with one `wrk` client.

### Key Takeaways

* **Bandwidth Savings from Compression:** Enabling `gzip` alone cut outbound network transfer in half (`16.19 MB/s` $\rightarrow$ `8.03 MB/s`), directly reducing AWS data-transfer costs, though compressing every response on the fly increased tail latency (`283.00 ms` P99).

* **Eliminating Backend Load with Caching:** `proxy_cache` alone (Stage C, `gzip` off) took the same 200-connection test from `7,995` to `32,624 req/s` (4.1×), cut average latency by 78% (`28.83` -> `6.26 ms`) and P99 by 90% (`155.98` -> `15.12 ms`), with the same ~2.1 KB responses as the baseline.

* **Cost of Compressing Cache Hits:** adding `gzip` on top of the cache (Stage D) lowered throughput to `17,220 req/s` (-47%) while bytes per response halved (`~2,145` -> `~1,060`). NGINX's `gzip` module is an output filter that compresses each response as it is sent, and `proxy_cache` stores the response as the upstream returned it (uncompressed from Node.js), so every cache `HIT` is compressed again, which is the likely source of the throughput drop. The earlier "compress once on a `MISS`, serve pre-compressed bytes" explanation does not match this behavior. To compress once, have the backend return gzip so the cache stores it (check `Vary: Accept-Encoding` handling in your build), or pre-compress static files with `gzip_static`. Choose cache-only when CPU is the constraint and add `gzip` when egress cost matters.

## 7. Traffic Protection, Logging, and Monitoring

* **Rate & Connection Limiting:**

  * `/rl` enforces `5 req/s` per client IP (`burst=10 nodelay`), immediately rejecting excess requests with HTTP `429` (in a 30-request burst test, 12 were forwarded to the backend (which answered `404` for `/rl`) and 18 were rejected).

  * `/conn_limit` caps concurrent connections at `2` per client IP, returning HTTP `429` above the threshold.

  > **Verification note:** the model predicts 11 admitted (1 request + `burst=10`); the observed 12 is consistent with one extra token refilled at 5 r/s while the sequential loop ran. `429` is not the default: `limit_req_status` and `limit_conn_status` default to `503`, so the configuration sets `limit_req_status 429;` (and `limit_conn_status 429;` for connection limiting).
  >
  > ```text
  > $ for i in $(seq 30); do curl -sk -o /dev/null -w '%{http_code}\n' https://localhost/rl; done | sort | uniq -c
  >      12 404
  >      18 429
  > ```

* **Detailed Logging & Custom Errors:** Custom log format `proxy_detailed` (`/var/log/nginx/proxy_detailed.log`) records client IP, upstream address, upstream status, request duration, and cache status, while `proxy_intercept_errors on` serves custom `404` and `50x` pages.

* **Protected Monitoring (`/stub_status`):** Exposes real-time connection and request counters protected by HTTP Basic Auth (`/etc/nginx/.htpasswd`) and VPC CIDR allowlisting (`127.0.0.1`, `10.40.0.0/16`).

**Observed `/stub_status` Output:**

```text
Active connections: 1
server accepts handled requests
 215 215 214
Reading: 0 Writing: 1 Waiting: 0
```

**Limitation:** Rate-limit zones and `stub_status` counters are local to each NGINX instance and are not synchronized across both nodes. NGINX Plus can share rate-limiting state across a cluster (listed under state sharing in F5's feature comparison).

## 8. High Availability with Keepalived and Elastic IP

To demonstrate proxy-tier failover, we configured Active-Passive High Availability between `10.40.11.207` (`MASTER`, priority `101`) and `10.40.12.102` (`BACKUP`, priority `100`). Because AWS VPCs do not support VRRP multicast (and gratuitous ARP cannot move a VIP, per AWS's keepalived guidance), `keepalived` uses **VRRP Unicast** over Protocol `112` (permitted via a self-referencing Security Group rule) and an IAM Role with IMDSv2 to reassign the Elastic IP.

### Configuration Files (Inputs)

**1. NGINX Health Endpoint (`/etc/nginx/conf.d/health.conf` — Both Nodes):**

```nginx
server {
    listen 127.0.0.1:8081;
    location /nginx-health {
        access_log off;
        return 200 "healthy\n";
    }
}
```

**2. Elastic IP Failover Script (`/usr/local/bin/eip-failover.sh` — Both Nodes, `chmod 755`):**

```bash
#!/bin/bash
EIP_ALLOC_ID="eipalloc-xxxxxxxx"

TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
INSTANCE_ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id)
REGION=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/region)

/usr/local/bin/aws ec2 associate-address \
    --region "$REGION" \
    --instance-id "$INSTANCE_ID" \
    --allocation-id "$EIP_ALLOC_ID" \
    --allow-reassociation >> /var/log/keepalived-eip.log 2>&1
```

**3. Keepalived Configuration (`/etc/keepalived/keepalived.conf` — Primary `10.40.11.207`):**

*(Secondary `10.40.12.102` uses `state BACKUP`, `priority 100`, `unicast_src_ip 10.40.12.102`, and `unicast_peer { 10.40.11.207 }`.)*

```nginx
global_defs {
    script_user root
    enable_script_security
    vrrp_startup_delay 5
}

vrrp_script chk_nginx {
    script "/usr/bin/curl -sf http://127.0.0.1:8081/nginx-health"
    interval 2
    weight -20
    fall 2
    rise 2
}

vrrp_instance VI_1 {
    state MASTER
    interface ens5
    virtual_router_id 51
    priority 101
    advert_int 1

    unicast_src_ip 10.40.11.207
    unicast_peer {
        10.40.12.102
    }

    authentication {
        auth_type PASS
        auth_pass StrongSecret123
    }

    track_script {
        chk_nginx
    }

    notify_master "/usr/local/bin/eip-failover.sh"
}
```

> **Verification notes:**
>
> * keepalived uses only the first 8 characters of `auth_pass` (it logs "Truncating auth_pass to 8 characters"), so `StrongSecret123` is effectively `StrongSe`. PASS authentication is plaintext and was removed from VRRPv3, so treat it as a label rather than security; the self-referencing Security Group rule is the real control. Newer keepalived releases document an HMAC extension (`auth_hmac`).
> * Failover time has three parts: health-check detection (`interval 2`, `fall 2`, about 4 s), VRRP master-down detection when a node dies (3 x `advert_int` + skew, about 3 s), and the EC2 API re-association itself.

### Verification & Health-Check Recovery Log (Input & Output)

**Input:**

```bash
sudo journalctl -u keepalived -n 10 --no-pager
```

**Output:**

```text
Nov 25 11:59:21 ip-10-40-12-102 Keepalived_vrrp[6082]: Script `chk_nginx` now returning 0
Nov 25 11:59:23 ip-10-40-12-102 Keepalived_vrrp[6082]: VRRP_Script(chk_nginx) succeeded
Nov 25 11:59:23 ip-10-40-12-102 Keepalived_vrrp[6082]: (VI_1) Changing effective priority from 80 to 100
```

> The journal output above shows the health-check script recovering on the secondary (effective priority 80 -> 100); it does not include an Elastic IP failover event.

### Architectural Trade-Offs

* **AWS `keepalived` + Elastic IP (Demo Lab Setup):** Avoids extra load balancer costs, but leaves the standby node idle (Active-Passive) and cannot scale beyond two nodes. Re-association is not instant: NGINX's own AWS guide reports 5-6 s in most tests and HAProxy's AWS guidance says typically under 5 s, on top of detection time. Existing TCP connections are expected to drop because the address moves to another instance. F5 also notes that keepalived-based EIP HA is not covered by an NGINX Plus support contract.

* **AWS Network Load Balancer (NLB):** Recommended for production cloud deployments (AWS's own keepalived guidance says to evaluate NLB/ALB/GWLB or Route 53 first): distributes traffic Active-Active across multiple AZs and auto-scaling NGINX instances, at the cost of hourly/LCU NLB charges.

* **On-Premises `keepalived` + VIP:** Uses VRRP multicast and Gratuitous ARP, which AWS VPCs do not support. Failover is not inherently sub-second: the standby waits 3 x `advert_int` + skew (about 3 s with `advert_int 1`); faster only with a tuned (sub-second) advertisement interval.

## 9. Why NGINX Open Source Over Other Free Alternatives (and NGINX Plus)

### Why We Chose NGINX Open Source Over Other Free Tools

1. **All-in-One Edge Consolidation (Zero Extra Moving Parts):**
   In this single lightweight C binary (small RAM footprint), NGINX Open Source natively handles **TLS termination, reverse proxying, L7 load balancing, disk/RAM HTTP caching (`proxy_cache`), `gzip` compression, rate limiting, and static file serving**. Other free tools cover parts of this stack and often need a companion (e.g., HAProxy for load balancing plus a separate caching or web tier), although HAProxy now includes a small built-in RAM cache.

2. **Built-In High-Speed HTTP Reverse-Proxy Cache (`proxy_cache`):**
   Compared with **HAProxy** (built-in cache is RAM-only, sized for small objects, up to 4,095 MB per cache) or **Envoy** (its HTTP cache filter's reference in-memory storage is documented as work-in-progress and not for production in the doc versions checked), NGINX Open Source includes a production-grade shared-memory + disk cache with `proxy_cache_lock` (thundering-herd protection) and `proxy_cache_use_stale`—which delivered our **2.15× throughput jump (`17,220 req/s`)** and **90% tail-latency reduction (`15.48 ms`)**.

3. **Predictable Low Memory Footprint Under High Concurrency:**
   Compared with Apache's process/thread-per-connection models (prefork and worker; the event MPM narrows but does not remove the gap), NGINX's event-driven workers use less memory per connection.

4. **Battle-Tested Simplicity & Ecosystem Maturity:**
   Compared to **Envoy** (xDS-based configuration model) or **Caddy** (automatic HTTPS; built-in gzip/zstd encoding, Brotli via plugin), NGINX Open Source offers clean, declarative configuration files, official signed APT packages for air-gapped environments, and broad industry adoption.

### Free Open-Source Alternatives Matrix

| Capability | NGINX Open Source *(Chosen)* | HAProxy (Community) | Apache HTTP Server | Caddy | Envoy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Reverse Proxy & Load Balancing** | Yes (`least_conn`, `least_time` (1.31.0+), `random two`, `ip_hash`, `sticky` (1.29.6+)) | Strong L4/L7 LB (subjective) + **free active health checks** | Yes (`mod_proxy`) | Yes | Yes (cloud-native / service mesh) |
| **Built-In HTTP Disk/RAM Cache** | **Yes (`proxy_cache` + stale/lock)** | **Small, RAM-only** (`cache` section; up to 4,095 MB; small objects; no disk) | Basic (`mod_cache`) | No built-in proxy cache (third-party module) | Cache filter exists; reference in-memory store documented as work-in-progress |
| **Static Web Server Speed** | **Ultra-fast (`sendfile` + epoll)** | Not a web server | Good (RAM per connection depends on MPM) | Good (Go runtime) | Not designed as a static web server |
| **Memory Footprint (indicative)** | **Very low** | **Very low** | Depends on MPM (prefork highest; event MPM much lower) | Moderate (Go runtime) | Higher baseline |
| **Standout Advantage** | Best all-in-one proxy + cache + static server | Free active health checks & live stats page | `.htaccess` overrides & `mod_php` | Zero-config automatic HTTPS | Native Brotli/`zstd` & dynamic xDS APIs |

### NGINX Open Source vs. NGINX Plus (When to Upgrade)

| Area | NGINX Open Source | NGINX Plus |
| :--- | :--- | :--- |
| **Core Engine & Performance** | Full C event-driven engine (`proxy_cache`, `gzip`, `sendfile`, TLS 1.3, `least_conn`, `least_time` (1.31.0+), `random two least_conn`) | Built on the same open-source core (F5: Plus inherits OSS features). Plus 37.0 was based on OSS 1.29.8, so Plus can lag OSS mainline. |
| **Health Checks & Routing** | Passive health checks (`max_fails`); IP/key hashing; `least_time` (1.31.0+; the `random two least_time=...` form is rejected on 1.31.10); `sticky` cookie/route/learn and server `route`/`drain` (1.29.6+ per nginx.org; `sticky learn ... sync` stays Plus); upstream `resolve` (1.27.3+) | **Active out-of-band health checks** (`health_check`), **`slow_start`**, request **`queue`**, dynamic upstream changes via the API and `state` file, `ntlm` |
| **Compression & Media** | Built-in `gzip`; Brotli requires compiling third-party `ngx_brotli` from source | Official pre-built **`nginx-plus-module-brotli`** plus adaptive HLS/HDS streaming modules |
| **Authentication** | Basic Auth, IP ACLs, `auth_request` | Native **JWT validation (`auth_jwt`)**, **OpenID Connect** (`ngx_http_oidc_module`, commercial subscription) and SAML service provider |
| **Operations & Monitoring** | `nginx -s reload`, or from 1.31.5 the **Control API** (`/1/control/config`, `/1/control/processes`; unauthenticated, bind to a UNIX socket; the nginx.org `1.31.10` package is built with `--with-control-api`, confirmed with `nginx -V`); basic `stub_status` (7 values) | **Plus REST API** (zero-reload upstream changes, key-value store, 100+ metrics, dashboard), cache-purge API, state sharing (`zone_sync`) including rate limiting; the same Control API (Plus 37.0+) |

> NGINX Plus now ships as LTS (`PLS.37.0.x`) and Continuous Releases (37.1, 37.2 ...; 37.2 was released 2026-10-14) instead of the old `R` numbering. Some docs.nginx.com guide pages still label `least_time` and `sticky` as Plus-only; nginx.org's module reference and release notes were treated as authoritative, and `least_time` was confirmed on the lab's `1.31.10` nodes. A `sticky cookie` line can be checked the same way with `nginx -t`.

## 10. Overall Lab Summary

| Area | Operational Benefit Demonstrated |
| :--- | :--- |
| **Latency** | Cut average latency by **78%** (`6.26 ms`) and P99 tail latency by **90%** (`15.12 ms`) with `proxy_cache` alone; with cache plus `gzip` the figures are 60% (`11.56 ms`) and 90% (`15.48 ms`) |
| **Throughput** | Raised sustained HTTPS throughput from `7,995 req/s` to **`32,624 req/s`** (4.1×) with `proxy_cache`, and to `17,220 req/s` (2.15×) with cache plus `gzip` |
| **Bandwidth Cost** | Reduced wire payload size by **~50%** per response with `gzip` (`~1,060 bytes` vs. `~2,125 bytes`), at the price of roughly half the cache-only throughput |
| **Availability** | Upstream retry `8081` -> `8082` captured in the log; the `backup` server (`8083`), stale-cache serving and Active-Passive Elastic IP failover are configured |
| **Security & Control** | Enforced TLS 1.2/1.3, per-IP rate and connection limits (`429`), dotfile protection, and authenticated monitoring |
