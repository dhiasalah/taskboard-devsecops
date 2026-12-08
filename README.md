# TaskBoard — a secure GitOps platform on Kubernetes

A tiny to-do app (web page + API + database) running on a secured,
automated Kubernetes platform that I am building from zero.

## Status
✅ v0.1: the app runs in containers.
✅ v0.2: the app runs on Kubernetes (a local kind cluster).
✅ v0.3: the database keeps its data on a disk, is backed up every night, and every Pod runs as non-root,
spread over 2 nodes. Known security gaps: [docs/security-gaps.md](docs/security-gaps.md).
✅ v0.4: the Kubernetes files are a Kustomize base with a `dev` and a stricter `prod` overlay (read-only root
disks, nightly backups), and the same app is also a Helm chart. Both pass kube-linter with no findings.
✅ v0.5: one front door (Traefik) for the whole cluster. Prod and dev answer over **HTTPS** with cards that
cert-manager makes and renews by itself, plain HTTP only redirects, and HSTS tells browsers to never come back
over plain HTTP. A local Let's Encrypt test server (Pebble) proves the ACME robot works, offline.

![Architecture](docs/architecture.svg)

## Run on Kubernetes
Needs Docker Desktop, `kind` and `kubectl`.

1. Make the private password file `secrets/db.env` once (it is Git-ignored), with one line:
   `POSTGRES_PASSWORD=<a long random password>`
2. Build everything (cluster, namespace, Secret, app) with one command: `.\scripts\up.ps1`
   (it applies the prod overlay: `kubectl apply -k k8s\overlays\prod`)
3. Open a tunnel: `kubectl port-forward -n taskboard svc/web 8080:80`, then open http://localhost:8080
4. Smoke test, in another terminal: `Invoke-RestMethod http://localhost:8080/api/health` → `ok 0.2`
5. Remove it all: `.\scripts\down.ps1`

`up.ps1` is safe to run again: a second run only says `unchanged`.

## Environments (Kustomize)
One recipe, a sticky note per environment. `k8s/base/` holds the 10 shared files (no namespace written in
them). Each overlay changes only what differs:

| Overlay | Namespace | What it changes |
|---------|-----------|-----------------|
| `k8s/overlays/dev` | `taskboard-dev` | 1 api, 1 web, label `environment=dev`, no backups: for trying a change first |
| `k8s/overlays/prod` | `taskboard` | label `environment=prod`, nightly backups, and `lock.yaml`: a read-only root disk on every container |

- See what an overlay would change, without changing anything: `kubectl diff -k k8s\overlays\prod`
- Dev needs its own Secret first: `kubectl create namespace taskboard-dev`, then
  `kubectl create secret generic db-secret -n taskboard-dev --from-env-file=secrets\db.env`, then
  `kubectl apply -k k8s\overlays\dev`
- Lint what you ship: `kubectl kustomize k8s\overlays\prod | kube-linter lint -` (no lint errors)
- Always `-k` on these folders, never `-f`.

## Front door (Traefik)
One front door for the whole cluster: the Traefik Ingress controller (chart `42.4.3`, pinned), installed with Helm
from `platform/traefik/values.yaml`. Every app Service stays `ClusterIP`; the dashboard is only on Traefik's
internal port, never at the front door.

1. Install it: `helm repo add traefik https://traefik.github.io/charts`, then
   `helm install traefik traefik/traefik --version 42.4.3 -n traefik --create-namespace -f platform\traefik\values.yaml`
2. Open both doors on your PC: `kubectl port-forward -n traefik svc/traefik 8080:80 8443:443`
3. Prod TaskBoard: **https://taskboard.localhost:8443**. Dev TaskBoard: **https://dev.taskboard.localhost:8443**.
   Both use a Traefik **IngressRoute** on the `websecure` entrypoint (`k8s/overlays/<env>/ingressroute.yaml`), with a card
   from the local CA. Plain HTTP on port 8080 only gets a `302` redirect to HTTPS. One way of routing for both:
   [ADR-004](docs/adr/004-ingress-or-gateway-api.md) (the Gateway API was tried in dev, then dropped).
   The middlewares (`k8s/overlays/<env>/middlewares.yaml`):
   - **security headers** on every answer: `X-Frame-Options: DENY` and `Content-Security-Policy: frame-ancestors 'none'`
     (no clickjacking), `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, no `Server:` version line,
     and **HSTS** (`Strict-Transport-Security: max-age=31536000`): after one HTTPS visit, the browser never uses plain HTTP
     for this site again, so a spy on the network has nothing to read;
   - prod only: a **rate limit** on `/api`: 10 requests per second per visitor (burst 20), then `429 Too Many Requests`.
4. Certificates: **cert-manager** `v1.21.3` (pinned, chart CRDs kept on uninstall), installed with
   `helm upgrade --install cert-manager jetstack/cert-manager --version v1.21.3 -n cert-manager --create-namespace -f platform\cert-manager\values.yaml --wait`.
   A small local CA (`platform/cert-manager/local-ca.yaml`: a self-signed Issuer → the CA Certificate `taskboard-local-ca` →
   the ClusterIssuer `taskboard-ca`) signs both cards (`k8s/overlays/<env>/certificate.yaml`: 90 days, renewed 15 days
   before the end). The CA's private key never leaves the `cert-manager` namespace; only its public `ca.crt`
   is handed out. Check like a careful visitor (no `-k`):
   `curl.exe --ssl-revoke-best-effort --cacert taskboard-ca.crt https://taskboard.localhost:8443/`
