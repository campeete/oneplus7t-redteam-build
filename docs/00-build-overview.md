# Build Overview: OnePlus 7T Red Team Lab Device

## Device

- **Model:** OnePlus 7T (HD1907, T-Mobile variant codename `OnePlus7TTMO`)
- **SoC:** Qualcomm Snapdragon 855+ (sm8150)
- **RAM:** 8GB + 3GB virtual swap
- **Storage:** 128GB
- **Status:** Offline lab device (invalid IMEI, no cellular)

## Stack

| Layer | Component | Version | Source |
|-------|-----------|---------|--------|
| Recovery | TWRP (Arm1nas FBEv1) | 3.7.1_12-0-v3 | github.com/arminask/android_device_oneplus_hotdog |
| Base OS | LineageOS | 23.2 nightly (Android 16) | download.lineageos.org/devices/hotdogb |
| Root | Magisk | v30.7 | github.com/topjohnwu/Magisk |
| Offensive Toolkit | Termux + manual Kali tools | latest | f-droid.org / termux.dev |

## Capabilities Targeted

- ✅ HID attacks via USB-C OTG (BadUSB-style payload delivery)
- ✅ Bluetooth Low Energy reconnaissance and exploitation
- ✅ NFC research and tag analysis
- ✅ Network MITM, ARP spoofing, SSL stripping
- ✅ Wi-Fi reconnaissance (passive)
- ⚠️ Wi-Fi packet injection / monitor mode — requires external USB-C adapter (e.g., Alfa AWUS036ACH)
- ✅ Magisk-rooted environment for system-level tooling
- ✅ Termux as full Linux userland with apt-equivalent package management

## Decision Log: Why LineageOS 23 + Termux instead of LineageOS 18 + NetHunter

The official Kali NetHunter v2 build for the OnePlus 7 series targets Android 11 specifically. To use it, the device base would need to be LineageOS 18.1 (Android 11), which is end-of-life with no security updates since 2023.

The alternative chosen here uses LineageOS 23.2 (Android 16) as the base, which is actively maintained with current security patches. Offensive tooling is layered via Termux and native Linux packages rather than NetHunter's prebuilt chroot.

The tradeoff is loss of integrated Wi-Fi monitor mode / packet injection, which requires NetHunter's custom kernel patches to the WCN3998 driver. This loss is mitigated by using external USB-C Wi-Fi adapters (Alfa series, etc.), which are already part of the lab hardware inventory and provide better RF performance anyway.

## Build Phases

1. ✅ Pre-flight: workspace, ADB, account audit, OEM unlock check
2. ⏳ Bootloader unlock (`fastboot flashing unlock`) — pending battery 60%+
3. ⏳ Flash TWRP recovery
4. ⏳ Flash LineageOS 23.2
5. ⏳ Flash Magisk
6. ⏳ Initial boot, configure system
7. ⏳ Install Termux + base tooling
8. ⏳ Verify offensive capabilities
9. ⏳ Aesthetic layer (Watch Dogs / DedSec theming)
10. ⏳ Documentation finalization

## Repository Structure
