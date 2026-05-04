# Phase 1: Bootloader Unlock

## Device Profile (Pre-Unlock State)

| Field | Value |
|-------|-------|
| Model | HD1907 |
| Device Codename | OnePlus7TTMO (T-Mobile variant) |
| Brand | OnePlus |
| Android Version | 12 |
| SDK Level | 31 |
| Build Fingerprint | OnePlus/OnePlus7TTMO/OnePlus7TTMO:12/SKQ1.220303.001/Q.202301140009:user/release-keys |
| Bootloader Locked | Yes (flash.locked: 1) |
| Verified Boot State | green (stock signing) |
| Verity Mode | enforcing |
| ADB Serial | 7947f8d6 |
| Battery at start | 23% (insufficient — pending charge) |

## Pre-Unlock Notes

- Device acquired via secondary market (Facebook Marketplace, Chicago, IL)
- IMEI verification returned invalid/null IMEI (`990013...` placeholder); device is being operated as offline lab equipment, no cellular activation attempted (federal compliance — 18 U.S.C. § 1029)
- T-Mobile carrier variant detected; may require global conversion before bootloader unlock if carrier lock policy is enforced
- USB Debugging was already enabled by previous owner; OEM Unlocking toggle status pending verification

## Build Goal

Convert this device into a dedicated Wi-Fi/Bluetooth/NFC red team research platform running:
- Base: LineageOS 21 (Android 14, de-Googled)
- Root: Magisk
- Offensive toolkit: Kali NetHunter + CyberKnight kernel
- Aesthetic: Watch Dogs / DedSec terminal-inspired theming

## Pre-flight Checks Completed

- [x] adb + fastboot installed (Mac, version 37.0.0-14910828)
- [x] USB-C data cable verified
- [x] Mac authorized for ADB (`device` status)
- [x] No Google/OnePlus accounts on device
- [x] Device fingerprint captured for documentation
- [ ] Battery 60%+ (currently 23%, charging)
- [ ] OEM Unlocking toggle ON
- [ ] Bootloader fastboot accessibility verified

## Next Steps

1. Charge battery to 60%+
2. Enable OEM Unlocking in Settings → Developer options
3. Reboot to fastboot mode
4. Verify fastboot device-info output
5. Run `fastboot flashing unlock` (point of no return — wipes device)

