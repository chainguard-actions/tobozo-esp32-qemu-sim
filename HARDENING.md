<!-- markdownlint-disable -->

# Hardening Report: tobozo--esp32-qemu-sim/v2.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **tobozo--esp32-qemu-sim/v2.1.0** was hardened automatically. 5 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite steps reference actions by mutable tag rather than full commit SHA: actions/cache@v3 (twice), actions/checkout@v3 (twice: espressif/qemu and espressif/esptool), actions/setup-python@v5.4.0, actions/upload-artifact@v4.

Locations:

- `action.yml:87`
- `action.yml:97`
- `action.yml:117`
- `action.yml:124`
- `action.yml:139`
- `action.yml:171`

### script-injection (severity: high)

Rule (a): the 'Run Build in QEmu' step puts a GitHub expression straight into its run: command: `run: ${{ github.action_path }}/run-build-in-qemu.sh`. Use the env var instead: `run: "$GITHUB_ACTION_PATH/run-build-in-qemu.sh"`.

Locations:

- `action.yml:164`

### script-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. Sub-rule (b): Multiple env vars that hold values sourced from `inputs.*` (set via the `env:` block in action.yml) are used unquoted in shell commands inside run-build-in-qemu.sh. Unquoted shell variable expansions allow shell metacharacters (`;`, `|`, `&`, `$(...)`, whitespace, glob chars) embedded in the input values to be interpreted by the shell, enabling command injection.

Examples of unquoted expansions of workflow-controllable variables:
- Line 130: `$ESPTOOL --chip $ENV_CHIP merge-bin --fill-flash-size ${ENV_FLASH_SIZE}MB -o $QEMU_FLASH_IMAGE ...` (ENV_CHIP, ENV_FLASH_SIZE, QEMU_FLASH_IMAGE, ENV_BUILD_FOLDER, etc. all unquoted)
- Line 155: `($QEMU_BIN -nographic -machine $ENV_CHIP $ENV_PSRAM -drive file=$QEMU_FLASH_IMAGE,...)` (QEMU_BIN, ENV_CHIP, ENV_PSRAM, QEMU_FLASH_IMAGE all unquoted)

All of these variables are populated from `inputs.*` values supplied by the calling workflow and must be double-quoted (`"$VAR"`) in every shell expansion.

Locations:

- `run-build-in-qemu.sh:130`
- `run-build-in-qemu.sh:155`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 4469187..3b9f695 100644
--- a/action.yml
+++ b/action.yml
@@ -4,103 +4,95 @@ author: tobozo
 branding:
   icon: 'aperture'
   color: 'black'
-
 inputs:
-
   debug:
     description: "Add more verbosity"
     default: "false"
-
   chip:
     description: "Chip (e.g. esp32)"
     default: "esp32"
-
   psram:
     description: "PSRam"
     default: "disabled"
-
   qemu-timeout:
     description: "QEmu timeout (seconds)"
     default: "60"
-
   timeout-interrupt-regex:
     description: "Interrupt string"
     default: ""
-
   # Path to merged binary, overrides all subsequent inputs
-
   flash-image:
     description: "Flash Image"
     default: ""
-
   # Decomposed flash image elements, will be merged using esptool.
   # All inputs below are ignored if `flash-image` is set
-
   build-folder:
-    description:  "Build folder"
+    description: "Build folder"
     default: ./build
-
   flash-size:
     description: "Flash Size (MB)"
     default: "4"
-
   partitions-address:
     description: "Partitions address"
     default: "0x8000"
-
   spiffs-address:
     description: "Spiffs address"
     default: "0x290000"
-
   partitions-csv:
     description: "Path to partitions.csv"
     default: partitions.csv
-
   otadata-bin:
     description: "Path to boot_app0.bin"
     default: boot_app0.bin
-
   firmware-bin:
     description: "Path to app0.bin"
     default: firmware.bin
-
   partitions-bin:
     description: "Path to partitions.bin"
     default: partitions.bin
-
   bootloader-bin:
     description: "Path to bootloader.bin"
     default: bootloader.bin
-
   spiffs-bin:
     description: "Path to spiffs.bin"
     default: spiffs.bin
-
-
 runs:
   using: "composite"
   steps:
-
     # QEmu takes ~4mn to build, check if a previous build has been cached
     - name: Cache QEmu build
-      uses: actions/cache@v3
+      uses: actions/cache@6f8efc29b200d32929f49075959781ed54ec270c # v3
       id: cache-qemu
       with:
         path: './qemu-git'
         key: qemu-system-${{ inputs.chip }}
         restore-keys: |
           ${{ runner.os }}-qemu-
-
     # If no cached build exists, checkout qemu-xtensa
     - name: Checkout qemu-xtensa with flash size fix
       if: steps.cache-qemu.outputs.cache-hit != 'true'
       uses: actions/checkout@v3
       with:
         repository: espressif/qemu
         ref: 'esp-develop'
         path: './qemu-git'
