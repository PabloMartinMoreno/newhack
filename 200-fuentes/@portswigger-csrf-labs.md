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
> **Aísla:** sin token → [[CSRF entrega - matriz de referencia]]
>
> 1. `POST /my-account/change-email` cambia el email y **no** lleva token CSRF ni ninguna otra defensa. La sesión va por cookie que el navegador adjunta sola.
> 2. Armo en el exploit server un formulario que postea a ese endpoint con el email del atacante, y lo auto-envío con JS.
> 3. **PoC:**
>    ```html
>    <form action="https://TARGET/my-account/change-email" method="POST">
>      <input type="hidden" name="email" value="hacker@evil.net">
>    </form>
>    <script>document.forms[0].submit()</script>
>    ```
> 4. **Confirma:** entregado a la víctima logueada, su email cambia.

^sin-defensa

### CSRF where token validation depends on request method

> [!example]- Solución
> **Aísla:** validación por método → [[CSRF entrega - matriz de referencia]]
>
> 1. El cambio de email valida el token **solo en POST**. En GET no lo mira.
> 2. Reescribo la acción como `GET` y suelto el parámetro `csrf`.
> 3. **PoC:** form con `method="GET"` a `/my-account/change-email?email=hacker@evil.net`, auto-enviado.
> 4. **Confirma:** el email cambia sin token.

^token-metodo

### CSRF where token validation depends on token being present

> [!example]- Solución
> **Aísla:** validación por presencia → [[CSRF entrega - matriz de referencia]]
>
> 1. El server valida el token **solo si el parámetro existe**: si falta `csrf`, no valida nada.
> 2. Armo el POST sin el campo `csrf`.
> 3. **PoC:** form POST con solo `email`, sin `csrf`.
> 4. **Confirma:** el email cambia.

^token-presencia

### CSRF where token is not tied to user session

> [!example]- Solución
> **Aísla:** token no atado a sesión → [[CSRF entrega - matriz de referencia]]
>
> 1. Los tokens son válidos para cualquier usuario (pool global), no atados a la sesión de quien los pide.
> 2. Capturo un token válido **desde mi propia cuenta** y lo pego en el form que sirvo a la víctima.
> 3. **PoC:** form POST con `email` + mi `csrf` capturado.
> 4. **Confirma:** el email de la víctima cambia usando mi token.

^token-no-sesion

### CSRF where token is tied to a non-session cookie

> [!example]- Solución
> **Aísla:** token atado a cookie no-sesión → [[CSRF entrega - matriz de referencia]]
>
> 1. El token se valida contra una cookie `csrfKey` que **no** es la de sesión. Si controlo esa cookie en el navegador de la víctima, puedo usar mi par (token + csrfKey).
> 2. Encuentro un punto para **fijar cookies** (p. ej. un parámetro reflejado en `Set-Cookie`, como la búsqueda que setea `lastSearchTerm`).
> 3. Desde el exploit server: primero inyecto mi `csrfKey` en la víctima, luego envío el form con mi `csrf` correspondiente.
> 4. **Confirma:** el email cambia (mi token valida contra la csrfKey que yo fijé).

^token-cookie-no-sesion

### CSRF where token is duplicated in a cookie

> [!example]- Solución
> **Aísla:** double-submit → [[CSRF entrega - matriz de referencia]]
>
> 1. Defensa "double submit": el server solo chequea que el token del form **sea igual** a la cookie `csrf`, sin secreto server-side.
> 2. Si fijo la cookie `csrf=fake` y mando `csrf=fake` en el form, coinciden y pasa.
> 3. **PoC:** fijar `csrf=fake` (vía inyección de cookie) y form POST con `csrf=fake` + email.
> 4. **Confirma:** el email cambia.

^token-double-submit

### SameSite Lax bypass via method override

