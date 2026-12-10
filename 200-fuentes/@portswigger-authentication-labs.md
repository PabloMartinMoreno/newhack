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
>
> 1. El login devuelve "Invalid username" vs "Incorrect password": distingue si el usuario existe.
> 2. Intruder (Sniper) sobre `username` con el diccionario de candidatos; el que **no** diga "Invalid username" existe.
> 3. Con el usuario válido, segundo Intruder sobre `password` hasta un 302.
> 4. **Confirma:** login exitoso, acceso a `/my-account`.

^enum-respuesta

### Username enumeration via subtly different responses

> [!example]- Solución
> **Aísla:** [[Enumeración de usuarios por discrepancia]]
>
> 1. El mensaje de error es casi idéntico siempre, con una diferencia mínima (un punto final, un espacio).
> 2. En Intruder, uso "Grep - Extract" o comparo la **longitud** de respuesta para cazar la anomalía.
> 3. El usuario con respuesta de largo distinto existe; luego BF del password.
> 4. **Confirma:** login exitoso.

^enum-sutil

### Username enumeration via response timing

> [!example]- Solución
> **Aísla:** enumeración por timing → [[Enumeración de usuarios por discrepancia]]
>
> 1. El server solo verifica el password **si el usuario existe** → esa comprobación tarda; con un password largo la diferencia de tiempo es medible.
> 2. Hay bloqueo por IP, pero se evade con `X-Forwarded-For` (lo confía).
> 3. Intruder en modo Pitchfork: una posición `X-Forwarded-For` (variando IP) + otra `username`, con un password largo fijo, mirando la columna "Response received".
> 4. Usuario lento = existe. Luego BF del password midiendo igual.
> 5. **Confirma:** login exitoso.

^enum-timing

### Broken brute-force protection, IP block

> [!example]- Solución
> **Aísla:** fuerza bruta → [[MOC - Ataques de contraseña]]
>
> 1. Tras N logins fallidos bloquea la IP ~1 minuto. Pero el contador **se resetea** al loguear con una credencial válida (la propia).
> 2. Intercalo: cada pocos intentos contra la víctima, un login válido con mi cuenta para limpiar el contador.
> 3. Armo la lista en Intruder (Pitchfork) alternando `wiener` válido y los passwords candidatos de `carlos`.
> 4. **Confirma:** doy con el password de carlos y entro.

^bf-ip-block

### Username enumeration via account lock

> [!example]- Solución
> **Aísla:** [[Enumeración de usuarios por discrepancia]]
>
> 1. Tras varios intentos, **solo** las cuentas que existen se bloquean (mensaje distinto o comportamiento distinto).
> 2. Intruder lanzando varios intentos por usuario; el que se bloquea existe.
> 3. Con el usuario válido hago BF del password (ojo al propio bloqueo).
> 4. **Confirma:** login exitoso.

^enum-lock

### Broken brute-force protection, multiple credentials per request

> [!example]- Solución
> **Aísla:** fuerza bruta → [[MOC - Ataques de contraseña]]
>
> 1. El login acepta JSON y el campo `password` tolera un **array**: la app evalúa todos los valores en una sola request → el rate limit por request no sirve.
> 2. Mando el diccionario entero en un array: `{"username":"carlos","password":["123456","password",...]}`.
> 3. **Confirma:** una sola request loguea como carlos.

^bf-multi-credencial

### Password brute-force via password change

> [!example]- Solución
> **Aísla:** [[MOC - Ataques de contraseña]]
>
> 1. El formulario de cambio de password pide la **current password** y, según distintas combinaciones, delata si la actual es correcta — y no tiene rate limit.
> 2. Lo uso como **oráculo**: logueado como wiener pero apuntando a carlos, BF de la "current password" de carlos leyendo las respuestas distintas (mismatch de la confirmación vs "current incorrect").
> 3. **Confirma:** doy con el password de carlos.

^bf-password-change

## Labs — cookie persistente

### Brute-forcing a stay-logged-in cookie

