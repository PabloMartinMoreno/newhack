---
tipo: moc
dominio: web
aliases:
  - MOC File upload
  - File upload
tags:
  - dominio/web
---

# MOC - File upload

> [!abstract] Nota de referencia paraguas
> La definición vive en [[CWE-434 - Unrestricted File Upload]]. Acá vive **la decisión**. Se encadena con [[MOC - File inclusion]].

Intersección de ejes ortogonales.

| Eje | Valores |
|---|---|
| Vector | formulario de subida · método HTTP escribible (PUT/WebDAV) · encadenado desde otra vuln |
| Validación evadida | extensión · MIME/`Content-Type` · magic bytes · doble extensión · contenido |
| Ejecución | ¿cae en webroot y corre? · ruta controlable · sobrescritura de archivo |
| Payload | webshell (php/jsp/aspx) · polyglot · SVG-XSS · XXE vía SVG/DOCX |
| Impacto | RCE · XSS almacenado · path traversal en el nombre · sobrescritura · DoS |

## Árbol de decisión — qué vector tengo

Antes de pelear con la validación: ¿cómo llega el archivo al server?

```
¿Cómo subo el archivo?
├─ Hay un formulario de subida           → bajar al árbol "qué valida"
├─ OPTIONS lista PUT en Allow:           → escribir el archivo directo, sin formulario → matriz § método HTTP escribible
└─ WebDAV habilitado (PROPFIND/MOVE)     → davtest/cadaver para escribir y mover → matriz § método HTTP escribible
```

Enumerar métodos con `OPTIONS` es parte de [[MOC - Reconocimiento web]]. El mismo abuso del verbo, con otro objetivo, está en [[Control de acceso bypass - matriz de referencia]]: allá se **salta un control** sobre un endpoint que existe; acá se **escribe un archivo nuevo** y se ejecuta. El payload es el mismo [[Webshell]].

## Árbol de decisión — qué valida el server

```
Subí una webshell .php simple. ¿Qué la rechaza?
├─ La extensión              → extensiones alternativas / doble ext / mayúsculas → matriz § extensión
├─ El Content-Type           → cambiar el header a image/png en la request → matriz § MIME
├─ Los magic bytes           → prepender GIF89a; / polyglot → matriz § magic bytes
├─ Nada, pero no ejecuta     → ¿dónde cayó? ver árbol de ejecución
└─ Se sube pero no la encuentro → path traversal en el nombre para elegir dónde cae
```

## Árbol de decisión — se subió pero ¿ejecuta?

```
¿El archivo subido ejecuta?
├─ Sí, cae en el webroot y corre        → RCE directo → [[Webshell]]
├─ Ejecuta pero un escaneo lo borra      → correr la ventana transitoria → [[MOC - Race conditions]]
├─ Cae en el webroot pero no ejecuta    → .htaccess para mapear la extensión / otra ext
└─ Cae fuera del webroot                → incluirlo con [[LFI - inclusión local]]  ← el combo
```

## Cheatsheets — entrada directa a los payloads

- [[File upload bypass - matriz de referencia]] — Evasión de extensión, MIME, magic bytes, doble extensión, `.htaccess`
- [[Webshells - matriz de referencia]] — Webshells mínimas por lenguaje, polyglots, one-liners de reverse shell

## Orden de aprendizaje

1. [[CWE-434 - Unrestricted File Upload]] — qué es y por qué validar bien es difícil
2. [[File upload - bypass de validación]] — evadir cada capa
3. [[File upload bypass - matriz de referencia]] — la sintaxis de cada bypass
4. [[Webshell]] → [[Webshells - matriz de referencia]] — el payload
5. El combo cuando no ejecuta: [[File upload + LFI]]

## Cara azul

| Qué | Telemetría | Firma |
|---|---|---|
| Subida maliciosa | [[Log de acceso del servidor web]] | `POST` multipart con extensión ejecutable o doble extensión |
| Ejecución de la webshell | [[Log de acceso del servidor web]] | `GET` al archivo subido con parámetro de comando; hijo de proceso del web server |

## Impacto más allá de RCE

Cuando la subida no da ejecución de código, sigue habiendo impacto según qué archivo acepta:

- [[File upload - SVG y XSS almacenado]] — SVG con script servido inline = XSS almacenado.
- [[File upload - XXE por archivo]] — SVG/DOCX/XML parseado en el server = lectura de archivos, SSRF. La subida es el vector; la vulnerabilidad es de [[MOC - XXE]], y ahí cuelga su `clase:`.
- [[File upload - sobrescritura por nombre]] — `../` en el nombre para elegir dónde cae o qué pisa.
- [[MOC - Race conditions]] — si el server **sube-escanea-borra**, el archivo es ejecutable en la ventana transitoria entre subida y borrado. La subida es el vector; la vulnerabilidad es una race (`CWE-362`, subestado oculto / recurso transitorio) y su decisión vive en ese MOC, igual que XXE cuelga de [[MOC - XXE]].

Payloads de SVG/XXE en [[File upload - archivos maliciosos - matriz de referencia]]; el dominio completo, en [[XXE formatos - matriz de referencia]].

## Huecos conocidos

- [x] Bypass + webshell + combo
- [x] SVG-XSS, XXE por archivo, sobrescritura por nombre — arriba
- [x] XXE completo — [[MOC - XXE]], dominio aparte, ya modelado
