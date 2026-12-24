---
tipo: fuente
autor: "HackTheBox"
url: "https://app.hackthebox.com/machines/Cicada"
formato: máquina
leido: 
aliases:
  - HTB Cicada
  - Cicada
tags:
  - dominio/ad
  - plataforma/windows
---

# @htb-cicada

## De qué va

Máquina **Cicada** de HackTheBox (Windows, AD, Fácil, retirada). Cadena **guest → Domain Admin** sin un solo exploit: todo es **enumeración y credenciales mal guardadas**. Una contraseña por defecto en un share, **password spraying**, creds en la descripción de un usuario de AD y en un script, y un privesc por **`SeBackupPrivilege`** → SAM/SYSTEM → **Pass-the-Hash**.

## Cadena en una línea

`nmap` (DC: Kerberos, LDAP, dominio `cicada.htb`) → SMB como **`guest`** lista shares → `HR` tiene una **pass por defecto** → `--rid-brute` saca usuarios → **password spraying** → `michael.wrightson` usa la pass → enumerando usuarios, la **descripción** de `david.orelious` trae su pass → su share `DEV` tiene `Backup_script.ps1` con las creds de `emily.oscars` → **Evil-WinRM** → `emily` tiene **`SeBackupPrivilege`** → `reg save` de SAM/SYSTEM → `secretsdump` → **PtH** del `Administrator`.

## Reconocimiento

> **Técnica:** [[MOC - AD enumeración]] · [[Escaneo - identificación de servicio y versión]]
>
> 1. `nmap -p- -sS` + `-sCV` → 53, **88 (Kerberos)**, 135, 139, **389/636/3268 (LDAP)**, 445, 464, 593, 5985 → **Domain Controller**. Dominio `cicada.htb`, host `CICADA-DC` → `/etc/hosts`.

^recon

## Foothold — SMB guest, spraying y creds filtradas

> **Técnica:** [[SMB - sesión nula e IPC$]] · [[SMB - matriz de referencia]] · [[AD enumeración - matriz de referencia]] · [[Autenticación - password spraying]] · [[WinRM - matriz de referencia]]
>
> 1. Anónimo falla, pero **`guest` sin pass** sí lista shares. `HR` (READ) tiene `Notice from HR.txt` con una **contraseña por defecto** para nuevos empleados: `Cicada$M6Corpb*@Lp#nZp!8`.
> 2. Lista de usuarios por RID brute: `netexec smb <IP> -u guest -p '' --rid-brute` (o `impacket-lookupsid`).
> 3. **Password spraying** de la pass por defecto contra la lista → válida para **`michael.wrightson`**.
> 4. Con `michael`, `netexec --users` muestra descripciones; la de **`david.orelious`** trae su pass en claro: `aRt$Lp#7t*VQ!3`.
> 5. `david` tiene READ en el share `DEV` → `Backup_script.ps1` con `emily.oscars` / `Q!3@Lp#M6b*7t*Vt`.
> 6. **Confirma:** `evil-winrm -u emily.oscars -p '…' -i cicada.htb`; `user.txt`.

^foothold

## Root — SeBackupPrivilege → PtH

> **Técnica:** [[SeBackupPrivilege - lectura de SAM y SYSTEM]] · [[AD volcado de credenciales - matriz de referencia]] · [[Pass-the-hash]]
>
> 1. `whoami /priv` como `emily` → **`SeBackupPrivilege` Enabled**. Permite leer cualquier archivo saltando las ACL → apunto a los hives SAM y SYSTEM.
>    ```powershell
>    reg save hklm\sam sam
>    reg save hklm\system system
>    download sam ; download system
>    ```
> 2. `impacket-secretsdump -sam sam -system system local` → hash NTLM local del `Administrator`.
> 3. **Pass-the-Hash** en vez de crackear: `evil-winrm -u Administrator -H <hash> -i cicada.htb`.
> 4. **Confirma:** sesión como `Administrator`; `root.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[Autenticación - password spraying]] · [[AD enumeración - matriz de referencia]] · [[Pass-the-hash]] · [[AD volcado de credenciales - matriz de referencia]] (`probado:` → fecha real **solo si lo corrí**, `contexto: htb-cicada`)
- [ ] Candidato a zettel: **`SeBackupPrivilege` → lectura de SAM/SYSTEM** — el privilegio de backup ignora ACL; `reg save` de los hives + `secretsdump` offline. Enlace naranja arriba.
- [ ] Candidato a fila de matriz (`[[AD enumeración - matriz de referencia]]`): **credenciales en el campo `description` de usuarios de AD** y **en scripts de shares** como pasos fijos de la enumeración autenticada.

## Notas

Cicada es el caso de libro de **AD sin exploits**: la ruta entera son credenciales que alguien dejó donde no debía (share público, descripción de usuario, script de backup) y una pass por defecto que nadie cambió. La única "técnica" ofensiva es el privesc por `SeBackupPrivilege`, y ni siquiera hace falta crackear: con el hash alcanza (PtH).
