<h1 align="center">TDA2004R stereo amplifier</h1>

<p align="center">Follow both audio channels from the dual potentiometer to the output connector.</p>

<p align="center"><a href="README.md">Português</a> &nbsp;·&nbsp; <a href="Amplificador%2010%2B10W%20-%20AU7.DSN">Editable design</a> &nbsp;·&nbsp; <a href="amplificador_tda2004_esquema.png">Full schematic</a> &nbsp;·&nbsp; <a href="#evidence-and-limitations">Bench notes</a></p>

<p align="center"><code>Proteus 8</code> &nbsp; <code>TDA2004R</code> &nbsp; <code>DSN</code></p>

I designed this amplifier in 2025 and tested a physical build during my electronics course. “10+10 W” is part of the original filename. The build has no recorded power measurement.

## Signal path

Start at J1. Follow each half of P1 into the amplifier, then trace C10 and C11 to J3.

![A uses C1 and C10. B uses C2 and C11. Both paths run from J1 to J3.](assets/tda2004r.svg)

This overview omits the supply and feedback networks. Refer to the full schematic for those connections.

| Stage | Channel A | Channel B |
| --- | --- | --- |
| Input after the dual potentiometer P1 | C1 to INA | C2 to INB |
| Feedback network | R2, R3, C5 | R4, R5, C7 |
| Output to J3 | OUTA through C10 | OUTB through C11 |
| Output RC network | C8 and R6 | C9 and R7 |

J2 is the shared supply connector. Check the component datasheet and actual board before using the diagram for a build. The [Portuguese guide](README.md) lists component values.

<details>
<summary>View the original Proteus schematic</summary>

![Stereo amplifier schematic with J1 input, J2 supply and J3 output](amplificador_tda2004_esquema.png)

</details>

## Evidence and limitations

A functional bench test took place. Supply voltage, load impedance, test signal, output voltage, distortion and frequency response were not recorded. A future bench report should include these conditions and the instruments used. The repository contains the editable schematic and a reference image.

No reuse license is declared.

---

<p align="center"><a href="https://github.com/ViniciusCavassani">Vinicius Cavassani</a> &nbsp;·&nbsp; <a href="https://github.com/ViniciusCavassani/carrinho-esp32-controle-remoto/blob/main/README.en.md">ESP32 car</a> &nbsp;·&nbsp; <a href="https://github.com/ViniciusCavassani/amplificador-estereo-tda2004/issues/new">Open an issue</a></p>
