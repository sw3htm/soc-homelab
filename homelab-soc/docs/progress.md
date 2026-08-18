# Bitácora de avance

## Fase 1 — Infraestructura ✅

- [x] VMware configurado
- [x] Red virtual aislada
- [x] Subred `10.10.10.0/24`
- [x] Kali, Ubuntu Server y Windows 10 desplegados
- [x] IPs asignadas (Kali `.30`, Ubuntu `.20`, Windows `.10`)
- [x] Conectividad Kali ↔ Ubuntu verificada
- [x] Problema de interfaz `eth0 unmanaged` en Kali resuelto (NetworkManager)
- [x] Instalación de Ubuntu completada (incluyendo resolución de un error de montaje de `/` durante el particionado con LVM)

## Fase 2 — Endpoint Telemetry (Windows) ✅

- [x] Process Creation Auditing habilitado
- [x] Event ID 4688 verificado
- [x] Sysmon instalado y verificado (Sysmon/Operational visible en Event Viewer)

## Fase 3 — Wazuh 🔄 En progreso

- [x] Red de Ubuntu Server verificada (`ens33`, `10.10.10.20/24`)
- [x] Adaptador NAT temporal conectado para acceso a Internet
- [x] Script `wazuh-install.sh` (v4.14) descargado
- [ ] **Primer intento de instalación (all-in-one, `-a`) falló en el componente Dashboard.** El script deshizo automáticamente Manager, Indexer y Filebeat tras el fallo (comportamiento esperado del instalador para no dejar el sistema a medias). Pendiente revisar `/var/log/wazuh-install.log` y `free -h` para identificar causa raíz — sospecha inicial: RAM ajustada (~6 GB asignados vs. ~8 GB recomendados oficialmente para all-in-one; el heap del Indexer se configura por defecto en 4 GB).
- [ ] Reintentar instalación tras diagnóstico
- [ ] Verificar acceso al Dashboard
- [ ] Instalar Wazuh Agent en Windows
- [ ] Confirmar que un evento generado en Windows aparece como alerta en el Dashboard

## Fase 4 — Ataques controlados desde Kali ⏳
Pendiente — se hará una vez que la cadena Windows → Wazuh esté funcionando end-to-end.

## Fase 5 — Splunk ⏳
Pendiente.

## Fase 6 — Suricata / Zeek ⏳
Pendiente.
