---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/race-conditions"
formato: curso
leido: 
aliases:
  - PortSwigger race conditions
tags:
  - dominio/web
---

# @portswigger-race-conditions-labs

## De qué va

Academy de PortSwigger, módulo **Race conditions**. Seis labs: límite excedido (limit overrun), bypass de rate limit, multi-endpoint, single-endpoint, ventana temporal y construcción parcial. Técnica base: enviar peticiones en paralelo con el "single-packet attack" de Burp. Ejes en [[MOC - Race conditions]].

## Progresión del módulo

Limit overrun (cupón) → bypass de rate limit → multi-endpoint (carrito vs pago) → single-endpoint (doble pendiente) → vulnerabilidad sensible al tiempo (token predecible) → construcción parcial (estado incompleto).

## Labs

### Limit overrun race conditions

> [!example]- Solución
> **Aísla:** limit overrun → [[Race condition - limit overrun]]
> El cupón de descuento valida "una vez" pero con TOCTOU. Enviar N peticiones de aplicar cupón en paralelo (Burp Repeater, "Send group in parallel" / single-packet) → se aplica varias veces.

^limit-overrun

### Bypassing rate limits via race conditions

> [!example]- Solución
> **Aísla:** [[Race condition - limit overrun]]
> El rate limit del login cuenta por ventana. Enviar muchos intentos de password en paralelo dentro de la misma ventana antes de que incremente el contador.

^rate-limit

### Multi-endpoint race conditions

> [!example]- Solución
> **Aísla:** multi-endpoint → [[Race condition - multi-endpoint]]
> Agregar al carrito y validar el pago en paralelo: meter un ítem caro justo después de que el pago se valida pero antes de confirmarse. Alinear con single-packet.

^multi-endpoint

### Single-endpoint race conditions

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** single-endpoint → [[Race condition - multi-endpoint]]
> El cambio de email genera dos cambios pendientes simultáneos que colisionan, dejando la sesión con un email del dominio privilegiado. Dos peticiones de cambio en paralelo.

^single-endpoint

### Exploiting time-sensitive vulnerabilities

> [!example]- Solución
> **Aísla:** token predecible por tiempo → [[Race condition - ventana temporal]]
> El token de reset se deriva del timestamp. Disparar reset propio y de la víctima en el mismo instante (paralelo) → ambos tokens coinciden.

^time-sensitive

### Partial construction race conditions

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** construcción parcial
> Durante el registro, el objeto usuario existe un instante con estado incompleto (sin verificación). Acceder a un recurso protegido en esa ventana enviando la petición en paralelo con el registro.

^partial-construction

## Qué me llevo

- [ ] Validar → [[Race condition - limit overrun]] · [[Race condition - multi-endpoint]] · [[Race condition - ventana temporal]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Técnica single-packet attack (HTTP/2) → entidad [[Burp Suite]], no inline

## Notas

Single-endpoint y partial construction quedan marcados para verificar. El single-packet attack de Burp es el habilitador de todo el módulo.
