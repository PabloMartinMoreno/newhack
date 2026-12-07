---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/graphql"
formato: curso
leido: 
aliases:
  - PortSwigger GraphQL
tags:
  - dominio/web
---

# @portswigger-graphql-labs

## De qué va

Academy de PortSwigger, módulo **GraphQL API vulnerabilities**. Cinco labs: acceso a posts privados, campos privados expuestos, endpoint oculto, bypass de rate limit por aliases, y CSRF sobre GraphQL. Ejes en [[MOC - GraphQL]].

## Progresión del módulo

Query de post privado por ID → campos sensibles en la respuesta de mutación → descubrir endpoint oculto (introspección) → bypass de fuerza bruta con aliases → CSRF sobre mutación GraphQL.

## Labs

### Accessing private GraphQL posts

> [!example]- Solución
> **Aísla:** IDOR vía GraphQL → [[GraphQL - acceso no autorizado]]
> Los posts se piden por ID; iterar IDs para hallar el post oculto y leer su campo con la contraseña/secreto. Usar introspección para ver el esquema.

^posts-privados

### Accidental exposure of private GraphQL fields

> [!example]- Solución
> **Aísla:** [[GraphQL - acceso no autorizado]]
> La mutación de login o la query de usuario devuelve más campos de los que usa la UI. Pedir explícitamente `password` (u otros) en el set de campos.

^campos-expuestos

### Finding a hidden GraphQL endpoint

> [!example]- Solución
> **Aísla:** descubrimiento → [[GraphQL - reconocimiento e introspección]]
> Probar `/api`, `/graphql`, `/graphql/api`… El endpoint filtra introspección; evadir con `query{__schema{types{name}}}` sobre GET o rompiendo el filtro con un salto de línea tras `__schema`.

^endpoint-oculto

### Bypassing GraphQL brute force protections

> [!example]- Solución
> **Aísla:** aliases → [[GraphQL - abuso por batching]]
> El login tiene rate limit. Enviar muchos intentos en una sola request con aliases: `a:login(input:{...pass:"1"}){token} b:login(input:{...pass:"2"}){token} …`.

^bypass-bruteforce

### Performing CSRF over GraphQL

> [!example]- Solución
> **Aísla:** CSRF → [[MOC - CSRF]]
> El endpoint acepta mutaciones con `Content-Type: application/x-www-form-urlencoded` y no exige token. PoC de form que postea la mutación de cambio de email.

^csrf

## Qué me llevo

- [ ] Validar → [[GraphQL - acceso no autorizado]] · [[GraphQL - reconocimiento e introspección]] · [[GraphQL - abuso por batching]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Queries de introspección y bypass → [[GraphQL - introspección - matriz de referencia]]

## Notas

Alta confianza en los cinco. Herramienta asociada: InQL / clairvoyance como entidades, no inline.
