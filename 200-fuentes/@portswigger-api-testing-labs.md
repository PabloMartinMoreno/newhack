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
> Hallar `/api` que sirve la documentación; descubrir `DELETE /api/user/wiener` y borrar/escalar.

^documentacion

### Finding and exploiting an unused API endpoint

> [!example]- Solución
> **Aísla:** [[API - descubrimiento y documentación]]
> Probar métodos sobre el endpoint de producto (`OPTIONS` revela `PATCH`). `PATCH /api/products/1/price` con `{"price":0}`.

^endpoint-no-usado

### Exploiting a mass assignment vulnerability

> [!example]- Solución
> **Aísla:** mass assignment → [[API - mass assignment]]
> El `GET` del pedido revela campos extra (`chosen_discount`). Agregarlos al `POST` para aplicar un descuento no ofrecido en la UI.

^mass-assignment

### Exploiting server-side parameter pollution in a query string

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** SSPP → [[API - server-side parameter pollution]]
> El reset de password arma una query interna con el input. Inyectar `&` para agregar/truncar parámetros (`#`): `username=administrator%26field=email%23` para leer/controlar el campo de reset.

^sspp-query

### Exploiting server-side parameter pollution in a REST URL path

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[API - server-side parameter pollution]]
> El input se concatena en un path REST interno. Usar `../` y codificación para navegar a otro recurso de la API interna.

^sspp-path

## Qué me llevo

- [ ] Validar → [[API - descubrimiento y documentación]] · [[API - mass assignment]] · [[API - server-side parameter pollution]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Rutas de docs y métodos a probar → [[API - reconocimiento - matriz de referencia]]

## Notas

Los dos de SSPP quedan marcados (la inyección exacta depende del formato interno). Cruza fuerte con access control (IDOR, mass assignment).
