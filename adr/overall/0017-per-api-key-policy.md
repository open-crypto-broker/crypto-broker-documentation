---
status: proposed
date: 2026-11-24
decision-makers: Maximilian Lenkeit, Stephan Andre, Anselme Tueno
consulted: Robin Winzler, Miyana Stange, Pawel Chmielewski, Damian Jankowski
---

# Per-API Key Policy in Profiles

## Context and Problem Statement

[ADR 0016](0016-global-settings-crypto-library-kms.md) moves the `KMS` definition into the global `Settings` of `Profiles.yaml`.
Combined with the rule from [ADR 0011](0011-key-storage-backend.md) and [ADR 0012](0012-encrypt-decrypt-api.md) — *"no KMS → `raw_key` is required, KMS defined → `key_id` is expected"* — the presence of a single global setting switches **every API of every profile** into either caller-managed or broker-managed mode.
This leads to three problems:

1. **All or nothing.** A KMS is often only partially provisioned for a deployment: it may hold the AES key used by `EncryptData`, but not the CA key used by `SignCertificate`, or vice versa.
   With a global mode, defining a KMS forces all profiles and all APIs to use it, so such setups cannot be expressed.
   In addition, an application cannot fall back to supplying a raw key if the KMS is temporarily unavailable.
2. **No binding between key IDs and profiles.** The application selects a key by sending a `key_id`, and the broker resolves whatever identifier it receives.
   Nothing ensures that the key belongs to the requested profile and API.
   If `Payments` and `Reporting` both use KMS-backed `EncryptData`, a request for `Payments` can name the key intended for `Reporting` — by mistake, or by guessing the name — and the broker will use it.
   [ADR 0014](0014-kms.md) states this explicitly as a consequence: *"the broker does not map key IDs per application"*.
3. **No binding between key IDs and key material.** Even if the profile names the key IDs, the broker uses whatever the KMS returns for them.
   A key that is replaced in the KMS under an existing ID — by an operator mistake, an in-place "rotation", or an attacker with write access to the KMS — is used without notice.
   For `EncryptData`, this silently makes existing data undecryptable; for `SignData` and `SignCertificate`, it lets someone else's key sign on behalf of the application.

At the same time, listing key IDs in the profile is extra effort, and not every deployment wants to pay it for every API.

The question is how the profile can describe, per use case, **where** keys may come from, **which** keys may be used and **how strictly** they are bound, while staying simple to read and validate.

## Decision Drivers

* Partial KMS provisioning must be expressible (some APIs KMS-backed, others caller-managed)
* Raw keys should remain usable, e.g. as a fallback when the KMS is unavailable, unless a profile explicitly forbids them
* A `key_id` must only be usable with the profile and API it was provisioned for (deny by default); any relaxation must be explicit
* Each deployment must be able to choose per API how strictly key IDs are bound, trading security against maintenance effort
* A key replaced in the KMS under an existing ID should be detectable
* `Profiles.yaml` should be an auditable inventory of the keys each use case can touch
* Key rotation must be possible without breaking decryption or verification of existing data
* The global KMS of [ADR 0016](0016-global-settings-crypto-library-kms.md) remains the single place for infrastructure configuration
* No change of the gRPC API (`KeySource` already carries `key_id` or `raw_key`)

## Considered Options

* **A — Global mode (status quo):** the presence of `Settings.KMS` decides the `KeySource` variant for all profiles.
* **B — Per-profile KMS:** each profile references its own KMS or none (Option C of [ADR 0016](0016-global-settings-crypto-library-kms.md)).
* **C — Per-API key policy with a key binding level** *(recommended)*: the global KMS only defines the connection; each API section of a profile declares a key binding level — any key ID, an explicit key-ID allow-list, or an allow-list with key fingerprints.
* **D — Per-API key namespace:** like C, but instead of a list the profile declares a key path prefix that the broker prepends to the supplied `key_id`.

## Decision Outcome

No option has been chosen yet; the decision is open for discussion by the decision-makers.

