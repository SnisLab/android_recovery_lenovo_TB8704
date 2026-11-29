# Lenovo TB-8704 Recovery

Development repository for a modern recovery environment for the Lenovo Tab 4 8 Plus TB-8704 family, with the TB-8704F as the primary development target.

## Project goals

1. Establish a reliable recovery and rescue path before low-level kernel work begins.
2. Reconstruct and verify the TB-8704F partition layout and recovery configuration from primary sources and the device itself.
3. Port a current TWRP-compatible recovery tree while initially retaining the known-working legacy Android kernel.
4. Validate booting with `fastboot boot` before permanently flashing recovery images.

## Safety rules

- Never modify bootloader, trust-zone, RPM, modem, keymaster, or other firmware partitions unless a task explicitly requires it and the change has been reviewed.
- Prefer temporary booting over flashing during bring-up.
- Back up original partitions before destructive tests.
- Do not copy configuration from TB-8504, TB-8703, or other MSM8953 devices without verifying it against TB-8704F sources or hardware.
- Keep changes small and reviewable.

## Status (2026-11-29)

- **Installed on the TB-8704F:** TWRP 3.7.0_9-0 (Omni 8.1 based tree, Phase 1D, see
  `docs/phase-1d-twrp-8.1-transition.md`) with the stock Lenovo kernel 3.18.71, image
  `TB8704F-twrp-phase1d1q-rpmb.img` (sha256 `14b2d801…d3475`, 23582720 bytes). Verified read-only on the
  device on 2026-11-29 (recovery partition prefix matches the image byte for byte). It is available as
  release `twrp-3.7.0_9-tb8704f-1`.
- It is the rescue path for the mainline kernel work (`SnisLab/linux_lenovo_TB8704`) and is not changed
  by the mainline or Android 16 work.
- The TWRP 12.1 bring-up in this tree was frozen (no UI reached, see `docs/status.md`).
- The former test release `r2.3.2-k2.4-kernel-test` (never boot-tested) was removed.

## Related repositories

- `SnisLab/android_device_lenovo_TB8704`
- `SnisLab/tb8704f-build`
- `SnisLab/android_kernel_lenovo_msm8953`
- `SnisLab/linux_lenovo_TB8704`
