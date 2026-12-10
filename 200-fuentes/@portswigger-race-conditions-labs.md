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

> [!tip] Habilitador común
> Todos estos labs necesitan que varias peticiones peguen **en la misma ventana TOCTOU**. La herramienta es el **single-packet attack** de Burp (HTTP/2): se agrupan las requests en un tab group de Repeater y se envían con "Send group in parallel" (o Turbo Intruder), que las entrega casi al mismo tiempo eliminando el jitter de red. Vive en la entidad [[Burp Suite]].

### Limit overrun race conditions

> [!example]- Solución
> **Aísla:** limit overrun → [[Race condition - limit overrun]]
>
> 1. El cupón de descuento se valida "una sola vez", pero entre el chequeo y el registro del uso hay una ventana (TOCTOU).
> 2. Aplico el cupón una vez para capturar la request.
> 3. Agrupo N copias de esa request y las mando **en paralelo** (single-packet): varias pasan el chequeo antes de que una registre el uso.
> 4. **Confirma:** el descuento se aplica varias veces; el total baja lo suficiente para comprar.

^limit-overrun

### Bypassing rate limits via race conditions

> [!example]- Solución
> **Aísla:** [[Race condition - limit overrun]]
>
> 1. El login limita intentos por ventana, pero incrementa el contador **después** de verificar la credencial.
> 2. Capturo un intento de login y agrupo muchos (cada uno con un password candidato).
> 3. Los mando en paralelo dentro de la misma ventana: se evalúan todos antes de que el contador suba.
> 4. **Confirma:** uno acierta el password de carlos sin disparar el bloqueo.

^rate-limit

### Multi-endpoint race conditions

> [!example]- Solución
> **Aísla:** multi-endpoint → [[Race condition - multi-endpoint]]
>
> 1. Comprar tiene dos endpoints: agregar al carrito y confirmar el pago. El pago valida el saldo, pero el contenido del carrito puede cambiar entre validación y cobro.
> 2. Preparo: carrito con algo barato que sí puedo pagar.
> 3. Agrupo y mando en paralelo la **confirmación de pago** y el **agregar el ítem caro**: el caro entra justo después de validar el saldo y antes de confirmar.
> 4. **Confirma:** me llevo el ítem caro pagando el barato.

^multi-endpoint

### Single-endpoint race conditions

> [!warning] Pasos de memoria — verificar contra el lab
> **Aísla:** single-endpoint → [[Race condition - multi-endpoint]]
>
> 1. El cambio de email crea un "pending email change". Dos cambios disparados a la vez colisionan en el almacenamiento del pendiente.
> 2. Mando en paralelo dos cambios de email: uno a un dominio cualquiera y otro al dominio privilegiado (`@target-internal`), de modo que el token de confirmación de uno valide el email del otro.
> 3. **Confirma:** la cuenta queda con el email privilegiado → acceso admin. Verificar el pareo de tokens contra el lab vivo.

^single-endpoint

### Exploiting time-sensitive vulnerabilities

> [!example]- Solución
> **Aísla:** token predecible por tiempo → [[Race condition - ventana temporal]]
>
> 1. El token de reset se deriva de un timestamp con poca resolución: dos resets hechos en el **mismo instante** generan el mismo token.
> 2. Agrupo y mando en paralelo el reset de mi cuenta y el de carlos (single-packet, mismo instante).
> 3. El token que me llega a mí es igual al de carlos.
> 4. **Confirma:** uso ese token para resetear el password de carlos.

^time-sensitive

### Partial construction race conditions

> [!warning] Pasos de memoria — verificar contra el lab (expert)
> **Aísla:** construcción parcial → [[MOC - Race conditions]]
>
> 1. Durante el registro, el objeto usuario se crea en varios pasos: existe un instante con estado **incompleto** (p. ej. sin el requisito de verificación aún aplicado).
> 2. Agrupo y mando en paralelo la request de registro y una petición a un recurso protegido que explote ese estado intermedio (p. ej. con una clave de API nula/predecible mientras el campo no está seteado).
> 3. **Confirma:** accedo al recurso en la ventana de construcción parcial. Verificar el recurso-objetivo exacto contra el lab vivo.

^partial-construction

## Qué me llevo

- [ ] Validar → [[Race condition - limit overrun]] · [[Race condition - multi-endpoint]] · [[Race condition - ventana temporal]] (`probado:` → fecha, `contexto: portswigger-academy`)
- [ ] Técnica single-packet attack (HTTP/2) → entidad [[Burp Suite]], no inline

## Notas

Single-endpoint y partial construction quedan marcados para verificar. El single-packet attack de Burp es el habilitador de todo el módulo.
