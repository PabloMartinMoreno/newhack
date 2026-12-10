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

### HTTP request smuggling, confirming a CL.TE vulnerability via differential responses

> [!example]- Solución
> **Aísla:** front usa CL, back usa TE → [[Request smuggling - CL.TE]]
>
> 1. Front delimita por `Content-Length`, back por `Transfer-Encoding: chunked`. Mando ambos headers.
> 2. El front lee N bytes (CL); el back lee el chunked, ve el terminador `0`, y lo que sobra queda como **prefijo** de la próxima request.
> 3. **Forma del payload:**
>    ```http
>    POST / HTTP/1.1
>    Host: TARGET
>    Content-Length: 6
>    Transfer-Encoding: chunked
>
>    0
>
>    G
>    ```
>    El `G` queda colgado; la próxima request de otro usuario arranca con `G` → `GPOST...` → error/retardo observable.
> 4. **Confirma:** reenviar dos veces; la segunda da una respuesta anómala.

^clte

### HTTP request smuggling, confirming a TE.CL vulnerability via differential responses

> [!example]- Solución
> **Aísla:** front TE, back CL → [[Request smuggling - TE.CL]]
>
> 1. Al revés: front lee chunked, back lee `Content-Length`.
> 2. Mando un chunk cuyo tamaño engaña: el back corta por CL dejando el resto como smuggled.
> 3. **Forma del payload** (desactivar "Update Content-Length" en Repeater):
>    ```http
>    POST / HTTP/1.1
>    Host: TARGET
>    Content-Length: 4
>    Transfer-Encoding: chunked
>
>    5c
>    GPOST / HTTP/1.1
>    ...
>    0
>
>    ```
> 4. **Confirma:** respuesta anómala en la segunda request. Verificar tamaños exactos contra el lab.

^tecl

### HTTP request smuggling, obfuscating the TE header (TE.TE)

> [!example]- Solución
> **Aísla:** ambos TE, uno ofuscado → [[Request smuggling - TE.TE]]
>
> 1. Front y back soportan `Transfer-Encoding`; para desincronizar hay que lograr que **solo uno** lo honre, ofuscando el header.
> 2. Pruebo variantes hasta que una funcione: `Transfer-Encoding: xchunked`, `Transfer-Encoding:[tab]chunked`, header duplicado, `Transfer-Encoding\n: chunked`, `Transfer-Encoding: chunked` + espacio.
> 3. Una vez que solo uno lo respeta, caigo en CL.TE o TE.CL según cuál.
> 4. **Confirma:** respuesta anómala. Verificar qué ofuscación acepta el lab.

^tete

## Labs — explotación

### Exploiting HTTP request smuggling to bypass front-end security controls, CL.TE

> [!warning] Verificar
> **Aísla:** [[Request smuggling - CL.TE]]
>
> 1. El front bloquea `/admin`, el back no. Smuggle una request a `/admin` como prefijo colgado.
> 2. **Forma:** el cuerpo chunked contiene una segunda request `GET /admin ...` que el back procesa como interna.
> 3. **Confirma:** respuesta de `/admin`; de ahí borrar a carlos. Verificar longitudes contra el lab.

^bypass-clte

### Exploiting HTTP request smuggling to bypass front-end security controls, TE.CL

> [!warning] Verificar
> **Aísla:** [[Request smuggling - TE.CL]]
>
> 1. Igual que el anterior pero con la variante TE.CL.
> 2. **Confirma:** acceso a `/admin` y borrado de carlos. Verificar tamaños.

^bypass-tecl

### Exploiting HTTP request smuggling to reveal front-end request rewriting

> [!warning] Verificar
> **Aísla:** [[Request smuggling - CL.TE]]
>
> 1. El front agrega headers internos (IP, etc.) que necesito para alcanzar `/admin`.
> 2. Smuggle una request cuyo cuerpo refleje un parámetro (p. ej. un POST a la búsqueda): la respuesta reflejada me muestra los headers que el front agregó.
> 3. Con esos headers, construyo el smuggle final a `/admin`.
> 4. **Confirma:** acceso admin. Verificar contra el lab.

^rewriting

### Exploiting HTTP request smuggling to capture other users' requests

