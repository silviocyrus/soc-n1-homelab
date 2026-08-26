# Active Directory — Estrutura Inicial de OUs

## 1. Objetivo

Este documento registra a estrutura inicial do Active Directory utilizada no laboratório **SOC N1 Homelab**.

O ambiente foi criado utilizando **Windows Server 2008 R2** e será utilizado como base para estudos de:

* Active Directory Domain Services;
* usuários e grupos;
* Group Policy;
* autenticação;
* Windows Security Events;
* Sysmon;
* Wazuh;
* Splunk;
* investigação de incidentes.

---

## 2. Domínio

O domínio utilizado no laboratório é:

```text
contoso.local
```

---

## 3. Estrutura organizacional

Foi criada a OU principal:

```text
CONTOSO
```

Dentro dela foram criadas duas localidades:

```text
BHZ
NYC
```

Cada localidade possui a seguinte estrutura:

```text
CONTOSO
│
├── BHZ
│   ├── DESKTOPS
│   ├── GROUPS
│   ├── LAPTOPS
│   ├── POLICIES
│   ├── SERVERS
│   └── USERS
│
└── NYC
    ├── DESKTOPS
    ├── GROUPS
    ├── LAPTOPS
    ├── POLICIES
    ├── SERVERS
    └── USERS
```

---

## 4. Função das OUs

### USERS

Utilizada para armazenar contas de usuários.

### GROUPS

Utilizada para organizar grupos de segurança e distribuição.

### DESKTOPS

Destinada às estações Windows utilizadas no domínio.

### LAPTOPS

Destinada a notebooks pertencentes ao domínio.

### SERVERS

Destinada a servidores membros do domínio.

### POLICIES

Estrutura utilizada durante os estudos relacionados a Group Policy e aplicação de políticas específicas.

---

## 5. Usuários criados

Foram criados inicialmente **20 usuários de laboratório**.

### BHZ

```text
Usuario BHZ 01
Usuario BHZ 02
Usuario BHZ 03
Usuario BHZ 04
Usuario BHZ 05
Usuario BHZ 06
Usuario BHZ 07
Usuario BHZ 08
Usuario BHZ 09
Usuario BHZ 10
```

### NYC

```text
Usuario NYC 01
Usuario NYC 02
Usuario NYC 03
Usuario NYC 04
Usuario NYC 05
Usuario NYC 06
Usuario NYC 07
Usuario NYC 08
Usuario NYC 09
Usuario NYC 10
```

---

## 6. Objetivo para o SOC

Essa estrutura será utilizada posteriormente para gerar e investigar eventos relacionados a:

```text
4624 — Successful Logon
4625 — Failed Logon
4720 — User Account Created
4728 — User Added to Global Group
4732 — User Added to Local Group
4740 — Account Locked
4768 — Kerberos TGT Requested
4769 — Kerberos Service Ticket
4771 — Kerberos Authentication Failure
```

O objetivo é acompanhar o fluxo:

```text
Active Directory
        ↓
Atividade do usuário
        ↓
Windows Event Log
        ↓
Wazuh / Splunk
        ↓
Detecção
        ↓
Investigação SOC
```

---

## 7. Próximas etapas

As próximas atividades deste módulo serão:

1. criação e organização dos grupos;
2. associação dos usuários aos respectivos grupos;
3. ingresso do Windows 10 no domínio;
4. organização do endpoint na OU `DESKTOPS`;
5. configuração de Group Policies;
6. configuração de auditoria;
7. geração dos primeiros eventos de autenticação;
8. análise dos eventos 4624 e 4625;
9. envio dos logs para Wazuh;
10. ingestão dos logs no Splunk.

---

## 8. Evolução futura

O Windows Server 2008 R2 representa o ambiente legado deste projeto.

Posteriormente será criado um laboratório separado para estudar a migração:

```text
Windows Server 2008 R2
        ↓
Active Directory Migration
        ↓
Windows Server 2025
```

A documentação atual servirá como baseline do ambiente antes da migração.

## Evidências

### Estrutura de OUs

![Estrutura das OUs BHZ e NYC](screenshots/01-ou-structure-bhz-nyc.png)

### Usuários BHZ

![Usuários da localidade BHZ](screenshots/02-users-bhz.png)

### Usuários NYC

![Usuários da localidade NYC](screenshots/03-users-nyc.png)
