---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/deserialization"
formato: curso
leido: 
aliases:
  - PortSwigger deserialization
tags:
  - dominio/web
---

# @portswigger-deserialization-labs

## De qué va

Academy de PortSwigger, módulo **Insecure deserialization**. Diez labs: de manipular objetos serializados simples (PHP) a cadenas de gadgets pre-hechas (ysoserial, phpggc) y a medida (Java, PHP, PHAR). Clase: [[CWE-502 - Deserialization of Untrusted Data]]. Ejes en [[MOC - Deserialización]].

## Progresión del módulo

Modificar objeto/tipo serializado (PHP) → abusar de funcionalidad (gadget simple) → inyección de objeto arbitrario → gadget pre-hecho (Java Commons, phpggc, Ruby) → gadget a medida (Java, PHP) → PHAR.

## Labs

### Modifying serialized objects

> [!example]- Solución
> **Aísla:** objeto serializado PHP → [[Deserialización - manipulación de objeto]]
> Cookie de sesión = objeto PHP serializado base64. Decodificar, cambiar `admin` de `b:0` a `b:1`, recodificar.

^modificar-objeto

### Modifying serialized data types

> [!example]- Solución
> **Aísla:** [[Deserialización - manipulación de objeto]]
> Comparación débil de PHP (`==`). Cambiar el tipo: `access_token` a entero `0` y `username` a `s:0:""`/tipo que iguale con `0` → bypass.

^modificar-tipo

### Using application functionality to exploit insecure deserialization

> [!example]- Solución
> **Aísla:** gadget de la app → [[Deserialización - gadget de la aplicación]]
> La clase deserializada tiene un campo `avatar` (ruta) que se borra al eliminar cuenta. Setearlo a `/home/carlos/morale.txt` → al borrar cuenta, borra el archivo.

^funcionalidad-app

### Arbitrary object injection in PHP

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** inyección de objeto → [[Deserialización - inyección de objeto PHP]]
> Hallar una clase con `__destruct` que borra un archivo (`CustomTemplate`). Fabricar el objeto serializado con la ruta objetivo (leer el fuente vía info disclosure para los nombres de campo).

^inyeccion-php

### Exploiting Java deserialization with Apache Commons

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** gadget pre-hecho Java → [[Deserialización - gadget pre-hecho]]
> `java -jar ysoserial.jar CommonsCollections4 'rm /home/carlos/morale.txt' | base64` → poner en la cookie de sesión serializada Java.

^java-commons

### Exploiting PHP deserialization with a pre-built gadget chain

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** [[Deserialización - gadget pre-hecho]]
> Identificar el framework (Symfony) por el fuente; `phpggc Symfony/RCE4 exec 'rm ...'` y firmar el token con el secreto filtrado.

^php-phpggc

### Exploiting Ruby deserialization using a documented gadget chain

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** [[Deserialización - gadget pre-hecho]]
> Usar la cadena universal de Ruby documentada para RCE, adaptando el comando, en la cookie serializada (Marshal/base64).

^ruby

### Developing a custom gadget chain for Java deserialization

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** gadget a medida → [[Deserialización - gadget a medida]]
> Leer el fuente de la app, hallar una clase con método peligroso invocable desde `readObject`, y construir la cadena a mano.

^java-custom

### Developing a custom gadget chain for PHP deserialization

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** [[Deserialización - gadget a medida]]
> Igual en PHP: encadenar `__wakeup`/`__destruct` de clases propias de la app hacia una llamada peligrosa.

^php-custom

### Using PHAR deserialization to deploy a custom gadget chain

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** PHAR → [[Deserialización - PHAR]]
> Sin `unserialize()` directo: subir un PHAR con metadata serializada y disparar deserialización por una operación de archivo con wrapper `phar://`.

^phar

## Qué me llevo

- [ ] Validar → [[Deserialización - manipulación de objeto]] · [[Deserialización - inyección de objeto PHP]] · [[Deserialización - gadget pre-hecho]] · [[Deserialización - gadget a medida]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Gadgets por lenguaje (ysoserial, phpggc) → [[Deserialización - gadget chains - matriz de referencia]]
- [ ] Herramientas ysoserial / phpggc → entidades, no inline

## Notas

Solo los tres primeros (PHP serializado) son alta confianza; todo lo de gadget chains queda marcado — dependen de versión de framework y de leer el fuente. Formato serializado (PHP/Java/Ruby/.NET) es sintaxis → matriz, no eje.
