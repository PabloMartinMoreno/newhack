---
tipo: entidad
clase-entidad: herramienta
tecnicas: []
aliases:
  - pspy
tags:
  - dominio/post-explotacion
---

# pspy

## Qué es

Monitor de procesos de Linux **sin privilegios**: lee `/proc` y los eventos de `inotify` sobre directorios de uso común para ver comandos que arrancan y archivos que cambian, incluyendo los de **root**, sin necesidad de ser root ni de capturar con `auditd`. Es la herramienta canónica para **descubrir cron jobs y servicios periódicos** que no aparecen en el `crontab` del usuario.

## Qué técnicas implementa

- Enumeración de tareas programadas y procesos privilegiados de corta vida (el `CMD: UID=0 ...` de un cron). Habilita después el abuso de cron (scripts escribibles, wildcard injection, PATH relativo).
- No ejecuta nada: solo observa. El abuso es un paso aparte.

## Cuándo NO usarla

Cuando ya tengo acceso de root o lectura de `/etc/cron*` y `/etc/systemd` alcanza: pspy agrega ruido de un binario nuevo en disco. Su valor es ver lo que **no** está en los archivos de config (cron de otros usuarios, procesos efímeros).

## Estado

Mantenida (DominicBreuker/pspy). Binario estático; subirlo deja huella en disco.

> [!tip] Por qué esta nota es corta
> El vault **no se organiza por herramienta**. El criterio de privesc por tareas programadas vive en las notas de técnica; esta nota sólo mapea qué observa pspy.
