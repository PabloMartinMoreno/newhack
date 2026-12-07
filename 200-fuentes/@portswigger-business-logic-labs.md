---
tipo: fuente
autor: "PortSwigger"
url: "https://portswigger.net/web-security/logic-flaws"
formato: curso
leido: 
aliases:
  - PortSwigger business logic
tags:
  - dominio/web
---

# @portswigger-business-logic-labs

## De qué va

Academy de PortSwigger, módulo **Business logic vulnerabilities**. Once labs: confianza en controles de cliente, fallos de reglas de negocio, entrada excepcional, endpoints de doble uso, validación de flujo y oráculos. No hay una sola clase CWE; cada uno es un supuesto roto del desarrollador. Cruza con [[MOC - Explotación web]] y [[MOC - Broken access control]].

## Progresión del módulo

Controles de cliente (precio, cantidad) → reglas de negocio mal impuestas (cupones) → lógica de bajo nivel (overflow) → entrada excepcional (truncado de email) → endpoint de doble uso → validación de flujo (saltar pasos) → máquina de estados → oráculos (dinero infinito, cifrado).

## Labs

### Excessive trust in client-side controls

> [!example]- Solución
> **Aísla:** control de cliente → [[Business logic - confianza en el cliente]]
> El precio viaja en la request de compra. Interceptar y bajarlo a `0` o `1`.

^cliente-precio

### High-level logic vulnerability

> [!example]- Solución
> **Aísla:** [[Business logic - confianza en el cliente]]
> Cantidad manipulable a valores negativos / combinaciones que dejan el total por debajo del saldo. Ajustar `quantity` para pagar lo que alcanza.

^cantidad

### Inconsistent security controls

> [!example]- Solución
> **Aísla:** control inconsistente → [[Business logic - reglas mal impuestas]]
> Registrarse con un email cualquiera, luego cambiar el email a `@dontwannacry.com` (dominio privilegiado) desde el perfil, que no revalida → acceso al panel admin.

^control-inconsistente

### Flawed enforcement of business rules

> [!example]- Solución
> **Aísla:** [[Business logic - reglas mal impuestas]]
> Dos cupones que no se pueden repetir, pero sí alternar. Aplicar `CODE1`, `CODE2`, `CODE1`… hasta vaciar el total.

^cupones-alternados

### Low-level logic flaw

> [!example]- Solución
> **Aísla:** overflow → [[Business logic - lógica de bajo nivel]]
> Intruder sobre `quantity` hasta desbordar el entero del total (wrap a negativo/pequeño), luego ajustar para quedar dentro del saldo.

^overflow

### Inconsistent handling of exceptional input

> [!example]- Solución
> **Aísla:** entrada excepcional → [[Business logic - reglas mal impuestas]]
> El email se trunca a N caracteres tras validar el dominio. Registrar `muy-largo…relleno@dontwannacry.com.evil.net` de modo que al truncar quede `@dontwannacry.com`.

^email-truncado

### Weak isolation on a dual-use endpoint

> [!example]- Solución
> **Aísla:** endpoint de doble uso → [[Broken access control - escalada de rol]]
> El cambio de contraseña sirve para self y admin. Omitir `current-password` y agregar `username=administrator` → resetear el password del admin.

^doble-uso

### Insufficient workflow validation

> [!example]- Solución
> **Aísla:** validación de flujo → [[Business logic - validación de flujo]]
> Comprar: el estado de "pedido confirmado" se puede alcanzar reenviando la request del paso final sin pasar por el pago.

^flujo

### Authentication bypass via flawed state machine

> [!example]- Solución
> **Aísla:** máquina de estados → [[Business logic - validación de flujo]]
> El login tiene un paso de selección de rol. Saltarlo (no enviar esa request, ir directo a `/admin`) → queda el rol por defecto (admin).

^state-machine

### Infinite money logic flaw

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** oráculo económico → [[Business logic - reglas mal impuestas]]
> Loop de gift cards: con un cupón de descuento sobre el gift card, comprarlo sale menos de lo que vale; canjearlo deja saldo neto. Automatizar con macro para repetir hasta el objetivo.

^dinero-infinito

### Authentication bypass via encryption oracle

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** oráculo de cifrado → [[Business logic - oráculo de cifrado]]
> La cookie "stay-logged-in" y el mensaje de error de email reflejado usan el mismo cifrado. Usar el endpoint de email como oráculo de cifrado/descifrado para forjar una cookie válida de `administrator`.

^oraculo-cifrado

## Qué me llevo

- [ ] Validar → [[Business logic - confianza en el cliente]] · [[Business logic - reglas mal impuestas]] · [[Business logic - validación de flujo]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Patrón de pensamiento (qué supuso el dev) → [[Business logic - checklist de supuestos]]

## Notas

Dinero infinito y oráculo de cifrado quedan marcados. La lógica de negocio no tiene matriz de payloads: es razonamiento sobre supuestos, no sintaxis.
