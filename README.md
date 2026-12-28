# PulseLink

**Your PC. Your pulse.** · Powered by PulseCore

🌐 [Official PulseLink Website](https://pulselink-1ez.pages.dev/)

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-v1.00.00_Beta_1-blue">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows_%7C_Android-green">
  <img alt="Downloads" src="https://img.shields.io/github/downloads/Shreeyank-tech/PulseLink/total">
</p>

<p align="center">
  <a href="https://github.com/Shreeyank-tech/PulseLink/releases/download/v1.00.00-beta.1/PulseLink_Setup_v1.00.00.exe"><img alt="Download for Windows (.exe)" src="https://img.shields.io/badge/Download_for_Windows-0078D4?style=for-the-badge"></a>
  &nbsp;
  <a href="https://github.com/Shreeyank-tech/PulseLink/releases/download/v1.00.00-beta.1/PulseLink_v1.00.00.apk"><img alt="Download for Android (.apk)" src="https://img.shields.io/badge/Download_for_Android-146C43?style=for-the-badge&amp;logo=android&amp;logoColor=white"></a>
</p>

Keep your game on the main display and watch your PC’s performance on an Android phone or tablet. PulseLink streams readings over your local network, so you can check frame rate, temperatures and fan speed without opening an overlay.

[Find a release](https://github.com/Shreeyank-tech/PulseLink/releases) · [Report a bug](https://github.com/Shreeyank-tech/PulseLink/issues/new) · [License](LICENSE.txt) · [Acknowledgements](ACKNOWLEDGEMENTS.md)

## Screenshots

### Gaming Mode

Monitor your PC's performance while gaming with a customizable dashboard.

![Gaming Mode](screenshots/gaming-landscape.png)

### Detailed Monitoring

View real-time hardware statistics, temperatures, fan speeds and more.

![Detailed Monitoring](screenshots/details-fullscreen.png)

<details>
<summary><b>🎮 Gaming Mode & Custom Layouts</b></summary>

<br>

![Fullscreen Gaming](screenshots/gaming-fullscreen.png)

<p align="center">
  <img src="screenshots/gaming-overview.png" width="30%">
  <img src="screenshots/gaming-portrait.png" width="30%">
  <img src="screenshots/gaming-gpu.png" width="30%">
</p>

</details>

<details>
<summary><b>📊 Detailed Monitoring & Game Tracking</b></summary>

<br>

<p align="center">
  <img src="screenshots/details-portrait.png" width="30%">
  <img src="screenshots/details-game.png" width="30%">
  <img src="screenshots/details-minimized.png" width="30%">
</p>

</details>

<details>
<summary><b>🔴 Session Recording</b></summary>

<br>

![Session Recording](screenshots/recording-landscape.png)

</details>

<details>
<summary><b>💻 PC Specifications</b></summary>

<br>

### System Information

<p align="center">
  <img src="screenshots/specs-device.png" width="30%">
  <img src="screenshots/specs-motherboard.png" width="30%">
  <img src="screenshots/specs-bios.png" width="30%">
</p>

### Hardware

<p align="center">
  <img src="screenshots/specs-cpu.png" width="30%">
  <img src="screenshots/specs-graphics.png" width="30%">
  <img src="screenshots/specs-memory.png" width="30%">
</p>

### Storage, Display & Cooling

<p align="center">
  <img src="screenshots/specs-storage.png" width="30%">
  <img src="screenshots/specs-display.png" width="30%">
  <img src="screenshots/specs-cooling.png" width="30%">
</p>

### Operating System

<p align="center">
  <img src="screenshots/specs-os.png" width="30%">
</p>

</details>

<details>
<summary><b>⚙️ Settings, Connectivity & Sensors</b></summary>

<br>

<p align="center">
  <img src="screenshots/pc-connection.png" width="30%">
  <img src="screenshots/settings.png" width="30%">
  <img src="screenshots/sensor-snapshot.png" width="30%">
</p>

</details>

<details>
<summary><b>🖥️ Windows Host Application</b></summary>

<br>

![Windows Host](screenshots/windows-host.png)

</details>

---

## Public Beta 1 · v1.00.00

**This is a testing build.** The public repository contains documentation. The buttons above download Public Beta 1. You can also find both files under **Releases → Assets**. GitHub’s automatic source archives contain the repository files.

| Device | Download | Requirements |
| --- | --- | --- |
| PC | `PulseLink_Setup_v1.00.00.exe` | Windows 10 or 11, x64 or ARM64, administrator access |
| Phone or tablet | `PulseLink_v1.00.00.apk` | Android 8.0 or later |

The Windows installer is unsigned. The Android APK is signed with the PulseLink Beta certificate. Check the download source and hashes before installing. If Android reports a signature conflict, stop and keep the existing app installed. Uninstalling can erase your layouts and settings.

## First connection

1. Run the Windows installer. It checks for a compatible .NET Desktop Runtime and downloads one from Microsoft if needed. On eligible Intel PCs, the owner can opt into the signed PawnIO driver for additional readings. Internet access is needed for these downloads.
2. Open PulseLink on Windows. Allow the initial scan to finish and open **Compatibility report** to see which sensors are available.
3. Install the APK on Android. Connect both devices to the same trusted private network, a personal hotspot or USB tethering. For USB, enable tethering on the phone.
4. Open PulseLink on Android. Check the device ID on both screens before approving the pairing on Windows.
5. Swipe between Details and Gaming. Start at **5 Hz** and adjust the refresh rate if needed.

## What you can monitor

| View | What to look for |
| --- | --- |
| Details | CPU and GPU clocks, temperatures, load, power, RAM, dedicated VRAM, battery, network and disk activity |
| Gaming | FPS, frame time, fan RPM, current game and thermal throttling where the hardware reports it |
| PC Specifications | Computer model, motherboard, installed BIOS, processors, graphics adapters, memory, drives and displays |
| Session reports | Record readings and export a PDF to review after playing |

Customize tiles with numbers, gauges or graphs. Connect up to three Android devices with independent refresh settings. PulseCore offers 1, 2, 5 and 10 Hz plus an adaptive option. Sensor hardware may update more slowly.

## What to expect during testing

- **Hardware coverage varies.** PulseCore checks available sensor providers locally and saves a profile. After changing a driver, choose **Rescan hardware**. A missing reading does not mean zero.
- **Desktop identification is experimental.** The host uses firmware information to distinguish laptops, prebuilt desktops and custom builds. Generic firmware values can leave the build type unknown.
- **FPS capture is available on x64 only.** Automatic game detection may select another fullscreen application. ARM64 and fresh installations need more physical-device testing.
- **Battery draw measures battery output.** It cannot tell you how much electricity the charger draws from the wall.

## Privacy and pairing

Use a **trusted private network**. Discovery and telemetry travel unencrypted, and the phone does not authenticate the host. Avoid public networks and port forwarding. PulseLink does not require a cloud account or HWiNFO.

The PC saves approved device names, public keys, connection times, a hardware profile and a specifications cache locally. Paired devices can receive hardware readings, game names, process IDs, game icons and session information. The PC sends the specifications snapshot on request. Use **Connected devices** on Windows to forget a device. Local data can remain after uninstalling. Review reports before sharing them.

## Troubleshooting and feedback

If Windows stays on **Waiting for Android**, confirm that both devices can reach each other. Check the local firewall rules for UDP 8766 and TCP 8765. If discovery fails, try the PC’s local IPv4 address in Android settings. Avoid disabling the firewall.

When [opening an issue](https://github.com/Shreeyank-tech/PulseLink/issues/new), include both app versions, Windows and Android versions, PC model, connection method, steps to reproduce and what happened. For missing sensors, include the relevant lines from **Compatibility report → Save report**. Remove names, IP addresses, device IDs and private game or process details first.


## Tested Compatibility

| Platform     | Tested on                       |
|--------------|---------------------------------|
| Windows      | Windows 11 (x64)                |
| Processor    | Intel Core i5                   |
| Graphics     | Intel UHD Graphics              |
| Android      | Android 8, 10 and 16            |
| Connectivity | Wi-Fi, USB tethering, hotspot   |

Testing is ongoing. Hardware and sensor compatibility may vary across devices.

<details>
<summary>Verify the Public Beta 1 downloads with SHA-256</summary>

In PowerShell, open the download folder and run

```powershell
Get-FileHash .\PulseLink_Setup_v1.00.00.exe -Algorithm SHA256
Get-FileHash .\PulseLink_v1.00.00.apk -Algorithm SHA256
```

| File | SHA-256 |
| --- | --- |
| Windows installer | `5696aa7af390c93b692a57a5b1744a0cabc2d6763f24714e37ff02982f91e4b6` |
| Android APK | `c17a4fe059d5a55e4f57f072e12a3bbaaf45d72a08c7bad99afcee6978c83e29` |

These values identify the desktop-detection build of v1.00.00. Renaming a file leaves its hash unchanged. If a hash differs, stop and check the release before running it.

</details>

## Project

**Shreeyank Bankar** created the concept, directed the interface and user experience, and tested the hardware. Development included AI assistance from ChatGPT and Gemini.

[Personal-use and testing terms](LICENSE.txt) · [Third-party software and credits](ACKNOWLEDGEMENTS.md)
