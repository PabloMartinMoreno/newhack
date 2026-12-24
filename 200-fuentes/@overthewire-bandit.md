---
tipo: fuente
autor: "OverTheWire"
url: "https://overthewire.org/wargames/bandit/"
formato: wargame
leido: 
aliases:
  - OverTheWire Bandit
  - Bandit
tags:
  - dominio/post-explotacion
  - plataforma/linux
---

# @overthewire-bandit

## De qué va

Wargame **Bandit** de OverTheWire (niveles 0→32): fundamentos de CLI Linux, manejo de archivos raros, red básica, SUID, cron, shells restringidas y git. No es una máquina (no hay foothold→root); cada nivel entrega la cred del siguiente. Lo guardo como **una sola fuente** porque la mayoría son "cómo uso un comando" (payload): lo reutilizable sale abajo como candidatos a zettel/matriz.

## Cadena por nivel

Passwords omitidas (son públicas pero no aportan). Cada fila: qué enseña + comando clave.

| Nivel | Qué enseña | Clave |
|---|---|---|
| 0 | SSH básico | `ssh bandit0@...-p 2220`; `sshpass -p/-f` como alterna |
| 1 | archivo llamado `-` | `cat ./-` / `cat < -` |
| 2 | espacios en nombre | `cat 'spaces in this filename'` |
| 3 | archivos ocultos | `ls -a` → `cat ...Hiding` |
| 4 | tipo de archivo | `file ./*` → el `ASCII text` |
| 5 | find por atributos | `find . -readable -size 1033c ! -executable` |
| 6 | find por owner/group/size | `find / -user X -group Y -size 33c 2>/dev/null` |
| 7 | grep + awk | `grep millionth data.txt \| awk '{print $NF}'` |
| 8 | línea única | `sort data.txt \| uniq -u` |
| 9 | strings | `strings data.txt \| grep ===` |
| 10 | base64 | `base64 -d data.txt` |
| 11 | ROT13 | `tr A-Za-z N-ZA-Mn-za-m` |
| 12 | hexdump + descompresión anidada | `xxd -r` → desanidar (7z para todo formato) |
| 13 | clave SSH privada filtrada | `ssh -i sshkey.private bandit14@localhost` |
| 14 | enviar a puerto con nc | `nc localhost 30000` |
| 15 | servicio SSL | `ncat --ssl localhost 30001` |
| 16 | scan de puertos + SSL | `nmap -sV -p31000-32000` → `ncat --ssl` el `ssl/echo` |
| 17 | diff de archivos | `diff password.old password.new` |
| 18 | `.bashrc` que desloguea | `ssh ... bandit18@... bash` (comando directo) |
| 19 | binario SUID a medida | `./bandit20-do cat /etc/bandit_pass/bandit20` |
| 20 | SUID cliente que compara en loopback | `nc -l -p 3333` + `./suconnect 3333` |
| 21 | cron en `/etc/cron.d` | leer el script → leer el `/tmp/...` que escribe |
| 22 | cron con nombre derivado | `echo I am user X \| md5sum` → leer ese `/tmp/<hash>` |
| 23 | cron ejecuta scripts de un spool | dejar script en `/var/spool/.../foo` que copia la pass |
| 24 | brute force de PIN por nc | `for p in {0000..9999}; ... \| nc localhost 30002 \| grep -v Wrong` |
| 25 | escape de `more` (shell restringida) | achicar ventana → `v` → `:set shell=/bin/bash` → `:shell` |
| 26 | SUID `bandit26-do` | `./bandit26-do cat /etc/bandit_pass/bandit27` |
| 27 | git clone por SSH | `git clone ssh://...@localhost:2220/.../repo` |
| 28 | secreto en historial git | `git log` / `git show <commit>` (fix info leak) |
| 29 | secreto en otra rama | `git branch -a` → `git checkout dev` |
| 30 | secreto en un tag | `git tag` → `git show secret` |
| 31 | push a repo remoto | `git add -f key.txt; git commit; git push -u origin master` |
| 32 | escape de uppercase shell | ejecutar `$0` (relanza shell sin la restricción) |

## Qué me llevo

Lo que no es "comando suelto" y merece cruzar a técnica/matriz (enlaces naranjas; `contexto: overthewire-bandit`):

- [ ] **SUID a medida que ejecuta como otro usuario** (niveles 19/26: `*-do`) → fila de [[Enumeración de privesc Linux - matriz de referencia]] (SUID). Es el mismo principio que un binario `-do`/wrapper que corre con euid de otro.
- [ ] **cron que ejecuta scripts de un spool escribible** (nivel 23/24) → candidato [[Abuso de cron - directorio de spool escribible]]. Pariente de [[Abuso de cron - symlink a /etc/passwd]] y [[Wildcard injection en tar]].
- [ ] **secretos en git más allá de HEAD** (28/29/30) → candidato [[Repositorio git - secretos en historial, ramas y tags]]. Cruza con [[@vulnhub-darkhole2]] (creds en commit viejo) y [[Repositorio .git expuesto]].
- [ ] **escape de shell restringida** (25 `more`/`vi`, 32 `$0`) → candidato [[Escape de shell restringida (rbash) - matriz de referencia]]. Técnica de post-explotación transferible (`vi :shell`, `$0`, env tricks).
- [ ] **brute force contra servicio por nc** (24) → fila de matriz de fuerza bruta; patrón `for ... | nc | grep -v`.

## Notas

Bandit es base de Linux, no pentest. Entra al vault **comprimido en una sola fuente** porque atomizar 33 "cómo uso `find`/`tr`/`base64`" violaría la regla de filtro. Lo único con valor de decisión es lo de "Qué me llevo": SUID-wrapper, cron-spool, git-history, y los dos **escapes de shell restringida** (los mejores del set, poco cubiertos en otras máquinas).
