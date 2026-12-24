---
tipo: entidad
clase-entidad: herramienta
tecnicas: []
aliases:
  - Burp
  - BurpSuite
tags:
  - dominio/web
---

# Burp Suite

## Qué es

Proxy de intercepción HTTP(S) y plataforma de testing web: Proxy, Repeater (reenvío manual), Intruder (fuzzing/brute), Decoder, Comparer y extensiones (BApp). Es el banco de trabajo donde se prueba a mano casi todo el dominio web — interceptar, modificar y repetir peticiones con control byte a byte.

## Qué técnicas implementa

- Soporte transversal de la explotación web: ajustar parámetros, cabeceras y cuerpo para IDOR, inyecciones, control de acceso, request smuggling, etc. El criterio de cada ataque vive en su MOC; Burp es el instrumento.
- Intruder como fuerza bruta/fuzzing de valores (p. ej. barrido de un parámetro o de un PIN).

## Cuándo NO usarla

Cuando alcanza `curl`/`ffuf` scriptable: para un barrido grande, Intruder en la edición Community está **estrangulado** (throttling) y conviene `ffuf`. Para automatizar, el script repetible gana. Burp brilla en el trabajo manual e interactivo, no en el volumen.

## Estado

Mantenida (PortSwigger). Community gratis con Intruder limitado; Pro para scanner y Intruder sin tope.

> [!tip] Por qué esta nota es corta
> El vault **no se organiza por herramienta**. El conocimiento vive en los MOC y notas de técnica web; esta nota sólo mapea el rol de Burp.
