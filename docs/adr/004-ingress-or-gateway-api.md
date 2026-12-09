# ADR-004: Ingress or Gateway API? Traefik IngressRoute everywhere

- **Status:** Accepted (revised)
- **First decision:** 2026-12-02, option A (Gateway API for new routes, prod waits)
- **Revised:** 2026-12-08, option C (IngressRoute everywhere, Gateway API dropped). See "Revision 2026-12-08" at the end.

## Context

TaskBoard has one front door, Traefik. Until lesson 33 it used two ways of routing:

- **dev**: a plain Kubernetes **Ingress**. The Kubernetes docs say Ingress is *frozen*: no new features.
- **prod**: Traefik's own **IngressRoute**, with two Middlewares (security headers, and a rate limit on `/api`).

The **Gateway API** is the new standard that replaces Ingress. It splits the work between two roles:

- the **platform team** owns the door: GatewayClass `traefik` + Gateway `traefik-gateway`, from `platform/traefik/values.yaml`;
- each **app team** writes its own `HTTPRoute`.

The door only takes routes from namespaces with the label `gateway-access=true`. Since lesson 33, dev runs on an HTTPRoute.

Three options were on the table: **A.** Gateway API for new routes while prod waits, **B.** everything on the Gateway API now, **C.** stay with Traefik's IngressRoute everywhere.

## First decision (2026-12-02, replaced)

**Option A.**

- New routes use the Gateway API (`HTTPRoute`). Dev already does: `k8s/overlays/dev/httproute.yaml`. Its security headers come from the standard `ResponseHeaderModifier` filter.
- Prod keeps its IngressRoute and Middlewares (`k8s/overlays/prod/`) as they are.
- When HTTPS works (lesson 35), decide again for prod.

## Why

I first leaned towards C (IngressRoute everywhere), then chose A after comparing the options:

- **No risk to prod today.** Prod's headers and rate limit keep working exactly as tested in lesson 32.
- **Dev already works on the standard**, behind the side-door lock. Going back would undo working, tested work.
- **IngressRoute doesn't give prod an advantage.** A rate limit needs a Traefik-only line in both worlds (`ExtensionRef` to the same Middleware).
- **The Gateway API is the standard** that job postings and other tools are moving to. An IngressRoute only works with Traefik.

## What we give up

- **Two ways of routing live side by side** for a while (HTTPRoute in dev, IngressRoute in prod). Anyone reading the repo must know both.
- **Dev and prod differ more** than before, so a test in dev proves a bit less about prod.
- **An allowed namespace can still claim any host name** on the door. The label rule decides *who* may hang a route, not *which name*. That stays open until RBAC (lesson 36) and Kyverno (lesson 93).

## Security locks that come with this choice

- Only namespaces with `gateway-access=true` may hang a route on `traefik-gateway`. Others get `NotAllowedByListeners` and 404.
- Traefik obeys **only** `traefik-gateway`: `providers.kubernetesGateway.gateways: [traefik-gateway]`. Without it, any team could make its own "side door" Gateway and steal a path on another team's host. That was tested live in lesson 33, where the intruder's page answered `Name: EVIL`.
- A route can't point into another namespace without a **ReferenceGrant**, and only the target namespace's owner can write that grant. TaskBoard uses none.

## Revision 2026-12-08: option C

The first decision said: decide again when HTTPS works. In lesson 35 HTTPS worked on both kinds of route:
prod on its IngressRoute, dev on the Gateway API (a `websecure` listener with its own card, a `RequestRedirect`
on `web`, HSTS through the headers filter). Three options were on the table again:
**A.** keep it as it is, **B.** move prod to the Gateway API too, **C.** move dev back to an IngressRoute.

**Decision: option C.**

- Dev now uses the same kind of files as prod: `k8s/overlays/dev/ingressroute.yaml` (HTTPS on `websecure`,
  plain HTTP on `web` only redirects), `middlewares.yaml` (the same security headers as prod, HSTS included)
  and `certificate.yaml` (its own card `dev-taskboard-tls` from `taskboard-ca`, in `taskboard-dev`).
- The Gateway API is dropped from the cluster: Traefik's Gateway provider is off in `platform/traefik/values.yaml`,
  the Gateway `traefik-gateway` and the GatewayClass `traefik` are gone, the dev HTTPRoutes are deleted,
  `taskboard-dev` lost its `gateway-access=true` label, and the Gateway API CRDs (v1.6.3) are uninstalled.

### Why

My reason: I want to work with IngressRoute because I want to learn it first.
The Gateway API stays in my notes (lesson 33) for later.

### What we gain

- **One way of routing.** Dev and prod read the same way, so a test in dev proves more about prod
  (this was a cost of option A).
- **Fewer moving parts at the door:** no CRDs to keep up to date, no listener per host in the platform values.

### What we give up

- **The standard.** An IngressRoute only works with Traefik. Changing the front door later means rewriting
  every route. Job postings ask for the Gateway API more and more: I learned it in lesson 33 and can come back to it.
- **The two-hat split.** With the Gateway API the platform team owned the door and app teams only hung routes.
  With IngressRoutes, any team that can create one in its namespace can claim any host on Traefik's entrypoints.

### Security after the change

- The side-door lock (`gateways: [traefik-gateway]`) and the namespace badge are gone, because the Gateway API is gone.
  Their job (who may route which host) now falls to **RBAC** (lesson 36: who may create IngressRoutes) and a
  **Kyverno** rule on host names (lesson 93). Until then, any namespace can still claim any host name: written in
  `docs/security-gaps.md`, gap 7.
- Dev keeps everything the HTTPRoute gave it: HTTPS with a card from the local CA, plain HTTP only redirects (`302`),
  HSTS for one year, `X-Frame-Options: DENY`, `nosniff`, `no-referrer`, no `Server:` line. It also gains prod's
  `Content-Security-Policy: frame-ancestors 'none'`. Checked live with `curl.exe --cacert` (no `-k`).
