# VCVS — Validator Control Version Schema
### Specification v1.0

---

## Overview

VCVS is an open standard for subnet validator configuration on the Bittensor network. Configuration is published on-chain via `system.remark` extrinsics, using the subnet owner's coldkey or an authorized proxy. Because the extrinsic itself is signed, no additional signature field is required inside the payload — authentication is the transaction.

**Design principles:**
- Latest config wins — no diffing, no merging, no state machine
- On-chain is the source of truth — dashboard is an editor and operational layer
- Two message types only — `validator_setup` and `request_childkey`
- Private configuration is encrypted to the validator's derived X25519 public key

---

## On-Chain Delivery

All VCVS messages are delivered as `system.remark` extrinsics containing a JSON payload. The remark must:

1. Be sent from the subnet owner's coldkey, OR a proxy account with proxy type `Any` or `ValidatorControl` registered on-chain for that coldkey
2. Contain valid JSON with a top-level `vcvs` integer field
3. Contain a `netuid` matching a subnet owned or controlled by the sender

**Indexer resolution rule:**

```
for each netuid:
  find all system.remark transactions where:
    - payload is valid JSON
    - payload.vcvs is present
    - sender is coldkey owner of netuid OR valid proxy thereof
  sort by block_number descending
  take first result → current active config
```

If netuid ownership transfers, all previous configs for that netuid are considered invalidated from the transfer block forward.

---

## Encryption of Private Fields

Private environment variables (API keys, auth tokens) are encrypted before being embedded in the on-chain remark. The encryption scheme uses NaCl Box (X25519 + XSalsa20-Poly1305).

**Key derivation (Option A — no new key material):**

The validator node derives its X25519 encryption keypair deterministically from its SR25519 hotkey:

```
x25519_privkey = SHA512( SR25519_sign(hotkey, "vcvs:encryption:v1") )[:32]
x25519_pubkey  = X25519_public(x25519_privkey)
```

The subnet owner retrieves the validator's SR25519 public key (already on-chain), derives the corresponding X25519 public key using the same derivation, and encrypts private envs to it. The validator decrypts using their derived private key.

**Encryption format per private env value:**

```
base64( nonce(24 bytes) || nacl_box(plaintext, nonce, recipient_x25519_pubkey, ephemeral_privkey) )
```

**Compromise model:** If the validator machine is compromised, both the hotkey and env vars are compromised regardless of encryption scheme. Encryption of `private_envs` protects against on-chain data being publicly readable — not against a fully compromised host. On compromise, rotate the hotkey and all credentials immediately.

---

## Work Modes

| Mode | Description | Use case |
|------|-------------|----------|
| `burn` | Validator runs generic burn code, sets no weights | Safe default; keeps slot warm; no infrastructure needed |
| `wc` | Weight copy — validator copies weights from a trusted endpoint | Validator delegates weight decisions while retaining their hotkey |
| `docker` | Runs a containerized validator image | Full validator logic; most build-outs |
| `legacy` | pm2-style process, no automation | Compatibility only; no automation support |

**Integrity hierarchy (best to weakest):**

```
docker  → validator runs own logic, full autonomy
wc      → validator consciously delegates weights, remains accountable
burn    → no opinion, participation only
legacy  → compatibility mode, unmanaged
```

---

## Fallback Chain

In `docker` mode, provider keys may not be available at deploy time. The `fallback_chain` field defines ordered fallback modes to use until the primary mode is fully operational.

```
Primary mode: docker (requires provider keys)
  └─ fallback[0]: wc  (requires weight endpoint)
       └─ fallback[1]: burn (always available)
```

Trigger conditions:

| Trigger | Meaning |
|---------|---------|
| `provider_keys_missing` | A required provider has no key provisioned yet |
| `image_pull_failed` | Registry unreachable or image tag not found |
| `health_check_failed` | Container running but not responding to health check |

---

## Message Type: `validator_setup`

Full validator configuration. Sending a new `validator_setup` replaces all previous configuration for that netuid entirely. This is the only mechanism for changing validator behavior.

### Full Schema

