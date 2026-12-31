<div align="center">

# ⚡ Low-Noise Synchronous Buck Converter

**A 12 V to 5 V converter, taken from schematic to working board, with quieter switching done in firmware.**

![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white)
![Ansys Q3D](https://img.shields.io/badge/Ansys_Q3D-FFB71B?style=flat-square&logo=ansys&logoColor=black)

</div>

Switching converters are efficient, but they are electrically noisy. The usual fix is a bigger filter, which adds cost and size.

This project works on the noise from two sides:

1. **The board:** find where the layout itself creates noise.
2. **The firmware:** change how the converter switches, so the noise doesn't pile up at a few frequencies.

## 1. Schematic

The power stage is a synchronous buck: two MOSFETs, one half-bridge driver, an inductor, and capacitors on both sides.

<div align="center">
<img src="images/schematic.png" width="900" alt="Power stage schematic">
<br><em>Power stage: 12 V in on the left, 5 V out on the right</em>
</div>

A second circuit reads the output current. A 50 mΩ shunt feeds an op-amp with a gain of 5, centred on 1.65 V, so it can read current in both directions.

<div align="center">
<img src="images/current-sense.png" width="560" alt="Current sensing schematic">
<br><em>Current sensing</em>
</div>

| Part | Used |
| :--- | :--- |
| Gate driver | IR2104 half-bridge |
| MOSFETs | 2 × IRLB8748 |
| Current amplifier | LM358 |
| Switching frequency | about 37 kHz |

## 2. Ansys simulation

The fast switching current flows in a small loop through the two MOSFETs and the input capacitor. Stray inductance in that loop causes voltage spikes and ringing, which become noise.

I took the copper layout from KiCad into Ansys Q3D to see where the current crowds and how much inductance the loop has.

<div align="center">
<img src="images/hotloop.png" width="520" alt="Current density in the switching loop">
<br><em>Current density in the switching loop at 150 kHz</em>
</div>

<div align="center">
<img src="images/inductance.png" width="760" alt="Loop inductance against frequency">
<br><em>Loop inductance falls from 20.1 nH at 150 kHz to 15.4 nH at 30 MHz</em>
</div>

## 3. The PCB

Laid out in KiCad, then fabricated and assembled.

<div align="center">
<img src="images/layout.png" width="460" alt="PCB layout in KiCad">
<br><em>Layout in KiCad</em>
</div>

<div align="center">
<img src="images/board.png" width="900" alt="KiCad 3D view beside the assembled board">
<br><em>3D model (left) and the finished board (right)</em>
</div>

## 4. Quieter switching

A converter that always switches at one frequency puts its noise into sharp, tall peaks. Here the firmware varies the switching slightly, which spreads that energy out. No extra parts are needed.

<div align="center">
<img src="images/spectrum.png" width="620" alt="Calculated noise spectrum, fixed switching against spread switching">
<br><em>Calculated average noise. Grey: fixed switching. Red: spread switching.</em>
</div>

The trade-off is a little more movement on the output, from about 18 mV to about 30 mV on a 5 V rail.

## Results

| What | Result | How |
| :--- | :--- | :--- |
| Output | **about 4.9 V** from a 12 V supply | Measured |
| Efficiency | **about 91%** average at light load (22 to 69 mA) | Estimated from multimeter readings |
| On-board voltage reading | **0.9%** average error, 3.5% worst case | 10 readings against a multimeter |
| Hot-loop inductance | **20.1 nH** at 150 kHz, **15.4 nH** at 30 MHz | Simulated in Ansys Q3D |
| Average switching noise | **more than 10 dB lower** | Calculated |

## Limits

- The noise figures are calculated, not measured in an EMI lab.
- The improvement is in the average noise. The calculated peak level has not dropped yet.
- Efficiency was only tested at light load, with a multimeter.
- The Ansys model covers the main switching loop only.

---

<div align="center">Made by mpk</div>
