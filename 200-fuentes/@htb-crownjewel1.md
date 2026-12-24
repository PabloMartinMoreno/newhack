---
tipo: fuente
autor: "HackTheBox"
url: "https://app.hackthebox.com/sherlocks/Crown%20Jewel-1"
formato: sherlock
leido: 
aliases:
  - HTB Crown Jewel 1
  - Crown Jewel 1
tags:
  - dominio/post-explotacion
  - dominio/ad
  - plataforma/windows
---

# @htb-crownjewel1

## De qué va

Sherlock **Crown Jewel 1** de HackTheBox (DFIR, azul). No es una máquina a explotar: es **análisis forense** del DC de Forela sospechado de un volcado de **NTDS.dit** vía el LOLBIN **vssadmin**. El objetivo es la **cara azul** — detectar el abuso en los `.evtx` con `chainsaw` + Sigma.

## Cadena en una línea

alerta de `vssadmin` fuera de ventana en `DC01.forela.local` → hipótesis: **shadow copy del volumen → copia de `NTDS.dit`** (ataque a la joya de la corona) → con el hash/llave de **krbtgt** se forja un **Golden Ticket** → triage con `chainsaw hunt`/`search`/`dump` sobre los `.evtx`.

## Técnica roja observada — volcado de NTDS.dit

> **Técnica:** [[MOC - AD volcado de credenciales]] · [[NTDS.dit - volcado por Shadow Copy (vssadmin)]] · [[Golden Ticket]]
>
> 1. `NTDS.dit` está bloqueado por el sistema; el patrón clásico es `vssadmin create shadow /for=C:` → copiar `\\?\GLOBALROOT\...\Windows\NTDS\NTDS.dit` + la colmena `SYSTEM` desde la shadow copy.
> 2. Offline: `secretsdump -ntds -system ...` extrae los hashes NTLM y llaves Kerberos de **todo** el dominio, incluida **krbtgt**.
> 3. Con el secreto de `krbtgt` se forja un **Golden Ticket** (TGT firmado offline) → persistencia total.

^tecnica

## Cara azul — detección en evtx

> **Telemetría/Detección:** [[550 - Windows Security 4698-4699 - tarea programada]] · [[550 - Windows 1001 WER crash dump]] · [[650 - Detección de volcado de NTDS por vssadmin]] · [[chainsaw]]
>
> 1. **Hunt con Sigma:**
>    ```bash
>    chainsaw hunt *.evtx --sigma /usr/share/chainsaw/sigma \
>      --mapping /usr/share/chainsaw/mappings/sigma-event-logs-all.yml
>    ```
> 2. Señales en `DC01.forela.local`: `1001` (WER crash dump → `C:\Windows\MEMORY.DMP`), `4699`/`4698` (**borrado/creación** de tarea programada por `Administrator`, SID `...-500` = admin local).
> 3. Pivot por PID: `chainsaw search 6264 *.evtx` y `chainsaw dump *.evtx --json | jq '.[]'` para reconstruir la línea de tiempo (filtrar por `System.Channel`/`EventID`).

^deteccion

## Qué me llevo

- [ ] **Detección** a escribir en `650-detecciones/` → regla Sigma/evtx para **vssadmin → shadow copy → acceso a NTDS.dit** (`forma:` y `ventana:` según corresponda). Enlace naranja arriba.
- [ ] **Telemetría** a escribir en `550-telemetria/` → artefactos: `vssadmin` en 4688/Sysmon 1, acceso al objeto `NTDS.dit` (4663), tareas programadas 4698/4699. Es la **bisagra**: el mismo artefacto que emite el rojo lo consume el azul.
- [ ] Candidato a zettel rojo: **NTDS.dit vía vssadmin/Shadow Copy** (complementa [[DCSync]] como vector de volcado de dominio). Enlace naranja arriba.

## Notas

Primer **Sherlock** del set — forense puro, no explotación. Su valor para el vault es la **fusión rojo/azul**: la técnica roja (volcar `NTDS.dit` por Shadow Copy para forjar Golden Ticket) tiene su telemetría y detección correspondientes, y ese par es exactamente lo que el vault modela por la bisagra de `telemetria:`.

El writeup original quedó **incompleto** y buena parte persiguió un **falso positivo**: una ráfaga de eventos NTFS/Disk/Storport (55, 98, 129, 153, 41, 6008) que en realidad era una **falla de disco**, no actividad del atacante — recordatorio de que el ruido de hardware se confunde fácil con compromiso si no se correlaciona.