```json
{
  "vcvs": 1,
  "type": "validator_setup",
  "netuid": 42,
  "created_at_block": 44500000,
  "effective_at_block": 44500100,
  "effective_until_block": 55000000,

  "work_mode": "docker",

  "fallback_chain": ["wc", "burn"],
  "fallback_trigger": "provider_keys_missing",

  "burn": {
    "start_from_block": 44500100
  },

  "wc": {
    "start_from_block": 44500100,
    "url": "https://subnet42.example.com/weights",
    "envs": "ENV1=abc,ENV2=xyz",
    "private_envs": {
      "5GrwvaEF...hotkey1": "<nacl_box_base64_encrypted>"
    }
  },

  "docker": {
    "requirements": {
      "gpu": {
        "min_vram_gb": 24
      },
      "min_cpu_cores": 4,
      "min_memory_gb": 16
    },
    "expose": {
      "ports": [8080],
      "static_ip_needed": false
    },
    "registry": "ghcr.io",
    "image": "myorg/validator",
    "tag": "latest",
    "autoupdate": {
      "enabled": true,
      "rollback_after_epochs": 3,
      "lock_after_rollback": true
    },
    "envs": "ENV1=abc,ENV2=xyz",
    "private_envs": {
      "5GrwvaEF...hotkey1": "<nacl_box_base64_encrypted>"
    }
  },

  "providers": [
    {
      "id": "chutes_ai",
      "type": "api_key",
      "env_var": "CHUTES_API_KEY",
      "obtain_url": "https://chutes.ai/dashboard/api-keys",
      "docs_url": "https://docs.chutes.ai/auth",
      "suggested_tier": "pro",
      "estimated_monthly_usd": 50,
      "required": true,
      "fallback_priority": 1
    },
    {
      "id": "openai",
      "type": "api_key",
      "env_var": "OPENAI_API_KEY",
      "obtain_url": "https://platform.openai.com/api-keys",
      "suggested_tier": "tier_2",
      "estimated_monthly_usd": 30,
      "required": false,
      "fallback_priority": 2
    }
  ]
}
```

---

### Field Reference: Root

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `vcvs` | integer | ✅ | Schema version. Currently `1`. |
| `type` | string | ✅ | Message type. `"validator_setup"` or `"request_childkey"`. |
| `netuid` | integer | ✅ | Target subnet UID. Sender must own or proxy this subnet. |
| `created_at_block` | integer | ✅ | Block at which this remark was authored. Used for ordering when indexing. |
| `effective_at_block` | integer | ❌ | Block at which this config becomes active. Defaults to immediate (next block after finalization). Must be a future block. |
| `effective_until_block` | integer | ❌ | Block at which this config expires. Validators syncing from scratch skip expired configs. Recommended for time-limited overrides. |
| `work_mode` | string | ✅ | Active mode: `"burn"`, `"wc"`, `"docker"`, `"legacy"`. |
| `fallback_chain` | array | ❌ | Ordered list of fallback modes if primary mode cannot start. e.g. `["wc", "burn"]`. |
| `fallback_trigger` | string | ❌ | Condition that activates fallback. See trigger table above. |

---

### Field Reference: `burn`

Only required when `work_mode` is `"burn"` or `"burn"` appears in `fallback_chain`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `start_from_block` | integer | ❌ | Block to begin burn mode. Defaults to `effective_at_block`. |

---

### Field Reference: `wc`

Only required when `work_mode` is `"wc"` or `"wc"` appears in `fallback_chain`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `start_from_block` | integer | ❌ | Block to begin weight copy. Defaults to `effective_at_block`. |
| `url` | string | ✅ | HTTPS endpoint returning weights to copy. |
| `envs` | string | ❌ | Plaintext env vars as `KEY=value` comma-separated. |
| `private_envs` | object | ❌ | Map of validator hotkey → NaCl-encrypted env string. Auth token for the WC endpoint typically lives here. |

---

### Field Reference: `docker`

Only required when `work_mode` is `"docker"`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `requirements.gpu` | object\|null | ❌ | GPU requirement. `null` means no GPU needed. |
| `requirements.gpu.min_vram_gb` | integer | ❌ | Minimum VRAM in GB. |
| `requirements.min_cpu_cores` | integer | ❌ | Minimum CPU cores. Defaults to `1`. |
| `requirements.min_memory_gb` | integer | ❌ | Minimum RAM in GB. Defaults to `1`. |
| `expose.ports` | array | ❌ | Ports to expose on the validator host. |
| `expose.static_ip_needed` | boolean | ❌ | Whether a static IP is required. Defaults to `false`. |
| `registry` | string | ✅ | Container registry hostname. e.g. `"ghcr.io"`, `"docker.io"`. |
| `image` | string | ✅ | Image path within the registry. e.g. `"myorg/validator"`. |
| `tag` | string | ❌ | Image tag. Defaults to `"latest"`. |
| `autoupdate.enabled` | boolean | ❌ | Whether to automatically pull and redeploy when `latest` changes. Defaults to `true` when `tag` is `"latest"`. |
| `autoupdate.rollback_after_epochs` | integer | ❌ | Number of consecutive epochs with no weights set before rollback is triggered. Defaults to `3`. |
| `autoupdate.lock_after_rollback` | boolean | ❌ | If `true`, autoupdate is disabled after rollback until manually re-enabled via dashboard. Prevents rollback loops. Defaults to `true`. |
| `envs` | string | ❌ | Plaintext env vars as `KEY=value` comma-separated. |
| `private_envs` | object | ❌ | Map of validator hotkey → NaCl-encrypted env string. |