5. **ACME, the Let's Encrypt way, offline:** a local **Pebble** `2.10.3` (Let's Encrypt's own test server,
   `platform/pebble/pebble.yaml`, non-root, read-only) and the ClusterIssuer `pebble`
   (`platform/cert-manager/pebble-issuer.yaml`, Pebble's card checked with `caBundle`, never `skipTLSVerify`).
   cert-manager proves it holds the name with the HTTP-01 challenge, then gets the card by itself.
   For that, the cluster must find `*.localhost` names: `platform/coredns/coredns.yaml` adds one `rewrite` line that sends
   them to Traefik. Pebble forgets everything when it restarts (new root, no accounts), so TaskBoard's own cards stay on
   `taskboard-ca`; `pebble` is for trying ACME. Real Let's Encrypt comes with the Azure lessons.
6. Dashboard (staff only): `kubectl port-forward -n traefik deploy/traefik 9000:8080`, then http://localhost:9000/dashboard/

## Database backups
A CronJob (`k8s/overlays/prod/db-backup-cronjob.yaml`, prod only) dumps the database every night at 02:00 (Paris time) into its own
volume, and keeps 7 days of backups.

- Run a backup now: `kubectl create job --from=cronjob/db-backup backup-now -n taskboard`
- Prove the newest backup can be restored (into a scratch database, the real data is not touched):
  `kubectl apply -f jobs\restore-test.yaml`, then `kubectl logs job/restore-test -n taskboard`

Known limits: the backups live on the same machine as the data and are not encrypted yet
(see [docs/security-gaps.md](docs/security-gaps.md)).

## Install with Helm
The same TaskBoard is also packaged as a Helm chart in `charts/taskboard/` (chart `0.2.0`, app `0.2`).
It is secure by default: with no values at all, every Pod is non-root with all capabilities dropped and a
read-only root disk, every Service is internal, nightly backups are on, and the backup disk survives
`helm uninstall`. Backups can be switched off (`backup.enabled`) and their age set (`backup.keepDays`).

1. Make the namespace and the password Secret first (the chart never takes a password as a value):
   `kubectl create namespace taskboard-helm`, then
   `kubectl create secret generic db-secret -n taskboard-helm --from-env-file=secrets\db.env`
2. Install: `helm install taskboard charts\taskboard -n taskboard-helm`
3. Check it before installing, without touching the cluster: `helm lint charts\taskboard` and
   `helm template taskboard charts\taskboard -n taskboard-helm`
4. Lint it like a reviewer would: `kube-linter lint charts\taskboard` (no lint errors; the one ignored check
   has its reason written on the object)

## When something breaks
Run `.\scripts\status.ps1` first. It only reads: nodes, Pods, restarts with the last exit code, the Pods
behind each Service, and recent warnings. Then follow the [runbook](docs/runbook.md).

## Run with Docker Compose
1. Copy `.env.example` to `.env`, then change the password
2. `docker compose up -d`
3. Open http://localhost:8080

Images: [dhiasalah on Docker Hub](https://hub.docker.com/u/dhiasalah)

## Project structure
- `app/api/`: the Python API
- `app/frontend/`: the web page
- `docs/`: diagrams, design decisions, the [network plan](docs/network-plan.md) and the [runbook](docs/runbook.md)
- `k8s/base/`: the shared Kubernetes manifests (Deployments for web and api, a StatefulSet with its own disk for Postgres, Services, ConfigMap, LimitRange)
- `k8s/overlays/`: `dev` (small, no backups) and `prod` (read-only lock, nightly backup CronJob and its disk)
- `platform/traefik/`: my settings for the Traefik front door (Helm values)
- `charts/taskboard/`: the Helm chart (templates with holes + safe default values)
- `helm-test/`: values for the podinfo test release (learning Helm)
- `jobs/`: Jobs I run by hand, like the backup restore test
- `cluster/`: the kind cluster config (1 control plane + 2 workers)
- `scripts/`: helper scripts: `up.ps1`, `down.ps1`, and `status.ps1` (read-only first look)
- `docker-compose.yml`: starts everything
- `CHANGELOG.md`: what changed in each version

## Why this project
I am learning DevSecOps to become a DevSecOps engineer, and I learn best by building one real project from start to finish.

## Author
Ben Salah Mohamed Dhia, learning DevSecOps step by step. See JOURNEY.md.
