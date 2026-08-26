# SOC N1 Homelab — Architecture Overview

## 1. Objetivo

Este laboratório foi desenvolvido para estudo prático das atividades executadas por um analista SOC N1 / Blue Team.

O ambiente será utilizado para estudar:

- Active Directory
- Windows Server
- Windows Event Logs
- Sysmon
- Linux
- Wazuh
- Splunk
- SPL
- MITRE ATT&CK
- Detecção de ameaças
- Triage
- Investigação de incidentes
- Correlação de eventos
- Incident Response

---

## 2. Arquitetura do Homelab

O laboratório é composto por sistemas Windows, Linux e ferramentas SIEM distribuídas entre diferentes hosts físicos.

### Ambiente principal

| Host | Sistema | Função |
|---|---|---|
| DC2008 | Windows Server 2008 R2 | Active Directory legado |
| WIN10-01 | Windows 10 | Endpoint integrado ao domínio |
| LINUX-01 | Linux Server | Servidor Linux e geração de logs |
| DC2025 | Windows Server 2025 | Active Directory moderno — planejado |

---

## 3. Infraestrutura SOC

O ambiente de monitoramento possui:

| Host | Tecnologia | Função |
|---|---|---|
| WAZUH-01 | Wazuh | Coleta, análise e geração de alertas |
| SPLUNK-01 | Splunk | SIEM, pesquisas SPL, dashboards e correlação |

---

## 4. Máquina de Simulação

| Host | Sistema | Função |
|---|---|---|
| KALI-01 | Kali Linux | Simulações controladas de atividades de segurança |

A máquina Kali será utilizada exclusivamente dentro do ambiente de laboratório.

---

## 5. Fluxo de Telemetria

O fluxo principal do laboratório será:

Windows / Linux
↓
Logs
↓
Wazuh / Splunk
↓
Detecção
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

---

## 6. Telemetria Windows

Os sistemas Windows serão configurados para gerar e enviar:

- Windows Security Event Logs
- Sysmon Events
- PowerShell Logs
- Authentication Logs
- Active Directory Events

Principais eventos que serão estudados:

| Event ID | Evento |
|---|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4672 | Special Privileges Assigned |
| 4688 | Process Creation |
| 4720 | User Account Created |
| 4728 | User Added to Global Group |
| 4732 | User Added to Local Group |
| 4740 | Account Locked |
| 4768 | Kerberos TGT Requested |
| 4769 | Kerberos Service Ticket |
| 4771 | Kerberos Authentication Failure |
| 1102 | Audit Log Cleared |

---

## 7. Sysmon

O Sysmon será utilizado para aumentar a visibilidade dos endpoints Windows.

Eventos prioritários:

- Event ID 1 — Process Creation
- Event ID 3 — Network Connection
- Event ID 10 — Process Access
- Event ID 11 — File Create
- Event ID 13 — Registry Value Set
- Event ID 22 — DNS Query

---

## 8. Fluxo de investigação

Cada cenário deverá seguir o processo:

1. Gerar atividade no laboratório
2. Coletar os eventos
3. Localizar o alerta
4. Identificar o evento pivô
5. Identificar usuário
6. Identificar host
7. Identificar IP de origem
8. Analisar processos
9. Criar timeline
10. Correlacionar eventos
11. Mapear no MITRE ATT&CK
12. Determinar severidade
13. Classificar como True Positive ou False Positive
14. Documentar
15. Fechar ou escalar o incidente

---

## 9. Cenários planejados

### Brute Force Investigation

Fluxo esperado:

4625
↓
4625
↓
4625
↓
4624
↓
Investigação
↓
MITRE ATT&CK T1110

### Suspicious User Creation

Fluxo esperado:

4720
↓
4728 / 4732
↓
4624
↓
4688
↓
Investigação

### Suspicious PowerShell

Fluxo esperado:

4688 / Sysmon Event ID 1
↓
PowerShell Event ID 4104
↓
Sysmon Event ID 3
↓
Correlação
↓
Investigação

---

## 10. Objetivo profissional

Este projeto faz parte da preparação prática para atuação como:

**SOC Analyst N1 / Blue Team Analyst**

O objetivo é desenvolver capacidade de:

- analisar alertas;
- investigar eventos;
- utilizar SIEM;
- criar pesquisas SPL;
- correlacionar eventos;
- utilizar MITRE ATT&CK;
- documentar incidentes;
- decidir entre fechamento ou escalonamento.