**Note on rollback:** The validator agent records the deployed image digest (`sha256:...`) at each successful deploy. On rollback, it redeploys the previous digest — not the `latest` tag, which may have changed. Tags are mutable; digests are not.

---

### Field Reference: `providers`

Array of external service dependencies the validator needs to function.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | ✅ | Unique identifier for this provider within the config. e.g. `"chutes_ai"`. |
| `type` | string | ✅ | Provider credential type. Currently `"api_key"`. Future: `"user_pass"`, `"oauth2"`. |
| `env_var` | string | ✅ | Name of the environment variable the validator reads for this credential. e.g. `"CHUTES_API_KEY"`. |
| `obtain_url` | string | ✅ | URL where the subnet operator can obtain a key/credential for this provider. Shown in dashboard. |
| `docs_url` | string | ❌ | Documentation URL for the provider's auth setup. |
| `suggested_tier` | string | ❌ | Recommended subscription tier if provider has multiple tiers. e.g. `"pro"`, `"tier_2"`. |
| `estimated_monthly_usd` | number | ❌ | Estimated monthly cost in USD at the suggested tier. Used for budget planning in dashboard. |
| `required` | boolean | ✅ | If `true` and no key is provisioned, triggers `fallback_chain` (when `fallback_trigger` is `"provider_keys_missing"`). |
| `fallback_priority` | integer | ✅ | Order in which providers are tried. `1` = primary. Lower number = higher priority. |

---

## Message Type: `request_childkey`

Requests that a validator register a childkey on behalf of the subnet, allowing managed infrastructure to set weights using the childkey. This mode is supported for completeness but is discouraged — it removes the validator from the weight-setting loop and weakens the stake relationship for delegators.

**When to use:** Only when a validator is a purely passive capital operator and has explicitly agreed to delegate weight-setting to managed infrastructure.

```json
{
  "vcvs": 1,
  "type": "request_childkey",
  "netuid": 42,
  "created_at_block": 44500000,
  "designated_validator": "5GrwvaEF...parentHotkey",
  "childkey_hotkey": "5FHneW4...childHotkey",
  "stake_split": 0.10,
  "disclosure": {
    "managed_by": "vcvs_platform",
    "validator_aware": true
  }
}
```

### Field Reference: `request_childkey`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `netuid` | integer | ✅ | Target subnet UID. |
| `created_at_block` | integer | ✅ | Block at which this remark was authored. |
| `designated_validator` | string | ✅ | SR25519 hotkey of the parent validator who will register the childkey on-chain. |
| `childkey_hotkey` | string | ✅ | SR25519 hotkey of the childkey that managed infrastructure will use to set weights. |
| `stake_split` | float | ✅ | Fraction of emissions routed to the childkey operator (platform fee). Range `0.0–1.0`. |
| `disclosure.managed_by` | string | ✅ | Identifier of the managing platform. Makes the relationship explicit on-chain. |
| `disclosure.validator_aware` | boolean | ✅ | Must be `true`. Confirms the validator has knowingly agreed to this arrangement. |

---

## Trust and Authorization Model

```
Accepted senders for any VCVS message on netuid N:

  (a) coldkey that owns netuid N on-chain
  (b) proxy account where:
        - proxy relationship is registered on-chain for that coldkey
        - proxy type is "Any" OR a custom "ValidatorControl" proxy type

Rejected:
  - Any other account, including previous owners after netuid transfer
  - Configs sent before proxy relationship was registered
```

When netuid ownership transfers, the indexer invalidates all previous VCVS configs for that netuid from the transfer block forward. The new owner must publish a fresh `validator_setup`.

---

## Dashboard Architecture

