---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/access-control"
formato: curso
leido: 
aliases:
  - PortSwigger access control
  - PortSwigger IDOR
tags:
  - dominio/web
---

# @portswigger-access-control-labs

## De qué va

Academy de PortSwigger, módulo **Access control vulnerabilities**. Trece labs: controles verticales rotos (funcionalidad admin), roles manipulables, control por URL/método/Referer, y controles horizontales rotos (IDOR). Ejes en [[MOC - Broken access control]].

## Progresión del módulo

Admin sin proteger (predecible, URL en JS) → rol por parámetro/perfil → bypass de control por URL (`X-Original-URL`), por método, por Referer → IDOR por parámetro (ID predecible, GUID, fuga en redirect, password expuesto, descarga directa) → paso sin control en proceso multistep.

## Labs

### Unprotected admin functionality

> [!example]- Solución
> **Aísla:** admin sin proteger → [[Broken access control - funcionalidad admin]]
>
> 1. El panel admin existe pero "oculto". Lo primero ante acceso: mirar qué delata rutas sensibles.
> 2. `GET /robots.txt` lista `/administrator-panel` (lo esconden de buscadores, lo exponen al atacante).
> 3. Entro a `/administrator-panel` directo: no hay control, carga igual.
> 4. **Confirma:** borro a carlos desde el panel.

^admin-robots

### Unprotected admin functionality with unpredictable URL

> [!example]- Solución
> **Aísla:** [[Broken access control - funcionalidad admin]]
>
> 1. Ahora la URL del panel no es adivinable, pero el front-end necesita conocerla para mostrar/ocultar el botón.
> 2. Leo el **fuente JS** de la home: la URL del panel está hardcodeada en una condición que solo la enseña a admins.
> 3. Voy directo a esa URL.
> 4. **Confirma:** panel accesible, borro a carlos.

^admin-url-js

### User role controlled by request parameter

> [!example]- Solución
> **Aísla:** rol por parámetro → [[Broken access control - escalada de rol]]
>
> 1. Logueado como usuario normal, veo una cookie `Admin=false`: el rol viaja del lado del cliente.
> 2. Intercepto y cambio `Admin=true`.
> 3. Accedo a `/admin`.
> 4. **Confirma:** panel accesible, borro a carlos.

^rol-parametro

### User role can be modified in user profile

> [!example]- Solución
> **Aísla:** [[Broken access control - escalada de rol]]
>
> 1. El update de email manda JSON; la respuesta del perfil incluye un `roleid`. Pruebo si el update acepta ese campo (mass assignment).
> 2. Agrego `"roleid":2` al JSON del update (2 = admin en este lab).
> 3. El server lo acepta y me promueve.
> 4. **Confirma:** `/admin` accesible, borro a carlos.

^rol-perfil

### URL-based access control can be circumvented

> [!example]- Solución
> **Aísla:** bypass por URL → [[Broken access control - bypass de control]]
>
> 1. El control de `/admin` lo aplica un front-end/proxy, pero el back-end soporta `X-Original-URL` (enruta por esa cabecera en vez de por la línea de request).
> 2. Pido una ruta permitida y meto la real en la cabecera: el proxy ve `/`, el back sirve `/admin`.
> 3. **Payload:** `GET / ` con `X-Original-URL: /admin/delete?username=carlos` (el parámetro va en la query real de la request).
> 4. **Confirma:** carlos borrado.

^bypass-url

### Method-based access control can be circumvented

> [!example]- Solución
> **Aísla:** bypass por método → [[Broken access control - bypass de control]]
>
> 1. El control de las acciones admin está escrito solo para `POST`. Pruebo el mismo endpoint con otro verbo.
> 2. Como admin, capturo una acción (promover usuario) y la reenvío como `GET` con los parámetros en la query.
> 3. Repito con mi sesión de usuario normal: el control no aplica al GET.
> 4. **Confirma:** acción admin ejecutada como usuario sin privilegios.

^bypass-metodo

