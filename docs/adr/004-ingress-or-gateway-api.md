# ADR-004: Gateway API for new routes, prod keeps its IngressRoute for now

- **Status:** Accepted
- **Date:** 2026-12-02
- **Review again:** when HTTPS works (lesson 35)

## Context

TaskBoard has one front door, Traefik. Until lesson 33 it used two ways of routing:

- **dev**: a plain Kubernetes **Ingress**. The Kubernetes docs say Ingress is *frozen*: no new features.
- **prod**: Traefik's own **IngressRoute**, with two Middlewares (security headers, and a rate limit on `/api`).

The **Gateway API** is the new standard that replaces Ingress. It splits the work between two roles:

- the **platform team** owns the door: GatewayClass `traefik` + Gateway `traefik-gateway`, from `platform/traefik/values.yaml`;
- each **app team** writes its own `HTTPRoute`.

The door only takes routes from namespaces with the label `gateway-access=true`. Since lesson 33, dev runs on an HTTPRoute.

Three options were on the table: **A.** Gateway API for new routes while prod waits, **B.** everything on the Gateway API now, **C.** stay with Traefik's IngressRoute everywhere.

## Decision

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
