# Notas — Instalación de Wazuh (all-in-one)

## Prerrequisitos
- Adaptador NAT temporal conectado (ver `docs/network.md`)
- Conectividad a Internet verificada:
```bash
ping -c 3 8.8.8.8
```
- Sistema actualizado:
```bash
sudo apt update && sudo apt upgrade -y
```

## Descarga del instalador
```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```
- `-s`: modo silencioso (sin barra de progreso)
- `-O`: guarda el archivo con su nombre original en el directorio actual (letra O mayúscula, no cero)

Verificar que se descargó:
```bash
ls -la
```

## Instalación all-in-one
```bash
sudo bash wazuh-install.sh -a
```
- `-a`: instala Manager + Indexer + Dashboard en la misma máquina
- Genera certificados TLS internos (CA propia) para que los componentes se comuniquen cifrados entre sí
- Al finalizar muestra las credenciales generadas (usuario `admin` + contraseña) — se muestran una sola vez, hay que guardarlas

## Diagnóstico en caso de fallo
Si algún componente falla, el script deshace automáticamente lo instalado hasta ese punto.

```bash
sudo tail -n 80 /var/log/wazuh-install.log
free -h
```

Ver causa y resolución en `../../logs/troubleshooting-wazuh-dashboard.md`.
