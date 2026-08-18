# Troubleshooting — Fallo en instalación del Wazuh Dashboard

## Fecha
2026-08-18

## Síntoma
Durante `sudo bash wazuh-install.sh -a`, la instalación avanzó correctamente por Filebeat y llegó al Dashboard:

```
INFO: --- Wazuh dashboard ---
INFO: Starting Wazuh dashboard installation.
ERROR: Wazuh dashboard installation failed.
INFO: --- Removing existing Wazuh installation ---
INFO: Removing Wazuh manager.
INFO: Wazuh manager removed.
INFO: Removing Wazuh indexer.
INFO: Wazuh indexer removed.
INFO: Removing Filebeat.
INFO: Filebeat removed.
INFO: Installation cleaned. Check the /var/log/wazuh-install.log file to learn more about the issue.
```

El script deshizo automáticamente Manager, Indexer y Filebeat tras el fallo — comportamiento esperado del instalador para no dejar un sistema a medias.

## Sospecha inicial
RAM ajustada: la VM tiene ~6 GB asignados; el instalador all-in-one recomienda oficialmente 8 GB, y por defecto configura el heap del Indexer (OpenSearch) en 4 GB.

## Diagnóstico pendiente
```bash
sudo tail -n 80 /var/log/wazuh-install.log
free -h
```

## Resolución
_Pendiente — completar una vez identificada la causa raíz._
