# Windows Studio

Windows Studio is an iPadOS-focused virtual machine project based on the UTM/QEMU architecture.

## Project goals

- Run Windows 10 and Windows 11 guests on supported iPad hardware using QEMU system emulation.
- Provide a tablet-friendly VM management and display interface.
- Investigate USB host access and USB device forwarding for external devices, including iPhone connectivity.
- Keep USB forwarding isolated behind a host-capability layer so unsupported iPadOS configurations fail clearly rather than pretending a device is available.

## Hardware and platform constraints

The initial target is iPad (10th generation, A14). On iPadOS, Hypervisor.framework is not available, so the initial execution path must use QEMU TCG software emulation. Performance, especially for x86-64 Windows guests, will be limited and must be measured on-device.

USB OTG is not automatically enabled by importing UTM. iPadOS app sandboxing and the available USB APIs constrain which devices an app can enumerate and pass through. Direct iPhone restore/firmware operations are a separate compatibility and permissions milestone; they are not claimed as working.

## Upstream architecture

- UTM architecture: https://github.com/utmapp/UTM/blob/main/Documentation/Architecture.md
- UTM iOS build instructions: https://github.com/utmapp/UTM/blob/main/Documentation/iOSDevelopment.md
- UTM source: https://github.com/utmapp/UTM

The CI workflow checks out the upstream UTM source recursively at build time. The upstream source is not copied into this repository yet. Preserve upstream license notices and comply with the licenses of UTM, QEMU, SPICE/CocoaSpice, and all bundled dependencies before redistribution.

## Build

Open **Actions → Windows Studio iPadOS build → Run workflow**. The workflow uses a macOS runner, builds UTM dependencies and the iOS app, then uploads an unsigned IPA artifact if all steps succeed.

The IPA is unsigned and must be signed with a suitable development provisioning profile before installing on a stock iPad. A successful CI build does not by itself prove USB OTG or iPhone restore support.

## Development milestones

1. Build an unmodified UTM baseline reproducibly.
2. Identify the supported USB host-access path for the target iPadOS version and hardware.
3. Implement and test device discovery and QEMU USB forwarding where the OS permits it.
4. Validate guest boot, Windows drivers, and iPhone pairing separately.
5. Evaluate iPhone file operations and restore-mode support independently.

## Current status

- Repository and initial documentation created.
- macOS GitHub Actions workflow added; first build has not yet been run or verified.
- USB/OTG implementation is not present yet.
- No IPA has been built yet.
