---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/information-disclosure"
formato: curso
leido: 
aliases:
  - PortSwigger information disclosure
tags:
  - dominio/web
---

# @portswigger-information-disclosure-labs

## De qué va

Academy de PortSwigger, módulo **Information disclosure**. Cinco labs: fuga en mensajes de error, página de debug, archivos de backup, bypass de auth por fuga, e historial de control de versiones. Clase: [[CWE-200 - Exposure of Sensitive Information to an Unauthorized Actor]]. Cruza con [[MOC - Reconocimiento web]].

## Progresión del módulo

Error verboso → página de debug → backups con fuente → bypass de auth por header filtrado → `.git` expuesto.

## Labs

### Information disclosure in error messages

> [!example]- Solución
> **Aísla:** error verboso → [[Information disclosure - mensajes de error]]
> Mandar un `productId` no numérico → stack trace que revela la versión del framework. Usarla para el siguiente paso.

^error-messages

### Information disclosure on debug page

> [!example]- Solución
> **Aísla:** [[Information disclosure - mensajes de error]]
> Hallar una página de debug (phpinfo / env) enlazada en un comentario del fuente o en `/cgi-bin/`. Leer la variable de entorno con el secreto.

^debug-page

### Source code disclosure via backup files

> [!example]- Solución
> **Aísla:** backups → [[Information disclosure - archivos expuestos]]
> `/robots.txt` apunta a `/backup`; ahí `ProductTemplate.java.bak` expone el fuente con las credenciales de la DB.

^backup-files

### Authentication bypass via information disclosure

> [!example]- Solución
> **Aísla:** header filtrado → [[Broken access control - bypass de control]]
> `TRACE /admin` (o método que refleja headers) revela que el front agrega `X-Custom-IP-Authorization` con la IP. Setear esa cabecera a `127.0.0.1` para pasar por admin.

^auth-bypass

### Information disclosure in version control history

> [!example]- Solución
> **Aísla:** `.git` expuesto → [[Information disclosure - archivos expuestos]]
> Descargar `/.git`, reconstruir el repo (`git log`/`git show`) y recuperar el password del admin de un commit que lo quitó.

^git-history

## Qué me llevo

- [ ] Validar → [[Information disclosure - mensajes de error]] · [[Information disclosure - archivos expuestos]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Rutas y archivos a probar (robots.txt, backups, .git, debug) → [[Information disclosure - fuentes - matriz de referencia]]

## Notas

Alta confianza en los cinco. El de `.git` usa herramientas de reconstrucción (git-dumper) como entidad, no inline.
