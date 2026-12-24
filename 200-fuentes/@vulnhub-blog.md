---
tipo: fuente
autor: "VulnHub"
url: "https://www.vulnhub.com/entry/blog-1,678/"
formato: máquina
leido: 
aliases:
  - VulnHub Blog
  - Blog
tags:
  - dominio/web
  - plataforma/linux
---

# @vulnhub-blog

## De qué va

Máquina **Blog** de VulnHub (Linux, Fácil). Cadena **web → root** de dos saltos GTFOBins: **Nibbleblog** con upload (CVE-2015-6967), `sudo git` y `sudo mcedit`.

## Cadena en una línea

`gobuster` → `/my_weblog` (**Nibbleblog**) → `hydra` en `admin.php` → `admin:kisses` → **CVE-2015-6967** (plugin *My image*, upload arbitrario) → webshell `www-data` → `sudo -u admin git` (GTFOBins `!/bin/bash`) → `admin` → `sudo mcedit` (GTFOBins *Invoke Shell*) → `root`.

## Foothold — Nibbleblog CVE-2015-6967

> **Técnica:** [[Autenticación - fuerza bruta]] · [[hydra]] · [[MOC - File upload]] · [[Nibbleblog - CVE-2015-6967]]
>
> 1. `/my_weblog/admin.php` = login de Nibbleblog. `hydra ... http-post-form` → `admin:kisses`.
> 2. **CVE-2015-6967:** el plugin *My image* permite subir PHP. La shell queda en `content/private/plugins/my_image/image.php`.
> 3. **Confirma:** reverse shell `www-data`; `user.txt`.

^foothold

## Root — sudo git → mcedit (GTFOBins)

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] (sudo) · [[Sudo - abuso de binario permitido (GTFOBins)]]
>
> 1. `sudo -l` → `www-data` puede `sudo -u admin git`. GTFOBins: `sudo -u admin git -p help config` → `!/bin/bash` → `admin`.
> 2. `admin` puede `sudo mcedit`. Dentro: `ALT+F` → *Invoke Shell* → root.
> 3. **Confirma:** `id` → `uid=0`; `root.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[Nibbleblog - CVE-2015-6967]] · [[Sudo - abuso de binario permitido (GTFOBins)]] (`probado:` → fecha real **solo si lo corrí**, `contexto: vulnhub-blog`)
- [ ] Candidato a fila de matriz (`[[Enumeración de privesc Linux - matriz de referencia]]`): **`sudo git` y `sudo mcedit`** como escapes GTFOBins (git vía pager `!sh`, mcedit vía *Invoke Shell*).

## Notas

Dos escapes **GTFOBins** encadenados: `git` abre un pager (`!/bin/bash`) y `mcedit` tiene *Invoke Shell*. Es el pivot source de [[@hackmyvm-gift]] (desde aquí se hace el pivoting con Metasploit).
