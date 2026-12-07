---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/access-control"
formato: curso
leido: 
aliases:
  - PortSwigger access control
  - PortSwigger IDOR
tags:
  - dominio/web
---

# @portswigger-access-control-labs

## De qué va

Academy de PortSwigger, módulo **Access control vulnerabilities**. Trece labs: controles verticales rotos (funcionalidad admin), roles manipulables, control por URL/método/Referer, y controles horizontales rotos (IDOR). Ejes en [[MOC - Broken access control]].

## Progresión del módulo

Admin sin proteger (predecible, URL en JS) → rol por parámetro/perfil → bypass de control por URL (`X-Original-URL`), por método, por Referer → IDOR por parámetro (ID predecible, GUID, fuga en redirect, password expuesto, descarga directa) → paso sin control en proceso multistep.

## Labs

### Unprotected admin functionality

> [!example]- Solución
> **Aísla:** admin sin proteger → [[Broken access control - funcionalidad admin]]
> `/robots.txt` revela `/administrator-panel`. Entrar y borrar a carlos.

^admin-robots

### Unprotected admin functionality with unpredictable URL

> [!example]- Solución
> **Aísla:** [[Broken access control - funcionalidad admin]]
> La URL del panel está hardcodeada en el JS de la página. Leer el fuente, ir a la URL.

^admin-url-js

### User role controlled by request parameter

> [!example]- Solución
> **Aísla:** rol por parámetro → [[Broken access control - escalada de rol]]
> Cookie `Admin=false`. Cambiar a `Admin=true` y acceder al panel.

^rol-parametro

### User role can be modified in user profile

> [!example]- Solución
> **Aísla:** [[Broken access control - escalada de rol]]
> El update de perfil (JSON) acepta `roleid`. Agregar `"roleid":2` para volverse admin.

^rol-perfil

### URL-based access control can be circumvented

> [!example]- Solución
> **Aísla:** bypass por URL → [[Broken access control - bypass de control]]
> Front-end bloquea `/admin` pero el back soporta `X-Original-URL`. `GET / ` con `X-Original-URL: /admin/delete?username=carlos`.

^bypass-url

### Method-based access control can be circumvented

> [!example]- Solución
> **Aísla:** bypass por método → [[Broken access control - bypass de control]]
> El control solo cubre POST. Reenviar la acción admin como GET (o verbo alterno) con los parámetros en la query.

^bypass-metodo

### User ID controlled by request parameter

> [!example]- Solución
> **Aísla:** IDOR → [[IDOR - referencia directa a objeto]]
> `?id=carlos` → cambiar a otro usuario, leer su API key.

^idor-parametro

### User ID controlled by request parameter, with unpredictable user IDs (GUIDs)

> [!example]- Solución
> **Aísla:** [[IDOR - referencia directa a objeto]]
> El `id` es GUID. Hallar el GUID de la víctima en un post/comentario suyo, luego usarlo.

^idor-guid

### User ID controlled by request parameter with data leakage in redirect

> [!example]- Solución
> **Aísla:** [[IDOR - referencia directa a objeto]]
> Pedir `?id=carlos` redirige al home, pero el cuerpo de la respuesta 302 filtra sus datos antes del redirect (ver en Burp).

^idor-redirect-leak

### User ID controlled by request parameter with password disclosure

> [!example]- Solución
> **Aísla:** [[IDOR - referencia directa a objeto]]
> La página de perfil del admin trae el password en un campo (prellenado en el form). Acceder como admin vía el parámetro y leer el valor del input.

^idor-password

### Insecure direct object references

> [!example]- Solución
> **Aísla:** IDOR en archivos → [[IDOR - referencia directa a objeto]]
> El chat guarda transcripciones en `/download-transcript/N.txt`. Pedir `1.txt` → datos de otro usuario.

^idor-archivos

### Multi-step process with no access control on one step

> [!example]- Solución
> **Aísla:** paso sin control → [[Broken access control - proceso multistep]]
> El cambio de rol admin tiene 2 pasos; el paso final (confirmación POST) no revalida privilegios. Enviarlo directo como usuario normal.

^multistep

### Referer-based access control

> [!example]- Solución
> **Aísla:** bypass por Referer → [[Broken access control - bypass de control]]
> `/admin/...` valida `Referer: .../admin`. Como usuario normal, enviar la acción admin con esa cabecera Referer falsificada.

^referer

## Qué me llevo

- [ ] Validar → [[IDOR - referencia directa a objeto]] · [[Broken access control - escalada de rol]] · [[Broken access control - bypass de control]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Cabeceras de bypass (`X-Original-URL`, `X-Rewrite-URL`, Referer) → [[Bypass de control de acceso - matriz de referencia]]

## Notas

Alta confianza en los trece. La clase es siempre acceso roto (vertical u horizontal); el vector (parámetro, cabecera, paso) lo indexa el MOC.
