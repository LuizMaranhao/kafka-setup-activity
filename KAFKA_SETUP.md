# ⚙️ Kafka Infrastructure Setup (KRaft Mode)

Este documento descreve os passos necessários para configurar e validar o ambiente de mensageria utilizado nos microserviços de e-commerce.

## 1. Requisitos de Ambiente
* **Kafka Version:** 2.13-4.2.0
* **Modo:** KRaft (sem Zookeeper)
* **Localização:** `C:\kafka\kafka_2.13-4.2.0`

## 2. Configuração do Broker
O arquivo `config/server.properties` foi configurado para atuar como Broker e Controller simultaneamente:
- `process.roles=broker,controller`
- `node.id=1`
- `listeners=PLAINTEXT://:9092,CONTROLLER://:9093`

## 3. Comandos para Inicialização (PowerShell)

### Passo A: Formatação do Storage
Antes de iniciar pela primeira vez, o diretório de logs foi formatado com um ID único:
```powershell
.\bin\windows\kafka-storage.bat format --standalone -t $uuid -c .\config\server.properties