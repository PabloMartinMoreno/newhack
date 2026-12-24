---
tipo: entidad
clase-entidad: herramienta
tecnicas: ["[[Autenticación - credential stuffing]]", "[[Autenticación - password spraying]]"]
aliases:
  - hydra
  - thc-hydra
tags:
  - dominio/post-explotacion
---

# hydra

## Qué es

Fuerza bruta **online** contra servicios de red: SSH, FTP, HTTP(form/basic), SMB, RDP, MySQL y decenas más. Prueba combinaciones usuario×contraseña contra el servicio vivo. En máquinas el uso típico es rociar una lista de passwords (sacadas de SMB/web/BD) contra SSH o FTP para ver cuál usuario la reutiliza.

## Qué técnicas implementa

- [[Autenticación - credential stuffing]] y [[Autenticación - password spraying]] contra servicios de red (no web-only).
- Reutilización de credenciales: probar un password hallado contra todos los usuarios/servicios.

## Cuándo NO usarla

Cuando hay bloqueo por intentos o el servicio es monitoreado: hydra genera un **abanico de autenticaciones fallidas** evidente (ver [[Abanico de conexiones fallidas desde un host]]). Preferir spraying lento y dirigido, o credenciales ya halladas, antes que fuerza bruta a ciegas. Contra web suele ser mejor `ffuf`/Burp por control fino de la petición.

## Estado

Mantenida (vanhauser-thc). Estándar junto a `medusa`/`ncrack`.

> [!tip] Por qué esta nota es corta
> El vault **no se organiza por herramienta**. El criterio de ataques de contraseña vive en [[MOC - Ataques de contraseña]]; esta nota sólo mapea qué cubre hydra y cuándo hace ruido.
