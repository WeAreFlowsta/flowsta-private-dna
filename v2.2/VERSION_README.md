# DNA v2.2 — v2.1 with a rule for a team's home

**Status**: built 2026-12-14; sweettest in `tests/`. For a team's home in Flowsta Vault 2.0. A person's own private data stays on v2.1: nobody moves.

v2.2 is v2.1 with one more validation rule, content-blind like the rest: **a link whose tag starts with `th` is removed only by whoever made it.** A team's home is one private network shared by the team's members, and it may also be kept by a computer that holds the home's seed and no key. On v2.1 any of them could remove the links to another member's records, which hides those records from everyone. On v2.2 the removal is invalid on every peer.

Every other link is removed by any device, as on v2.1: a person's own devices retire each other's records.

What v2.2 does not do: it does not limit who may write (the seed is still the door, and a record written without the team's key opens for no one), and it does not limit how much is written.

The text below is v2.0's design, unchanged.

---

## What v2.0 is

v1.x marked entries private-visibility (no gossip) and stored most fields in
plaintext. v2.0 inverts the model for device-hosted identities:

- **One entry type, `Sealed { cipher, nonce }`** — an opaque
  XSalsa20-Poly1305 secretbox blob. Entry type, timestamps, app ids, and
  relationships all live INSIDE the ciphertext (`SealedPayload`, built and
  decrypted in Flowsta Vault). The zome performs zero crypto and zero
  filtering; querying is client-side after decryption.
- **PUBLIC visibility** — records DO gossip, so a user's devices replicate
  each other's data. Only ciphertext ever leaves a device.
- **One link type (`AgentToSealed`), empty tags** — no per-type link counts
  or tag contents to leak activity categories (v1.x leaked `app_id` in a
  link tag and category volumes via 11 typed links).
- **Per-user network seed, derived from the recovery phrase** — supplied at
  install time (`flowsta-vault key_derivation::derive_private_network_seed`).
  The dna.yaml seed is a placeholder; installs MUST override it. Every
  device of one user derives the same seed (same private network, zero
  coordination); different users are in disjoint networks.
- **Encryption key**: per-user symmetric
  `data_key = HMAC-SHA256('flowsta-data-encryption-v1', bip39_seed)` —
  phrase-derived so every device decrypts and recovery needs only the
  phrase. (NOT crypto_box-by-agent-key: per-device agent keys differ, which
  would make records unreadable across devices.)

## What v2.0 deliberately does NOT have

- **RecoveryPhrase entries** — the phrase never enters a cell for
  device-hosted users (it IS the identity root, held in Vault).
- **TotpConfig entries** — 2FA config moves Vault-local.
- **Any plaintext-filtering zome functions** — `get_analytics_id_for_app`,
  `get_oauth_activity_by_app` etc. have no v2 equivalents; the client
  decrypts and filters locally.

## Zome API

| Function | Purpose |
|---|---|
| `create_sealed({cipher, nonce})` | store + link a sealed record |
| `get_all_sealed()` | all live records (ciphertext) for this agent |
| `delete_sealed(action_hash)` | tombstone + link cleanup (author-only) |
| `replace_sealed({original_hash, replacement})` | supersede (create new, tombstone old) |
| `export_all_data()` | full-state ciphertext export (CAL/backup/migration) |

Validation: authorship-only, content-blind (same rules as v1.11).

## Deployment model

v2 is **device-only**: installed by Flowsta Vault on user devices with the
per-user seed override. The API conductor never hosts a v2 cell, and there
is no server-orchestrated migration for it. Migration of v1.11 data happens
client-side in Vault (export from the API cell → decrypt → wrap into
`SealedPayload` → `create_sealed` into the device cell).

## Coordinator revision 2 - several devices, one identity

The integrity zome and the bundle are unchanged (same DNA hash, same per-user network). Flowsta Vault applies the coordinator with `UpdateCoordinators` at every conductor start. Added beside the original functions:

| Function | What it does |
|---|---|
| `create_sealed_at({base, cipher, nonce, tag})` | store a record and link it from a shared base (the identity's agent key), so every device lists the same set |
| `get_all_sealed_at({base, tag_prefix, network})` | every live record linked from the base, whichever device wrote it; an empty prefix returns records with an empty tag |
| `retire_sealed_at({base, target})` | remove a record's links from the base (any device may) and tombstone the entry when this device wrote it |
| `replace_sealed_at({original, replacement})` | supersede a record written by any device |
| `ensure_piece_grant()` / `send_piece({to, piece})` / `recv_remote_signal` | send a large object to another of the person's devices in pieces, as remote signals |

Revision 3 adds `extra_tags` to `create_sealed_at`: more links from the base to the same record, one per tag. The Vault puts a tag keyed with the data key on device and removal records, so a device can ask the network for those alone (`get_all_sealed_at` with that prefix and `network: true`). Readers of the untagged link see every record as before, so Vaults that have not updated are unaffected; `retire_sealed_at` removes every link to a record, tagged or not.

Revision 4 adds `list_sealed_at({base, tag_prefix, known, limit})`: every live link from the base, with the record only for targets not in `known`. Records never change, so the Vault keeps what it has read and asks for the rest: this device's own records come from its chain in two queries, others by `get`, at most `limit` per call (each `get` costs about 0.3 s on a large cell). A target left for the limit comes back with `left: true` and `more` is set. It reads only what this device holds. `get_all_sealed_at` is unchanged for older Vaults and for network reads.

Entry updates and deletes stay author-only. Which version of a record is current, and whether it was deleted, is decided by the Vault after decryption. `tests/two-node/` runs the checks on one machine (`h.mjs`) and across two machines (`two.mjs`).

## Build

```bash
./build.sh   # wasm32 build + hc dna pack + hc app pack → workdir/
```

`build.sh` produces a NEW bundle with a new DNA hash; the shipped bundle is never replaced. To build only the coordinator:

```bash
RUSTFLAGS='--cfg getrandom_backend="custom"' cargo build --locked --release --target wasm32-unknown-unknown -p private_data_coordinator
```
