---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/prototype-pollution"
formato: curso
leido: 
aliases:
  - PortSwigger prototype pollution
tags:
  - dominio/web
---

# @portswigger-prototype-pollution-labs

## De qué va

Academy de PortSwigger, módulo **Prototype pollution**. Nueve labs en dos lados: cliente (XSS DOM vía contaminación) y servidor (escalada de privilegios, RCE, exfil). El lado es el eje raíz. Ejes en [[MOC - Prototype pollution]].

## Progresión del módulo

Cliente: XSS DOM por contaminación → vector alternativo → vía browser APIs → vía librería de terceros. Servidor: escalada de privilegios → detección sin reflejo → bypass de filtro → RCE → exfil de datos.

## Labs — lado cliente

### DOM XSS via client-side prototype pollution

> [!example]- Solución
> **Aísla:** contaminación de cliente → [[Prototype pollution - cliente a XSS DOM]]
> Hallar la fuente (`location.search` parseado a objeto) y el gadget (`config.transport_url` sin valor propio). `?__proto__[transport_url]=data:,alert(1);` contamina y dispara XSS.

^cliente-xss

### DOM XSS via an alternative prototype pollution vector

> [!example]- Solución
> **Aísla:** [[Prototype pollution - cliente a XSS DOM]]
> Mismo patrón con `constructor.prototype` en vez de `__proto__`: `?__proto__.hitCallback=alert(document.cookie)` o vía `constructor[prototype][...]`.

^cliente-alternativo

### Client-side prototype pollution via browser APIs

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[Prototype pollution - cliente a XSS DOM]]
> La contaminación viaja por una browser API (p. ej. que parsea la URL). Identificar fuente/gadget con DOM Invader y construir la cadena.

^cliente-browser-api

### Client-side prototype pollution in third-party libraries

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[Prototype pollution - cliente a XSS DOM]]
> El gadget vive en una librería externa. DOM Invader para hallar la fuente; contaminar la propiedad que la librería lee como sink.

^cliente-libreria

## Labs — lado servidor

### Privilege escalation via server-side prototype pollution

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** contaminación de servidor → [[Prototype pollution - servidor a escalada]]
> El update de perfil hace merge recursivo. Enviar `"__proto__":{"isAdmin":true}` en el JSON → la propiedad se hereda y la cuenta queda admin.

^servidor-privesc

### Detecting server-side prototype pollution without polluted property reflection

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[Prototype pollution - servidor a escalada]]
> Sin reflejo: contaminar una propiedad que cambie el comportamiento observable (`"__proto__":{"status":555}` o afectar el content-type/opciones de parseo) y detectar por el efecto lateral.

^servidor-deteccion

### Bypassing flawed input filters for server-side prototype pollution

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[Prototype pollution - servidor a escalada]]
> El filtro quita `__proto__`. Usar `constructor.prototype` o claves con codificación/duplicado que el filtro no cubra.

^servidor-bypass-filtro

### Remote code execution via server-side prototype pollution

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** [[Prototype pollution - servidor a RCE]]
> Contaminar una opción que Node pasa a `child_process` (p. ej. `NODE_OPTIONS`, `shell`, `env.evil` con `--eval`) → ejecución al spawnear un proceso.

^servidor-rce

### Exfiltrating sensitive data via server-side prototype pollution

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** [[Prototype pollution - servidor a RCE]]
> Contaminar `argv0`/opciones de spawn o un parámetro de red para desviar/exfiltrar la salida de un proceso a Collaborator.

^servidor-exfil

## Qué me llevo

- [ ] Validar → [[Prototype pollution - cliente a XSS DOM]] · [[Prototype pollution - servidor a escalada]] · [[Prototype pollution - servidor a RCE]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Claves (`__proto__` vs `constructor.prototype`), gadgets y sinks → [[Prototype pollution - gadgets - matriz de referencia]]
- [ ] Herramienta DOM Invader → entidad [[Burp Suite]], no inline

## Notas

Lado cliente de alta confianza; lado servidor casi todo marcado (gadgets Node dependen de versión). El lado (cliente/servidor) es el eje raíz: no son la misma técnica.
