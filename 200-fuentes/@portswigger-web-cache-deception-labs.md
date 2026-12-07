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
> El cache guarda por extensión estática. `GET /my-account/wcd.js` → el origen sirve la cuenta (ignora el sufijo), el cache la guarda como `.js`. Entregar el link a la víctima y luego leer la respuesta cacheada.

^path-mapping

### Exploiting path delimiters for web cache deception

> [!example]- Solución
> **Aísla:** delimitadores → [[Web cache deception - path confusion]]
> El cache usa un delimitador que el origen no (`;`, `?`, `#` codificado). `GET /my-account;foo.js` → origen devuelve la cuenta, cache guarda.

^delimitadores

### Exploiting origin server normalization

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** normalización del origen → [[Web cache deception - normalización]]
> El origen normaliza `%2f`/`..` pero el cache no. `GET /resources/..%2fmy-account` → el cache ve `/resources/...` (cacheable) y el origen resuelve a la cuenta.

^norm-origen

### Exploiting cache server normalization

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** normalización del cache → [[Web cache deception - normalización]]
> Al revés: el cache normaliza y el origen no. Construir la URL para que el cache la clasifique como estática y el origen la trate como dinámica.

^norm-cache

### Exploiting exact-match cache rules for web cache deception

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** match exacto → [[Web cache deception - path confusion]]
> El cache tiene reglas de match exacto para archivos conocidos (`/robots.txt`, `/favicon.ico`). Usar esas rutas combinadas con delimitadores para que la respuesta privada caiga en una regla cacheada.

^match-exacto

## Qué me llevo

- [ ] Validar → [[Web cache deception - path confusion]] · [[Web cache deception - normalización]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Delimitadores y normalizaciones por cache/origen → [[Web cache - discrepancias de parsing - matriz de referencia]]

## Notas

Los tres de normalización/match quedan marcados (dependen del par cache/origen exacto). Distinto de web cache **poisoning** → [[@portswigger-web-cache-poisoning-labs]]: deception roba datos ya cacheados, poisoning inyecta contenido malicioso en el cache.
