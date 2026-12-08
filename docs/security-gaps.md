# Security gaps (risk register)

What is still insecure in TaskBoard, found by a small audit on the running kind cluster
(lesson 19, 2026-11-11). Each gap has the lesson that will fix it. Written down on purpose:
known gaps with a plan are **security debt**, not surprises.

| # | Gap | How I checked | Risk | Fixed in |
|---|-----|---------------|------|----------|
| 1 | Any Pod in any namespace can reach Postgres on port 5432 | `nc -zv db 5432` from a web Pod, and `nc -zv db.taskboard 5432` from a Pod in `default`: both `open` | 🔴 An attacker in any Pod can try to log into the database | Lesson 37 (NetworkPolicies) |
| 2 | ~~Postgres runs as **root**~~ ✅ **Fixed in v0.3 (lesson 26)** | `kubectl exec taskboard-db-0 -- id` → now `uid=70(postgres)` | Was 🔴: a bug in Postgres gave root inside the container, closer to the node | Lesson 26 ✅ (`runAsNonRoot`, UID 70, drop ALL). Lesson 38 makes the cluster enforce it |
| 3 | Every Pod carries a ServiceAccount token it never uses | `/var/run/secrets/kubernetes.io/serviceaccount/token` exists in the API Pod. `can-i get secrets` = `no` today | 🟠 A stolen badge is a free key to the API server, and one wrong RBAC rule later makes it powerful | Lesson 36 (RBAC, `automountServiceAccountToken: false`) |
| 4 | The cluster accepts privileged Pods | `kubectl run evil --privileged --dry-run=server` → `pod/evil created (server dry run)` | 🔴 A privileged Pod has almost the power of the node | Lesson 38 (Pod Security Standards), later Kyverno (lesson 93) |
| 5 | The DB password sits in the API's environment variables | `env \| cut -d= -f1` in an API Pod lists `POSTGRES_PASSWORD` | 🟠 Anyone who can `exec` into the API, or read a crash dump, sees it | Lessons 39 (Sealed Secrets), 95–96 (Vault + External Secrets), 100 (encryption at rest) |
| 6 | My own user is `cluster-admin` | `kubectl auth can-i '*' '*'` → `yes` | 🟠 A leaked kubeconfig = the whole cluster | Lesson 36 (RBAC) |
| 7 | ~~No HTTPS~~ 🟡 **Mostly closed in lessons 34–35**: prod **and dev** are HTTPS (cards from the local CA), plain HTTP only redirects, and **HSTS** (1 year) is on both. Still open: the hop door → Pod is plain HTTP, and **any namespace can get a card for any name** from the shared ClusterIssuers (`taskboard-ca`, `pebble`) | A `tcpdump` on Traefik's node read `password=hunter2` over HTTP and nothing over HTTPS; on the app's port it read the HTTPS password too. A redirect alone still let a login POST typed at `http://` cross in clear (Traefik `307`); with HSTS stored after one HTTPS visit, the client went straight to 443 and the spy had nothing. A Certificate for `taskboard.localhost` in an `intruder` namespace became `Ready` from `taskboard-ca` (lesson 34) and from `pebble` in ~33 s (lesson 35) | 🟡 Inside the cluster, a node-level spy still reads traffic; a rogue team can impersonate another team's host | Lesson 36 (RBAC on Certificates and IngressRoutes), 93 (Kyverno names rule), 104 (mesh: TLS inside) |
| 8 | Images are not signed, and the API has 5 HIGH CVEs accepted in v0.1 | Trivy scan (lesson 08). Nothing checks an image before it runs | 🟠 A swapped or old vulnerable image would run without a warning | Lessons 87, 90, 94 (CI gate, Cosign, verify signatures) |
| 9 | The database backups are on the **same laptop** as the data, and **not encrypted** (found in lesson 23) | `docker exec <node> sh -c 'zcat /var/local-path-provisioner/*_taskboard_db-backups/*.gz'` prints every task, with no password | 🔴 One theft, disk failure or ransomware takes the data and its backups. Anyone who reaches the node or mounts the PVC reads the whole database | Lesson 60 (Velero + MinIO: off-site, encrypted) |
| 10 | The backup Pod uses the database **owner's** password (found in lesson 23). ~~Runs as root~~ ✅ fixed in v0.3: UID 70 | `PGPASSWORD` comes from `db-secret` | 🟠 A backup only needs to read. A bug in this Pod could change or drop the data | Lesson 36 (least privilege: a read-only database user) |

