# SOC N1 Homelab — Network Architecture

Este diagrama representa a arquitetura lógica atual do laboratório utilizado para estudos de **SOC N1, Active Directory, SIEM, análise de logs e investigação de incidentes**.

O ambiente utiliza inicialmente **Windows Server 2008 R2 como Domain Controller**. Em uma fase futura do projeto será criado um laboratório separado para migração do Active Directory para **Windows Server 2025**.

```mermaid
flowchart TD

    INTERNET["Internet"]
    ROUTER["Router / Gateway"]
    LAN["Rede Homelab / LAN<br/>192.168.X.0/24"]

    INTERNET --> ROUTER
    ROUTER --> LAN

    subgraph PROXMOX["Ambiente Principal / Proxmox"]

        DC2008["DC2008<br/>Windows Server 2008 R2<br/>Active Directory / DNS"]

        WIN10["WIN10-01<br/>Windows 10<br/>Endpoint Corporativo"]

        LINUX["LINUX-01<br/>Linux Server<br/>SSH / Logs / Serviços"]

    end

    subgraph SOC["Notebook SOC"]

        WAZUH["WAZUH-01<br/>Wazuh Server<br/>SIEM / Detection"]

        SPLUNK["SPLUNK-01<br/>Splunk Server<br/>SIEM / SPL / Correlation"]

    end

    subgraph ATTACK["Attack Simulation"]

        KALI["KALI-01<br/>Kali Linux<br/>Simulações Controladas"]

    end

    ANALYST["SOC Analyst N1<br/>Triage<br/>Investigation<br/>Correlation<br/>MITRE ATT&CK<br/>Incident Report"]

    LAN --> PROXMOX
    LAN --> SOC
    LAN --> ATTACK

    WIN10 -.->|"DNS / Kerberos / LDAP"| DC2008

    DC2008 -->|"Wazuh Agent<br/>Windows Event Logs"| WAZUH
    DC2008 -->|"Splunk Universal Forwarder<br/>Windows Event Logs"| SPLUNK

    WIN10 -->|"Wazuh Agent + Sysmon<br/>Windows Event Logs"| WAZUH
    WIN10 -->|"Splunk Universal Forwarder<br/>Windows Event Logs + Sysmon"| SPLUNK

    LINUX -->|"Wazuh Agent<br/>Syslog / auth.log / SSH"| WAZUH
    LINUX -->|"Splunk Forwarder<br/>Linux Logs"| SPLUNK

    KALI -.->|"Simulação controlada"| WIN10
    KALI -.->|"Simulação controlada"| DC2008
    KALI -.->|"Simulação controlada"| LINUX

    WAZUH -->|"Alerts"| ANALYST
    SPLUNK -->|"Search / Correlation"| ANALYST
```

---

## Visão lógica do ambiente

```text
                         INTERNET
                            │
                            ▼
                     ROUTER / GATEWAY
                            │
                            ▼
                    REDE HOMELAB / LAN
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
       PROXMOX          NOTEBOOK SOC       KALI-01
          │                 │                 │
   ┌──────┼──────┐     ┌────┴────┐           │
   │      │      │     │         │           │
DC2008 WIN10  LINUX  WAZUH     SPLUNK        │
   ▲      │      │     ▲         ▲           │
   │      │      │     │         │           │
   │      ├──────┼─────┘         │           │
   │      │      └───────────────┤           │
   │      └──────────────────────┘           │
   │                                         │
   └──── DNS / Kerberos / LDAP ──────────────┘
```

---

# Active Directory

O servidor:

```text
DC2008
Windows Server 2008 R2
```

será inicialmente responsável por:

* Active Directory Domain Services;
* DNS;
* autenticação;
* Kerberos;
* NTLM;
* LDAP;
* usuários;
* grupos;
* OUs;
* Group Policy;
* auditoria de segurança.

O Windows 10 utilizará o DC2008 para serviços de domínio.

Fluxo:

```text
WIN10-01
    │
    ├── DNS
    ├── Kerberos
    ├── LDAP
    └── Group Policy
         │
         ▼
       DC2008
```

---

# Windows Endpoint

O endpoint:

```text
WIN10-01
```

será utilizado para gerar telemetria relacionada a:

* logon;
* falhas de autenticação;
* execução de processos;
* PowerShell;
* conexões de rede;
* alterações em arquivos;
* consultas DNS;
* atividades de usuários.

Componentes de monitoramento:

```text
Windows Event Logs
+
Sysmon
+
Wazuh Agent
+
Splunk Universal Forwarder
```

---

# Fluxo para o Wazuh

```text
DC2008
   │
Windows Event Logs
   │
Wazuh Agent
   │
   ▼
WAZUH-01
```

No Windows 10:

```text
WIN10-01
   │
Windows Event Logs
+
Sysmon
   │
Wazuh Agent
   │
   ▼
WAZUH-01
```

