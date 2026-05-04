# OnePlus 7T Red Team Build - Session Notes

Date: 2026-05-03
Operator: Cameron Peete (campeete)
Target Device: OnePlus 7T HD1907 (T-Mobile US variant, codename OnePlus7TTMO)
Goal: Convert secondhand T-Mobile-branded OnePlus 7T into a dedicated red team / Wi-Fi / Bluetooth / NFC research lab device.
Outcome: Build halted at bootloader unlock step due to T-Mobile carrier lock policy. Device remains in stock OxygenOS state, unmodified. Pending OnePlus unlock token request and T-Mobile SIM unlock approval.

## TL;DR

Spent the session prepping a clean LineageOS 23.2 + Magisk + Termux build for a OnePlus 7T acquired via Facebook Marketplace. Hit a hard wall when fastboot flashing unlock was rejected with the error "Please flash unlock token first" - the phone is a T-Mobile carrier-locked unit (HD1907), and OnePlus + T-Mobile require a multi-step approval process before bootloader modification is permitted. Successfully retrieved the device's unique unlock code via fastboot oem get_unlock_code and saved it for later use. Build resources (LineageOS, TWRP, Magisk, boot animation) all downloaded, verified by SHA-256, and staged.

## Device Profile

| Field | Value |
|-------|-------|
| Model | HD1907 |
| Variant | T-Mobile US (carrier-locked) |
| Codename | OnePlus7TTMO |
| SoC | Qualcomm Snapdragon 855+ (sm8150) |
| Storage variant | SDM UFS |
| RAM | 8 GB + 3 GB virtual swap |
| Storage | 128 GB UFS |
| Stock OS | OxygenOS / Android 12 |
| Bootloader status | Locked |
| Verified boot state | green |
| ADB serial | 7947f8d6 |
| PCBA serial | 001986309929032200000625 |
| IMEI | Invalid / null (99... prefix) |

## IMEI Anomaly

The device returned an invalid IMEI when probed. The leading 99... prefix is not a real GSMA TAC and indicates the EFS partition has been wiped or corrupted. Possible causes: previous owner manually nulled the IMEI, failed firmware flash corrupted the modem partition, or hardware-level damage.

Operating decision: this device is treated as offline lab equipment only. No cellular activation will be attempted regardless of unlock outcome, in accordance with 18 U.S.C. 1029 and the Wireless Telephone Protection Act.

## Build Stack

| Layer | Component | Version | Source |
|-------|-----------|---------|--------|
| Recovery | TWRP (Arm1nas FBEv1) | 3.7.1_12-0-v3 | github.com/arminask/android_device_oneplus_hotdog |
| Base OS | LineageOS | 23.2 nightly (Android 16) | download.lineageos.org/devices/hotdogb |
| Root | Magisk | v30.7 | github.com/topjohnwu/Magisk |
| Userland | Termux | latest | f-droid.org |

## Verified Downloads (SHA-256)

619c8945d40f602ccee3be5a802dc1bf635828b5c02cf384bbea1b01371a3f58  lineage-23.2-20260501-nightly-hotdogb-signed.zip
f5435fb49479257634589881c3baed6d127777e151fe8115b81f6b52248fbd78  twrp-3.7.1_12-0-hotdog.img
e0d32d2123532860f97123d927b1bb86c4e08e6fd8a48bfc6b5bee0afae9ebd5  Magisk-v30.7.apk

## Unlock Code (captured)

Serial Number: 7947f8d6
PCBA: 001986309929032200000625
Unlock Code:
  7B12B69BB7EFBBF6D7AA822CC99D09DC
  80603846DAB2038A7329D8A5467E48F2

## The Wall: T-Mobile Carrier Lock

### What happened

Pre-flight checks all passed. Battery at 60%, OEM unlock toggle on, bootloader fastboot accessible, no tampering reported. Ran fastboot flashing unlock. Result:

FAILED (remote: 'Please flash unlock token first.')

### Diagnosis

OnePlus T-Mobile US variants enforce a two-layer unlock policy:

Layer 1: T-Mobile carrier SIM lock - must be removed by T-Mobile
Layer 2: OnePlus bootloader unlock - requires unlock token from OnePlus (gated on Layer 1)
Layer 3: Standard fastboot flashing unlock command

