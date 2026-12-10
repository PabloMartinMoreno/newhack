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
>
> 1. La página de borrado de cuenta no manda `X-Frame-Options` ni `frame-ancestors`: se puede enmarcar. El token CSRF no ayuda, porque la víctima usa su propia sesión y el token va solo.
> 2. En el exploit server embebo la página víctima en un iframe y la superpongo a un señuelo.
> 3. **PoC:**
>    ```html
>    <style>
>      iframe { position:relative; width:700px; height:600px; opacity:0.0001; z-index:2; }
>      div { position:absolute; top:490px; left:60px; z-index:1; }
>    </style>
>    <div>Click me</div>
>    <iframe src="https://TARGET/my-account"></iframe>
>    ```
> 4. Ajusto `top`/`left` con el iframe visible hasta que "Delete account" quede bajo "Click me", después bajo la opacidad.
> 5. **Confirma:** el clic de la víctima borra su cuenta.

^basico

### Clickjacking with form input data prefilled from a URL parameter

> [!example]- Solución
> **Aísla:** prefill por URL → [[MOC - Clickjacking]]
>
> 1. El cambio de email acepta **prellenar** el campo por GET (`/my-account?email=...`).
> 2. Cargo el iframe ya con el email del atacante, así el único acto de la víctima es el clic.
> 3. **PoC:** igual que el básico pero `src="https://TARGET/my-account?email=hacker@evil.net"`, con el señuelo sobre "Update email".
> 4. **Confirma:** el email de la víctima queda cambiado al del atacante.

^prefill-url

### Clickjacking with a frame buster script

> [!example]- Solución
> **Aísla:** neutralizar frame buster → [[MOC - Clickjacking]]
>
> 1. La página trae un **frame buster** (JS que detecta el framing y rompe la navegación top).
> 2. El atributo `sandbox` del iframe puede quitarle al frame los permisos que el buster necesita: sin `allow-top-navigation` no puede redirigir la top, sin `allow-scripts` no corre; pero con `allow-forms` el formulario **sí** se envía.
> 3. **PoC:** iframe con `sandbox="allow-forms"` + prefill por URL + overlay del botón.
> 4. **Confirma:** el buster queda neutralizado y el clic ejecuta la acción.

^frame-buster

### Exploiting clickjacking vulnerability to trigger DOM-based XSS

> [!example]- Solución
> **Aísla:** clickjacking → XSS DOM → [[XSS - DOM-based]]
>
> 1. El formulario de feedback tiene un XSS DOM que se **dispara al enviar** (clic en "Submit feedback").
> 2. Prellenco los campos con el payload XSS por GET y superpongo el botón de envío bajo el señuelo.
> 3. **PoC:** iframe a `https://TARGET/feedback?...=<payload print()>` con overlay sobre "Submit feedback".
> 4. **Confirma:** el clic de la víctima ejecuta `print()`/`alert`.

^xss-dom

### Multistep clickjacking

> [!example]- Solución
> **Aísla:** dos overlays → [[MOC - Clickjacking]]
>
> 1. La acción destructiva pide **confirmación** (dos clics: "Delete account" y luego "Yes").
> 2. Preparo dos señuelos superpuestos, cada uno sobre su botón, y reposiciono tras el primer clic.
> 3. **PoC:** dos `<div>` señuelo en posiciones distintas sobre el iframe; el segundo cae sobre el botón de confirmación.
> 4. **Confirma:** los dos clics completan el borrado.

^multistep

## Qué me llevo

- [ ] Validar → variantes de [[MOC - Clickjacking]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Plantilla de overlay (CSS iframe + opacity + sandbox) → [[Clickjacking - matriz de referencia]]

## Notas

Alta confianza en los cinco. Defensa: `X-Frame-Options` / `frame-ancestors` en CSP; el token CSRF no alcanza.