No Linux:

```text
LINUX-01
   │
Syslog
auth.log
SSH
   │
Wazuh Agent
   │
   ▼
WAZUH-01
```

---

# Fluxo para o Splunk

```text
DC2008
   │
Windows Event Logs
   │
Splunk Universal Forwarder
   │
   ▼
SPLUNK-01
```

No Windows 10:

```text
WIN10-01
   │
Windows Event Logs
+
Sysmon
   │
Splunk Universal Forwarder
   │
   ▼
SPLUNK-01
```

No Linux:

```text
LINUX-01
   │
Linux Logs
   │
Splunk Forwarder
   │
   ▼
SPLUNK-01
```

---

# Fluxo SOC

O fluxo operacional do laboratório será:

```text
Endpoint / Servidor
        ↓
Telemetria
        ↓
Windows Event Logs
Sysmon
Linux Logs
        ↓
Wazuh / Splunk
        ↓
Alert
        ↓
Triage
        ↓
Investigation
        ↓
Correlation
        ↓
MITRE ATT&CK
        ↓
Incident Report
```

---

# Simulação controlada

A máquina:

```text
KALI-01
```

será utilizada exclusivamente dentro do laboratório.

Ela poderá gerar atividades controladas contra:

```text
WIN10-01
DC2008
LINUX-01
```

O objetivo será observar:

```text
atividade
   ↓
evento
   ↓
telemetria
   ↓
SIEM
   ↓
alerta
   ↓
investigação
```

---

# Sincronização de horário

Todos os hosts do laboratório deverão permanecer com os relógios sincronizados.

```text
DC2008
WIN10-01
LINUX-01
WAZUH-01
SPLUNK-01
KALI-01
```

A sincronização de horário será importante para:

* criação de timelines;
* correlação entre diferentes fontes;
* investigação de autenticação;
* comparação entre Wazuh e Splunk;
* análise de eventos antes e depois de um alerta.

O NTP não é representado com conexões individuais no diagrama para evitar poluição visual.

---

# Fontes de telemetria

## Windows

* Windows Security Event Logs
* System Logs
* Sysmon
* PowerShell Logging
* Active Directory Events
* Authentication Events

## Linux

* Syslog
* Authentication Logs
* SSH Logs
* systemd / journalctl

---

# Principais Windows Event IDs

| Event ID | Evento                          |
| -------- | ------------------------------- |
| 4624     | Successful Logon                |
| 4625     | Failed Logon                    |
| 4672     | Special Privileges Assigned     |
| 4688     | Process Creation                |
| 4720     | User Account Created            |
| 4728     | User Added to Global Group      |
| 4732     | User Added to Local Group       |
| 4740     | Account Locked                  |
| 4768     | Kerberos TGT Requested          |
| 4769     | Kerberos Service Ticket         |
| 4771     | Kerberos Authentication Failure |
| 1102     | Audit Log Cleared               |

---

# Principais Sysmon Events

| Sysmon ID | Evento             |
| --------- | ------------------ |
| 1         | Process Creation   |
| 3         | Network Connection |
| 10        | Process Access     |
| 11        | File Create        |
| 13        | Registry Value Set |
| 22        | DNS Query          |

---

# Ambiente SOC

## Wazuh

Será utilizado para:

* coleta de eventos;
* regras;
* alertas;
* análise de segurança;
* File Integrity Monitoring;
* monitoramento de endpoints.

## Splunk

Será utilizado para:

* ingestão de eventos;
* pesquisas SPL;
* criação de dashboards;
* correlação;
* investigação;
* criação de alertas.

---

# Atuação do SOC Analyst N1

O analista deverá executar:

```text
ALERT
  ↓
TRIAGE
  ↓
VALIDATION
  ↓
PIVOT EVENT
  ↓
HOST / USER / IP / PROCESS
  ↓
TIMELINE
  ↓
CORRELATION
  ↓
MITRE ATT&CK
  ↓
SEVERITY
  ↓
TRUE POSITIVE / FALSE POSITIVE
  ↓
CLOSE / ESCALATE
  ↓
INCIDENT REPORT
```

---

# Fase futura — Active Directory Migration Lab

O Windows Server 2025 **não faz parte da arquitetura atual**.

Ele será utilizado posteriormente em um laboratório específico:

```text
Windows Server 2008 R2
        │
        │ Active Directory Migration
        ▼
Windows Server 2025
```

Esse projeto futuro estudará:

* preparação do ambiente legado;
* análise de DNS;
* FSMO Roles;
* replicação;
* migração do Active Directory;
* usuários e grupos;
* Group Policies;
* validação pós-migração;
* auditoria;
* hardening;
* comparação entre ambiente legado e moderno.

O laboratório de migração será documentado separadamente para manter a arquitetura atual simples e coerente com o ambiente realmente utilizado.

