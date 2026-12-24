---
tipo: fuente
autor: "HackTheBox"
url: "https://app.hackthebox.com/machines/BountyHunter"
formato: máquina
leido: 
aliases:
  - HTB BountyHunter
  - BountyHunter
tags:
  - dominio/web
  - plataforma/linux
---

# @htb-bountyhunter

## De qué va

Máquina **BountyHunter** de HackTheBox (Linux, dificultad Fácil, retirada). Cadena **web → root** de dos piezas limpias: una **XXE** en un endpoint que parsea XML codificado lee archivos del server (incluido `db.php` vía `php://filter`), y el privesc es una **inyección en `eval()`** de un script Python corrible por sudo.

Esto es la **nota índice del writeup** (literatura). El criterio de cada técnica vive en su nota; acá queda la cadena concreta. Datos de un box retirado = públicos, no caducan. Objetivo = `10.129.X.X`; atacante = `10.10.14.x`.

## Cadena en una línea

`nmap` (22/80) → `dirsearch` → `db.php` + `/resources/README.txt` (menciona cuenta `test` sin pass) → login `test` → `portal.php` → endpoint `tracker_*.php` recibe XML en base64+url-encode → **XXE** (`file:///etc/passwd`; `php://filter` para leer `db.php`) → creds → **reuso** SSH como `development` → `sudo -l`: Python `ticketValidator.py` con **`eval()`** → inyección de código → root.

## Reconocimiento

> **Técnica:** [[MOC - Reconocimiento web]]
>
> 1. `nmap` → 22 (SSH), 80 (Apache).
> 2. `dirsearch` → `db.php` (config de DB, interesante si consigo leerla) y `/resources/`. El `README.txt` menciona una **cuenta de pruebas `test` sin contraseña**.
> 3. Entro con `test` + pass vacía → `portal.php` → el **Bounty Tracking System** anunciado en la home.

^recon

## XXE — lectura de archivos

> **Técnica:** [[MOC - XXE]] · [[XXE - canal directo]] · [[XXE payloads - matriz de referencia]] (wrapper `php://filter`)
>
> 1. El formulario postea a `tracker_diRbPr00f314.php` con un parámetro `data` **doble-codificado** (URL-encode sobre base64). Decodifico → es **XML** (`<bugreport>`). Endpoint que parsea XML del usuario = XXE.
> 2. **Lectura directa**: entidad externa `file:///etc/passwd` reflejada en `<reward>`:
>    ```xml
>    <!DOCTYPE data [ <!ENTITY file SYSTEM "file:///etc/passwd"> ]>
>    ... <reward>&file;</reward> ...
>    ```
>    Aparece el usuario interactivo `development`.
> 3. **Leer código PHP sin ejecutarlo**: `php://filter/read=convert.base64-encode/resource=/var/www/html/db.php` → `db.php` en base64 → creds hardcodeadas.
> 4. Reenvío: XML → `base64 -w 0` → URL-encode (Burp `Ctrl+U`) → al parámetro `data`.

^xxe

## Lateral — reuso → development

> **Técnica:** reuso de contraseña · [[Autenticación - password spraying]]
>
> 1. Pruebo la pass de `db.php` contra los usuarios de `/etc/passwd`. El único con shell (aparte de root) es `development`.
> 2. **Confirma:** `ssh development@10.129.X.X` → `user.txt`.

^reuse

## Root — inyección en eval() por sudo

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] (sudo) · inyección en `eval()` de Python (candidato)
>
> 1. En el home, `Contract.txt` apunta a `/opt/skytrain_inc/ticketValidator.py`. `sudo -l`: puedo correrlo como **root** sin pass.
> 2. El script hace `eval(x.replace("**",""))` sobre el contenido de un ticket → **inyección de código Python**. Dos guardas a cumplir: `ticketCode % 7 == 4` (uso `x = 7y+4`) y `validationNumber > 100`.
> 3. Ticket malicioso:
>    ```
>    **179+ 25 == 204 and __import__('os').system('/bin/bash') == True
>    ```
> 4. **Confirma:** `sudo /usr/bin/python3.8 /opt/skytrain_inc/ticketValidator.py` → al llegar al `eval`, shell root; `root.txt`.

^eval

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[MOC - XXE]] · [[XXE - canal directo]] · [[XXE payloads - matriz de referencia]] · [[Enumeración de privesc Linux - matriz de referencia]] (`probado:` → fecha real **solo si lo corrí**, `contexto: htb-bountyhunter`)
- [ ] Candidato a zettel/fila: **inyección en `eval()`/`exec()` de Python** en scripts corribles por sudo — patrón de privesc recurrente, sin nota propia.

## Notas

Writeup índice, no monolito (anti-patrón en [[Estructura del vault]]). BountyHunter es un buen par **XXE (con `php://filter`) + eval injection**: dos primitivas atemporales, bien aisladas. El writeup original estaba en primera persona plural / presente; acá quedó normalizado a primera persona pretérito. Datos del box son de un retirado público: no es dato de cliente.
