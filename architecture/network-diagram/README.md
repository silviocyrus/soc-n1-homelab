# SOC N1 Homelab — Network Architecture

Este diagrama representa a arquitetura lógica do laboratório utilizado para estudos de SOC N1, Active Directory, SIEM, análise de logs e investigação de incidentes.

```mermaid
flowchart TD

    INTERNET["Internet"]
    ROUTER["Router / Gateway"]
    LAN["Rede Homelab / LAN<br/>192.168.X.0/24"]

    NTP["NTP / Time Synchronization"]

    INTERNET --> ROUTER
    ROUTER --> LAN
    NTP --> LAN

    subgraph PROXMOX["Ambiente Principal / Proxmox"]

        DC2008["DC2008<br/>Windows Server 2008 R2<br/>Active Directory Legado"]

        DC2025["DC2025<br/>Windows Server 2025<br/>Active Directory Moderno"]

        WIN10["WIN10-01<br/>Windows 10<br/>Endpoint Corporativo"]

        LINUX["LINUX-01<br/>Linux Server<br/>SSH / Logs / Serviços"]

    end

    subgraph SOC["Notebook SOC"]

        WAZUH["WAZUH-01<br/>Wazuh Server<br/>SIEM / Detection"]

        SPLUNK["SPLUNK-01<br/>Splunk<br/>SIEM / SPL / Correlation"]

    end

    subgraph ATTACK["Attack Simulation"]

        KALI["KALI-01<br/>Kali Linux<br/>Simulações Controladas"]

    end

    ANALYST["SOC Analyst N1<br/>Triage<br/>Investigation<br/>MITRE ATT&CK<br/>Incident Report"]

    LAN --> PROXMOX
    LAN --> SOC
    LAN --> ATTACK

    WIN10 -. "DNS / Kerberos / LDAP" .-> DC2008
    WIN10 -. "DNS / Kerberos / LDAP" .-> DC2025

    DC2008 -->|"Windows Event Logs"| WAZUH
    DC2008 -->|"Windows Event Logs"| SPLUNK

    DC2025 -->|"Windows Event Logs"| WAZUH
    DC2025 -->|"Windows Event Logs"| SPLUNK

    WIN10 -->|"Wazuh Agent + Sysmon"| WAZUH
    WIN10 -->|"Splunk Universal Forwarder"| SPLUNK

    LINUX -->|"Wazuh Agent / Syslog / auth.log / SSH"| WAZUH
    LINUX -->|"Splunk Forwarder / Linux Logs"| SPLUNK

    KALI -.->|"Simulação controlada"| WIN10
    KALI -.->|"Simulação controlada"| DC2025
    KALI -.->|"Simulação controlada"| LINUX

    WAZUH -->|"Alerts"| ANALYST
    SPLUNK -->|"Search / Correlation"| ANALYST

    NTP -.-> DC2008
    NTP -.-> DC2025
    NTP -.-> WIN10
    NTP -.-> LINUX
    NTP -.-> WAZUH
    NTP -.-> SPLUNK
    NTP -.-> KALI
```

---

## Fluxo de segurança

O fluxo principal de monitoramento é:

```text
Endpoint / Servidor
        ↓
Telemetria
        ↓
Windows Event Logs / Sysmon / Linux Logs
        ↓
Wazuh / Splunk
        ↓
Alerta
        ↓
Triage
        ↓
Investigação
        ↓
Correlação
        ↓
MITRE ATT&CK
        ↓
Relatório
```

## Fontes de telemetria

### Windows

- Windows Security Event Logs
- Sysmon
- PowerShell Logging
- Active Directory Events
- Authentication Events

### Linux

- Syslog
- Authentication Logs
- SSH Logs
- systemd / journalctl

## Relação entre Active Directory e Endpoint

O Windows 10 depende do Domain Controller para:

- resolução DNS;
- autenticação Kerberos;
- consultas LDAP;
- validação de contas;
- políticas de domínio.

Essa relação será fundamental para os futuros laboratórios de autenticação, investigação de logon e análise de eventos 4624, 4625, 4768 e 4769.

## SIEM

### Wazuh

Utilizado para:

- coleta de eventos;
- monitoramento;
- regras;
- alertas;
- File Integrity Monitoring;
- análise de segurança.

### Splunk

Utilizado para:

- ingestão de logs;
- pesquisas SPL;
- criação de dashboards;
- correlação;
- investigação;
- criação de alertas.

## Sincronização de horário

A sincronização de tempo será essencial para:

- construir timelines;
- correlacionar eventos entre hosts diferentes;
- analisar brute force;
- investigar PowerShell suspeito;
- comparar alertas do Wazuh com eventos no Splunk.

## Simulação

A máquina Kali Linux será utilizada somente para atividades controladas dentro do ambiente de laboratório.

O objetivo das simulações é gerar telemetria para posterior detecção e investigação pelo SOC.
