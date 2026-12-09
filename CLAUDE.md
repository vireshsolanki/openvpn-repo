# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Standalone repo (vireshsolanki/openvpn-repo, not a GitHub fork), built on angristan/openvpn-install, which started from Nyr/openvpn-install; keep the MIT licence and the credits in README.md. A single self-contained Bash script (`openvpn-install.sh`, ~6000 lines) that installs, configures, and manages an OpenVPN server on a wide range of Linux distributions. It is meant to be run as root on the target server. There is no build step — the script _is_ the product. Everything else in the repo is documentation, tests, and CI tooling.

## Common commands

```bash
# Run the script (must be root, requires /dev/net/tun)
./openvpn-install.sh                      # no command, on a terminal: guided menu
./openvpn-install.sh install [options]    # non-interactive install
./openvpn-install.sh client add <name>    # CLI client management
./openvpn-install.sh client reset-mfa <name>
./openvpn-install.sh server mfa enable    # also: disable
./openvpn-install.sh server dns vpc <cidr> # private network DNS resolver
./openvpn-install.sh <cmd> --help         # per-command help

# Integration tests (Docker-based, see Makefile)
make test                                 # default distro (ubuntu:24.04)
make test-ubuntu-22.04                    # a specific distro target
make test BASE_IMAGE=debian:12            # arbitrary base image
make test-all                             # every supported distro, sequentially
make test-logs / test-shell-server        # debugging a running test
make test-clean                           # tear down + remove images/volumes

# Linting (CI runs super-linter; locally just run shellcheck)
shellcheck openvpn-install.sh
```

There is no single-test runner: the test harness is the full server+client container pair (`test/Dockerfile.server` + `test/Dockerfile.client`, driven by `docker-compose.yml` and the `*-entrypoint.sh` scripts). To iterate on one distro, use `make test BASE_IMAGE=<image>` and watch with `make test-logs`. `make` lists per-distro targets from `ubuntu-18.04` through `opensuse-tumbleweed`.

CI (`.github/workflows/`): `lint.yml` runs super-linter (shellcheck, editorconfig, prettier, gitleaks), `docker-test.yml` runs the Docker matrix (includes `*-mfa` jobs), `do-test.yml` is gated to the original author's repo and is skipped here, `update-easyrsa-hash.yml` maintains the Easy-RSA hash pin. Several distro jobs (Debian 11, openSUSE, some EL/Fedora, Ubuntu 18.04/20.04) fail for environment reasons (Unbound `SERVFAIL`, no NAT table, image builds); Ubuntu 22.04/24.04 and Debian 12 are the ones that must stay green.

## Architecture

The script has two layers that grew at different times — recognize which one you're editing:

1. **CLI / UX layer** (top of file, up to `parse_args`, functions written as `name()`):
   - `parse_args` is the entry point (last line of file calls it). It dispatches subcommands to `cmd_install`, `cmd_client_add`, `cmd_server_status`, etc.
   - `cmd_*` functions parse flags, then **set global UPPERCASE variables** and call into the legacy core. They are thin wrappers, not the implementation.
   - Logging (`log_info`/`log_warn`/`log_error`/`log_fatal`/`log_success`/`log_debug`), validation (`validate_*`, `is_valid_*`), and interactive prompt helpers (`select_from_array`, `prompt_yes_no`, `prompt_validated`) live here.
   - `set_installation_defaults` fills in any global left unset by CLI flags; `validate_configuration` then catches bad values.

2. **Core implementation layer** (after `parse_args`, functions written as `function name()`):
   - The real work: `installOpenVPN`, `installQuestions` (interactive equivalent of the `install` flag parsing), `newClient`, `revokeClient`, `renewClient`, `renewServer`, `removeOpenVPN`, `listClients`, `listConnectedClients`, `installUnbound`, `installOpenVPNRepo`, etc.
   - `initialCheck` → `isRoot` / `tunAvailable` / `checkOS` gate everything.
   - `manageMenu` / `installQuestions` drive the interactive flow; the `cmd_*` wrappers replicate the same global-variable contract non-interactively.

