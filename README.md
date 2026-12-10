# DACO-U27 — Mini LCR Meter
 
A handheld LCR meter that measures **resistance, capacitance, and inductance** at 1 kHz and shows the result on a round touch display. Built for **EE3951W Design Class** at the University of Minnesota.
 
**Live site:** https://omarslab.github.io/daco-u27/
 
## Team
- Mohamed Omar
- Andy Lee
- Dublin Flynn
- Caiden Winick

 
## How it works
1. The PIC24 steps through a sine lookup table to drive a PWM pin; an op-amp filter smooths it into a 1 kHz sine.
2. The sine drives the component under test (DUT).
3. Voltage and current are sensed through high- and low-gain amplifiers.
4. A 10-bit ADC samples every 40 µs.
5. I/Q demodulation gives the complex impedance **Z = R + jX**; L and C come from X and ω = 2π·1000.
6. The result and phase angle are shown on the 1.28" touch LCD (Auto / R / C / L modes, plus ZERO for probe compensation).
 
## Tested accuracy
| Part | Actual | Measured | Error |
|---|---|---|---|
| Resistor | 4.7 kΩ | 4.65 kΩ | 1.0% |
| Capacitor | 22 nF | 22.5 nF | 2.3% |
| Inductor | 100 mH | 97.6 mH | 2.4% |
 
## Hardware
- PIC24 microcontroller, TLV9062 op-amps, CT3149 4 mm safety jacks
- 500 mAh LiPo battery
- 3D-printed PLA enclosure (designed in PTC Creo) with heat-set inserts
 
## Repo contents
```
index.html   page content
main.css     styling
images/      photos, annotated PCB, exploded view
```

 Firmware to be cleaned up and uploaded soon !!!
 
