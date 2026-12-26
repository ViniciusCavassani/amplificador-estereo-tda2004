<h1 align="center">TDA2004R stereo amplifier</h1>

<p align="center">🟢 <strong>Completed project</strong></p>

I designed and assembled a two-channel amplifier for a pair of speakers. One volume control adjusts the left and right channels together.

<p align="center"><code>TDA2004R</code> &nbsp; <code>Proteus 8</code> &nbsp; <code>Analog electronics</code></p>

<p align="center"><a href="README.md">Português</a> &nbsp;·&nbsp; <a href="Amplificador%2010%2B10W%20-%20AU7.DSN">Editable design</a> &nbsp;·&nbsp; <a href="amplificador_tda2004_esquema.png">Full schematic</a> &nbsp;·&nbsp; <a href="#technical-documentation">Components</a></p>

## Signal path

Both channels enter through J1. Each passes through one section of the dual potentiometer P1 and the TDA2004R, then reaches J3 through its own output capacitor.

![A uses C1 and C10. B uses C2 and C11. Both paths run from J1 to J3.](assets/tda2004r.svg)

The channels share the supply at J2 and have separate feedback networks.

## Results and lessons

I drew the schematic in Proteus in 2025 and tested the assembled circuit on the bench. Comparing the two channels helped me identify the input, feedback and output stages on the schematic and on the physical circuit.

## Technical documentation

<details>
<summary>View the original Proteus schematic</summary>

![Stereo amplifier schematic with J1 input, J2 supply and J3 output](amplificador_tda2004_esquema.png)

</details>

<details>
<summary>Compare the two channels</summary>

| Stage | Channel A | Channel B |
| --- | --- | --- |
| Input after the dual potentiometer P1 | C1 to INA | C2 to INB |
| Feedback network | R2, R3, C5 | R4, R5, C7 |
| Output to J3 | OUTA through C10 | OUTB through C11 |
| Output RC network | C8 and R6 | C9 and R7 |

</details>

[Component values and DSN instructions in Portuguese](README.md#documentação-técnica)

**Bench test.** This was a functional test. “10+10 W” is part of the original filename and does not indicate a measured power rating.

> **Assembly.** Check the TDA2004R datasheet, pinout, capacitor polarity, supply, speaker impedance and heat dissipation before powering the circuit.
