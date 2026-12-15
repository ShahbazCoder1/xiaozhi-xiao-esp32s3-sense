# Xiaozhi AI on Seeed Studio XIAO ESP32S3 Sense

Custom build of **[Xiaozhi ESP32 v2.6.0](https://github.com/78/xiaozhi-esp32/releases/tag/v2.6.0)** tailored for the **Seeed Studio XIAO ESP32S3 Sense** using its **built-in PDM microphone** (camera removed), a **0.96" SSD1306 OLED display**, and a **MAX98357A I2S amplifier + speaker** — with multi-wake-word support including **"Hi Pikachu"**.

## Quick Links

- **Web Flasher (No setup required):** [flasher.roboatticlab.com](https://flasher.roboatticlab.com/)
- **YouTube Tutorial:** [Watch the full build video](https://youtu.be/yYb0MsMMZvs)
- **Upstream Firmware:** [78/xiaozhi-esp32 v2.6.0](https://github.com/78/xiaozhi-esp32/releases/tag/v2.6.0)

---

## Circuit Diagram

![Circuit Diagram](docs/circuit-diagram.png)

---

## Hardware & Components

| Component | Notes |
| --- | --- |
| **Seeed Studio XIAO ESP32S3 Sense** | 8 MB Flash, 8 MB Octal PSRAM. Remove the camera module and keep the Sense expansion board attached for the built-in PDM microphone. |
| **0.96" OLED Display (I2C)** | SSD1306 128×64 (`0x3C`) |
| **MAX98357A I2S Amplifier + Speaker** | 3W Class-D mono I2S amplifier |

---

## Pin Configuration

### 0.96" OLED Display (I2C)
| OLED Pin | XIAO ESP32S3 Pin | GPIO |
| --- | --- | --- |
| `SDA` | `D4` | `GPIO5` |
| `SCL` | `D5` | `GPIO6` |
| `VCC` | `3V3` / `5V` | — |
| `GND` | `GND` | — |

### MAX98357A I2S Amplifier
| MAX98357A Pin | XIAO ESP32S3 Pin | GPIO |
| --- | --- | --- |
| `BCLK` | `D8` | `GPIO7` |
| `LRC` / `LRCK` | `D3` | `GPIO4` |
| `DIN` | `D1` | `GPIO2` |
| `VIN` | `5V` | — |
| `GND` | `GND` | — |

### Built-in PDM Microphone (XIAO ESP32S3 Sense)
No external INMP441 microphone is needed. The firmware uses `NoAudioCodecSimplexPdm` directly with the Sense expansion board's onboard PDM mic:

| PDM Mic Signal | GPIO |
| --- | --- |
| `CLK` (`SCK`) | `GPIO42` |
| `DATA` (`DIN`) | `GPIO41` |

### Onboard Controls
| Feature | GPIO |
| --- | --- |
| `BOOT` (`B`) Button | `GPIO0` |
| Built-in User LED | `GPIO21` (active low) |

---

## Wake Words

This firmware runs **ESP-SR MultiNet (`mn7_en`)** with multiple wake words enabled simultaneously (threshold `0.10`), so any of the following phrases will wake the assistant:

- **Hi Pikachu** *(phonemes: `hi PmKcpo`)*
- **Hey Pikachu** *(phonemes: `hd PmKcpo`)*
- **Hi ESP** *(phonemes: `hi m fS Pm`)*
- **Alexa**
- **Jarvis**
- **Hi Jason**
- **Computer**

You can also press the onboard **BOOT (`B`)** button (`GPIO0`) to toggle chat state manually.

---

## Flashing Options

### Option 1: Web Flasher (Recommended)
1. Plug your **Seeed Studio XIAO ESP32S3 Sense** into your computer with a USB-C data cable.
2. Open **[flasher.roboatticlab.com](https://flasher.roboatticlab.com/)** in Chrome or Edge.
3. Click **Connect**, select your board's serial port, and flash directly from your browser.

### Option 2: Build & Flash from Source (ESP-IDF)

#### Prerequisites
- **ESP-IDF v6.0.1 or later** (`release/v6.1` recommended; ESP-IDF 5.x is not supported by Xiaozhi v2.6.0).
- Python 3.11+, Git, CMake, and Ninja.
- *Tip (Windows):* Avoid spaces in your project folder path. If your path contains spaces, `espressif__esp_audio_codec` and `espressif__esp_image_effects` require replacing unquoted `target_link_libraries(... "-L ${...}")` with `target_link_directories(...)` in their `CMakeLists.txt`.

#### Build Commands (PowerShell)
```powershell
$env:IDF_TOOLS_PATH="C:\Espressif"
C:\Espressif\frameworks\esp-idf-v6.1\export.ps1

idf.py -D SDKCONFIG_DEFAULTS="sdkconfig.defaults;sdkconfig.defaults.esp32s3;main/boards/seeed/xiao-esp32s3-sense/sdkconfig.defaults" set-target esp32s3
idf.py build
```

#### Flash & Monitor Commands
Replace `COM6` with your board's serial port from Device Manager:
```powershell
idf.py -p COM6 flash monitor
```

Or flash pre-built binaries directly with `esptool`:
```powershell
esptool --chip esp32s3 -p COM6 -b 460800 --before default-reset --after hard-reset write-flash --flash-mode dio --flash-size 8MB --flash-freq 80m 0x0 build\bootloader\bootloader.bin 0x8000 build\partition_table\partition-table.bin 0xd000 build\ota_data_initial.bin 0x10000 build\xiaozhi.bin 0x400000 build\generated_assets.bin
```

---

## First-Time Setup

1. After flashing, the OLED powers on and the board creates a Wi-Fi configuration hotspot (`Xiaozhi-XXXX`).
2. Connect to it from your phone or laptop and enter your Wi-Fi credentials.
3. Say **"Hi Pikachu"** (or any of the supported wake words) to start chatting!

---

## What Changed From Upstream Xiaozhi v2.6.0

- **New board profile:** [`main/boards/seeed/xiao-esp32s3-sense/`](main/boards/seeed/xiao-esp32s3-sense/)
  - `config.h` — OLED (`GPIO5`/`GPIO6`), MAX98357A (`GPIO7`/`GPIO4`/`GPIO2`), PDM mic (`GPIO42`/`GPIO41`), LED (`GPIO21`), Boot button (`GPIO0`)
  - `xiao_esp32s3_sense.cc` — `NoAudioCodecSimplexPdm` + SSD1306 128×64 OLED + `GpioLed` (camera disabled)
  - `sdkconfig.defaults` — 8 MB flash, Octal PSRAM, USB Serial/JTAG console, MultiNet `mn7_en` custom wake word
  - `config.json` — build matrix definition
- **Custom 8 MB partition table:** [`partitions/v2/8m_custom_wakeword.csv`](partitions/v2/8m_custom_wakeword.csv) (allocates 4 MB to `assets` to fit the `mn7_en` MultiNet model alongside the 3.94 MB `factory` app partition)
- **Board registration:** [`main/Kconfig.projbuild`](main/Kconfig.projbuild) and [`main/CMakeLists.txt`](main/CMakeLists.txt)
- **Multi-wake-word + explicit phoneme support:** [`main/audio/wake_words/custom_wake_word.h`](main/audio/wake_words/custom_wake_word.h) and [`main/audio/wake_words/custom_wake_word.cc`](main/audio/wake_words/custom_wake_word.cc)

---

## Repository Structure

```text
├── docs/
│   ├── circuit-diagram.png      # Wiring diagram for this build
│   └── README_upstream.md       # Original upstream Xiaozhi README
├── main/
│   ├── audio/wake_words/        # Custom MultiNet multi-wake-word support
│   ├── boards/seeed/
│   │   └── xiao-esp32s3-sense/  # Board config, pinout, and sdkconfig defaults
│   ├── CMakeLists.txt
│   └── Kconfig.projbuild
├── partitions/v2/
│   └── 8m_custom_wakeword.csv   # 8 MB flash layout (4 MB assets for mn7_en)
├── scripts/
├── CMakeLists.txt
├── sdkconfig.defaults
├── sdkconfig.defaults.esp32s3
└── LICENSE
```

> **Note:** Build artifacts (`build/`, `managed_components/`, `sdkconfig`, `*.bin`) are intentionally excluded via `.gitignore` per standard ESP-IDF practice. Pre-built binaries are available via the [Web Flasher](https://flasher.roboatticlab.com/) (and can optionally be attached to GitHub Releases).

---

## Credits & License

- Built on **[Xiaozhi ESP32](https://github.com/78/xiaozhi-esp32)** (v2.6.0).
- See [LICENSE](LICENSE) for licensing details.
