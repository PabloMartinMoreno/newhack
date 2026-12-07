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
> El server no verifica la firma. Cambiar el payload `"sub":"administrator"` (dejar la firma como esté) y acceder a `/admin`.

^unverified

### JWT authentication bypass via flawed signature verification

> [!example]- Solución
> **Aísla:** `alg:none` → [[JWT - alg none]]
> Acepta `"alg":"none"`. Poner el header a `none`, payload `sub:administrator`, y quitar la firma (dejar el punto final).

^alg-none

### JWT authentication bypass via weak signing key

> [!example]- Solución
> **Aísla:** clave simétrica débil → [[JWT - clave débil crackeada]]
> HS256 con secreto débil. `hashcat -m 16500 token jwt.secrets.list` → obtener el secreto, re-firmar el token con `sub:administrator`.

^weak-key

### JWT authentication bypass via jwk header injection

> [!example]- Solución
> **Aísla:** inyección jwk → [[JWT - inyección de clave en header]]
> Generar par RSA, embeber la pública en el header `jwk` y firmar con la privada. El server confía en la clave embebida. (Burp JWT Editor: "Embedded JWK".)

^jwk

### JWT authentication bypass via jku header injection

> [!example]- Solución
> **Aísla:** [[JWT - inyección de clave en header]]
> Alojar un JWK Set en el exploit server, apuntar `jku` ahí y firmar con esa privada.

^jku

### JWT authentication bypass via kid header path traversal

> [!example]- Solución
> **Aísla:** [[JWT - inyección de clave en header]]
> `kid` se usa como ruta de archivo de clave. `kid=../../../../dev/null` → clave = vacío; firmar HS256 con clave vacía (base64 de "").

^kid

### JWT authentication bypass via algorithm confusion

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** confusión de algoritmo → [[JWT - confusión de algoritmo]]
> El server verifica RS256 con una pública expuesta (`/jwks.json`). Usar esa pública (formato PEM exacto) como secreto HMAC y firmar el token con HS256: el server la usa como clave simétrica.

^algoritmo

### JWT authentication bypass via algorithm confusion with no exposed key

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** [[JWT - confusión de algoritmo]]
> Sin pública expuesta: derivarla de dos tokens firmados con `rsa_sign2n` (jwt_forgery), luego igual que arriba (HS256 con la PEM derivada).

^algoritmo-sin-clave

## Qué me llevo

- [ ] Validar → [[JWT - firma no verificada]] · [[JWT - alg none]] · [[JWT - clave débil crackeada]] · [[JWT - inyección de clave en header]] · [[JWT - confusión de algoritmo]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Headers y ataques (`alg`, `jwk`, `jku`, `kid`, `x5u`) → [[JWT - headers - matriz de referencia]]

## Notas

Los dos de confusión de algoritmo quedan marcados (formato PEM y derivación son delicados). Herramienta: JWT Editor (Burp) como entidad, no inline.
