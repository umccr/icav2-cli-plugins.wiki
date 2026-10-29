# Configuration (Tenants & Profiles)

- [Overview](#overview)
- [Config file format](#config-file-format)
  - [Tenant sections](#tenant-sections)
  - [Profile sections](#profile-sections)
  - [Example config](#example-config)
- [User-scoped token model](#user-scoped-token-model)
- [Profile selection](#profile-selection)
- [Commands](#commands)
  - [icav2 configure set-tenant](#icav2-configure-set-tenant)
  - [icav2 configure set-profile](#icav2-configure-set-profile)
  - [icav2 configure export](#icav2-configure-export)
  - [icav2 configure list](#icav2-configure-list)
  - [icav2 configure generate-keys](#icav2-configure-generate-keys)
- [Token management](#token-management)
- [Environment variable overrides](#environment-variable-overrides)
- [Directory layout](#directory-layout)
- [Deprecated commands](#deprecated-commands)

## Overview

The icav2-cli-plugins use an **AWS CLI-style, two-level configuration** to manage credentials and project context. Everything is stored in a single INI-style config file at `~/.icav2-cli-plugins/config`.

The two levels are:

- **Tenants** — hold the credentials for an ICA tenant (server URL, API key, encryption keys, and a cached user-scoped access token). Multiple projects in the same tenant share one tenant entry, so credentials are stored once instead of being repeated per project.
- **Profiles** — hold a project context (project id, project name, output format) and point at a tenant by name. Switch profiles to switch projects without re-entering credentials.

This approach provides:

- Standalone operation — no need to source shell functions
- No repetitive, redundant credential blocks per project
- Named profiles for switching between project contexts
- One cached token per tenant, shared across that tenant's projects
- Works in subshells, scripts, and CI/CD pipelines
- Backward compatibility with existing environment variables

## Config file format

The config file uses INI-style sections. There are two section types: `[tenant <name>]` and `[profile <name>]` (with `[default]` as the default profile).

### Tenant sections

A `[tenant <name>]` section holds the credentials for one ICA tenant. These are shared by every profile that points at the tenant.

| Key | Required | Description |
|-----|----------|-------------|
| `server_url` | Yes | ICA server hostname (e.g. `ica.illumina.com`) |
| `x_api_key` | Yes | API key for token generation (stored encrypted when encryption keys are configured) |
| `encryption_public_key` | No | Path to the public key used to encrypt the stored secrets |
| `encryption_private_key` | No | Path to the private key used to decrypt the stored secrets |
| `access_token` | No | Cached user-scoped access token (stored encrypted; auto-populated and refreshed) |
| `access_token_expiry` | No | Expiry (epoch seconds) of the cached access token (auto-populated) |

### Profile sections

A `[profile <name>]` section (or `[default]`) holds a project context and references a tenant by name.

| Key | Required | Default | Description |
|-----|----------|---------|-------------|
| `tenant_name` | Yes | — | Name of the `[tenant <name>]` section this profile uses for credentials |
| `project_id` | No | — | Project UUID for this context |
| `project_name` | No | — | Project name (resolved to `project_id` during setup) |
| `output_format` | No | `table` | Output format: `table`, `json`, or `yaml` |

### Profile and tenant naming rules

- 1 to 64 characters
- Allowed: letters, digits, hyphens, underscores
- Must start with a letter or digit
- Pattern: `^[a-zA-Z0-9][a-zA-Z0-9_-]{0,63}$`

### File permissions

The config file is created with mode `0600` (owner read/write only) since it contains API keys and tokens.

### Example config

One tenant, two profiles that share its credentials:

```ini
# Credentials for one ICA tenant (shared by the profiles below)
[tenant umccr]
server_url = ica.illumina.com
x_api_key = ENCRYPTED:abc123def456...
encryption_public_key = /home/me/.icav2-cli-plugins/keys/id_rsa.pub
encryption_private_key = /home/me/.icav2-cli-plugins/keys/id_rsa
access_token = ENCRYPTED:eyJhbGciOi...
access_token_expiry = 1704070800

# Default profile — production project in the umccr tenant
[default]
tenant_name = umccr
project_id = 12345678-abcd-1234-efgh-123456789012
project_name = production-project
output_format = table

# Named profile — staging project in the SAME tenant (no duplicated credentials)
[profile staging]
tenant_name = umccr
project_id = 87654321-dcba-4321-hgfe-210987654321
project_name = staging-project
output_format = json
```

## User-scoped token model

ICAv2 access tokens are **scoped to the user, not to a single project**. A token generated from a tenant's API key can therefore be used across every project in that tenant.

Because of this, the cached access token lives on the **tenant** (`access_token` / `access_token_expiry` in the `[tenant <name>]` section), not on each profile. Switching between profiles that share a tenant reuses the same cached token, and the token is only regenerated when it is missing or close to expiry. This removes the per-project credential duplication of the previous format.

## Profile selection

Resolution happens in two layers. First the CLI selects *which profile* to load (and, through it, which tenant provides the credentials); then the environment-variable overrides below are applied on top.

Profile selection precedence (highest to lowest):

| Priority | Source | Example |
|----------|--------|---------|
| 1 | `--profile` CLI flag | `icav2 --profile staging projectdata ls /` |
| 2 | `ICAV2_PROFILE` env var | `export ICAV2_PROFILE=staging` |
| 3 | `ICAV2_TENANT_NAME` env var | Backward compatibility (treated as a profile name) |
| 4 | `[default]` profile in config | Fallback when nothing else is set |

The environment overrides `ICAV2_ACCESS_TOKEN`, `ICAV2_PROJECT_ID` and `ICAV2_BASE_URL` take precedence over the corresponding resolved values (see [Environment variable overrides](#environment-variable-overrides)).

### Examples

```bash
# Use the default profile
icav2 projectdata ls /

# Use a named profile via flag
icav2 --profile staging projectdata ls /

# Use a named profile via environment variable
export ICAV2_PROFILE=staging
icav2 projectdata ls /

# Environment variable overrides work on top of profiles
export ICAV2_PROFILE=staging
export ICAV2_PROJECT_ID=different-project-uuid
icav2 projectdata ls /  # Uses staging profile's tenant but a different project
```

## Commands

### icav2 configure set-tenant

Interactively configure a **tenant** (credentials only — no project). Prompts for the server URL and API key, validates the API key by generating a token, and saves the tenant. If encryption keys are available the API key (and cached token) are encrypted before being stored.

```bash
# Configure a tenant called "umccr"
icav2 configure set-tenant umccr
```

**Behavior:**

1. Prompts for `ICA server URL` (default: `ica.illumina.com`)
2. Prompts for `ICA API key` (required)
3. Validates the API key by generating a test token
4. Encrypts the API key when encryption keys are available
5. On success: writes the `[tenant <name>]` section to `~/.icav2-cli-plugins/config`
6. On failure: prints error, discards values, exits without modifying config

> **Tip:** Run `icav2 configure generate-keys` first if you want the stored API key to be encrypted.

### icav2 configure set-profile

Interactively configure a **profile** (project context). The profile name is a required argument. Prompts for the tenant name (which must already exist) and the project name, resolves the project name to a project id using the tenant's credentials, and saves the profile.

```bash
# Configure a named profile (the profile name is required)
icav2 configure set-profile staging
```

**Behavior:**

1. Prompts for `Tenant name` — must reference an existing `[tenant <name>]` section
2. Prompts for `Project name`
3. Resolves the project name to a `project_id` using the tenant's credentials
4. On success: writes the `[profile <name>]` (or `[default]`) section to the config
5. On failure: prints error, exits without modifying config

**Typical setup flow:**

```bash
# 1. Create encryption keys (optional, recommended)
icav2 configure generate-keys

# 2. Configure the tenant once (credentials)
icav2 configure set-tenant umccr

# 3. Configure one profile per project, all pointing at that tenant
icav2 configure set-profile default
icav2 configure set-profile staging
```

### icav2 configure export

Print shell `export` statements for a profile so its context can be loaded into the current shell (for example to hand off to the bundled `icav2` binary, scripts, or CI).

The profile is resolved from (highest precedence first): the optional `<profile>` positional argument, then the `ICAV2_PROFILE` environment variable. If neither is set, the `[default]` profile is used.

```bash
# Explicit profile (positional overrides ICAV2_PROFILE)
eval "$(icav2 configure export staging)"

# Or rely on ICAV2_PROFILE
export ICAV2_PROFILE=staging
eval "$(icav2 configure export)"
```

Four lines are emitted. `ICAV2_BASE_URL` is derived from the tenant's `server_url` as `https://<server-url>/ica/rest`:

```bash
export ICAV2_SERVER_URL=ica.illumina.com
export ICAV2_BASE_URL=https://ica.illumina.com/ica/rest
export ICAV2_PROJECT_ID=87654321-dcba-4321-hgfe-210987654321
export ICAV2_ACCESS_TOKEN=eyJhbGciOi...
```

The access token is the tenant's user-scoped token (generated/refreshed as needed), and the project id comes from the named profile.

### icav2 configure list

Display all configured profiles.

```bash
icav2 configure list
```

If no profiles are configured, the command tells you to run `icav2 configure set-profile` to create one.

### icav2 configure generate-keys

Generate an RSA key pair used to encrypt the API key (and cached access token) stored in a tenant. By default the keys are written to `~/.icav2-cli-plugins/keys/`.

```bash
# Generate a passphrase-protected key pair in the default location
icav2 configure generate-keys

# Generate a key pair without a passphrase
icav2 configure generate-keys --no-passphrase
```

Once the keys exist, `icav2 configure set-tenant` detects them automatically and encrypts the stored secrets.

## Token management

Access tokens are **user-scoped** and cached on the tenant (see [User-scoped token model](#user-scoped-token-model)). The cached token (`access_token`) and its expiry (`access_token_expiry`) are stored encrypted in the `[tenant <name>]` section and reused by every profile that points at that tenant.

### Refresh behavior

- If the cached token has **more than 3600 seconds** until expiry → use the cached token
- If the cached token has **3600 seconds or fewer** until expiry → regenerate from the API key
- If the cached token is **expired, missing, or malformed** → regenerate from the API key

## Environment variable overrides

These environment variables take precedence over resolved profile/tenant values:

| Variable | Effect |
|----------|--------|
| `ICAV2_ACCESS_TOKEN` | Used directly as the access token (must be a valid, non-expired JWT) |
| `ICAV2_PROJECT_ID` | Overrides the resolved `project_id` |
| `ICAV2_BASE_URL` | Overrides the URL constructed from the tenant's `server_url` |

**Important:** If `ICAV2_ACCESS_TOKEN` is set but contains an expired or malformed JWT, the CLI rejects it with an error. It does **not** fall back to the cached token — this is a hard error to prevent silent credential confusion.

## Directory layout

```
~/.icav2-cli-plugins/
├── config                          # Tenant + profile configuration (INI format, mode 0600)
├── bin/
│   ├── icav2                       # Python CLI wrapper (entry point)
│   └── _icav2                      # Bundled icav2 binary
├── keys/                           # RSA keys for encrypting stored secrets (optional)
├── pyenv/                          # Python virtual environment
└── autocompletion/                 # Completion scripts
```

## Deprecated commands

| Deprecated | Use instead |
|------------|-------------|
| `icav2 configure set` | `icav2 configure set-tenant` (credentials) **and** `icav2 configure set-profile` (project context) |
| `icav2 tokens export` | `icav2 configure export [<profile>]` (profile from the positional arg or `ICAV2_PROFILE`) |

Both deprecated commands still run but print a deprecation warning. New setups should use the two-level tenant/profile commands described above.
