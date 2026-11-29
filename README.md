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

- The TWRP 12.1 bring-up in this tree was frozen (no UI reached, see `docs/status.md`);
  TWRP 8.1 (Omni) was evaluated as an alternative (`docs/phase-1d-twrp-8.1-transition.md`).
- The release `r2.3.2-k2.4-kernel-test` is a test image that has not been boot-tested. Do not flash it.
- The recovery currently installed on the TB-8704F is a working TWRP and serves as the rescue path for
  the mainline kernel work (`SnisLab/linux_lenovo_TB8704`). Which build it is (this tree or a third-party
  image) has not been verified yet; it will be identified read-only on the device.
- The recovery partition is not changed by the mainline or Android 16 work.

## Related repositories

- `SnisLab/android_device_lenovo_TB8704`
- `SnisLab/tb8704f-build`
- `SnisLab/android_kernel_lenovo_msm8953`
- `SnisLab/linux_lenovo_TB8704`
