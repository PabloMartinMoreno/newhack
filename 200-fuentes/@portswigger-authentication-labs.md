---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/authentication"
formato: curso
leido: 
aliases:
  - PortSwigger authentication
tags:
  - dominio/web
---

# @portswigger-authentication-labs

## De qué va

Academy de PortSwigger, módulo **Authentication**. Catorce labs en tres bloques: login por contraseña (enumeración de usuario, fuerza bruta, lógica rota), MFA, y otros mecanismos (cookie "stay logged in", reset de contraseña). Ejes en [[MOC - Autenticación]] y [[MOC - Ataques de contraseña]].

## Progresión del módulo

Enumeración de usuario (respuesta distinta, sutil, por timing, por bloqueo de cuenta) → fuerza bruta (protección por IP rota, multi-credencial por request, vía cambio de contraseña) → cookie persistente (fuerza bruta offline, crackeo) → MFA (bypass simple, lógica rota, fuerza bruta del código) → reset de contraseña (lógica rota, poisoning por Host header).

## Labs — enumeración y fuerza bruta

### Username enumeration via different responses

> [!example]- Solución
> **Aísla:** enumeración → [[Enumeración de usuarios por discrepancia]]
> Intruder sobre `username`; el mensaje de error difiere para usuario válido. Luego fuerza bruta del password del usuario hallado.

^enum-respuesta

### Username enumeration via subtly different responses

> [!example]- Solución
> **Aísla:** [[Enumeración de usuarios por discrepancia]]
> La diferencia es sutil (un punto, espacio). Grep-match/length en Intruder para detectarla.

^enum-sutil

### Username enumeration via response timing

> [!example]- Solución
> **Aísla:** enumeración por timing → [[Enumeración de usuarios por discrepancia]]
> El servidor verifica el password solo si el usuario existe → responde más lento. Bloqueo por IP se evade con `X-Forwarded-For`. Intruder (Pitchfork: XFF + username) midiendo tiempo.

^enum-timing

### Broken brute-force protection, IP block

> [!example]- Solución
> **Aísla:** fuerza bruta → [[MOC - Ataques de contraseña]]
> Bloquea tras N fallos, pero el contador se resetea al loguear con credencial válida propia. Intercalar login propio cada pocos intentos.

^bf-ip-block

### Username enumeration via account lock

> [!example]- Solución
> **Aísla:** [[Enumeración de usuarios por discrepancia]]
> Solo los usuarios válidos se bloquean tras varios intentos (respuesta distinta). Enumerar por ese comportamiento, luego BF.

^enum-lock

### Broken brute-force protection, multiple credentials per request

> [!example]- Solución
> **Aísla:** fuerza bruta → [[MOC - Ataques de contraseña]]
> El endpoint acepta un array de passwords en el JSON. Enviar todo el diccionario en una sola request: `"password":["a","b",...]`.

^bf-multi-credencial

### Password brute-force via password change

> [!example]- Solución
> **Aísla:** [[MOC - Ataques de contraseña]]
> El cambio de contraseña revela, por respuestas distintas, si la "current password" es correcta sin rate limit. Usarlo como oráculo de fuerza bruta.

^bf-password-change

## Labs — cookie persistente

### Brute-forcing a stay-logged-in cookie

> [!example]- Solución
> **Aísla:** cookie adivinable → [[Gestión de sesión - cookie persistente débil]]
> La cookie es `base64(username:md5(password))`. Construirla offline para cada password del diccionario e Intruder en la cookie.

^stay-logged-cookie

### Offline password cracking

> [!example]- Solución
> **Aísla:** [[Gestión de sesión - cookie persistente débil]] + [[XSS - almacenado]]
> Robar la cookie "stay-logged-in" con XSS almacenado, decodificar base64 → `user:md5(pass)`, crackear el MD5 offline.

^offline-cracking

## Labs — MFA

### 2FA simple bypass

> [!example]- Solución
> **Aísla:** MFA → [[Bypass de MFA]]
> Tras el paso 1 (user+pass) la sesión ya está logueada; navegar directo a `/my-account` saltando la página del código.

^mfa-simple

### 2FA broken logic

> [!example]- Solución
> **Aísla:** [[Bypass de MFA]]
> El código se liga a la cuenta indicada en una cookie/param `verify` en el paso 1, no a la sesión. Fijar `verify=carlos`, pedir su código (se genera), y fuerza bruta del código de 4 dígitos.

^mfa-logica

### 2FA bypass using a brute-force attack

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[Bypass de MFA]]
> El código de 4 dígitos no tiene rate limit efectivo (o se evade reseteando sesión). Macro en Burp para mantener sesión + Intruder sobre `mfa-code` 0000–9999.

^mfa-bruteforce

## Labs — reset de contraseña

### Password reset broken logic

> [!example]- Solución
> **Aísla:** reset roto → [[Reset de contraseña - lógica rota]]
> El token de reset se envía pero el POST final confía en un parámetro `username` manipulable: cambiarlo a `carlos` y setear su password.

^reset-logica

### Password reset poisoning via middleware

> [!example]- Solución
> **Aísla:** reset poisoning → [[Host header - password reset poisoning]]
> El link de reset usa el `Host` (o `X-Forwarded-Host`). Envenenarlo a Collaborator → la víctima hace clic y su token llega al atacante; usarlo para resetear.

^reset-poisoning

## Qué me llevo

- [ ] Validar → [[Enumeración de usuarios por discrepancia]] · [[Bypass de MFA]] · [[Reset de contraseña - lógica rota]] · [[Gestión de sesión - cookie persistente débil]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Cruza con [[MOC - Gestión de sesión]] y [[MOC - Host header]] (reset poisoning)

## Notas

El MFA por fuerza bruta queda marcado (depende del rate limit actual y de una macro). El resto, alta confianza.
