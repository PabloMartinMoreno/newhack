---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/host-header"
formato: curso
leido: 
aliases:
  - PortSwigger Host header
tags:
  - dominio/web
---

# @portswigger-host-header-labs

## De qué va

Academy de PortSwigger, módulo **HTTP Host header attacks**. Siete labs: password reset poisoning, bypass de autenticación, cache poisoning por request ambiguo, SSRF basado en routing, y bypass de validación por estado de conexión. Ejes en [[MOC - Host header]].

## Progresión del módulo

Reset poisoning básico → bypass de auth (Host confiado) → cache poisoning por Host ambiguo → routing-based SSRF → SSRF por parsing defectuoso → bypass de validación por estado de conexión → reset poisoning por dangling markup.

## Labs

### Basic password reset poisoning

> [!example]- Solución
> **Aísla:** reset poisoning → [[Host header - password reset poisoning]]
> El link de reset usa el `Host`. Pedir reset de carlos con `Host: EXPLOIT-SERVER` → el token de carlos llega al log del exploit server; usarlo.

^reset-basico

### Host header authentication bypass

> [!example]- Solución
> **Aísla:** bypass de auth → [[Host header - bypass de acceso]]
> `/admin` solo accesible "desde localhost". Enviar `Host: localhost` → el back lo trata como interno.

^auth-bypass

### Web cache poisoning via ambiguous requests

> [!example]- Solución
> **Aísla:** cache poisoning → [[Web cache poisoning - por Host]]
> Duplicar el header `Host`: el cache usa uno y el back otro. Inyectar un `Host` malicioso que se refleja en un `<script src>` absoluto y queda cacheado.

^cache-ambiguo

### Routing-based SSRF

> [!example]- Solución
> **Aísla:** SSRF por routing → [[Host header - routing SSRF]]
> El front rutea según el `Host`. Ponerlo a `192.168.0.X` (barrer con Intruder) para alcanzar el panel admin interno.

^routing-ssrf

### SSRF via flawed request parsing

> [!example]- Solución
> **Aísla:** [[Host header - routing SSRF]]
> El front rutea por la URL absoluta de la request line pero valida el `Host`. `GET https://TARGET/ HTTP/1.1` con `Host: 192.168.0.X` → el ruteo va al interno.

^ssrf-parsing

### Host validation bypass via connection-state attack

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** estado de conexión → [[Host header - routing SSRF]]
> El server valida el `Host` solo en la primera request de la conexión y reutiliza la decisión. Enviar dos requests en la misma conexión: la 1ª con Host válido, la 2ª con el Host interno malicioso. Requiere HTTP/1.1 keep-alive y desactivar normalización en Repeater.

^connection-state

### Password reset poisoning via dangling markup

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[Host header - password reset poisoning]] + [[XSS - dangling markup injection]]
> Inyectar en el `Host`/campo reflejado del email de reset un markup colgante que exfiltre el contenido del correo (incluido el token) a Collaborator.

^reset-dangling

## Qué me llevo

- [ ] Validar → [[Host header - password reset poisoning]] · [[Host header - bypass de acceso]] · [[Host header - routing SSRF]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Cabeceras de override (`X-Forwarded-Host`, `X-Host`, Host duplicado) → [[Host header - cabeceras - matriz de referencia]]

## Notas

Connection-state y dangling markup quedan marcados. Reset poisoning cruza con [[@portswigger-authentication-labs]] (lab "via middleware").
