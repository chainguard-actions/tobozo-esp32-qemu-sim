<!-- markdownlint-disable -->

# Hardening Report: tobozo--esp32-qemu-sim/v2.1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tobozo--esp32-qemu-sim/v2.1.1** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite steps use mutable tag refs instead of full 40-char commit SHAs: actions/cache@v6 (line 86), actions/checkout@v7 (line 97), actions/setup-python@v7 (line 117), actions/cache@v6 (line 123), actions/checkout@v7 (line 138), actions/upload-artifact@v7 (line 169). The two espressif checkouts also use mutable refs ('esp-develop' and the default branch), so the code that gets built and run can change without notice.

Locations:

- `action.yml:86`
- `action.yml:97`
- `action.yml:117`
- `action.yml:123`
- `action.yml:138`
- `action.yml:169`

### script-injection (severity: high)

Sub-rule (a): a GitHub Actions expression is placed directly inside a run: block in the 'Run Build in QEmu' step: `run: ${{ github.action_path }}/run-build-in-qemu.sh`. The value is substituted into the script text before bash parses it. Fix: use the env var instead, e.g. `run: "$GITHUB_ACTION_PATH/run-build-in-qemu.sh"`.

Locations:

- `action.yml:164`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 1a5cbf6..6f23601 100644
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

Pinned all six `uses:` lines to their full commit SHAs and kept the tag in a trailing comment (cache v6, checkout v7, setup-python v7, upload-artifact v7). Also pinned the two espressif checkouts to fixed commits: espressif/qemu esp-develop is now 093b0c34…, and espressif/esptool master (assumed to be its default branch) is now 33cccdae…. The 'Run Build in QEmu' step now runs "$GITHUB_ACTION_PATH/run-build-in-qemu.sh" quoted, with no ${{ github.action_path }} expression, which repeats the earlier harden's fix. Nothing was tested. Pinning the espressif checkouts means the action no longer picks up new upstream commits on those branches.

