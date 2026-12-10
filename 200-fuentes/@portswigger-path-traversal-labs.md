---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/file-path-traversal"
formato: curso
leido: 
aliases:
  - PortSwigger path traversal
tags:
  - dominio/web
---

# @portswigger-path-traversal-labs

## De qué va

Academy de PortSwigger, módulo **File path traversal**. Seis labs, uno por capa de filtro de ruta. El módulo de subida va aparte en [[@portswigger-file-upload-labs]]. Ejes en [[Path traversal]] y [[MOC - File inclusion]].

## Progresión del módulo

Sin filtro → se bloquean secuencias (ruta absoluta) → se quitan secuencias no recursivamente → URL-decode superfluo (doble codificación) → se valida el inicio de la ruta → se valida la extensión (null byte).

## Labs

### File path traversal, simple case

> [!example]- Solución
> **Aísla:** sin filtro → [[Path traversal]]
>
> 1. Las imágenes de producto se cargan con `GET /image?filename=12.jpg`. El valor entra directo a una lectura de archivo, sin filtro.
> 2. Subo por el árbol hasta la raíz y pido un archivo conocido. Tres `../` suelen sobrar, pero no molestan.
> 3. **Payload:** `?filename=../../../etc/passwd`.
> 4. **Confirma:** la "imagen" devuelve el contenido de `/etc/passwd`.

^simple

### File path traversal, traversal sequences blocked with absolute path bypass

> [!example]- Solución
> **Aísla:** [[Path traversal]]
>
> 1. Mismo `?filename=`, pero ahora un filtro bloquea las secuencias `../`.
> 2. Muchos lectores aceptan una **ruta absoluta** directamente: no necesito traversal si puedo nombrar el archivo desde la raíz.
> 3. **Payload:** `?filename=/etc/passwd`.
> 4. **Confirma:** devuelve `/etc/passwd`.

^ruta-absoluta

### File path traversal, traversal sequences stripped non-recursively

> [!example]- Solución
> **Aísla:** stripping no recursivo → [[Path traversal]]
>
> 1. El filtro **elimina** las cadenas `../`, pero una sola pasada (no recursivo): borra lo que encuentra y no vuelve a revisar el resultado.
> 2. Anido las secuencias para que, tras borrar la del medio, quede una `../` válida: `....//` → quita el `../` interno → queda `../`.
> 3. **Payload:** `?filename=....//....//....//etc/passwd`.
> 4. **Confirma:** devuelve `/etc/passwd`.

^stripping-no-recursivo

### File path traversal, traversal sequences stripped with superfluous URL-decode

> [!example]- Solución
> **Aísla:** doble URL-encoding → [[Path traversal]]
>
> 1. El filtro bloquea `../` incluso URL-encodeado una vez (`..%2f`). Pero la app **decodifica de más**: aplica un URL-decode extra después del filtro.
> 2. Codifico dos veces: el filtro ve `%252f` (inofensivo), la app lo decodifica a `%2f` y luego a `/`.
> 3. **Payload:** `?filename=..%252f..%252f..%252fetc/passwd`.
> 4. **Confirma:** devuelve `/etc/passwd`.

^doble-encode

### File path traversal, validation of start of path

> [!example]- Solución
> **Aísla:** validación del prefijo → [[Path traversal]]
>
> 1. El filtro exige que la ruta **empiece** por la carpeta base esperada (`/var/www/images/`).
> 2. Cumplo el prefijo y después escapo con traversal: arranco bien y me voy a la raíz.
> 3. **Payload:** `?filename=/var/www/images/../../../etc/passwd`.
> 4. **Confirma:** devuelve `/etc/passwd`.

^inicio-de-ruta

### File path traversal, validation of file extension with null byte bypass

> [!example]- Solución
> **Aísla:** null byte → [[Path traversal]]
>
> 1. El filtro exige que la ruta **termine** en una extensión permitida (`.png`).
> 2. Un byte nulo (`%00`) trunca la cadena en capas nativas (C): lo que va después satisface el filtro pero no llega a la lectura real.
> 3. **Payload:** `?filename=../../../etc/passwd%00.png`.
> 4. **Confirma:** el filtro ve `.png`, la lectura abre `/etc/passwd`. Solo funciona en stacks viejos sensibles al null byte.

^null-byte

## Qué me llevo

- [x] Destilar → [[Path traversal]]
- [x] Destilar → [[LFI - inclusión local]]
- [x] Destilar → [[LFI - de lectura a RCE]]
- [ ] Validar en lab los seis bypass (`probado:` → fecha, `contexto: portswigger-academy`)

## Notas

PortSwigger cubre traversal a fondo; wrappers PHP y LFI→RCE son más de HackTricks / labs propios. Las matrices combinan ambas fuentes; los payloads no se copian enteros.
