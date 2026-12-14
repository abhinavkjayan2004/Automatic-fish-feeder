# Automated Fish Feeder System

An automated fish feeder prototype designed and bench-tested to dispense feed reliably on schedule, reducing manual feeding effort and supporting consistent care routines.

---

## Overview
This project focuses on practical embedded hardware and mechanical dispensing:
1. **Scheduled Dispensing:** Automates feed release at set intervals/cycles rather than relying on manual feeding.
2. **Hardware & Actuator Control:** Drives a dispensing mechanism (such as a servo or motor/auger/flap) using embedded control logic and a clean power/wiring setup.
3. **Bench Testing & Reliability:** Verified on the bench for consistent portion release and dependable operation near moisture-prone environments.

---

## Hardware & Software Stack
* **Controller & Firmware:** Microcontroller (Arduino / ESP32 / C/C++)
* **Actuation & Power:** Servo / motor mechanism, regulated DC power supply, jumper/connector wiring
* **Testing & Prototyping:** Breadboard/perfboard bench validation, physical enclosure/mount setup

---

## Repository Contents
* `firmware/` — Control code governing feeding intervals and actuator movement.
* `hardware/` — Pinout, circuit/wiring details, and notes on the dispensing mechanism.
* `docs/` — Photos of the prototype and bench testing.

---

## Key Practical Considerations
* **Portion Consistency:** Tuning actuation angle/duration or dispensing geometry so feed drops cleanly without clogging.
* **Moisture & Placement Safety:** Keeping electronics and wiring elevated/protected away from tank splashes and humidity.

---

## Author
**Abhinav K Jayan** — B.Tech Electronics & Communication Engineering, Government Engineering College Kozhikode  
[GitHub](https://github.com/abhinavkjayan2004)
