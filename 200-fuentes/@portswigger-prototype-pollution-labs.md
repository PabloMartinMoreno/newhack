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
> **Aísla:** contaminación de cliente → [[Prototype pollution - gadget del lado del cliente]]
>
> 1. Patrón de 3 piezas: una **fuente** (input que llega al prototipo), un **gadget** (propiedad que el código lee sin tener valor propio) y un **sink** (donde ese valor ejecuta).
> 2. Fuente: el JS parsea `location.search` a un objeto mergeando claves. Gadget: `config.transport_url` se usa sin valor por defecto y termina en un `<script src>`.
> 3. Contamino el prototipo vía query para inyectar ese gadget.
> 4. **Payload:** `?__proto__[transport_url]=data:,alert(1);`.
> 5. **Confirma:** el `transport_url` heredado se usa como src de script → salta el `alert`.

^cliente-xss

### DOM XSS via an alternative prototype pollution vector

> [!example]- Solución
> **Aísla:** [[Prototype pollution - gadget del lado del cliente]]
>
> 1. Mismo patrón, pero `__proto__` no sirve (filtrado o no funciona): uso el vector alternativo `constructor.prototype`.
> 2. Encuentro el gadget (p. ej. `hitCallback` que se invoca como función).
> 3. **Payload:** `?__proto__.hitCallback=alert(document.cookie)` o la forma `?constructor[prototype][hitCallback]=alert(1)`.
> 4. **Confirma:** el callback contaminado se ejecuta.

^cliente-alternativo

### Client-side prototype pollution via browser APIs

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[Prototype pollution - gadget del lado del cliente]]
>
> 1. La contaminación llega por una **browser API** que parsea la URL (no un parser propio obvio). Uso **DOM Invader** (Burp) para que me señale fuente y gadget.
> 2. Confirmo el gadget candidato y armo la cadena fuente→gadget→sink que DOM Invader sugiere.
> 3. **Confirma:** XSS disparado. Verificar fuente/gadget exactos contra el lab vivo.

^cliente-browser-api

### Client-side prototype pollution in third-party libraries

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[Prototype pollution - gadget del lado del cliente]]
>
> 1. El gadget vive en una **librería externa** cargada por la página.
> 2. DOM Invader para hallar la fuente de contaminación; identifico qué propiedad lee la librería como sink.
> 3. Contamino esa propiedad.
> 4. **Confirma:** la librería ejecuta el payload. Verificar la propiedad concreta contra el lab vivo.

^cliente-libreria

## Labs — lado servidor

### Privilege escalation via server-side prototype pollution

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** contaminación de servidor → [[Prototype pollution - gadget del lado del servidor]]
>
> 1. El update de perfil hace un **merge recursivo** del JSON recibido sobre un objeto server-side (Node).
> 2. Inyecto `__proto__` en el JSON para contaminar `Object.prototype` con una propiedad que la app lea como permiso.
> 3. **Payload:** `{"...campos normales...","__proto__":{"isAdmin":true}}`.
> 4. Recargo la cuenta: `isAdmin` se hereda del prototipo.
> 5. **Confirma:** aparece funcionalidad admin; borro a carlos. Verificar el nombre del campo contra el lab.

^servidor-privesc

### Detecting server-side prototype pollution without polluted property reflection

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[Prototype pollution - gadget del lado del servidor]]
>
> 1. No hay reflejo de la propiedad contaminada: hay que detectar por **efecto lateral**.
> 2. Contamino una propiedad que cambie el comportamiento observable del server (código de estado, parsing, headers).
> 3. **Payload:** `{"__proto__":{"status":555}}` (o similar) y observo si la respuesta cambia a 555.
> 4. **Confirma:** el efecto lateral demuestra la contaminación. Verificar qué propiedad mueve la aguja en el lab.

^servidor-deteccion

### Bypassing flawed input filters for server-side prototype pollution

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[Prototype pollution - gadget del lado del servidor]]
>
> 1. El server sanea quitando `__proto__`. Uso un vector que el filtro no cubre.
> 2. Alternativas: `constructor.prototype`, o claves con codificación/duplicado que el filtro remueve mal (deja una).
> 3. **Payload:** `{"constructor":{"prototype":{"isAdmin":true}}}`.
> 4. **Confirma:** escalada lograda pese al filtro. Verificar qué forma pasa el filtro del lab.

^servidor-bypass-filtro

### Remote code execution via server-side prototype pollution

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** [[Prototype pollution - gadget del lado del servidor]]
>
> 1. Contamino una opción que Node termina pasando a `child_process` al spawnear un proceso (p. ej. el build de algo que corre periódicamente).
> 2. Gadgets típicos: `NODE_OPTIONS` con `--require`/`--eval`, o `shell`/`env` en las opciones de spawn.
> 3. **Payload (idea):** `{"__proto__":{"execArgv":["--eval=require('child_process').execSync('...')"]}}` apuntando la salida/efecto a Collaborator.
> 4. **Confirma:** RCE al dispararse el proceso. El gadget exacto depende de versión de Node: verificar contra el lab.

^servidor-rce

### Exfiltrating sensitive data via server-side prototype pollution

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** [[Prototype pollution - gadget del lado del servidor]]
>
> 1. Igual que RCE pero orientado a **exfiltrar** la salida de un proceso.
> 2. Contamino `argv0`/opciones de spawn o un parámetro de red para desviar stdout del proceso a mi Collaborator.
> 3. **Confirma:** los datos sensibles llegan a Collaborator. Gadget y disparo dependen del lab: verificar.

^servidor-exfil

## Qué me llevo

- [ ] Validar → [[Prototype pollution - gadget del lado del cliente]] · [[Prototype pollution - gadget del lado del servidor]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Claves (`__proto__` vs `constructor.prototype`), gadgets y sinks → [[Prototype pollution gadgets - matriz de referencia]]
- [ ] Herramienta DOM Invader → entidad [[Burp Suite]], no inline

## Notas

Lado cliente de alta confianza; lado servidor casi todo marcado (gadgets Node dependen de versión). El lado (cliente/servidor) es el eje raíz: no son la misma técnica.
