# ESP32-S3 DualStepper Motor Controller

An ESP32-S3-based dual-channel stepper motor controller designed for positioning systems, robotic mechanisms and benchtop automation. The board independently controls two bipolar stepper motors using dedicated TMC2209 drivers and supports wired USB and wireless Wi-Fi / Bluetooth LE applications.

The schematic and two-layer PCB were developed in KiCad. This repository presents the hardware design as an embedded electronics and PCB design reference project.

![ESP32-S3 DualStepper — 3D perspective](images/pcb_render.png)

## Key Features

- ESP32-S3-WROOM-1-N16R8 microcontroller module with 16 MB flash and 8 MB PSRAM.
- Two independent TMC2209-LA-T stepper motor driver channels.
- Individual STEP, DIR, active-low enable, UART configuration and DIAG feedback signals for each motor.
- Configurable microstepping, StealthChop2, SpreadCycle and StallGuard4.
- Approximately 1 A RMS nominal phase current at full-scale settings, adjustable via UART; continuous current capability requires validation.
- Separate 12 V DC motor supply and 5 V USB-C logic supply with a common ground.
- TPS62162 synchronous buck regulator for the 3.3 V logic rail.
- Native USB 2.0 full-speed interface for programming, serial communication and JTAG debugging.
- Integrated 2.4 GHz Wi-Fi and Bluetooth 5 LE connectivity.
- Four user push-buttons, four red user LEDs, dedicated RESET and BOOT buttons.
- Motor supply protection, USB data-line ESD protection and dedicated test pads.
- Compact two-layer PCB with four M3 mounting holes.

## Hardware Architecture

```mermaid
flowchart LR
    USB[USB-C / 5 V] --> BUCK[TPS62162 / 3.3 V]
    BUCK --> MCU[ESP32-S3-WROOM-1-N16R8]
    USB <-->|Native USB| MCU
    VIN[12 V DC motor supply] --> PROT[Fuse / diode / TVS protection]
    PROT --> D1[TMC2209 / Channel 1]
    PROT --> D2[TMC2209 / Channel 2]
    MCU <-->|STEP / DIR / EN / UART / DIAG| D1
    MCU <-->|STEP / DIR / EN / UART / DIAG| D2
    D1 --> M1[Stepper motor 1]
    D2 --> M2[Stepper motor 2]
    BTN[User buttons] --> MCU
    MCU --> LED[User LEDs]
```

*Functional block diagram. Both power supplies share a common ground; individual signal directions and driver logic supply connections are simplified for clarity.*

## Technical Specifications

| Parameter | Specification |
| --- | --- |
| Microcontroller | ESP32-S3-WROOM-1-N16R8 |
| CPU | Dual-core 32-bit Xtensa LX7, up to 240 MHz |
| Flash memory | 16 MB Quad SPI flash |
| PSRAM | 8 MB Octal SPI PSRAM |
| Wireless connectivity | 2.4 GHz Wi-Fi 802.11b/g/n and Bluetooth 5 LE |
| Antenna | Integrated module PCB antenna |
| Motor channels | 2 independent two-phase bipolar stepper outputs |
| Motor drivers | 2 × TMC2209-LA-T |
| Driver control | STEP, DIR, active-low enable, UART and DIAG |
| Microstepping | Full-step to 1/256-step resolution via UART; MicroPlyer interpolation to 256 microsteps |
| Driver modes and features | StealthChop2, SpreadCycle, StallGuard4 |
| Nominal motor phase current | Approx. 1.0 A RMS per phase at full scale, UART-adjustable; see operating notes |
| Motor power input | 12 V DC nominal, separate supply |
| Logic power input | 5 V via USB-C |
| Logic voltage | 3.3 V |
| DC/DC converter | TPS62162 synchronous buck, 1 A IC rating |
| USB interface | Native USB 2.0 full-speed |
| User interface | 4 active-low buttons and 4 active-high red LEDs |
| System buttons | RESET (SW5), BOOT (SW6) |
| Motor input protection | 3 A fuse, SS54 series diode, SMBJ15A TVS |
| USB ESD protection | USBLC6-2SC6 on USB data lines |
| Test access | 5 V, 3.3 V, GND, BOOT, motor UART/DIAG and LED signals |
| PCB dimensions | 59.25 × 81.00 mm (board outline) |
| PCB construction | 2-layer FR-4, 1.6 mm nominal thickness |
| Copper thickness | 35 µm per side (nominal 1 oz) |
| Mounting | 4 × Ø3.2 mm holes for M3 hardware; 50 × 71 mm hole-centre spacing |
| EDA software | KiCad |

## PCB Design

### 3D Top View

![PCB top view](images/pcb_3d_top.png)

### 3D Bottom View

![PCB bottom view](images/pcb_3d_bottom.png)

### PCB Layout

![PCB routing and component placement](images/pcb_layout.png)

### PCB Placement

![PCB component placement](images/pcb_place.png)


### JLCPCB order

![JLCPCB order details](images/jlcpcb.png)

### PCB Stackup

| Layer | Material / nominal thickness |
| --- | --- |
| Top copper | 35 µm |
| Core | FR-4 |
| Bottom copper | 35 µm |
| Overall PCB thickness | 1.6 mm |

Board outline: **59.25 × 81.00 mm**, excluding connector and component overhang.

## Schematic

- [Schematic PDF](documentation/schematic.pdf)
- [Editable KiCad schematic](hardware/ESP32_S3_DualStepper.kicad_sch)

## Connectors and Pinout

| Connector | Function | Pin assignment |
| --- | --- | --- |
| J1 | USB-C — logic power, programming, serial communication and JTAG | 5 V USB supply and native USB interface |
| J2 | Motor power — 2-pin, 5.0 mm pitch terminal | 1: +12 V, 2: GND |
| J3 | Motor 1 (U6) — 4-pin, 3.81 mm pitch terminal | 1: A2, 2: A1, 3: B1, 4: B2 |
| J4 | Motor 2 (U5) — 4-pin, 3.81 mm pitch terminal | 1: A2, 2: A1, 3: B1, 4: B2 |

For both motor connectors, pins 1–2 connect to one motor winding and pins 3–4 to the other winding.

## Operating Notes

- **Motor phase current:** The approximately 1.0 A RMS nominal value is a design estimate based on 0.100 Ω current-sense shunts, 15 kΩ / 10 kΩ VREF dividers, `IRUN = 31`, `vsense = 0` and `i_scale_analog = 1` (TMC2209 datasheet, sections 9 and 20.2). Keep analog current scaling enabled. Continuous current capability depends on cooling, ambient temperature and loading, and requires hardware validation.
- **Power supplies:** USB powers the logic circuitry; the external 12 V DC supply powers the motors. Both supplies are required for motor operation and share a common ground. USB Power Delivery and CC current detection are not implemented. Use an adequately rated 5 V USB source.
- **Driver startup:** Enable pull-ups keep the motor drivers disabled while the MCU pins are unconfigured. Configure both drivers before enabling motion.
- **Motor wiring:** Disconnect power before connecting or disconnecting motors. Check regenerative voltage under the intended braking conditions.
- **Firmware:** Motion profiles, communication protocols and user button/LED functions are firmware-defined. This README describes the hardware design; it does not claim that firmware is included or that motion-control functionality has been validated.

## KiCad Project Files

The editable hardware design is provided in the `hardware/` directory.

| File | Description |
| --- | --- |
| [ESP32_S3_DualStepper.kicad_pro](hardware/ESP32_S3_DualStepper.kicad_pro) | KiCad project and design settings |
| [ESP32_S3_DualStepper.kicad_sch](hardware/ESP32_S3_DualStepper.kicad_sch) | Electrical schematic |
| [ESP32_S3_DualStepper.kicad_pcb](hardware/ESP32_S3_DualStepper.kicad_pcb) | PCB layout |

## Manufacturing Files

- [Bill of Materials (BOM)](manufacturing/BOM-ESP32_S3_DualStepper.csv)
- [Gerber files](manufacturing/GERBER-ESP32_S3_DualStepper.zip)
- [Component Placement List (CPL)](manufacturing/CPL-ESP32_S3_DualStepper.csv)

## Download and Open the Project

1. Select **Code → Download ZIP** on the GitHub repository page.
2. Extract the complete archive to a local directory.
3. Open `hardware/ESP32_S3_DualStepper.kicad_pro` in KiCad.
4. Open the Schematic Editor or PCB Editor to inspect the design.

## Component Documentation

- [Espressif — ESP32-S3-WROOM-1 / WROOM-1U datasheet](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)
- [Analog Devices / Trinamic — TMC2209 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/TMC2209_datasheet_rev1.09.pdf)
- [Texas Instruments — TPS62162 product documentation](https://www.ti.com/product/TPS62162)

## Project Status

Hardware design reference project. The specifications above are design-based and are derived from the hardware summary dated 27 November 2026. Prototype testing, thermal performance, continuous motor current capability and firmware functionality are not confirmed by the available documentation.

## Author

Hardware and PCB Design Engineer

Design disciplines demonstrated: embedded hardware design, stepper motor control, power supply design, circuit protection, USB interfacing and PCB layout engineering in KiCad.