### User ID controlled by request parameter

> [!example]- Solución
> **Aísla:** IDOR → [[IDOR - referencia directa a objeto]]
>
> 1. Mi cuenta carga en `/my-account?id=wiener`: el `id` es el usuario y es editable.
> 2. Cambio `id=carlos`.
> 3. La página sirve los datos de carlos sin verificar que sean míos.
> 4. **Confirma:** leo la API key de carlos.

^idor-parametro

### User ID controlled by request parameter, with unpredictable user IDs (GUIDs)

> [!example]- Solución
> **Aísla:** [[IDOR - referencia directa a objeto]]
>
> 1. Igual que el anterior pero `id` es un **GUID** no adivinable. Hay que **encontrarlo**, no adivinarlo.
> 2. Los GUID se filtran: busco un post o comentario de carlos; el enlace a su autor lleva su GUID.
> 3. Uso ese GUID en `/my-account?id=<guid-carlos>`.
> 4. **Confirma:** leo la API key de carlos.

^idor-guid

### User ID controlled by request parameter with data leakage in redirect

> [!example]- Solución
> **Aísla:** [[IDOR - referencia directa a objeto]]
>
> 1. Pedir `/my-account?id=carlos` redirige (302) a la home: parece que el control funciona.
> 2. Pero miro el **cuerpo de la respuesta 302** en Burp: antes de redirigir, el server ya volcó los datos de carlos.
> 3. **Confirma:** la API key de carlos está en el body del 302.

^idor-redirect-leak

### User ID controlled by request parameter with password disclosure

> [!example]- Solución
> **Aísla:** [[IDOR - referencia directa a objeto]]
>
> 1. La página de "update profile" prellena el campo de password en el HTML (en el `value` del input), para el propio usuario.
> 2. Accedo al perfil del administrator vía el parámetro de usuario.
> 3. Leo el `value` del input de password en el fuente.
> 4. **Confirma:** me logueo como administrator con ese password y borro a carlos.

^idor-password

### Insecure direct object references

> [!example]- Solución
> **Aísla:** IDOR en archivos → [[IDOR - referencia directa a objeto]]
>
> 1. El chat permite descargar la transcripción: `GET /download-transcript/<N>.txt`, con `N` secuencial.
> 2. Decremento: pido `1.txt` (una conversación anterior, de otro usuario).
> 3. **Confirma:** la transcripción de otro usuario incluye su password; me logueo con él.

^idor-archivos

### Multi-step process with no access control on one step

> [!example]- Solución
> **Aísla:** paso sin control → [[Broken access control - proceso multistep]]
>
> 1. Promover a admin tiene dos pasos: cargar el form (paso 1) y confirmar por POST (paso 2). El paso 1 valida privilegios; el paso 2 **no revalida**.
> 2. Como admin capturo la request del paso 2 (POST de confirmación con `username`+`action`).
> 3. La reenvío con mi sesión de usuario normal.
> 4. **Confirma:** me auto-promuevo a admin.

^multistep

### Referer-based access control

> [!example]- Solución
> **Aísla:** bypass por Referer → [[Broken access control - bypass de control]]
>
> 1. Las acciones `/admin/...` validan que el `Referer` apunte a `/admin` (confían en una cabecera que el cliente controla).
> 2. Como usuario normal, capturo la acción admin (p. ej. upgrade de usuario) y le agrego `Referer: https://TARGET/admin`.
> 3. **Confirma:** la acción pasa pese a no ser admin.

^referer

## Qué me llevo

- [ ] Validar → [[IDOR - referencia directa a objeto]] · [[Broken access control - escalada de rol]] · [[Broken access control - bypass de control]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Cabeceras de bypass (`X-Original-URL`, `X-Rewrite-URL`, Referer) → [[Bypass de control de acceso - matriz de referencia]]

## Notas

Alta confianza en los trece. La clase es siempre acceso roto (vertical u horizontal); el vector (parámetro, cabecera, paso) lo indexa el MOC.
