---
tipo: fuente
autor: "VulnHub"
url: "https://www.vulnhub.com/entry/darkhole-1,724/"
formato: máquina
leido: 
aliases:
  - VulnHub DarkHole 1
  - DarkHole 1
tags:
  - dominio/web
  - plataforma/linux
---

# @vulnhub-darkhole1

## De qué va

Máquina **DarkHole 1** de VulnHub (Linux, Fácil). Cadena **web → root**: un **IDOR/contaminación de parámetros** cambia la pass del admin, un **upload** evadido da shell, y dos privescs: **SUID con PATH hijack** y **sudo python editable**.

## Cadena en una línea

`register.php` → al editar perfil, el param `id` es manipulable → **IDOR/param pollution**: cambio la pass de `id=1` (admin) → panel admin → **upload** acepta solo imágenes por extensión → subo `.phtml` → `www-data` → SUID `toto` llama `id` relativo → **PATH hijacking** → user `john` → `password` + `sudo python3 /home/john/file.py` (editable) → `root`.

## Foothold — IDOR → upload bypass

> **Técnica:** [[MOC - IDOR]] · [[IDOR - contaminación de parámetros]] · [[MOC - File upload]] · [[File upload bypass - matriz de referencia]] (extensiones alternativas)
>
> 1. Registro un user; al actualizar info, el param GET `id` no está restringido → mando `id=1` → cambio la pass del **admin**.
> 2. Panel admin: el upload valida **solo por extensión** (acepta imágenes). Subo `shell.phtml` (Apache lo ejecuta como PHP) a `/upload`.
> 3. **Confirma:** reverse shell `www-data`.

^foothold

## Lateral — SUID PATH hijacking

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] (SUID) · [[PATH hijacking]]
>
> 1. `find / -perm -4000` → `/home/john/toto` (SUID de `john`) llama `id` por **ruta relativa**.
> 2. `echo -e '#!/bin/bash\nbash' > /tmp/id; chmod 777 /tmp/id; export PATH=/tmp:$PATH; /home/john/toto` → shell `john`.
> 3. **Confirma:** `whoami` → `john`; `user.txt`.

^lateral

## Root — sudo python editable

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] (sudo) · [[Sudo - script editable como root]]
>
> 1. `sudo -l` → `john` corre `/usr/bin/python3 /home/john/file.py` como root; `file.py` es **editable**.
> 2. `echo 'import os; os.system("/bin/bash")' >> file.py; sudo -u root python3 /home/john/file.py`.
> 3. **Confirma:** shell root; `root.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[IDOR - contaminación de parámetros]] · [[PATH hijacking]] · [[File upload bypass - matriz de referencia]] (`probado:` → fecha real **solo si lo corrí**, `contexto: vulnhub-darkhole1`)
- [ ] Candidato a fila de matriz (`[[File upload bypass - matriz de referencia]]`): **`.phtml`** como extensión ejecutable alterna cuando `.php` está bloqueado.
- [ ] Candidato a fila de matriz (`[[Enumeración de privesc Linux - matriz de referencia]]`): **sudo sobre script editable** (patrón recurrente, comparte con [[@vulnhub-corrosion2]] module hijack).

## Notas

Encadena cuatro clásicos: **IDOR** (cambiar pass de `id=1`), **upload bypass** (`.phtml`), **SUID PATH hijack** (`id` relativo) y **sudo script editable**. Los últimos tres son filas directas de las matrices de privesc Linux y upload bypass.
