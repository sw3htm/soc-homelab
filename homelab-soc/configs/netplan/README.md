# Netplan — Ubuntu Server

Coloca aquí el archivo real de configuración de red, copiado desde la VM con:

```bash
sudo cat /etc/netplan/*.yaml
```

Configuración esperada (ajusta el nombre del archivo `.yaml` al que exista realmente en tu VM):

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: no
      addresses:
        - 10.10.10.20/24
```

Sin `gateway4` ni `nameservers`, ya que la red del laboratorio es intencionalmente aislada (ver `docs/network.md`).
