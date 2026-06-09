#  IR Interruption Security Alarm System (Pure Hardware Logic)

A fully functional, hardware-only **Security Alarm System** engineered to detect perimeter breaches using infrared (IR) beam interruption. Built from scratch on a breadboard, this system utilizes fundamental combinational logic gates to process sensor inputs and instantly drive auditory and visual alert systems, **completely independent of any microcontroller or software programming**.

---

##  Project Demo & Simulation

Check out the layout, circuit design, and full physical demonstration:

[![Security System Demo](https://img.shields.io/badge/YouTube-Demo%20Video-red?style=for-the-badge&logo=youtube)](https://youtu.be/oiHelGR9kuo?si=1VT6-4MwwxEtASlJ)

>  *Click the badge above to watch the system testing, simulation playback, and live breach detection.*

---

##  Hardware Architecture & Engineering Breakdown

### 1. Sensor Integration & Detection Layer
* **Component:** `Infrared (IR) Sensor Module` (Active IR Transmitter & Receiver pair).
* **Operation:** Establishes an invisible secure perimeter beam. Under normal conditions (uninterrupted), the receiver outputs a continuous digital signal. The moment an object breaks the beam path, the signal state flips instantly, marking a physical breach.

### 2. Logic Control Unit (The Brain)
* **Component:** `74HC00 Quad 2-Input NAND Gate IC`.
* **Logic Design:** Configured the discrete NAND gates to implement the system's boolean control routing. The gates evaluate the raw sensor output state and immediately trigger the feedback loop when an interruption occurs, preventing floating states.

### 3. Output Feedback System (Auditory & Visual)
* **Components:** High-decibel `Piezo Buzzer` & Ultra-bright `Red LED Indicator`.
* **Synchronization:** Tied directly to the output of the logic gate circuit. Upon breach detection, the system drives both outputs simultaneously to provide immediate real-time defensive alerts.

### 4. Schematic, Simulation & Pre-Virtualization
* **Tool:** `Tinkercad Circuits` / `Proteus`.
* **Engineering Workflow:** Prior to physical assembly, the full circuit schematic was designed and virtually simulated. This step validated the logic truth table, verified current thresholds, and ensured perfect synchronization under all conditions.

### 5. Signal Conditioning & System Stability
* **Optimization:** Deployed pull-up/pull-down resistors along input lines to lock reference voltage levels. This structural signal conditioning eliminates logical noise and guarantees cross-talk mitigation, preventing annoying false alarms during high-speed switching.

---

##  Hardware Bill of Materials (BOM)

| Component | Quantity | Purpose |
| :--- | :---: | :--- |
| **74HC00 NAND Gate IC** | 1 | Core Logic Control Unit |
| **IR Sensor Module (Tx/Rx)** | 1 | Perimeter Breach Detection |
| **Active Piezo Buzzer** | 1 | High-Decibel Auditory Alarm |
| **Red LED** | 1 | Visual Alert Indicator |
| **Resistors (Standard Pack)** | - | Pull-up/down Constraints & LED Current Limiting |
| **Breadboard & Jumper Wires** | - | Physical Circuit Interconnections |
| **5V DC Power Source / Battery** | 1 | VCC System Power |

---

##  Logic Truth Table

| IR Beam Status | Sensor Output Pin | NAND Logic State | LED & Buzzer Output |
| :---: | :---: | :---: | :---: |
| **Unbroken (Safe)** | HIGH / LOW | Processed as Safe | **OFF (Silent)** |
| **Interrupted (Breach!)** | State Flipped | Processed as Alert | **ON (Alarms Active)** |
