<div align="center">

<img src="https://raw.githubusercontent.com/amraliiu88/AdvancedWinbox/459db5acfc3d0ef947df75d6b95b1f218ae23c45/winbox-hero.svg" width="100%" alt="Advanced Winbox independent Windows network toolkit — conceptual interface illustration" />

**Three network utilities in one portable Windows application.**  
ابزار یکپارچه مدیریت و بررسی شبکه، ساختهٔ امیرعلی جبلی

### Download | دانلود

<a href="https://github.com/amraliiu88/AdvancedWinbox/releases/download/v1.0.2/AdvancedWinbox-portable-x64.exe"><img src="https://raw.githubusercontent.com/amraliiu88/AdvancedWinbox/05534d119286faeb2e3928a60bbc985b980a8924/download-windows.svg" width="370" alt="Windows x64 Advanced Winbox portable EXE v1.0.2 owner-approved pre-release" /></a>

**v1.0.2 — نسخهٔ آزمایشی تأییدشده توسط امیر**  
[GitHub Releases · بایگانی نسخه‌ها](https://github.com/amraliiu88/AdvancedWinbox/releases)

</div>

## Three tools | سه ابزار

- **WinBox:** the application retrieves the official MikroTik WinBox v4.5 on first use and verifies its provenance and integrity. It does not redistribute the proprietary WinBox executable. Internet access is required for the initial download.
- **LAN scanner:** independent local-network scanner with device identification, IP, MAC and host information where available. Not the proprietary Advanced IP Scanner application. Scan only networks you own or are authorized to manage.
- **TFTP and network services:** independent built-in TFTP/DHCP/DNS/SNTP/Syslog controls and integration with the unmodified upstream Tftpd64 4.74 archive. Network services are off by default; turn on DHCP only on an isolated or explicitly authorized network.

## Release verification

| Item | Status |
| --- | --- |
| Version | v1.0.2, owner-approved test pre-release |
| Architecture | Windows x64, self-contained single EXE |
| File size | 72,963,860 bytes |
| SHA-256 | `3576d1dba4bdc3bd20c32a8b1de32300f11396a90b0a64243fb0da15806348dc` |
| Core tests | 36/36 passed, including the previously tested core functions and signed updater verification |
| Native Windows app | Owner-approved; router connectivity and native restart/rollback not independently verified |

The banner is a concept illustration, not an actual scan. This is an independent project, not an official MikroTik or Advanced IP Scanner product. The integrated official utilities remain subject to their own licenses.

## Third-party credits and source

- [MikroTik WinBox official downloads](https://mikrotik.com/download) — copyright and trademarks belong to MikroTik. Downloaded separately from the official source under its own terms.
- [Tftpd64 v4.74 by Philippe Jounin](https://github.com/PJO2/tftpd64/releases/tag/v4.74) — unmodified separate program, copyright Philippe Jounin and contributors. Its license notices are preserved in the distribution. [Exact corresponding upstream source (v4.74)](https://github.com/PJO2/tftpd64/tree/v4.74), including build scripts. [Upstream license](https://github.com/PJO2/tftpd64/blob/v4.74/license.md). [Upstream readme/license clarification](https://github.com/PJO2/tftpd64/blob/v4.74/readme.txt).

Windows may show normal security prompts for unfamiliar applications. Check the hash and publisher before running; do not disable Windows security.
