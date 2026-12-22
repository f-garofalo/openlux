# OpenLux Network Bridge

[![Version](https://img.shields.io/badge/Version-2.0.4-green.svg)](./src/version.h)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![ESP32](https://img.shields.io/badge/ESP32-Supported-blue.svg)](https://www.espressif.com/en/products/socs/esp32)
[![PlatformIO](https://img.shields.io/badge/PlatformIO-Ready-orange.svg)](https://platformio.org/)

> **Open-source network bridge (WiFi/Ethernet) for Luxpower inverters** - Connect your Luxpower/EG4 inverter to Home Assistant through a local TCP-to-RS485 bridge.
> **Status**: in active development/testing; so far tested only by the author. More field testing and scenarios are needed.
> **Note**: for study/personal use only, not intended for sale.
> **No affiliation**: This project is independent and not endorsed by LuxpowerTek. LuxpowerTek, and EG4 are trademarks of their respective owners. This project is not affiliated with, sponsored by, or endorsed by these companies.

> [!IMPORTANT]
> **OpenLux is ESP32 firmware, not a Home Assistant integration**: it cannot be added from HACS or from Home Assistant's "Add from a GitHub link" dialog.
> Flash it to an ESP32 first (see [Quick Start](#-quick-start)), then install the separate [LuxPower Modbus Integration](https://github.com/ant0nkr/luxpower-ha-integration) in Home Assistant (see [Home Assistant Integration](#-home-assistant-integration)).

---

## 🎯 Overview

**OpenLux** is an ESP32-based firmware that implements a protocol-compatible (unofficial) network dongle bridge, enabling direct communication between your solar inverter and Home Assistant. It can replace the official dongle in a local-only setup, or run in an experimental coexistence setup when you still need the official dongle/cloud path.

**Why OpenLux?**
- 🆓 Free & Open Source - Local bridge firmware you can inspect and modify
- 🔒 Local Control - No cloud dependencies
- 🏡 Home Assistant Native - Seamless integration
- 🔧 Fully Customizable - Modify and extend as needed

**Supported Inverters:**
- Luxpower SNA-6000, SNA-12000
- Any inverter using the Luxpower RS485 protocol

---

## ✨ Features

- ✅ **Network Bridge (WiFi/Ethernet)** - Implements a protocol-compatible (unofficial) dongle over TCP port 8000
- ✅ **RS485 Communication** - Full Modbus RTU protocol support
- ✅ **Protocol Translation** - Seamless WiFi ↔ RS485 conversion
- ✅ **Read/Write Operations** - Full register access (0x03, 0x04, 0x06, 0x10)
- ✅ **Multi-client** - Up to 3 simultaneous connections
- ✅ **Minimal Web Dashboard** - Basic status + command runner on port 80 (with basic auth)
- ✅ **Runtime Diagnostics** - Web/Telnet commands for status, TCP clients, cache, pause/resume, WiFi checks, and runtime log levels
- ⚠️ **Dual Dongle / Coexistence Mode** - Experimental best-effort mode for installations that keep the official dongle on the same RS485 bus
- ✅ **Smart WiFi Roaming** - Automatically connects to the strongest AP and periodically scans for better signals (mesh-friendly)
- ✅ **MQTT Support** - Publishes telemetry (Status, Uptime, IP) available in Home Assistant (Auto-Discovery) and accepts remote commands (reboot, status)

---

## 🔌 Dual Dongle Operation

OpenLux can be wired alongside the original manufacturer's WiFi dongle by using a breakout board/splitter and tapping the RS485 signals (A/B/5V/GND).

This allows you to:
- Keep the official cloud monitoring and app functionality active.
- Use OpenLux for local Home Assistant integration at the same time.

Important limitations:
- This is a best-effort coexistence mode, not a guaranteed dual-master RS485 solution.
- OpenLux filters unrelated frames and correlates responses by function, start register, and register count.
- When bus contention or corrupted frames are detected, OpenLux can briefly back off and serve fresh cached read responses.
- Electrical quality still matters: termination, bias/failsafe, common GND, cable quality, polarity, and transceiver direction control can make or break this setup.

---

## 🚫 Not Included

- Official inverter firmware upgrades: OpenLux does not handle updating the inverter's official firmware. To update, temporarily reinstall the original vendor dongle, perform the firmware upgrade, then reconnect OpenLux.

---

## 🛠️ Hardware

Hardware documentation (BOM, pinout, RS485 wiring, Ethernet notes) is in [`docs/HARDWARE.md`](docs/HARDWARE.md), with detailed wiring diagrams.

---

## 🚀 Quick Start

### 1. Clone & Install

```bash
git clone https://github.com/f-garofalo/openlux.git
cd openlux
```

### (Optional) Isolate tools with a Python venv

```bash
#Requires Python 3.10+ on your system
python -m venv .venv           # create local venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install platformio         # installs PlatformIO CLI and dependencies
#When finished, exit the venv with:
deactivate
```

### 2. Configure

```bash
#Copy secrets template
cp src/secrets.h.example src/secrets.h

#Edit with your OTA password (WiFi creds can be set via portal)
nano src/secrets.h
```

**Also edit `src/config.h`** to customize:
- RS485 pins (default GPIO 17 TX, GPIO 16 RX, DE disabled/auto-direction)
- Network mode: `OPENLUX_USE_ETHERNET` (0=WiFi, 1=Ethernet)
- WiFi portal (SSID/PASS/TIMEOUT) and log level
- NTP servers and timezone
- Watchdog timings (WiFi watchdog, boot-fail reset threshold)

See [Configuration] section below for details.

### 3. Build & Upload

```bash
#First upload/recovery over USB
pio run -e openlux-serial -t upload

#Monitor logs
pio device monitor -b 115200
```

### 4. OTA Updates

After first upload, update wirelessly:

```bash
#Uses espota; default upload host is openlux
pio run -e openlux -t upload

#Or upload to a specific IP/hostname
pio run -e openlux -t upload --upload-port 192.168.1.58
```

---

## 🖥️ Web Dashboard (Port 80)

- Access: `http://openlux` (or your device IP) on port `80`.
- Auth: basic auth enabled by default with development credentials in `src/config.h`; change `WEB_DASH_USER`/`WEB_DASH_PASS` before exposing the device on a shared network.
- Pages/APIs: minimal HTML dashboard at `/` with live status view (`/api/status`) and a simple command runner (`/api/cmd`) that forwards to the same command engine used by Telnet.
- Purpose: quick troubleshooting (check status, inspect TCP clients/cache, adjust runtime log level, pause/resume the bridge) without needing Telnet/HA.

Example command API call:

```bash
curl -X POST 'http://openlux/api/cmd?cmd=status'
```

Common runtime commands:

| Command | Purpose |
| --- | --- |
| `status` | Full link/network/TCP/RS485/web/firmware status |
| `log_level` | Show current runtime log configuration |
| `log_level 0` / `log_level 2` | Set all runtime logs to DEBUG / WARN |
| `log_level <tag> <0-4>` | Set one module tag (`tcp`, `tcp_proto`, `rs485`, `bridge`, `net`, `web`, ...) |
| `log_level reset` | Restore firmware log defaults |
| `tcp_clients` / `tcp_clients drop` | Inspect or disconnect TCP clients |
| `pause` / `resume` / `pause_status` | Temporarily reject RS485 bridge requests for maintenance |
| `cache_status` / `cache_info` / `cache_clear` | Inspect or clear fallback cache |
| `wifi_scan`, `wifi_reconnect`, `wifi_roam` | WiFi diagnostics and recovery |

---

## 🏡 Home Assistant Integration

OpenLux works with the [LuxPower Modbus Integration](https://github.com/ant0nkr/luxpower-ha-integration).

**Quick Setup:**
1. Install via HACS: `https://github.com/ant0nkr/luxpower-ha-integration`
2. Add Integration → "LuxPower Inverter (Modbus)"
3. Configure: IP (`openlux` or the device IPv4 address), Port (`8000`), Serial Numbers

### MQTT Sensors (Optional)
If you enable MQTT in `config.h`, OpenLux will automatically create diagnostic sensors in Home Assistant via MQTT Auto-Discovery. These telemetry sensors include:
- Device Status (Online/Offline)
- Uptime
- WiFi Signal Strength (RSSI)
- IP Address
- Free Heap Memory
- Last Reboot Reason

The sensors will appear automatically in Home Assistant under the MQTT integration without any manual configuration.

---

## ⚙️ Configuration

### Network Settings

- WiFi: leave `WIFI_SSID`/`WIFI_PASSWORD` empty to trigger the captive portal at first boot (portal SSID/PASS in `config.h`). Set them in `src/secrets.h` if you prefer preconfigured WiFi.
- OTA password: set `OTA_PASSWORD` in `src/secrets.h`.
- Static IP (WiFi): define `USE_STATIC_IP`, `STATIC_IP`, `GATEWAY`, `SUBNET`, and `DNS1` in `src/secrets.h` or `src/config.local.h` (see `src/secrets.h.example`).
- Ethernet: set `OPENLUX_USE_ETHERNET` to `1` and adjust ETH PHY/pins in `config.h`.
- Local overrides: put site-specific overrides in `src/config.local.h`; it is ignored by git and included after `src/config.h`.

### Logging

- Firmware defaults are intentionally quiet: global and module log levels start at `WARN` (`2`) to avoid flooding the ESP32, rsyslog, or Home Assistant poll path.
- Production builds compile runtime logging in (`OPENLUX_ENABLE_LOGGING=1`), so you can temporarily increase verbosity without reflashing:

```bash
curl -X POST 'http://openlux/api/cmd?cmd=log_level%200'
curl -X POST 'http://openlux/api/cmd?cmd=log_level%20tcp%200'
curl -X POST 'http://openlux/api/cmd?cmd=log_level%20reset'
```

Log levels are `0=DEBUG`, `1=INFO`, `2=WARN`, `3=ERROR`, `4=NONE`.

### Hardware Pins

Default pins in `src/config.h` (change if needed):
```cpp
#define RS485_TX_PIN 17
#define RS485_RX_PIN 16
#define RS485_DE_PIN -1
#define STATUS_LED_PIN 25
```

Ethernet pins/PHY are also in `config.h` (only used when `OPENLUX_USE_ETHERNET=1`).

### Board Selection

OpenLux supports all ESP32 variants. Edit `platformio.ini`:
```ini
[env]
board = esp32dev              # Standard ESP32
#board = esp32-s3-devkitc-1   # ESP32-S3
#board = esp32-c3-devkitm-1   # ESP32-C3
```

---

## 🔧 Development

### Pre-commit Hooks (Recommended)

This project uses [pre-commit](https://pre-commit.com/) to enforce code quality and prevent committing sensitive files.

**Quick setup:**
```bash
pip install pre-commit
pre-commit install
```

The hooks will automatically:
- ✅ Prevent committing `secrets.h` and other sensitive files
- ✅ Format C++ code with clang-format
- ✅ Check for common issues (trailing whitespace, large files, etc.)

For complete documentation, see: https://pre-commit.com/

### Build Commands

```bash
#Build
pio run -e openlux

#Upload/recovery over USB
pio run -e openlux-serial -t upload

#Upload(OTA)
pio run -e openlux -t upload

#Upload(OTA) to a specific host/IP
pio run -e openlux -t upload --upload-port openlux

#Debug build
pio run -e openlux-debug -t upload
```

### Monitoring

```bash
#Serial monitor
pio device monitor -b 115200

#WiFi monitor
nc openlux 23
```

---

## 🧪 Testing Status & Compatibility

### Current Testing Coverage

⚠️ **Limited Field Testing**: This project is currently in **BETA** stage with limited real-world validation.

**Tested Configuration:**
- ✅ Inverter: Luxpower SNA-6000
- ✅ ESP32 Board: ESP32-DevKitC (standard ESP32)
- ✅ RS485 Module: MAX485-based transceiver
- ✅ Network: WiFi (2.4GHz)
- ✅ Integration: Home Assistant with LuxPower Modbus Integration
- ✅ Operations: Read registers (0x03, 0x04) - Tested in the author's setup with Home Assistant LXP polling
- ⚠️ Operations: Write registers (0x06, 0x10) - Basic testing only
- ⚠️ Dual dongle/coexistence mode - Active investigation; depends heavily on RS485 electrical quality
- ⚠️ Long read frames - Tested with 125-register polling, but corrupted long frames are still being investigated on some wiring/transceiver setups

**Community-reported Configurations:**
- ⚠️ Luxpower LXP-3600 ACS - ESP32-S3-DevKitC-1 clone (N16R8), HW-097 (MAX485) module, WiFi, LuxPower Modbus Integration ([#7](https://github.com/f-garofalo/openlux/issues/7)). Reads, OTA and write-multiple (0x10, [#9](https://github.com/f-garofalo/openlux/pull/9)) work, with these caveats:
  - Use the HDMI dongle port: the RJ45 "inverter interface" ports are not the monitoring RS485 bus.
  - The inverter rejects reads of more than 40 registers (exception 0x03): set the integration's **Register Block Size** to 40.
  - Some registers don't exist on this model and return exception 0x03, which OpenLux forwards to the client: holding 560-599, and reads starting at holding 680, holding 720 and input 170 (Load Power).
  - On this S3 clone the VIN/5V pin floats at about 2.2V when powered over USB: power the RS485 module from 3V3.

**Untested/Unknown:**
- ❓ Other inverter models (SNA-12000, EG4 18kPV, etc.)
- ❓ Different ESP32 variants (ESP32-C3; ESP32-S3 only community-reported, see above)
- ❓ Different RS485 modules (SP485, auto-direction modules)
- ❓ Ethernet connectivity (code present but untested)
- ❓ Extended runtime stability (>1 week continuous operation)
- ❓ Edge cases and error recovery scenarios
- ❓ High-frequency polling across many installations; current validation includes 17s LXP polling with 125-register blocks

### Help Needed! 🙏

**We need community testing to make this project stable!**

If you can test OpenLux on different hardware, please:
1. Open a [Hardware Compatibility Issue](https://github.com/f-garofalo/openlux/issues/new?template=hardware_compatibility.md)
2. Report your configuration (inverter model, ESP32 board, RS485 module)
3. Share your results (what works, what doesn't)
4. Help identify bugs and edge cases

**Your testing helps everyone!** The more diverse hardware configurations we validate, the more reliable the project becomes.

See [CONTRIBUTING.md](CONTRIBUTING.md) for testing guidelines.

---

## 🤝 Contributing

Contributions welcome! **Testing on different hardware is the #1 priority right now.**

Areas for contribution:
- 🧪 **Testing on different inverters** (MOST NEEDED!)
- 🧪 **Testing on different ESP32 boards**
- 🧪 **Testing with Ethernet**
- 🐛 Bug fixes
- 📝 Documentation improvements
- ✨ New features

---

## 📄 License

This project is licensed under **GPL-3.0**.

**What this means:**
- ✅ Use, modify, and distribute freely
- ✅ Commercial use allowed
- 📋 Must share source code when distributing
- 📋 Must keep same license

See [LICENSE](LICENSE) for full terms and [LEGAL.md](LEGAL.md) for complete legal information, disclaimers, and trademark acknowledgments.

---

## ⚠️ Disclaimer

**USE AT YOUR OWN RISK**

This firmware involves electrical equipment and solar inverters. Improper use may:
- Damage equipment
- Void warranties
- Cause electrical hazards

**Important for inverter safety:**
- Writing incorrect registers/values can disrupt inverter operation or damage batteries/components. Always verify register maps and values before issuing write commands.
- Verify RS485 wiring and polarity (A/B) and use shielded cable; incorrect wiring can lead to communication faults.
- Test changes incrementally and monitor inverter status after any write.
- No support or liability is provided; you are responsible for any impacts on your inverter/installation.

**Safety First:**
- ⚡ Follow electrical safety guidelines
- 📖 Consult inverter manual
- 🛡️ Test in safe environment
- ⚠️ No warranty provided

---

## 🚀 Future Development

OpenLux is actively evolving! Here are planned enhancements for future releases:

### Hardware Improvements

**🔴 Status LEDs**
- Basic green status LED is implemented with `STATUS_LED_PIN`.
- Current behavior:
  - blinking: firmware running, inverter link not established yet
  - solid: inverter RS485 link is up
- Multi-color status indication can be added in a later hardware revision.

**🔘 Physical Buttons**
- **Reset/Reboot button**: Quick device restart without power cycle
- **WiFi reset button**: Clear credentials and restart portal (long press)
- **Safe mode button**: Boot without network for troubleshooting
- Configurable GPIO pins for maximum flexibility

**📟 Custom PCB Design**
- Integrated all-in-one board design:
  - soldered ESP32-WROOM module
  - built-in RS485 transceiver with explicit DE/RE control
  - Status LEDs and control buttons
  - HDMI male plug to inverter and HDMI female receptacle for official dongle
  - transparent HDMI pass-through with protected OpenLux tap
  - UART programming header
  - dongle-style compact form factor
- Rev A KiCad scaffold lives in `pcb/`; it is not fabrication-ready until the
  HDMI male connector footprint is validated.
- Optional 3D-printed enclosure

### Software Features

**📊 Enhanced Web Dashboard**
- Real-time inverter data visualization
- Configuration management via web interface
- Network settings without editing files
- Firmware update via web upload

**📈 Data Logging**
- Local data storage (SD card or SPIFFS)
- Historical data graphs
- Export to CSV/JSON
- Optional MQTT publishing

**🔔 Alerts & Notifications**
- Configurable alerts for inverter errors
- Push notifications (Telegram, email)
- Watchdog notifications
- RS485 communication failure alerts

**🌐 Additional Protocols**
- Expanded MQTT telemetry/events for advanced integrations
- REST API for custom applications
- WebSocket for real-time updates

### Community Requests

Have a feature request? We'd love to hear it!
- Open a [Feature Request](https://github.com/f-garofalo/openlux/issues/new?template=feature_request.md)
- Join the [Discussions](https://github.com/f-garofalo/openlux/discussions)
- Check the [Project Roadmap](https://github.com/f-garofalo/openlux/projects) for planned features

**Want to contribute?** See [CONTRIBUTING.md](CONTRIBUTING.md) - hardware designs, PCB layouts, and code contributions are all welcome!

---

## 🙏 Acknowledgments

**Inspired by:**
- [LuxPower Protocol](https://github.com/celsworth/lxp-bridge) - Protocol reverse engineering
- [LuxPower HA Integration](https://github.com/ant0nkr/luxpower-ha-integration) - Home Assistant integration

**Built with:**
- [ESP32](https://www.espressif.com/en/products/socs/esp32) - Microcontroller
- [PlatformIO](https://platformio.org/) - Development platform
- [AsyncTCP](https://github.com/ESP32Async/AsyncTCP) - TCP library

---

<div align="center">

**Made with ❤️ for the solar community**

[Report Bug](https://github.com/f-garofalo/openlux/issues) · [Request Feature](https://github.com/f-garofalo/openlux/issues) · [Documentation](https://github.com/f-garofalo/openlux/wiki)

⭐ **Star this project if you find it useful!** ⭐

</div>
