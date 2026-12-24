---
tipo: fuente
autor: "HackTheBox"
url: "https://app.hackthebox.com/machines/Monteverde"
formato: máquina
leido: 
aliases:
  - HTB Monteverde
  - Monteverde
tags:
  - dominio/ad
  - plataforma/windows
---

# @htb-monteverde

## De qué va

Máquina **Monteverde** de HackTheBox (Windows, AD, Media, retirada). Cadena **anónimo → Domain Admin**: LDAP anónimo lista usuarios, **password spraying** sin lockout da una cuenta de servicio, un XML en un share filtra otra pass **reusada**, y el privesc extrae la credencial de **Azure AD Connect** — mal configurada con la cuenta del DA.

## Cadena en una línea

`rustscan` (DC `MEGABANK.LOCAL`) → **LDAP anónimo** (`windapsearch`) lista usuarios + delata **Azure AD Connect** (`AAD_...`) → `enum4linux`: **sin política de lockout** → **password spray** (user=pass) → `SABatchJobs:SABatchJobs` → share `$users` tiene `azure.xml` con la pass de `mhope` → **reúso** → **WinRM** → `mhope` está en `Azure Admins` → extraigo la credencial de **AD Connect** de la base SQL `ADSync` (`mcrypt.dll` descifra) → la cuenta de sync es el **Domain Admin** → `administrator`.

## Foothold — LDAP anónimo, spray y reúso

> **Técnica:** [[MOC - AD enumeración]] · [[Enumeración LDAP del directorio]] · [[AD enumeración - matriz de referencia]] · [[Autenticación - password spraying]] · [[Reutilización de contraseñas]] · [[WinRM - matriz de referencia]]
>
> 1. **LDAP anónimo** (`windapsearch -u ""`) lista 10 usuarios; aparece `AAD_987d...` → **Azure AD Connect** instalado. `mhope` está en `Remote Management Users`.
> 2. `enum4linux` → **lockout deshabilitado** → spray sin riesgo. Con `user=password`: `SABatchJobs:SABatchJobs`.
> 3. `smbmap` como `SABatchJobs` → share `$users` legible; `azure.xml` en la carpeta de `mhope` trae `Password: 4n0therD4y@n0th3r$`.
> 4. **Reúso** en `mhope`. **Confirma:** `evil-winrm -u mhope -p '4n0therD4y@n0th3r$'`; `user.txt`.

^foothold

## Root — extracción de Azure AD Connect

> **Técnica:** [[MOC - AD volcado de credenciales]] · [[AD volcado de credenciales - matriz de referencia]] · [[Azure AD Connect - extracción de credenciales]]
>
> 1. `mhope` está en `Azure Admins` y la máquina corre **Azure AD Connect** + MSSQL. En versiones viejas, la credencial de sincronización vive en la base **`ADSync`** (no en DPAPI).
> 2. Con `sqlcmd` saco `instance_id`, `keyset_id`, `entropy` de `mms_server_configuration`; un PoC (XPN) usa `mcrypt.dll` con esos valores para descifrar `encrypted_configuration` de `mms_management_agent`.
>    ```powershell
>    sqlcmd -S MONTEVERDE -Q "use ADsync; select instance_id,keyset_id,entropy from mms_server_configuration"
>    # adconnect.ps1 (XPN PoC con los valores hardcodeados) -> Get-ADConnectPassword
>    ```
> 3. La instalación personalizada usó la **cuenta del Domain Admin** para sincronizar → la pass sale en claro (`d0m@in4dminyeah!`).
> 4. **Confirma:** `evil-winrm -u administrator -p 'd0m@in4dminyeah!'`; `root.txt`.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[Enumeración LDAP del directorio]] · [[Autenticación - password spraying]] · [[Reutilización de contraseñas]] · [[AD volcado de credenciales - matriz de referencia]] (`probado:` → fecha real **solo si lo corrí**, `contexto: htb-monteverde`)
- [ ] Candidato a zettel: **Azure AD Connect — extracción de credenciales de sync** (base `ADSync` + `mcrypt.dll`); crítico porque la cuenta de sync suele tener derechos altos. Enlace naranja arriba.
- [ ] Candidato a fila de matriz (`[[AD enumeración - matriz de referencia]]`): **lockout deshabilitado** como habilitador de spraying (verificar con `enum4linux`/`--pass-pol`).

## Notas

AD "por credenciales": LDAP anónimo + sin lockout = spraying gratis; de ahí todo es reúso. El privesc es la joya transferible: **Azure AD Connect guarda la pass de la cuenta de sync de forma reversible**, y cuando esa cuenta es el DA (mala config frecuente), extraerla es game over.
