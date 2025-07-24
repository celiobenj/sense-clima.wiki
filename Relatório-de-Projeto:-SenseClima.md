# Relatório de Projeto: SenseClima

## Resumo

Este relatório apresenta o projeto **SenseClima**, um sistema embarcado de monitoramento ambiental com comunicação remota via **MQTT** e foco em **baixo consumo de energia**. O dispositivo foi desenvolvido com o microcontrolador **iMCP HTNB32L**, que oferece conectividade NB-IoT nativa. O objetivo é realizar medições periódicas de temperatura e umidade do ar utilizando o sensor DHT22, enviando os dados a um broker MQTT, com controle remoto do intervalo de envio e funcionamento autônomo baseado em bateria.

O relatório descreve a arquitetura de hardware e software adotada, com ênfase nas soluções aplicadas para economia energética, modularidade do firmware, e integração entre sensor, comunicação e alimentação.

---

## 1. Introdução

O monitoramento contínuo de variáveis ambientais é essencial em diversas áreas, como agricultura, meteorologia e cidades inteligentes. O avanço de dispositivos de **Internet das Coisas (IoT)** viabiliza a criação de sistemas compactos, autônomos e conectados. Neste contexto, o **SenseClima** foi idealizado para operar em locais remotos com mínima intervenção, fornecendo dados climáticos confiáveis por longos períodos.

Este documento apresenta a solução desenvolvida, contemplando tanto os aspectos físicos do hardware quanto os módulos de software responsáveis por sua operação. A proposta visa conciliar robustez, simplicidade de implantação e eficiência energética, com possibilidade de expansão futura.

---

## 2. Arquitetura do Sistema

### 2.1. Hardware do Sistema

O projeto do SenseClima foi concebido sobre uma base de componentes integrados e otimizados para consumo energético e simplicidade de montagem.

**Principais componentes:**
- **Microcontrolador:** iMCP HTNB32L com modem NB-IoT integrado.
- **Sensor ambiental:** DHT22 (temperatura e umidade).
- **Fonte de alimentação:** Bateria recarregável Li-Ion 3.7 V.
- **PCB personalizada:** Com marcações serigráficas claras, conector de bateria e, opcionalmente, circuito de recarga.

> *(Inserir imagem do diagrama de blocos da arquitetura de hardware)*

---

### 2.2. Conectividade e Comunicação

A comunicação entre o dispositivo e o servidor é realizada por meio do **protocolo MQTT**, utilizando rede **NB-IoT**. O uso de tópicos padronizados garante compatibilidade e rastreabilidade dos dados transmitidos.

**Tópicos utilizados:**
- Temperatura: `hana/<ambiente>/senseclima/<board>/temperature`
- Umidade: `hana/<ambiente>/senseclima/<board>/humidity`
- Intervalo de leitura: `hana/<ambiente>/senseclima/<board>/interval`

> *(Inserir imagem representando o fluxo de comunicação MQTT entre o dispositivo e o broker)*

---

## 3. Arquitetura de Software

O firmware foi desenvolvido de forma modular, utilizando linguagem C sobre o sistema operacional **FreeRTOS**. A estrutura do projeto segue o padrão: