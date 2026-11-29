# Winlator Mali-G57 / Helio G99 Target

## Hardware target

- SoC family: MediaTek Helio G99 (MT6789 family)
- CPU: 2x Arm Cortex-A76 up to 2.2 GHz + 6x Arm Cortex-A55 up to 2.0 GHz
- CPU ABI: 64-bit Arm (AArch64 / ARM64)
- GPU: Arm Mali-G57 MC2
- Android target: Android devices using the Helio G99 platform

The CPU/GPU specifications are based on MediaTek's published Helio G99 product specifications.

## Project objective

Add a device-aware compatibility profile for Mali-G57 devices. This is an application/runtime profile, not a replacement kernel GPU driver.

## Graphics policy

1. Detect the actual GPU using the OpenGL renderer/vendor strings and Vulkan device information when available.
2. Use the device's installed Mali Vulkan and OpenGL ES drivers as the baseline.
3. Never select Qualcomm Adreno Turnip for a Mali GPU.
4. Keep Vortek, GLADIO, VirGL, and Zink as separately selectable compatibility paths where supported by the build.
5. Do not force unverified environment variables or claim performance gains without repeatable device benchmarks.
6. Provide a safe fallback to the existing non-Adreno defaults if detection is inconclusive.

## Detection requirements

The profile should use multiple signals rather than relying on a single Android property:

- GPU renderer/vendor string identifying Arm Mali-G57.
- Vulkan physical-device name and API/driver properties, when Vulkan is available.
- SoC/build properties as supporting evidence only (for example MT6789); OEMs can vary these strings.

A device should be classified as Mali-G57 compatible only when GPU evidence supports that classification. CPU ABI alone is not enough.

## Device-family scope

The profile targets Helio G99 devices, but OEM firmware, Mali driver revisions, Android versions, RAM, and thermal limits vary. The app must preserve runtime detection and fallback behavior instead of assuming every handset has identical graphics capabilities.

## Validation checklist

- [ ] Confirm AArch64 process ABI.
- [ ] Record OpenGL ES vendor, renderer, and version.
- [ ] Record Vulkan physical-device name, API version, and driver version.
- [ ] Verify Turnip is not auto-selected on Mali-G57.
- [ ] Verify the selected fallback starts a container without changing system GPU drivers.
- [ ] Test Vulkan and OpenGL translation paths independently.
- [ ] Compare frame pacing, stability, memory use, and device temperature on real G99 devices before making performance claims.

## Current implementation status

Implemented in the Android app source branch `g99-development`:

- OpenGL renderer detection for Mali-G57.
- SoC-family detection using MT6789 / Helio G99 build identifiers, with Android-version-safe access to `Build.SOC_MODEL`.
- Combined Helio G99 + Mali-G57 profile identification.
- ARM64 ABI capability detection.
- Mali-safe graphics defaults that do not select Adreno Turnip on Arm Mali devices.
- GitHub Actions workflow for an ARM64 Android debug APK build.

Not yet validated:

- Compilation of the current app revision (CI build is in progress / must pass).
- Real-device detection on multiple OEM Helio G99 phones.
- Vulkan device/driver identification beyond the current OpenGL renderer checks.
- Game compatibility, frame pacing, thermals, and performance benchmarks.

This profile does not replace the OEM Mali kernel driver and does not claim FPS gains.