> [!warning] Verificar
> **Aísla:** [[Request smuggling - captura de requests]]
>
> 1. Smuggle un prefijo que hace que la **próxima request (de otra víctima)** se almacene en un campo visible, como el comentario de un post.
> 2. Espero y leo el comentario: contiene la request de la víctima, incluida su cookie de sesión.
> 3. **Confirma:** uso la cookie capturada para suplantar. Verificar el largo para capturar la cookie entera.

^capturar-requests

### Exploiting HTTP request smuggling to deliver reflected XSS

> [!warning] Verificar
> **Aísla:** [[Request smuggling - a XSS]]
>
> 1. Hay un XSS reflejado en un header (p. ej. `User-Agent`). Normalmente requiere que la víctima mande ese header; con smuggling se lo **impongo**.
> 2. Smuggle un prefijo con el header malicioso que afecta la próxima request de la víctima, sin que ella interactúe.
> 3. **Confirma:** la víctima ejecuta el XSS. Verificar contra el lab.

^xss

### Exploiting HTTP request smuggling to perform web cache poisoning / deception

> [!warning] Verificar (expert)
> **Aísla:** [[Request smuggling - a cache poisoning]]
>
> 1. Smuggle para que una respuesta (p. ej. un redirect a sitio atacante) quede **cacheada** bajo una URL legítima.
> 2. Cruza con [[@portswigger-web-cache-poisoning-labs]].
> 3. **Confirma:** otras víctimas reciben la respuesta envenenada desde cache. Verificar contra el lab.

^cache

## Labs — HTTP/2

### HTTP/2 request smuggling via H2.CL / H2.TE (downgrade)

> [!warning] Verificar (expert)
> **Aísla:** downgrade HTTP/2→1.1 → [[Request smuggling - HTTP2 downgrade]]
>
> 1. El front habla HTTP/2 y **degrada** a HTTP/1.1 hacia el back. Si al degradar no recalcula longitudes, puedo colar un `content-length`/`transfer-encoding` dentro de un header H2.
> 2. Uso el modo HTTP/2 del Repeater para enviar headers H2 con valores que al degradarse crean el desajuste.
> 3. **Confirma:** desincronización observable. Verificar contra el lab.

^h2-downgrade

### HTTP/2 request smuggling via CRLF injection

> [!warning] Verificar (expert)
> **Aísla:** [[Request smuggling - HTTP2 downgrade]]
>
> 1. HTTP/2 permite `\r\n` dentro del valor de un header; al degradar a H1 eso se interpreta como **separador de headers**.
> 2. Inyecto `\r\n` en un header H2 para introducir headers smuggled tras el downgrade.
> 3. **Confirma:** request smuggled procesada. Verificar los CRLF exactos contra el lab.

^h2-crlf

### Response queue poisoning via HTTP/2 request smuggling

> [!warning] Verificar (expert)
> **Aísla:** [[Request smuggling - response queue poisoning]]
>
> 1. Desincronizo la **cola de respuestas**: tras el smuggle, cada cliente recibe la respuesta destinada a otro.
> 2. Capturo respuestas de admins/otros usuarios (alto impacto, captura masiva).
> 3. **Confirma:** recibo respuestas que no son mías (con sesiones ajenas). Verificar contra el lab.

^response-queue

## Qué me llevo

- [ ] Validar → [[Request smuggling - CL.TE]] · [[Request smuggling - TE.CL]] · [[Request smuggling - TE.TE]] · [[Request smuggling - HTTP2 downgrade]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Ofuscaciones de `Transfer-Encoding` y formas CL.TE/TE.CL → [[Request smuggling - desajustes - matriz de referencia]]
- [ ] Teoría de delimitación → [[HTTP - delimitación del cuerpo]]
- [ ] Hueco de detección (correlación front/back por conexión no cabe en una fuente) anotado en [[MOC - Request smuggling]]

## Notas

Módulo entero marcado para verificar: smuggling es byte-exacto. La lista de labs puede no ser exhaustiva (PortSwigger agrega labs HTTP/2 seguido). El habilitador es el single-connection/HTTP2 del Repeater de [[Burp Suite]].
