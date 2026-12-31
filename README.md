# PulseLink

**Your PC. Your pulse.** · Powered by PulseCore

🌐 [Official PulseLink Website](https://pulselink-1ez.pages.dev/)

<p align="center">
  <img alt="Windows v1.2.0" src="https://img.shields.io/badge/Windows-v1.2.0-0078D4">
  <img alt="Android v1.2.1" src="https://img.shields.io/badge/Android-v1.2.1-146C43">
  <img alt="Downloads" src="https://img.shields.io/github/downloads/Shreeyank-tech/PulseLink/total">
</p>

<p align="center">
  <a href="https://github.com/Shreeyank-tech/PulseLink/releases/download/v1.2.0/PulseLink_Setup_v1.2.0.exe"><img alt="Download for Windows (.exe)" src="https://img.shields.io/badge/Download_for_Windows-0078D4?style=for-the-badge"></a>
  &nbsp;
  <a href="https://github.com/Shreeyank-tech/PulseLink/releases/download/v1.2.0/PulseLink_v1.2.1.apk"><img alt="Download for Android (.apk)" src="https://img.shields.io/badge/Download_for_Android-146C43?style=for-the-badge&amp;logo=android&amp;logoColor=white"></a>
</p>

Keep your game on the main display and watch your PC’s performance on an Android phone or tablet. PulseLink streams readings over your local network, so you can check frame rate, temperatures and fan speed without opening an overlay.

[First stable release](https://github.com/Shreeyank-tech/PulseLink/releases/tag/v1.2.0) · [Report a bug](https://github.com/Shreeyank-tech/PulseLink/issues/new) · [License](LICENSE.txt) · [Acknowledgements](ACKNOWLEDGEMENTS.md)

## First stable release

| Device | Download | Requirements |
| --- | --- | --- |
| Windows PC | [PulseLink Setup v1.2.0](https://github.com/Shreeyank-tech/PulseLink/releases/download/v1.2.0/PulseLink_Setup_v1.2.0.exe) | Windows 10 or 11, x64 or ARM64, administrator access |
| Android phone or tablet | [PulseLink v1.2.1](https://github.com/Shreeyank-tech/PulseLink/releases/download/v1.2.0/PulseLink_v1.2.1.apk) | Android 8.0 or later |

Download one app for each device. Windows handles the provider ZIP automatically. GitHub’s source archives contain the public repository files.

### Upgrading from an earlier version

- **Android Beta** — The stable app uses a new signing key. Export your custom layouts and recordings to a shared folder such as Downloads and check the backups before uninstalling Beta. Uninstalling removes local app data. Install the stable APK, pair again and import compatible layouts.
- **Android Preview** — Preview can stay installed alongside the stable app. The two apps keep separate settings.
- **Android stable v1.2.0** — Install v1.2.1 directly over a copy signed with the same release key.
- **Windows** — Exit PulseLink from the system tray and run the installer under the same Windows account. The installer is unsigned. Check the source and checksum before running it.

### Highlights

- **Windows · AHD 2.1** skips dedicated VRAM checks on recognized integrated-only systems and skips battery readings when Windows reports no battery. The compatibility report lists selected providers and unavailable sensors.
- **Android · Dashboard editing** lets you compare numbers, gauges and graphs while the editor stays open. Open **PC Specifications** directly from Settings and swipe between hardware categories.
- **Android · Tablet layout** adjusts gauge and chart sizing in CPU, Current Game and Thermal Throttling details.

## First connection

1. Run the Windows installer. It checks for a compatible .NET Desktop Runtime and downloads one from Microsoft if needed. On eligible Intel PCs, the owner can opt into the signed PawnIO driver for additional readings. Internet access is needed for these downloads.
2. Open PulseLink on Windows. Stay online for the initial scan (up to ten minutes) and open **Compatibility report** to see which sensors are available.
3. Install the APK on Android. Connect both devices to the same trusted private network, a personal hotspot or USB tethering. For USB, enable tethering on the phone.
4. Open PulseLink on Android. Check the device ID on both screens before approving the pairing on Windows.
5. Swipe between Details and Gaming. Start at **5 Hz** and adjust the refresh rate if needed.

Normal monitoring works offline once setup is complete.

## What you can monitor

| View | What to look for |
| --- | --- |
| Details | CPU and GPU clocks, temperatures, load, power, RAM, dedicated VRAM, battery, network and disk activity |
| Gaming | FPS, frame time, fan RPM, current game and thermal throttling where the hardware reports it |
| PC Specifications | Computer model, motherboard, installed BIOS, processors, graphics adapters, memory, drives and displays |
| Session reports | Record readings and export a PDF to review after playing |

Customize tiles with numbers, gauges or graphs. Connect up to three Android devices with independent refresh settings. PulseCore offers 1, 2, 5 and 10 Hz plus an adaptive option. Sensor hardware may update more slowly.

## Hardware discovery and compatibility

After a driver or hardware change, connect to the internet and choose **Rescan hardware**. AHD checks connectivity through Google and Microsoft. Your hardware profile stays on the PC. If a scan loses connectivity, reconnect and start a new scan.

After saving a profile, PulseLink removes unused optional WMI readers. When a rescan needs them, Windows downloads the [matching provider archive](https://github.com/Shreeyank-tech/PulseLink/releases/download/v1.2.0/PulseLink_Providers_v1.2.0.zip) and checks each reader against its built-in checksum. If the download fails, rerun the matching Windows installer to restore the readers.

- **Hardware coverage varies.** A missing reading does not mean zero.
- **Desktop identification is experimental.** The host uses firmware information to distinguish laptops, prebuilt desktops and custom builds. Generic firmware values can leave the build type unknown.
- **FPS capture is available on x64 only.** Automatic game detection may select another fullscreen application. ARM64 and fresh installations need more physical-device testing.
- **Battery draw measures battery output.** It cannot tell you how much electricity the charger draws from the wall.

## Privacy and pairing

Use a **trusted private network**. Discovery and telemetry travel unencrypted, and the phone does not authenticate the host. Avoid public networks and port forwarding. PulseLink does not require a cloud account or HWiNFO.

The PC saves approved device names, public keys, connection times, a hardware profile and a specifications cache locally. Paired devices can receive hardware readings, game names, process IDs, game icons and session information. The PC sends the specifications snapshot on request. Use **Connected devices** on Windows to forget a device. Local data can remain after uninstalling. Review reports before sharing them.

## Troubleshooting and feedback

If Windows stays on **Waiting for Android**, confirm that both devices can reach each other. Check the local firewall rules for UDP 8766 and TCP 8765. If discovery fails, try the PC’s local IPv4 address in Android settings. Avoid disabling the firewall.

When [opening an issue](https://github.com/Shreeyank-tech/PulseLink/issues/new), include both app versions, Windows and Android versions, PC model, connection method, steps to reproduce and what happened. For missing sensors, include the relevant lines from **Compatibility report → Save report**. Remove names, IP addresses, device IDs and private game or process details first.


## Platforms tested during development

| Platform     | Tested on                       |
|--------------|---------------------------------|
| Windows      | Windows 11 (x64)                |
| Processor    | Intel Core i5                   |
| Graphics     | Intel UHD Graphics              |
| Android      | Android 8, 10 and 16            |
| Connectivity | Wi-Fi, USB tethering, hotspot   |

Hardware and driver support varies by device.

## Verify downloads

Download [SHA256SUMS.txt](https://github.com/Shreeyank-tech/PulseLink/releases/download/v1.2.0/SHA256SUMS.txt) from the same release. In PowerShell, open the folder containing your download and run the command for your file.

```powershell
Get-FileHash .\PulseLink_Setup_v1.2.0.exe -Algorithm SHA256
Get-FileHash .\PulseLink_v1.2.1.apk -Algorithm SHA256
Get-FileHash .\PulseLink_Providers_v1.2.0.zip -Algorithm SHA256
```

Compare the full hash with the entry for that filename. Uppercase and lowercase letters are equivalent. If the entry is missing or differs, check the release before installing.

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

## Project

**Shreeyank Bankar** created the concept, directed the interface and user experience, and tested the hardware. Development included AI assistance from ChatGPT and Gemini.

[Personal-use and testing terms](LICENSE.txt) · [Third-party software and credits](ACKNOWLEDGEMENTS.md)
