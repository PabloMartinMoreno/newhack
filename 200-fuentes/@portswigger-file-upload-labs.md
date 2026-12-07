---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/file-upload"
formato: curso
leido: 
aliases:
  - PortSwigger file upload
tags:
  - dominio/web
---

# @portswigger-file-upload-labs

## De qué va

Academy de PortSwigger, módulo **File upload vulnerabilities**. Siete laboratorios en progresión: cada uno agrega una capa de validación sobre el anterior, así que el módulo entero enseña **cómo escala el filtro de subida y por dónde cede cada capa**.

El criterio de *cuándo elijo cada bypass* vive en [[MOC - File upload]]; acá quedan los pasos concretos de cada lab y el payload tal como funcionó. Un lab no cambia con el tiempo, así que el payload copiado no caduca; las variantes generales viven en las matrices enlazadas.

## Progresión del módulo

1. Sin validación — se sube `.php` y corre.
2. Valida `Content-Type` — se falsifica la cabecera.
3. Valida tipo pero no ejecuta donde cae — traversal a un directorio que sí ejecuta.
4. Lista negra de extensiones — se sube `.htaccess` que mapea otra extensión a PHP.
5. Lista negra + sin `.htaccess` — ofuscación de extensión (null byte).
6. Valida contenido de imagen (magic bytes) — polyglot imagen+PHP.
7. Valida de verdad pero borra el archivo tras chequear — race condition en la ventana.

## Labs

### Remote code execution via web shell upload

> [!example]- Solución
> **Aísla:** sin validación efectiva → [[File upload - bypass de validación]]
> 1. Subir como avatar un archivo `exploit.php` con `<?php echo file_get_contents('/home/carlos/secret'); ?>`.
> 2. Volver a la cuenta; el avatar carga desde `/files/avatars/exploit.php`.
> 3. Pedir esa URL (botones del navegador o Repeater) → devuelve el secreto.
> 4. Enviar el secreto.
>
> **Payload:** webshell PHP mínima → [[Webshells - matriz de referencia]].

^lab-sin-validacion

### Web shell upload via Content-Type restriction bypass

> [!example]- Solución
> **Aísla:** el servidor valida la cabecera `Content-Type`, controlable por el cliente → [[File upload - bypass de validación]]
> 1. Subir `exploit.php` → rechazado ("solo JPEG/PNG").
> 2. Interceptar la petición de subida en Burp.
> 3. Cambiar `Content-Type: application/octet-stream` por `image/jpeg` en la parte del multipart del archivo.
> 4. Reenviar; pasa. Pedir `/files/avatars/exploit.php`.

^lab-content-type

### Web shell upload via path traversal

> [!example]- Solución
> **Aísla:** valida el tipo pero los archivos **no se ejecutan** en el directorio donde se sirven → [[File upload - bypass de validación]] + [[Path traversal]]
> 1. Subir `exploit.php`; cae en `/files/avatars/` que está configurado para **no** ejecutar PHP (sirve el fuente).
> 2. Interceptar y cambiar el `filename` del multipart a `../exploit.php`. Si lo depura, URL-encodear la barra: `..%2fexploit.php`.
> 3. El archivo escapa un nivel, a un directorio que sí ejecuta.
> 4. Pedir `/files/exploit.php` (un nivel arriba de `avatars`).

^lab-path-traversal

### Web shell upload via extension blacklist bypass

> [!example]- Solución
> **Aísla:** lista negra de extensiones (`.php` bloqueado) → [[File upload - bypass de validación]]
> 1. Subir un `.htaccess` con `AddType application/x-httpd-php .l33t` — reconfigura Apache para tratar `.l33t` como PHP. `.htaccess` no está en la lista negra.
> 2. Subir `exploit.l33t` con la webshell PHP.
> 3. Pedir `/files/avatars/exploit.l33t` → ejecuta.
>
> **Variantes por servidor** (web.config en IIS, etc.) → [[File upload - archivos maliciosos - matriz de referencia]].

^lab-blacklist

### Web shell upload via obfuscated file extension

> [!example]- Solución
> **Aísla:** lista negra sin posibilidad de `.htaccess`; la validación lee mal la extensión → [[File upload - bypass de validación]]
> 1. Subir `exploit.php` → rechazado.
> 2. Interceptar y renombrar el `filename` a `exploit.php%00.jpg` (null byte). La validación ve `.jpg`; al guardar, el null byte trunca y queda `exploit.php`.
> 3. Pedir `/files/avatars/exploit.php`.
>
> Otras ofuscaciones (doble extensión, mayúsculas, `.pHp`, punto/espacio final) → [[File upload bypass - matriz de referencia]].

^lab-ofuscacion

### Remote code execution via polyglot web shell upload

> [!example]- Solución
> **Aísla:** valida el **contenido** real de la imagen (magic bytes), no solo la extensión → [[File upload - bypass de validación]]
> 1. Partir de un JPG real. Inyectar PHP en un campo de metadatos:
>    `exiftool -Comment="<?php echo file_get_contents('/home/carlos/secret'); ?>" imagen.jpg -o polyglot.php`
> 2. El archivo sigue siendo un JPG válido (pasa el chequeo de contenido) y contiene PHP ejecutable.
> 3. Subirlo y pedir `/files/avatars/polyglot.php`.
>
> **Payload:** polyglot imagen+PHP → [[File upload - archivos maliciosos - matriz de referencia]].

^lab-polyglot

### Web shell upload via race condition

> [!example]- Solución
> **Aísla:** valida correctamente, pero guarda el archivo en una ubicación ejecutable **antes** de moverlo/borrarlo tras el chequeo. Ventana de ejecución → [[File upload - bypass de validación]]
> 1. Subir `exploit.php`; observar que queda accesible unos milisegundos antes de borrarse.
> 2. Enviar en paralelo la subida y muchas peticiones a `/files/avatars/exploit.php` (Burp: agrupar en Repeater y "Send group in parallel", o Turbo Intruder).
> 3. Una petición pega en la ventana y devuelve el secreto antes del borrado.
>
> El eje de concurrencia en general → [[MOC - Race conditions]].

^lab-race-condition

## Qué me llevo

- [ ] Validar en lab → [[File upload - bypass de validación]] (pasar `probado:` a fecha real, `contexto: portswigger-academy`)
- [ ] Payloads de extensión/ofuscación nuevos → [[File upload bypass - matriz de referencia]]
- [ ] Payloads de archivo malicioso (`.htaccess`, web.config, polyglot) → [[File upload - archivos maliciosos - matriz de referencia]]
- [ ] Encadenado traversal/LFI ya cubierto en [[File upload + LFI]] y [[Path traversal]]

## Notas

Los labs enseñan el bypass aislado; el criterio de en qué orden probarlos y qué impacto perseguir es [[MOC - File upload]]. La colección entera de técnicas de bypass de PortSwigger alimenta las matrices, no se copia lab por lab.
