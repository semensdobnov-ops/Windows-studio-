# USB / OTG implementation plan

## Current state

This repository currently builds an upstream UTM baseline. No custom USB host driver or iPhone restore implementation exists yet.

## Why USB needs a separate layer

UTM's USB redirection path uses QEMU and SPICE. On iPadOS, the host application cannot assume unrestricted access to arbitrary USB devices. The app must use APIs and entitlements available to ordinary iPadOS apps, or a separately validated installation environment with additional privileges.

## Proposed layers

1. **Host capability detection** — report whether the current OS, device, and signing/installation method expose a supported USB host interface.
2. **Device discovery** — enumerate only devices exposed by the supported host API.
3. **QEMU device bridge** — attach a device to a VM only when a valid transport/descriptor path exists.
4. **iPhone protocol layer** — separately evaluate pairing, lockdown, AFC, diagnostics, and restore-mode support. Do not equate USB enumeration with working iPhone management.
5. **Safety and recovery** — never start restore/flash operations until device identity, protocol compatibility, and recovery behavior are verified.

## Validation milestones

- Confirm USB-C/Lightning adapter and power behavior on the iPad 10.
- Confirm what USB interfaces are visible to a sandboxed iPadOS app on the target iPadOS release.
- Verify QEMU/SPICE USB support on iOS build.
- Test a harmless USB device before testing an iPhone.
- Test iPhone pairing and file operations separately from firmware restore.
- Firmware restore remains out of scope until the required Apple restore protocol and host access are proven.

## Important limitations

A Wi-Fi connection may support pairing and selected services but does not replace the USB restore path. Modern iOS does not expose unrestricted filesystem access. Windows applications such as iTunes or Apple Devices also require their own guest-side compatibility testing.
