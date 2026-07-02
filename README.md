# Project Documentation: High-Stability 12V to 24V SG3525 Charge Pump

## Project Overview
This project is a custom-engineered voltage doubler (charge pump) designed to power a 24V Brushless DC (BLDC) fan using a standard 12V DC adapter. Built entirely on a breadboard, the circuit was systematically optimized to overcome high-frequency breadboard resistance, component thermal limits, and voltage sag. 

The final result is a highly stable, load-bearing power plant that runs completely cool to the touch and delivers a rock-solid 20.3V under continuous motor load.

https://github.com/user-attachments/assets/95fc976f-a5b3-4f49-ae80-ae7791b8c724

## Component List

### Logic & Control
* **1x SG3525:** The "brain" (PWM Controller IC).
* **1x 104 (0.1 µF) Ceramic Capacitor:** Logic decoupling (Pins 12 to 15).
* **1x 104 (0.1 µF) Ceramic Capacitor:** Soft-start timer (Pin 8).

### Timing Engine (The Heartbeat)
* **2x 104 (0.1 µF) Ceramic Capacitors (in parallel):** Total 0.2 µF timing capacitance (C_T on Pin 5).
* **1x 4.7k Ω Resistor:** Timing resistance (R_T on Pin 6).
* **1x 330 Ω Resistor:** Dead-time control (R_D between Pins 5 and 7).

### Power Delivery (The Muscle)
* **1x IRFZ44N (N-Channel MOSFET):** The "Ground" switch.
* **1x IRF9540N (P-Channel MOSFET):** The "12V" switch.
* **4x 1N5819 Schottky Diodes:** Configured as two parallel pairs to act as high-speed, low-heat one-way valves.

### Energy Storage (The Buckets)
* **1x 1000 µF Electrolytic Capacitor:** The "Input Buffer" (placed across the 12V rail).
* **1x 1000 µF Electrolytic Capacitor:** The "Flying Capacitor" (the moving bucket).
* **1x 4700 µF Electrolytic Capacitor:** The "Reservoir" (final output smoothing).

## How It Works
A charge pump doesn't use magnetic coils to step up voltage; it uses high-speed switching and capacitors.

* **Filling the Bucket:** The SG3525 turns on the N-Channel MOSFET. This connects the negative leg of the 1000 µF "Flying Capacitor" to Ground. Power rushes in from the 12V adapter through the first pair of diodes, filling the capacitor with roughly 9.3V of physical charge.
* **Riding the Elevator:** The SG3525 turns off the N-Channel and turns on the P-Channel MOSFET. This instantly yanks the negative leg of the Flying Capacitor up to 12V.
* **Dumping the Bucket:** Because the capacitor is already holding 9.3V, and its bottom just got pushed up to 12V, the positive leg is forced up to over 21V. This high-pressure energy pushes through the second pair of diodes and dumps into the massive 4700 µF Reservoir Capacitor, which powers the 24V fan.

## Timing and Frequency Calculation
With 2 x 104 coded (0.1 µF) capacitors in parallel with each other and a 4.7k ohm resistor, the chip's internal clock runs at 1168 Hz. Because the chip splits this signal into alternating halves to drive the two MOSFETs, the actual switching speed at the gates is exactly half of that: 584 Hz. 

At 584 Hz, the capacitor has about 0.85 milliseconds to charge. This perfect pacing is what prevents the voltage from collapsing under load.

## Key Engineering Optimizations
The difference between a failing circuit and this masterpiece came down to four major upgrades:

* **Dual Valve Paralleling (Heat Elimination):** By using two 1N5819 diodes side-by-side for each valve, the heavy current spike is split in half. This drops the forward voltage (V_f) penalty, saves nearly an entire volt of power, and completely stops the diodes from getting hot.
* **The 1000 µF Input Buffer (Fixing Source Sag):** When the MOSFETs demand a sudden spike of current, standard jumper wires act like bottlenecks. The 1000 µF capacitor sitting directly on the 12V rail acts as a local water tower, feeding the MOSFETs instantly and keeping the input voltage high.
* **Logic Decoupling (Noise Suppression):** A tiny 104 capacitor bridging the SG3525's power and ground pins acts as a microscopic shock absorber. It swallows the violent electrical ripples created by the MOSFETs, ensuring the logic chip's "brain" never glitches.
* **Soft Start (Surge Protection):** The 104 capacitor on Pin 8 forces the SG3525 to wake up slowly. Instead of slamming the empty 4700 µF reservoir with 100% power instantly, it gracefully ramps up the pulses, protecting the diodes and MOSFETs from violent start-up shocks.

## Final Performance Metrics
* **Input Voltage:** ~12V DC
* **Operating Frequency:** 584 Hz
* **No-Load Peak Voltage:** 25.0V (Theoretical maximum limit)
* **Under-Load Working Voltage:** 20.3V (Continuous stability driving the 24V fan)
* **Thermal State:** Absolute equilibrium. All MOSFETs and Diodes remain completely cool to the touch during continuous operation.
