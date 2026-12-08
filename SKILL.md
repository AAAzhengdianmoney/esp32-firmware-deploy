---
name: esp32-firmware-deploy
description: Safely inspect, configure, build, flash, and verify ESP-IDF firmware for ESP32 boards. Use when deploying ESP32 firmware or diagnosing an ESP-IDF build or boot issue.
---

# ESP32 Firmware Deploy

Use this workflow for ESP-IDF firmware projects. Adapt to the repository's supported target and documented build process. Distinguish configuration, build, flash, boot, and feature-level verification; success at one stage does not prove the next.

## Scope and authorization

- Determine the requested endpoint: inspect/diagnose, build, or flash/deploy. Do not silently expand scope.
- A clear request to flash/deploy authorizes writing the firmware to the identified board. If the user asked only to build or diagnose, stop before flashing and ask before writing to hardware.
- Confirm the connected target and serial port from current evidence; never reuse a previous session's port or infer the exact chip solely from a module suffix. If multiple targets are plausible, ask.
- Treat flash erase, partition-table changes, and other destructive changes separately from ordinary flashing. Do not erase or overwrite unrelated data without explaining the effect and getting explicit authorization.
- Do not install or update a toolchain unless it is necessary; explain why and ask first. Prefer using the ESP-IDF already installed, including an environment configured through VS Code.
- Work only on devices and firmware the user is authorized to test. This skill covers firmware engineering and boot diagnosis; it does not provide instructions for Wi-Fi jamming, forced disconnection, denial of service, or operating such functions.

## Workflow

### 1. Preflight the repository and environment

1. Read repository instructions and relevant build/flash documentation. Check the current working tree before editing.
2. Identify the project root, expected ESP-IDF version, supported chip targets, build system, and requested action.
3. Discover the installed ESP-IDF environment using the current shell, IDE configuration, and project setup. Verify `idf.py` and its version in the environment that will actually build the project; do not assume the ordinary PATH reflects the VS Code-managed environment.
4. Identify the connected chip and available serial port with appropriate read-only device/tool queries. Reconfirm immediately before flashing.
5. Inspect `sdkconfig`, `sdkconfig.defaults`, partition tables, flash configuration, and existing build output. Do not assume defaults are the effective configuration or that a module label proves the physical flash size.

### 2. Preserve existing state and configure

1. Check whether `build/` or another output directory contains tracked, upstream-provided, or otherwise valuable files. Never clean, move, or overwrite it blindly.
2. Prefer an isolated build directory when existing outputs need protection. Keep configuration changes scoped to the requested target.
3. Confirm the configured chip target, effective flash parameters, partition table, and application partition capacity before building.
4. If a compatibility problem appears, use the actual error and project/ESP-IDF references to identify its cause. Make the smallest targeted dependency or include change, inspect the diff, and avoid unrelated refactoring.

### 3. Build and check capacity

1. Configure and build using the repository's documented ESP-IDF workflow and the verified environment.
2. Stop on configuration or build failure. Report the exact failing stage and relevant diagnostic; do not call a partial build successful.
3. Record the firmware image path and size. Compare it against the selected application partition and report remaining capacity or a fit failure.
4. Recheck the effective configuration after target changes or reconfiguration, because generated `sdkconfig` may override defaults.

### 4. Flash only within scope

1. Before writing, verify that the configured target matches the connected chip and that the serial port is the intended board.
2. State the target, port, image/build being flashed, and any known effect on existing firmware. Do not guess serial ports or flash addresses.
3. Use the project's standard ESP-IDF flashing workflow where possible. If it reports a verification/hash result, capture and report it. Stop if the target is ambiguous, the image is wrong, or verification fails.
4. Do not run a flash erase unless separately authorized and required; state what data it will remove first.

### 5. Verify boot and report limits

1. Read serial output after flashing and look for project-specific initialization/readiness signals. Report transient warnings separately from fatal errors, and verify whether startup continued.
2. Stop at the first failed phase and provide concise evidence plus the safest next diagnostic step.
3. Do not infer feature behavior from compilation, a successful flash, or a boot message. A feature needs its own safe, requested, and authorized runtime validation.

## Completion report

Summarize:

- detected chip/board, ESP-IDF version, and serial port (if used);
- stages completed: configure, build, flash, boot, and feature validation, each marked separately;
- firmware image path and size, partition fit, and flash verification result;
- boot/readiness evidence and unresolved compatibility limitations.

State plainly what was not tested. Never claim runtime compatibility solely because the firmware built or booted.

## Lessons from the ESP32-S3 case

These notes are observations from one project, not universal requirements:

- The project originally targeted classic ESP32 with ESP-IDF 4.1. It was built for ESP32-S3 using ESP-IDF 5.5.6 after adding missing IDF 5.x component dependency declarations and an lwIP `def.h` include. Reassess these against the actual project and compiler errors rather than applying them by default.
- The generated `sdkconfig` retained effective flash-size selections despite changes to `sdkconfig.defaults`; verify the active configuration after reconfiguration.
- The upstream `build/` contained prebuilt project outputs, so it was preserved before generating a fresh IDF build.
- The firmware booted and started its management AP on ESP32-S3, but the project's raw 802.11 frame behavior was not runtime-validated on that chip. Do not imply otherwise.
