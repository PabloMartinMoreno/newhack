---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/api-testing"
formato: curso
leido: 
aliases:
  - PortSwigger API testing
tags:
  - dominio/web
---

# @portswigger-api-testing-labs

## De qué va

Academy de PortSwigger, módulo **API testing**. Cinco labs: uso de documentación, mass assignment, endpoint/metodo no usado, y server-side parameter pollution (query y path). Cruza con [[MOC - Reconocimiento web]] y [[MOC - Broken access control]].

## Progresión del módulo

Descubrir y leer docs de la API → endpoint/método oculto → mass assignment → SSPP en query string → SSPP en path REST.

## Labs

### Exploiting an API endpoint using documentation

> [!example]- Solución
> **Aísla:** docs de API → [[API - descubrimiento y documentación]]
>
> 1. La app llama a una API REST (`/api/...`). Busco documentación autogenerada: subo por la ruta base (`/api`) y encuentro un Swagger/OpenAPI servido.
> 2. La doc lista operaciones que la UI no muestra, incluida `DELETE /api/user/<username>`.
> 3. **Payload:** `DELETE /api/user/carlos`.
> 4. **Confirma:** carlos eliminado.

^documentacion

### Finding and exploiting an unused API endpoint

> [!example]- Solución
> **Aísla:** [[API - descubrimiento y documentación]]
>
> 1. El producto se consulta con `GET /api/products/1`. Pregunto qué **métodos** acepta: `OPTIONS /api/products/1` → `Allow:` incluye `PATCH`.
> 2. Pruebo `PATCH` con un cuerpo vacío → el error me dice qué formato/campos espera (JSON con `price`).
> 3. **Payload:** `PATCH /api/products/1/price` con `{"price":0}`.
> 4. **Confirma:** compro el producto a precio 0.

^endpoint-no-usado

### Exploiting a mass assignment vulnerability

> [!example]- Solución
> **Aísla:** mass assignment → [[Control de acceso - mass assignment]]
>
> 1. El `GET` del pedido (`GET /api/checkout`) revela el modelo completo, con campos que la UI no muestra: `chosen_discount`.
> 2. El `POST` de checkout probablemente bindea el cuerpo al mismo modelo sin filtrar.
> 3. Agrego el campo extra al cuerpo del POST.
> 4. **Payload:** `{"chosen_discount":{"percentage":100}, "chosen_products":[...]}`.
> 5. **Confirma:** el pedido se completa con 100% de descuento.

^mass-assignment

### Exploiting server-side parameter pollution in a query string

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** SSPP → [[API - server-side parameter pollution]]
>
> 1. El reset de password toma mi `username` y arma una **query interna** hacia una API de usuarios (`GET /internal/.../passwordReset?username=...&field=...`).
> 2. Inyecto separadores de query (`%26` = `&`, `%23` = `#`) en mi input para agregar o truncar parámetros de esa query interna.
> 3. Primero fuzzeo para ver qué parámetros existen (el error los delata), luego controlo `field`/`reset_token`.
> 4. **Payload** (en `username`): `administrator%26field=email%23` para leer/forzar el campo del reset.
> 5. **Confirma:** obtengo el token/campo de reset de administrator. Verificar el formato interno contra el lab vivo.

^sspp-query

### Exploiting server-side parameter pollution in a REST URL path

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[API - server-side parameter pollution]]
>
> 1. Mi input se concatena dentro de un **path REST** interno (`/api/users/<input>/...`).
> 2. Uso `../` (y su codificación) para salir del segmento esperado y navegar a otro recurso de la API interna.
> 3. Fuzzeo para mapear la estructura interna (respuestas/errores guían).
> 4. **Payload** (en el input): `admin%2f..%2f..%2f<recurso>` para alcanzar la API de administración interna.
> 5. **Confirma:** accedo al recurso privilegiado. Verificar la estructura de path contra el lab vivo.

^sspp-path

## Qué me llevo

- [ ] Validar → [[API - descubrimiento y documentación]] · [[Control de acceso - mass assignment]] · [[API - server-side parameter pollution]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Rutas de docs y métodos a probar → [[API - reconocimiento - matriz de referencia]]

## Notas

Los dos de SSPP quedan marcados (la inyección exacta depende del formato interno). Cruza fuerte con access control (IDOR, mass assignment).
