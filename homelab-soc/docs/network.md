# Diseño de red

## Red del laboratorio

- Subred: `10.10.10.0/24`
- Sin gateway (las máquinas solo necesitan comunicarse entre sí)
- Sin DNS (no se necesita resolución de nombres dentro del lab)
- Red virtual aislada en VMware (equivalente a Internal/Host-only network)

## IPs reservadas

| Máquina | IP | Interfaz |
|---|---|---|
| Windows 10 | 10.10.10.10/24 | — |
| Ubuntu Server | 10.10.10.20/24 | `ens33` |
| Kali Linux | 10.10.10.30/24 | `eth0` |

## Internet temporal

Como la red principal está aislada a propósito, se usa un segundo adaptador cuando se necesita descargar paquetes/herramientas:

```
Adapter 1 → VMnet2 / SOC Network → 10.10.10.0/24   (permanente)
Adapter 2 → NAT → Internet                          (temporal, solo cuando se necesita)
```

Una vez terminada la instalación/actualización, el Adapter 2 se desconecta para que el laboratorio vuelva a estar completamente aislado.

## Problemas resueltos

### Kali — interfaz `eth0` en estado `unmanaged`

Causa: `/etc/NetworkManager/NetworkManager.conf` tenía `managed=false`.

Solución: cambiar a `managed=true` y reiniciar NetworkManager. Luego se configuró `10.10.10.30/24` y se verificó conectividad.

### Ubuntu — configuración de red pendiente de verificación

Comandos usados para confirmar que la instalación quedó correcta (y no con una IP residual tipo `192.168.126.x` de instalación/NAT):

```bash
ip addr
ip route
cat /etc/netplan/*.yaml
```

Se confirmó `ens33` con `10.10.10.20/24`, sin ruta default (coherente con la decisión de no usar gateway).
