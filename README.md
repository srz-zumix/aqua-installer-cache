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
          skip_install_aqua: ${{ steps.aqua-cache.outputs.cache-hit == 'true' }}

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
| `aqua_version` | The aqua version to cache. Use the same version as `aquaproj/aqua-installer`. | No | Unset (unversioned cache) |
| `working-directory` | The working directory where aqua config file is located | No | `${{ github.workspace }}` |
| `config-file` | Custom path to the aqua config file | No | Auto-detected |

When `config-file` is not specified, the action automatically searches for aqua config files in the order defined in [aqua's configuration file path documentation](https://aquaproj.github.io/docs/reference/config/#configuration-file-path).

## Outputs

| Name | Description |
| ------ | ------------- |
| `aqua-root-dir` | The aqua root directory path that was cached |
| `config-file-hash` | The SHA256 hash of the aqua config file(s) |
| `cache-hit` | `true` for an exact match, `false` for a partial match, or empty on a miss |

## Cache Key Strategy

When `aqua_version` is set, the action uses this cache key:

```text
aqua-installer-cache-versioned-{OS}-{ARCH}-{AQUA_VERSION}-{ROOT_PATH_HASH}-{CONFIG_HASH}
```

Partial restores are limited to the same OS, architecture, aqua version, and root directory. Run this action before `aqua-installer`, and pass an exact cache hit to `skip_install_aqua` as shown above to reuse the binary while still letting the installer configure `PATH` and run its usual tool setup.

When `aqua_version` is omitted, the action keeps the original unversioned key and restore behavior:

```text
aqua-installer-cache-{OS}-{ARCH}-{ROOT_PATH_HASH}-{CONFIG_HASH}
```

- **OS**: Runner OS (Linux, macOS, Windows)
- **ARCH**: Runner architecture (X64, ARM64, etc.)
- **ROOT_PATH_HASH**: SHA256 hash of the aqua root directory path
- **CONFIG_HASH**: SHA256 hash of all aqua config files

This ensures that:

- Different OS/architecture combinations have separate caches
- Different aqua root directories have separate exact keys
- Config changes produce a new exact key but can still restore a partial match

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
   - Attempts to restore cache using the generated key
   - Falls back to restore from partial key match if exact match not found
   - Saves cache for future runs

## License

[MIT](LICENSE)

## Related Projects

- [aqua](https://github.com/aquaproj/aqua) - Declarative CLI Version Manager
- [aqua-installer](https://github.com/aquaproj/aqua-installer) - GitHub Action to install aqua
