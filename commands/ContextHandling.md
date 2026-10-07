# Context Handling

> **Note:** Credentials and the default project are now managed with the profile-based
> configuration system (`icav2 configure set`). See [Configuration](Configuration) for the
> supported workflow. This page covers switching the *project* context within a terminal
> session with `icav2 projects enter`.

- [Local project contexts](#local-project-contexts)
  - [Help page](#help-page)
  - [Enter a context locally](#enter-a-context-locally)
  - [Enter a context globally](#enter-a-context-globally)
  - [Autocompletion](#autocompletion)
  - [Example](#example)
- [Switching tenants](#switching-tenants)

## Local project contexts

The icav2 cli binary uses the `~/.icav2/.session.ica.yaml` file to handle project contexts by
setting the 'project-id' key.

This can cause conflicts for users working in multiple contexts in separate terminal sessions.

With the icav2 cli plugin we can work around this by masking `icav2 projects enter` as a function
that updates the `ICAV2_PROJECT_ID` env var for the current terminal instead.

### Help page

```text
Usage: icav2 projects enter [projectname] [--global] [--help]
This command sets the project context for future commands by updating
the ICAV2_PROJECT_ID env var.  If you wish to set the project id globally, please
use the --global parameter

Example:
  icav2 projects enter playground_v2

Parameters:
  -g, --global set project id globally
  -h, --help   help for enter
```

### Enter a context locally

Use the following code to enter a context in your current terminal

```
icav2 projects enter <project_name>
```

### Enter a context globally

You can still enter contexts globally, as one would with the original icav2 projects enter command.

Use the `-g` option to enter the context in all terminals.

Note this will NOT affect existing terminals with the env var ICAV2_PROJECT_ID set.

```
icav2 projects enter -g <project_name>
```

### Autocompletion

You can press `<tab>` to produce a list of available project contexts

### Example

Enter the `playground_v2` project in the current terminal, then confirm the context by
listing the project root:

```bash
icav2 projects enter playground_v2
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