Standard tutorials assume the global variant (HD1900 / HD1903) which has no Layer 1 or 2. This device (HD1907) has both.

### Documented official path

Per the XDA Developers community thread by craznazn:

1. Get phone SIM-unlocked by T-Mobile
2. Toggle OEM Unlocking in Developer Options (done)
3. Run fastboot oem get_unlock_code (done - captured)
4. Submit application at oneplus.com/unlock_token
5. Wait 1-2 weeks for OnePlus to email back unlock.bin
6. fastboot flash cust-unlock unlock.bin
7. fastboot flashing unlock

### Why this device is harder

1. No T-Mobile account on operator side - phone acquired via Marketplace from previous owner
2. Invalid IMEI may fail the OnePlus form's automated validation
3. OnePlus 7T unlock service has reportedly been wound down for older devices

### Decisions made

A patched MSM Download Tool exists in community Discord/forum channels that bypasses both unlock layers. This tool was not used, for these reasons:
- Source verification of community-distributed Windows executables that run with admin privileges is impractical
- Patched MSM packages are frequently re-uploaded with malware
- The combination of wiped IMEI + carrier lock requiring bypass on a Marketplace-acquired device matches the pattern of stolen-phone resale prep
- Compatibility with future security clearance investigation is more valuable than completing this specific build
- Even successful conversion would not restore valid IMEI, so end state is the same offline-only device

## Pending Actions

1. Submit OnePlus unlock token request at oneplus.com/unlock_token
2. Call T-Mobile device unlock line: 1-877-746-0909
3. Wait 14 days for either response
4. Decide path forward based on responses

## Decision Tree

Submit OnePlus unlock token request + Call T-Mobile (5-60 min)
Wait 14 days
|
+- Both grant unlock authorization
|     -> Resume documented build plan on this device
|
+- T-Mobile says no, OnePlus quiet/no
|     -> Retire this device. Options:
|        a) Buy clean OnePlus 7T HD1900/HD1903 from Swappa ($90-150)
|           and reuse all build artifacts as-is
|        b) Pivot to KEYone build pickup from prior session
|        c) Write up T-Mobile carrier lock finding as portfolio
|           blog post; move on
|
+- OnePlus token arrives but T-Mobile blocks SIM unlock
      -> Token is useless without SIM unlock cleared first.
         Same as "T-Mobile says no" path above.

## Lessons Learned (Portfolio Material)

### Technical

1. OnePlus T-Mobile variants enforce a multi-layer unlock policy not documented in mainstream guides. Researchers buying secondhand OnePlus devices need to verify HD1900 or HD1903 model numbers (global) rather than HD1907 (T-Mobile).
2. The "Please flash unlock token first" fastboot error is the diagnostic signature for this scenario.
3. fastboot oem get_unlock_code works on locked T-Mobile units and produces the device-unique unlock fingerprint.
4. Invalid IMEI is independent of carrier lock - a device can have a working bootloader and respond cleanly to fastboot while having a corrupted modem subsystem.

### Procedural

1. Document-first, hardware-second approach held up well. All build artifacts were SHA-256-verified and staged before the irreversible bootloader unlock command. When the unlock failed, no work was lost.
2. Battery state-of-charge matters even when the user thinks it's fine. Phone arrived at 23% and required charging to 60% before the bootloader was willing to attempt unlock.

### Compliance

1. The combination of wiped IMEI + carrier lock + bypass tool requirement is the operational pattern of stolen-phone resale preparation. Researchers operating in contexts requiring future security clearance investigation should treat this combination as a stop signal regardless of personal intent.
2. Operating compromised hardware as offline-only equipment (no SIM, no cellular, no IMEI restoration) is the conservative compliance posture that preserves clearance eligibility while still enabling research use.

## References

- XDA: How To: Unlock the T-Mobile Bootloader by craznazn
- OnePlus token form: https://www.oneplus.com/unlock_token
- LineageOS device page: https://wiki.lineageos.org/devices/hotdogb/
- T-Mobile device unlock: 1-877-746-0909
