---
tipo: fuente
autor: "VulnHub"
url: "https://www.vulnhub.com/entry/infovore-1,504/"
formato: máquina
leido: 
aliases:
  - VulnHub Infovore
  - Infovore
tags:
  - dominio/web
  - plataforma/linux
---

# @vulnhub-infovore

## De qué va

Máquina **Infovore** de VulnHub (Linux, Media). Cadena **web → root** con dos joyas: **LFI → RCE vía phpinfo + race condition**, y **escape de Docker por el grupo `docker`**.

## Cadena en una línea

`info.php` revela `file_uploads=On` → param `filename` es **LFI** (wrappers y logs bloqueados) → **LFI2RCE vía phpinfo + race condition** (`phpinfolfi.py`: subo temporal, leo el `tmp_name` de phpinfo e incluyo antes del borrado) → `www-data` **dentro de un contenedor Docker** → `.oldkeys.tgz` → `ssh2john` → `choclate93` → root del contenedor → `id_rsa` reusa la pass → `ssh admin@host` → `admin` está en grupo **`docker`** → monto `/` del host en un contenedor → `chmod u+s /bin/bash` → `root`.

## Foothold — LFI2RCE phpinfo + race

> **Técnica:** [[MOC - File inclusion]] · [[LFI a RCE - phpinfo + race condition]] · [[MOC - Race conditions]]
>
> 1. `info.php` confirma `file_uploads=On`. El param `filename` es LFI pero sin wrappers ni logs accesibles.
> 2. **phpinfo + race:** PHP guarda el upload en un temporal que borra al terminar el request; phpinfo filtra su `tmp_name`. El exploit sube un POST multipart y corre contra el reloj para incluir `/tmp/php...` antes del borrado (`phpinfolfi.py`).
> 3. **Confirma:** reverse shell `www-data`.

^foothold

## Lateral — salida del contenedor

> **Técnica:** [[Docker - enumeración desde dentro del contenedor]] · [[Cracking de claves SSH - ssh2john]] · [[Reutilización de contraseñas]]
>
> 1. `hostname -I` / `ls -la /` → estoy en un contenedor; `.oldkeys.tgz` tiene una clave DSA. `ssh2john` + rockyou → `choclate93`.
> 2. Root del contenedor; en `/root/.ssh` una `id_rsa` con la **misma pass** → `ssh -i id_rsa admin@192.168.150.1` (host).
> 3. **Confirma:** shell `admin` en el host.

^lateral

## Root — abuso del grupo docker

> **Técnica:** [[Enumeración de privesc Linux - matriz de referencia]] (grupos) · [[Grupo docker - escape a root]]
>
> 1. `id` → `admin` está en el grupo **`docker`**.
> 2. Monto la raíz del host en un contenedor y pongo SUID a bash:
>    ```bash
>    docker run -it -v /:/mnt/root alpine chroot /mnt/root
>    chmod u+s /bin/bash   # dentro; luego fuera:
>    bash -p
>    ```
> 3. **Confirma:** `bash -p` → root.

^root

## Qué me llevo

- [ ] Técnicas que alimenta este box → [[LFI a RCE - phpinfo + race condition]] · [[Grupo docker - escape a root]] (`probado:` → fecha real **solo si lo corrí**, `contexto: vulnhub-infovore`)
- [ ] Candidato a zettel: **LFI2RCE phpinfo+race** — cuando no hay wrappers ni logs, phpinfo filtra el `tmp_name` del upload temporal y se incluye en la ventana antes del borrado. Enlace naranja arriba. Cruza con [[MOC - Race conditions]] (subestado oculto / recurso transitorio).
- [ ] Candidato a zettel: **grupo `docker` = root** — montar `/` del host en un contenedor (equivale a root). Enlace naranja arriba.

## Notas

Dos técnicas que valen el box. El **phpinfo+race** es el LFI2RCE de último recurso (sin `php://filter`, sin logs): abusás de que phpinfo imprime el path del temporal y lo incluís antes de que PHP lo borre — es una **race condition** de recurso transitorio. El root por **grupo `docker`** es privesc trivial una vez que estás en el grupo: montás el filesystem del host.
