---
tipo: fuente
autor: "HackTheBox"
url: "https://app.hackthebox.com/machines/Heist"
formato: máquina
leido: 
aliases:
  - HTB Heist
  - Heist
tags:
  - dominio/post-explotacion
  - plataforma/windows
---

# @htb-heist

## De qué va

Máquina **Heist** de HackTheBox (Windows, Fácil, retirada). Cadena **web → Administrator**: un portal filtra una config de Cisco con contraseñas (tipo 7 reversible, tipo 5 crackeable), que sirven para **password spraying** + **RID brute** sobre SMB, y el privesc es **volcar la memoria de Firefox** para leer la pass del admin que estaba logueada.

## Cadena en una línea

`nmap` (IIS 80, SMB 445, WinRM 5985) → login como guest → post con config de router **Cisco** → **tipo 7** (reversible) y **tipo 5** (`john` → `stealth1agent`) → `Hazard:stealth1agent` válido en SMB → **`--rid-brute`** saca `Chase`, `Jason`, `support` → spray → `Chase:Q4)sJu\Y8qz*A3?d` → **WinRM** → `ToDo.txt` dice que Chase mira el portal; `ps` muestra `firefox.exe` → **procdump** de su memoria → `strings | grep login_password` revela la pass del `Administrator` → WinRM admin.

## Reconocimiento y credenciales Cisco

> **Técnica:** [[MOC - Reconocimiento de red]] · [[Cracking offline - matriz de referencia]]
>
> 1. `nmap -sCV` → **80 (IIS)**, 135, **445 (SMB)**, **5985 (WinRM)**.
> 2. Login como guest → sección *Issues* con un post sobre un router **Cisco** y su config adjunta.
> 3. La config trae hashes Cisco: **tipo 7** (cifrado reversible → desencripto online) y **tipo 5** (MD5 con sal → `john --wordlist=rockyou.txt` → `stealth1agent`). El post nombra a `Hazard` y `Administrator`.

^recon

## Foothold — spraying + RID brute → WinRM

> **Técnica:** [[Autenticación - password spraying]] · [[AD enumeración - matriz de referencia]] (RID brute) · [[WinRM - matriz de referencia]]
>
> 1. `netexec smb <IP> -u Hazard -p 'stealth1agent'` → válido (pero no entra a WinRM).
> 2. Con creds válidas, **RID brute** descubre más usuarios: `netexec smb <IP> -u Hazard -p 'stealth1agent' --rid-brute` → `support`, `Chase`, `Jason`.
> 3. Spray de todas las passwords contra todos los usuarios → `Chase:Q4)sJu\Y8qz*A3?d`.
> 4. **Confirma:** `evil-winrm -i <IP> -u Chase -p 'Q4)sJu\Y8qz*A3?d'`; `user.txt`.

^foothold

## Root — volcado de memoria de Firefox

> **Técnica:** [[Enumeración de privesc Windows - matriz de referencia]] · [[Volcado de memoria de proceso para credenciales]]
>
> 1. `ToDo.txt` sugiere que Chase revisa el portal; `ps` muestra `firefox.exe`. Si está logueado, la pass puede estar en memoria.
> 2. Subo **procdump** (Sysinternals) y vuelco el proceso: `.\procdump.exe -ma <PID> -accepteula firefox.dmp`.
> 3. Exfiltro el `.dmp` por SMB (`net use` + `copy`) y busco el parámetro del formulario: `strings firefox.dmp | grep login_password` → `login_user=Administrator&login_password=...`.
> 4. **Confirma:** `evil-winrm -u Administrator -p '<pass>'`; `root.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[Cracking offline - matriz de referencia]] · [[Autenticación - password spraying]] · [[AD enumeración - matriz de referencia]] (RID brute) (`probado:` → fecha real **solo si lo corrí**, `contexto: htb-heist`)
- [ ] Candidato a zettel: **volcado de memoria de proceso para credenciales** — `procdump -ma` de un navegador/app logueada + `strings | grep`; generaliza `[[LSASS - volcado vía comsvcs.dll MiniDump]]` a procesos de usuario.
- [ ] Candidato a fila de matriz: **contraseñas Cisco tipo 7 (reversibles) y tipo 5 (md5crypt)** en configs filtradas.

## Notas

El hilo es **credenciales que se filtran y se reusan**: la config Cisco da passwords, el RID brute da los usuarios, el spray los cruza. El privesc es la idea transferible: **si un usuario tiene una sesión web abierta, su contraseña vive en la memoria del navegador** — `procdump -ma` + `strings` por el nombre del parámetro del formulario la saca sin exploit.
