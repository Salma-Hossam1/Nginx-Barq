# NGINX Gateway Fabric — the cloud cluster beside the lab

Date: 2026-12-09
Cluster: self-built Kubernetes on EC2 beside the lab VMs — control node 10.40.20.136 (kubeadm + CRI-O), working directory `~/ngf-lab`. NGF chart 2.9.1 with the Plus + F5 WAF data plane image. The lab NIM on 10.40.13.118 (NIM 2.25.1) serves as WAF policy source, usage-reporting endpoint and security-events destination.

## The install — the steps we made

Step 1 — Gateway API CRDs, v1.7.0 (the version paired with NGF 2.9.x). The kustomize remote-git route failed — `hit 27s timeout running 'git fetch'` — so we applied the direct file instead:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml
```

Step 2 — namespace and the two Secrets, from the MyF5 JWT: the registry pull secret `nginx-plus-registry-secret` (for `private-registry.nginx.com`, JWT as username, password literally `none`) and the licence secret `nplus-license` (from `license.jwt`), both in `nginx-gateway`.

Step 3 — Helm install (helm itself was installed from the official tarball first). WAF was **not** enabled globally — the plan was per-Gateway, for the separated-sheet test:

```bash
helm install ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric \
  --set nginx.image.repository=private-registry.nginx.com/nginx-gateway-fabric/nginx-plus-f5waf \
  --set nginx.plus=true \
  --set nginx.imagePullSecret=nginx-plus-registry-secret \
  --set nginx.usage.secretName=nplus-license \
  --set nginx.usage.endpoint=10.40.13.118 \
  --set nginx.usage.skipVerify=true \
  --set nginx.nginxInstanceManager.endpointHost=10.40.13.118 \
  --create-namespace -n nginx-gateway
```

`skipVerify` because NIM's certificate carries no `10.40.13.118` SAN — the same lesson as the VM agents. The single control-plane node had its taint removed (`kubectl taint nodes <node> node-role.kubernetes.io/control-plane:NoSchedule-`) so data planes can schedule on it.

Step 4 — verify: control plane pod 1/1 Running, cert-generator Completed (a normal one-shot), and the full `gateway.nginx.org` CRD family present, including `nginxproxies` and `wafpolicies`. The install creates the GatewayClass named `nginx` itself — we did not create one; our Gateways reference `gatewayClassName: nginx`.

Two files then defined the test rig: `waf-proxy.yaml` (an `NginxProxy` named `waf-enabled-proxy` with `spec.waf.enable: true`) and `gateway-waf.yaml` (a `Gateway` named `gateway-waf` referencing that sheet through `spec.infrastructure.parametersRef`), plus the cafe app (`cafe.yaml`: coffee Deployment + Service, HTTPRoute `/coffee` on gateway-waf). The data plane pod came up with all three containers — `nginx` (nginx-plus-f5waf:2.9.1), `waf-enforcer` (5.16.3), `waf-config-mgr` (5.16.3) — proving the registry path, the pull secret, and the separated-sheet mechanism: the sidecars exist because the sheet says so.

## Two install notes

**AppArmor blocked the reloads.** The data plane pod stuck at 2/3: the Agent wrote the config and `nginx -t` passed, but every reload failed with permission denied — CRI-O's AppArmor labeling split the pod's processes into different profiles (the host `dmesg` showed `apparmor="DENIED" operation="ptrace"` from nginx-agent), so the Agent could not signal the master. The fix was pod-level AppArmor **Unconfined**, set through the chart's `nginx.patches` in `ngf-patch.yaml` (an `allowPrivilegeEscalation: true` patch alone did not fix it). The trade-off: AppArmor mediation is off inside the data plane pods only — acceptable for this lab.

**Plus needs its path to NIM.** With the config applied, Plus stopped traffic processing because its usage reports to 10.40.13.118:443 timed out — the cluster had no network path to NIM. We opened NIM's security group to the cluster subnet (TCP 443; TCP 4317 added later for the security events), verified by NIM's 302 answering a curl from the cluster node, and the pod healed itself to 3/3 with no restart. On the VM lab NIM was always a network neighbor; in the cloud, both layers — the node's AppArmor and the cloud's security groups — had to be opened deliberately.

## WAF scope: per-Gateway first, then global

The per-Gateway start hit one snag: `gateway-plain` (no NginxProxy reference — the separation contrast) crash-looped, because the install-wide f5waf image's entrypoint prepares `/opt/app_protect/bd_config/`, but the control plane mounts the four app-protect `emptyDir` volumes (`app-protect-bundles`, `app-protect-config`, `app-protect-bd-config`, `app-protect-lock`) only into WAF-enabled data planes — on the plain pod that path sat on the read-only root filesystem and the entrypoint died. It needs the mixed setup to appear at all: WAF image everywhere, WAF enabled per-Gateway.

Two fixes were on the table: patch the four volumes/mounts into every data plane (keeping plain at 1/1), or enable WAF globally. We chose global: `nginx.config.waf.enable: true` in `ngf-patch.yaml`, alongside the volume patch (kept in the same file, mirroring the four volumes and mounts under their exact names) and the AppArmor patch. Applied with the same upgrade route:

```bash
helm upgrade ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric -n nginx-gateway --reuse-values -f ngf-patch.yaml
```

Both data planes then ran 3/3. Current state, stated plainly: **WAF is global** — the 1/1-vs-3/3 separation contrast is not the cluster's present state. Turning global back off should restore it, with plain surviving on the volume patch; that flip-back combination was skipped at our direction and is still unverified.

## The NIM credentials — a least-privilege user, and where NIM passwords live

For a `type: NIM` policy source, credentials are a must: `waf-config-mgr` authenticates to NIM's API to fetch the compiled bundle; there is no anonymous path. We created the least-privilege pair in NIM: role **`ngf-waf-reader`** (one permission — Instance Manager → Security Policies → READ) and user **`ngf-waf`** carrying only that role, with the credentials in the `nim-creds` Secret in `default`.

What we learned about NIM passwords the hard way: **the NIM UI never sets them.** Neither the Create nor the Update user form has a password field — under basic auth the UI record is identity and roles only, and the password lives in `/etc/nms/nginx/.htpasswd` on the NIM host, checked by NIM's front-end NGINX per request. It is set with F5's script (which ships non-executable, so it is run through `bash`; no restart needed):

```bash
sudo bash /etc/nms/scripts/basic_passwords.sh <user> '<password>'
```

A direct curl as `ngf-waf` to the policies API returned the policy list — `NginxDefaultPolicy` among them — proving the password and the READ grant both work.

## The WAFPolicy — policy from NIM, programmed

The first version of `wafpolicy.yaml` used an older schema shape and the API server rejected it (`strict decoding error: unknown field "spec.nim"`). The 2.9.x schema keeps everything under `spec.policySource`. We used NIM's built-in default policy directly — `policyName: NginxDefaultPolicy`:

```yaml
apiVersion: gateway.nginx.org/v1alpha1
kind: WAFPolicy
metadata:
  name: wafpolicy-nim
  namespace: default