> [!example]- Solución
> **Aísla:** bypass SameSite Lax → [[MOC - CSRF]]
>
> 1. La cookie de sesión es `SameSite=Lax` (default): se envía en navegaciones **GET top-level**, no en POST cross-site.
> 2. El endpoint acepta override de método (`_method=POST`), así que puedo ejecutar la acción con un GET top-level.
> 3. **PoC:** navegación top-level a `https://TARGET/my-account/change-email?email=hacker@evil.net&_method=POST` (p. ej. `window.location` desde el exploit server).
> 4. **Confirma:** el email cambia; la cookie Lax viajó por ser GET top-level.

^samesite-lax-metodo

### SameSite Strict bypass via client-side redirect

> [!example]- Solución
> **Aísla:** bypass SameSite Strict → [[MOC - CSRF]]
>
> 1. Cookie `SameSite=Strict`: nunca se envía cross-site. Pero una petición que **se origina en el propio sitio** sí la lleva.
> 2. Encuentro un redirect **client-side** del propio sitio controlable por parámetro (p. ej. tras postear un comentario redirige a una URL que yo influyo).
> 3. Encadeno: el exploit navega al endpoint on-site del redirect, y el redirect final dispara la acción como same-site, con la cookie Strict.
> 4. **Confirma:** la acción (p. ej. cambio de email) se ejecuta.

^samesite-strict-redirect

### SameSite Strict bypass via sibling domain

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** bypass SameSite Strict por dominio hermano → [[MOC - CSRF]]
>
> 1. Cookie `Strict`. Hay un subdominio hermano (mismo site registrable) con un XSS — típicamente en un endpoint de chat/WebSocket.
> 2. Desde ese subdominio confiado, la petición cuenta como same-site y lleva la cookie.
> 3. Uso el XSS del hermano para originar la petición de cambio (o montar un WebSocket que ejecute la acción).
> 4. **Confirma:** acción ejecutada. Verificar el endpoint exacto del hermano contra el lab vivo.

^samesite-strict-hermano

### SameSite Lax bypass via cookie refresh

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** bypass SameSite Lax por refresco → [[MOC - CSRF]]
>
> 1. Lax tiene una ventana: durante ~2 minutos tras setearse, algunos navegadores envían la cookie incluso en POST top-level.
> 2. Fuerzo un **refresco** de la cookie de sesión disparando un flujo OAuth/SSO en navegación top-level, y dentro de esa ventana lanzo el CSRF.
> 3. **PoC:** abrir en secuencia el login social que re-setea la cookie, luego el form CSRF.
> 4. **Confirma:** acción ejecutada. Verificar los pasos del flujo OAuth contra el lab vivo.

^samesite-lax-refresco

### CSRF where Referer validation depends on header being present

> [!example]- Solución
> **Aísla:** bypass de Referer ausente → [[CSRF entrega - matriz de referencia]]
>
> 1. La defensa valida el `Referer` **solo si está presente**: si falta, pasa.
> 2. Suprimo el `Referer` desde la página atacante.
> 3. **PoC:** en el exploit server, `<meta name="referrer" content="no-referrer">` + el form CSRF auto-enviado.
> 4. **Confirma:** acción ejecutada sin `Referer`.

^referer-ausente

### CSRF with broken Referer validation

> [!example]- Solución
> **Aísla:** validación de Referer rota → [[CSRF entrega - matriz de referencia]]
>
> 1. La defensa valida que el `Referer` **contenga** el dominio objetivo (comparación por substring), no que empiece por él.
> 2. Meto el dominio objetivo en el query string de mi URL atacante, y fuerzo que el `Referer` completo se envíe.
> 3. **PoC:** alojar el exploit en `https://attacker.com/?TARGET-DOMAIN` + `<meta name="referrer" content="unsafe-url">` para mandar la URL entera.
> 4. **Confirma:** el `Referer` contiene el dominio objetivo como substring y la validación pasa.

^referer-roto

## Qué me llevo

- [ ] Validar → variantes de [[MOC - CSRF]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Plantillas de PoC (auto-submit, double-submit, meta referrer) → [[MOC - CSRF]]

## Notas

Los dos de SameSite por dominio hermano y por refresco quedan marcados para verificar; el resto es de alta confianza.
