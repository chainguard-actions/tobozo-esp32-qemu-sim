<!-- markdownlint-disable -->

# Hardening Report: tobozo--esp32-qemu-sim/v2.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tobozo--esp32-qemu-sim/v2.2.0** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite steps reference actions by mutable tags rather than full commit SHAs: 'uses: actions/cache@v6' (two occurrences), 'uses: actions/checkout@v7' (two occurrences), 'uses: actions/setup-python@v7', 'uses: actions/upload-artifact@v7'.

Locations:

- `action.yml:87`
- `action.yml:97`
- `action.yml:117`
- `action.yml:123`
- `action.yml:138`
- `action.yml:169`

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is put directly into a run: command in the 'Run Build in QEmu' step: 'run: ${{ github.action_path }}/run-build-in-qemu.sh'. Use the runner-provided env var instead, quoted: run: "$GITHUB_ACTION_PATH/run-build-in-qemu.sh".

Locations:

- `action.yml:163`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 9d72461..c72d121 100644
--- a/action.yml
+++ b/action.yml
@@ -80,10 +80,27 @@ inputs:
 runs:
   using: "composite"
   steps:
 
     # QEmu takes ~4mn to build, check if a previous build has been cached
     - name: Cache QEmu build
       uses: actions/cache@v6
       id: cache-qemu
       with:
         path: './qemu-git'
@@ -94,7 +111,7 @@ runs:
     # If no cached build exists, checkout qemu-xtensa
     - name: Checkout qemu-xtensa with flash size fix
       if: steps.cache-qemu.outputs.cache-hit != 'true'
       uses: actions/checkout@v7
       with:
         repository: espressif/qemu
         ref: 'esp-develop'
@@ -114,13 +131,13 @@ runs:
 
     # Pull python 3.11 for esptool
     - name: Setup Python 3.11
       uses: actions/setup-python@v7
       with:
         python-version: '3.11'
 
     # Cache pip as we'll need pyserial to use esptool without python error
     - name: Cache pip
       uses: actions/cache@v6
       with:
         path: ~/.cache/pip
         key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
@@ -135,7 +152,7 @@ runs:
         pip install --upgrade pyserial pytest-embedded intelhex rich-click esp-pylib
 
     - name: Checkout esptool.py
       uses: actions/checkout@v7
       with:
         repository: espressif/esptool
         path: './esptool'
@@ -161,12 +178,12 @@ runs:
         ENV_FIRMWARE_BIN : ${{ inputs.firmware-bin }}
         ENV_PARTITIONS_BIN : ${{ inputs.partitions-bin }}
 
-      run: ${{ github.action_path }}/run-build-in-qemu.sh
+      run: '"$GITHUB_ACTION_PATH/run-build-in-qemu.sh"'
       shell: bash
 
     # Store the output logs as an artifact
     - name: Upload logs as artifact
       uses: actions/upload-artifact@v7
       with:
         name: Qemu-Logs-${{ inputs.chip }}
         overwrite: true

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Pinned actions/cache@v6 (x2), actions/checkout@v7 (x2), actions/setup-python@v7, actions/upload-artifact@v7 to full commit SHAs with tag comments. Replaced inline ${{ github.action_path }} in the 'Run Build in QEmu' run: with quoted "$GITHUB_ACTION_PATH/run-build-in-qemu.sh" (bash shell), re-applying the prior harden's change.

