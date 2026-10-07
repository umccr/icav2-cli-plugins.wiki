# Configuration (Profiles)

- [Overview](#overview)
- [Config file format](#config-file-format)
- [Profile selection](#profile-selection)
- [Commands](#commands)
  - [icav2 configure set](#icav2-configure-set)
  - [icav2 configure list](#icav2-configure-list)
  - [icav2 configure generate-keys](#icav2-configure-generate-keys)
- [Token management](#token-management)
- [Environment variable overrides](#environment-variable-overrides)
- [Directory layout](#directory-layout)
- [Migrating from legacy tenants](#migrating-from-legacy-tenants)

## Overview

The icav2-cli-plugins use an **AWS CLI-style profile configuration** to manage credentials and project context. Profiles are stored in a single INI-style config file at `~/.icav2-cli-plugins/config`.

This approach replaces the previous shell-function-based tenant/project management and provides:

- Standalone operation — no need to source shell functions
- Named profiles for switching between tenants/projects
- Works in subshells, scripts, and CI/CD pipelines
- Per-profile token caching with automatic refresh
- Backward compatibility with existing environment variables

## Config file format

The config file uses INI-style sections:

```ini
# Default profile (used when no profile is explicitly selected)
[default]
server_url = ica.illumina.com
x_api_key = abc123def456...
project_id = 12345678-abcd-1234-efgh-123456789012
project_name = my-project
output_format = table

# Named profile
[profile production]
server_url = ica.illumina.com
x_api_key = ghi789jkl012...
project_name = production-project
output_format = json

# Another named profile
[profile staging]
server_url = ica.illumina.com
x_api_key = mno345pqr678...
project_name = staging-project
```

### Supported keys

| Key | Required | Default | Description |
|-----|----------|---------|-------------|
| `server_url` | No | `ica.illumina.com` | ICA server hostname |
| `x_api_key` | Yes | — | API key for token generation |
| `project_id` | No | — | Default project UUID |
| `project_name` | No | — | Default project name (informational) |
| `tenant_name` | No | — | Tenant name associated with the profile (informational) |
| `token_tid` | No | — | Tenant ID from token (auto-populated) |
| `output_format` | No | `table` | Output format: `table`, `json`, or `yaml` |
| `encryption_public_key` | No | — | Path to the public key used to encrypt the stored API key (auto-populated when encryption is enabled) |
| `encryption_private_key` | No | — | Path to the private key used to decrypt the stored API key (auto-populated when encryption is enabled) |

### Profile naming rules

- 1 to 64 characters
- Allowed: letters, digits, hyphens, underscores
- Must start with a letter or digit
- Pattern: `^[a-zA-Z0-9][a-zA-Z0-9_-]{0,63}$`

### File permissions

The config file is created with mode `0600` (owner read/write only) since it contains API keys.

## Profile selection

Resolution happens in two layers. First the CLI selects *which profile* to load, then the
environment-variable overrides below are applied on top of the loaded profile.

Profile selection precedence (highest to lowest):

| Priority | Source | Example |
|----------|--------|---------|
| 1 | `--profile` CLI flag | `icav2 --profile prod projectdata ls /` |
| 2 | `ICAV2_PROFILE` env var | `export ICAV2_PROFILE=prod` |
| 3 | `ICAV2_TENANT_NAME` env var | Backward compatibility (treated as a profile name) |
| 4 | `[default]` section in config | Fallback when nothing else is set |

The environment overrides `ICAV2_ACCESS_TOKEN`, `ICAV2_PROJECT_ID` and `ICAV2_BASE_URL` take
precedence over the corresponding values from the selected profile (see
[Environment variable overrides](#environment-variable-overrides)).

### Examples

```bash
# Use the default profile
icav2 projectdata ls /

# Use a named profile via flag
icav2 --profile production projectdata ls /

# Use a named profile via environment variable
export ICAV2_PROFILE=production
icav2 projectdata ls /

# Environment variable overrides work on top of profiles
export ICAV2_PROFILE=production
export ICAV2_PROJECT_ID=different-project-uuid
icav2 projectdata ls /  # Uses production profile but different project
```

## Commands

### icav2 configure set

Interactively configure a profile. Prompts for server URL, API key, tenant name, and project name, then validates the API key by attempting token generation before saving. If encryption keys are available, the API key is encrypted before being stored.

```
Usage:
    icav2 configure set help
    icav2 configure set [<profile_name>] [--no-encrypt] [--public-key=<path>] [--private-key=<path>]

Description:
    Interactively configure a profile. Prompts for server_url, x_api_key,
    tenant_name, and project_name. Validates the API key and resolves the
    project name to a project ID before saving.

Options:
    <profile_name>          Name of the profile to configure (defaults to 'default')
    --no-encrypt            Store API key in plain text even if encryption keys exist
    --public-key=<path>     Path to public key for encryption
    --private-key=<path>    Path to private key (stored in profile for decryption)
```

**Examples:**

```bash
# Configure the default profile
icav2 configure set

# Configure a named profile
icav2 configure set production

# Store the API key in plain text
icav2 configure set production --no-encrypt
```

**Behavior:**

1. Prompts for `ICA server URL` (default: `ica.illumina.com`)
2. Prompts for `ICA API key` (required)
3. Prompts for `Tenant name` (optional)
4. Prompts for `Project name` (optional)
5. Validates the API key by generating a test token
6. Resolves the project name to a project ID (if provided)
7. Encrypts the API key when encryption keys are available (unless `--no-encrypt` is set)
8. On success: saves the profile to `~/.icav2-cli-plugins/config`
9. On failure: prints error, discards values, exits without modifying config

> **Tip:** Run `icav2 configure generate-keys` first if you want the stored API key to be encrypted.

### icav2 configure list

Display all configured profiles.

```
Usage:
    icav2 configure list

Description:
    Display all configured profiles in a table format showing
    the profile name and server URL.
```

**Example output:**

```
Profile              Server URL
-------------------- ----------------------------------------
default              ica.illumina.com
production           ica.illumina.com
staging              ica.illumina.com
```

If no profiles are configured, displays:

```
No profiles configured. Run 'icav2 configure set' to create one.
```

### icav2 configure generate-keys

Generate an RSA key pair used to encrypt the API key (and cached access token) stored in a profile. By default the keys are written to `~/.icav2-cli-plugins/keys/`.

```
Usage:
    icav2 configure generate-keys help
    icav2 configure generate-keys [--private-key=<path>] [--public-key=<path>] [--no-passphrase]

Description:
    Generate an RSA key pair for encrypting API keys in the config file.

    By default, keys are stored at:
      Private: ~/.icav2-cli-plugins/keys/id_rsa
      Public:  ~/.icav2-cli-plugins/keys/id_rsa.pub

Options:
    --private-key=<path>    Path to write the private key
    --public-key=<path>     Path to write the public key
    --no-passphrase         Do not protect the private key with a passphrase
```

**Examples:**

```bash
# Generate a passphrase-protected key pair in the default location
icav2 configure generate-keys

# Generate a key pair without a passphrase
icav2 configure generate-keys --no-passphrase
```

Once the keys exist, `icav2 configure set` detects them automatically and encrypts the API key before writing it to the config file.

## Token management

Access tokens are cached per profile to avoid regenerating on every CLI invocation.

### Cache location

```
~/.icav2-cli-plugins/cache/<profile_name>/session.yaml
```

### Cache format

```yaml
access_token: eyJhbGciOi...
token_epoch: 1704067200
```

### Refresh behavior

- If cached token has **more than 3600 seconds** until expiry → use cached token
- If cached token has **3600 seconds or fewer** until expiry → regenerate from API key
- If cached token is **expired** → regenerate from API key
- If cache file is **missing or malformed** → regenerate from API key

Token cache files are created with mode `0600`.

## Environment variable overrides

These environment variables take precedence over profile values:

| Variable | Effect |
|----------|--------|
| `ICAV2_ACCESS_TOKEN` | Used directly as the access token (must be a valid, non-expired JWT) |
| `ICAV2_PROJECT_ID` | Overrides the profile's `project_id` |
| `ICAV2_BASE_URL` | Overrides the URL constructed from `server_url` |

**Important:** If `ICAV2_ACCESS_TOKEN` is set but contains an expired or malformed JWT, the CLI will reject it with an error. It does **not** fall back to the profile token — this is a hard error to prevent silent credential confusion.

## Directory layout

```
~/.icav2-cli-plugins/
├── config                          # Profile configuration (INI format)
├── bin/
│   ├── icav2                       # Python CLI wrapper (entry point)
│   └── _icav2                      # Bundled icav2 binary
├── cache/
│   └── <profile_name>/
│       └── session.yaml            # Cached access token
├── pyenv/                          # Python virtual environment
├── autocompletion/                 # Completion scripts
└── tenants/                        # Legacy tenant configs (if present)
```

## Migrating from legacy tenants

If you previously used `icav2 tenants init` to set up tenants, those configurations remain functional. To migrate to profiles:

1. For each tenant, run `icav2 configure set <tenant_name>`
2. Provide the same API key and server URL
3. Once all tenants are migrated, you can switch using `ICAV2_PROFILE=<tenant_name>`

The legacy `tenants/` directory is not removed automatically. Both systems coexist:

- **Profile system** (recommended): uses `~/.icav2-cli-plugins/config` and `ICAV2_PROFILE`
- **Legacy system**: uses `~/.icav2-cli-plugins/tenants/` and `ICAV2_TENANT_NAME`

If `ICAV2_TENANT_NAME` is set and `ICAV2_PROFILE` is not, the tenant name is treated as a profile name for lookup in the config file.
