[![Support me on Ko-fi](https://storage.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/F4R628CDZE)

# 7days: Dependency Release Age Enforcement

`7days` sets a 7-day minimum release age on your package managers. A dependency has to be public for a week before you can install it, which gives the community time to spot and pull malicious releases.

## How it works
The package manager ignores any version published less than 7 days ago. Malicious or broken releases are usually caught and removed within that window, before they reach your machine.

## Supported Package Managers

| Manager | Configuration Key | Minimum Version | Configuration Path/Method |
| :--- | :--- | :--- | :--- |
| **npm** | `min-release-age` | v11.10.0+ | `~/.npmrc` |
| **pnpm** | `minimum-release-age` | v10.16.0+ | `pnpm config` (minutes) |
| **Yarn** | `npmMinimalAgeGate` | v4.10.0+ | `.yarnrc.yml` |
| **Bun** | `minimumReleaseAge` | v1.3.0+ | `bunfig.toml` (seconds) |
| **Deno** | `minimumDependencyAge`| v2.6.0+ | `.deno.json` |
| **pip** | `uploaded-prior-to` | v26.0.0+ | `pip.conf` & Environment Variable (v26.1+ supports `P7D` dynamic gate) |
| **pipx** | N/A | v1.7.0+ | Inherits pip/uv environment |
| **uv** | `--exclude-newer` | v0.5.0+ | `UV_EXCLUDE_NEWER` |
| **Conda** | `exclude_newer` (26.9+); `cooldown` (26.3-26.8, legacy) | v26.3.0+ | `conda config` |
| **Cargo** | `registry.global-min-publish-age` | v1.100.0+ (1.94-1.99: crates.io quarantine only) | `~/.cargo/config.toml` |
| **Gradle** | audit-only | N/A | `audit_7days.py` scan |
| **Composer** | `config.policy.cooldown.period` | v2.11.0+ (older: audit-only) | `composer.json` / `COMPOSER_POLICY_COOLDOWN_PERIOD`; `audit_7days.py` scan for older versions |
| **Ruby** | mirror | N/A | `source "https://beta.gem.coop/cooldown"` |

## Intended Usage
This is meant for development and personal workstations. For production or corporate infrastructure, use an internal artifact repository (e.g., Artifactory, Nexus) with its own auditing and promotion workflow.

## Components

### Configuration Script (`setup_7days.py`)
Configures the package managers installed on your machine. For tools that only accept an absolute timestamp (e.g., `pip` before 26.1), it adds a line to your shell profile (`.bashrc`, `.zshrc`) that computes the date on each shell start, so the 7-day window keeps rolling.
```bash
python3 setup_7days.py
```

### Audit Tool (`audit_7days.py`)
Reads project lockfiles, queries the registry APIs, and lists any dependency released within the last 7 days.
```bash
# Ecosystem-specific scan
python3 audit_7days.py --npm --pip --pipx --cargo --composer --gradle

# Comprehensive scan
python3 audit_7days.py --all
```
**Supported Lockfiles:** `package-lock.json`, `pnpm-lock.yaml`, `poetry.lock`, `requirements.txt`, `composer.lock`, `Cargo.lock`, `gradle.lockfile`. (Note: `pipx` uses system list).

## Verification Suite
The tests run in Docker and cover each supported package manager.

### Automated Suite
One script builds the image and runs all tests (unit, integration, empirical).
```bash
bash tests/run_tests.sh
```

### Manual Execution
*   **Environment Setup**
    ```bash
    docker build -t 7days-test -f tests/Dockerfile .
    ```
*   **Unit Tests:** Tests the script logic with mocked dependencies.
    ```bash
    docker run --rm 7days-test python3 tests/test_setup_7days.py
    ```
*   **Structural Integration:** Checks that config files are written to the right places.
    ```bash
    docker run --rm 7days-test python3 tests/test_7days_docker.py
    ```
*   **Empirical Verification:** Installs packages of known ages and checks that new ones are blocked or downgraded.
    ```bash
    docker run --rm 7days-test python3 tests/empirical_test.py
    ```

## Known Limitations

*   **Composer:** `setup_7days.py` does not configure it. Composer 2.11+ has a cooldown, which you set yourself with `config.policy.cooldown.period` in `composer.json` or `COMPOSER_POLICY_COOLDOWN_PERIOD="7 days"`. Older versions have no age gate, so run `audit_7days.py --composer` after installing.
*   **Homebrew:** No age gate, and the maintainers don't plan to add one. See [Homebrew Issue #21129](https://github.com/Homebrew/brew/issues/21129). Use `brew audit` or review updates by hand.

## Manual Overrides
To skip the age check for one command (e.g., an urgent security patch):
*   **npm/Bun:** `--min-release-age 0`
*   **pip:** `--uploaded-prior-to ""`
*   **uv:** `--exclude-newer ""`
*   **Yarn:** `--ignore-age-gate`
*   **Cargo:** `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow`
*   **Composer:** `--no-cooldown`

## Credits

Developed by kronicd & swarley

## Contributions

Contributions are welcome. If you add a package manager, include tests in your pull request.