spec:
  type: NIM
  targetRefs:
  - group: gateway.networking.k8s.io
    kind: Gateway
    name: gateway-waf
  policySource:
    insecureSkipVerify: true
    nimSource:
      url: https://10.40.13.118
      policyName: "NginxDefaultPolicy"
    auth:
      secretRef:
        name: nim-creds
    polling:
      enabled: true
      interval: 5m
```

After one correction — the first fetch returned 401 because the Secret's password did not match `.htpasswd` — the policy reached **Programmed: True**: the bundle was fetched from the lab NIM by waf-config-mgr and programmed into the gateway-waf data plane. The version worry did not materialize — NIM's compiler is the VM lab's 5.777.6 line while the enforcer is 5.16.3, and the bundle was accepted.

Input — the enforcement proof, through the gateway-waf NodePort (31055; gateway-plain is 32387, the coffee Service is ClusterIP 10.106.166.178):

```bash
curl -si "http://127.0.0.1:31055/coffee?id=1%27%20OR%20%271%27=%271"
```

Output — the F5 rejection page with support IDs `1993443967021612349` and (on the repeat) `1993443967021612859`. One quirk recorded: the status line showed `HTTP/1.1 200 OK` carrying the rejection body — the page and the support ID are generated by the enforcer and the request never reached the coffee app, so the block is proven despite the 200.

## Security Monitoring — the events reach NIM's dashboard

Enforcement is local; the dashboard is a separate pipeline with no backfill: enforcer → syslog to the Agent inside the pod (`localhost:1514`) → the Agent's OTel collector → gRPC to NIM on 4317 → the Security Dashboard. Three pieces were missing at first: no `securityLogs` on the WAFPolicy, NIM's OTel receiver off, and 4317 unverified.

NIM side (10.40.13.118): NIM must be 2.23+ (ours is 2.25.1); in `/etc/nms/nms.conf` set `collector_config: {enable: true}`; create `/etc/nms/otel-collector-config.yaml` with F5's published config (OTLP receivers on 4317/4318, batch + `secevt` processors, logs pipeline); `sudo systemctl restart nms`; confirm `ss -tlnp | grep 4317` listens. From the cluster node, `nc -vz 10.40.13.118 4317` succeeded — the security group passes it.

Cluster side: a `securityLogs` entry on the WAFPolicy, syslog destination `localhost:1514`. Three adjustments got the events flowing: the log profile had to be the NIM-fetched `secops_dashboard_f5_ngf` (the built-in `log_illegal` profile does not emit the 28-field secops CSV the Agent's collector requires, so events were dropped); fetching that profile bundle needs a READ grant on SECURITY-LOG-PROFILES that NIM 2.25.1's role editor does not expose anywhere, so — a deliberate lab exception, not the design — the `nim-creds` Secret now holds the NIM **admin** credentials instead of `ngf-waf`; and the Secret is re-read only on pod start, so the data plane took a `kubectl rollout restart deployment gateway-waf-nginx -n default` after the change.

Closed: the WAFPolicy reached Generation 3, **Programmed: True**, with both bundles (NginxDefaultPolicy + secops_dashboard_f5_ngf), and a fresh SQLi's new support ID was found in NIM's **Event Logs** — the pipeline is proven end to end. (The events found earlier in the dashboard during troubleshooting were VM-lab events, policy `nginx_lab_custom_policy` — not the cluster's.)

## Test — control-plane death

Input — baseline SQLi (rejected), then kill the brain:

```bash
kubectl scale deployment -n nginx-gateway ngf-nginx-gateway-fabric --replicas=0
kubectl get pods -n nginx-gateway
```

Output:

```text
No resources found in nginx-gateway namespace.
```

Input — with the control plane fully down, request the app and the attack again:

```bash
curl -s http://127.0.0.1:31055/coffee
curl -s "http://127.0.0.1:31055/coffee?id=1%27%20OR%20%271%27=%271" | grep -o "Request Rejected"
```

Output — coffee served normally (Server name `coffee-7b9578cff9-zxl48`), and the SQLi was still **Request Rejected**: the in-pod enforcer keeps working on the last valid config. Configuration is frozen while the control plane is down; traffic is not stopped. Scaling back to 1 brought a fresh control plane pod to 1/1 Running. Saved as presentation demo #9, from this real output.

## Test — Plus no-reload upstream updates

The data plane image has no `curl` or `wget`, so the Plus API (in-pod, port 8765 — the same port that serves `/dashboard.html`) was read through a port-forward and the node's own curl.

Input — baseline fingerprint, then scale the backend:

```bash
curl -s http://127.0.0.1:8765/api/9/nginx
curl -s http://127.0.0.1:8765/api/9/http/upstreams | grep -o '"server":"[^"]*"'
kubectl scale deployment coffee -n default --replicas=3
```

Output — baseline: `generation: 3`, `load_timestamp: 2026-12-09T12:53:08.899Z`, `pid: 1213`, one peer (`192.168.183.16:8080`). After scaling: **three peers** (`.16`, `.24`, `.25`) — and the fingerprint identical: generation still 3, same load timestamp, same pid 1213. Traffic rotated across all three coffee pods by Server name, and scaling back to 1 shrank the peer list to the original single peer the same way.

The verdict: EndpointSlice changes are written into NGINX through the Plus API with zero reloads — the Kubernetes-automated form of the mechanism the VM canary drives by hand over SSH. Saved as presentation demo #10, from this real output.

## Test — cache at the gateway

The opening question was whether NGF has caching at all. It has **no cache CRD** — no CachePolicy exists. The only door is a governed snippet, and snippets are disabled by default. The enable switch, verified from our own chart's values (2.9.1), is `nginxGateway.snippets.enable: true` — added to `ngf-patch.yaml` and carried in by the same helm upgrade route. The cache path was chosen from the pod itself: `/var/cache/nginx` exists there, group `nginx`, writable.

The filter (`cache-filter.yaml`) — one snippet declares the zone in the `http` context, one uses it in the route's location context:

```yaml
apiVersion: gateway.nginx.org/v1alpha1
kind: SnippetsFilter
metadata:
  name: coffee-cache
  namespace: default