## Attack path today

A bug in the web page → reach the database port (gap 1) → get into an API Pod → read the
password from `env` (gap 5) → log into Postgres. Each step is small, together they are a full
break-in (**lateral movement**). That's why the plan adds many small locks (**defense in depth**).

## Already locked ✅

- **Every** Pod runs as non-root with a fixed UID (api 10001, web 101, db and backup jobs 70), with `allowPrivilegeEscalation: false` and all Linux capabilities dropped (v0.3)
- The API can't rewrite its own code
- In prod, **every** container has a read-only root disk (`readOnlyRootFilesystem: true`, small `emptyDir` scratch folders only where the app must write): an attacker inside a Pod can't drop a file into nginx's config or change the app (v0.4)
- kube-linter checks what I ship: the prod overlay and the Helm chart have no findings (v0.4)
- web and api Pods are spread over both workers: one node down doesn't take TaskBoard down (v0.3)
- Images are pinned by digest (`name@sha256:...`), so a moved tag can't change what runs
- Every container has requests and limits, plus a LimitRange, so a DoS stays inside one container
- Probes heal a frozen container
- The DB password is random, Git-ignored (`secrets/`), and never typed on a command line
- Every Service is ClusterIP (or headless): nothing is open on my network, and the database has no door to the outside
- One front door (Traefik), with its dashboard only on an internal port, never on the public entrypoint (lesson 31)
- In prod, every answer carries security headers set at the door: `X-Frame-Options: DENY` + `frame-ancestors 'none'` (clickjacking tested: the browser refuses to frame prod, dev still frames), `nosniff`, `Referrer-Policy: no-referrer`, and the `Server: nginx/x.y.z` version line is removed (lesson 32)
- In prod, `/api` is rate-limited at the door (10/s per visitor, burst 20, then `429`): it slows brute force, scraping and runaway clients, not a large DDoS (lesson 32)
- Dev and prod use the **same** kind of route (Traefik IngressRoute) and the same headers Middleware: one way of routing to check, not two ([ADR-004](adr/004-ingress-or-gateway-api.md), revised in lesson 35). The Gateway API (lesson 33) and its side-door lock were removed with it
- Still open at the door: any namespace that may create an IngressRoute can claim **any** host name (nothing ties a team to its own names yet). Fixed by RBAC on who may create routes (lesson 36) and a Kyverno rule on hostnames (lesson 93)
- Still open at the door: a **full** CSP (needs TaskBoard's inline `<script>` moved to a file)
- **HSTS** on prod and dev (`Strict-Transport-Security: max-age=31536000`): after one verified HTTPS visit the client never sends plain HTTP to the site again, so a login typed at `http://` no longer crosses the network in clear (tested with `curl --hsts`, lesson 35)
- The ACME issuer `pebble` checks the ACME server's card with `caBundle`, never `skipTLSVerify`: a fake ACME server can't play the CA for cert-manager (lesson 35)
- Prod is served over **HTTPS** with a card from my own CA (cert-manager, renewed by itself: revision 1 → 2 watched live), and plain HTTP only gets a `302` redirect. A careful client (`--cacert`, never `-k`) refused a fake server with a self-signed card (lesson 34)
- The CA's private key stays in the `cert-manager` namespace (never on my PC, never in Git); the bootstrap self-signed issuer is a namespaced `Issuer`, not usable by apps; the lab CA is **not** added to Windows' trust store (lesson 34)
- Postgres is a StatefulSet with its own disk: the tasks survive a Pod restart
- A CronJob backs up the database every night to a separate volume, keeps 7 days, and fails loudly (`set -eo pipefail`)
- A restore-test Job proved that a backup can be loaded, with the backups mounted read-only
