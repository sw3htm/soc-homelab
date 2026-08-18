# Decisiones técnicas

Registro de decisiones tomadas durante la construcción del lab y por qué.

## Construcción incremental, no todo de una vez
Se instala y verifica una capa a la vez (infraestructura → telemetría de endpoint → Wazuh → ataques controlados → Splunk → Suricata/Zeek). Evita tener un lab con muchas piezas a medio configurar y sin poder diagnosticar dónde está el problema.

## Red aislada sin gateway ni DNS
El lab no necesita salir a Internet de forma permanente ni resolver nombres — solo que las 3 VMs se vean entre sí. Reduce superficie de exposición y mantiene el entorno predecible.

## Internet solo temporal (segundo adaptador NAT)
Se conecta un adaptador NAT únicamente para actualizar/descargar paquetes, y se desconecta después. Mantiene el lab aislado el resto del tiempo, más parecido a un entorno de producción segmentado.

## Disco de Ubuntu Server: 40 GB (no 80 GB)
Se decidió reducir el disco inicialmente sugerido porque 40 GB es suficiente para arrancar el stack de Wazuh. Pendiente de vigilar el consumo una vez que Wazuh empiece a almacenar logs de forma continua.

## LVM sí, LUKS no
Se usó LVM (`ubuntu-vg` / `ubuntu-lv`) para tener flexibilidad de redimensionar volúmenes más adelante si el disco se queda corto. No se usó encriptación LUKS — no es un requisito para un lab local sin datos sensibles de terceros.

## Administración con `sudo`, no con `root` directo
Práctica estándar de menor privilegio, incluso en un entorno de laboratorio.

## Wazuh antes que Splunk/Suricata/Zeek
Se decidió no instalar todo el stack de detección de una vez. Regla acordada: primero **Ubuntu networking → SSH → Wazuh → Windows Agent → Telemetry → Detection**, y solo una vez que esa cadena funcione, se amplía con Splunk y luego Suricata/Zeek.
