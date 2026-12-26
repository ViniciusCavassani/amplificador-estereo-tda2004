<h1 align="center">Amplificador estéreo com TDA2004R</h1>

<p align="center">Dois canais de áudio, do potenciômetro duplo até o conector de saída.</p>

<p align="center"><a href="README.en.md">English</a> &nbsp;·&nbsp; <a href="Amplificador%2010%2B10W%20-%20AU7.DSN">Esquema editável</a> &nbsp;·&nbsp; <a href="amplificador_tda2004_esquema.png">Esquema completo</a> &nbsp;·&nbsp; <a href="#registro-de-bancada">Bancada</a></p>

<p align="center"><code>Proteus 8</code> &nbsp; <code>TDA2004R</code> &nbsp; <code>DSN</code></p>

Desenhei este amplificador no Proteus em 2025, durante o curso de Eletrônica. Montei o circuito e testei o funcionamento em bancada. O nome histórico do arquivo inclui “10+10 W”, mas não tenho uma medição de potência que confirme esse valor.

## Caminho do sinal

Para comparar os canais, siga o mesmo trecho em cada linha. J1 recebe o áudio, P1 ajusta o nível e os capacitores C10 e C11 acoplam as saídas a J3.

![Dois canais de J1 a J3. A passa por C1 e C10, B passa por C2 e C11.](assets/tda2004r.svg)

O desenho resume os dois percursos. Consulte o esquema completo para a alimentação e as redes de realimentação.

| Trecho | Canal A | Canal B |
| --- | --- | --- |
| Entrada após P1 | C1 → INA | C2 → INB |
| Saída do integrado | OUTA | OUTB |
| Acoplamento até J3 | C10 | C11 |
| Rede de realimentação | R2, R3 e C5 | R4, R5 e C7 |
| Rede RC na saída | C8 e R6 | C9 e R7 |

O conector J2 aparece na parte inferior esquerda, com as referências +Vs e GND. Os dois canais compartilham a alimentação. A tabela serve para localizar os componentes no desenho. A pinagem precisa ser conferida no componente físico.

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

## Abrir o projeto

O arquivo foi preservado no formato DSN do Proteus 8. Abra o [esquema original](Amplificador%2010%2B10W%20-%20AU7.DSN) pelo comando de abertura de projeto da versão instalada. Se houver incompatibilidade de bibliotecas, use a [imagem de referência](amplificador_tda2004_esquema.png) para conferir os símbolos.

## Registro de bancada

Os arquivos do projeto são do período de 5 de maio a 2 de junho de 2025. A montagem física veio depois. Para uma nova avaliação, registre os itens abaixo junto com a identificação dos instrumentos.

| Item | Registro disponível |
| --- | --- |
| Esquema editável e imagem | Disponíveis neste repositório |
| Montagem e teste funcional | Realizados, sem foto preservada aqui |
| Tensão da fonte e impedância de carga | Sem registro |
| Frequência e amplitude do sinal de entrada | Sem registro |
| Tensão eficaz de saída por canal, distorção e resposta em frequência | Sem registro |

## Aviso

O esquema não substitui a folha de dados do TDA2004R nem uma revisão elétrica da montagem. Antes de ligar o circuito, confira polaridade dos capacitores, pinagem do integrado, tensão da fonte, impedância dos alto-falantes, dissipação térmica e continuidade das conexões.

## Licença

Este repositório não declara licença de reutilização.

---

<p align="center"><a href="https://github.com/ViniciusCavassani">Vinicius Cavassani</a> &nbsp;·&nbsp; <a href="https://github.com/ViniciusCavassani/carrinho-esp32-controle-remoto">Carrinho com ESP32</a> &nbsp;·&nbsp; <a href="https://github.com/ViniciusCavassani/amplificador-estereo-tda2004/issues/new">Abrir issue</a></p>
