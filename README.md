## dimensioner v1 
## Overview:
MAAP-1 is a parcel dimensioner: it measures length, width and height and calculates volumetric weight. Three VL53L0X time-of-flight sensors look at a box on a fixed base plate, and an ESP32 shows the result on an OLED. It is meant for small warehouses and shippers who cannot justify a commercial dimensioning system.

How to use: power on, wait for MAAP-1 Ready, push the box into the bulged corner/ one that looks like  a L , press the measure button, read L, W, H and volumetric weight! simple as that ... 

## Why i made it ? 
was lowkey mad at seeing how so many dimensioners are expensive as much as all your lungs and kidneys. Many small ware houses can't afford em. this is hail mary for them . saves manual innacuracy and time.

## Wiring points
| From (ESP32 GPIO) | To | Rail |
|---|---|---|
| 21 (SDA), 22 (SCL) | OLED and all three VL53L0X | 3V3, GND |
| 32 | XSHUT, length sensor | |
| 33 | XSHUT, width sensor | |
| 27 | XSHUT, height sensor | |
| 25 | Measure button to GND | |
| 17 (TX), 16 (RX) | ESP32-CAM serial RX, TX | CAM on 5 V, common GND |
| 4 (TX), 35 (RX, through divider) | Printer RX, TX | Printer on its own supply, common GND |
| 13 | Buzzer transistor base through 1 k | Buzzer on 5 V |
| 26 | Status LED through 330 R | |


## 3D models :-
- [ ] [Maap 1 3d model](cad%20files/v1.f3z)
- [ ] [PCB 3D model (STEP)](cad%20files/MAAP-1.step)
- [ ] [Enclosure (STEP)](cad%20files/pcb%20mounting%20enclosure.step)
- [ ] [OLED module (STEP)](cad%20files/1.3%27%27%20OLED%20Display%20%2B%204%20Buttons.step)
- [ ] [Firmware](firmaware/firmware.ino)
- [ ] [Schematic (KiCad)](hardware/MAAP-1.kicad_sch)
- [ ] [PCB layout (KiCad)](hardware/MAAP-1.kicad_pcb)

 
# Bill of Materials (BOM)
Here is the complete Bill of Materials (BOM) to build your own.
IF U WANT AMOUNTS IN DOLLARS PLEASE REFER TO BOM.CSV 



| Component | Qty | Est. Price | Link / Source |
| --- | --- | --- | --- |
| **ESP32 WROOM-32 Dev Board** | 1 | ₹1850 | [Robu.in](https://robu.in/product/nodemcu-esp-32s-esp-32e-wifi-serial-wifi-bluetooth/?utm_source=gemini) |
| **ESP32-CAM Module** | 1 | ₹2499 | [Robu.in](https://robu.in/product/esp32-cam-wifi-module-bluetooth-with-ov2640-camera-module-2mp/?utm_source=gemini) |
| **VL53L0X ToF LiDAR Sensor** | 3 | ₹4500 *(₹1499 each)* | [Robu.in](https://www.google.com/search?q=https://robu.in/product/vl53l0x-time-of-flight-tof-laser-ranging-sensor-v2/&utm_source=gemini) |
| **1.3" I2C OLED Display (White)** | 1 | ₹299 | [Robu.in](https://robu.in/product/1-3-inch-i2c-oled-display-module-4-pin-white/?utm_source=gemini) |
| **Mechanical Switch / Arcade Button** | 1 | ₹150 | Local Electronics Market |
| **5V 3A Power Adapter** | 1 | ₹250 | Local Electronics Market |
| **LED Strip / Ring Light (6000K)** | 1 | ₹150 | Local Electronics Market |
| **Aluminum 2020 V-Slot Extrusions** | 2m | ₹1000 | Local Hardware Supplier |
| **Clear Polycarbonate/Acrylic Sheets** | 1 | ₹900 | Local Laser-Cutting Shop |
| **Custom PCB (Matte Black + ENIG)** | 5 | ₹1850 | [JLCPCB](https://jlcpcb.com?utm_source=gemini) |
| **Hardware Kit (T-Nuts, M4 Bolts, Brackets)** | 1 | ₹350 | Local Hardware Supplier |


<img width="626" height="485" alt="Screenshot 2026-09-20 234741" src="https://github.com/user-attachments/assets/a639a58a-78a5-470c-8494-fa35c04d0c86" />




* **Total Estimated Build Cost:** **~₹23,500 (approx. $235 USD)**


