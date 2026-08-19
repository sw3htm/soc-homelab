# Homelab SOC

Laboratorio personal de ciberseguridad construido con VMware para practicar administración de sistemas, Blue Team, SOC Analyst, detección y monitoreo, threat hunting, análisis de logs e incident response — con generación posterior de ataques controlados desde Kali para observar cómo se detectan.

## Objetivo

No es solo "instalar herramientas". La meta es poder demostrar el ciclo completo:

> Generé una actividad → obtuve telemetría → detecté el comportamiento → investigué los logs → identifiqué los IOCs → clasifiqué el incidente → documenté la respuesta.

## Arquitectura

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
       Red Team          SOC / Monitoring       Endpoint
          │                   │                   │
          │                   ├── Wazuh Manager   ├── Windows Event Logs
          │                   ├── Wazuh Indexer   ├── Event ID 4688
          │                   ├── Wazuh Dashboard └── Sysmon
          │                   │
          │                   └── (futuro) Splunk
          │
          └── ataques/simulaciones controladas
```

Ver detalle completo en [`docs/architecture.md`](docs/architecture.md).

## Estado actual

| Fase | Estado |
|---|---|
| 1. Infraestructura (VMs, red, IPs) | ✅ Completa |
| 2. Endpoint Telemetry (Sysmon, Event ID 4688) | ✅ Completa |
| 3. Wazuh (Manager/Indexer/Dashboard + Agent) | 🔄 En progreso — primer intento de instalación falló en el Dashboard |
| 4. Ataques controlados desde Kali | ⏳ Pendiente |
| 5. Splunk | ⏳ Pendiente |
| 6. Suricata / Zeek | ⏳ Pendiente |

Ver detalle y bitácora en [`docs/progress.md`](docs/progress.md).

## Estructura del repo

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

## Filosofía del laboratorio

Construcción incremental: no se instala todo de una vez. Cada fase se verifica antes de avanzar a la siguiente. No se deja Internet conectado permanentemente al lab — se usa un adaptador NAT temporal solo cuando se necesita descargar paquetes, y se desconecta después.
