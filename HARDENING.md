<!-- markdownlint-disable -->

# Hardening Report: tobozo--esp32-qemu-sim/v2.1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tobozo--esp32-qemu-sim/v2.1.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Composite action steps in action.yml use tag refs where a full commit SHA is required: 'uses: actions/cache@v6' (2 places), 'uses: actions/checkout@v7' (2 places), 'uses: actions/setup-python@v7', 'uses: actions/upload-artifact@v7'.

Locations:

- `action.yml:86`
- `action.yml:97`
- `action.yml:117`
- `action.yml:123`
- `action.yml:138`
- `action.yml:169`

### script-injection (severity: high)

Rule (a) broken in the 'Run Build in QEmu' step: a GitHub expression is placed directly inside a run: block: 'run: ${{ github.action_path }}/run-build-in-qemu.sh'. Use the shell env var instead, quoted: run: "$GITHUB_ACTION_PATH/run-build-in-qemu.sh".

Locations:

- `action.yml:164`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection

**Notes:**

Pinned actions/cache (×2), actions/checkout (×2), actions/setup-python and actions/upload-artifact to full commit SHAs looked up from their tags (v6/v7). The tag name is kept as a trailing comment. In the 'Run Build in QEmu' step, ${{ github.action_path }} is replaced with "$GITHUB_ACTION_PATH/run-build-in-qemu.sh", quoted. The step uses shell: bash, so $GITHUB_ACTION_PATH works there. The script still runs directly, as it did upstream. Nothing was run to test these changes.