spec:
  snippets:
  - context: http
    value: "proxy_cache_path /var/cache/nginx/coffee levels=1:2 keys_zone=coffee_cache:10m max_size=50m inactive=5m use_temp_path=off;"
  - context: http.server.location
    value: |
      proxy_cache coffee_cache;
      proxy_cache_valid 200 30s;
      add_header X-Cache-Status $upstream_cache_status;
```

referenced from the coffee HTTPRoute as an `ExtensionRef` filter. First result: `X-Cache-Status: MISS` on every request, each with a **different** Request ID — the cache answered but stored nothing, because the backend forbids caching: its response carries `Cache-Control: no-cache` and an `Expires` one second *before* its own `Date`. One line added to the location snippet — `proxy_ignore_headers Cache-Control Expires;` — and `proxy_cache_valid` governs instead:

Input:

```bash
curl -si http://127.0.0.1:31055/coffee | grep -iE "x-cache-status|Request ID"
curl -si http://127.0.0.1:31055/coffee | grep -iE "x-cache-status|Request ID"
```

Output:

```text
X-Cache-Status: MISS
Request ID: a1cf364e17d99d591d2f377499fd439c
X-Cache-Status: HIT
Request ID: a1cf364e17d99d591d2f377499fd439c
```

The same Request ID on the HIT: the backend never saw the second request. Cache at the gateway works — through raw NGINX configuration under governance, not through a policy resource. Saved as presentation demo #11, from this real output.

## What NIM is to NGF — and what it is not

- NIM **cannot manage** NGF: no publish, no staged config, no instance group for data planes. The Gateway API resources are the source of truth; the control plane translates them and pushes config to the Agent v3 in each data plane pod over gRPC. F5's own wording: the integration "provides visibility only" and "supports security event export only."
- NIM does **not** show NGF Plus dashboard or `plus.*` analytics. The Plus dashboard for a data plane lives inside its pod on port 8765 (port-forward); the fleet metrics view is Prometheus on 9113 with ServiceMonitor discovery, plus Grafana.
- NIM's three real roles here: WAF **policy source** (it compiles the bundles NGF fetches), **Security Monitoring destination** (the events pipeline above), and **usage-reporting endpoint** for the Plus licences.
- **App Protect DoS does not exist in NGF** — no DoS image, sidecar or policy. The only DoS-flavoured tools inside NGF are RateLimitPolicy and AccessPolicy: static limits, no behavioral learning, no Protected Objects, no Arbitrator.

## The separation — and the AI edges we did not test

The split this cluster runs on: one control plane Deployment watches the Kubernetes API (Gateways, HTTPRoutes, policies, Services, EndpointSlices, Secrets), and for each Gateway it creates a dedicated data plane Deployment in that Gateway's namespace, translates the resources into NGINX configuration, and pushes it over gRPC to the NGINX Agent in each data plane pod. Each Gateway's tuning lives on its own `NginxProxy` sheet, so two Gateways never share a process, a config, or a failure — and the control-plane death test above is the separation proving itself: the data plane keeps serving and enforcing on its last valid config with the brain gone, and the brain can regenerate any data plane's config from the API at any time.

Because the data plane is NGINX taking orders, F5 can bolt new components onto its edges without changing how traffic flows through the middle. Two of them are in the 2.9.1 docs and examples but are **not tested** here — recorded from the documentation, not from our runs:

**F5 AI Guardrails (NGF 2.7+).** A `PayloadProcessor` policy — an inherited policy that targets a Gateway or an HTTPRoute, still marked experimental — makes the data plane offload LLM traffic sideways to an F5 AI Guardrails endpoint (F5-hosted or in-cluster) for inspection in both directions: prompts before they reach the model (prompt injection, jailbreaks, disallowed content — a block returns 403 before the model sees it) and responses before they reach the client (PII or IP leaking out of the model's output). A prompt too large to inspect in memory is blocked outright. With Guardrails on a route, NGF strips `Accept-Encoding` toward the backend, because the inspector cannot read a compressed response. The new edge is a real hop: every prompt and response pays a round trip to the inspector, and the Guardrails service becomes a dependency LLM traffic cannot flow without. AI Guardrails itself is F5's commercial service; the `PayloadProcessor` plumbing is NGF's, and works the same over an OSS or Plus data plane.

**The Gateway API Inference Extension — the Endpoint Picker.** Normally NGINX picks the upstream pod itself (round-robin, least connections). For self-hosted LLM backends the pods differ in which model is loaded, KV-cache pressure and queue depth, so with the extension enabled (the control-plane helm flag `nginxGateway.gwAPIInferenceExtension.enable=true`, plus the extension's CRDs) a route points at an `InferencePool` instead of a plain Service, and for each request NGINX asks the extension's **Endpoint Picker** service which pod should take it — answered from model-aware signals: the model named in the request, serving priority, load, cache state. That buys model-aware routing, serving priority for critical models, and gradual model rollouts. F5's own warning, recorded: NGINX talks to the picker over TLS with certificate verification off by default, because the picker cannot mount CA certificates yet.

## Still open

- **Request mirroring** — the mirror → canary rehearsal step; not done anywhere in this lab yet.
- **RateLimitPolicy key-change trap** — deliberately reproduce config updates silently stalling after a rule's key is changed in place; the fix is delete/recreate or change the zone size with the key.
- **The separation flip-back** — global WAF off, gateway-plain surviving 1/1 on the volume patch; skipped, unverified.
- **Least-privilege Secret** — restore `ngf-waf` in `nim-creds` if a NIM release exposes the SECURITY-LOG-PROFILES grant; until then the admin-credentials exception stands, recorded above.
- **Documented, not tested, not on the shortlist:** F5 AI Guardrails via `PayloadProcessor` (needs an F5 AI Guardrails endpoint) and the Inference Extension's Endpoint Picker — see the section above.
