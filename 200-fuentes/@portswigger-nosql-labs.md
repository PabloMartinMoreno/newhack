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
> En `category`, `'` provoca error; confirmar con `Gifts'||'1'=='1` (devuelve todo) vs `Gifts'||'1'=='2`.

^deteccion

### Exploiting NoSQL injection to extract data

> [!example]- Solución
> **Aísla:** [[NoSQL - inyección de sintaxis]]
> Condición booleana para revelar productos ocultos: `Gifts'&&this.released==0||'1'=='1`.

^extraccion-datos

### Exploiting NoSQL operator injection to bypass authentication

> [!example]- Solución
> **Aísla:** inyección de operador → [[NoSQL - inyección de operador]]
> Cambiar el JSON de login a `{"username":"admin","password":{"$ne":"x"}}` → cualquier password distinto de "x" matchea.

^bypass-auth

### Exploiting NoSQL operator injection to extract unknown fields

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** [[NoSQL - inyección de operador]]
> Con `$where` / `$regex` extraer el password de `carlos` carácter a carácter: `{"username":"carlos","password":{"$regex":"^a"}}` iterando por posición (oráculo booleano por respuesta de login).

^extraer-campos

## Qué me llevo

- [ ] Validar → [[NoSQL - inyección de sintaxis]] · [[NoSQL - inyección de operador]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Operadores MongoDB (`$ne`, `$regex`, `$where`, `$gt`) → [[NoSQL - operadores - matriz de referencia]]

## Notas

El de extracción por operador queda marcado; los otros tres, alta confianza. MongoDB es el motor de los labs.
