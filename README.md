## Author
**Khoa Thanh Vo**
## Bare-Metal Environment used
**https://github.com/dougsummerville/Bare-Metal-Raspberry-Pi-Pico-2**

## DEMO
**https://drive.google.com/file/d/1sEv8G_fBymWMPI2n0z_C6iVfGqjhdUtn/view?usp=sharing**

## Overview
This project implements a **radar-like object detection system** using an ultrasonic sensor mounted on a servo motor. The system scans its surroundings and detects objects within a predefined range, providing real-time visual feedback via an LED.

Two operating modes are supported:
- **Automatic Mode** – the servo continuously sweeps back and forth
- **Manual Mode** – the servo position is controlled by a rotary encoder

A hardware switch is used to toggle between modes.

---

## Features
- Ultrasonic distance measurement with real-time updates
- Servo-based scanning (0°–180°)
- Manual control via rotary encoder
- Automatic sweeping mode
- LED indicator for object detection
- Interrupt-driven switch input
- Systick-based deterministic timing
- Modular driver architecture

---

## System Architecture

### High-Level Components
- **MCU**: RP2350 (ARM Cortex-M33)
- **Ultrasonic Sensor**: HC-SR04-style
- **Servo Motor**: Standard hobby servo
- **Rotary Encoder**: Quadrature (A/B)
- **Mode Switch**: GPIO interrupt-based
- **LED**: On-board status indicator (GPIO 25)

---

## Operating Modes

### Automatic Mode
- Servo sweeps continuously between 0° and 180°
- Direction reverses at angle limits
- Sweep speed controlled via `STEP_SIZE_AUTO`
- User input ignored

### Manual Mode
- Servo position controlled by rotary encoder
- Clockwise / counter-clockwise rotation adjusts angle
- Step size controlled via `STEP_SIZE_ROTATE`
- Automatic motion disabled

---

## Object Detection Logic
1. Ultrasonic trigger pulse sent every ~60 ms
2. Echo pulse width measured using systick timing
3. Distance calculated using:

```
Distance (cm) = (echo_time × 10) / 58
```

4. If distance is within threshold:
   - LED turns ON
5. Otherwise:
   - LED turns OFF

---

## Timing Strategy
- **Systick Frequency**: 100 kHz (10 µs per tick)
- Used for:
  - Ultrasonic trigger FSM
  - Echo measurement FSM
  - Servo automation timing
- Servo automation is intentionally slowed using a counter to prevent excessive speed.

---

## Software Structure

### Application Layer
- Main control loop
- Mode selection
- Servo coordination
- Distance evaluation
- LED control
- Watchdog feeding

### Driver Layer
- `systick` – global timing backbone
- `servo` – PWM generation and automation FSM
- `ultrasonic_sensor` – trigger and echo FSMs
- `rotary_encoder` – Gray-code quadrature FSM
- `switch_irq` – interrupt-based mode selection
- `gpio_irq` – shared GPIO interrupt handler
- `led` – LED control abstraction
- `watchdog` – system safety

---

## File Structure
```
.
├── drivers/
│   ├── servo.c / servo.h
│   ├── ultrasonic_sensor.c / ultrasonic_sensor.h
│   ├── rotary_encoder.c / rotary_encoder.h
│   ├── systick.c / systick.h
│   ├── gpio_irq.c / gpio_irq.h
│   ├── switch_irq.c / switch_irq.h
│   ├── led.c / led.h
│   └── watchdog.c
├── baremetal/
│   ├── _crt0.c
│   ├── _flash_init.c
│   ├── _newlib_stubs.c
│   └── _flash.ld
├── src/
│   └── test_final_project.c
└── README.md
```

---

## Build & Flash

### Toolchain
- `arm-none-eabi-gcc`
- Bare-metal build (no OS)
- UF2 flashing format

### Build Output
- `test_final_project.elf`
- `test_final_project.uf2`

### Flashing
Copy the generated `.uf2` file to the RP2350 bootloader mass-storage device.

---

## Configuration Parameters
```c
#define STEP_SIZE_ROTATE 50   // Manual mode step size
#define STEP_SIZE_AUTO   5    // Automatic mode step size
```

Detection threshold (cm):
```c
detecting(20); // up to 100cm
```

---

## Known Limitations
- Distance resolution limited to 10 µs systick timing
- No filtering on ultrasonic measurements
- Servo speed depends on systick scaling
- Single-axis scanning only

---

## Future Improvements
- Add distance filtering (moving average or median)
- Display distance and angle over UART
- Map detected objects to a 2D polar plot
- Improve timing resolution using hardware timers
- Add multiple detection thresholds

---
