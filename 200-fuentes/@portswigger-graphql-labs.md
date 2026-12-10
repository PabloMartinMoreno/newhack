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
>
> 1. El blog pide los posts con una query `getBlogPost(id: N)`. Los posts visibles van del 1 en adelante; sospecho de un post oculto.
> 2. Itero el `id` (bajo y alto) en la query hasta que uno devuelva un post no listado.
> 3. Ese post expone un campo con el secreto (la query trae todos los campos del tipo).
> 4. **Payload:** `query { getBlogPost(id: 3) { title, postPassword } }`.
> 5. **Confirma:** envío el `postPassword` recuperado.

^posts-privados

### Accidental exposure of private GraphQL fields

> [!example]- Solución
> **Aísla:** [[GraphQL - acceso no autorizado]]
>
> 1. La UI de login usa una query/mutación que pide pocos campos. Pero el **tipo** del usuario puede tener más.
> 2. Uso introspección para listar los campos del tipo `User`: aparece `password`.
> 3. Pido explícitamente ese campo en la query de usuario.
> 4. **Payload:** `query { getUser(id: 1) { username, password } }`.
> 5. **Confirma:** me logueo como administrator con el password leído.

^campos-expuestos

### Finding a hidden GraphQL endpoint

> [!example]- Solución
> **Aísla:** descubrimiento → [[GraphQL - reconocimiento e introspección]]
>
> 1. Pruebo rutas comunes: `/graphql`, `/api`, `/graphql/api`, `/graphql/v1`. Una responde a GraphQL.
> 2. La introspección está "desactivada": pruebo evadir el filtro. El filtro suele matchear `__schema{` con espacio/newline específico; meto un salto de línea tras `__schema` o lo mando por GET.
> 3. **Payload:** `GET /api?query={__schema{types{name}}}` (o con `\n` tras `__schema`).
> 4. Con el esquema en mano, encuentro la mutación `deleteOrganizationUser` (o similar) y borro a carlos.
> 5. **Confirma:** usuario eliminado.

^endpoint-oculto

### Bypassing GraphQL brute force protections

> [!example]- Solución
> **Aísla:** aliases → [[GraphQL - abuso por batching]]
>
> 1. El login tiene rate limit por request. Pero GraphQL deja mandar **muchas operaciones del mismo tipo** en una sola request usando **aliases** → un solo request HTTP, cien intentos.
> 2. Armo la query con un alias por password del diccionario.
> 3. **Payload:**
>    ```graphql
>    mutation {
>      a: login(input:{username:"carlos", password:"123456"}) { token success }
>      b: login(input:{username:"carlos", password:"password"}) { token success }
>      ...
>    }
>    ```
> 4. **Confirma:** el alias con `success: true` revela el password; me logueo como carlos.

^bypass-bruteforce

### Performing CSRF over GraphQL

> [!example]- Solución
> **Aísla:** CSRF → [[MOC - CSRF]]
>
> 1. La mutación de cambio de email no exige token CSRF y, además, el endpoint acepta `Content-Type: application/x-www-form-urlencoded` (no solo JSON) → puedo mandarla desde un form cross-site.
> 2. Codifico la mutación en el cuerpo `query=...` de un form.
> 3. **PoC:** form POST al endpoint GraphQL con `query` = la mutación `changeEmail(input:{email:"hacker@evil.net"})`, auto-enviado.
> 4. **Confirma:** entregado a la víctima, su email cambia.

^csrf

## Qué me llevo

- [ ] Validar → [[GraphQL - acceso no autorizado]] · [[GraphQL - reconocimiento e introspección]] · [[GraphQL - abuso por batching]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Queries de introspección y bypass → [[GraphQL - introspección - matriz de referencia]]

## Notas

Alta confianza en los cinco. Herramienta asociada: InQL / clairvoyance como entidades, no inline.
