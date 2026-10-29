# Installation

- [Prerequisites](#prerequisites)
- [From release (recommended)](#from-release-recommended)
- [From source](#from-source)
- [Post-installation setup](#post-installation-setup)

## Prerequisites

You should have the following applications installed before continuing:

* `python3` (3.12 or later)
* `curl` (7.76 or later)
* `jq` (1.6 or later)
* `yq` (4.18 or later)
* `aws`
* `gh`

MacOS users should also install `coreutils` via `brew install coreutils`.

> **Note:** The `icav2` CLI binary is no longer required as a prerequisite. The installer downloads and bundles it automatically.

## From release (recommended)

Step 1: Head to the [releases page][releases_page] to download the release bundle.  

Step 2: Unzip the bundle and run `install.sh` from inside the extracted directory.

```bash
tar -xzf icav2-cli-plugins-*.tar.gz
cd icav2-cli-plugins-*/
bash install.sh
```

Step 3: Add the source line to your shell rc file (the installer will print the exact line):

```bash
# Add to ~/.bashrc or ~/.zshrc:
. "${HOME}/.icav2-cli-plugins/source.sh"
```

Step 4: Reload your terminal, then confirm the installation:

```bash
icav2 version
```

### Installer options

| Flag | Description |
|------|-------------|
| `--install-pandoc` | Install pandoc (required for `icav2 projectpipelines create-cwl-from-zip`) |
| `--no-autocompletion` | Skip autocompletion setup (for CI environments) |
| `--skip-binary` | Skip downloading the icav2 binary (use if already available) |

### What the installer creates

```
~/.icav2-cli-plugins/
├── config                    # Tenant + profile configuration (INI format, mode 0600)
├── bin/
│   ├── icav2                 # Python CLI wrapper (entry point)
│   └── _icav2                # Bundled icav2 binary (mode 0755)
├── keys/                     # RSA keys for encrypting stored secrets (optional)
├── pyenv/                    # Python virtual environment
├── autocompletion/           # Bash/zsh completion scripts
└── source.sh                 # Script to source in your rc file
```

### Upgrading from an older installation

If you have an existing `~/.icav2-cli-plugins/tenants/` directory from a previous installation, the installer will prompt you to migrate. The old directory is **not removed** so you can migrate at your own pace.

To set up credentials and a project context, configure the tenant once and then a profile:

```bash
icav2 configure set-tenant <tenant_name>
icav2 configure set-profile <profile_name>
```

Provide the same API key and server URL you used previously. See the [Configuration page](Configuration) for details.

## From source

Clone the repository and run the installer:

```bash
git clone https://github.com/umccr/icav2-cli-plugins
cd icav2-cli-plugins
bash install.sh
```

Follow the prompts, then add the source line to your rc file as instructed.

After reloading your terminal:

```bash
icav2 version
```

## Post-installation setup

After installation, configure a tenant (credentials) and at least one profile (project context):

```bash
# Step 1: tenant credentials — prompts for server URL and API key
icav2 configure set-tenant umccr

# Step 2: project context — profile name is required; prompts for tenant name and project name
icav2 configure set-profile default
```

This creates or updates `~/.icav2-cli-plugins/config`. Credentials are stored once on the tenant and shared by every profile that points at it.

To set up multiple named profiles in the same tenant:

```bash
icav2 configure set-profile production
icav2 configure set-profile staging
```

Then switch between them with:

```bash
export ICAV2_PROFILE=production
# or
icav2 --profile staging projectdata ls /
```

See the [Configuration page](Configuration) for full details.


[releases_page]: https://github.com/umccr/icav2-cli-plugins/releases
