<h1 align="center">Amplificador estéreo com TDA2004R</h1>

<p align="center">🟢 <strong>Projeto concluído</strong></p>

Projetei e montei um amplificador de dois canais para reproduzir som estéreo em dois alto-falantes. Um único controle ajusta o volume dos canais esquerdo e direito.

<p align="center"><code>TDA2004R</code> &nbsp; <code>Proteus 8</code> &nbsp; <code>Eletrônica analógica</code></p>

<p align="center"><a href="README.en.md">English</a> &nbsp;·&nbsp; <a href="Amplificador%2010%2B10W%20-%20AU7.DSN">Projeto editável</a> &nbsp;·&nbsp; <a href="amplificador_tda2004_esquema.png">Esquema completo</a> &nbsp;·&nbsp; <a href="#documentação-técnica">Componentes</a></p>

## Caminho do sinal

A entrada J1 recebe os dois sinais de áudio. Cada canal passa por uma seção do potenciômetro P1, segue para o TDA2004R e chega ao conector J3 pelo respectivo capacitor de saída.

![Dois canais de J1 a J3. A passa por C1 e C10, B passa por C2 e C11.](assets/tda2004r.svg)

Os canais compartilham a alimentação em J2 e têm redes de realimentação independentes.

## Resultados e aprendizados

Desenhei o esquema no Proteus em 2025 e testei a montagem em bancada. Ao comparar os canais, aprendi a localizar as etapas de entrada, realimentação e saída no desenho e no circuito físico.

## Documentação técnica

<details>
<summary>Ver o desenho original do Proteus</summary>

![Esquema estéreo no Proteus, com entrada J1, alimentação J2 e saída J3](amplificador_tda2004_esquema.png)

</details>

<details>
<summary>Consultar lista de componentes e valores</summary>

| Referência | Componente/valor |
| --- | --- |
| U1 | TDA2004R |
| P1 | Potenciômetro duplo, 1 MΩ |
| C1, C2 | 2,2 µF |
| C3 | 10 µF |
| C4, C6 | 100 µF |
| C5, C7 | 220 µF |
| C8, C9, C12 | 100 nF |
| C10, C11 | 2200 µF |
| R1 | 120 kΩ |
| R2, R4 | 1,2 kΩ |
| R3, R5 | 33 Ω |
| R6, R7 | 1 Ω |
| J1 | Entrada de áudio, três pinos |
| J2 | Alimentação, dois pinos |
| J3 | Saída de áudio, três pinos |

Os valores acima foram lidos do material do projeto. Confira os componentes e a pinagem antes de reproduzir a montagem. Diferenças de encapsulamento, versão do componente ou biblioteca do Proteus podem alterar a representação.

</details>

<details>
<summary>Comparar os componentes de cada canal</summary>

| Trecho | Canal A | Canal B |
| --- | --- | --- |
| Entrada após P1 | C1 → INA | C2 → INB |
| Saída do integrado | OUTA | OUTB |
| Acoplamento até J3 | C10 | C11 |
| Rede de realimentação | R2, R3 e C5 | R4, R5 e C7 |
| Rede RC na saída | C8 e R6 | C9 e R7 |

</details>

<details>
<summary>Abrir o arquivo DSN no Proteus</summary>

O arquivo foi preservado no formato DSN do Proteus 8. Abra o [esquema original](Amplificador%2010%2B10W%20-%20AU7.DSN) pelo comando de abertura de projeto da versão instalada. Se houver incompatibilidade de bibliotecas, use a [imagem de referência](amplificador_tda2004_esquema.png) para conferir os símbolos.

</details>

**Ensaio de bancada.** O teste foi funcional. A indicação “10+10 W” faz parte do nome original do arquivo e não representa potência medida.

> **Montagem.** O esquema não substitui a folha de dados do TDA2004R nem uma revisão elétrica da montagem. Antes de ligar o circuito, confira polaridade dos capacitores, pinagem do integrado, tensão da fonte, impedância dos alto-falantes, dissipação térmica e continuidade das conexões.
