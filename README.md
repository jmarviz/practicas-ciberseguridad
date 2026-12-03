# Prácticas de ciberseguridad

Prácticas guiadas paso a paso, publicadas con GitHub Pages y ordenadas por categoría.

## Análisis de malware con ANY.RUN
- [Práctica 1. Análisis dinámico de malware con ANY.RUN](anyrun-malware/)
- [Práctica 2. Ransomware en ANY.RUN](ransomware-anyrun/)
- [Práctica 3. Infostealers en ANY.RUN](infostealer-anyrun/)

## Seguridad de redes con Cisco Packet Tracer
- [Práctica 4. ACLs extendidas y estándar en Packet Tracer](acls-packet-tracer/)

## Linux para seguridad
- [Práctica 5. Terminal de Linux: navegación, grep y tuberías](linux-terminal/)
- [Práctica 6. Linux: usuarios, grupos y permisos](linux-permisos/)
- [Práctica 7. Linux: procesos y red con ps, top, ss y netstat](linux-procesos-red/)
- [Práctica 8. Linux: logs, journalctl y auth.log](linux-logs/)
- [Práctica 9. Linux: endurecer una VM con ufw, SSH con clave y menos servicios](linux-endurecer/)
- [Práctica 12. Linux: expresiones regulares con grep, sed y awk](linux-regex/)

## Análisis de tráfico con Wireshark
- [Práctica 10. Wireshark: leer tráfico de red](wireshark-trafico/)

## Criptografía e integridad
- [Práctica 11. Hashes e integridad de ficheros](hashes-integridad/)

## Entorno de laboratorio
Las prácticas 1 a 3 solo necesitan un navegador y, como mucho, la cuenta gratuita de ANY.RUN (solo se leen informes públicos; no se sube ni se ejecuta nada). La 4 necesita Cisco Packet Tracer. Las prácticas 5 a 12 están pensadas para una VM Ubuntu o Debian limpia o para la VM de Cisco «Cybersecurity LabVM Workstation» (Ubuntu 22.04). Las prácticas 6, 7 y 8 traen avisos para esa VM (no es una máquina limpia y trae sus propios servicios), y las 9 y 10 una nota específica (instantánea «base-limpia», clon enlazado como cliente, Red NAT de VirtualBox y puertos 21 y 23 que ya escuchan). La 12 (expresiones regulares) no necesita red ni instalar nada: crea sus propios ficheros de ejemplo. Los pasos de VirtualBox incluyen su equivalente orientativo en VMware Workstation.

## Independencia
Cada práctica se hace sola, sin haber hecho ninguna otra. La 4 empieza con un proyecto nuevo y vacío de Packet Tracer. Las que usan una VM (5 a 12) parten de una Ubuntu o Debian recién instalada (instantánea «base-limpia»), instalan solo lo que necesitan y terminan con una limpieza.

## Cómo añadir una práctica nueva
1. Crea una carpeta con nombre en minúsculas, sin espacios ni tildes.
2. Mete dentro un archivo `index.html`.
3. Añade el enlace en el `index.html` de la raíz, dentro de su categoría (y actualiza los contadores del menú y de la sección; si la categoría es nueva, crea la sección y su enlace en el menú), y en este README.
