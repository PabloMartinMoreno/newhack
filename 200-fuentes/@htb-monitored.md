---
tipo: fuente
autor: "HackTheBox"
url: "https://app.hackthebox.com/machines/Monitored"
formato: máquina
leido: 
aliases:
  - HTB Monitored
  - Monitored
tags:
  - dominio/web
  - plataforma/linux
---

# @htb-monitored

## De qué va

Máquina **Monitored** de HackTheBox (Linux, Media, retirada). Cadena **web → root**: **SNMP** filtra credenciales de una cuenta deshabilitada, un **token de API** la revive, una **SQLi error-based** (CVE-2023-40931) saca la API key del admin, la API crea un admin y da RCE, y el privesc es un **symlink** sobre un script de sudo.

## Cadena en una línea

`nmap` → **Nagios XI** en `nagios.monitored.htb` → escaneo **UDP** descubre **161 (SNMP)** → `onesixtyone` + `snmpbulkwalk` filtran `svc:XjH7VCehowpR1xZB` (cuenta **deshabilitada**) → la API da un **token de sesión** que la revive → **SQLi error-based** en `banner_message-ajaxhelper.php` (**CVE-2023-40931**, `extractvalue`) → API key de `nagiosadmin` → la API crea un admin (`v:123456`) → **RCE** por un *Core Config Manager command* → shell `nagios` → `sudo getprofile.sh` sigue un **symlink** a `/root/.ssh/id_rsa` → `ssh root`.

## Reconocimiento — SNMP

> **Técnica:** [[MOC - Servicios de red]] · [[Escaneo - sondeo de puertos UDP]] · [[SNMP - matriz de referencia]]
>
> 1. TCP → Nagios XI (HTTPS). Como no hay creds ni versión, escaneo **UDP** → **123 (NTP)** y **161 (SNMP)**.
> 2. `onesixtyone` encuentra la community string `public`; `snmpbulkwalk -v2c -c public` vuelca procesos y filtra creds de un script: `svc:XjH7VCehowpR1xZB`. Pero la cuenta `svc` está **deshabilitada** en la web.

^recon

## Foothold — token de API, SQLi y RCE

> **Técnica:** [[MOC - SQL injection]] · [[SQLi - canal basado en errores]] · [[SQLi error-based - matriz de referencia]] · [[sqlmap]] · [[Shell - conexión reversa]]
>
> 1. El endpoint `/api/v1/authenticate` devuelve un **token de sesión** aunque la cuenta esté deshabilitada → `login.php?token=<token>` entra al dashboard como `svc`.
> 2. Versión **Nagios XI 5.11.0** → **CVE-2023-40931**: SQLi error-based en `banner_message-ajaxhelper.php` (`action=acknowledge_banner_message&id=`). Con `extractvalue` saco la **API key** de `nagiosadmin`:
>    ```sql
>    id=3 and extractvalue(1, concat(0x0a,(select substring(api_key,1,20) from nagiosxi.xi_users limit 0,1)))-- -
>    ```
>    (o `sqlmap -p id --dump` sobre `xi_users`).
> 3. Con la API key, la API crea un admin: `.../api/v1/system/user?apikey=...` con `auth_level=admin` → login `v:123456`.
> 4. **RCE:** *Configure → Core Config Manager → Commands* → comando nuevo con una reverse shell → *Run check command* sobre `localhost`.
> 5. **Confirma:** shell como `nagios`; `user.txt`.

^foothold

## Root — symlink sobre script de sudo

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] (sudo)
>
> 1. `sudo -l` → `NOPASSWD: /usr/local/nagiosxi/scripts/components/getprofile.sh`. El script copia `tail -100` de `/usr/local/nagiosxi/tmp/phpmailer.log` (dir escribible por mí) a un perfil, **sin validar la ruta**.
> 2. Reemplazo `phpmailer.log` por un **symlink** a la clave de root:
>    ```bash
>    ln -s /root/.ssh/id_rsa /usr/local/nagiosxi/tmp/phpmailer.log
>    sudo /usr/local/nagiosxi/scripts/components/getprofile.sh 1
>    # leo la clave del profile.zip generado
>    ```
> 3. **Confirma:** `ssh root@nagios.monitored.htb -i id_rsa_root` (`PermitRootLogin prohibit-password` permite clave); `root.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[SNMP - matriz de referencia]] · [[SQLi - canal basado en errores]] · [[SQLi error-based - matriz de referencia]] · [[Enumeración de privesc Linux - matriz de referencia]] (`probado:` → fecha real **solo si lo corrí**, `contexto: htb-monitored`)
- [ ] Candidato a fila de matriz (`[[SNMP - matriz de referencia]]`): **SNMP como fuente de credenciales** (`snmpbulkwalk` vuelca argumentos de procesos con passwords).
- [ ] Candidato a zettel: **script privilegiado que lee un archivo de ruta controlada → symlink a archivo sensible** (recurre con `[[@htb-linkvortex]]`).

## Notas

Cadena de cuatro saltos web antes del root: **SNMP filtra, el token revive la cuenta, la SQLi roba la API key, la API crea el admin**. Lección transferible: SNMP con community `public` suele volcar **líneas de comando completas** de procesos — passwords incluidas. El privesc es el patrón symlink: un script de sudo que lee un archivo cuya ruta controlás.
