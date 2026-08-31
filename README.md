# LED com Botão — Interruptor Eletrônico

> Atividade da disciplina de **IoT** — controle de uma saída digital a partir de uma entrada digital.

| | |
|---|---|
| **Discente** | Guilherme Wohl |
| **Docente** | Amanda Paul Dull |
| **Simulação** | [Abrir no TinkerCad](https://www.tinkercad.com/things/4vB5AIgVJZ9-amazing-amberis-turing/) |

---

## Enunciado

**Vamos ligar o LED!**

Usar um botão como entrada para comandar um LED como saída. Cada vez que o botão é pressionado, o Arduino inverte o estado do LED — liga, desliga, liga — igual a um interruptor eletrônico.

## Ligações

| Sinal | Pino do Arduino | Sentido |
|:--|:--:|:--|
| Botão | `7` | Entrada |
| LED | `10` | Saída |

## Materiais

| Qtd | Componente |
|:--:|:--|
| 1 | Placa Arduino UNO |
| 1 | Cabo USB |
| 1 | Protoboard |
| 1 | Resistor de 200 Ω ou 220 Ω |
| 1 | Resistor de 10 kΩ |
| 1 | Botão do tipo *push button* |
| 1 | LED vermelho difuso de 5 mm |
| — | Fios de jumper macho-macho |

## Circuito

![Montagem do circuito no TinkerCad](circuito.png)

## Código

O sketch está em [`led_com_botao.ino`](led_com_botao.ino).
