---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/web-cache-deception"
formato: curso
leido: 
aliases:
  - PortSwigger web cache deception
tags:
  - dominio/web
---

# @portswigger-web-cache-deception-labs

## De qué va

Academy de PortSwigger, módulo **Web cache deception**. Cinco labs: el atacante engaña al cache para que guarde una respuesta con datos privados de la víctima. Juega con la discrepancia entre cómo el cache y el origen interpretan la URL. Ejes en [[MOC - Web cache]].

## Progresión del módulo

Path mapping → delimitadores de path → normalización del origen → normalización del cache → reglas de match exacto.

## Labs

### Exploiting path mapping for web cache deception

> [!example]- Solución
> **Aísla:** path mapping → [[Web cache deception - path confusion]]
>
> 1. El cache guarda respuestas cuya URL "parece" un estático (por extensión). El origen, en cambio, enruta por el **prefijo** e ignora el sufijo sobrante.
> 2. Pruebo `GET /my-account/wcd.js`: el origen sirve mi cuenta (ignora `/wcd.js`), pero el cache ve `.js` y la guarda.
> 3. Entrego ese link a la víctima (vía exploit server). Cuando lo abre **logueada**, el cache guarda SU respuesta de cuenta.
> 4. Pido yo la misma URL (sin sesión) y leo la respuesta cacheada.
> 5. **Confirma:** obtengo la API key de la víctima.

^path-mapping

### Exploiting path delimiters for web cache deception

> [!example]- Solución
> **Aísla:** delimitadores → [[Web cache deception - path confusion]]
>
> 1. El origen y el cache no coinciden en qué carácter **termina** el path. El origen trata `;` (o `?`, `#` codificado) como delimitador; el cache no.
> 2. `GET /my-account;wcd.js`: el origen lee `/my-account` (corta en `;`) y devuelve la cuenta; el cache ve la URL entera terminada en `.js` y la guarda.
> 3. Entrego el link a la víctima, luego leo la respuesta cacheada.
> 4. **Confirma:** obtengo sus datos privados.

^delimitadores

### Exploiting origin server normalization for web cache deception

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** normalización del origen → [[Web cache deception - normalización]]
>
> 1. El **origen** normaliza secuencias codificadas (`%2f` → `/`, resuelve `..`), el cache no.
> 2. Construyo una URL que el cache clasifique como estática pero que el origen, al normalizar, resuelva a la cuenta: `GET /resources/..%2fmy-account`.
> 3. El cache ve algo bajo `/resources/` (cacheable); el origen sirve `/my-account`.
> 4. Entrego a la víctima, leo lo cacheado.
> 5. **Confirma:** datos privados. Verificar la combinación de normalización contra el lab vivo.

^norm-origen

### Exploiting cache server normalization for web cache deception

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** normalización del cache → [[Web cache deception - normalización]]
>
> 1. Caso inverso: el **cache** normaliza (`%2f`→`/`) y el origen no.
> 2. Armo la URL para que, tras la normalización del cache, caiga en una regla de estático, mientras el origen la trata como dinámica y sirve la cuenta.
> 3. Entrego a la víctima, leo lo cacheado.
> 4. **Confirma:** datos privados. Verificar qué normaliza cada capa contra el lab vivo.

^norm-cache

### Exploiting exact-match cache rules for web cache deception

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** match exacto → [[Web cache deception - path confusion]]
>
> 1. El cache cachea por **reglas de match exacto** de archivos conocidos (`/robots.txt`, `/favicon.ico`, `/index.html`).
> 2. Combino esas rutas con un delimitador para que la respuesta privada de la víctima quede servida bajo una URL que matchea la regla cacheada.
> 3. **Payload** (idea): `GET /my-account;%2f..%2frobots.txt` u otra que el origen resuelva a la cuenta y el cache clasifique como `robots.txt`.
> 4. Entrego a la víctima, leo lo cacheado.
> 5. **Confirma:** datos privados. Verificar la regla exacta contra el lab vivo.

^match-exacto

## Qué me llevo

- [ ] Validar → [[Web cache deception - path confusion]] · [[Web cache deception - normalización]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Delimitadores y normalizaciones por cache/origen → [[Web cache - discrepancias de parsing - matriz de referencia]]

## Notas

Los tres de normalización/match quedan marcados (dependen del par cache/origen exacto). Distinto de web cache **poisoning** → [[@portswigger-web-cache-poisoning-labs]]: deception roba datos ya cacheados, poisoning inyecta contenido malicioso en el cache.
