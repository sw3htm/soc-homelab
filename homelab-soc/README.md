# 🛡️ Homelab SOC
 
![Status](https://img.shields.io/badge/status-en%20progreso-yellow)
![Platform](https://img.shields.io/badge/platform-VMware-blue)
![Focus](https://img.shields.io/badge/focus-Blue%20Team%20%7C%20SOC-informational)
 
Laboratorio personal de ciberseguridad construido con VMware para practicar administración de sistemas, Blue Team, SOC Analyst, detección, monitoreo, threat hunting, análisis de logs e incident response — con generación posterior de ataques controlados desde Kali para observar cómo se detectan.
 
> **Objetivo:** no es solo "instalé Wazuh, Splunk y Suricata". La meta es poder demostrar el ciclo completo:
>
> **Generé una actividad → obtuve telemetría → detecté el comportamiento → investigué los logs → identifiqué los IOCs → clasifiqué el incidente → documenté la respuesta.**
 
---
 
## 📑 Índice
 
- [Arquitectura](#-arquitectura)
- [Estado actual](#-estado-actual)
- [Estructura del repo](#-estructura-del-repo)
- [Filosofía del laboratorio](#-filosofía-del-laboratorio)
---
 
## 🏗️ Arquitectura
 
```
                         SOC HOMELAB
                              │
                    10.10.10.0/24
                  Red virtual aislada (VMware)
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
          ▼                   ▼                   ▼
     Kali Linux          Ubuntu Server        Windows 10
    10.10.10.30          10.10.10.20         10.10.10.10
       🔴 Red Team        🔵 SOC / Monitoring    🟢 Endpoint
          │                   │                   │
          │                   ├── Wazuh Manager   ├── Windows Event Logs
          │                   ├── Wazuh Indexer   ├── Event ID 4688
          │                   ├── Wazuh Dashboard └── Sysmon
          │                   │
          │                   └── (futuro) Splunk
          │
          └── ataques/simulaciones controladas
```
 
📄 Detalle completo en [`docs/architecture.md`](docs/architecture.md).
 
---
 
## 📊 Estado actual
 
| Fase | Descripción | Estado |
|---|---|:---:|
| 1 | Infraestructura (VMs, red, IPs) | ✅ |
| 2 | Endpoint Telemetry (Sysmon, Event ID 4688) | ✅ |
| 3 | Wazuh (Manager / Indexer / Dashboard + Agent) | 🔄 |
| 4 | Ataques controlados desde Kali | ⏳ |
| 5 | Splunk | ⏳ |
| 6 | Suricata / Zeek | ⏳ |
 
📄 Bitácora detallada en [`docs/progress.md`](docs/progress.md).
 
---
 
## 📁 Estructura del repo
 
```
homelab-soc/
├── README.md
├── docs/
│   ├── architecture.md      # Arquitectura completa y componentes
│   ├── network.md           # Diseño de red, IPs, decisiones de aislamiento
│   ├── decisions.md         # Decisiones técnicas tomadas y por qué
│   └── progress.md          # Bitácora de avance por fases
├── configs/
│   ├── netplan/              # Configuración de red de Ubuntu Server
│   └── scripts/               # Notas y comandos usados (instalación Wazuh, etc.)
└── logs/
    └── troubleshooting-*.md  # Registro de problemas encontrados y su resolución
```
 
---
 
## 🧭 Filosofía del laboratorio
 
- **Construcción incremental** — no se instala todo de una vez, cada fase se verifica antes de avanzar.
- **Aislamiento por defecto** — no se deja Internet conectado permanentemente al lab; se usa un adaptador NAT temporal solo cuando se necesita descargar paquetes, y se desconecta después.
- **Documentar todo** — cada decisión y cada problema encontrado queda registrado, no solo el resultado final.