> [!example]- Solución
> **Aísla:** cookie adivinable → [[Gestión de sesión - cookie persistente débil]]
>
> 1. Marco "stay logged in" y miro la cookie: es `base64(username:md5(password))` — estructura reversible y sin secreto server-side.
> 2. Construyo offline la cookie para cada password candidato de carlos: `base64("carlos:" + md5(password))`.
> 3. Intruder sobre la cookie `stay-logged-in` con esa lista generada (payload processing en Burp, o genero la lista aparte).
> 4. **Confirma:** la cookie que da 200 en `/my-account` es la de carlos.

^stay-logged-cookie

### Offline password cracking

> [!example]- Solución
> **Aísla:** [[Gestión de sesión - cookie persistente débil]] + [[XSS - almacenado]]
>
> 1. Hay un XSS almacenado en comentarios. Lo uso para exfiltrar la cookie "stay-logged-in" de carlos (no es `HttpOnly`).
> 2. Decodifico base64 → `carlos:<md5>`.
> 3. Crackeo el MD5 offline (hashcat/rainbow) → password en claro.
> 4. **Confirma:** me logueo como carlos y borro su cuenta.

^offline-cracking

## Labs — MFA

### 2FA simple bypass

> [!example]- Solución
> **Aísla:** MFA → [[Bypass de MFA]]
>
> 1. El flujo es: user+pass → página de código 2FA. Sospecho que la sesión ya queda autenticada tras el paso 1.
> 2. Tras enviar user+pass, en vez de completar el código navego **directo** a `/my-account`.
> 3. **Confirma:** entra sin pedir el código.

^mfa-simple

### 2FA broken logic

> [!example]- Solución
> **Aísla:** [[Bypass de MFA]]
>
> 1. En el paso 1, una cookie/param `verify=<usuario>` dice de quién es el código — y el código se **genera** al setear ese valor, no está atado a la sesión.
> 2. Logueo con mi cuenta, pero cambio `verify=carlos`: el server genera y "envía" el código de carlos.
> 3. El código es de 4 dígitos sin rate limit: Intruder 0000–9999 sobre `mfa-code` con `verify=carlos`.
> 4. **Confirma:** entro a la cuenta de carlos.

^mfa-logica

### 2FA bypass using a brute-force attack

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[Bypass de MFA]]
>
> 1. Código de 4 dígitos; el rate limit cierra la sesión tras varios intentos, pero se puede sortear re-logueando antes de cada intento (macro en Burp que rehace el login y mantiene la sesión viva).
> 2. Configuro la macro (session handling rule) + Intruder sobre `mfa-code` 0000–9999.
> 3. **Confirma:** el código correcto da 302 a `/my-account`. Verificar la config de macro contra el lab vivo.

^mfa-bruteforce

## Labs — reset de contraseña

### Password reset broken logic

> [!example]- Solución
> **Aísla:** reset roto → [[Reset de contraseña - lógica rota]]
>
> 1. Pido reset de mi cuenta y sigo el link. El POST final que setea el password lleva un parámetro `username` (además del token).
> 2. Ese `username` es manipulable y el token no está atado a él: lo cambio a `carlos`.
> 3. **Payload:** POST de reset con `username=carlos` y el password nuevo que yo elijo.
> 4. **Confirma:** el password de carlos queda bajo mi control; me logueo.

^reset-logica

### Password reset poisoning via middleware

> [!example]- Solución
> **Aísla:** reset poisoning → [[Host header - password reset poisoning]]
>
> 1. El link de reset se arma con el `Host` (o `X-Forwarded-Host`) de la request que lo origina.
> 2. Pido el reset de carlos pero envenéno `X-Forwarded-Host: COLLAB`: el mail de carlos llevará un link que apunta a mi Collaborator.
> 3. Cuando carlos hace clic, su **token** llega a mi Collaborator.
> 4. Uso ese token en el reset real.
> 5. **Confirma:** reseteo el password de carlos y entro.

^reset-poisoning

## Qué me llevo

- [ ] Validar → [[Enumeración de usuarios por discrepancia]] · [[Bypass de MFA]] · [[Reset de contraseña - lógica rota]] · [[Gestión de sesión - cookie persistente débil]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Cruza con [[MOC - Gestión de sesión]] y [[MOC - Host header]] (reset poisoning)

## Notas

El MFA por fuerza bruta queda marcado (depende del rate limit actual y de una macro). El resto, alta confianza.
