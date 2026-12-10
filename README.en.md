# MSI Crosshair 16 HX D14VFKG EFI

[简体中文](README.md) | **English**

Hackintosh EFI for the MSI Crosshair 16 HX D14VFKG. EFI files were updated on December 9, 2026; the feature status below includes earlier testing on this machine.
The EFI is based on a modified version of NullMoth's 1401 configuration.
It includes the MSIECBridge driver and keyboard configuration required by [MSI Control](https://github.com/Amanyous/MSI-Control/releases/latest). Install and run the MSI Control app separately in macOS.
This configuration works in discrete GPU mode. Hybrid mode has not been tested.
The previously tested system was macOS 26.7.3 (25G342), using the MacBookPro16,2 SMBIOS.
This configuration is specific to this machine. Having another 14th-generation Intel CPU does not make it directly compatible.

## Hardware

| Component | Hardware |
| --- | --- |
| Model | MSI Crosshair 16 HX D14VFKG |
| CPU | Intel Core i7-14700HX |
| Chipset | Intel HM770 |
| Memory | Samsung 32 GB (2 × 16 GB), 5600 MHz |
| Discrete GPU | NVIDIA GeForce RTX 4060 Laptop GPU, 8 GB, 10de:28a0 |
| Integrated GPU | Intel Raptor Lake-S UHD Graphics, 8086:a788 |
| Internal display | AUO / AUO07B2, 2560 × 1600, 240 Hz |
| Wi-Fi | Intel Wi-Fi 6E AX211, 8086:7a70 |
| Ethernet | Realtek RTL8111/8168 Gigabit Ethernet, 10ec:8168 |
| Audio | Realtek ALC256; Intel Raptor Lake HDA / DSP, 8086:7a50 |
| Internal microphone | Intel digital microphone (DMIC), using OhMyDSP |
| NVMe controllers | Samsung PM9C1a (144d:a80d), BM9C1 (144d:a80f) |
| USB controller | Intel Raptor Lake XHCI, 8086:7a60 |

## Feature Status

✓ means there is working feedback or runtime evidence. x means unavailable or blocked.
Pending means there is insufficient evidence, not necessarily unsupported hardware. A ✓ with a known issue does not mean the feature works perfectly.

| Hardware / feature | Status | Notes / known issues |
| --- | :---: | --- |
| i7-14700HX / boot | ✓ | macOS boots and the CPU name is corrected. Power consumption and overall performance have not been fully validated. |
| 32 GB memory | ✓ | Both 16 GB modules are detected. |
| RTX 4060 Laptop | ✓ | Install the [nullmoth](https://github.com/nullmoth/nvidia-macos-driver) driver after entering macOS. |
| Intel integrated GPU | x | Unavailable. |
| Internal display / HiDPI | ✓ | Native panel: 2560 × 1600 at 240 Hz; native 2× HiDPI: 1280 × 800. Additional modes require the display override below and `nvfbhidpi=1`, without editing or flashing EDID. The uploaded EFI does not include this argument. Additional modes at 240 Hz still require testing. |
| Display brightness | ✓ | Click `Turn brightness on` in the 1401 app, or add `nvrmacpibl=1` to OpenCore `boot-args`, then restart. Brightness control works after enabling it. The uploaded EFI does not include this argument. |
| AX211 Wi-Fi | ✓ | Includes [ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) 0.7.0 and BTLEAdvFixup 0.9.12, with Wi-Fi 6 and WPA3 arguments enabled. WPA3 handshakes and experimental AWDL arguments have not been revalidated. Enabled arguments do not establish working support. |
| Bluetooth | ✓ | Working. |
| Realtek Ethernet | Pending | RealtekRTL8111 is configured; actual network access has not been tested. |
| ALC256 speakers | ✓ | Working. |
| Intel digital microphone (DMIC) | ✓ | OhMyDSP core 0.3.3 / HAL 0.3.4; actual recording has been reported on this machine. Requires the complete system components. |
| Keyboard | ✓ | Working. |
| F4 touchpad toggle | ✓ | Requires MSI Control. |
| F5 microphone mute | ✓ | Requires MSI Control. |
| F6 Bluetooth toggle | ✓ | Requires MSI Control. |
| Num Lock indicator | ✓ | Requires MSI Control. |
| Keyboard function indicators | ✓ | Requires MSI Control. |
| Touchpad | ✓ | Working. |
| Built-in camera | ✓ | FaceTime works; Photo Booth shows a black screen. |
| Apple Account | ✓ | Works on this machine. Uploaded identity fields are cleared; generate and fill in your own. Do not share another machine's identity. This reduces identity conflicts but does not guarantee protection from account restrictions. |
| Battery charge | ✓ | Includes the SMCBatteryManager charge synchronization fix verified on this machine. Other models are untested. |
| Sleep / wake | x | Automatic restart after sleep still occurs with NullMoth 3.0, reported as EFI Sleep Wake Failure `0x1f`. Investigation is ongoing. |
| AirDrop | ✓ | Confirmed working on this machine. |
| Android / iPhone USB tethering | ✓ | Working. |

### Keyboard and MSI Control

F4 toggles the touchpad, F5 mutes the microphone, and F6 toggles Bluetooth. All require MSI Control to be running.
Num Lock and keyboard function indicators are confirmed working and also require MSI Control.
This does not mean every function key has been configured to require holding Fn.

These are observations from this machine's installed system. Copying the repository EFI alone does not provide every feature.
Graphics, digital microphone, and MSI Control features require their corresponding system drivers or app.

## BIOS Settings

BIOS shortcut reported for this machine: `Alt + F2 + Right Shift + Copilot`.
These settings are for the MSI Crosshair 16 HX D14VFKG; keys and option names may differ on other models.

| Setting | Value |
| --- | --- |
| Secure Boot | Disabled |
| Intel VMD | Disabled |
| Fast Boot | Disabled |
| SATA mode | AHCI |

Save the settings and boot the installation media. Install the NullMoth driver for the RTX 4060 Laptop separately after entering macOS.

## HiDPI Installation

The repository provides the [HiDPI-Minimal display override](HiDPI-Minimal/) and a [complete installation / recovery guide in Chinese](HiDPI-Minimal/安装教程.md), for this machine's AUO07B2 2560 × 1600 panel (vendor ID `6af`, product ID `7b2`).

1. Enter macOS and install the graphics driver following the [NullMoth project instructions](https://github.com/nullmoth/nvidia-macos-driver). Add `nvfbhidpi=1` to the OpenCore `boot-args` used for the actual boot. The uploaded EFI does not include this argument.
2. Download and extract the repository ZIP. Move its `HiDPI-Minimal` folder to the Desktop. Back up any existing override first, following the complete guide.
3. Install the override in Terminal:

```sh
sudo mkdir -p /Library/Displays/Contents/Resources/Overrides/DisplayVendorID-6af
sudo install -o root -g wheel -m 644 "$HOME/Desktop/HiDPI-Minimal/DisplayVendorID-6af/DisplayProductID-7b2" /Library/Displays/Contents/Resources/Overrides/DisplayVendorID-6af/DisplayProductID-7b2
```

4. Restart manually. Run `nvram boot-args` and confirm that `nvfbhidpi=1` is present.
5. Install [BetterDisplay](https://github.com/waydabber/BetterDisplay), enable HiDPI in the app, and select a resolution. Whether 240 Hz is available depends on the modes actually offered.

The December 10, 2026 update replaces the previous override and installation guide with the latest minimal package. Target HiDPI modes are all 16:10:

| Logical resolution | Requested 2× rendering size |
| --- | --- |
| 1280 × 800 | 2560 × 1600 |
| 1440 × 900 | 2880 × 1800 |
| 1600 × 1000 | 3200 × 2000 |
| 1920 × 1200 | 3840 × 2400 |
| 2048 × 1280 | 4096 × 2560 |

The 2560 × 1600 HiDPI request (5120 × 3200 rendering) has been removed. The earlier 16:9 mode, 2048 × 1152, is also excluded. Removing that HiDPI request does not remove the native non-HiDPI 2560 × 1600 mode. Availability of all modes and their combinations with 240 Hz still requires hardware testing. This upload did not modify the EFI.

**File type:** `DisplayProductID-7b2` is a macOS display override plist, without a modified EDID. Install it in the Overrides path above. Do not import it through BetterDisplay's “Load EDID data” option. This procedure does not write the panel EEPROM or modify `/System`.

Statements such as “already configured” or “no need to reinstall” in the bundled guide refer to the author's machine. First-time users must complete the prerequisites above.

## Digital Microphone Driver

[Download the complete OhMyDSP RPL-S driver package](OhMyDSP-RPLS-Install-20261111.zip)

The driver works on this machine. The archive includes the kext, HAL, daemon, SOF firmware, topology, source code, and Chinese installation / rollback instructions. It is not a double-click `.pkg` installer.
Copying only OhMyDSP.kext into the EFI is insufficient to install the system microphone components.

1. Extract the archive and read `README-中文.md`. Install the system components and check the EFI entries as documented.
2. Restart manually after installation. The core normally waits about 30 seconds after boot before initializing.
3. Select `Internal Microphone (DMIC)` in the system sound input settings.
4. If Siri does not respond, switch the input to the built-in microphone, then back to the digital microphone driver.

The Siri input-switching procedure is a temporary workaround reported by the user; it does not fix the underlying switching issue.
Third-party app permissions, sleep/wake, and stability with the shared audio controller remain to be tested.
This driver targets this machine's RPL-S / 8086:7a50 and matching DMIC topology. It is not a generic driver for all 14th-generation systems.

## Before Use

The repository's `EFI/BOOT` and `EFI/OC` are sanitized copies of the internal-drive EFI from December 9, 2026. Older Releases archives do not represent the current directory contents.
Backup configs, hidden metadata, and logs are excluded. Serial number, MLB, UUID, ROM, and Bluetooth controller identity have been cleared. Generate your own SMBIOS identity before use.
Uploading did not modify the original internal-drive or USB EFI. The Microsoft boot directory is not included.

The uploaded EFI removes NullMoth NVIDIA boot arguments, related AMFI / IPC arguments, the `IONDRVSupport` blocking entry, and the NullMothSafe tool. Install and configure the driver in macOS according to the upstream instructions. Feature status above describes this machine after driver installation.
Removing AMFI arguments from this machine's already-installed driver environment previously caused a black screen. Only the uploaded copy was cleaned; the USB configuration in use was left unchanged.
Do not directly apply this configuration to different hardware. Third-party binaries and source code retain their upstream licenses.

### SMBIOS Identity and ROM

Back up a working EFI first. Open the configuration you intend to install, `EFI/OC/config.plist`, in ProperTree and edit `PlatformInfo → Generic`. Do not overwrite your only working boot configuration without a fallback.

1. Use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) to generate a new identity for `MacBookPro16,2`. Do not use a real Mac's identity or someone else's values.
2. Fill in the fields below. Keep `SystemProductName=MacBookPro16,2`; do not arbitrarily change the model.
3. Save and validate the plist, then verify booting from a backup boot device before replacing the internal-drive EFI. If you already have a working personal identity, restore it from your own backup rather than repeatedly generating new values.

| Generic field | Type | Value |
| --- | --- | --- |
| `SystemSerialNumber` | String | Serial from GenSMBIOS |
| `MLB` | String | Board Serial from GenSMBIOS |
| `SystemUUID` | String | SmUUID from GenSMBIOS |
| `ROM` | Data | The MAC address of a fixed network adapter on your machine, without colons: 12 hexadecimal characters / 6 bytes. Not a Bluetooth address. |

For example, `AA:BB:CC:DD:EE:FF` becomes `AABBCCDDEEFF` in the Data editor. This is a format example only; do not reuse it. Do not enter the 12 characters as a String.
Do not upload your identity or ROM to GitHub. Correct values do not guarantee Apple service availability or prevent account restrictions. See the [OpenCore Apple services guide](https://dortania.github.io/OpenCore-Post-Install/universal/iservices.html).

### Bluetooth Controller Configuration

Bluetooth identity is separate from SMBIOS identity. ROM or a network adapter's MAC address cannot replace `bluetoothInternalControllerInfo`.
The uploaded copy removes the original machine's identity, retains Bluetooth drivers and USB mapping, and preserves the generic Intel Bluetooth compatibility values described in the [BlueToolFixup documentation](https://github.com/acidanthera/BrcmPatchRAM#bluetoolfixup).

These entries are already set under `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82`. Both are Data, not String:

| Argument | Hex value | Meaning |
| --- | --- | --- |
| `bluetoothExternalDongleFailed` | `00` | One zero byte; a status variable, not a Bluetooth MAC address |
| `bluetoothInternalControllerInfo` | `0000000000000000000000000000` | 13 zero bytes; a generic compatibility value required by the driver, with no original-machine address |

Do not fill in the author's or another machine's Bluetooth address, or substitute ROM for these values. Matching entries in `NVRAM → Delete` are retained so old values are removed before Add supplies the generic values.
If Bluetooth still fails, check IntelBluetoothFirmware / BlueToolFixup loading and the Bluetooth USB port mapping. These two entries do not guarantee a fix for every Bluetooth problem or establish working AirDrop support by themselves.

Re-pairing devices may be necessary. An NVRAM reset affects other boot settings and is not a required installation step. Keep a fallback boot device and configuration backup before resetting it if needed.

### Current EFI Update

The main EFI uses HybridPM instead of CPUFriend / CPUFriendDataProvider, while retaining MSIECBridge 0.4.9 (API 15) and IntelHybridCores 0.4.1. Deep idle C8/C10 is enabled by default (`hpmcst=1`), with boot EPP set to `192`. HybridPM USB sleep and PCI D3 changes remain disabled. Restart from the matching EFI after changing its boot configuration.

The main EFI removes old Intel AWDL boot arguments and inactive AirportItlwm / IntelBTPatcher entries. MSI Control `0.3.131 (247)` can read mounted EFI configurations from its Hardware Drivers page, configure EPP for each performance profile, and check or replace compatible drivers for the detected network adapter. Keep a working fallback EFI before replacing drivers.

The active scheduling mode should be checked against IntelHybridCores runtime readback. Per-core frequency collection is limited by the kernel version; compatibility with other CPUs and kernels has not been verified.
