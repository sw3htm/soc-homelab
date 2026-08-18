# Arquitectura

## Hardware físico (host)

- RAM: 16 GB
- Almacenamiento: 512 GB
- Virtualización: VMware

## Distribución de recursos por VM

| VM | RAM | CPU | Disco | IP |
|---|---|---|---|---|
| Windows 10 | 4 GB | 2 cores | 60 GB | 10.10.10.10/24 |
| Ubuntu Server (`soc-server`) | ~6 GB | 2–4 cores | 40 GB | 10.10.10.20/24 |
| Kali Linux | 4 GB | 2 cores | 50 GB | 10.10.10.30/24 |

## Rol de cada máquina

### Kali Linux — Red Team
Atacante controlado. Genera actividad ofensiva dentro del laboratorio (nunca contra sistemas externos): Nmap, port scanning, enumeration, SSH authentication attempts, actividad DNS, PowerShell-related activity, etc.

### Ubuntu Server — SOC / Monitoring
Aloja el stack de detección:
- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- (futuro) Splunk
- (futuro) Suricata / Zeek

Instalado con LVM (`ubuntu-vg` → `ubuntu-lv` → ext4 → `/`), sin LUKS. Se administra con `sudo`, no con `root` directo.

### Windows 10 — Endpoint
Fuente principal de telemetría de endpoint:
- Windows Security Logs
- Process Creation Auditing (Event ID 4688) — habilitado con `auditpol /set /subcategory:"Process Creation" /success:enable`
- Sysmon (Sysmon/Operational) — instalado y verificado

## Arquitectura objetivo (con Wazuh)

```
                       ┌──────────────────────┐
                       │      Kali Linux      │
                       │     10.10.10.30      │
                       │       Red Team        │
                       └──────────┬───────────┘
                                  │
                            ataques controlados
                                  │
                                  ▼
┌──────────────────────────────────────────────────────┐
│                 10.10.10.0/24                        │
│                                                        │
│  ┌──────────────────┐       ┌─────────────────────┐  │
│  │ Windows 10        │       │ Ubuntu Server        │  │
│  │ 10.10.10.10       │       │ 10.10.10.20          │  │
│  │                   │       │                       │  │
│  │ Sysmon            │──────►│ Wazuh Manager         │  │
│  │ Event Logs        │       │ Wazuh Indexer         │  │
│  │ Wazuh Agent       │       │ Wazuh Dashboard       │  │
│  └──────────────────┘       └──────────┬────────────┘  │
│                                        │               │
│                                        ▼               │
│                               ┌─────────────────┐      │
│                               │     Splunk       │      │
│                               │      SIEM         │      │
│                               └─────────────────┘      │
│                                                        │
│                    IDS / Network                       │
│              ┌────────────────────┐                    │
│              │ Suricata / Zeek     │                    │
│              └────────────────────┘                    │
└──────────────────────────────────────────────────────┘
```

## Cómo funciona Wazuh (conceptos)

```
Endpoint genera evento (ej: Windows crea un proceso)
        ↓
Agente lo captura y lo envía
        ↓
Manager lo recibe y lo compara contra reglas
        ↓
Si coincide con una regla → genera una ALERTA
        ↓
Indexer guarda el evento/alerta para poder buscarlo
        ↓
Dashboard lo muestra visualmente
```

- **Wazuh Agent**: se instala en cada endpoint a monitorear. Lee logs locales (Event Log, Sysmon) y los reenvía al Manager por el puerto 1514. No decide qué es malicioso, solo recolecta y entrega.
- **Wazuh Manager**: decodifica cada evento, lo compara contra reglas (`rules`) y genera alertas con nivel de severidad (0–15) cuando hay coincidencia. Aquí vive la lógica de detection engineering.
- **Wazuh Indexer**: basado en OpenSearch (fork de Elasticsearch). Almacena eventos y alertas de forma indexada para búsquedas rápidas — clave para threat hunting.
- **Wazuh Dashboard**: interfaz web (basada en OpenSearch Dashboards) para visualizar alertas, gráficos y gestionar agentes.

## Ciclo de práctica SOC objetivo

```
Attack → Telemetry → Detection → Alert → Triage → Investigation → IOC extraction → Classification → Response → Documentation
```
