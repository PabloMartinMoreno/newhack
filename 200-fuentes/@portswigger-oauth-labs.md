---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/oauth"
formato: curso
leido: 
aliases:
  - PortSwigger OAuth
tags:
  - dominio/web
---

# @portswigger-oauth-labs

## De qué va

Academy de PortSwigger, módulo **OAuth authentication**. Seis labs: bypass por implicit flow, linking forzado, robo de code/token por `redirect_uri`, open redirect, SSRF por registro dinámico OpenID. Ejes en [[MOC - OAuth]].

## Progresión del módulo

Implicit flow (confianza en datos del cliente) → CSRF de vinculación (sin `state`) → `redirect_uri` a atacante (robo de code) → open redirect encadenado (robo de token) → proxy page → SSRF por `logo_uri` en registro dinámico.

## Labs

### Authentication bypass via OAuth implicit flow

> [!example]- Solución
> **Aísla:** confianza en el cliente → [[OAuth - flujo implícito y token no verificable]]
>
> 1. En el implicit flow el token vuelve al cliente y éste crea la sesión con un `POST /authenticate` que incluye `email` + `token`. El dev confía en que ese `email` es el del dueño del token.
> 2. Logueo con mi cuenta social y capturo ese POST final.
> 3. Cambio el `email` al de la víctima (carlos), dejando mi `token`.
> 4. **Confirma:** el cliente me crea sesión como carlos.

^implicit-flow

### Forced OAuth profile linking

> [!example]- Solución
> **Aísla:** CSRF de vinculación → [[OAuth - falta de state]]
>
> 1. El flujo "link your social account" no usa el parámetro `state` → es CSRF-able.
> 2. Inicio la vinculación con **mi** cuenta social y capturo la request que lleva mi `code` de linkeo (antes de que se consuma).
> 3. Armo un CSRF (en el exploit server) que dispara esa request de vinculación en el navegador de la víctima logueada.
> 4. Al hacerlo, **mi** cuenta social queda ligada a la sesión de la víctima; luego logueo con mi social.
> 5. **Confirma:** entro a la cuenta de la víctima vía mi cuenta social vinculada.

^profile-linking

### OAuth account hijacking via redirect_uri

> [!example]- Solución
> **Aísla:** redirect_uri débil → [[OAuth - redirect_uri mal validado]]
>
> 1. El `redirect_uri` no se valida estricto: el servidor de autorización manda el `code` a donde yo diga.
> 2. Armo un link de autorización con `redirect_uri=https://EXPLOIT-SERVER` y se lo mando a la víctima logueada en el proveedor.
> 3. Al abrirlo, su `code` llega a mi access log en vez de al cliente.
> 4. Canjeo ese `code` completando el flujo en mi sesión.
> 5. **Confirma:** entro a la cuenta de la víctima.

^redirect-uri

### Stealing OAuth access tokens via an open redirect

> [!example]- Solución
> **Aísla:** [[OAuth - redirect_uri mal validado]] + [[Open redirect]]
>
> 1. Ahora `redirect_uri` solo acepta rutas del cliente, pero una de esas rutas tiene un **open redirect**.
> 2. Encadeno: `redirect_uri=<ruta-del-cliente-con-open-redirect>` que a su vez redirige al exploit server, arrastrando el token (va en el fragmento `#`).
> 3. En el exploit server, un script lee `location.hash` y lo exfiltra a Collaborator.
> 4. **Confirma:** el access token de la víctima llega a mi server; lo uso contra la API.

^open-redirect

### Stealing OAuth access tokens via a proxy page

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[OAuth - redirect_uri mal validado]]
>
> 1. Sin open redirect directo: hay que abusar de una **página del cliente** que reenvíe datos (recursos de terceros, `postMessage`, o un iframe anidado) para sacar el fragmento con el token.
> 2. Apunto `redirect_uri` a esa página y monto el exploit que capta el `postMessage`/recurso y exfiltra el token.
> 3. **Confirma:** el token llega al atacante. Verificar el mecanismo exacto de la proxy page contra el lab vivo.

^proxy-page

### SSRF via OpenID dynamic client registration

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** registro dinámico → [[OAuth - SSRF por registro dinámico]]
>
> 1. El proveedor permite **registro dinámico** de clientes (`POST /reg`) y acepta un `logo_uri` que luego el server busca/renderiza.
> 2. Registro un cliente con `logo_uri` apuntando a la metadata interna de la nube.
> 3. **Payload:** `{"logo_uri":"http://169.254.169.254/latest/meta-data/iam/security-credentials/admin", ...}`, luego fuerzo que el server cargue el logo (p. ej. abriendo la pantalla que lo muestra con el `client_id` registrado).
> 4. **Confirma:** la respuesta refleja la metadata interna. Verificar el flujo de disparo del fetch contra el lab vivo.

^openid-ssrf

## Qué me llevo

- [ ] Validar → [[OAuth - flujo implícito y token no verificable]] · [[OAuth - redirect_uri mal validado]] · [[OAuth - falta de state]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Parámetros clave (`redirect_uri`, `state`, `response_type`, `scope`) → [[MOC - OAuth]]

## Notas

Proxy page y OpenID SSRF quedan marcados. OAuth cruza con [[MOC - SSRF]] y [[Open redirect]].