VCVS operates across two tiers with strict separation:

### Tier 1 — On-Chain (Public, Permanent)

Everything that changes validator behavior goes on-chain. No exceptions.

| Action | Type | Auth |
|--------|------|------|
| Set or change validator config | `validator_setup` | Wallet signature on extrinsic |
| Request childkey delegation | `request_childkey` | Wallet signature on extrinsic |

### Tier 2 — Dashboard API (Private, Operational)

Read-heavy operational layer. Nothing here changes persistent validator behavior.

| Action | Auth |
|--------|------|
| Stream validator logs | Web3 JWT |
| View CPU / memory / GPU metrics | Web3 JWT |
| Restart validator process | Web3 JWT |
| View provider key provisioning status | Web3 JWT |
| Re-enable autoupdate after rollback lock | Web3 JWT |
| Register validator X25519 public key (one-time) | Web3 JWT |

### Web3 JWT Authentication Flow (Tier 2)

```
1. Dashboard issues challenge:
     sign("vcvs:login:{address}:{timestamp}:{nonce}")

2. User signs with coldkey or authorized proxy hotkey using wallet

3. Backend verifies:
     - Signature is valid for the claimed address
     - Address is coldkey owner of at least one netuid, OR proxy thereof

4. Backend issues JWT scoped to verified netuids
     JWT payload: { address, netuids: [42, 55], expires_at }

5. All Tier 2 API calls verify:
     - JWT is valid and not expired
     - Requested netuid is in JWT's netuid list
```

---

## Complete Examples

### Example 1: New subnet starting in burn mode

```json
{
  "vcvs": 1,
  "type": "validator_setup",
  "netuid": 42,
  "created_at_block": 44500000,
  "work_mode": "burn"
}
```

### Example 2: Docker validator with WC fallback until keys are provisioned

```json
{
  "vcvs": 1,
  "type": "validator_setup",
  "netuid": 42,
  "created_at_block": 44500000,
  "work_mode": "docker",
  "fallback_chain": ["wc", "burn"],
  "fallback_trigger": "provider_keys_missing",
  "docker": {
    "requirements": {
      "gpu": { "min_vram_gb": 24 },
      "min_cpu_cores": 4,
      "min_memory_gb": 16
    },
    "registry": "ghcr.io",
    "image": "myorg/subnet42-validator",
    "tag": "latest",
    "autoupdate": {
      "enabled": true,
      "rollback_after_epochs": 3,
      "lock_after_rollback": true
    },
    "envs": "LOG_LEVEL=info,NETWORK=finney",
    "private_envs": {
      "5GrwvaEF...hotkey1": "<nacl_box_base64>"
    }
  },
  "wc": {
    "url": "https://subnet42.example.com/weights",
    "private_envs": {
      "5GrwvaEF...hotkey1": "<nacl_box_base64>"
    }
  },
  "providers": [
    {
      "id": "chutes_ai",
      "type": "api_key",
      "env_var": "CHUTES_API_KEY",
      "obtain_url": "https://chutes.ai/dashboard/api-keys",
      "suggested_tier": "pro",
      "estimated_monthly_usd": 50,
      "required": true,
      "fallback_priority": 1
    }
  ]
}
```

### Example 3: Emergency switch to burn (replacing previous docker config)

```json
{
  "vcvs": 1,
  "type": "validator_setup",
  "netuid": 42,
  "created_at_block": 44600000,
  "work_mode": "burn"
}
```

### Example 4: Childkey delegation (passive validator)

```json
{
  "vcvs": 1,
  "type": "request_childkey",
  "netuid": 42,
  "created_at_block": 44500000,
  "designated_validator": "5GrwvaEF...parentHotkey",
  "childkey_hotkey": "5FHneW4...childHotkey",
  "stake_split": 0.10,
  "disclosure": {
    "managed_by": "vcvs_platform",
    "validator_aware": true
  }
}
```

---

