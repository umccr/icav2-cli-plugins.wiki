# Context Handling

> **Note:** `icav2 projects enter` is **deprecated and no longer functional**. It no longer sets
> any context. Credentials, the ICA server, and the project context are now managed entirely
> through the profile-based configuration system (`icav2 configure set`). This page describes the
> single supported way to set and switch context.

- [How context is resolved](#how-context-is-resolved)
- [Configure a profile](#configure-a-profile)
  - [Generate encryption keys (optional)](#generate-encryption-keys-optional)
  - [List configured profiles](#list-configured-profiles)
- [Set the active context](#set-the-active-context)
  - [For a single command](#for-a-single-command)
  - [For the whole terminal session](#for-the-whole-terminal-session)
- [Resolution precedence](#resolution-precedence)
- [Example](#example)
- [Switching tenants](#switching-tenants)

## How context is resolved

Each profile stores the ICA server URL, API key, and the default project for that context in a
single INI-style file at `~/.icav2-cli-plugins/config`. Instead of mutating a shared session file,
the plugin resolves the active profile (and therefore the active project) per invocation. This lets
you work in multiple contexts across separate terminals without them conflicting.

See the [Configuration](Configuration) page for the full profile reference.

## Configure a profile

Create or update a profile with `icav2 configure set`. With no name it configures the `default`
profile; pass a name to configure a named profile. The command prompts for the ICA server URL, API
key, tenant name, and project name, validates the API key, and resolves the project name to a
project ID before saving.

```bash
# Configure the default profile
icav2 configure set

# Configure a named profile
icav2 configure set playground_v2
```

### Generate encryption keys (optional)

To store the API key encrypted rather than in plain text, generate an RSA key pair first. The keys
are detected automatically from the default location during `configure set`.

```bash
icav2 configure generate-keys
```

### List configured profiles

```bash
icav2 configure list
```

## Set the active context

Switching context means selecting which profile is active. There are two ways to do this.

### For a single command

Use the `--profile` flag to select a profile for one invocation:

```bash
icav2 --profile playground_v2 projectdata ls /
```

### For the whole terminal session

Export `ICAV2_PROFILE` to select a profile for every subsequent command in the terminal:

```bash
export ICAV2_PROFILE=playground_v2
icav2 projectdata ls /
```

## Resolution precedence

When the plugin determines which profile to load, sources are applied highest to lowest:

| Priority | Source |
|----------|--------|
| 1 | `--profile` CLI flag |
| 2 | `ICAV2_PROFILE` env var |
| 3 | `ICAV2_TENANT_NAME` env var (backward compatibility, treated as a profile name) |
| 4 | `[default]` profile in the config file |

On top of the selected profile, the environment variables `ICAV2_ACCESS_TOKEN`, `ICAV2_PROJECT_ID`,
and `ICAV2_BASE_URL` override the corresponding profile values. For example, setting
`ICAV2_PROJECT_ID` switches the project context without changing the active profile:

```bash
export ICAV2_PROFILE=playground_v2
export ICAV2_PROJECT_ID=<another-project-uuid>
icav2 projectdata ls /   # Uses the playground_v2 profile but targets a different project
```

## Example

Select the `playground_v2` profile for the current terminal, then confirm the context by listing
the project root:

```bash
export ICAV2_PROFILE=playground_v2
icav2 projectdata ls /
```

```text
reference_data/
test_data/
```

## Switching tenants

Credentials for each tenant are stored as a named profile in `~/.icav2-cli-plugins/config`.
Configure one profile per tenant with `icav2 configure set <profile_name>`, then switch between
them with the `--profile` flag or the `ICAV2_PROFILE` environment variable:

```bash
# Configure a profile per tenant (prompts for server URL, API key, tenant and project name)
icav2 configure set production
icav2 configure set staging

# Use a profile for a single command
icav2 --profile production projectdata ls /

# Or select a profile for the whole terminal session
export ICAV2_PROFILE=production
icav2 projectdata ls /
```

See the [Configuration page](Configuration) for the full profile reference.
