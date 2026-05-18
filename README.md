# Atividade - Aula 27: Construindo um Semáforo Simples com Arduino 🚦✨

Este projeto foi desenvolvido como parte da Aula 27, com o objetivo de simular o funcionamento de um semáforo de trânsito utilizando a plataforma Arduino. O foco da atividade é a prática de saídas digitais e controle de temporização.

## 📋 Descrição do Projeto

O semáforo segue a lógica clássica de sinalização viária, alternando entre três estados (Verde, Amarelo e Vermelho) com tempos pré-definidos para cada cor.

## 🛠️ Componentes Utilizados

| Quantidade | Componente | Descrição |
| :--- | :--- | :--- |
| 1 | Arduino UNO | Microcontrolador principal |
| 1 | Protoboard | Placa de ensaio para montagem do circuito |
| 1 | LED Vermelho | Indica sinal de "Pare" |
| 1 | LED Amarelo | Indica sinal de "Atenção" |
| 1 | LED Verde | Indica sinal de "Siga" |
| 3 | Resistores | Para proteção dos LEDs |
| - | Jumpers | Cabos de conexão |

## 🔌 Esquema de Ligação

De acordo com a montagem realizada:

1.  **LED Vermelho:** Conectado ao **Pino Digital 13**.
2.  **LED Amarelo:** Conectado ao **Pino Digital 12**.
3.  **LED Verde:** Conectado ao **Pino Digital 11**.
4.  **GND (Terra):** Todos os cátodos (perna curta) dos LEDs estão conectados ao barramento negativo da protoboard, que por sua vez está ligado ao pino GND do Arduino.

**Aluna:** Sarah Mendonça✨💗🚦
