---
tipo: entidad
clase-entidad: herramienta
tecnicas: []
aliases:
  - chisel
tags:
  - dominio/red
---

# chisel

## Qué es

Túnel TCP/UDP sobre HTTP (opcionalmente con WebSocket/SSL), en un solo binario Go estático cliente+servidor. Su uso típico en post-explotación es el **túnel reverso**: el servidor escucha en mi Kali, el objetivo corre el cliente hacia afuera (sortea egress y NAT) y expone puertos internos del objetivo o un SOCKS hacia su red.

## Qué técnicas implementa

- Reenvío de puertos remoto y SOCKS dinámico para pivotar a servicios internos (loopback o segmento no ruteado). Mismo rol que `ssh -L/-R/-D` cuando no hay SSH utilizable.
- Es la alternativa portable cuando no hay credenciales SSH pero sí ejecución de comandos.

## Cuándo NO usarla

Cuando ya hay SSH con credenciales: `ssh -L/-R/-D` no deja un binario nuevo en disco ni una conexión saliente anómala a un puerto raro. chisel implica **subir un binario** (huella en disco y AV) y una **conexión saliente sostenida** fácil de marcar.

## Estado

Mantenida y activa (jpillora/chisel). Binario muy conocido y firmado por varios AV/EDR; conviene renombrar/compilar a medida si el objetivo está monitoreado.

> [!tip] Por qué esta nota es corta
> El vault **no se organiza por herramienta**. El criterio de pivoting vive en las notas de técnica; esta nota sólo mapea qué cubre chisel y cuándo estorba.
