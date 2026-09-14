# hbb_common (RustDeskTiny fork)

This is the `hbb_common` crate used by
[RustDeskTiny](https://github.com/tan00/RustDeskTiny). It is a fork of the
upstream [rustdesk/hbb_common](https://github.com/rustdesk/hbb_common) with a
single Tiny-specific change on top of the upstream baseline.

## Relationship to upstream

- Upstream repository: `https://github.com/rustdesk/hbb_common`
- Upstream baseline revision: `29cf7cbe4d38ce36020749f713fb066299f02431`
- Tiny revision: `37f609194804ca01fbe6ac237e70a9e4d07730a3`
- License: AGPL-3.0, following upstream.

The only Tiny change is in `src/socket_client.rs`: when the environment
variable `RUSTDESK_TINY_DIRECT_ONLY` is set, all outgoing TCP connections must
target an explicit numeric `IP:port` address. Domain names and other target
forms are rejected. This enforces RustDeskTiny's direct-connection-only
product behavior at the lowest networking layer. Without the environment
variable the code behaves exactly like upstream.

Full diff against the baseline:

```bash
git diff 29cf7cbe..HEAD
```

## Syncing with upstream

```bash
git fetch upstream
git merge upstream/main   # expect no conflicts: the change is additive
```
