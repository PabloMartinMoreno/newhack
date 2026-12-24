---
tipo: fuente
autor: "HackTheBox"
url: "https://app.hackthebox.com/machines/ServMon"
formato: máquina
leido: 
aliases:
  - HTB ServMon
  - ServMon
tags:
  - dominio/web
  - plataforma/windows
---

# @htb-servmon

## De qué va

Máquina **ServMon** de HackTheBox (Windows, Media, retirada). Cadena **FTP → SYSTEM**: un FTP anónimo da pistas, un **LFI** de NVMS-1000 lee un `Passwords.txt`, y el privesc es **NSClient++** detrás de un `allowed_hosts` que se evade con un **túnel SSH**.

## Cadena en una línea

FTP anónimo → notas de `Nadine`/`Nathan` (hay un `Passwords.txt` en el escritorio de Nathan) → **NVMS-1000 LFI** (CVE-2019-20085) lee `/Users/Nathan/Desktop/Passwords.txt` → **password spray** SSH (users × passwords) → `nadine:L1k3B1gBut7s@W0rk` → `nsclient.ini` tiene la pass del panel + `allowed_hosts=127.0.0.1` → **túnel SSH** `-L 8443` → **NSClient++ external scripts** RCE → `SYSTEM`.

## Foothold — FTP, LFI y spray

> **Técnica:** [[MOC - Servicios de red]] · [[FTP - matriz de referencia]] · [[Path traversal - matriz de referencia]] · [[Autenticación - password spraying]]
>
> 1. FTP anónimo → `Confidential.txt` y `Notes to do.txt`: hay un `Passwords.txt` en el escritorio de Nathan, y users `Nadine`/`Nathan`.
> 2. Puerto 80 = **NVMS-1000**. CVE-2019-20085 (directory traversal/LFI):
>    ```http
>    GET /../../../../../../../../../../Users/Nathan/Desktop/Passwords.txt HTTP/1.1
>    ```
>    Devuelve una lista de 7 passwords.
> 3. **Spray** SSH: `nxc ssh ... -u users -p passwords --continue-on-success` → `nadine:L1k3B1gBut7s@W0rk`.
> 4. **Confirma:** `ssh nadine@...`; `user.txt`.

^foothold

## Root — túnel SSH + NSClient++ external scripts

> **Técnica:** [[Enumeración de privesc Windows - matriz de referencia]] · [[Reenvío de puertos local y remoto]] · [[NSClient++ - external scripts RCE]]
>
> 1. `nsclient.ini` tiene la pass del panel (`ew2x6SsGTxjRwXOT`) y `allowed_hosts = 127.0.0.1` → el 8443 solo es local.
> 2. Lo expongo con `ssh -L 8443:127.0.0.1:8443 nadine@...` y entro a `https://localhost:8443`.
> 3. **External scripts:** defino un script (`shell` → `C:\Temp\pwn.bat`) que lanza un payload (p.ej. `regsvcs.exe serv.dll`). `nadine` puede reiniciar `nscp` (`sc stop/start nscp`) para cargarlo; ejecuto `shell` desde la consola web.
> 4. **Confirma:** sesión `NT AUTHORITY\SYSTEM`; `root.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[Path traversal - matriz de referencia]] · [[Reenvío de puertos local y remoto]] · [[NSClient++ - external scripts RCE]] (`probado:` → fecha real **solo si lo corrí**, `contexto: htb-servmon`)
- [ ] Candidato a zettel: **NSClient++ external scripts** como RCE SYSTEM (requiere pass del panel + poder reiniciar el servicio). Enlace naranja arriba.
- [ ] Candidato a fila de matriz: **`allowed_hosts=127.0.0.1` evadido por túnel SSH local-forward** (patrón para cualquier panel ligado a localhost).

## Notas

Patrón "FTP filtra, LFI lee, spray entra, panel local escala". La lección transferible: un servicio **ligado a `127.0.0.1`** no es inaccesible si tenés SSH — un `-L` lo trae a tu máquina. NSClient++ con external scripts es RCE directo como SYSTEM porque el servicio corre elevado.
