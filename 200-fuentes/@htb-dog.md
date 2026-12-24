---
tipo: fuente
autor: "HackTheBox"
url: "https://app.hackthebox.com/machines/Dog"
formato: máquina
leido: 
aliases:
  - HTB Dog
  - Dog
tags:
  - dominio/web
  - plataforma/linux
---

# @htb-dog

## De qué va

Máquina **Dog** de HackTheBox (Linux, Fácil, retirada). Cadena **web → root**: un **`.git` expuesto** filtra credenciales hardcodeadas, que **reusadas** entran al **Backdrop CMS** como admin; de ahí RCE por **subida de módulo malicioso**, otro **reúso** hacia SSH, y un `sudo` sobre `bee` (CLI de Backdrop con `eval`) para root.

## Cadena en una línea

`nmap` detecta `/.git/` expuesto → **git-dumper** baja el código → `settings.php` tiene `mysql://root:BackDropJ2024DS2024@…` → enumeración de usuarios de Backdrop por **URL aliases** (`/?q=accounts/FUZZ`, 403 vs 404) → `john`, `tiffany` → **reúso** `tiffany:BackDropJ2024DS2024` como admin del CMS → **RCE autenticado** subiendo un módulo `.tar.gz` con webshell → shell `www-data` → **reúso** de la misma pass por SSH como `johncusack` → `sudo -l`: `/usr/local/bin/bee` → `bee eval` corre PHP como root → SUID bash.

## Reconocimiento

> **Técnica:** [[MOC - Reconocimiento web]] · [[Repositorio .git expuesto]]
>
> 1. `nmap -sCV -p-` → 22 y 80 (Apache, **Backdrop CMS**). El script `http-git` marca **`http://dog.htb/.git/` expuesto**.
> 2. **git-dumper** baja el repo completo; `git restore .` reconstruye los archivos.

^recon

## Foothold — creds en settings.php, enum de usuarios y RCE por módulo

> **Técnica:** [[Búsqueda de credenciales en Linux - matriz de referencia]] · [[Autenticación - enumeración de usuarios]] · [[Reutilización de contraseñas]] · [[File upload - bypass de validación]] · [[Webshell]]
>
> 1. En el código, `settings.php` trae creds de MySQL hardcodeadas: `root:BackDropJ2024DS2024` (MySQL no está expuesto, pero la pass sí sirve).
> 2. Falta el usuario. Backdrop permite **enumerar usuarios por URL aliases**: `/?q=accounts/<user>` responde **403** si existe, **404** si no. `ffuf -mc 403` → `john` y `tiffany`.
> 3. **Reúso:** `tiffany:BackDropJ2024DS2024` entra como **admin** del CMS.
> 4. **RCE autenticado:** Backdrop 1.27.1 deja subir un módulo `.tar.gz` sin validar su contenido. Armo un módulo con `shell.info` (metadata) + `shell.php` (webshell), lo subo en `/?q=admin/modules/install` y lo disparo en `/modules/shell/shell.php`.
> 5. **Confirma:** reverse shell como `www-data`; estabilizo con PTY.

^foothold

## Lateral — reúso de contraseña por SSH

> **Técnica:** [[Reutilización de contraseñas]] · [[Búsqueda de credenciales en Linux - matriz de referencia]]
>
> 1. En `/etc/passwd` hay `johncusack` con home. Apuesto a que la pass de MySQL está **reusada**.
> 2. **Confirma:** `sshpass -p 'BackDropJ2024DS2024' ssh johncusack@dog.htb`; `user.txt`.

^lateral

## Root — sudo bee eval → SUID

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] (sudo) · [[Sudo - abuso de binario permitido]]
>
> 1. `sudo -l` → `(ALL : ALL) /usr/local/bin/bee`. `bee` es la CLI de Backdrop y tiene un subcomando **`eval`** que ejecuta PHP arbitrario.
> 2. Lo uso para hacer SUID a una copia de bash:
>    ```bash
>    sudo /usr/local/bin/bee --root=/var/www/html eval "echo shell_exec('cp /bin/bash /tmp/bash && chmod u+s /tmp/bash');"
>    /tmp/bash -p
>    ```
> 3. **Confirma:** `euid=0`; `root.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[Repositorio .git expuesto]] · [[Autenticación - enumeración de usuarios]] · [[Reutilización de contraseñas]] · [[Enumeración de privesc Linux - matriz de referencia]] (`probado:` → fecha real **solo si lo corrí**, `contexto: htb-dog`)
- [ ] Candidato a zettel: **repositorio `.git` expuesto** — `git-dumper` + `git restore` reconstruye el código; luego loot de creds en config e historial. Recurre (ver `[[@htb-busqueda]]`, `[[@htb-editorial]]`). Enlace naranja arriba.
- [ ] Candidato a zettel: **reúso de contraseña** — patrón que aparece en casi todas las máquinas; vale zettel propio con el criterio de "probar cada pass en cada servicio y usuario".
- [ ] Candidato a zettel: **abuso de binario permitido por sudo** — `bee eval` acá, `ssh -o LocalCommand` y `nginx` en otras.

## Notas

Dog es una **cadena de reúsos**: una sola pass (`BackDropJ2024DS2024`) sirve en el CMS y por SSH. Lo transferible: el `.git` expuesto como fuente de loot, la **enumeración de usuarios por discrepancia de respuesta** (403 vs 404), y que **cualquier CLI de CMS con `eval`/`php` bajo `sudo` es root directo** — no hace falta exploit, el subcomando ya lo es.
