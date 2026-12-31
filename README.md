<div align="center">

<img src="winbox-hero.svg" width="100%" alt="Advanced Winbox independent Windows network toolkit — conceptual interface illustration" />

**Three network utilities in one portable Windows application.**  
ابزار یکپارچه مدیریت و بررسی شبکه، ساختهٔ امیرعلی جبلی

### Download | دانلود

<a href="https://github.com/amraliiu88/AdvancedWinbox/releases/download/v1.0.0/AdvancedWinbox-portable-x64.exe"><img src="download-windows.svg" width="370" alt="Windows x64 Advanced Winbox portable EXE v1.0.0 test release" /></a>

[Direct EXE download](https://github.com/amraliiu88/AdvancedWinbox/releases/download/v1.0.0/AdvancedWinbox-portable-x64.exe) · [Release notes](https://github.com/amraliiu88/AdvancedWinbox/releases/tag/v1.0.0)

</div>

## Three tools | سه ابزار

- **WinBox:** the application retrieves the official MikroTik WinBox v4.5 on first use and verifies its provenance and integrity. It does not redistribute the proprietary WinBox executable. Internet access is required for the initial download.
- **LAN scanner:** independent local-network scanner with device identification, IP, MAC and host information where available. Not the proprietary Advanced IP Scanner application. Scan only networks you own or are authorized to manage.
- **TFTP and network services:** independent built-in TFTP/DHCP/DNS/SNTP/Syslog controls and integration with the unmodified upstream Tftpd64 4.74 archive. Network services are off by default; turn on DHCP only on an isolated or explicitly authorized network.

## Release verification

| Item | Status |
| --- | --- |
| Version | v1.0.0, test pre-release |
| Architecture | Windows x64, self-contained single EXE |
| File size | 72,926,996 bytes |
| SHA-256 | `2f4c2e258c0a38152544935c2a4bdde19c389c854cb6286a03a430e6f99dba4c` |
| Core tests | 21/21 passed, including TFTP GET/PUT with exact byte integrity |
| Native Windows UI and real MikroTik | Not yet verified |

The banner is a concept illustration, not an actual scan. This is an independent project, not an official MikroTik or Advanced IP Scanner product. The integrated official utilities remain subject to their own licenses.

## Third-party credits and source

- [MikroTik WinBox official downloads](https://mikrotik.com/download) — copyright and trademarks belong to MikroTik. Downloaded separately from the official source under its own terms.
- [Tftpd64 v4.74 by Philippe Jounin](https://github.com/PJO2/tftpd64/releases/tag/v4.74) — unmodified separate program, copyright Philippe Jounin and contributors. Its license notices are preserved in the distribution. [Exact corresponding upstream source (v4.74)](https://github.com/PJO2/tftpd64/tree/v4.74), including build scripts. [Upstream license](https://github.com/PJO2/tftpd64/blob/v4.74/license.md). [Upstream readme/license clarification](https://github.com/PJO2/tftpd64/blob/v4.74/readme.txt).

Windows may show normal security prompts for unfamiliar applications. Check the hash and publisher before running; do not disable Windows security.
