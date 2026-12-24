---
tipo: fuente
autor: "HackTheBox"
url: "https://app.hackthebox.com/starting-point"
formato: máquina
leido: 
aliases:
  - HTB Vaccine
  - Vaccine
tags:
  - dominio/web
  - plataforma/linux
---

# @htb-vaccine

## De qué va

Máquina **Vaccine** de HackTheBox (Starting Point, Linux, Fácil, retirada). Cadena **FTP → root** didáctica: un ZIP del FTP da un hash, un panel cae por **SQLi con `--os-shell`**, y el root es `sudo vi` (GTFOBins).

## Cadena en una línea

FTP anónimo → `backup.zip` (`zip2john` → `741852963`) → `index.php` con hash MD5 del admin (`qwerty789`) → login → `dashboard.php?search=` **SQLi** → `sqlmap --os-shell` → reverse shell → `dashboard.php` filtra `postgres:P@s5w0rd!` → `ssh postgres` → `sudo /bin/vi pg_hba.conf` → `:!bash` (GTFOBins) → `root`.

## Foothold — FTP, hashes y SQLi

> **Técnica:** [[MOC - Servicios de red]] · [[FTP - matriz de referencia]] · [[Cracking de hashes - matriz de referencia]] · [[MOC - SQL injection]] · [[sqlmap]]
>
> 1. FTP anónimo → `backup.zip`. `zip2john` + rockyou → `741852963`. Dentro, `index.php` tiene `admin` + hash **MD5** → `hashcat -m 0`/`john raw-md5` → `qwerty789`.
> 2. Login → panel de búsqueda. `dashboard.php?search=` es **SQLi**; `sqlmap -u ... --cookie=... --os-shell` da ejecución.
> 3. **Confirma:** mejoro a reverse shell + `script`/`pty`; `user.txt`.

^foothold

## Root — sudo vi (GTFOBins)

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] (sudo) · [[Reutilización de contraseñas]] · [[Sudo - abuso de binario permitido (GTFOBins)]]
>
> 1. `dashboard.php` tiene `postgres:P@s5w0rd!` → `ssh postgres` (shell estable).
> 2. `sudo -l` → `(ALL) /bin/vi /etc/postgresql/11/main/pg_hba.conf`.
> 3. `sudo vi ...` → `:set shell=/bin/bash` + `:shell` (o `:!bash`) → shell root.
> 4. **Confirma:** `root.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[Sudo - abuso de binario permitido (GTFOBins)]] · [[Reutilización de contraseñas]] (`probado:` → fecha real **solo si lo corrí**, `contexto: htb-vaccine`)
- [ ] Candidato a fila de matriz (`[[Enumeración de privesc Linux - matriz de referencia]]`): **`sudo vi`/editor → `:!bash`** (GTFOBins editores). Recurre en todo el set fácil.

## Notas

Box de Starting Point, 100% técnicas de libro: **FTP → zip crack → hash crack → SQLi `--os-shell` → sudo GTFOBins**. Valor de referencia: el patrón **`sudo <editor>`** (vi/vim/nano) siempre es root vía `:!bash` o equivalente — guardar en la matriz de privesc Linux.
