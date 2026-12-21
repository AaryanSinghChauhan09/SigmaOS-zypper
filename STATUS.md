# SigmaOS-zypper — status & agent rules

> Living status for agents. Registry truth: `SigmaOS-meta/COMPONENTS.toml`.
> Generic fleet rules: `AGENTS.md`. This file adds component-specific state.

## Component

- **Kind:** package_manager · **Language:** shell · **Stability:** unstable
- **Category:** Package Management
- **Description:** openSUSE / SUSE zypper wrapper for SigmaOS. Delegates to the system's zypper while tracking installs in the SigmaOS solver DB. Supports install, remove, and search actions. Reads /etc/os-release to select the correct SUSE repository.

## Working status

- **Maturity:** Stable
- **Recorded evidence:** Wrapper scripts tested on target distro
- **Build:** n/a — scripts run directly
- **Test:** `bash -n` + smoke `--help`
- **Lint/format:** `shellcheck -S warning`
- **CI workflow:** present
- **Test suite:** none detected
- **Next milestone:** Integration with sigmaos-pm dispatcher

## Connection status (interconnect)

- **Provides:** `package_manager`
- **Depends on:**
- —
- **`tools-sigmaos.sh`:** present (v2.1 interconnect)
- **Docs:** github-wiki

## Agent rules — inspired by open-source counterparts

- Behavioral reference: **local component** — match its CLI/output conventions and edge-case handling where they do not conflict with SigmaOS identity; document deliberate divergences in the wiki.

Fleet rules still apply (see `AGENTS.md`): single `main`, `#![forbid(unsafe_code)]`
where applicable, no stubs, GPL-3.0-or-later, AAA tests, fail-fast, secrets via
env/secret manager only. Update this file when maturity, contract, or
interconnect state changes.

<!-- sigmaos-whats-next:begin -->

## What's next

- **Declared maturity:** `Stable`
- **Next milestone:** Integration with sigmaos-pm dispatcher
- **Test evidence:** Wrapper scripts tested on target distro
- Declared next milestone: Integration with sigmaos-pm dispatcher
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

<!-- sigmaos-whats-next:end -->