**Control flow contract:** configuration is passed around almost entirely through global UPPERCASE variables (`ENDPOINT`, `IP`, `PORT`, `PROTOCOL`, `CIPHER`, `CERT_TYPE`, `DNS`, `CLIENT_IPV4`/`CLIENT_IPV6`, `VPN_SUBNET_IPV4`, `AUTH_MODE`, `PASS`, `CLIENT`, `NEW_CLIENT`, `TUNNEL_MODE`/`VPN_ROUTES`, etc.), not function arguments. Interactive mode sets them via `installQuestions`; CLI mode sets them via `cmd_*`; both then call the same core function. When adding an option, wire it through all three: the CLI flag parser (`cmd_install` and friends), `installQuestions`, and `set_installation_defaults`/`validate_configuration` — the split-tunnel commit (`--tunnel`/`--route`, `TUNNEL_MODE`/`VPN_ROUTES`, `validate_vpn_routes`, `cidr_to_netmask`) is a recent worked example of the full wiring.

### Features specific to this repo

- **MFA** (certificate + password + TOTP): `isMfaEnabled` (marker block `# BEGIN openvpn-install MFA` in server.conf) is the single source of truth. `writeMfaServerFiles` writes `/etc/pam.d/openvpn` and two scripts, `addMfaServerConfig` adds the plugin line, `enrollClientMfa`/`resetClientMfa`/`removeClientMfa` manage per-client secrets, `enableMfa`/`disableMfa` retrofit a running server (backup + rollback via `restartOpenVPNChecked`). The code has its own field through `static-challenge`; the plugin line must map every PAM prompt (`login`, `Verification`, `Password`) or logins fail with "Conversation error". Not supported on Amazon Linux 2023.
- **Secrets never go through `log_*`/`run_cmd`** (they write to `openvpn-install.log`). `showMfaSecretOnce` prints to the terminal only.
- **Per-client folders**: `getClientDir`/`ensureClientDir` give `<home>/openvpn-clients/<name>/` (profile, `-mfa.txt`, `-mfa.png`, optional `-linux.ovpn`); `removeClientDirs` cleans up on revoke.
- **Private network DNS**: DNS provider `vpc` (`--vpc-cidr`, `--vpc-dns`, `applyVpcDefaults`, `vpc_resolver_for_cidr` = network address + 2); `setPrivateResolver` changes an existing server. Unbound private domains: `changePrivateDomain`, `server dns add|remove|list`.
- **Interactive defaults**: every question's default must be the recommended answer so pressing Enter all the way through gives a working install. Check this with an expect run that only sends Enter.

### Key cross-cutting concerns

- **Output discipline:** all user-facing output must go through the `log_*` functions. `test/validate-output.sh` fails the build on any unformatted line. `run_cmd` / `run_cmd_fatal` wrap external commands and respect `VERBOSE`. Setting `OUTPUT_FORMAT=json` suppresses log output entirely (used by `--format json`), so never `echo` data that JSON consumers would see.
- **Auth modes:** two parallel models exist — `pki` (CA + CRL, default) and `fingerprint` (OpenVPN 2.6+ peer-fingerprint, no CA). Client add/list/revoke/renew each branch on `AUTH_MODE` (`getAuthMode`, `getClientsFromFingerprints`, fingerprint helpers). Changes to client management usually need both code paths.
- **Easy-RSA pinning:** `EASYRSA_VERSION` and `EASYRSA_SHA256` are `readonly` constants near the top. The `.github/workflows/update-easyrsa-hash.yml` workflow (triggered by Renovate `renovate/` branches) auto-recomputes the SHA when the version bumps — don't hand-edit the hash to mismatch the version.
- **OS / version gating:** `checkOS` sets `$OS` and friends; capability checks (`openvpnVersionAtLeast`, `kernelVersionAtLeast`, `isDCOAvailable`, `version_ge`) guard feature use. The script targets only systemd-based distros on amd64.

## Conventions

- Shell formatting follows `.editorconfig`: **tabs, width 4** for `.sh` files. JSON/YAML use biome (2 spaces). Match the existing style; CI lints with shellcheck via super-linter.
- Heredoc help text: continuation lines must be tabs only (editorconfig lint rejects spaces after tabs).
- Test passwords in `test/` need a `# gitleaks:allow` comment.
- The script header carries intentional `shellcheck disable=SC1091,SC2034` directives (dynamic sourcing + indirectly-used globals). Keep new globals consistent with that pattern rather than fighting SC2034.

## Working agreements (from AGENTS.md)

- Use the `gh` CLI for GitHub interactions, but **do not post comments on the developer's behalf**.
- When changing behavior, check whether `README.md`, `FAQ.md`, and the tests need updating too.
- Keep the script and docs accessible to a moderately technical audience.
- Keep PR descriptions concise (no test plan section).
- Don't amend commits and force-push unless explicitly told to.
