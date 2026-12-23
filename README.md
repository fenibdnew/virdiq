# Virdiq 1.0 Windows Hardware Diagnostics and QR Passport

Virdiq is a free, offline Windows 64-bit hardware diagnostic, benchmark, lifespan estimator, and QR-verified Hardware Passport utility built for PC buyers, sellers, and repair technicians.

Official Website: https://fenibdnew.github.io/virdiq/  
QR Verification Portal: https://fenibdnew.github.io/virdiq/verify.html  
Latest Windows Release: https://github.com/fenibdnew/virdiq/releases/latest

## Download for Windows (64-bit)

| Package | File Name | Best For | Download |
| --- | --- | --- | --- |
| Windows Installer | `Virdiq-Setup-1.0.0.exe` | Standard installation with Desktop and Start Menu shortcuts | [Download Latest Release](https://github.com/fenibdnew/virdiq/releases/latest) |
| Portable Executable | `Virdiq-Portable-1.0.0.exe` | Running directly from a USB flash drive with zero installation | [Download Latest Release](https://github.com/fenibdnew/virdiq/releases/latest) |

System Requirements: Windows 10 or Windows 11 (64-bit x64).

## Key Capabilities

| Module | What It Checks |
| --- | --- |
| 1-Click Automated Audit | Scans hardware specifications, serials, device faults, domain or MDM locks, RAM channel configuration, and runs CPU, GPU, and RAM benchmarks to build a ready-to-export certificate. |
| Hardware Age and Lifespan | Compares display panel EDID manufacture week and year, BIOS release date, Windows OS install date, SSD power-on hours, and battery wear cycles. Flags fresh Windows reinstalls on heavily used drives. |
| Performance Benchmarks | Single-core and multi-core CPU throughput with thermal throttling detection, WebGL 3D stress testing, memory bandwidth and latency, AC charger wattage drop monitoring, and Windows Memory Check launcher. |
| Storage, Battery, and Integrity | Physical drive SMART health, temperature, power-on hours, power cycles, battery design vs full-charge capacity, BitLocker encryption status, active power plan, and GPU driver status. |
| Display, Input, and Media Labs | Dead-pixel inspection patterns, refresh rate measurement, keyboard rollover, mouse polling rate and double-click fault detection, webcam, microphone loopback, and stereo speaker tests. |
| Optional Ports and Touch Lab | Live 2-second USB and Type-C plug verification, video output port detection (HDMI, DisplayPort, VGA, Internal), Ethernet LAN link speed and ping latency, and an interactive 8 by 5 touchscreen grid. |
| Safe System Optimizer | Cleans strictly whitelisted temporary directories and browser caches without touching passwords or logins, flushes DNS cache, flags Power Saver mode, and displays Windows startup applications. |
| Single-Page QR Hardware Passport | Exports a compact A4 PDF or JPEG certificate with a deterministic Part-Swap Seal Hash and scannable QR code verifiable on any smartphone at `verify.html`. |

## Privacy and Security Guarantee

- Runs 100% offline with zero accounts, zero API keys, and zero background telemetry.
- Uses standard user-mode Windows management APIs only (no third-party kernel drivers).
- Safe PC Optimizer only scans and cleans whitelisted temporary and cache directories; browser passwords, bookmarks, cookies, and personal files are never touched.
- QR verification decodes embedded certificate data locally in the browser with no external database storing your hardware serial numbers.

## Windows SmartScreen First-Run Note

Because Virdiq 1.0 is an independent free utility distributed without a commercial code-signing certificate, Windows Defender SmartScreen may display an unrecognized app warning when opened for the first time.

1. Confirm you downloaded the executable from `https://github.com/fenibdnew/virdiq/releases/latest`.
2. Click **More info** on the SmartScreen window.
3. Click **Run anyway** to start the installer or portable app.

## Developer

**ARIFUZZAMAN**  
Hardware Diagnostics Specialist and Independent Developer  
Built in Bangladesh for global users  
Official Portal: https://github.com/fenibdnew/virdiq

Thank you for downloading, installing, and using Virdiq. This utility is completely free with no API keys, no accounts, and no telemetry so buyers, sellers, and technicians worldwide can verify computer hardware with confidence.
