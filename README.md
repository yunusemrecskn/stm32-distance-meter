<div align="center">

# 📏 STM32 Ultrasonic Distance Meter

**STM32F100 + HC-SR04 ultrasonic sensor + I2C LCD: microsecond timer-based distance measurement in C.**

![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white) ![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white) ![HAL](https://img.shields.io/badge/HAL-03234B?style=for-the-badge) ![Microprocessors](https://img.shields.io/badge/Microprocessors-8250df?style=for-the-badge) ![2025](https://img.shields.io/badge/2025-2ea44f?style=for-the-badge)

</div>

---

## 📖 Overview

Bare-metal-style STM32 project that measures distance with an HC-SR04 ultrasonic sensor and prints it on a 16×2 I2C LCD. TIM2 is used as a microsecond counter to time the echo pulse.

## ✨ Features

- Microsecond delay and pulse timing with TIM2
- Distance = pulse × 0.034 / 2 (cm)
- I2C LCD driver (`i2c-lcd.c`)
- CubeMX configuration in `MesafeProject.ioc`

## 🚀 Getting Started

```bash
# Open in STM32CubeIDE, let CubeMX regenerate the HAL drivers from MesafeProject.ioc, build and flash.
```

## 📁 Project Structure

```text
stm32-distance-meter/
├── Core/
│   ├── Inc/
│   ├── Src/
│   └── Startup/
├── .cproject
├── .mxproject
├── MesafeProject Debug.launch
├── MesafeProject.ioc
└── STM32F100RBTX_FLASH.ld
```

## 🎓 Context

Lab project — Microprocessors, Fatih Sultan Mehmet Vakıf University, May 2025.

---

<div align="center">

Made by **[Yunus Emre Coşkun](https://github.com/yunusemrecskn)** · Computer Engineering @ Fatih Sultan Mehmet Vakıf University

</div>