**Option C is recommended**, because it is the only option that meets all decision drivers: it solves partial provisioning, key binding and key pinning with one small, explicit construct, keeps the global KMS from ADR 0016 unchanged, and lets each deployment choose per API how much binding it wants.
Option D is a possible later extension of C, e.g. to restrict level 0 to a namespace in the KMS.

| Decision driver | A — Global mode | B — Per-profile KMS | C — Per-API key policy | D — Per-API namespace |
| --- | --- | --- | --- | --- |
| Partial KMS provisioning | No | Per profile only | Yes, per API | Yes, per API |
| Raw key fallback | No (if a KMS is defined) | Only for profiles without KMS | Yes, configurable per API | Yes, configurable per API |
| `key_id` bound to profile and API | No | No | Yes, exact IDs (level 1 and 2) | Yes, by prefix |
| Binding strictness chosen per API | No | No | Yes, level 0, 1 or 2 | No |
| Detects keys replaced in the KMS | No | No | Yes (level 2) | No |
| Auditable key inventory | No | No | Yes (level 1 and 2) | Partly (prefixes only) |
| Rotation without breaking decryption/verification | Not controlled | Not controlled | Yes, `DecryptOnlyKeyIds` / `VerifyOnlyKeyIds` | Not controlled |
| Single global KMS (ADR 0016) | Yes | No | Yes | Yes |
| No gRPC API change | Yes | Yes | Yes | Yes |

### Consequences

