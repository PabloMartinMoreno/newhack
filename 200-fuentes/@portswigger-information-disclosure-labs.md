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
> **Aísla:** error verboso → [[CWE-200 - Exposure of Sensitive Information to an Unauthorized Actor]]
>
> 1. El `productId` de la URL se usa sin validar el tipo. Le mando un valor no numérico para romper el parseo.
> 2. **Payload:** `GET /product?productId=example`.
> 3. El stack trace revela el framework y su **versión** (p. ej. Apache Struts 2 2.3.31).
> 4. **Confirma:** envío esa versión como respuesta del lab.

^error-messages

### Information disclosure on debug page

> [!example]- Solución
> **Aísla:** [[CWE-200 - Exposure of Sensitive Information to an Unauthorized Actor]]
>
> 1. Reviso el fuente HTML: un **comentario** menciona una página de debug (o un script la referencia).
> 2. Encuentro la página (tipo `phpinfo`/entorno), que vuelca variables de entorno.
> 3. Leo la variable con el secreto (`SECRET_KEY`).
> 4. **Confirma:** envío el valor del secreto.

^debug-page

### Source code disclosure via backup files

> [!example]- Solución
> **Aísla:** backups → [[CWE-200 - Exposure of Sensitive Information to an Unauthorized Actor]]
>
> 1. `GET /robots.txt` lista un directorio `/backup`.
> 2. En `/backup` hay `ProductTemplate.java.bak`: el servidor lo sirve como **texto** (no lo compila), exponiendo el fuente.
> 3. En el fuente están las credenciales de conexión a la base.
> 4. **Confirma:** envío la contraseña de la DB que aparece en el código.

^backup-files

### Authentication bypass via information disclosure

> [!example]- Solución
> **Aísla:** header filtrado → [[MOC - Broken access control]]
>
> 1. `/admin` dice que solo se accede desde IP interna. Quiero ver **cómo** decide eso.
> 2. Uso `TRACE /admin` (método que refleja los headers que el server recibe): la respuesta muestra que el front agrega `X-Custom-IP-Authorization: <mi IP>`.
> 3. Replico ese header con la IP esperada: `X-Custom-IP-Authorization: 127.0.0.1`.
> 4. **Confirma:** `/admin` accesible; borro a carlos.

^auth-bypass

### Information disclosure in version control history

> [!example]- Solución
> **Aísla:** `.git` expuesto → [[CWE-200 - Exposure of Sensitive Information to an Unauthorized Actor]]
>
> 1. El directorio `/.git` está servido. Lo descargo completo (git-dumper o wget recursivo).
> 2. Reconstruyo el repo y reviso la historia: `git log`, `git show <commit>`.
> 3. Un commit "removed admin password" lo había dejado antes en claro: lo recupero del diff.
> 4. **Confirma:** me logueo como administrator y borro a carlos.

^git-history

## Qué me llevo

- [ ] Validar → [[CWE-200 - Exposure of Sensitive Information to an Unauthorized Actor]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Rutas y archivos a probar (robots.txt, backups, .git, debug) → [[CWE-200 - Exposure of Sensitive Information to an Unauthorized Actor]]

## Notas

Alta confianza en los cinco. El de `.git` usa herramientas de reconstrucción (git-dumper) como entidad, no inline.
