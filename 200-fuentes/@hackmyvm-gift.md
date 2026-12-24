---
tipo: fuente
autor: "HackMyVM"
url: "https://hackmyvm.eu/machines/machine.php?vm=gift"
formato: máquina
leido: 
aliases:
  - HackMyVM Gift
  - Gift
tags:
  - dominio/post-explotacion
  - plataforma/linux
---

# @hackmyvm-gift

## De qué va

Máquina **Gift** de HackMyVM (Linux, Fácil). No es una cadena web clásica: es un ejercicio de **pivoting** — se alcanza `Gift` **a través de `Blog`** usando Metasploit (autoroute + portfwd + brute SSH).

## Cadena en una línea

shell en `Blog` (pivot) → `shell_to_meterpreter` → `autoroute` agrega la red interna de `Blog` → `portscan/tcp` ve 22/80 en `Gift` → `portfwd` reenvía 80 (sin nada útil) y habilita el SSH → `ssh_login` brute → `root:simple` → sesión SSH en `Gift`.

## Pivoting — Metasploit a través de Blog

> **Técnica:** [[MOC - Movimiento lateral]] · [[Pivoting con Metasploit - autoroute y portfwd]] · [[Metasploit]] · [[Autenticación - fuerza bruta]]
>
> 1. Desde la shell en [[@vulnhub-blog]] (`Blog`), la actualizo a **meterpreter** (`nc` a un `multi/handler`, luego `post/multi/manage/shell_to_meterpreter`).
> 2. **autoroute:** `post/multi/manage/autoroute` detecta y agrega la red interna a la que `Blog` tiene acceso → el scanner de MSF alcanza `Gift`.
> 3. `auxiliary/scanner/portscan/tcp` → 22/80. `portfwd add -l 8080 -p 80 -r <gift>` (la web no da nada). `auxiliary/scanner/ssh/ssh_login` con `username root` → `root:simple`.
> 4. **Confirma:** `portfwd add -l 2222 -p 22 -r <gift>` + `ssh root@localhost -p 2222` (pass `simple`); ambas flags.

^pivoting

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[Pivoting con Metasploit - autoroute y portfwd]] · [[Autenticación - fuerza bruta]] (`probado:` → fecha real **solo si lo corrí**, `contexto: hackmyvm-gift`)
- [ ] Candidato a zettel: **autoroute vs portfwd** — `autoroute` enruta el tráfico de **módulos MSF** a la red interna; `portfwd` trae un puerto a tu máquina para herramientas externas. Dos capas distintas de pivoting. Enlace naranja arriba.

## Notas

Box atípico: el valor no es la vulnerabilidad de `Gift` (SSH `root:simple`) sino el **pivoting con Metasploit**. Distinción clave transferible: **`autoroute`** hace que los scanners/exploits de MSF lleguen a una red que no ves directamente, pero eso **no** aplica a herramientas fuera de Metasploit; para esas, **`portfwd`** trae el puerto a tu `localhost`. Depende de tener foothold previo en [[@vulnhub-blog]].
