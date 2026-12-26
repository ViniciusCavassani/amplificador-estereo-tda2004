# TDA2004R stereo amplifier

[Português](README.md) · [Proteus schematic](Amplificador%2010%2B10W%20-%20AU7.DSN) · [Full-size diagram](amplificador_tda2004_esquema.png)

I drew this two-channel amplifier in Proteus 8 in 2025 and built a working prototype during my electronics studies. The files preserve the circuit design. The “10+10 W” in the original filename is a project label. No measured output rating is available.

![Stereo amplifier schematic with J1 input, J2 supply and J3 output](amplificador_tda2004_esquema.png)

## Trace the two channels

| Stage | Channel A | Channel B |
| --- | --- | --- |
| Input after the dual potentiometer P1 | C1 to INA | C2 to INB |
| Feedback network | R2, R3, C5 | R4, R5, C7 |
| Output to J3 | OUTA through C10 | OUTB through C11 |
| Output RC network | C8 and R6 | C9 and R7 |

J2 is the shared supply connector. Check the component datasheet and actual board before using the diagram for a build. The [Portuguese guide](README.md) lists component values.

## Evidence and limitations

A functional bench test took place. Supply voltage, load impedance, test signal, output voltage, distortion and frequency response were not recorded. A future bench report should include these conditions and the instruments used. The repository contains the editable schematic and a reference image.

No reuse license is declared.
