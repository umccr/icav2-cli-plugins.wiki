# Context Handling

> **Note:** `icav2 projects enter` is **deprecated and no longer functional**. It no longer sets
> any context. Credentials, the ICA server, and the project context are now managed entirely
> through the two-level tenant/profile configuration system (`icav2 configure set-tenant` and
> `icav2 configure set-profile`). This page describes the single supported way to set and switch
> context.

- [How context is resolved](#how-context-is-resolved)
- [Configure a tenant and profile](#configure-a-tenant-and-profile)
  - [Generate encryption keys (optional)](#generate-encryption-keys-optional)
  - [List configured profiles](#list-configured-profiles)
- [Set the active context](#set-the-active-context)
  - [For a single command](#for-a-single-command)
  - [For the whole terminal session](#for-the-whole-terminal-session)
- [Resolution precedence](#resolution-precedence)
- [Example](#example)
- [Switching between contexts](#switching-between-contexts)

## How context is resolved

Credentials live in a `[tenant <name>]` section (ICA server URL and API key, shared by every
project in that tenant) and each project context lives in a `[profile <name>]` section that points
at a tenant. Both are stored in a single INI-style file at `~/.icav2-cli-plugins/config`. Instead
of mutating a shared session file, the plugin resolves the active profile (and therefore the active
project and tenant) per invocation. This lets you work in multiple contexts across separate
terminals without them conflicting.

See the [Configuration](Configuration) page for the full tenant/profile reference.

## Configure a tenant and profile

Configuration is two steps. First create a tenant (credentials) with `icav2 configure set-tenant`,
then create one or more profiles (project contexts) with `icav2 configure set-profile`. A profile
with no name configures the `default` profile.

```bash
# Step 1: configure the tenant once (prompts for server URL and API key)
icav2 configure set-tenant umccr

# Step 2: configure a profile that points at that tenant
#          (prompts for the tenant name and project name)
icav2 configure set-profile playground_v2
```

### Generate encryption keys (optional)

To store the API key encrypted rather than in plain text, generate an RSA key pair first. The keys
are detected automatically from the default location during `configure set-tenant`.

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

## Switching between contexts

> **Where profiles sit in the ICAv2 model:** Borrowing an AWS analogy, an ICAv2 *tenant* is like an
> AWS *organisation* and an ICAv2 *account* (the project level) is like an AWS *account*. This
> plugin's profiles operate at the project/account level — one level below the tenant. A profile
> does not switch tenants; it points at a server, an API key and a default project.

Configure the tenant once with `icav2 configure set-tenant <tenant_name>`, then configure one
profile per project context with `icav2 configure set-profile <profile_name>`, then switch between
them with the `--profile` flag or the `ICAV2_PROFILE` environment variable:

```bash
# Configure the tenant once (prompts for server URL and API key)
icav2 configure set-tenant umccr

# Configure a profile per context (prompts for tenant and project name)
icav2 configure set-profile production
icav2 configure set-profile staging

# Use a profile for a single command
icav2 --profile production projectdata ls /

# Or select a profile for the whole terminal session
export ICAV2_PROFILE=production
icav2 projectdata ls /
```

See the [Configuration page](Configuration) for the full profile reference.
