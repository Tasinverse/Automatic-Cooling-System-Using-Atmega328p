# Automatic Cooling System Using ATmega328P Microcontroller

![Microcontroller](https://img.shields.io/badge/Microcontroller-ATmega328P-00979D?style=flat-square&logo=arduino&logoColor=white)
![Sensor](https://img.shields.io/badge/Sensor-LM35-blue?style=flat-square)
![Control](https://img.shields.io/badge/Control-PWM-orange?style=flat-square)
![IDE](https://img.shields.io/badge/IDE-Arduino_IDE-00878F?style=flat-square&logo=arduino&logoColor=white)

A temperature-controlled cooling system built around the **ATmega328P microcontroller** and **LM35 temperature sensor**. The system continuously monitors ambient temperature, converts the reading to digital form via the microcontroller's ADC, displays real-time data on an LCD, and regulates a 12 V DC cooling fan using Pulse Width Modulation (PWM).

Developed as part of the **ETE 320** course project in the Department of Electronics and Telecommunication Engineering (ETE), Chittagong University of Engineering and Technology (CUET).

---

## Key Features

- **Real-Time Temperature Sensing:** Measures ambient temperature using an analog LM35 sensor read by the ATmega328P ADC.
- **Automated Fan Control:** Eliminates manual regulator adjustments by turning the fan on/off and modulating speed dynamically via PWM in response to temperature changes.
- **Live LCD Monitoring:** Displays measured temperature (and fan status/percentage on the prototype setup) on a character LCD screen.
- **Inductive Load Protection:** Uses a 2N2222 NPN transistor driver and a 1N4007 flyback diode to safely switch and protect the circuit from the 12 V DC fan.
- **Energy-Efficient Operation:** Runs the fan only as needed, reducing unnecessary power draw and supporting longer hardware lifespan in environments with day–night temperature swings.

---

## How It Works

1. **Initialization:** Sets up program variables, I/O pins, and the LCD module.
2. **Sensing & Conversion:** Samples the LM35 analog output voltage via the ATmega328P ADC and converts it to temperature values (°C and °F).
3. **Display Update:** Prints the temperature readings and fan status on the LCD.
4. **Control Decision:** Compares the measured temperature against the predefined threshold (`30 °C` in the report specification) to control fan activation and PWM-driven speed.

### System Flowchart

```mermaid
flowchart TD
    A(["Start"]) --> B["Initialize variables and LCD"]
    B --> C[/"Display temperature label on LCD"/]
    C --> D["Read analog voltage from LM35"]
    D --> E["Convert voltage to °C and °F"]
    E --> F[/"Display temperature in °C and °F on LCD"/]
    F --> G{"Temp >= Set Point (30 °C)?"}
    G -- Yes --> H["Fan ON"]
    G -- No --> I["Fan OFF"]
    H --> D
    I --> D
```

### Threshold Decision Logic

| Measured Temperature | Fan State |
| :--- | :--- |
| `30 °C` and above | **ON** |
| Below `30 °C` | **OFF** |

---

## Hardware & Software Components

### Hardware

| Component | Role / Notes |
| :--- | :--- |
| ATmega328P Microcontroller | Main controller for ADC sampling, logic, and PWM output *(mounted on an Arduino Uno board in the schematic and prototype)* |
| LM35 Temperature Sensor | Linear analog ambient temperature sensor |
| 12 V DC Fan / Motor | Active cooling actuator |
| 16×2 Character LCD Display | Live display for temperature and fan status |
| 1N4007 Diode | Flyback diode protecting against inductive voltage spikes |
| 2N2222 NPN Transistor | Low-side driver for the 12 V fan *(shown in circuit schematic)* |
| 1 kΩ Resistors | Base current limiting and LED current limiting |
| Indicator LED | Visual status indicator *(shown in circuit schematic)* |
| Potentiometer | Listed in project BOM (typically used for LCD contrast adjustment) |
| Capacitors (22 pF / 10 µF) | 22 pF listed in project BOM; 10 µF shown in circuit schematic |
| Breadboard & Jumper Wires | Circuit prototyping and interconnections |
| 12 V DC Power Supply | Power source for the DC fan |

### Software

- **OS:** Windows 11
- **IDE:** Arduino IDE

---

## Circuit Diagram & Hardware Setup

> Save your exported images from the project report into a `docs/` folder to render them below.

| Circuit Diagram | Hardware Prototype |
| :---: | :---: |
| ![Circuit Diagram](docs/circuit-diagram.png) | ![Hardware Setup](docs/hardware-setup.jpg) |
| *Schematic integrating the Arduino Uno (ATmega328P), LM35, 16×2 LCD, 2N2222 driver, 1N4007 flyback diode, LED, and 12 V DC fan.* | *Physical breadboard prototype showing live LCD output (`TEMP: 23C`, `FANS: 26%`).* |

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Tasin-6368/automatic-cooling-system-atmega328p.git](https://github.com/Tasin-6368/automatic-cooling-system-atmega328p.git)
   cd automatic-cooling-system-atmega328p
   ```
2. **Assemble the circuit:** Wire the LM35 sensor, LCD display, 2N2222 transistor stage, 1N4007 flyback diode, LED, and 12 V DC fan according to `docs/circuit-diagram.png`.
   - Confirm your pin assignments in the Arduino sketch match your physical wiring before powering the 12 V rail.
3. **Upload the firmware:**
   - Open your `.ino` sketch in **Arduino IDE**.
   - Select **Board:** `Arduino Uno` (ATmega328P) and the active COM port.
   - Click **Upload**.
4. **Verify operation:** Observe the LCD readout and verify fan response around the configured temperature threshold.

---

## Recommended Repository Structure

```text
.
├── docs/
│   ├── circuit-diagram.png
│   ├── hardware-setup.jpg
│   └── ETE_320_Project_Report.pdf
├── src/
│   └── automatic_cooling_system.ino
└── README.md
```

---

## Future Improvements

- Add hysteresis around the threshold temperature to prevent rapid fan cycling near `30 °C`.
- Implement a documented multi-step or continuous PWM duty-cycle curve mapping temperature directly to fan RPM.
- Transition from the breadboard/Arduino Uno prototype to a custom standalone ATmega328P PCB.

---

## References

1. V. Bhatia and G. Bhatia, "Room temperature based fan speed control system using pulse width modulation technique," *International Journal of Computer Applications*, vol. 81, no. 5, 2013.
2. B. K. Pal, S. Ghosh, S. Paul, and A. Dhibar, *Temperature based fan speed controller*, PhD thesis, West Bengal University of Technology, 2017.
3. M. Saad, H. Abdoalgader, and M. Mohamed, "Automatic fan speed control system using microcontroller," in *6th International Conference on Electrical, Electronics & Engineering (ICEECE'2014)*, pp. 86–89, 2014.
4. J. Kim, M. M. Sabry, D. Atienza, K. Vaidyanathan, and K. Gross, "Global fan speed control considering non-ideal temperature measurements in enterprise servers," in *2014 Design, Automation & Test in Europe Conference & Exhibition (DATE)*, pp. 1–6, IEEE, 2014.

---

## Authors & Contact

- **Md. Rezwan Shahriyar Tasin** — Department of ETE, Chittagong University of Engineering and Technology (CUET), Chattogram, Bangladesh  
  Email: [u1908042@student.cuet.ac.bd](mailto:u1908042@student.cuet.ac.bd) · GitHub: [@Tasin-6368](https://github.com/Tasin-6368) · LinkedIn: [md-rezwan-shahriyar-tasin](https://www.linkedin.com/in/md-rezwan-shahriyar-tasin)
- **Md. Farhad Hossain** — Department of ETE, Chittagong University of Engineering and Technology (CUET), Chattogram, Bangladesh  
  Email: [farhad.hossain@cuet.ac.bd](mailto:farhad.hossain@cuet.ac.bd)
