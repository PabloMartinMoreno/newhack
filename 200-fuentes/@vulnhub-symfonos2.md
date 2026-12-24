---
tipo: fuente
autor: "VulnHub"
url: "https://www.vulnhub.com/entry/symfonos-2,331/"
formato: máquina
leido: 
aliases:
  - VulnHub Symfonos 2
  - Symfonos 2
tags:
  - dominio/web
  - plataforma/linux
---

# @vulnhub-symfonos2

## De qué va

Máquina **Symfonos 2** de VulnHub (Linux, Fácil). Cadena **servicios → root**: **ProFTPd mod_copy** roba `/etc/shadow`, un **LibreNMS** interno da el pivote por inyección de comandos, y el root es **sudo mysql**.

## Cadena en una línea

SMB `anonymous` → `log.txt` (user `aeolus`, backup `shadow.bak`) → **ProFTPd 1.3.5 mod_copy** (`site cpfr`/`cpto`, sin auth) → copio `shadow.bak` al share de Samba → lo bajo → `john` → `aeolus:sergioteamo` → SSH → puerto interno 8080 con **LibreNMS** → **local port forward** → **LibreNMS addhost command injection** (param `community`) → `cronus` → `sudo /usr/bin/mysql -e '\! /bin/sh'` → `root`.

## Foothold — ProFTPd mod_copy → shadow

> **Técnica:** [[SMB - matriz de referencia]] · [[ProFTPd mod_copy - copia sin autenticación]] · [[Cracking offline - matriz de referencia]]
>
> 1. SMB anónimo → `log.txt`: user `aeolus`, y `cat /etc/shadow > /var/backups/shadow.bak`.
> 2. **ProFTPd 1.3.5 mod_copy** (CVE-2015-3306): sin login, `site cpfr /var/backups/shadow.bak` + `site cpto /home/aeolus/share/x` → copio al share leíble por `anonymous`.
> 3. Lo bajo por SMB, `john` → `aeolus:sergioteamo`. `ssh aeolus@...`.
> 4. **Confirma:** shell `aeolus`; `user`.

^foothold

## Lateral — LibreNMS interno

> **Técnica:** [[Reenvío de puertos local y remoto]] · [[Command injection - canal directo]] · [[Escaneo - identificación de servicio y versión]]
>
> 1. `ss -nat` → `127.0.0.1:8080` (LibreNMS, inusual en loopback). `ssh -L 8080:localhost:8080 aeolus@...`.
> 2. Login LibreNMS (`aeolus:sergioteamo`) → **addhost command injection**: en `community` pongo `'$(...reverse shell...) #`, lo disparo en *devices → add → SNMP → run*.
> 3. **Confirma:** shell `cronus`.

^lateral

## Root — sudo mysql

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] (sudo) · [[Sudo - abuso de binario permitido (GTFOBins)]]
>
> 1. `sudo -l` → `cronus` corre `/usr/bin/mysql` como root.
> 2. `sudo /usr/bin/mysql -e '\! /bin/sh'`.
> 3. **Confirma:** shell root; `/root/proof.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[ProFTPd mod_copy - copia sin autenticación]] · [[Command injection - canal directo]] · [[Sudo - abuso de binario permitido (GTFOBins)]] (`probado:` → fecha real **solo si lo corrí**, `contexto: vulnhub-symfonos2`)
- [ ] Candidato a zettel: **ProFTPd mod_copy (CVE-2015-3306)** — `site cpfr`/`cpto` copia archivos **sin autenticación**; sirve para exfiltrar `/etc/shadow` o escribir webshells. Enlace naranja arriba.
- [ ] Candidato a fila de matriz (`[[Sudo - abuso de binario permitido (GTFOBins)]]`): **`mysql -e '\! sh'`** como escape de sudo.

## Notas

Tres eslabones de servicios. El foothold es **ProFTPd mod_copy**: `cpfr`/`cpto` mueven archivos sin login, así que robás el backup de `/etc/shadow`. El pivote repite el patrón **servicio interno → port forward → RCE** (cruza con [[@vulnhub-darkhole2]]). El root es `sudo mysql` → GTFOBins directo.
