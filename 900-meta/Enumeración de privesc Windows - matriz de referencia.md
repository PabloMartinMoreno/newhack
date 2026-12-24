---
tipo: meta
aliases:
  - privesc Windows
  - enumeración de privilegios Windows
  - Windows privesc enum
tags:
  - meta/referencia
  - dominio/post-explotacion
---

# Enumeración de privesc Windows - matriz de referencia

Las búsquedas que revelan un vector de escalada local en Windows, una vez con shell. Cómo **abusar** lo encontrado: LOLBAS ([lolbas-project.github.io](https://lolbas-project.github.io)) y las notas citadas. Hermana de [[Enumeración de privesc Linux - matriz de referencia]]. Si la máquina está en dominio, el privesc local es solo el principio: seguir por [[MOC - Active Directory]].

Comandos genéricos, sin datos de objetivo. Donde aplica se dan dos formas: `cmd` y PowerShell. Las tuberías van escapadas `\|` en las tablas; al copiar son `|`.

## Por dónde empezar
Los que más rinden, en orden: **privilegios de token (`whoami /priv`) → servicios mal configurados → AlwaysInstallElevated → credenciales guardadas → tareas programadas → versión/parches**. El token es casi siempre el camino más corto en objetivos reales (cuentas de servicio con `SeImpersonate`).

## Checklist operativa

Para tickear con shell recién conseguida. Ordenada por ROI; frená apenas uno caiga. El comando es el ancla — el abuso está en la sección citada.

### Quick wins (primeros 2 minutos)
- [ ] `whoami /priv` → ¿`SeImpersonate`/`SeAssignPrimaryToken` (→ Potato), `SeBackup`/`SeRestore`, `SeDebug`, `SeTakeOwnership`, `SeLoadDriver`? · §Privilegios de token
- [ ] `whoami /groups` → ¿`BUILTIN\Administrators` pero integridad media (UAC)? → bypass de UAC. ¿grupo con poder? · §Contexto básico
- [ ] `cmdkey /list` → credenciales guardadas → `runas /savecred` · §Credenciales
- [ ] `reg query HKLM\...\Installer /v AlwaysInstallElevated` + HKCU → ambos en 1 → MSI como SYSTEM · §Registro
- [ ] `systeminfo` → versión/hotfixes → exploit de kernel (PrintNightmare, etc.) · §Software y parches

### Vectores (en orden)
- [ ] **Privilegios de token** — `whoami /priv` → familia Potato (SeImpersonate), lectura de SAM/SYSTEM (SeBackup) · §Privilegios de token
- [ ] **Servicios** — unquoted path, permisos débiles en el servicio (binPath), binario/carpeta escribible, DLL hijacking · §Servicios
- [ ] **Registro** — AlwaysInstallElevated, autologon en claro (`winlogon`), claves `Run` escribibles · §Registro
- [ ] **Tareas programadas** — `schtasks /query /fo LIST /v` → tarea que corre como SYSTEM con binario/script escribible · §Tareas programadas
- [ ] **Credenciales en disco** — `unattend.xml`, GPP `cpassword` en SYSVOL, historial de PowerShell, configs de apps, SAM/SYSTEM, LSASS · §Credenciales
- [ ] **Aplicaciones / rutas** — software de terceros vulnerable, `%PATH%` con carpeta escribible → DLL/EXE hijack · §Software y parches

### Si nada cae
- [ ] Correr WinPEAS / PowerUp / Seatbelt / SharpUp · §Automatizado
- [ ] `systeminfo` + Windows Exploit Suggester (wesng) → CVE de kernel · §Software y parches

## Contexto básico

| Busco | Comando | Qué indica |
|---|---|---|
| Usuario, grupos y privilegios | `whoami /all` | token completo: SIDs, grupos, privilegios habilitados |
| Solo privilegios | `whoami /priv` | el campo que decide casi todo el privesc local |
| Integridad y UAC | `whoami /groups` · `ver` | admin con integridad media → bypass UAC; estándar → privesc real |
| Usuarios y grupos locales | `net user` · `net localgroup administrators` | otras cuentas, quién es admin |
| Info de sistema | `systeminfo` · `hostname` | versión, build, hotfixes, dominio |
| ¿En dominio? | `whoami /fqdn` · `systeminfo \| findstr Domain` | si sí → [[MOC - Active Directory]] |

## Privilegios de token

El vector más rentable en objetivos reales. `whoami /priv` y según el que aparezca habilitado:

| Privilegio | Abuso |
|---|---|
| `SeImpersonatePrivilege` / `SeAssignPrimaryTokenPrivilege` | familia **Potato** (JuicyPotato, PrintSpoofer, GodPotato, RoguePotato) → shell como `NT AUTHORITY\SYSTEM`. Típico en cuentas de servicio (IIS, MSSQL) |
| `SeBackupPrivilege` / `SeRestorePrivilege` | leer cualquier archivo → copiar `SAM`+`SYSTEM` (o `NTDS.dit`) → extraer hashes offline ([[Cracking offline - matriz de referencia]]) |
| `SeDebugPrivilege` | volcar memoria de procesos → LSASS ([[LSASS - volcado vía comsvcs.dll MiniDump]], [[T1003.001 - LSASS Memory]]) |
| `SeTakeOwnershipPrivilege` | tomar propiedad de un archivo/clave y reescribirlo |
| `SeLoadDriverPrivilege` | cargar un driver vulnerable → ejecución en kernel |

## Servicios

| Busco | Comando | Qué indica |
|---|---|---|
| Rutas de servicio sin comillas | `wmic service get name,pathname,startmode \| findstr /i auto \| findstr /i /v "c:\windows\\"` | **unquoted path** con espacio + carpeta escribible → plantar EXE |
| Permisos del servicio | `accesschk.exe -uwcqv <usuario> *` (Sysinternals) | `SERVICE_CHANGE_CONFIG`/`WRITE_DAC` → reescribir `binPath` |
| Binario/carpeta escribible | `icacls "C:\ruta\al\servicio.exe"` | puedo reemplazar el binario que corre como SYSTEM |
| DLL que el servicio busca | Procmon / rutas de búsqueda | DLL hijacking si la DLL falta y la ruta es escribible |

Abuso del `binPath` reescribible: `sc config <svc> binpath= "C:\ruta\payload.exe"` → `sc stop`/`sc start`.

## Registro

| Busco | Comando | Qué indica |
|---|---|---|
| AlwaysInstallElevated | `reg query HKLM\Software\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated` + el mismo en `HKCU` | ambos = 1 → instalar un `.msi` (msfvenom) como SYSTEM |
| Autologon en claro | `reg query "HKLM\Software\Microsoft\Windows NT\CurrentVersion\Winlogon"` | `DefaultUserName`/`DefaultPassword` en texto plano |
| Claves `Run` escribibles | `reg query HKLM\...\CurrentVersion\Run` + `accesschk` | persistencia/privesc si la clave o el binario es escribible |

## Tareas programadas

| Busco | Comando | Qué indica |
|---|---|---|
| Tareas y su contexto | `schtasks /query /fo LIST /v` | tarea que corre como SYSTEM/otro usuario |
| Binario/script de la tarea | `icacls` sobre el programa que ejecuta | escribible → reescribo el payload y espero el disparo |

## Credenciales

| Busco | Comando |
|---|---|
| Credenciales guardadas | `cmdkey /list` → `runas /savecred /user:... cmd` |
| unattend / sysprep | `dir /s /b C:\unattend.xml C:\Windows\Panther\Unattend.xml 2>nul` |
| GPP cpassword (dominio) | buscar `Groups.xml` en `\\<dc>\SYSVOL` → descifrar (clave pública conocida, MS14-025) |
| Historial de PowerShell | `type %APPDATA%\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt` |
| SAM / SYSTEM | `reg save HKLM\SAM sam`; `reg save HKLM\SYSTEM system` (con SeBackup o admin) |
| LSASS | [[LSASS - volcado vía comsvcs.dll MiniDump]] |
| Configs / apps | PuTTY, WinSCP, IIS `web.config`, cadenas de conexión |

Dónde guarda Windows cada cosa y qué formato tiene cada hash: [[Windows - almacenamiento de credenciales]] · bóveda de credenciales en [[Credential Manager de Windows - matriz de referencia]].

## Software y parches

| Busco | Comando | Qué indica |
|---|---|---|
| Versión y hotfixes | `systeminfo` · `wmic qfe get HotFixID` | mapear a CVE (Windows Exploit Suggester / wesng) |
| Software de terceros | `wmic product get name,version` · `dir "C:\Program Files"` | versión vulnerable / instalador con privesc |
| PATH con carpeta escribible | `echo %PATH%` + `icacls` | EXE/DLL hijack por orden de búsqueda |

## Grupos y roles con poder
`whoami /groups` que muestre uno de estos suele ser escalada directa o casi:

| Grupo | Por qué |
|---|---|
| `Administrators` (integridad media) | bypass de UAC → integridad alta |
| `Backup Operators` | leer SAM/SYSTEM o NTDS → hashes |
| `Server Operators` | reconfigurar servicios que corren como SYSTEM |
| `DnsAdmins` | cargar DLL arbitraria en el servicio DNS (si está) |
| `Hyper-V Administrators` / `Print Operators` | rutas conocidas a SYSTEM |

## Automatizado
Corren todo lo de arriba de un saque. Entran como entidades en `400-entidades/` (pendientes). El manual sirve cuando no se pueden subir binarios o AV/EDR los marca.

| Herramienta | Qué hace |
|---|---|
| WinPEAS | el enumerador de referencia; colorea lo interesante |
| PowerUp / SharpUp | se enfocan en servicios, registro y rutas escribibles |
| Seatbelt | postura de seguridad y restos de credenciales |
| Windows Exploit Suggester (wesng) | mapea `systeminfo` a exploits de kernel |

## LOLBAS — del binario al abuso

Esta matriz **encuentra** el vector; [lolbas-project.github.io](https://lolbas-project.github.io) dice **cómo abusar** binarios firmados del sistema (descarga, ejecución, bypass). Es el compañero de las secciones de servicios, tareas y software — el análogo de GTFOBins en Windows.

## Errores / notas

| Síntoma | Causa | Salida |
|---|---|---|
| `whoami /priv` no muestra `SeImpersonate` pero es cuenta de servicio | privilegio deshabilitado en el token actual | volver a disparar el servicio / usar `RunasCs` para un token nuevo |
| JuicyPotato no funciona | Windows ≥ Server 2019 / 1809 | usar PrintSpoofer, RoguePotato o GodPotato |
| `accesschk` pide aceptar EULA | primera corrida | `accesschk.exe /accepteula` o setear la clave de registro |
| AV marca WinPEAS/Potato | binarios muy firmados | compilar a medida, ofuscar, o enumerar a mano con esta matriz |
