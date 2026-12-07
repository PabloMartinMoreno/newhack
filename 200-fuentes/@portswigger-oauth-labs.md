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
> **Aísla:** confianza en el cliente → [[OAuth - implicit flow inseguro]]
> Tras el implicit flow, el cliente postea `email`/`token` para crear sesión. Cambiar el `email` al de la víctima en ese POST → sesión como víctima.

^implicit-flow

### Forced OAuth profile linking

> [!example]- Solución
> **Aísla:** CSRF de vinculación → [[OAuth - falta de state]]
> El flujo de "link social account" no usa `state`. CSRF que vincula la cuenta social del atacante a la sesión de la víctima; luego loguear con la social.

^profile-linking

### OAuth account hijacking via redirect_uri

> [!example]- Solución
> **Aísla:** redirect_uri débil → [[OAuth - redirect_uri abierto]]
> El `redirect_uri` no se valida estricto. Enviar a la víctima un link de autorización con `redirect_uri=EXPLOIT-SERVER` → el `code` llega al atacante; canjearlo.

^redirect-uri

### Stealing OAuth access tokens via an open redirect

> [!example]- Solución
> **Aísla:** [[OAuth - redirect_uri abierto]] + [[Open redirect]]
> `redirect_uri` solo acepta rutas del cliente, pero una tiene open redirect. Encadenar para que el token (en el fragmento) termine en el exploit server.

^open-redirect

### Stealing OAuth access tokens via a proxy page

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[OAuth - redirect_uri abierto]]
> Sin open redirect directo, abusar de una página del cliente que incluye recursos/postMessage para reenviar el fragmento con el token al atacante.

^proxy-page

### SSRF via OpenID dynamic client registration

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** registro dinámico → [[OAuth - SSRF por registro dinámico]]
> El endpoint de registro OpenID acepta `logo_uri`. Registrar un cliente con `logo_uri` apuntando a la metadata interna (169.254.169.254); el server la busca y refleja.

^openid-ssrf

## Qué me llevo

- [ ] Validar → [[OAuth - implicit flow inseguro]] · [[OAuth - redirect_uri abierto]] · [[OAuth - falta de state]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Parámetros clave (`redirect_uri`, `state`, `response_type`, `scope`) → [[OAuth - parámetros - matriz de referencia]]

## Notas

Proxy page y OpenID SSRF quedan marcados. OAuth cruza con [[MOC - SSRF]] y [[Open redirect]].