-
-
     # If no cached build exists, build qemu-xtensa
     - name: Build QEmu
       if: steps.cache-qemu.outputs.cache-hit != 'true'
@@ -111,62 +103,56 @@ runs:
         cd qemu-git
         ./configure --target-list=xtensa-softmmu,riscv32-softmmu --enable-gcrypt --enable-debug --disable-strip --disable-user --disable-capstone --disable-vnc --disable-sdl --disable-gtk
         ninja -C build
-
     # Pull python 3.11 for esptool
     - name: Setup Python 3.11
       uses: actions/setup-python@v5.4.0
       with:
         python-version: '3.11'
-
     # Cache pip as we'll need pyserial to use esptool without python error
     - name: Cache pip
-      uses: actions/cache@v3
+      uses: actions/cache@6f8efc29b200d32929f49075959781ed54ec270c # v3
       with:
         path: ~/.cache/pip
         key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
         restore-keys: |
           ${{ runner.os }}-pip-
-
     # Upgrade pip and install pyserial
     - name: Setup pyserial
       shell: bash
       run: |
         python -m pip install --upgrade pip
         pip install --upgrade pyserial pytest-embedded intelhex rich-click
-
     - name: Checkout esptool.py
       uses: actions/checkout@v3
       with:
         repository: espressif/esptool
         path: './esptool'
-
     - name: Run Build in QEmu
       env:
         # Passing parameters to the script by setting the appropriate ENV_* variables.
         # Direct passing as arguments is not possible because of blanks in the arguments.
+        ACTION_PATH: ${{ github.action_path }}
         ENV_DEBUG: ${{ inputs.debug }}
         ENV_CHIP: ${{ inputs.chip }}
