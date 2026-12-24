---
tipo: fuente
autor: "HackTheBox"
url: "https://app.hackthebox.com/machines/UpDown"
formato: máquina
leido: 
aliases:
  - HTB UpDown
  - UpDown
tags:
  - dominio/web
  - plataforma/linux
---

# @htb-updown

## De qué va

Máquina **UpDown** de HackTheBox (Linux, Fácil, retirada). Cadena **web → root** rica en bypasses: un **`.git`** expuesto filtra un header de acceso y el código, el RCE sale de **`phar://` + upload** evadiendo blacklists, y los dos privescs son **`input()` de Python 2** y **`easy_install`** (GTFOBins).

## Cadena en una línea

fuzz de vhost → `dev.siteisup.htb` (403) → `/dev/.git` expuesto → `git-dumper` → `.htaccess` pide header `Special-Dev: only4dev` → análisis del código: **LFI** (`preg_match` evitable con wrappers) + **upload** con blacklist que omite `.phar` → subo zip renombrado `.txt`, lo ejecuto con **`phar://`** → RCE → bypass de funciones deshabilitadas (`proc_open`) → `www-data` → SUID `siteisup` corre un script con **`input()` de Python 2** (eval) → `developer` → `sudo easy_install` (GTFOBins) → `root`.

## Foothold — .git, phar:// y bypass de funciones

> **Técnica:** [[Repositorio .git expuesto]] · [[Path traversal - matriz de referencia]] (wrappers PHP) · [[File upload bypass - matriz de referencia]] · [[PHP disable_functions - bypass]]
>
> 1. `dev.siteisup.htb` da 403. `/dev/.git` expuesto → `git-dumper`. El `.htaccess` filtrado pide header `Special-Dev: only4dev` (lo agrego en Burp).
> 2. Código: `index.php` hace `include($_GET['page'].".php")` con `preg_match` que bloquea `bin|usr|home|var|etc` pero **no wrappers**; `checker.php` sube con blacklist que **omite `.phar`**.
> 3. Subo `info.php` zippeado y renombrado `.txt`, lo ejecuto con `?page=phar://uploads/<md5>/info.txt/info` → RCE.
> 4. `phpinfo()` muestra `system`/`exec` deshabilitados; `dfunc-bypasser` halla **`proc_open`** libre → reverse shell.
> 5. **Confirma:** shell `www-data`.

^foothold

## Lateral — input() de Python 2

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] (SUID) · [[Python 2 input() - evaluación de código]]
>
> 1. `/home/developer/dev` tiene `siteisup` (**SUID** de `developer`) que corre `siteisup.py` (Python 2). `input()` en Python 2 = `eval(raw_input())`.
> 2. `./siteisup` → prompt → `__import__('os').system('/bin/bash')` → shell `developer`. Copio su `id_rsa` para SSH estable.
> 3. **Confirma:** `user.txt`.

^lateral

## Root — easy_install (GTFOBins)

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] (sudo) · [[Sudo - abuso de binario permitido (GTFOBins)]]
>
> 1. `sudo -l` → `(ALL) NOPASSWD: /usr/bin/easy_install`. No dropea privilegios al instalar desde un `setup.py`.
> 2. GTFOBins:
>    ```bash
>    TF=$(mktemp -d); echo "import os; os.execl('/bin/sh','sh','-c','sh <$(tty) >$(tty) 2>$(tty)')" > $TF/setup.py
>    sudo /usr/bin/easy_install $TF
>    ```
> 3. **Confirma:** shell `root`; `root.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[Repositorio .git expuesto]] · [[File upload bypass - matriz de referencia]] · [[PHP disable_functions - bypass]] · [[Sudo - abuso de binario permitido (GTFOBins)]] (`probado:` → fecha real **solo si lo corrí**, `contexto: htb-updown`)
- [ ] Candidato a fila de matriz (`[[Path traversal - matriz de referencia]]`): **wrapper `phar://` para ejecutar un archivo subido vía LFI** (evade blacklist de extensión y filtro de rutas).
- [ ] Candidato a zettel: **`input()` de Python 2 = eval** (SUID/script privilegiado que lo usa → RCE). Enlace naranja arriba.
- [ ] Candidato a zettel: **bypass de `disable_functions`** (`dfunc-bypasser` → `proc_open`/`popen`). Enlace naranja arriba.

## Notas

El box de bypasses encadenados: **header `.htaccess`, filtro de LFI, blacklist de upload, `disable_functions`** — cada filtro tiene su vuelta. La combinación estrella es **`.phar` + `phar://`**: subís un paquete con extensión permitida y lo ejecutás por el wrapper. Dos privescs clásicos: `input()` de Python 2 y `easy_install` de GTFOBins.
