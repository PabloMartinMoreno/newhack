---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/web-cache-poisoning"
formato: curso
leido: 
aliases:
  - PortSwigger web cache poisoning
tags:
  - dominio/web
---

# @portswigger-web-cache-poisoning-labs

## De qué va

Academy de PortSwigger, módulo **Web cache poisoning**. ~12 labs: inyectar contenido malicioso en una respuesta cacheada vía entradas no-keyed (headers, cookies, query), normalización y cache key injection. Ejes en [[MOC - Web cache]].

> [!warning] Patrón común — verificar cada par cache/origen
> Todos siguen el mismo método: (1) hallar una entrada **no-keyed** que el origen refleje, (2) comprobar que la respuesta es **cacheable** (`X-Cache: hit/miss`, `Cache-Control`), (3) inyectar un payload que quede guardado, (4) confirmar que una víctima que pide la URL limpia recibe el payload. El header/parámetro no-keyed exacto se descubre con **Param Miner** y cambia por lab.

## Progresión del módulo

Header no-keyed → cookie no-keyed → múltiples headers → header desconocido (param cloaking) → query string/param no-keyed → fat GET → normalización de URL → cache key injection → cache interno → combinación.

## Labs

### Web cache poisoning with an unkeyed header

> [!example]- Solución
> **Aísla:** header no-keyed → [[Web cache - envenenamiento por entrada sin clave]]
>
> 1. `X-Forwarded-Host` se refleja en un `<script src>` absoluto de la respuesta y **no** entra en la cache key.
> 2. Compruebo cacheabilidad: la home responde con `X-Cache: hit` tras la primera petición.
> 3. Envenenó: mando la petición con `X-Forwarded-Host: EXPLOIT-SERVER` (que sirve `/resources/js/tracking.js` con `alert(document.cookie)`) y repito hasta que quede cacheada.
> 4. **Confirma:** quien pida la home ahora carga mi JS. Alojar el JS malicioso en el exploit server.

^unkeyed-header

### Web cache poisoning with an unkeyed cookie

> [!warning] Pasos de memoria — verificar
> **Aísla:** [[Web cache - envenenamiento por entrada sin clave]]
>
> 1. Una cookie se refleja en la respuesta y no es parte de la key.
> 2. Envenenó la respuesta cacheada seteando esa cookie con un valor malicioso (payload reflejado).
> 3. **Confirma:** víctimas sin esa cookie reciben la respuesta envenenada. Verificar qué cookie contra el lab.

^unkeyed-cookie

### Web cache poisoning with multiple headers

> [!warning] Pasos de memoria — verificar
> **Aísla:** [[Web cache - envenenamiento por entrada sin clave]]
>
> 1. Hace falta **combinar** dos headers no-keyed: `X-Forwarded-Host` (de dónde sale el recurso) + `X-Forwarded-Scheme` (fuerza un redirect a HTTP que recarga por el host malicioso).
> 2. Mando ambos para que la respuesta cacheada apunte a mi recurso.
> 3. **Confirma:** recurso malicioso servido desde cache. Verificar la combinación contra el lab.

^multiple-headers

### Targeted web cache poisoning using an unknown header

> [!warning] Pasos de memoria — verificar
> **Aísla:** [[Web cache - envenenamiento por entrada sin clave]]
>
> 1. Descubro un header no-keyed oculto con **Param Miner** ("Guess headers").
> 2. El cache usa `Vary` (p. ej. por `User-Agent`): targeteo a una víctima con un `User-Agent` conocido para que solo ella reciba lo envenenado.
> 3. **Confirma:** la víctima específica recibe el payload. Verificar header/Vary contra el lab.

^unknown-header

### Web cache poisoning via an unkeyed query string

> [!warning] Pasos de memoria — verificar
> **Aísla:** query no-keyed → [[Web cache - envenenamiento por entrada sin clave]]
>
> 1. La cache keyea solo por **path**, no por query string. La query se refleja en la respuesta.
> 2. Reflejo un payload vía la query y envenenó la URL base (sin query).
> 3. **Confirma:** quien pide el path limpio recibe el payload. Verificar contra el lab.

