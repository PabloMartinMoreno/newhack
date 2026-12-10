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
>
> 1. La cookie de sesión es un objeto PHP serializado, en base64. La decodifico: `O:4:"User":2:{s:8:"username";s:6:"wiener";s:5:"admin";b:0;}`.
> 2. El campo `admin` es un booleano `b:0`. Lo cambio a `b:1`.
> 3. Recodifico en base64 y reemplazo la cookie.
> 4. **Confirma:** aparece el panel admin; borro a carlos.

^modificar-objeto

### Modifying serialized data types

> [!example]- Solución
> **Aísla:** [[Deserialización - manipulación de objeto]]
>
> 1. PHP compara con `==` (loose). Cambiando el **tipo** de un campo puedo forzar una comparación verdadera que no debería.
> 2. En el objeto serializado pongo `access_token` como entero `0` (`i:0`) y `username` a `s:0:""` o un valor que, al compararse con el token esperado por `==`, iguale.
> 3. Recodifico y reemplazo.
> 4. **Confirma:** el server valida la sesión como administrator por la comparación débil.

^modificar-tipo

### Using application functionality to exploit insecure deserialization

> [!example]- Solución
> **Aísla:** gadget de la app → [[Deserialización - gadget de la aplicación]]
>
> 1. El objeto serializado de sesión tiene un campo `avatar` (ruta de archivo) que la app **borra** al eliminar la cuenta.
> 2. Edito el objeto poniendo `avatar` = `/home/carlos/morale.txt`.
> 3. Disparo "Delete account".
> 4. **Confirma:** la app borra el archivo objetivo (lab resuelto). No hace falta RCE: la propia funcionalidad es el gadget.

^funcionalidad-app

### Arbitrary object injection in PHP

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** inyección de objeto → [[Deserialización - inyección de objeto PHP]]
>
> 1. Busco en el fuente (vía info disclosure, p. ej. un `.php~`/comentario) una clase con método mágico peligroso: `CustomTemplate` con un `__destruct` que hace `unlink($this->lock_file_path)`.
> 2. Fabrico a mano un objeto serializado de esa clase con el campo apuntando al archivo objetivo.
> 3. **Payload:** `O:14:"CustomTemplate":1:{s:14:"lock_file_path";s:23:"/home/carlos/morale.txt";}` (base64 en la cookie).
> 4. **Confirma:** al deserializar, `__destruct` borra el archivo. Verificar nombres de clase/campo contra el fuente del lab.

^inyeccion-php

### Exploiting Java deserialization with Apache Commons

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** gadget pre-hecho Java → [[Deserialización - gadget pre-hecho]]
>
> 1. La cookie es un objeto Java serializado (empieza por `rO0AB...` en base64). La app incluye Apache Commons Collections → gadget conocido.
> 2. Genero la cadena con ysoserial: `java -jar ysoserial.jar CommonsCollections4 'rm /home/carlos/morale.txt' | base64`.
> 3. Pego el resultado en la cookie de sesión.
> 4. **Confirma:** el comando se ejecuta (archivo borrado). La versión del gadget (CC3/CC4) depende del lab: verificar.

^java-commons

### Exploiting PHP deserialization with a pre-built gadget chain

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** [[Deserialización - gadget pre-hecho]]
>
> 1. Identifico el framework por el fuente/errores (Symfony) y encuentro el **secreto** (`SECRET_KEY`) por info disclosure, porque el token va firmado.
> 2. Genero la cadena: `phpggc Symfony/RCE4 exec 'rm /home/carlos/morale.txt'`.
> 3. Firmo el payload con el secreto (HMAC que la app espera) y lo pongo en la cookie.
> 4. **Confirma:** RCE, archivo borrado. Versión de gadget y cómputo de la firma dependen del lab: verificar.

^php-phpggc

### Exploiting Ruby deserialization using a documented gadget chain

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** [[Deserialización - gadget pre-hecho]]
>
> 1. La cookie es un objeto Ruby (Marshal) en base64. Uso la **cadena universal documentada** de Ruby para RCE.
> 2. Adapto el comando (`rm /home/carlos/morale.txt`) dentro de la cadena pública y la serializo con Marshal → base64.
> 3. Reemplazo la cookie.
> 4. **Confirma:** RCE, archivo borrado. Verificar la cadena para la versión de Ruby del lab.

^ruby

### Developing a custom gadget chain for Java deserialization

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** gadget a medida → [[Deserialización - gadget a medida]]
>
> 1. Sin librería con gadget conocido: leo el **fuente de la app** y busco una clase cuyo `readObject`/getter dispare un método peligroso (ejecución, acceso a archivo).
> 2. Construyo a mano el objeto serializado que, al deserializarse, recorra esa cadena propia de la app.
> 3. **Confirma:** RCE. La cadena depende por completo del código del lab: verificar.

^java-custom

### Developing a custom gadget chain for PHP deserialization

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** [[Deserialización - gadget a medida]]
>
> 1. Igual que el anterior, en PHP: encadeno métodos mágicos de clases propias (`__wakeup`, `__destruct`, `__toString`) hacia una llamada peligrosa, leyendo el fuente.
> 2. Fabrico el objeto serializado que dispara la cadena.
> 3. **Confirma:** RCE/borrado del archivo. Cadena específica del lab: verificar.

^php-custom

### Using PHAR deserialization to deploy a custom gadget chain

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** PHAR → [[Deserialización - PHAR]]
>
> 1. No hay `unserialize()` directo, pero una operación de archivo acepta el wrapper `phar://` → PHP deserializa la **metadata** del PHAR automáticamente.
> 2. Construyo un PHAR cuya metadata serializada dispare un gadget de la app; lo disfrazo de imagen para subirlo.
> 3. Disparo la operación de archivo con `phar://ruta/al/archivo`.
> 4. **Confirma:** la deserialización de la metadata ejecuta la cadena. Gadget y disparo dependen del lab: verificar.

^phar

## Qué me llevo

- [ ] Validar → [[Deserialización - manipulación de objeto]] · [[Deserialización - inyección de objeto PHP]] · [[Deserialización - gadget pre-hecho]] · [[Deserialización - gadget a medida]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Gadgets por lenguaje (ysoserial, phpggc) → [[Deserialización - gadget chains - matriz de referencia]]
- [ ] Herramientas ysoserial / phpggc → entidades, no inline

## Notas

Solo los tres primeros (PHP serializado) son alta confianza; todo lo de gadget chains queda marcado — dependen de versión de framework y de leer el fuente. Formato serializado (PHP/Java/Ruby/.NET) es sintaxis → matriz, no eje.
