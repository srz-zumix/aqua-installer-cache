# aqua-installer-cache

Cache aqua install directory using [actions/cache](https://github.com/actions/cache).

This GitHub Action caches the [aqua](https://aquaproj.github.io/) installation directory to avoid GitHub API rate limits and speed up CI/CD by reusing the aqua binary, packages, and registries.

## Features

- 🚀 Automatically caches aqua packages and registries
- 🛡️ Prevents GitHub API rate limit issues
- 🔍 Auto-detects aqua configuration files
- 🌐 Supports multiple aqua config files (including `AQUA_GLOBAL_CONFIG`)
- 💻 Works on Linux, macOS, and Windows runners
- 🎯 Supports version-specific caches for the aqua binary

## Usage

```yaml
- uses: zumix/aqua-installer-cache@v0
```

### Basic Example

```yaml
name: CI

on: pull_request

jobs:
  test:
    runs-on: ubuntu-latest
    env:
      AQUA_VERSION: v2.56.0
    steps:
      - uses: actions/checkout@v6

      - uses: zumix/aqua-installer-cache@v0
        id: aqua-cache
        with:
          aqua_version: ${{ env.AQUA_VERSION }}

      - name: Install aqua
        uses: aquaproj/aqua-installer@611554c6f0137ba41c8dd15aca8bee82504ea461 # v4.1.1
        with:
          aqua_version: ${{ env.AQUA_VERSION }}
          skip_install_aqua: ${{ steps.aqua-cache.outputs.aqua-cache-hit == 'true' }}

      - name: Run tests
        run: |
          # Your tools installed by aqua are now available
          your-tool --version
```

### With Custom Working Directory

```yaml
- uses: zumix/aqua-installer-cache@v0
  with:
    working-directory: ./path/to/project
```

## Inputs

| Name | Description | Required | Default |
| ------ | ------------- | ---------- | --------- |
| `aqua_version` | The aqua executable version to cache. Use the same version as `aquaproj/aqua-installer`. | No | Unset (cache tools only) |
| `working-directory` | The working directory where aqua config file is located | No | `${{ github.workspace }}` |
| `config-file` | Custom path to the aqua config file | No | Auto-detected |

When `config-file` is not specified, the action automatically searches for aqua config files in the order defined in [aqua's configuration file path documentation](https://aquaproj.github.io/docs/reference/config/#configuration-file-path).

## Outputs

| Name | Description |
| ------ | ------------- |
| `aqua-root-dir` | The aqua root directory path that was cached |
| `config-file-hash` | The SHA256 hash of the aqua config file(s) |
| `cache-hit` | Tools cache: `true` for an exact match, `false` for a partial match, or empty on a miss |
| `aqua-cache-hit` | `true` when the requested aqua executable was restored, otherwise empty |

## Cache Key Strategy

The action uses two independent caches:

```text
aqua-installer-cache-tools-{OS}-{ARCH}-{ROOT_PATH_HASH}-{CONFIG_HASH}
aqua-installer-cache-binary-{OS}-{ARCH}-{ROOT_PATH_HASH}-{AQUA_VERSION}
```

- **Installed tools and registries**: Always cached, excluding the aqua executable. Changing `aqua_version` does not affect this cache. If the config changes, a partial restore can reuse the cache for the same OS, architecture, and aqua root directory.
- **aqua executable**: Cached only when `aqua_version` is set, with no fallback to another version. Config changes do not affect this cache.

Run this action before `aqua-installer` and pass `aqua-cache-hit` to `skip_install_aqua` as shown above. The installer still configures `PATH` and runs its usual tool setup.

## How It Works

1. **Detect aqua root directory**:
   - Uses `AQUA_ROOT_DIR` environment variable if set
   - Otherwise uses OS-specific default paths:
     - Windows: `%LOCALAPPDATA%\aquaproj-aqua`
     - Linux/macOS: `$XDG_DATA_HOME/aquaproj-aqua` or `~/.local/share/aquaproj-aqua`

2. **Find config files**:
   - Uses specified `config-file` input if provided
   - Otherwise auto-detects aqua config file in working directory
   - Also includes any files specified in `AQUA_GLOBAL_CONFIG` environment variable

3. **Calculate hash**:
   - Computes SHA256 hash of all detected config files
   - Used as part of the cache key

4. **Cache/Restore**:
   - Restores installed tools and, if requested, the aqua executable independently
   - Falls back to a partial key match only for installed tools
   - Saves cache for future runs

## License

[MIT](LICENSE)

## Related Projects

- [aqua](https://github.com/aquaproj/aqua) - Declarative CLI Version Manager
- [aqua-installer](https://github.com/aquaproj/aqua-installer) - GitHub Action to install aqua
