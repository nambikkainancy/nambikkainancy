## Nambikkai Nancy A

**Embedded Software Engineer — Bengaluru, India**

I build C and C++ software for embedded Linux. Most of my work has been on the
Bluetooth stack: a production GATT server on BlueZ over D-Bus, SMP pairing and
bonding, and debugging connection faults at the HCI layer with `btmon`. Alongside
that, ALSA audio playback, MQTT and AWS IoT connectivity, and A/B OTA update flows —
cross-compiled for aarch64 with Yocto and running as systemd services.

Before Linux I wrote MCU firmware in C on STM32 and ESP32: sensor interfacing over
I2C, UART and SPI, interrupt-driven acquisition, and field-deployed IoT telemetry.

---

### Projects

| | |
|---|---|
| **[ble-gatt-server](https://github.com/nambikkainancy/ble-gatt-server)** | GATT server in C on BlueZ over D-Bus — services, characteristics, CCCD notifications, `GattManager1` and `LEAdvertisingManager1` registration. Includes an HCI trace and a from-zero BLE guide. |
| **[linux-char-driver](https://github.com/nambikkainancy/linux-char-driver)** | Linux character device driver — `file_operations`, dynamic major allocation, ring buffer, blocking read on a wait queue, `ioctl` and `poll`. Built and tested against kernel 6.8. |
| **[alsa-audio-player](https://github.com/nambikkainancy/alsa-audio-player)** | ALSA playback engine in C — WAV RIFF parsing, PCM hardware-parameter negotiation, and underrun (`-EPIPE`) recovery. |
| **[embedded-dsa](https://github.com/nambikkainancy/embedded-dsa)** | Linked lists, stacks, queues and BSTs in C, with a test suite. |
| **[bit-manipulation-interview](https://github.com/nambikkainancy/bit-manipulation-interview)** | Bit manipulation techniques used in embedded C. |

Each project has a guide in `docs/` explaining the concepts, not just the code.

---

### What I work with

**Languages** — C, C++, Python

**Bluetooth / BLE** — BlueZ via D-Bus and GLib/GIO · GATT services, characteristics
and descriptors · GAP advertising · SMP pairing, bonding and LE Secure Connections ·
L2CAP and ATT · HCI debugging with `btmon`, `hcitool`, `bluetoothctl`

**Embedded Linux** — Yocto / Poky SDK · aarch64 cross-compilation · CMake · systemd ·
POSIX message queues · pthreads · D-Bus IPC · ALSA · SQLite3 · GDB · character drivers

**Connectivity** — MQTT and AWS IoT · A/B OTA with image validation · NFC (ISO 14443) ·
I2C, UART, SPI, CAN · 4G LTE / GPRS

**MCU** — STM32 (HAL, CubeMX, Keil) · ESP32 · GPIO, ADC, timers, ISRs · SPIFFS ·
low-power design

---

### Contact

📫 nambikkainancy@gmail.com · 💼 [LinkedIn](https://linkedin.com/in/nambikkai)

Open to embedded software roles in Bangalore.
