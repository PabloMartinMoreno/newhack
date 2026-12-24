---
tipo: fuente
autor: "HackTheBox"
url: "https://app.hackthebox.com/machines/Keeper"
formato: máquina
leido: 
aliases:
  - HTB Keeper
  - Keeper
tags:
  - dominio/web
  - plataforma/linux
---

# @htb-keeper

## De qué va

Máquina **Keeper** de HackTheBox (Linux, Fácil, retirada). Cadena **web → root**: credenciales por defecto en un **Request Tracker**, una pass en un campo de comentario, y el privesc es **CVE-2023-32784** (recuperar la master password de KeePass desde un volcado de memoria) + convertir una clave **PuTTY** a OpenSSH.

## Cadena en una línea

`nmap` (22, 80) → `tickets.keeper.htb` corre **Request Tracker** → **default creds `root:password`** → el comentario del usuario `lnorgaard` trae `Welcome2023!` → `ssh lnorgaard` → en su home, `RT30000.zip` con `KeePassDumpFull.dmp` + `passcodes.kdbx` → **CVE-2023-32784** recupera la master (`rødgrød med fløde`) → la base tiene la **clave SSH de root en formato PuTTY** → `puttygen` la pasa a OpenSSH → `ssh root`.

## Foothold — Request Tracker default creds

> **Técnica:** [[MOC - Reconocimiento web]] · [[Búsqueda de credenciales en Linux - matriz de referencia]]
>
> 1. El 80 enlaza `tickets.keeper.htb` → **Request Tracker (RT)**. Las **default creds `root:password`** entran al panel.
> 2. En *Admin → Users*, el usuario `lnorgaard` tiene su pass en el **campo de comentario**: `Welcome2023!`.
> 3. **Confirma:** `ssh lnorgaard@<IP>`; `user.txt`.

^foothold

## Root — KeePass CVE-2023-32784 + clave PuTTY

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] · [[CVE-2023-32784 - KeePass master password en memoria]] · [[Cracking offline - matriz de referencia]]
>
> 1. En el home hay `RT30000.zip` → `passcodes.kdbx` (base KeePass) + `KeePassDumpFull.dmp` (volcado de memoria del proceso KeePass).
> 2. **CVE-2023-32784:** por cada carácter tecleado en la master, KeePass deja una cadena residual en memoria (`•a`, `••s`, …). La PoC (`keepass-password-dumper`) reconstruye la pass más probable: sugiere `dgrød med fløde`, que corregido es **`rødgrød med fløde`**.
> 3. Abro la `.kdbx` con esa master (keepassxc/kpcli) → la entrada de `root` tiene una **clave SSH privada en formato PuTTY**. La convierto:
>    ```bash
>    puttygen ssh_key_file -O private-openssh -o id_rsa
>    chmod 600 id_rsa
>    ```
> 4. **Confirma:** `ssh root@<IP> -i id_rsa`; `root.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[Búsqueda de credenciales en Linux - matriz de referencia]] (default creds + campos de comentario) · [[Enumeración de privesc Linux - matriz de referencia]] (`probado:` → fecha real **solo si lo corrí**, `contexto: htb-keeper`)
- [ ] Candidato a zettel: **CVE-2023-32784** — recuperación de la master password de KeePass ≤2.53 desde un dump de memoria por cadenas residuales. Enlace naranja arriba.
- [ ] Candidato a fila de matriz: **conversión de clave PuTTY (`.ppk`) a OpenSSH** con `puttygen -O private-openssh` como paso de uso de loot.

## Notas

Keeper es puro **credential hunting**: default creds del RT, pass en un comentario, y un volcado de KeePass que alguien dejó en el home. La única "técnica" es CVE-2023-32784, y la trampa final es el **formato PuTTY de la clave** — hay que convertirla antes de que SSH la acepte.
