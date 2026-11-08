<!-- markdownlint-disable -->

# Hardening Report: tobozo--esp32-qemu-sim/v2.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tobozo--esp32-qemu-sim/v2.2.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps that point to version tags instead of 40-character commit SHAs: `uses: actions/cache@v6` (lines 86, 123), `uses: actions/checkout@v7` (lines 97, 138), `uses: actions/setup-python@v7` (line 117), `uses: actions/upload-artifact@v7` (line 169).

Locations:

- `action.yml:86`
- `action.yml:97`
- `action.yml:117`
- `action.yml:123`
- `action.yml:138`
- `action.yml:169`

### script-injection (severity: high)

Rule (a): the 'Run Build in QEmu' step puts a GitHub Actions expression straight into a run: command: `run: ${{ github.action_path }}/run-build-in-qemu.sh`. Use the quoted env var form instead: `run: "$GITHUB_ACTION_PATH/run-build-in-qemu.sh"`.

Locations:

- `action.yml:164`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection

**Notes:**

Pinned actions/cache (v6), actions/checkout (v7), actions/setup-python (v7) and actions/upload-artifact (v7) to full commit SHAs, keeping the tag as a trailing comment. In the 'Run Build in QEmu' step (shell: bash), replaced ${{ github.action_path }}/run-build-in-qemu.sh with "$GITHUB_ACTION_PATH/run-build-in-qemu.sh".

