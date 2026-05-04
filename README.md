# OnePlus 7T Red Team Build

Conversion of a OnePlus 7T into a dedicated Wi-Fi / Bluetooth / NFC research platform running LineageOS 23.2, Magisk, and Termux. Documentation-first, portfolio-grade build log.

## Status

Build is currently blocked at Phase 1 (bootloader unlock) due to T-Mobile carrier lock policy on the HD1907 variant. See SESSION-NOTES.md for the full diagnostic.

## Device

| Field | Value |
|-------|-------|
| Model | OnePlus 7T |
| Model number | HD1907 (T-Mobile US variant) |
| Codename | OnePlus7TTMO |
| SoC | Qualcomm Snapdragon 855+ (sm8150) |
| RAM | 8 GB + 3 GB virtual swap |
| Storage | 128 GB UFS |
| Stock OS | OxygenOS / Android 12 |
| IMEI status | Invalid / null - operated as offline lab device |

## Build Stack

| Layer | Component | Version |
|-------|-----------|---------|
| Recovery | TWRP (Arm1nas FBEv1) | 3.7.1_12-0-v3 |
| Base OS | LineageOS | 23.2 nightly (Android 16) |
| Root | Magisk | v30.7 |
| Userland | Termux | latest |

## Repository Structure

- README.md - this file
- SESSION-NOTES.md - comprehensive session log
- docs/ - phase-by-phase build documentation
- logs/ - device fingerprint, checksums, unlock code
- downloads/ - gitignored firmware artifacts
- aesthetic-assets/ - gitignored boot animation, fonts
- screenshots/ - session captures

## Current Blocker

fastboot flashing unlock returns FAILED (remote: 'Please flash unlock token first.') on this T-Mobile carrier-locked HD1907.

Path forward requires:
1. T-Mobile permanent SIM unlock (carrier policy)
2. OnePlus unlock token issuance (gated on #1)
3. Token flash via fastboot flash cust-unlock unlock.bin
4. Then standard unlock command works

See SESSION-NOTES.md for full diagnostic and decision tree.

## Author

Cameron Peete (@campeete) - Computer Engineering student, building toward federal cybersecurity / intelligence career path with security clearance.
