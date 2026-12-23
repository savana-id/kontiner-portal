# Kontiner Portal: plan

A web portal for a Kontiner cluster.

## Decided

- The portal connects to the Kontiner **master through the SDK**
  (`github.com/savana-id/kontiner/sdk`).
- The frontend is **Svelte**.
- The UI components are **Bits UI**.

## Architecture (proposed)

The SDK is a Go package and the master only accepts mutual TLS with a client
certificate, so the browser cannot use either directly. A small Go backend sits
in between:

```
Browser (Svelte + Bits UI) --HTTPS/JSON--> Portal server (Go + SDK) --mTLS--> Kontiner master :6443
```

- **Portal server (Go).** Holds the client certificate, calls the SDK, and
  exposes a small JSON API under `/api`. The certificate and key never reach the
  browser.
- **Frontend.** SvelteKit with TypeScript, built as a static single-page app and
  embedded in the Go binary, so the portal ships as one binary or image.
- **Styling.** Bits UI is headless and has no styles of its own. Proposed:
  Tailwind CSS.

Proposed layout:

```
cmd/portal/     the server's entry point
internal/api/   JSON handlers over the SDK
web/            the SvelteKit app
```

## Phases

1. **Foundation.** Go server connected with `sdk.ConfigFromFiles`, SvelteKit app
   with Bits UI, and one page end to end: the list of Boxes.
2. **Read-only views.** Box and workload detail, instances, CronJobs, Services,
   Ingresses, volumes, nodes, and logs.
3. **Sign-in and permissions.** Required before the portal is reachable by
   anyone other than its operator; until then it listens on localhost only.
4. **Actions.** Scale, set image, edit environment variables, restart, roll
   back, and delete an instance, each showing the progress of its operation.
   Then applying a manifest and deleting a Box.
5. **Deployment.** Image, Box manifest, Ingress, and CI.

## SDK limits that shape the portal

- **Nodes and deleting a Box need an operator identity.** A deployer only sees
  its own Boxes.
- **Logs do not stream.** Following a log means polling `Logs` with a short
  `Since` and dropping lines already shown. Older history is in Loki.
- **Changes are asynchronous.** Each returns an operation ID to follow until it
  is `Succeeded`, `Failed`, or `Aborted`.
- **Concurrent edits.** Send `IfRevision` and show a conflict when the Box has
  changed in the meantime.

## Open questions

1. **Who uses it?** Only operators, or also tenants limited to their own Boxes?
   With a single operator certificate, every portal user has operator power
   unless the portal enforces its own permissions. Per-user or per-team
   identities would let the master enforce them.
2. **How do users sign in?** For example Google/OIDC, or local accounts.
3. **Where does it run?** As a Box in the cluster, or on the master host.
4. **One cluster or several?**
