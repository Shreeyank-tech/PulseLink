# Acknowledgements

[PulseLink](README.md) · v1.00.00 · Public Beta 1

Shreeyank Bankar created the project concept, directed the user interface and user experience, and carried out hardware testing. ChatGPT and Gemini assisted with implementation and debugging. Thank you to everyone testing PulseLink on different computers, phones and tablets.

## Windows and PulseCore

| Component | How PulseLink uses it | License or notices |
| --- | --- | --- |
| [Intel PresentMon](https://github.com/GameTechDev/PresentMon/releases/tag/v2.6.1) 2.6.1 | Frame capture on x64 | MIT. Copyright © 2017–2024 Intel Corporation. See `Tools/PresentMon-LICENSE.txt` and `Tools/PROVENANCE.txt`. |
| [PawnIO Modules](https://github.com/namazso/PawnIO.Modules) 0.2.12 | IntelMSR and IntelMCHBAR sensor modules on eligible Intel systems | GNU LGPL 2.1 or later. Copyright © 2025 namazso. See the source and license locations below. |
| [PawnIO](https://pawnio.eu/) | Optional, separately downloaded signed driver for supported Intel systems | [Official setup and terms](https://github.com/namazso/PawnIO.Setup). The driver is separate from the sensor modules. |
| [System.Management](https://www.nuget.org/packages/System.Management/8.0.0) 8.0.0 | Windows Management Instrumentation queries for equipment and sensor discovery | MIT. © .NET Foundation and Contributors. See `Legal/Microsoft-LICENSE.txt` and `Legal/Microsoft-NOTICES.txt`. |
| [Microsoft .NET](https://dotnet.microsoft.com/en-us/download/dotnet) | Windows desktop runtime, installed separately when needed | Microsoft supplies the runtime under its applicable terms. |
| [NSIS](https://nsis.sourceforge.io/) | Windows installer | See `Legal/NSIS-Copyright.txt` for component notices. |

### PawnIO module source

The Windows installation directory contains the following files under `Legal`:

- `PawnIO.Modules-0.2.12-source.zip` contains the module source, including `IntelMSR.p`, `IntelMCHBAR.p` and `COPYING`.
- `LGPL-2.1.txt` contains the GNU Lesser General Public License, version 2.1.

The optional PawnIO driver has its own installation and removal process. Removing PulseLink leaves that driver installed.

## Android

| Library | Credit | Purpose |
| --- | --- | --- |
| [OkHttp](https://github.com/square/okhttp) 4.12.0 | Square, Inc. and contributors | WebSocket communication |
| [Okio](https://github.com/square/okio) 3.6.0 | Square, Inc. and contributors | Buffered input and output |
| [Kotlin standard library](https://github.com/JetBrains/kotlin) 1.9.10 | JetBrains and Kotlin contributors | Runtime support for the networking libraries |

These Android libraries use the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). The APK includes the license text in `assets/notices.txt`. The dashboard uses Android platform APIs.

## Scope

The [PulseLink license](LICENSE.txt) applies to the original project materials it identifies. Third-party software retains its own terms. Listing a project, company or product here does not imply sponsorship or endorsement.
