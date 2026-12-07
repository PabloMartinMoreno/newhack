---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/websockets"
formato: curso
leido: 
aliases:
  - PortSwigger WebSockets
tags:
  - dominio/web
---

# @portswigger-websockets-labs

## De qué va

Academy de PortSwigger, módulo **WebSockets**. Tres labs: manipular mensajes, manipular el handshake, y cross-site WebSocket hijacking. Ejes en [[MOC - WebSocket]].

## Progresión del módulo

Inyectar en el mensaje → manipular el handshake (y evadir filtro con XFF) → CSWSH (handshake sin token).

## Labs

### Manipulating WebSocket messages to exploit vulnerabilities

> [!example]- Solución
> **Aísla:** inyección en el canal → [[WebSocket - inyección en mensajes]]
> El chat manda JSON por WS. Interceptar con Burp y cambiar el mensaje a `<img src=x onerror=alert(1)>` → XSS almacenado sobre el soporte.

^inyeccion-mensaje

### Manipulating the WebSocket handshake to exploit vulnerabilities

> [!example]- Solución
> **Aísla:** manipular handshake → [[WebSocket - inyección en mensajes]]
> El payload XSS se filtra, pero el filtro se liga a la IP. Reconectar el handshake agregando `X-Forwarded-For: 1.1.1.1` para resetear el bloqueo y reenviar el payload.

^handshake

### Cross-site WebSocket hijacking

> [!example]- Solución
> **Aísla:** CSWSH → [[WebSocket - cross-site hijacking]]
> El handshake no tiene token CSRF ni valida `Origin`. Página atacante abre un WS a la víctima, pide el historial de chat (`READY`) y exfiltra los mensajes (con credenciales de la víctima) a Collaborator.

^cswsh

## Qué me llevo

- [ ] Validar → [[WebSocket - inyección en mensajes]] · [[WebSocket - cross-site hijacking]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Hueco azul: el canal WS no lo inspecciona ninguna fuente (documentado en [[MOC - WebSocket]])

## Notas

Alta confianza en los tres. CSWSH es `CWE-1385` (falta de validación de Origin en WS).
