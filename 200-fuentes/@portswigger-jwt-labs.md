---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/jwt"
formato: curso
leido: 
aliases:
  - PortSwigger JWT
tags:
  - dominio/web
---

# @portswigger-jwt-labs

## De qué va

Academy de PortSwigger, módulo **JWT attacks**. Ocho labs: firma no verificada, `alg:none`, clave débil, inyección de `jwk`/`jku`/`kid`, y confusión de algoritmo. Clase: [[CWE-347 - Improper Verification of Cryptographic Signature]]. Cruza con [[MOC - Autenticación]].

## Progresión del módulo

Firma no verificada → `alg:none` → clave simétrica débil (crackeo) → inyección de clave en el header (`jwk`, `jku`, `kid`) → confusión de algoritmo RS256→HS256 (con y sin clave pública expuesta).

## Labs

### JWT authentication bypass via unverified signature

> [!example]- Solución
> **Aísla:** firma no verificada → [[JWT - firma no verificada]]
>
> 1. Logueo como `wiener` y miro la cookie de sesión: es un JWT (`header.payload.firma`) con `"sub":"wiener"`.
> 2. Sospecho que el server **no verifica la firma**. Con el JWT Editor de Burp cambio el payload a `"sub":"administrator"` y dejo la firma como está.
> 3. Navego a `/admin`.
> 4. **Confirma:** panel accesible; borro a carlos.

^unverified

### JWT authentication bypass via flawed signature verification

> [!example]- Solución
> **Aísla:** `alg:none` → [[JWT - alg none]]
>
> 1. El server verifica la firma, pero acepta `"alg":"none"` (JWT "sin firma", pensado para tokens ya confiables).
> 2. Cambio el header a `{"alg":"none"}`, el payload a `"sub":"administrator"`.
> 3. Dejo la firma **vacía** pero conservo el punto final (`header.payload.`).
> 4. **Confirma:** `/admin` accesible; borro a carlos.

^alg-none

### JWT authentication bypass via weak signing key

> [!example]- Solución
> **Aísla:** clave simétrica débil → [[JWT - clave débil crackeada]]
>
> 1. El token es HS256 (simétrico). Si el secreto es débil, lo crackeo offline.
> 2. `hashcat -a 0 -m 16500 <jwt> jwt.secrets.list` → obtengo el secreto (p. ej. `secret1`).
> 3. Cargo el secreto en JWT Editor, cambio `"sub":"administrator"` y **re-firmo** con él.
> 4. **Confirma:** `/admin` accesible; borro a carlos.

^weak-key

### JWT authentication bypass via jwk header injection

> [!example]- Solución
> **Aísla:** inyección jwk → [[JWT - inyección de clave en header]]
>
> 1. El server lee la clave pública del propio header `jwk` del token en vez de una lista fija: confía en lo que yo le mando.
> 2. En JWT Editor genero un par RSA, cambio `"sub":"administrator"` y uso "Attack → Embedded JWK": embebe mi pública en el header y firma con mi privada.
> 3. **Confirma:** el server valida con mi clave; `/admin` accesible, borro a carlos.

^jwk

### JWT authentication bypass via jku header injection

> [!example]- Solución
> **Aísla:** [[JWT - inyección de clave en header]]
>
> 1. Igual que `jwk` pero la clave no va embebida: el header `jku` apunta a una **URL** con un JWK Set, y el server la descarga.
> 2. Genero un par RSA, alojo mi JWK Set público en el exploit server, y pongo `jku` apuntando ahí.
> 3. Firmo el token (con `"sub":"administrator"`) con mi privada, poniendo el `kid` que matchee mi JWK.
> 4. **Confirma:** el server baja mi clave y valida; `/admin` accesible, borro a carlos.

^jku

### JWT authentication bypass via kid header path traversal

> [!example]- Solución
> **Aísla:** [[JWT - inyección de clave en header]]
>
> 1. El header `kid` se usa como **ruta de archivo** de la clave de verificación. Con path traversal puedo apuntar a un archivo cuyo contenido yo conozca.
> 2. Apunto a un archivo de contenido predecible y vacío efectivo: `kid=../../../../../../dev/null` → la clave leída es vacía.
> 3. Firmo HS256 usando como secreto la clave vacía (base64 de la cadena vacía) y pongo `"sub":"administrator"`.
> 4. **Confirma:** el server valida con "clave vacía"; `/admin` accesible, borro a carlos.

^kid

### JWT authentication bypass via algorithm confusion

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** confusión de algoritmo → [[JWT - confusión de algoritmo]]
>
> 1. El server firma con RS256 (asimétrico) y verifica con su **clave pública**, que está expuesta en `/jwks.json`.
> 2. Confusión: si fuerzo `alg:HS256`, el server puede usar esa **pública como secreto HMAC**. Yo también la tengo → puedo firmar.
> 3. Extraigo la pública, la paso a PEM **exactamente** como la usa el server (incluidos saltos de línea), la cargo como clave HMAC en JWT Editor.
> 4. Cambio `"sub":"administrator"`, `alg` a HS256, y firmo con esa PEM.
> 5. **Confirma:** `/admin` accesible. El formato PEM exacto es delicado: verificar contra el lab vivo.

^algoritmo

### JWT authentication bypass via algorithm confusion with no exposed key

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** [[JWT - confusión de algoritmo]]
>
> 1. Misma confusión RS256→HS256 pero **sin** `/jwks.json`: hay que **derivar** la pública de dos tokens RS256 firmados.
> 2. Con `rsa_sign2n` (del toolkit `jwt_forgery`) y dos JWT capturados, calculo candidatos de la clave pública en PEM.
> 3. Pruebo cada PEM como secreto HMAC (HS256) firmando `"sub":"administrator"`.
> 4. **Confirma:** el PEM correcto da acceso a `/admin`. Derivación y formato delicados: verificar contra el lab vivo.

^algoritmo-sin-clave

## Qué me llevo

- [ ] Validar → [[JWT - firma no verificada]] · [[JWT - alg none]] · [[JWT - clave débil crackeada]] · [[JWT - inyección de clave en header]] · [[JWT - confusión de algoritmo]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Headers y ataques (`alg`, `jwk`, `jku`, `kid`, `x5u`) → [[JWT - headers - matriz de referencia]]

## Notas

Los dos de confusión de algoritmo quedan marcados (formato PEM y derivación son delicados). Herramienta: JWT Editor (Burp) como entidad, no inline.
