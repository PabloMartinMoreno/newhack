---
tipo: fuente
autor: "VulnHub"
url: "https://www.vulnhub.com/entry/aragog-102,201/"
formato: máquina
leido: 
aliases:
  - VulnHub Aragog
  - Aragog
tags:
  - dominio/web
  - plataforma/linux
---

# @vulnhub-aragog

## De qué va

Máquina **Aragog** de VulnHub (Linux, Fácil, temática Harry Potter). Cadena **web → root**: un plugin de WordPress con **upload arbitrario** da RCE, la BD da la pass del user, y el root es un **cron escribible**.

## Cadena en una línea

`gobuster` → vhost `wordpress.aragog.hogwarts/blog` → `wpscan` halla **wp-file-manager** vulnerable (upload arbitrario) → subo webshell → `hagrid98` → `wp-config.php`/`config-default.php` → MySQL → hash de `wp_users` → `john` → SSH → `/opt/backup.sh` (cron root) escribible → `chmod u+s /bin/bash` → `root`.

## Foothold — wp-file-manager upload

> **Técnica:** [[MOC - File upload]] · [[WordPress - enumeración con wpscan]] · [[WordPress - plugin vulnerable]]
>
> 1. Vhost `wordpress.aragog.hogwarts`; `wpscan --enumerate u,vp` (con API token) halla **wp-file-manager** con upload arbitrario (CVE).
> 2. El PoC sube `payload.php` (`system($_GET['cmd'])`) a `wp-content/plugins/wp-file-manager/lib/files/`.
> 3. **Confirma:** `?cmd=whoami` → reverse shell `hagrid98`; `user.txt`.

^foothold

## Lateral — creds de WordPress

> **Técnica:** [[Búsqueda de credenciales en Linux - matriz de referencia]] (wp-config) · [[Cracking offline - matriz de referencia]]
>
> 1. `config-default.php` (apuntado por `wp-config.php`) tiene las creds de MySQL. `select * from wp_users` → hash → `john` + rockyou.
> 2. **Confirma:** `ssh hagrid98@...` con la pass crackeada.

^lateral

## Root — cron script escribible

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] (cron)
>
> 1. `find / -user hagrid98` → `/opt/backup.sh` (hace `cp -r` a `/tmp/tmp_wp_uploads`, propiedad de root → corre por cron root) y es **escribible**.
> 2. `echo 'chmod u+s /bin/bash' >> /opt/backup.sh` → espero el cron → `bash -p`.
> 3. **Confirma:** shell root; `root.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[WordPress - plugin vulnerable]] · [[Enumeración de privesc Linux - matriz de referencia]] (`probado:` → fecha real **solo si lo corrí**, `contexto: vulnhub-aragog`)
- [ ] Candidato a fila de matriz (`[[Enumeración de privesc Linux - matriz de referencia]]`): **cron script escribible** (indicio: un archivo que "mío" produce salida propiedad de root → corre elevado).

## Notas

WordPress de libro: **wpscan → plugin vulnerable (wp-file-manager) → upload → cron escribible**. La pista del cron es el patrón recurrente: un archivo que podés editar cuyo efecto (dir/archivos root) delata que root lo ejecuta.
