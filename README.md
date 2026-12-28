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

UTM's architecture documentation: https://github.com/utmapp/UTM/blob/main/Documentation/Architecture.md

UTM source: https://github.com/utmapp/UTM

The project must preserve upstream license notices and comply with the licenses of UTM, QEMU, SPICE/CocoaSpice, and all bundled dependencies before redistribution.

## Development milestones

1. Import and pin a compatible UTM source baseline and its required submodules/dependencies.
2. Establish an iOS/iPadOS build workflow and produce a reproducible build.
3. Identify the supported USB host-access path for the target iPadOS version and hardware.
4. Implement and test device discovery and QEMU USB forwarding where the OS permits it.
5. Validate guest boot, Windows drivers, and iPhone pairing separately.

## Current status

Repository initialized. No application source has been imported and no IPA has been built yet.
