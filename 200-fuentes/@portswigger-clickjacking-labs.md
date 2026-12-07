---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/clickjacking"
formato: curso
leido: 
aliases:
  - PortSwigger clickjacking
tags:
  - dominio/web
---

# @portswigger-clickjacking-labs

## De qué va

Academy de PortSwigger, módulo **Clickjacking**. Cinco labs: básico, con prefill por URL, con frame buster, encadenado a XSS DOM, y multistep. Ejes en [[MOC - Clickjacking]].

## Progresión del módulo

Overlay básico (aun con token CSRF) → prefill de formulario por parámetro GET → neutralizar frame buster con sandbox → disparar XSS DOM por clic → dos pasos (confirmación).

## Labs

### Basic clickjacking with CSRF token protection

> [!example]- Solución
> **Aísla:** overlay básico → [[MOC - Clickjacking]]
> El token CSRF no protege del clickjacking. En el exploit server: iframe de la página de borrado de cuenta con `opacity:0.1`, posicionado con CSS para que el botón "Delete account" quede bajo un señuelo "Click me". Ajustar `top`/`left` con el iframe visible, luego bajar opacidad.

^basico

### Clickjacking with form input data prefilled from a URL parameter

> [!example]- Solución
> **Aísla:** prefill por URL
> El formulario (p. ej. cambio de email) acepta prellenado por GET. Cargar el iframe con `?email=hacker@evil.net` para que el campo venga lleno; overlay del botón bajo el señuelo.

^prefill-url

### Clickjacking with a frame buster script

> [!example]- Solución
> **Aísla:** neutralizar frame buster
> La página tiene script anti-framing. En el iframe usar `sandbox="allow-forms"` (sin `allow-top-navigation` ni `allow-scripts`): el frame buster no puede ejecutar la navegación top, pero el form sigue enviándose.

^frame-buster

### Exploiting clickjacking vulnerability to trigger DOM-based XSS

> [!example]- Solución
> **Aísla:** clickjacking → XSS DOM → [[XSS - DOM-based]]
> El formulario de feedback tiene un XSS DOM activable por clic. Prellenar los campos con el payload por GET y superponer el botón "Submit feedback" bajo el señuelo; el clic dispara el `print()`/alert.

^xss-dom

### Multistep clickjacking

> [!example]- Solución
> **Aísla:** dos overlays
> La acción tiene confirmación (dos clics). Dos señuelos superpuestos en secuencia, cada uno sobre su botón ("Delete account" y luego "Yes"), reposicionando tras el primer clic.

^multistep

## Qué me llevo

- [ ] Validar → variantes de [[MOC - Clickjacking]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Plantilla de overlay (CSS iframe + opacity + sandbox) → [[Clickjacking - matriz de referencia]]

## Notas

Alta confianza en los cinco. Defensa: `X-Frame-Options` / `frame-ancestors` en CSP; el token CSRF no alcanza.
