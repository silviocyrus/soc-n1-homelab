# SOC N1 Homelab

Laboratório pessoal desenvolvido para estudo de Blue Team, Security Operations Center e investigação de incidentes.

## Objetivo

Construir um ambiente corporativo simulado para estudar:

- Active Directory
- Windows Server
- Windows Event Logs
- Sysmon
- PowerShell Logging
- Linux
- Wazuh
- Splunk
- SPL
- MITRE ATT&CK
- Threat Detection
- Incident Investigation
- Incident Response

## Arquitetura

O laboratório utiliza:

- Windows Server 2008 R2
- Windows Server 2025
- Windows 10
- Linux Server
- Wazuh
- Splunk
- Kali Linux

## SIEM

As principais plataformas utilizadas são:

- Wazuh
- Splunk

## Telemetria

Coleta de:

- Windows Security Events
- Sysmon
- PowerShell Logs
- Linux Authentication Logs
- SSH Logs

## Projetos de investigação

### 1. Brute Force Detection

Análise de múltiplas falhas de autenticação utilizando Windows Event ID 4625.

### 2. Suspicious User Creation

Investigação de criação e alteração suspeita de usuários no Active Directory.

### 3. Suspicious PowerShell

Análise de execução suspeita de PowerShell utilizando Windows Event Logs, Sysmon e Splunk.

## MITRE ATT&CK

As investigações são relacionadas às técnicas do framework MITRE ATT&CK.

## Objetivo profissional

Utilizar o laboratório como ambiente de treinamento para desenvolvimento das competências necessárias para atuação como SOC Analyst N1.
