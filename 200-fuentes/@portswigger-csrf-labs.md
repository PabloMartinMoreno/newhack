---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/csrf"
formato: curso
leido: 
aliases:
  - PortSwigger CSRF
tags:
  - dominio/web
---

# @portswigger-csrf-labs

## De qué va

Academy de PortSwigger, módulo **Cross-site request forgery (CSRF)**. Doce labs: desde sin defensa hasta bypass de validación de token, de cookie `SameSite` y de `Referer`. Ejes en [[MOC - CSRF]].

## Progresión del módulo

Sin defensa → fallos de validación del token (método, presencia, no atado a sesión, atado a cookie no-sesión, duplicado en cookie) → bypass de `SameSite` (Lax por método, Strict por redirect on-site, Strict por dominio hermano, Lax por refresco) → bypass de `Referer` (ausente, validación rota).

## Labs

### CSRF vulnerability with no defenses

> [!example]- Solución
> **Aísla:** sin token → [[CSRF - formulario auto-enviado]]
> Form en el exploit server que postea a `/my-account/change-email` con auto-submit (`<form action=… method=POST>…<script>document.forms[0].submit()</script>`).

^sin-defensa

### Token validation depends on request method

> [!example]- Solución
> **Aísla:** validación por método
> Valida el token solo en POST. Reenviar como GET sin el parámetro `csrf`.

^token-metodo

### Token validation depends on token being present

> [!example]- Solución
> **Aísla:** validación por presencia
> Si no hay parámetro `csrf`, no valida. Omitirlo por completo.

^token-presencia

### Token is not tied to user session

> [!example]- Solución
> **Aísla:** token no atado a sesión
> Los tokens son de un pool global. Capturar un token válido propio y usarlo en el form servido a la víctima.

^token-no-sesion

### Token is tied to a non-session cookie

> [!example]- Solución
> **Aísla:** token atado a cookie no-sesión
> El token se valida contra una cookie `csrfKey` distinta de la de sesión. Fijar esa cookie en el navegador de la víctima (vía inyección de cookie en otro endpoint) y usar el token que le corresponde.

^token-cookie-no-sesion

### Token is duplicated in a cookie

> [!example]- Solución
> **Aísla:** double-submit
> Valida que el token del form == cookie `csrf`. Sin secreto server-side: fijar la cookie `csrf=fake` por inyección y poner `csrf=fake` en el form.

^token-double-submit

### SameSite Lax bypass via method override

> [!example]- Solución
> **Aísla:** bypass SameSite Lax
> Cookie Lax permite GET top-level. El endpoint acepta `_method=POST`. Navegación top-level GET con `_method=POST` ejecuta la acción.

^samesite-lax-metodo

### SameSite Strict bypass via client-side redirect

> [!example]- Solución
> **Aísla:** bypass SameSite Strict
> Encadenar un redirect del propio sitio (client-side, con parámetro controlable) para que la petición final sea same-site y lleve la cookie Strict.

^samesite-strict-redirect

### SameSite Strict bypass via sibling domain

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** bypass SameSite Strict por dominio hermano
> Abusar de un subdominio hermano confiado (p. ej. un XSS en un endpoint WebSocket/chat del mismo site registrable) para originar la petición como same-site.

^samesite-strict-hermano

### SameSite Lax bypass via cookie refresh

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** bypass SameSite Lax por refresco
> Forzar que el navegador refresque la cookie de sesión por un flujo OAuth/SSO en navegación top-level, dentro de la ventana de 2 minutos en que Lax trata la cookie como enviable.

^samesite-lax-refresco

### Referer validation depends on header being present

> [!example]- Solución
> **Aísla:** bypass de Referer ausente
> Si falta `Referer`, no valida. Suprimirlo desde la página atacante con `<meta name="referrer" content="no-referrer">`.

^referer-ausente

### CSRF with broken Referer validation

> [!example]- Solución
> **Aísla:** validación de Referer rota
> Valida que el `Referer` contenga el dominio objetivo (substring). Incluirlo en el query string de la URL atacante: `https://attacker.com/csrf?TARGET-DOMAIN`, y usar `Referrer-Policy: unsafe-url` para enviar la URL completa.

^referer-roto

## Qué me llevo

- [ ] Validar → variantes de [[MOC - CSRF]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Plantillas de PoC (auto-submit, double-submit, meta referrer) → [[CSRF - matriz de referencia]]

## Notas

Los dos de SameSite por dominio hermano y por refresco quedan marcados para verificar; el resto es de alta confianza.
