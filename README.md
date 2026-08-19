# 🚚 IoTruck: Arquitetura Tecnológica de Telemetria Integrada

> **Descrição:** O IoTruck é uma solução arquitetural desenvolvida para centralizar a infraestrutura logística. Utilizando dispositivos na borda (Edge IoT) e comunicação assíncrona via MQTT, a plataforma unifica a coleta, o processamento e o armazenamento de telemetria de veículos pesados, disponibilizando inteligência centralizada através de APIs REST para painéis de monitoramento.

---

## 📌 Sobre o Projeto
Este projeto foi modelado como um **Exercício Prático de Arquitetura de Tecnologia (TOGAF)**, desenvolvido durante a formação em Data Science na FIAP. O objetivo principal foi solucionar um cenário de infraestrutura tecnológica fragmentada, desenhando o fluxo completo de dados em um ambiente corporativo utilizando a linguagem **ArchiMate**.

## 🎯 O Problema (Baseline)
Uma empresa de transporte possui uma frota de caminhões equipados com sensores diversos (GPS, temperatura, combustível). No entanto, a infraestrutura atual é descentralizada. A falta de integração na comunicação e no armazenamento impede o monitoramento da frota em tempo real e a análise do histórico de dados para tomadas de decisão.

## 💡 A Solução e Fluxo de Dados (Target)
A arquitetura proposta cria uma esteira contínua, resiliente e escalável para os dados, separada nas seguintes etapas:

1. **Coleta (Edge):** O GPS e a Telemetria embarcados no caminhão captam os dados em tempo real.
2. **Transmissão:** Os pacotes de dados trafegam através da Rede Móvel (4G/5G) e Internet, sendo recebidos com segurança por um Gateway IoT.
3. **Mensageria:** O Gateway publica o payload de dados em um **MQTT Broker**, garantindo que as mensagens não sejam perdidas e permitindo um processamento assíncrono.
4. **Processamento e Armazenamento:** Um Motor de Processamento consome a fila do Broker, estrutura a informação e grava os dados consolidados no Banco de Dados (PostgreSQL).
5. **Disponibilização:** Uma **API REST** realiza a leitura segura dos dados armazenados e os serve diretamente para o Sistema de Monitoramento final.

## 🛠️ Tecnologias e Padrões Modelados
* **Linguagem de Modelagem:** ArchiMate (Ferramenta: Archi)
* **Framework:** TOGAF (Foco na camada de Arquitetura de Tecnologia)
* **Padrões de Integração:** Edge Computing, Fila de Mensageria (Publish-Subscribe) e Microsserviços (API REST).

## 📁 Estrutura do Repositório
* `diagrama-iotruck.png`: Visualização final da arquitetura exportada.
* `arquitetura-iotruck.archimate`: Arquivo editável do projeto (pode ser aberto no software Archi).

---
*Projeto desenvolvido para fins acadêmicos na discpilina de Data Ethics, Governance & Security In The AI Age.*

BY Julia de Moraes Barbosa, Mariana Ishikawa Mota e Mariana Ayumi Dantas Kuramitsu.
