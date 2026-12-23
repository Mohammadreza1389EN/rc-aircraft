# ✈️ RC Fixed-Wing Aircraft Project
### Embedded Systems | STM32 | LoRa Communication

![STM32](https://img.shields.io/badge/Platform-STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![LoRa](https://img.shields.io/badge/Communication-LoRa_433MHz-008080?style=for-the-badge)
![AES-128](https://img.shields.io/badge/Encryption-AES--128-6A5ACD?style=for-the-badge)
![Experimental](https://img.shields.io/badge/Status-Experimental-orange?style=for-the-badge)

> An experimental fixed-wing aircraft combining custom construction, embedded control, encrypted wireless communication, and telemetry.

---

## 📌 Overview

This project focuses on the design and construction of an experimental **radio-controlled fixed-wing aircraft**.

It combines a custom wooden airframe, an STM32-based electronic control system, LoRa wireless communication, AES-128 encryption, and bidirectional telemetry.

The main goal is to explore aircraft design, embedded software, wireless communication, and system integration.

![RC Fixed-Wing Aircraft](https://asadidev.ir/images/uploads/1796845079427-airplane.png)

## 🛩️ Aircraft Structure

The aircraft features a wooden wing made of **10 individual airfoil sections**, reinforced with balsa wood rods.

The wing uses a **polyhedral configuration**, with upward-angled outer sections.

**Structural characteristics:**
- Wooden airfoil sections
- Balsa wood reinforcement
- Polyhedral wing geometry
- Custom airframe construction

## 🧠 System Architecture

### 1. Wireless Communication — LoRa

The communication system uses two LoRa-02 modules operating at 433 MHz.

| Parameter | Specification |
|:---|:---|
| Modules | 2 × LoRa-02 |
| Operating Frequency | 433 MHz |
| Maximum Transmit Power | 20 dBm (100 mW) |
| Theoretical Range | Up to 6 km under ideal conditions |
| Interface | SPI |

### 2. Data Encryption — AES-128

Control packets are encrypted using **AES-128** before wireless transmission. The receiving system uses the corresponding key to decrypt incoming packets.

### 3. Ground Transmitter

The ground controller uses two joysticks to capture pilot inputs.

The STM32 microcontroller handles input reading, filtering, packet encryption, and communication with the LoRa module through SPI.

**Control Inputs:**

`Throttle` · `Roll` · `Pitch` · `Yaw`

### 4. Onboard Receiver

The onboard STM32 system receives wireless packets through the LoRa module.

Its responsibilities include:
- Receiving wireless data
- Decrypting control packets
- Processing received commands
- Interfacing with the aircraft's servo and control systems

### 5. Bidirectional Telemetry

The aircraft sends telemetry information back to the ground controller.

| Parameter | Description |
|:---|:---|
| RSSI | Received Signal Strength Indicator |
| SNR | Signal-to-Noise Ratio |
| Battery Voltage | Aircraft battery status |
| Packet Counter | Communication packet tracking |

Telemetry information is displayed on a **128×64 OLED screen** integrated into the ground controller.

## ⚖️ Center of Gravity & Current Challenges

Aircraft balance has been one of the main challenges during development.

Due to the long tail and center-of-gravity imbalance, approximately **400g of nose ballast** was required. The battery was also moved forward to improve balance.

During the first takeoff attempt, motor misalignment caused the aircraft to deviate from its intended straight path, preventing a successful takeoff.

This highlighted the importance of mechanical alignment, weight distribution, and system integration.

## 🧪 Development Status

![Under Development](https://img.shields.io/badge/Development-Under_Development-orange?style=flat-square)

The project has progressed through airframe construction, electronic integration, and initial testing.

The first takeoff attempt was unsuccessful. Further refinement and testing are still required before successful flight can be established.

## 🔧 Future Improvements

Planned development areas include:

- Exploring a dual-motor configuration
- Improving yaw control
- Refining center-of-gravity distribution
- Improving propulsion-system integration
- Further evaluating communication and telemetry
- Continuing aircraft development and testing

## 🛠️ Technologies & Tools

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![LoRa](https://img.shields.io/badge/LoRa-433MHz-008080?style=for-the-badge)
![AES-128](https://img.shields.io/badge/AES--128-Encryption-6A5ACD?style=for-the-badge)
![SPI](https://img.shields.io/badge/SPI-Communication-555555?style=for-the-badge)
![OLED](https://img.shields.io/badge/OLED-128x64-444444?style=for-the-badge)

## 📂 Repository Structure

```text
RC-Aircraft/
├── Source-Code/
├── Test-Code/
├── Aircraft-Blueprints/
└── Images/
```

## 🌐 More Information

For more details, project updates, and other engineering projects:

[**Visit the RC Aircraft Project Page**](https://asadidev.ir/pages/rc-aircraft.html)

---

*Designed, built, and developed by Mohammadreza Asadi.*
