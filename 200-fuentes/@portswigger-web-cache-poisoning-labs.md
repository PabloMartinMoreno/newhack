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

## Progresión del módulo

Header no-keyed → cookie no-keyed → múltiples headers → header desconocido (param cloaking) → query string/param no-keyed → fat GET → normalización de URL → cache key injection → cache interno → combinación.

## Labs

### Web cache poisoning with an unkeyed header

> [!example]- Solución
> **Aísla:** header no-keyed → [[Web cache poisoning - header no-keyed]]
> `X-Forwarded-Host` se refleja en un `<script src>` absoluto y no entra en la cache key. Envenenar: `X-Forwarded-Host: EXPLOIT-SERVER` sirviendo un JS malicioso; queda cacheado para todos.

^unkeyed-header

### Web cache poisoning with an unkeyed cookie

> [!warning] Pasos de memoria — verificar
> **Aísla:** [[Web cache poisoning - header no-keyed]]
> Una cookie se refleja y no es parte de la key. Envenenar la respuesta cacheada con un valor malicioso de esa cookie.

^unkeyed-cookie

### Web cache poisoning with multiple headers

> [!warning] Pasos de memoria — verificar
> **Aísla:** [[Web cache poisoning - header no-keyed]]
> Necesita dos headers combinados (`X-Forwarded-Host` + `X-Forwarded-Scheme`) para forzar el redirect/recurso malicioso y cachearlo.

^multiple-headers

### Targeted web cache poisoning using an unknown header

> [!warning] Pasos de memoria — verificar
> **Aísla:** [[Web cache poisoning - header no-keyed]]
> Descubrir un header no-keyed con Param Miner. Targetear una víctima que use `User-Agent`/`Vary` específico para que solo ella reciba la respuesta envenenada.

^unknown-header

### Web cache poisoning via an unkeyed query string

> [!warning] Pasos de memoria — verificar
> **Aísla:** query no-keyed → [[Web cache poisoning - query no-keyed]]
> La query completa no entra en la key (solo el path). Reflejar un payload en la respuesta vía la query y envenenar la URL base.

^unkeyed-query

### Web cache poisoning via an unkeyed query parameter

> [!warning] Pasos de memoria — verificar
> **Aísla:** [[Web cache poisoning - query no-keyed]]
> Un parámetro específico (`utm_content`) es no-keyed pero se refleja. Envenenar con payload en ese parámetro.

^unkeyed-param

### Parameter cloaking

> [!warning] Pasos de memoria — verificar
> **Aísla:** [[Web cache poisoning - query no-keyed]]
> El cache y el origen separan parámetros distinto (`;`). Ocultar un parámetro del cache (`param1=x;excluded=payload`) que el origen sí procesa.

^param-cloaking

### Web cache poisoning via a fat GET request

> [!warning] Pasos de memoria — verificar
> **Aísla:** [[Web cache poisoning - query no-keyed]]
> El origen lee el body de un GET pero el cache no lo keyea. GET con body que inyecta el payload reflejado.

^fat-get

### URL normalization

> [!warning] Pasos de memoria — verificar
> **Aísla:** normalización → [[Web cache poisoning - normalización]]
> El cache normaliza la URL distinto del origen. Pedir una URL con payload que el cache normaliza a la canónica, dejando la respuesta envenenada bajo la key limpia.

^normalizacion

### Cache key injection

> [!warning] Pasos de memoria — verificar (expert)
> **Aísla:** [[Web cache poisoning - normalización]]
> Manipular los componentes de la key (encoding, delimitadores) para que una respuesta controlada quede bajo la key de un recurso legítimo (p. ej. un JS de import).

^key-injection

### Internal cache poisoning

> [!warning] Pasos de memoria — verificar (expert)
> **Aísla:** [[Web cache poisoning - header no-keyed]]
> Un cache interno (no el CDN) es el vulnerable. Envenenarlo vía el header que solo él procesa.

^internal

### Combining web cache poisoning vulnerabilities

> [!warning] Pasos de memoria — verificar (expert)
> **Aísla:** combinación
> Encadenar dos primitivas (p. ej. descubrir header con Param Miner + normalización) para un XSS cacheado explotable.

^combinacion

## Qué me llevo

- [ ] Validar → [[Web cache poisoning - header no-keyed]] · [[Web cache poisoning - query no-keyed]] · [[Web cache poisoning - normalización]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Headers no-keyed típicos (`X-Forwarded-Host/Scheme`, `X-Host`) → [[Web cache - entradas no-keyed - matriz de referencia]]
- [ ] Herramienta Param Miner → entidad [[Burp Suite]], no inline

## Notas

Solo el primer lab (unkeyed header clásico) es alta confianza; el resto marcado. Distinto de web cache **deception** → [[@portswigger-web-cache-deception-labs]]. Candidato a detección propia (respuesta `Set-Cookie`/`Cache-Control: private` igual cacheada) anotado en [[MOC - Web cache]].
