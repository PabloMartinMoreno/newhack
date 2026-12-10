---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/nosql-injection"
formato: curso
leido: 
aliases:
  - PortSwigger NoSQL
tags:
  - dominio/web
---

# @portswigger-nosql-labs

## De qué va

Academy de PortSwigger, módulo **NoSQL injection**. Cuatro labs: detección, extracción por inyección de sintaxis, y operadores (`$ne`, `$regex`, `$where`) para bypass de auth y extracción de campos. Ejes en [[MOC - NoSQL injection]].

## Progresión del módulo

Detección (romper sintaxis) → extracción de datos → inyección de operador para bypass de auth → inyección de operador para extraer campos desconocidos.

## Labs

### Detecting NoSQL injection

> [!example]- Solución
> **Aísla:** detección → [[NoSQL - inyección de sintaxis]]
>
> 1. El filtro de categoría va a una query MongoDB. Inyecto sintaxis para ver si rompe: `category=Gifts'` → error ⇒ mi input entra crudo.
> 2. Confirmo con un booleano: `Gifts'||'1'=='1` devuelve todos los productos; `Gifts'||'1'=='2` no. Es el oráculo clásico de inyección.
> 3. **Confirma:** la respuesta cambia según la condición ⇒ hay NoSQLi.

^deteccion

### Exploiting NoSQL injection to extract data

> [!example]- Solución
> **Aísla:** [[NoSQL - inyección de sintaxis]]
>
> 1. Sé que el filtro es inyectable. Quiero ver productos **no publicados** (`released == 0`), que la app oculta.
> 2. Construyo la condición dentro del JS que corre la query: `Gifts'&&this.released==0||'1'=='1`.
> 3. **Confirma:** aparecen los productos ocultos (unreleased).

^extraccion-datos

### Exploiting NoSQL operator injection to bypass authentication

> [!example]- Solución
> **Aísla:** inyección de operador → [[NoSQL - inyección de operador]]
>
> 1. El login manda JSON `{"username":"...","password":"..."}`. En Mongo puedo cambiar un valor string por un **objeto operador**.
> 2. Uso `$ne` ("not equal"): un password que "no sea X" matchea cualquier password real.
> 3. **Payload:** `{"username":"administrator","password":{"$ne":"x"}}` (o `"username":{"$ne":""}` si no sé el user).
> 4. **Confirma:** login como administrator.

^bypass-auth

### Exploiting NoSQL operator injection to extract unknown fields

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[NoSQL - inyección de operador]]
>
> 1. Quiero el password de carlos sin conocerlo. Uso `$regex` como oráculo booleano: si el regex matchea, el login/reset responde distinto.
> 2. Primero confirmo largo/alfabeto; después extraigo carácter a carácter anclando con `^`.
> 3. **Payload** (iterando posición y carácter): `{"username":"carlos","password":{"$regex":"^a.*"}}`, luego `^ab.*`, etc.
> 4. (Alternativa con `$where` para condiciones JS si el endpoint lo permite.)
> 5. **Confirma:** reconstruyo el password de carlos. Verificar el endpoint-oráculo exacto contra el lab vivo.

^extraer-campos

## Qué me llevo

- [ ] Validar → [[NoSQL - inyección de sintaxis]] · [[NoSQL - inyección de operador]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Operadores MongoDB (`$ne`, `$regex`, `$where`, `$gt`) → [[NoSQL - operadores - matriz de referencia]]

## Notas

El de extracción por operador queda marcado; los otros tres, alta confianza. MongoDB es el motor de los labs.
