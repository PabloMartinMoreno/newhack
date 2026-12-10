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
>
> 1. Agrego un producto caro al carrito y pago. El dev asume que el precio que llega en la request es el "verdadero".
> 2. Intercepto el `POST` de agregar al carrito: lleva el `price` en el cuerpo.
> 3. Lo bajo a `1` (o `0`).
> 4. **Confirma:** el pedido se completa pagando el precio manipulado.

^cliente-precio

### High-level logic vulnerability

> [!example]- Solución
> **Aísla:** [[Business logic - confianza en el cliente]]
>
> 1. El carrito acepta un `quantity` editable en la request. El dev no contempló valores raros.
> 2. Pruebo cantidades negativas / combinaciones que dejan el total **por debajo** de mi saldo (p. ej. sumar un ítem de cantidad negativa que resta).
> 3. Ajusto hasta que el total entra en lo que tengo.
> 4. **Confirma:** compro la chaqueta de cuero pagando menos de lo debido.

^cantidad

### Inconsistent security controls

> [!example]- Solución
> **Aísla:** control inconsistente → [[Business logic - reglas mal impuestas]]
>
> 1. El panel admin se habilita para emails `@dontwannacry.com`. El registro solo lo permite a ese dominio… pero el **cambio de email** del perfil no revalida.
> 2. Me registro con un email cualquiera y confirmo la cuenta.
> 3. Ya logueado, cambio mi email a `algo@dontwannacry.com` desde el perfil.
> 4. **Confirma:** aparece el panel admin; borro a carlos.

^control-inconsistente

### Flawed enforcement of business rules

> [!example]- Solución
> **Aísla:** [[Business logic - reglas mal impuestas]]
>
> 1. Hay dos cupones (`NEWCUST5`, `SIGNUP30`). Cada uno no se puede usar dos veces **seguidas**, pero sí **alternados**.
> 2. Aplico `CODE1`, luego `CODE2`, luego `CODE1`… el sistema cuenta cada uno como "distinto del anterior".
> 3. Repito hasta vaciar el total.
> 4. **Confirma:** compro pagando casi nada.

^cupones-alternados

### Low-level logic flaw

> [!example]- Solución
> **Aísla:** overflow → [[Business logic - lógica de bajo nivel]]
>
> 1. El total es un entero con signo que desborda si acumulo mucho. El dev no limitó la cantidad.
> 2. Intruder sobre `quantity` sumando ítems hasta que el total **envuelve** a negativo.
> 3. Después agrego unidades sueltas para dejar el total en un positivo chico, dentro de mi saldo.
> 4. **Confirma:** compro la chaqueta pagando una fracción.

^overflow

### Inconsistent handling of exceptional input

> [!example]- Solución
> **Aísla:** entrada excepcional → [[Business logic - reglas mal impuestas]]
>
> 1. El registro valida el **dominio** del email, pero luego la app **trunca** el email a N caracteres antes de usarlo.
> 2. Armo un email que valide por dominio `.evil.net` pero que, al truncarse a N, quede terminando en `@dontwannacry.com`.
> 3. **Payload:** `muy-largo-relleno...@dontwannacry.com.<relleno hasta pasar N>.evil.net` (ajustar largo para que el corte caiga justo tras `.com`).
> 4. **Confirma:** la cuenta queda como `@dontwannacry.com`; accedo al panel admin.

^email-truncado

### Weak isolation on a dual-use endpoint

> [!example]- Solución
> **Aísla:** endpoint de doble uso → [[Broken access control - escalada de rol]]
>
> 1. El cambio de password sirve para uno mismo **y** para admin, según el campo `username`. El dev confió en `current-password`.
> 2. Intercepto el POST, **borro** el parámetro `current-password` y pongo `username=administrator`.
> 3. El endpoint acepta el reset sin pedir la actual.
> 4. **Confirma:** seteo el password del administrator y entro.

^doble-uso

### Insufficient workflow validation

> [!example]- Solución
> **Aísla:** validación de flujo → [[Business logic - validación de flujo]]
>
> 1. La compra tiene pasos: carrito → pago → confirmación. El dev asumió que solo se llega a "confirmado" tras pagar.
> 2. Hago una compra legítima barata y capturo la request del **paso de confirmación** (`GET /cart/order-confirmation?order-confirmed=true`).
> 3. Pongo algo caro en el carrito y reenvío esa request de confirmación directamente, sin pagar.
> 4. **Confirma:** el pedido caro queda confirmado sin cobro.

^flujo

### Authentication bypass via flawed state machine

> [!example]- Solución
> **Aísla:** máquina de estados → [[Business logic - validación de flujo]]
>
> 1. El login tiene dos pasos: credenciales → selección de rol (`POST /role-selector`). El rol por defecto antes de elegir es admin, y el dev asumió que todos pasan por el selector.
> 2. Logueo con mis credenciales y, en vez de enviar la selección de rol, voy **directo** a `/admin`.
> 3. **Confirma:** el rol quedó en el default (admin); borro a carlos.

^state-machine

### Infinite money logic flaw

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** oráculo económico → [[Business logic - reglas mal impuestas]]
>
> 1. Combinación rentable: un cupón de descuento (`SIGNUP30`) aplicado a la compra de una **gift card** la deja más barata que su valor nominal; al canjearla, el saldo neto sube.
> 2. El loop: comprar gift card con descuento → canjear → repetir. Cada vuelta deja ganancia.
> 3. Automatizo con una macro de Burp (session handling) que repite comprar+canjear hasta juntar lo necesario.
> 4. **Confirma:** saldo suficiente para comprar la chaqueta. Verificar la macro contra el lab vivo.

^dinero-infinito

### Authentication bypass via encryption oracle

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** oráculo de cifrado → [[Business logic - oráculo de cifrado]]
>
> 1. Dos piezas usan el mismo cifrado: la cookie `stay-logged-in` (cifra `user:timestamp`) y el mensaje de error que **refleja descifrado** el email de un comentario rechazado.
> 2. El endpoint de comentario sirve de **oráculo de cifrado/descifrado**: le doy texto, me devuelve su versión cifrada/descifrada en la cookie `notification`/error.
> 3. Con el oráculo, cifro un payload que descifre a `administrator` (ajustando padding/bloques) y lo pongo como cookie `stay-logged-in`.
> 4. **Confirma:** sesión como administrator. Verificar el manejo de bloques/padding contra el lab vivo.

^oraculo-cifrado

## Qué me llevo

- [ ] Validar → [[Business logic - confianza en el cliente]] · [[Business logic - reglas mal impuestas]] · [[Business logic - validación de flujo]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Patrón de pensamiento (qué supuso el dev) → [[Business logic - checklist de supuestos]]

## Notas

Dinero infinito y oráculo de cifrado quedan marcados. La lógica de negocio no tiene matriz de payloads: es razonamiento sobre supuestos, no sintaxis.
