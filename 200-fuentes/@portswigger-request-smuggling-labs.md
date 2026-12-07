---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/request-smuggling"
formato: curso
leido: 
aliases:
  - PortSwigger request smuggling
tags:
  - dominio/web
---

# @portswigger-request-smuggling-labs

## De qué va

Academy de PortSwigger, módulo **HTTP request smuggling**. ~20 labs: desajuste entre cómo el front y el back delimitan el cuerpo (`Content-Length` vs `Transfer-Encoding`), más la familia HTTP/2 (downgrade, H2.CL, H2.TE, CRLF injection). Ejes en [[MOC - Request smuggling]] y teoría en [[HTTP - delimitación del cuerpo]].

> [!warning] Módulo expert — pasos de memoria, verificar contra cada lab
> Los payloads de smuggling son sensibles al byte (CRLF exactos, longitudes). Acá queda la **forma** de cada variante y qué prueba cada lab; los bytes exactos se confirman en Burp (desactivar normalización de Repeater, usar HTTP/1.1 keep-alive o el modo HTTP/2 del Repeater).

## Progresión del módulo

Confirmar la técnica (CL.TE, TE.CL, TE.TE) → explotarla (bypass de control front-end, captura de requests de otros, reflejar, robo de cookies, XSS vía smuggling) → HTTP/2 (downgrade, H2.CL, H2.TE, CRLF injection, response queue poisoning).

## Labs — HTTP/1 básico

### CL.TE vulnerability

> [!example]- Solución
> **Aísla:** front usa CL, back usa TE → [[Request smuggling - CL.TE]]
> `Content-Length` + `Transfer-Encoding: chunked`. El front corta por CL; el back lee chunked y deja el resto como prefijo de la próxima request. Confirmar que la segunda request del lab da error/retardo.

^clte

### TE.CL vulnerability

> [!example]- Solución
> **Aísla:** front TE, back CL → [[Request smuggling - TE.CL]]
> Chunked para el front, CL para el back. Enviar un chunk que el back corta por CL, dejando el smuggled.

^tecl

### TE.TE obfuscating the TE header

> [!example]- Solución
> **Aísla:** ambos TE, uno ofuscado → [[Request smuggling - TE.TE]]
> Ambos soportan `Transfer-Encoding` pero uno se puede ofuscar (`Transfer-Encoding: xchunked`, espacio, tab, duplicado) para que solo uno lo honre.

^tete

## Labs — explotación

### Bypassing front-end security controls, CL.TE

> [!warning] Verificar
> **Aísla:** [[Request smuggling - CL.TE]]
> Smuggle una request a `/admin` que el front habría bloqueado; el back la procesa como interna.

^bypass-clte

### Bypassing front-end security controls, TE.CL

> [!warning] Verificar
> **Aísla:** [[Request smuggling - TE.CL]]
> Igual, variante TE.CL.

^bypass-tecl

### Revealing front-end request rewriting

> [!warning] Verificar
> **Aísla:** [[Request smuggling - CL.TE]]
> Smuggle una request cuyo cuerpo refleja un parámetro para ver qué headers agrega el front (IP, etc.), necesarios para alcanzar `/admin`.

^rewriting

### Capturing other users' requests

> [!warning] Verificar
> **Aísla:** [[Request smuggling - captura de requests]]
> Smuggle una request que almacena el resto (la request de otra víctima) en un campo visible (comentario), capturando su cookie.

^capturar-requests

### Delivering reflected XSS / exploiting to perform XSS

> [!warning] Verificar
> **Aísla:** [[Request smuggling - a XSS]]
> Smuggle un prefijo con un XSS reflejado (vía `User-Agent` u otro) que afecta a la próxima víctima sin interacción.

^xss

### Turning redirect into cache poisoning / web cache deception

> [!warning] Verificar (expert)
> **Aísla:** [[Request smuggling - a cache poisoning]]
> Smuggle para envenenar la cache con un redirect a sitio atacante. Cruza con [[@portswigger-web-cache-poisoning-labs]].

^cache

## Labs — HTTP/2

### H2.CL / H2.TE request smuggling (downgrade)

> [!warning] Verificar (expert)
> **Aísla:** downgrade HTTP/2→1.1 → [[Request smuggling - HTTP2 downgrade]]
> El front habla H2 y degrada a H1 al back. Si no recalcula longitudes, inyectar `content-length`/`transfer-encoding` en un header H2 crea el desajuste. Usar el modo HTTP/2 del Repeater.

^h2-downgrade

### HTTP/2 request smuggling via CRLF injection

> [!warning] Verificar (expert)
> **Aísla:** [[Request smuggling - HTTP2 downgrade]]
> Inyectar `\r\n` dentro del valor de un header H2 (que H2 permite pero H1 interpreta como separador) para smuggle al degradar.

^h2-crlf

### Response queue poisoning / request smuggling to bypass access controls via HTTP/2

> [!warning] Verificar (expert)
> **Aísla:** [[Request smuggling - response queue poisoning]]
> Desincronizar la cola de respuestas: a partir de ahí cada cliente recibe la respuesta de otro. Alto impacto, captura masiva.

^response-queue

## Qué me llevo

- [ ] Validar → [[Request smuggling - CL.TE]] · [[Request smuggling - TE.CL]] · [[Request smuggling - TE.TE]] · [[Request smuggling - HTTP2 downgrade]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Ofuscaciones de `Transfer-Encoding` y formas CL.TE/TE.CL → [[Request smuggling - desajustes - matriz de referencia]]
- [ ] Teoría de delimitación → [[HTTP - delimitación del cuerpo]]
- [ ] Hueco de detección (correlación front/back por conexión no cabe en una fuente) anotado en [[MOC - Request smuggling]]

## Notas

Módulo entero marcado para verificar: smuggling es byte-exacto. La lista de labs puede no ser exhaustiva (PortSwigger agrega labs HTTP/2 seguido). El habilitador es el single-connection/HTTP2 del Repeater de [[Burp Suite]].
