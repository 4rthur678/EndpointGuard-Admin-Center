<div align="center">

# 🛡️ EndpointGuard Admin Center + EDR

**Plataforma Local de Gestão de Endpoints, Hardening Windows 11 & Monitoramento Defensivo (SOC)**

`Python 3.14` • `FastAPI` • `PowerShell / WMI` • `Windows Defender ASR` • `SQLite`

</div>

---

## 🎥 Demonstração em Tempo Real
> Arraste aqui o seu arquivo de vídeo `.mp4` — o GitHub cria o player automaticamente nesta posição.
https://github.com/Arthur678/EndpointGuard-Admin-Center/releases/download/v1.0.0/EndpointGuardAdminCenter-DuckDuckGo2026-11-3020-35-59.mp4

---

## 📌 Sobre o Projeto
O **EndpointGuard Admin Center + EDR** é uma plataforma local desenvolvida para auditoria contínua de conformidade, endurecimento de sistema operacional (*Hardening*) e resposta ativa a incidentes em ambientes Windows, inspirada em arquiteturas corporativas de **Modern Workplace** e **Endpoint Detection & Response**.

> 🔒 **Nota sobre o Código-Fonte:** Por razões de segurança operacional e prevenção contra uso indevido de rotinas ofensivas/defensivas de baixo nível, o motor de execução completo é mantido em repositório privado. Este repositório apresenta a arquitetura, capacidades técnicas e demonstração funcional do sistema.

---

## ✨ Módulos Implementados

| Módulo | Capacidades Técnicas |
| :--- | :--- |
| **📊 Compliance & Posture Score** | Cálculo dinâmico de conformidade auditando Firewall, BitLocker, Tamper Protection e integridade do SO. |
| **⚙️ Configuration Profiles (ADMX)** | Motor de leitura e aplicação de diretivas via Registro do Windows (`PolicyManager` / `HKLM`) com backup automático. |
| **🛡️ Endpoint Security & ASR** | Gerenciamento de regras *Attack Surface Reduction* (ASR), AppLocker/WDAC, Credential Guard e perfis VPN. |
| **🚨 Threat Monitor (SOC & EDR)** | Monitoramento de logs do Defender/PowerShell, detecção de força bruta (`Event ID 4625`), análise de conexões TCP e contenção de processos/IPs. |
| **🔍 OSINT & Sanitização** | Verificação de exposição de credenciais (*k-Anonymity*) e higienização segura de rastros locais. |

---

## 🏗️ Fluxo de Arquitetura

```text
┌─────────────────────────┐      ┌──────────────────────────┐      ┌─────────────────────────────┐
│   Interface Web Dark    │ ───► │   API REST (FastAPI)     │ ───► │  Motor Windows (PowerShell) │
│   (Alpine.js / HTML5)   │ ◄─── │   (98 Endpoints Reais)   │ ◄─── │  WMI • Registry • Defender  │
└─────────────────────────┘      └──────────────────────────┘      └─────────────────────────────┘
                                              │
                                              ▼
                                 ┌──────────────────────────┐
                                 │  Persistência SQLite     │
                                 │  (Sessão & Auditoria)    │
                                 └──────────────────────────┘
```