^unkeyed-query

### Web cache poisoning via an unkeyed query parameter

> [!warning] Pasos de memoria — verificar
> **Aísla:** [[Web cache - envenenamiento por entrada sin clave]]
>
> 1. Un parámetro específico (`utm_content`) es no-keyed pero se refleja.
> 2. Envenenó con el payload en ese parámetro (el resto de la URL queda como key limpia).
> 3. **Confirma:** payload servido desde cache. Verificar qué parámetro contra el lab.

^unkeyed-param

### Parameter cloaking

> [!warning] Pasos de memoria — verificar
> **Aísla:** [[Web cache - envenenamiento por entrada sin clave]]
>
> 1. Cache y origen separan parámetros distinto (el origen trata `;` como separador, el cache no).
> 2. Oculto un parámetro del cache: `?param1=x;excluded=payload` → el cache keyea `param1=x;excluded=payload` entero pero el origen procesa `excluded` por separado.
> 3. **Confirma:** el origen refleja `excluded` y queda cacheado. Verificar el separador contra el lab.

^param-cloaking

### Web cache poisoning via a fat GET request

> [!warning] Pasos de memoria — verificar
> **Aísla:** [[Web cache - envenenamiento por entrada sin clave]]
>
> 1. El origen lee el **body de un GET** pero la cache no lo incluye en la key.
> 2. Mando un GET con un body que inyecta el payload reflejado (y un parámetro en la query que el origen prioriza desde el body).
> 3. **Confirma:** payload cacheado bajo la URL limpia. Verificar contra el lab.

^fat-get

### URL normalization

> [!warning] Pasos de memoria — verificar
> **Aísla:** normalización → [[Web cache - manipulación de la clave]]
>
> 1. El cache normaliza la URL (decodifica) distinto del origen.
> 2. Pido una URL con payload codificado que el cache normaliza a la canónica, dejando la respuesta envenenada bajo la key limpia; la víctima pide la URL normal y la recibe.
> 3. **Confirma:** XSS reflejado servido desde cache. Verificar la normalización contra el lab.

^normalizacion

### Cache key injection

> [!warning] Pasos de memoria — verificar (expert)
> **Aísla:** [[Web cache - manipulación de la clave]]
>
> 1. Manipulo los componentes de la key (encoding, delimitadores) para que una respuesta que yo controlo quede guardada **bajo la key de un recurso legítimo** (p. ej. un JS importado por la página).
> 2. **Confirma:** la página carga mi contenido en lugar del recurso legítimo. Delicado: verificar contra el lab.

^key-injection

### Internal cache poisoning

> [!warning] Pasos de memoria — verificar (expert)
> **Aísla:** [[Web cache - envenenamiento por entrada sin clave]]
>
> 1. El cache vulnerable es uno **interno** (no el CDN de borde). Envenenó vía el header que solo esa capa procesa.
> 2. **Confirma:** payload servido desde el cache interno. Verificar qué capa/header contra el lab.

^internal

### Combining web cache poisoning vulnerabilities

> [!warning] Pasos de memoria — verificar (expert)
> **Aísla:** combinación → [[Web cache - envenenamiento por entrada sin clave]]
>
> 1. Encadeno dos primitivas: descubrir un header no-keyed (Param Miner) + normalización, para montar un XSS cacheado explotable.
> 2. **Confirma:** XSS persistente vía cache. Verificar la cadena contra el lab.

^combinacion

## Qué me llevo

- [ ] Validar → [[Web cache - envenenamiento por entrada sin clave]] · [[Web cache - manipulación de la clave]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Headers no-keyed típicos (`X-Forwarded-Host/Scheme`, `X-Host`) → [[Web cache entradas sin clave - matriz de referencia]]
- [ ] Herramienta Param Miner → entidad [[Burp Suite]], no inline

## Notas

Solo el primer lab (unkeyed header clásico) es alta confianza; el resto marcado. Distinto de web cache **deception** → [[@portswigger-web-cache-deception-labs]]. Candidato a detección propia (respuesta `Set-Cookie`/`Cache-Control: private` igual cacheada) anotado en [[MOC - Web cache]].