-        ENV_FLAS
... (truncated)
```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed run-build-in-qemu.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/run-build-in-qemu.sh b/run-build-in-qemu.sh
index 9c4ef77..1fc3ea7 100755
--- a/run-build-in-qemu.sh
+++ b/run-build-in-qemu.sh
@@ -27,7 +27,11 @@ echo "[INFO] Validating target chip"
 
 # TODO query `$QEMU_BIN -machine ? | grep esp32` and compare
 [[ "$ENV_CHIP" =~ ^esp32(c3|s3)?$ ]] || exit_with_error "Invalid chip name, valid names are: esp32, esp32c3, esp32s3"
-[[ "$ENV_PSRAM" =~ ^(2M|4M|8M|16M|32M)$ ]] && ENV_PSRAM="-m $ENV_PSRAM" || ENV_PSRAM=""
+if [[ "$ENV_PSRAM" =~ ^(2M|4M|8M|16M|32M)$ ]]; then
+  PSRAM_ARGS=("-m" "$ENV_PSRAM")
+else
+  PSRAM_ARGS=()
+fi
 
 case "$ENV_CHIP" in
     "esp32")
@@ -104,7 +108,7 @@ else
 
   OLD_IFS=$IFS
 
-  csvdata=`cat $ENV_BUILD_FOLDER/$ENV_PARTITIONS_CSV | tr -d ' ' | tr '\n' ';'` # remove spaces, replace \n by semicolon
+  csvdata=$(cat "$ENV_BUILD_FOLDER/$ENV_PARTITIONS_CSV" | tr -d ' ' | tr '\n' ';') # remove spaces, replace \n by semicolon
 
   IFS=';' read -ra rows <<< "$csvdata" # split lines
 
@@ -144,12 +148,12 @@ else
   _debug "`cat $ENV_BUILD_FOLDER/$ENV_PARTITIONS_CSV`"
   _debug "$ESPTOOL --chip $ENV_CHIP merge-bin --pad-to-size ${ENV_FLASH_SIZE}MB -o $QEMU_FLASH_IMAGE $ENV_BOOTLOADER_ADDR $ENV_BUILD_FOLDER/$ENV_BOOTLOADER_BIN $ENV_PARTITIONS_ADDR $ENV_BUILD_FOLDER/$ENV_PARTITIONS_BIN $OTADATA_ADDR $ENV_BUILD_FOLDER/$ENV_OTADATA_BIN $FIRMWARE_ADDR $ENV_BUILD_FOLDER/$ENV_FIRMWARE_BIN $SPIFFS_ADDR $ENV_BUILD_FOLDER/$ENV_SPIFFS_BIN"
 
-  $ESPTOOL --chip $ENV_CHIP merge-bin --fill-flash-size ${ENV_FLASH_SIZE}MB -o $QEMU_FLASH_IMAGE \
-    $ENV_BOOTLOADER_ADDR $ENV_BUILD_FOLDER/$ENV_BOOTLOADER_BIN \
-    $ENV_PARTITIONS_ADDR $ENV_BUILD_FOLDER/$ENV_PARTITIONS_BIN \
-    $OTADATA_ADDR $ENV_BUILD_FOLDER/$ENV_OTADATA_BIN \
-    $FIRMWARE_ADDR $ENV_BUILD_FOLDER/$ENV_FIRMWARE_BIN \
-    $SPIFFS_ADDR $ENV_BUILD_FOLDER/$ENV_SPIFFS_BIN
+  "$ESPTOOL" --chip "$ENV_CHIP" merge-bin --fill-flash-size "${ENV_FLASH_SIZE}MB" -o "$QEMU_FLASH_IMAGE" \
+    "$ENV_BOOTLOADER_ADDR" "$ENV_BUILD_FOLDER/$ENV_BOOTLOADER_BIN" \
+    "$ENV_PARTITIONS_ADDR" "$ENV_BUILD_FOLDER/$ENV_PARTITIONS_BIN" \
+    "$OTADATA_ADDR" "$ENV_BUILD_FOLDER/$ENV_OTADATA_BIN" \
+    "$FIRMWARE_ADDR" "$ENV_BUILD_FOLDER/$ENV_FIRMWARE_BIN" \
+    "$SPIFFS_ADDR" "$ENV_BUILD_FOLDER/$ENV_SPIFFS_BIN"
 
 
 fi
@@ -160,12 +164,12 @@ fi
 
 echo "[INFO] Running flash image in QEmu"
 _debug "QEmu timeout: $ENV_QEMU_TIMEOUT seconds"
-_debug "$QEMU_BIN -nographic -machine $ENV_CHIP $ENV_PSRAM -drive file=$QEMU_FLASH_IMAGE,if=mtd,format=raw -global driver=timer.$ENV_CHIP.timg,property=wdt_disable,value=true"
+_debug "$QEMU_BIN -nographic -machine $ENV_CHIP ${PSRAM_ARGS[*]} -drive file=$QEMU_FLASH_IMAGE,if=mtd,format=raw -global driver=timer.$ENV_CHIP.timg,property=wdt_disable,value=true"
 
 log_file=./logs.txt
 
 # run and detach
-($QEMU_BIN -nographic -machine $ENV_CHIP $ENV_PSRAM -drive file=$QEMU_FLASH_IMAGE,if=mtd,format=raw -global driver=timer.$ENV_CHIP.timg,property=wdt_disable,value=true | tee -a $log_file) &
+("$QEMU_BIN" -nographic -machine "$ENV_CHIP" "${PSRAM_ARGS[@]}" -drive "file=$QEMU_FLASH_IMAGE,if=mtd,format=raw" -global "driver=timer.$ENV_CHIP.timg,property=wdt_disable,value=true" | tee -a "$log_file") &
 
 # TODO: validate $ENV_TIMEOUT_INT_RE
 #
@@ -194,11 +198,11 @@ if [[ "$ENV_TIMEOUT_INT_RE" != "" ]]; then
 
   _debug "Timing out in $ENV_QEMU_TIMEOUT seconds unless output matches '$ENV_TIMEOUT_INT_RE'"
 
-  timeout=$ENV_QEMU_TIMEOUT
+  timeout="$ENV_QEMU_TIMEOUT"
   interval=1
 
   while ((timeout > 0)); do
-    sleep $interval
+    sleep "$interval"
     grep_result=`tail ${log_file} | grep "${ENV_TIMEOUT_INT_RE}"`
     if [[ "$grep_result" =~ $ENV_TIMEOUT_INT_RE ]]; then
       _debug "[INFO] Got interrupt signal from esp32 $timeout seconds before timeout";
@@ -211,7 +215,7 @@ else
 
   _debug "Timing out in $ENV_QEMU_TIMEOUT seconds"
 
-  sleep $ENV_QEMU_TIMEOUT
+  sleep "$ENV_QEMU_TIMEOUT"
 
 fi
 

```

Locations:

- `run-build-in-qemu.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, prior-fix

**Notes:**

Nothing has been run or tested.

action.yml: every uses: now points at a full commit SHA with the tag kept in a comment: actions/cache@6f8efc29b200d32929f49075959781ed54ec270c # v3 (both steps), actions/checkout@a37ce9120846195fa4ece8f58b268e6043cb2f26 # v3 (espressif/qemu and espressif/esptool), actions/setup-python@42375524e23c412d93fb67b49958b491fce71c38 # v5.4.0, actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02 # v4. The 'Run Build in QEmu' step now runs "$GITHUB_ACTION_PATH/run-build-in-qemu.sh" (shell: bash) instead of putting ${{ github.action_path }} in run:. The previous harden used its own ACTION_PATH env var for this; the runner's built-in variable does the same without one.

run-build-in-qemu.sh (re-applies the previous harden): PSRAM is now a bash array (-m and the size as separate arguments, empty when PSRAM is off) instead of one packed string. The esptool merge-bin and QEMU launch commands quote every variable, with the file=... and driver=... options each passed as one quoted argument. The timeout loop, sleep, the cat of the partitions file and killall now quote their values, and backtick substitutions are replaced with $(...).

One change beyond the previous patch: the interrupt-regex check now calls grep -e, so a regex starting with '-' is not read as a grep option. Normal regexes behave as before.

