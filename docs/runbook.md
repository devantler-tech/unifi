# Runbooks — operating the UniFi network as code

End-to-end procedures for the operations that onboard and run this network. Read
[`README.md`](../README.md) first for the architecture and the
[`AGENTS.md`](../AGENTS.md) non-negotiables — the **adopt-first** golden rule below
is the repo's central safety property.

- [Runbook A — add a resource adopt-first](#runbook-a--add-a-resource-adopt-first)
- [Runbook B — service account & API-key rotation](#runbook-b--service-account--api-key-rotation)
- [Troubleshooting](#troubleshooting)

---

## Runbook A — add a resource adopt-first

> **Why:** a Managed Resource reconciles toward the controller continuously. If you
> add one for an object that **already exists** without telling Crossplane which
> live object it is, the provider creates a **duplicate** (or, on a name clash,
> errors). Adopting first — binding the MR to the live object's id — makes the first
> reconcile a **no-op read**; you only change the network once you choose to. A
> genuinely **new** object (nothing to adopt) is simply created — that is the normal
> case for everything shipped here today.

### Adopt an existing object

1. **Write the Managed Resource** to match what already exists on the controller.
2. **Find the live object's id** (the error-prone step — see below).
3. **Annotate it** `crossplane.io/external-name: <unifi-id>` so Crossplane binds to
   the live object instead of creating a new one.
4. **(Safest) observe first.** Annotate it
   `platform.devantler.tech/unifi-management: observe-only` **and** set
   `spec.managementPolicies: ["Observe"]`, and let it reconcile; confirm
   `kubectl get -n unifi <kind> <name> -o yaml` shows `Synced=True`, `Ready=True`,
   and a `.status.atProvider` that matches the live object. **Only then** remove both
   to manage it. The annotation is what the Platform honours: it replaces any
   `managementPolicies` declared here on every Managed Resource (it never grants
   `Delete`; see [Retire an object](#retire-an-object)), so `["Observe"]` without
   the annotation is widened. Put the annotation on the resource itself, never in
   `commonAnnotations` or a transformer: those land after the Platform's patches,
   and the Platform refuses the result at admission.
5. **Only now edit fields** to actually change the network, in a follow-up commit, so
   the diff is purely your intended change.

Each step reaches the cluster only through a release: merge it as a `feat` or `fix`
commit, and the platform applies the release within minutes (see
[AGENTS.md → Releases](../AGENTS.md#releases)). A `docs`, `ci` or `chore` commit releases
nothing.

### Retire an object

Removing a Managed Resource from this repository never deletes the live UniFi object:
the Platform applies every Managed Resource without the `Delete` management policy, so
a removal (accidental or not) deletes at most the Kubernetes object and leaves the
network config in place, unmanaged. The Platform also enforces this at admission: a
Managed Resource that still carries `Delete` (or `*`) cannot be applied or pruned from
here. To really remove it, delete it in the controller
after its Managed Resource is gone from this repository.

### Create a new object

Nothing to adopt → no `external-name` annotation. Write the Managed Resource and let
Crossplane create it. Everything in this repo today (the WireGuard `Client`, its
`TrafficRoute`, the admin DNS `Record`s) is new, so it is created on first reconcile.

### Finding the live object id

The Crossplane external-name of a UniFi object is the controller's internal `_id`.
Two ways to get it, in order of reliability:

**A. Query the controller API (reliable, scriptable).** From the LAN, with an API key
created on the console itself, against the REST config endpoints. The provider's key
is a Site Manager (cloud) key, which these local endpoints do not accept (see
[Runbook B](#runbook-b--service-account--api-key-rotation)). On a UniFi OS console
(UDM/UDM-Pro/UCG) the Network application is proxied under `/proxy/network`:

```sh
# The console's LAN address, and a key created on the console itself. Keep this key
# under its own name so it is never mixed up with the provider's Site Manager key.
export UNIFI_API="https://<console address>"
export UNIFI_LOCAL_API_KEY="…"

# Networks/VPN clients (the VPN client is a network): id is "_id", name is "name"
curl -sk -H "X-API-KEY: $UNIFI_LOCAL_API_KEY" \
  "$UNIFI_API/proxy/network/api/s/default/rest/networkconf" | jq '.data[] | {name, _id}'

# DNS records
curl -sk -H "X-API-KEY: $UNIFI_LOCAL_API_KEY" \
  "$UNIFI_API/proxy/network/api/s/default/rest/dnsrecord" | jq '.data[] | {key, _id}'
```

On a standalone/legacy controller drop the `/proxy/network` prefix and use the
`:8443` port: `https://<host>:8443/api/s/default/rest/networkconf`. Other config
collections follow the same pattern: `firewallrule`, `portforward`, `wlanconf`,
`trafficroute`. Swap `default` for your site if you manage a non-default one.

**B. Read it from the UI.** Open the object in the controller and the `_id` appears
as the long hex string in the browser URL while editing it.

Whichever you use, **step 4's Observe reconcile is the real safety net** — an id typo
surfaces there as a `Synced=False` error or a mismatched `.status.atProvider`, never
as a silent live change.

### Worked example — adopt an existing DNS record

Say the controller already has an `A` record for `nas.lan` (id `661f…a1`). Bring it
under management without changing it:

```yaml
apiVersion: dns.unifi.m.crossplane.io/v1alpha1
kind: Record
metadata:
  name: nas
  annotations:
    crossplane.io/external-name: "661f00000000000000000a1" # _id from /rest/dnsrecord
    platform.devantler.tech/unifi-management: observe-only # read-only until verified, then remove
spec:
  managementPolicies: ["Observe"] # remove together with the annotation
  forProvider:
    name: nas.lan
    recordType: A
    value: 10.0.0.20
  providerConfigRef:
    kind: ProviderConfig
    name: default
```

```sh
kubectl get -n unifi record.dns.unifi.m.crossplane.io nas -o yaml
# want: Synced=True, Ready=True, .status.atProvider matching the live record
```

A secret value (a WireGuard key, a WLAN passphrase, …) is never inlined — reference a
Secret produced by the platform's External Secrets (e.g. the VPN client's
`privateKeySecretRef`). If Observe is clean, drop the annotation and the policy,
commit, and open a PR; the reconciler then manages the object without recreating it.

---

## Runbook B — service account & API-key rotation

The provider runs in **Cloud Connector** mode: it authenticates with a **UniFi Site
Manager (cloud) API key** and sends every request through `https://api.ui.com`,
which proxies it to the console. The cluster never reaches the controller directly,
so there is no controller URL, TLS setting or tunnel to configure. A local
controller key (a Limited-Admin, Local-Access-Only account's key) does **not** work
here.

### Create the key

1. Sign in to [unifi.ui.com](https://unifi.ui.com) with the UniFi account that owns
   the console, open **API**, and **create an API key** with **write** scope (Site
   and Application). Copy the key once — it is shown only at creation.
2. Sanity-check it read-only before wiring it in; the console the provider will
   manage must be listed:

   ```sh
   export UNIFI_API_KEY="…"
   curl -sS -H "X-API-KEY: $UNIFI_API_KEY" -H 'Accept: application/json' \
     "https://api.ui.com/v1/hosts" | jq '.httpStatusCode, (.data | length)'
   # -> 200, then at least 1
   ```

### Where the credentials live (the secret flow)

The key is **not** stored in this repo. It lives in
[platform](https://github.com/devantler-tech/platform)'s **OpenBao** and is read
into the cluster by an ExternalSecret that renders Crossplane's `ProviderConfig`
credentials Secret:

```text
unifi.ui.com (mint key)
   │  write the real value IN PLACE (OpenBao UI/CLI)
   ▼
OpenBao  secret/infrastructure/unifi/controller  { api_key, api_url (unused placeholder) }
   │  platform `vault-config` Job seeds PLACEHOLDERS here on first run (only if absent)
   │  ExternalSecret in the `unifi` namespace renders the credentials JSON (refresh 1h)
   ▼
Secret (unifi-controller-credentials)  ◄── ProviderConfig.spec.credentials.secretRef
   │
   ▼
provider-upjet-unifi  ──►  https://api.ui.com  ──►  console
```

The platform `vault-config` Job seeds **placeholder** values at
`secret/infrastructure/unifi/controller`, but only when that path is absent — so a
re-run never clobbers a real value (the same pattern as the GitHub App creds).
Onboarding the key is therefore an **OpenBao** change — *not* a repo change:
overwrite the placeholder in place via the OpenBao UI or CLI, e.g.

```sh
bao kv patch -mount=secret infrastructure/unifi/controller \
  api_key="…"   # Site Manager key with write scope, not a local controller key
```

The ExternalSecret refreshes within the hour (or force a sync) and renders the
credentials Secret as the JSON blob the provider forwards to the underlying SDK:
`{"api_key": "...", "cloud_connector": "true", "site": "default"}`. Every value is a
string, `cloud_connector` included. No `hardware_id` is set, so the provider manages
the first console the account owns. The WireGuard `Client` additionally reads a
`cluster-wireguard` Secret in the `unifi` namespace — the gateway's `private-key`
(sensitive) and the Talos server's `peer-public-key` — also seeded from OpenBao. So
onboarding credentials is a **platform-side** change (the `ProviderConfig`, the
External Secrets, and the OpenBao seed live in the platform's `apps/unifi/`), not a
change here. This repo only references them by name and **must never** contain a
value.

### Rotate the key

1. On [unifi.ui.com](https://unifi.ui.com), **create a new API key** with the same
   scope (don't delete the old one yet).
2. Overwrite the `api_key` at `secret/infrastructure/unifi/controller` in OpenBao
   (UI/CLI, in place); the ExternalSecret refreshes the in-cluster credentials
   Secret within the hour.
3. Confirm the Managed Resources still reconcile clean (`Synced=True` / `Ready=True`,
   no spurious diff).
4. **Revoke the old key** on unifi.ui.com.

Rotate on a schedule and immediately if a key is ever exposed. The key lives only in
OpenBao (encrypted at rest, backed up via Raft snapshots), but it acts for the whole
UniFi account behind it, so treat an exposure as urgent.

---

## Troubleshooting

Common reconcile failures (a Managed Resource stuck `Synced=False` or `Ready=False`)
and their root cause. Inspect with:

```sh
kubectl get -n unifi managed                       # all UniFi MRs + SYNCED/READY
kubectl describe -n unifi client.vpn.unifi.m.crossplane.io cluster-wireguard
```

### Auth fails (401 / "invalid API key")
The `api_key` in the credentials Secret is wrong, expired or revoked, lacks write
scope, or is a local controller key instead of a Site Manager key. Verify it with the
read-only `curl` above, and check that the console is listed there and online: every
request goes through `api.ui.com`, so a console that is offline to the UniFi cloud
cannot be managed either.

### A `Client` is stuck without a handshake / the routes don't apply
The `TrafficRoute.spec.forProvider.networkId` must be the VPN client's UniFi network
id, which is only known **after** the `Client` first reconciles — read it from the
`Client`'s `.status.atProvider.id` (or `/rest/networkconf`) and set it. The peer
`ip` must be the reachable control-plane endpoint and `port` `51820`. (A
cross-resource reference that wires this automatically is tracked upstream in
`provider-upjet-unifi`.)

### A reconcile wants to create an object that already exists (duplicate)
The Managed Resource is missing its `crossplane.io/external-name` annotation, so
Crossplane is trying to create rather than adopt. Add the annotation with the live
object's `_id` (see [Runbook A](#finding-the-live-object-id)); for extra safety start it
read-only (the `platform.devantler.tech/unifi-management: observe-only` annotation plus
`managementPolicies: ["Observe"]`) and verify `.status.atProvider`, then remove both so
Crossplane manages it.

### A Secret reference doesn't resolve
`privateKeySecretRef` / `publicKeySecretRef` are **local** references — the Secret
must exist in the **same namespace** (`unifi`) as the Managed Resource, with the
referenced key. Confirm the platform's External Secret has materialised it:
`kubectl get secret -n unifi cluster-wireguard -o jsonpath='{.data}'`.

### The provider itself isn't healthy
If every MR is `Synced=False`, check the provider package and config:
`kubectl get providers,providerconfigs.unifi.m.crossplane.io -A` and the provider
pod logs in `crossplane-system`. The `Provider` package + `ProviderConfig` are
installed by the platform.