## JSON Schema (draft-07)

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://vcvs.io/schema/v1",
  "title": "VCVS Message",
  "oneOf": [
    { "$ref": "#/definitions/ValidatorSetup" },
    { "$ref": "#/definitions/RequestChildkey" }
  ],
  "definitions": {
    "ValidatorSetup": {
      "type": "object",
      "required": ["vcvs", "type", "netuid", "created_at_block", "work_mode"],
      "properties": {
        "vcvs":                  { "type": "integer", "const": 1 },
        "type":                  { "type": "string", "const": "validator_setup" },
        "netuid":                { "type": "integer", "minimum": 0 },
        "created_at_block":      { "type": "integer", "minimum": 0 },
        "effective_at_block":    { "type": "integer", "minimum": 0 },
        "effective_until_block": { "type": "integer", "minimum": 0 },
        "work_mode":             { "type": "string", "enum": ["burn", "wc", "docker", "legacy"] },
        "fallback_chain":        { "type": "array", "items": { "type": "string", "enum": ["burn", "wc"] } },
        "fallback_trigger":      { "type": "string", "enum": ["provider_keys_missing", "image_pull_failed", "health_check_failed"] },
        "burn":    { "$ref": "#/definitions/BurnConfig" },
        "wc":      { "$ref": "#/definitions/WcConfig" },
        "docker":  { "$ref": "#/definitions/DockerConfig" },
        "providers": { "type": "array", "items": { "$ref": "#/definitions/Provider" } }
      }
    },
    "BurnConfig": {
      "type": "object",
      "properties": {
        "start_from_block": { "type": "integer", "minimum": 0 }
      }
    },
    "WcConfig": {
      "type": "object",
      "required": ["url"],
      "properties": {
        "start_from_block": { "type": "integer", "minimum": 0 },
        "url":              { "type": "string", "format": "uri" },
        "envs":             { "type": "string" },
        "private_envs":     { "type": "object", "additionalProperties": { "type": "string" } }
      }
    },
    "DockerConfig": {
      "type": "object",
      "required": ["registry", "image"],
      "properties": {
        "requirements": {
          "type": "object",
          "properties": {
            "gpu": {
              "oneOf": [
                { "type": "null" },
                { "type": "object", "properties": { "min_vram_gb": { "type": "integer", "minimum": 1 } } }
              ]
            },
            "min_cpu_cores":  { "type": "integer", "minimum": 1, "default": 1 },
            "min_memory_gb":  { "type": "integer", "minimum": 1, "default": 1 }
          }
        },
        "expose": {
          "type": "object",
          "properties": {
            "ports":            { "type": "array", "items": { "type": "integer", "minimum": 1, "maximum": 65535 } },
            "static_ip_needed": { "type": "boolean", "default": false }
          }
        },
        "registry":     { "type": "string" },
        "image":        { "type": "string" },
        "tag":          { "type": "string", "default": "latest" },
        "autoupdate": {
          "type": "object",
          "properties": {
            "enabled":               { "type": "boolean", "default": true },
            "rollback_after_epochs": { "type": "integer", "minimum": 1, "default": 3 },
            "lock_after_rollback":   { "type": "boolean", "default": true }
          }
        },
        "envs":         { "type": "string" },
        "private_envs": { "type": "object", "additionalProperties": { "type": "string" } }
      }
    },
    "Provider": {
      "type": "object",
      "required": ["id", "type", "env_var", "obtain_url", "required", "fallback_priority"],
      "properties": {
        "id":                    { "type": "string" },
        "type":                  { "type": "string", "enum": ["api_key", "user_pass", "oauth2"] },
        "env_var":               { "type": "string" },
        "obtain_url":            { "type": "string", "format": "uri" },
        "docs_url":              { "type": "string", "format": "uri" },
        "suggested_tier":        { "type": "string" },
        "estimated_monthly_usd": { "type": "number", "minimum": 0 },
        "required":              { "type": "boolean" },
        "fallback_priority":     { "type": "integer", "minimum": 1 }
      }
    },
    "RequestChildkey": {
      "type": "object",
      "required": ["vcvs", "type", "netuid", "created_at_block", "designated_validator", "childkey_hotkey", "stake_split", "disclosure"],
      "properties": {
        "vcvs":                  { "type": "integer", "const": 1 },
        "type":                  { "type": "string", "const": "request_childkey" },
        "netuid":                { "type": "integer", "minimum": 0 },
        "created_at_block":      { "type": "integer", "minimum": 0 },
        "designated_validator":  { "type": "string" },
        "childkey_hotkey":       { "type": "string" },
        "stake_split":           { "type": "number", "minimum": 0, "maximum": 1 },
        "disclosure": {
          "type": "object",
          "required": ["managed_by", "validator_aware"],
          "properties": {
            "managed_by":       { "type": "string" },
            "validator_aware":  { "type": "boolean", "const": true }
          }
        }
      }
    }
  }
}
```

---

*VCVS v1.0 — Open standard for Bittensor validator automation*
