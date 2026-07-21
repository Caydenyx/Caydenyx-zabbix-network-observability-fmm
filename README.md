# 📡 Network & Infrastructure Observability Platform

![Zabbix](https://img.shields.io/badge/Zabbix-7.0-red?style=for-the-badge&logo=zabbix)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-orange?style=for-the-badge&logo=grafana)
![Node.js](https://img.shields.io/badge/Node.js-Webhook-green?style=for-the-badge&logo=node.js)
![Ubuntu](https://img.shields.io/badge/Ubuntu_Server-Linux-E95420?style=for-the-badge&logo=ubuntu)
![pfSense](https://img.shields.io/badge/pfSense-Firewall-black?style=for-the-badge&logo=pfsense)

Plataforma de monitoramento desenvolvida para ambientes corporativos e educacionais, focada em observabilidade, monitoramento de infraestrutura e resposta proativa a incidentes de rede.

## 🚀 Objetivo

Este projeto foi criado para aumentar a visibilidade da infraestrutura de rede, reduzindo drasticamente o tempo de detecção de falhas e facilitando o diagnóstico de problemas em uma topologia baseada em **Core Switch + Distribution Switches**.

**Principais Desafios Resolvidos:**
- 🕵️ Identificar falhas intermitentes e silenciosas durante o período noturno.
- 📍 Localizar rapidamente problemas entre o switch Core e os racks de distribuição.
- ⚡ Detectar perda de conectividade antes do impacto real ao usuário final.
- 🤖 Automatizar alertas em tempo real para a equipe de infraestrutura.

---

## 🏗️ Arquitetura de Rede

                         Internet
                             │
                      [ pfSense Firewall ]
                             │
                   ┌────────────────────┐
                   │  Core Switch Avaya │
                   │     (ERS 5530)     │
                   └────────────────────┘
                     │     │      │
                 SFP │     │ SFP  │ SFP
                     │     │      │
               Rack A   Rack B   Rack C
                  │        │        │
              Access     Access   Access
              Switch     Switch   Switch
                  │        │        │
          Laboratórios / Salas / Câmeras IP

---

## 🔍 Funcionalidades & Implementações

### 1. Observabilidade da Rede & SNMP
- **LLD (Low-Level Discovery):** Descoberta automática de interfaces, identificando novas portas dinamicamente.
- **Monitoramento SFP e Ethernet:** Coleta via SNMP de status e tráfego de links Trunk e backbone.
- **Templates Reutilizáveis:** Criação de arquitetura escalável para múltiplos switches.

### 2. Desenvolvimento de Templates (Avaya ERS 5530)
Foi desenvolvido um template Zabbix do zero, mapeando a MIB do equipamento e implementando:
- Item Prototypes & Trigger Prototypes
- Value Mapping, Tags e Macros Customizadas
- Descoberta dinâmica de interfaces de rede

### 3. Triggers Inteligentes & Prevenção de Falsos Positivos
Foram desenvolvidas triggers com **dependências lógicas** para evitar alarmes duplicados em cascata:
- 🔴 Switch Offline / Reinicialização de Equipamento
- 🟡 Alta Latência / Latência Crítica
- 📉 Perda de Pacotes (Packet Loss)
- ⚙️ CPU ou Memória Alta
- 🌪️ Detecção de possível Loop ou Broadcast Storm

### 4. Dashboards Analíticos (Grafana)
Painéis customizados oferecendo visões operacionais e gerenciais:
- Utilização de banda e status dos enlaces em tempo real.
- Métricas de consumo (CPU, Memória) e disponibilidade.
- Histórico de métricas para *Capacity Planning*.

---

## 🤖 Automação de Alertas via Node.js

Para garantir que a equipe fosse notificada imediatamente, foi desenvolvido um serviço em **Node.js** (Express/Axios) que atua como middleware entre o Zabbix e a API do WhatsApp.

    [ Zabbix (Trigger) ] 
           │
           ▼ (Envia Webhook JSON)
    [ Node.js Middleware ] 
           │
           ▼ (Formata e processa)
    [ API WhatsApp (WPPConecta) ] 
           │
           ▼
    [ 📱 Equipe de Infraestrutura ]

---

## 💻 Stack Tecnológica

| Categoria | Tecnologias Utilizadas |
| :--- | :--- |
| **Sistemas & Infra** | Ubuntu Server, Linux, pfSense, OpenVPN, VMware |
| **Monitoramento** | Zabbix 7.0, Grafana |
| **Redes** | SNMP, ICMP, VLAN, SFP, Ethernet, TCP/IP |
| **Banco de Dados** | MySQL |
| **Automação/Backend** | Node.js, Express, Axios, Webhooks |
| **Evolução (Roadmap)** | Docker & Containers |

---

## 📊 Resultados Obtidos

- ✅ **Redução de SLA:** Tempo de identificação de falhas reduzido de horas para minutos.
- ✅ **Centralização:** Monitoramento unificado da infraestrutura em painéis únicos.
- ✅ **Escalabilidade:** Descoberta automática de interfaces e templates reutilizáveis.
- ✅ **Proatividade:** Alertas instantâneos via WhatsApp, permitindo ação antes da abertura de chamados.
- ✅ **Visibilidade:** Melhor entendimento da utilização e gargalos dos enlaces do backbone.