The consequences of each option are listed in [Pros and Cons of the Options](#pros-and-cons-of-the-options) and will be moved here once an option is chosen.

### Confirmation

To be confirmed by the stakeholders.
If Option C is chosen, the implementation is confirmed by server tests covering:

* accepted and rejected key IDs at each key binding level;
* fingerprint verification for symmetric and asymmetric keys, including a key replaced in the KMS and a fingerprint mismatch with `Cache: true`;
* `DecryptOnlyKeyIds` / `VerifyOnlyKeyIds` and `AllowRawKey`;
* the startup validation rules.

## Pros and Cons of the Options

### A — Global mode (status quo)

The presence of `Settings.KMS` decides for all profiles and APIs which `KeySource` variant is accepted.

```yaml
Settings:
  CryptoLibrary: native
  KMS:                  # defined → every API of every profile expects key_id
    Client: openbao
    Config: openbao.yaml
Profiles:
  - Name: Payments
    API:
      EncryptData:
        EncryptAlg: aes-gcm
        KeySize: 256
```

* Good, because it is the simplest model
* Bad, because a KMS cannot be used for only some APIs or profiles
* Bad, because there is no raw-key fallback once a KMS is defined
* Bad, because any `key_id` in the KMS can be used with any profile

### B — Per-profile KMS

Each profile may reference its own KMS or none; profiles without a KMS are caller-managed.

```yaml
Settings:
  CryptoLibrary: native
Profiles:
  - Name: Payments
    Settings:
      KMS:              # this profile expects key_id for all of its APIs
        Client: openbao
        Config: openbao.yaml
    API: { ... }
  - Name: Reporting     # no KMS → raw_key only
    API: { ... }
```

* Good, because profiles can opt in or out of the KMS individually
* Bad, because it reintroduces infrastructure configuration into profiles, which [ADR 0016](0016-global-settings-crypto-library-kms.md) deliberately removed
* Bad, because a profile still cannot use the KMS for one API but not another
* Bad, because it does not bind key IDs to profiles

### C — Per-API key policy with a key binding level

#### Separation of concerns

| Concern | Location | Meaning |
| --- | --- | --- |
| KMS connection (infrastructure) | Global `Settings.KMS` | *A KMS is reachable using this client and configuration.* It no longer determines the `KeySource` variant. |
| Key policy (cryptographic policy) | `KeySource` block in each key-consuming API section of a profile | *This API accepts key IDs from the KMS bound at this level and/or raw keys from the caller.* |

#### Profile format

Every API section that consumes key material (`EncryptData`, `SignData`, `SignCertificate`) may contain an optional `KeySource` block.
The name mirrors the `KeySource` message of the gRPC API it governs.

```yaml
Settings:
  CryptoLibrary: native
  KMS:                                      # optional; connection only
    Client: openbao
    Config: openbao.yaml
    Cache: false
Profiles:
  - Name: Payments
    API:
      EncryptData:                          # also governs DecryptData
        EncryptAlg: aes-gcm
        KeySize: 256
        KeySource:
          KeyBindingLevel: 2                # key ID and fingerprint
          KeyIds:                           # usable for EncryptData and DecryptData
            - Id: payments-aes-2026
              Fingerprint: sha256:d12bb2f95ee064a80631b1b5ed9eeb2daf2120f9f98d470fbe7055ca7953609f
          DecryptOnlyKeyIds:                # rotated out: DecryptData only
            - Id: payments-aes-2025
              Fingerprint: sha256:3e23e8160039594a33894f6564e1b1348bbd7a0088d42c4acb73eeaed59c009d
          AllowRawKey: false                # strict: no application-provided raw key allowed
      SignCertificate:
        # ...
        KeySource:
          KeyBindingLevel: 1                # key ID only
          KeyIds: [payments-issuing-ca]     # AllowRawKey defaults to true
  - Name: Sandbox
    API:
      EncryptData:
        EncryptAlg: aes-gcm
        KeySize: 256
        KeySource:
          KeyBindingLevel: 0                # any key ID the KMS credentials can read
  - Name: Reporting
    API:
      EncryptData:
        EncryptAlg: aes-gcm
        KeySize: 256
        # no KeySource block: caller-managed, raw keys only
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `KeyBindingLevel` | Integer (`0`, `1` or `2`) | — (required) | How strictly key IDs are bound to the API section, see [Key binding levels](#key-binding-levels). |
| `KeyIds` | List of key entries | empty | Key IDs that may be resolved through the global KMS for all operations governed by the API section. Must be empty at level 0. |
| `DecryptOnlyKeyIds` | List of key entries | empty | `EncryptData` section only. Key IDs accepted by `DecryptData` but rejected by `EncryptData`. Used for key rotation. Must be empty at level 0. |
| `VerifyOnlyKeyIds` | List of key entries | empty | `SignData` section only. Key IDs accepted by `VerifyData` but rejected by `SignData`. Used for key rotation. Must be empty at level 0. |
| `AllowRawKey` | Boolean | `true` | Whether the caller may supply key material inline via `raw_key`. Independent of the key binding level. |

A key entry is either a string (the key ID) or an object:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `Id` | String | — (required) | The key ID. |
| `Fingerprint` | String | none | `sha256:` followed by 64 lowercase hexadecimal digits, see [Key fingerprints](#key-fingerprints). Required at level 2. |

#### Key binding levels

The `KeyBindingLevel` states how strictly the `key_id` of a request is bound to the API section.
It is set per `KeySource` block, so each team decides per profile and API how much binding it needs.
There is deliberately no global level: within one deployment, a signing CA may need level 2 while a test profile is fine with level 0.

| Level | Profile contains | Accepted `key_id` | Protects against | Comparable to (GitHub Actions) |
| --- | --- | --- | --- | --- |
| **0 — unbound** | No key IDs | Any syntactically valid ID that the KMS credentials can read | Nothing beyond the access policy of the KMS credentials | Allowing any action |
| **1 — ID-bound** | Key IDs | Listed IDs only | Keys of other profiles or APIs; guessed or mistyped IDs | Pinning to a tag (`@v4`): the name is fixed, but the content behind it can change |
| **2 — pinned** | Key IDs with fingerprints | Listed IDs whose key material matches the fingerprint | Additionally: keys replaced in the KMS under an existing ID | Pinning to a commit SHA |

The level is the **minimum** that the server enforces:

* At level 2, every key entry must have a `Fingerprint`.
* A `Fingerprint` is always verified when present, also at level 1. This allows a section to move from level 1 to level 2 one key at a time.
* At level 0, the key ID lists must be empty. The level itself acts as the wildcard, so every key ID is usable for all operations of the section, and keys cannot be restricted to decryption or verification.

Level 0 exists for deployments that do not want to maintain key IDs in the profile and accept the risks described in [Security considerations](#security-considerations).
It must be chosen explicitly; a missing `KeySource` block still means raw keys only.

#### Key fingerprints

A fingerprint identifies the key material behind a key ID.
It is computed with SHA-256 and written as `sha256:<hex>`, so that other hash algorithms can be added later.

| Key type | APIs | Fingerprint input |
| --- | --- | --- |
| Symmetric | `EncryptData` | The ASCII prefix `crypto-broker-key-fingerprint-v1:` followed by the raw key bytes (e.g. the hex-decoded `key` field in OpenBao, see [ADR 0014](0014-kms.md)) |
| Asymmetric | `SignData`, `SignCertificate` | The DER-encoded `SubjectPublicKeyInfo` of the public key. For a private key, the public key is derived first. |

* The prefix for symmetric keys separates the fingerprint from a plain hash of the key, which the key might be used with elsewhere.
* Fingerprints of asymmetric keys do not depend on how the key is stored in the KMS, and a private key and its public key have the same fingerprint.
* Fingerprints are not secret: they do not reveal the key and may be committed together with `Profiles.yaml`.
* Truncated key check values (such as the 3-byte KCV common for AES) are not accepted, because a matching replacement key can be found by brute force.

The KMS operator computes the fingerprint when provisioning the key and hands it over together with the key ID, e.g.:

```sh
# symmetric key, hex-encoded as stored in OpenBao
{ printf 'crypto-broker-key-fingerprint-v1:'; printf '%s' "$KEY_HEX" | xxd -r -p; } | sha256sum

# asymmetric key, PKCS#8 private key (for a public key, use -pubin instead of -pubout)
openssl pkey -in key.pem -pubout -outform DER | sha256sum
```

#### Request-time behaviour

| Request `KeySource` | Accepted if |
| --- | --- |
| `key_id`, level 0 | The ID matches the key ID syntax (see [Startup validation](#startup-validation)). |
| `key_id`, level 1 or 2 | The ID is listed in `KeyIds` of the API section, or — for `DecryptData` / `VerifyData` only — in `DecryptOnlyKeyIds` / `VerifyOnlyKeyIds`. |
| `raw_key` | `AllowRawKey` is `true` (the default). |

* Without a `KeySource` block, the API accepts raw keys only; every `key_id` is rejected.
* The level and allow-list checks happen **before** any KMS call or cache lookup, so a rejected ID never reaches the KMS.
  At level 0, the syntax check still applies, so a `key_id` cannot address other paths in the KMS.
* If the key entry has a `Fingerprint`, the broker verifies it after loading the key from the KMS and before using or caching it.
  On a mismatch, the key is neither used nor cached, the request fails with gRPC `FailedPrecondition`, and the server logs a security event naming the profile, API and key ID.
  The response contains neither the expected nor the actual fingerprint.
* With `Cache: true`, a key replaced in the KMS is detected when its cache entry expires, i.e. after at most 60 minutes (see [ADR 0014](0014-kms.md)).
* In `hybrid` signing mode, each component `key_id` must be allowed individually and is verified against its own fingerprint.
* For `SignCertificate`, the allowed `key_id` references the CA private key; the matching CA certificate is retrieved from the KMS under the same ID, as described in the [Library Specification](../../spec/0002-library.md).
  If the key entry has a `Fingerprint`, the public key in the CA certificate must match it as well.
* A key ID that is not allowed and a disallowed `raw_key` are rejected with gRPC `PermissionDenied`.
  The error names the profile and API, but neither the allow-list nor whether the key exists in the KMS.
* The broker never falls back from `key_id` to `raw_key` on its own. If the KMS is unavailable or a fingerprint does not match, the request fails; the application may retry with a `raw_key` if the profile allows it.

#### Startup validation

The server refuses to start if:

* a `KeySource` block has no `KeyBindingLevel`, or its value is not `0`, `1` or `2`;
* a `KeySource` block has level 0 or a non-empty `KeyIds`, `DecryptOnlyKeyIds` or `VerifyOnlyKeyIds` list, but no global `Settings.KMS` is defined, or the global `KMS` lacks `Client` or `Config`;
* a key ID list is non-empty at level 0;
* a key entry has no `Fingerprint` at level 2;
* a key ID does not match `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$` (at most 64 characters, matching the existing `key_id` payload limit; no `/`, so a key ID cannot address other paths in the KMS);
* a `Fingerprint` does not match `^sha256:[0-9a-f]{64}$`;
* a key ID appears more than once within one `KeySource` block, e.g. in both `KeyIds` and `DecryptOnlyKeyIds`;
* the same key ID is used by sections of **different** APIs (e.g. `EncryptData` and `SignCertificate`), which would violate the one-key-one-purpose principle ([NIST SP 800-57 Part 1, Section 5.2](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final));
* the same key ID has different fingerprints in different profiles;
* `AllowRawKey` is `false` at level 1 or 2 and all key ID lists are empty, which would make the API unusable;
* `DecryptOnlyKeyIds` or `VerifyOnlyKeyIds` is used in a section other than `EncryptData` or `SignData`.

Using the same key ID for the same API in several profiles is allowed, also at different levels.
This is intended for the rolling migration of [ADR 0013](0013-profile-change-migration-guidance.md), where a deprecated profile and its successor need to access the same key.

The one-key-one-purpose check only covers listed key IDs; it cannot be applied to sections at level 0.

Fingerprints are verified when a key is loaded, not at startup, so the server can start while the KMS is unavailable.

A global `KMS` that no profile references is valid; the server may log a warning.

#### Key rotation

`DecryptOnlyKeyIds` (and `VerifyOnlyKeyIds`) make rotation explicit:

1. Provision the new key in the KMS under a **new** key ID, e.g. `payments-aes-2027`. At level 2, the KMS operator also hands over its fingerprint.
2. Add it to `KeyIds` next to the current key (at level 2, with its `Fingerprint`) and roll out the profile.
3. Switch the application to the new key ID for `EncryptData`.
4. Move the old key entry from `KeyIds` to `DecryptOnlyKeyIds`. From now on, the old key can no longer encrypt.
5. Once all data has been re-encrypted or has expired, remove the old key entry from the profile.

Replacing the key material under an existing key ID is not a rotation: at level 2, the broker rejects the new key; at levels 0 and 1, it silently uses the new key, and data encrypted with the old key can no longer be decrypted.

At level 0, rotation does not need a profile change, but the old key cannot be restricted to decryption or verification.

#### Security considerations

The Crypto Broker runs as a sidecar of a single application and the request selects the profile by name; the broker does not authenticate which part of an application sends a request.
The `KeySource` block is therefore **not an isolation boundary between applications** — an application can always choose another profile.
This applies to all considered options.
What the key binding levels provide is:

* at level 1 and 2: binding of each key to the cryptographic policy of its profile and API (algorithm, key size, certificate constraints), so it cannot be used under a different policy by accident;
* at level 1 and 2: deny-by-default behaviour for guessed or mistyped key IDs, and an auditable inventory of key usage in `Profiles.yaml`, subject to the same change-management controls as the rest of the file;
* at level 2: detection of keys that were replaced in the KMS under an existing ID.

Level 0 gives up all of these for the section: every key that the KMS credentials can read is usable with the section's policy, including keys intended for other profiles or APIs.
Its only boundary is the access policy of the KMS credentials, so deployments using level 0 should scope those credentials tightly.

Level 2 protects against **substitution**, not **disclosure**: someone who can read keys in the KMS can still copy them.
It is only effective if the people who can change keys in the KMS cannot also change `Profiles.yaml` unnoticed; if one team controls both, level 2 adds little over level 1.

Isolation between applications remains the responsibility of the deployment: one broker per application and KMS credentials that are scoped to the keys of that application (e.g. an OpenBao policy per deployment).
Both layers are intended to be used together.

`AllowRawKey` defaults to `true` so that applications can fall back to caller-managed keys.
Profiles whose keys must never be handled by the application should set `AllowRawKey: false`.
The key binding level only applies to `key_id` requests; a `raw_key` is supplied by the application and does not involve the KMS.

#### Pros and cons

* Good, because a single KMS can be used by some APIs while others stay caller-managed, so partial provisioning is supported
* Good, because applications can fall back to raw keys unless the profile forbids it
* Good, because each team chooses per profile and API how strictly key IDs are bound, from no maintenance (level 0) to pinned key material (level 2)
* Good, because at level 1 and 2 a `key_id` is only resolved for the profile and API it is listed for
* Good, because at level 2 a key replaced in the KMS is detected before it is used
* Good, because at level 1 and 2 `Profiles.yaml` lists every key ID the broker may resolve, which simplifies audits
* Good, because exact matching is easy to validate and has no ambiguous patterns
* Good, because key rotation is explicit and old keys can be restricted to decryption or verification
* Good, because the gRPC API and the client libraries do not change
* Good, because a per-profile KMS (Option B) or a key namespace (Option D) can still be added later as optional fields of the `KeySource` block
* Neutral, because existing profiles keep working for raw keys; profiles that use `key_id` need a `KeySource` block
* Bad, because three levels, two forms of key entries and fingerprints make the profile format and its validation more complex
* Bad, because at level 0 keys are not bound to the profile and API, do not appear in `Profiles.yaml` and are not covered by the one-key-one-purpose check
* Bad, because at level 1 and 2 adding or rotating a key requires a profile change and a restart of the server
* Bad, because at level 2 the KMS operator must compute and hand over a fingerprint for every key
* Bad, because level 2 does not protect against disclosure of keys by someone with read access to the KMS
* Bad, because it is not an isolation boundary between applications and must not be presented as one
* Bad, because with the default `AllowRawKey: true`, a KMS-backed API also accepts raw keys unless the operator restricts it

### D — Per-API key namespace

Like Option C, but instead of a list of key IDs, the API section declares a key path prefix that the broker prepends to the supplied `key_id`.

```yaml
EncryptData:
  KeySource:
    KeyPath: payments/aes/    # app sends "2026", broker resolves "payments/aes/2026"
```

* Good, because keys can be added or rotated without a profile change
* Good, because applications cannot address keys outside their namespace
* Bad, because the profile no longer shows which keys are actually used
* Bad, because every key in the namespace can be used for all operations, so a rotated-out key cannot be restricted to decryption or verification
* Bad, because the security depends on the key layout in the KMS and on correct path handling in every KMS client
* Bad, because keys replaced in the KMS are not detected
* Neutral, because it can be added later as an extension of the `KeySource` block, e.g. to restrict level 0 to a namespace

## More Information

If Option C is chosen:

* It refines [ADR 0011](0011-key-storage-backend.md), [ADR 0012](0012-encrypt-decrypt-api.md) and [ADR 0015](0015-sign-verify-data-api.md): the `KeySource` variant is no longer determined by the presence of a global KMS, but by the `KeySource` block of the API section.
* It refines [ADR 0014](0014-kms.md): `rawKey` remains usable when a KMS is configured (now controlled by `AllowRawKey`), and key IDs are mapped per profile and API according to the key binding level.
* It builds on [ADR 0016](0016-global-settings-crypto-library-kms.md): the global `Settings.KMS` only defines the connection to the KMS.
* The profile format is specified in the [Profile Specification](../../spec/0001-profile.md#keysource); the request handling in the [Library Specification](../../spec/0002-library.md#keysource-message) and the [Server Specification](../../spec/0003-server.md#profile-level-validation).
* A helper that computes fingerprints (e.g. a CLI command) would simplify level 2 for KMS operators; it is not part of this decision.
