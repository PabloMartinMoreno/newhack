---
tipo: meta
aliases:
  - Progreso
  - Bitácora
tags:
  - meta/avances
---

# Avances

Bitácora de construcción del vault. Decisiones y pendientes, no changelog de archivos.

## Estado actual

- **Estructura de carpetas** — Completa
- **Documentación de administración (`900-meta/`)** — Completa
- **Plantillas (`999-plantillas/`)** — 12 tipos, completas
- **Notas semilla** — Un ciclo rojo↔azul completo + un dominio web completo a nivel MOC
- **Contenido rojo — web** — Treinta y cuatro dominios cerrados (lista completa en la bitácora, agrupados por familia en [[Inicio]]). Las 4 hermanas de inyección de consulta completas (SQLi, NoSQL, LDAP, XPath); 3 de discrepancia de parseo (smuggling, cache, HPP)
- **Contenido rojo — AD** — Cadena completa (sin credencial → bosque): 11 técnicas ATT&CK, 19 tradecraft. SID History en sus dos formas (escalada y persistencia). Diez MOCs: hub + nueve fases 1:1 con las matrices
- **Contenido rojo — post-explotación** — Transferencia de archivos: 2 técnicas ATT&CK (T1105, T1048), 3 tradecraft (ingress + exfil abierta/encubierta), 2 matrices, su MOC. Cara azul propia (LOLBin) + DNS exfil cerrando ciclo. Vecinos sin abrir: pivoting/túneles, C2
- **Contenido azul — web** — 16 detecciones sobre 12 artefactos, todas en `estado: idea`
- **Contenido azul — fundamentos** — 8 zettels + [[MOC - Fundamentos de detección]]
- **Teoría (`050-teoria/`)** — 10 notas y 2 mapas: [[MOC - Red]] (ARP, ICMP, TCP ×2), [[MOC - HTTP]] (3 piezas de 14), SMB (dialectos/firma, sesión nula/IPC$) y DNS (resolución recursiva). Sistemas sin abrir: TLS, IPv6/NDP, Kerberos, LDAP, el DOM
- **Superficies (`450-superficies/`)** — 2: Active Directory y SMB. El resto de las tecnologías objetivo, sin abrir
- **Contenido rojo — reconocimiento** — Dominio abierto: 2 técnicas ATT&CK, 5 tradecraft, 2 matrices, las entidades [[nmap]] · [[masscan]] · [[rustscan]], y su cara azul. Sin cubrir: reconocimiento pasivo
- **Contenido azul — Windows** — 16 artefactos, 13 detecciones de AD. Ciclo rojo↔azul cerrado. `huecos` en **cero**
- **Cheatsheets** — 126 matrices: 83 web, 10 AD (incluye [[SMB - matriz de referencia]]), 4 azules, 25 de red (nmap, rustscan, masscan, sondeos, [[DNS - matriz de referencia]], [[SMTP - matriz de referencia]], [[IMAP y POP3 - matriz de referencia]], [[SNMP - matriz de referencia]], [[MySQL - matriz de referencia]], [[MSSQL - matriz de referencia]], [[Oracle TNS - matriz de referencia]], [[IPMI - matriz de referencia]], [[SSH - matriz de referencia]], [[rsync - matriz de referencia]], [[R-services - matriz de referencia]], [[RDP - matriz de referencia]], [[WinRM - matriz de referencia]], [[WMI - matriz de referencia]], [[xfreerdp - matriz de referencia]], [[Enumeración pasiva de subdominios - matriz de referencia]], [[Footprinting pasivo - matriz de referencia]], [[Fuzzing de subdominios y vhosts - matriz de referencia]], [[Fingerprinting - matriz de referencia]], [[Crawling web - matriz de referencia]], [[Rutas web sensibles - matriz de referencia]]), 4 de post-explotación (transferencia, exfiltración, [[FTP - matriz de referencia]], [[NFS - matriz de referencia]]), más [[XML de escaneo a HTML]], que no es matriz. Indexadas desde el MOC de su dominio
- **Contenido rojo — total** — 151 tradecraft, 61 técnicas, 32 detecciones, 50 MOCs, 4 entidades
- **Cliente** — **nvim/LazyVim**, configurado y verificado. Obsidian y sus plugins descartados
- **Consultas cruzadas** — `900-meta/consultas.py`, ocho comandos (`indice` incluido). `higiene` valida además alias duplicados, MOC sin indexar y `forma:` de las detecciones
- **Vault de engagements** — Sin crear

## Bitácora

### 2026-08-05 — Fundación

Creada la estructura completa con 14 carpetas y el modelo de dos bisagras.

**Decisiones tomadas:**

- **Vault único, no dos.** La fusión se justifica solo por las cuatro consultas cruzadas de [[Consultas del vault]]. Si esas no se usan, el vault fusionado no aporta nada sobre dos vaults separados.
- **`telemetria:` unificado** en tradecraft y detecciones, en vez de `huella:`/`fuentes-log:`. Simplifica toda consulta futura.
- **`450-superficies/` separada de `400-entidades/`.** La estructura fusionada original las unía; se separan porque la superficie es la puerta de entrada de la cadena roja y la entidad es una hoja del grafo. Mezclarlas rompe la consulta "qué técnicas aplican a esta tecnología".
- **`750-hallazgos/` conservada** aunque no estaba en la estructura fusionada. La biblioteca de findings tiene retorno propio e independiente del resto.
- **`visibilidad:` desde la primera nota.** Barato ahora, carísimo con 400 notas.
- **`800-engagements/` NO existe acá.** Vault aparte, cifrado.

**Notas semilla escritas** — demuestran el patrón, no son contenido definitivo:

- Ciclo rojo↔azul completo: [[LSASS - volcado vía comsvcs.dll MiniDump]] → [[Sysmon EID 10 - ProcessAccess]] ← [[Acceso a LSASS desde proceso no firmado]], con [[T1003.001 - LSASS Memory]] como bisagra taxonómica.
- Dominio web: [[MOC - SQL injection]] con árbol de decisión, [[SQLi - canal temporal ciego]] con las cuatro secciones fijas, [[Dialectos SQL - matriz de referencia]] como referencia pura, [[La latencia como canal de datos]] como zettel conceptual.
- [[Inyección SQL en parámetro de búsqueda]] como modelo de hallazgo reutilizable.

### 2026-08-05 — El cliente es nvim

Decidido: el vault se consume desde **nvim**, no desde Obsidian. Sin plugins.

Consecuencia: Dataview queda fuera y con él las cinco consultas cruzadas, que son la única justificación de tener rojo y azul en el mismo vault. Se reemplazan por `900-meta/consultas.py` sobre el frontmatter — ver [[Consultas del vault]] § Implementación CLI. **Mientras ese script no exista, el vault fusionado no rinde más que dos vaults separados.** Es el pendiente de mayor prioridad, por encima de cualquier contenido.

Lo que **no** cambia: el vault sigue **fusionado**. nvim mata a Dataview, no a la fusión. `consultas.py` da las mismas respuestas sin depender de un plugin, y encima es versionable y ejecutable en CI. Separar rojo y azul por no tener Dataview sería tirar la bisagra de telemetría por un problema de herramienta.

Efecto lateral favorable: refuerza la elección de NewHack sobre `Hack` para el día a día. Los hubs de `Hack` dependen de bloques ```` ```tabs ```` y de embeds `![[nota#^anchor]]`, que en un buffer de nvim son texto plano y links que no expanden. NewHack es YAML + markdown y se lee igual en cualquier lado.

### 2026-08-05 — Idioma de las nomenclaturas

Fijada la **regla del corpus externo** en [[Convenciones de nombres]]: el idioma no se elige por gusto sino por quién escribió el término. Si aparece literal en una fuente que vas a volver a leer, inglés; si es tuyo, español. Los aliases son la costura entre ambos.

Renombres aplicados, con el nombre en español convertido en alias:

| Antes | Ahora |
|---|---|
| `CWE-89 - Inyección SQL` | [[CWE-89 - SQL Injection]] |
| `T1003.001 - Volcado de memoria de LSASS` | [[T1003.001 - LSASS Memory]] |
| `Registro de consultas lentas de MySQL` | [[MySQL - slow query log]] |

`SQLi - canal temporal ciego` **no** se renombró: "canal de extracción" es descomposición propia por ejes, no terminología de PortSwigger.

### 2026-08-06 — Fuera `visibilidad:` y `creado:`

Se quitaron los dos campos de todas las notas, plantillas, el esquema y el `consultas.py`.

- **`creado:`** — redundante: git guarda la fecha de creación con más precisión y sin mantenerla a mano. Ninguna consulta lo usaba.
- **`visibilidad:`** — existía para un export filtrado a alumnos que se descartó. El repo es privado y uniforme, así que el campo no hacía nada. Cae la regla 5 del `CLAUDE.md`. Revierte la decisión de la fundación ("visibilidad desde la primera nota"); el argumento "barato ahora, caro después" no se sostiene si el export nunca sucede.

### 2026-08-06 — Dominio XSS

Taxonomía fijada por brainstorming antes de escribir (regla del vault). Cinco ejes ortogonales, paralelos a SQLi:

| Eje | Valores |
|---|---|
| Tipo / entrega | reflejado · almacenado · DOM-based |
| Contexto de salida | HTML body · atributo · `<script>` · URL · CSS ← el eje clave |
| Sink (solo DOM) | innerHTML · document.write · eval · location · setAttribute |
| Obstáculo | filtro chars/tags · WAF · CSP |
| Impacto | robo de sesión · keylogger · CSRF-vía-XSS · account takeover · worm |

Decisión: el sink de DOM va en **matriz propia** (no sub-sección), siguiendo el principio del usuario "ante la duda, más notas atómicas". CSP es obstáculo pero por su peso en XSS moderno tiene nota de criterio + matriz de bypass propias.

Escrito: [[CWE-79 - Cross-site Scripting]], [[MOC - Cross-site scripting]] (dos árboles + índice de cheatsheets), tres tipos como tradecraft, [[XSS - CSP]], y seis matrices (contextos, sources/sinks, evasión, bypass CSP, impacto). Pendiente: mXSS, dangling markup, telemetría de violación de CSP.

### 2026-08-06 — Dominios File inclusion + File upload

El usuario pidió "file upload / inclusion". Se **separó en dos dominios** (CWE y ejes distintos, no comparten taxonomía) que se **encadenan** (LFI + upload = RCE):

- **File inclusion** (CWE-98 / CWE-22). Ejes: tipo (path traversal · LFI · RFI) × wrapper PHP × vía a RCE × obstáculo. Distinción clave: traversal **lee**, inclusion **ejecuta**.
- **File upload** (CWE-434). Ejes: validación evadida (extensión/MIME/magic bytes/contenido) × ejecución × payload × impacto.

Escrito (inclusion): [[CWE-98 - File Inclusion]], [[MOC - File inclusion]] (dos árboles + índice), tradecraft [[Path traversal]] · [[LFI - inclusión local]] · [[LFI - de lectura a RCE]] · [[RFI - inclusión remota]], y tres matrices (path traversal, wrappers, LFI a RCE).

Escrito (upload): [[CWE-434 - Unrestricted File Upload]], [[MOC - File upload]] (dos árboles + índice), tradecraft [[File upload - bypass de validación]] · [[Webshell]] · [[File upload + LFI]], y dos matrices (bypass de validación, webshells). El **combo** [[File upload + LFI]] es el nodo que une los dos dominios: cada MOC referencia al otro. Pendiente en upload: SVG-XSS y XXE vía archivo.

### 2026-08-06 — Dominio Command injection

Taxonomía fijada antes de escribir. Cinco ejes, paralelos a SQLi donde el paralelo es real:

| Eje | Valores |
|---|---|
| Canal de extracción | directo · ciego · temporal · fuera de banda |
| Ruptura del contexto | separador · sustitución · newline · escape de comillas · sin ruptura |
| Shell | `sh`/`bash` · `cmd` · PowerShell · sin shell |
| Obstáculo | espacios · barras · palabras clave · lista blanca · WAF |
| Impacto | lectura · shell interactiva · webshell · pivote |

**Decisión: dos CWE en un MOC.** [[CWE-78 - OS Command Injection]] y [[CWE-88 - Argument Injection]] comparten [[MOC - Command injection]] porque la misma pregunta las separa —¿hay shell?— y esa pregunta es el nodo raíz del árbol de decisión. Separarlas en dos MOC obligaría a duplicar ese nodo en ambos y a que cada uno terminara mandando al otro. Es el mismo criterio que unió upload e inclusion por [[File upload + LFI]], pero más fuerte: acá no es un combo, es una bifurcación.

**Divergencias deliberadas respecto de SQLi**, no descuidos:

- **No hay eje de canal `UNION`/error.** El shell no devuelve datos estructurados: o hay `stdout` o no hay nada. El canal directo absorbe ambos.
- **`2>&1` es un nodo del árbol de canales, no un truco de la matriz.** Mueve casos enteros de ciego a directo sin cambiar nada más, y es lo más barato del árbol.
- **El canal temporal puede dar falso negativo.** Con ejecución asíncrona no hay retardo aunque haya ejecución; fuera de banda es el único canal que cubre ese caso. En SQLi el problema no se plantea.
- **La ruptura del contexto no genera notas de tradecraft**, igual que el contexto de inyección en SQLi: va entera a matriz. La única excepción es el valor "sin ruptura", que **es** [[Argument injection - abuso de flags]].

**Telemetría: primer artefacto web granular.** [[Proceso hijo del servidor web]]. Hasta ahora todo el lado web colgaba de [[Log de acceso del servidor web]], que no ve el cuerpo de la petición ni lo que el servidor ejecuta — o sea, no veía este dominio en absoluto. Es el primer paso para deshacer el problema de fondo: veinte variantes de tradecraft apuntando a un único artefacto genérico no son una bisagra, son una etiqueta.

**Hueco declarado:** [[Argument injection - abuso de flags]] es la única variante del vault cuya huella en el árbol de procesos es **indistinguible de la operación normal**. Está anotada como tal en el MOC y en la nota de telemetría; detectarla exige línea base por aplicación, no una regla portable.

### 2026-08-06 — Dominio SSRF

Cinco ejes: retorno × destino × esquema × bypass del filtro × impacto.

**Decisión: la superficie no es eje, es matriz.** Dónde nace el SSRF —parámetro, cabecera, webhook, renderizador de PDF, descubrimiento de OAuth— se evaluó como sexto eje y se rechazó: es catálogo de reconocimiento, no criterio de decisión. Subirlo a eje habría multiplicado notas por combinación, que es lo que prohíbe la regla 2. Vive entero en [[SSRF superficies - matriz de referencia]].

**Decisión: el árbol de destino va antes que el de canal.** Es el único dominio del vault donde se invierte el orden, y el motivo es de rentabilidad, no de taxonomía: [[SSRF - metadatos de instancia cloud]] cuesta una petición y termina el trabajo, mientras que [[SSRF - escaneo de la red interna]] cuesta cientos y devuelve topología. Barrer antes de probar `169.254.169.254` es el error caro del dominio, y el MOC lo dice explícito.

**Decisión: la nube no se separa.** Se evaluó sacar los metadatos de instancia a un dominio propio —los tres proveedores tienen endpoints, defensas y cadenas de escalada distintas— y se descartó: partiría el impacto más jugoso fuera del MOC que lo produce. Las diferencias por proveedor son sintaxis, y la sintaxis va a matriz. La escalada **posterior** con las credenciales sí es otro dominio, y queda anotada como hueco.

**Ciego no implica bajo impacto**, al revés que en SQLi y command injection. Con `gopher`, un SSRF sin retorno llega a RCE: escribir en Redis no necesita ver la respuesta. Está marcado en los dos árboles porque contradice la intuición que dejan los dominios anteriores.

**Telemetría:** [[Conexión saliente del servidor de aplicación]], segundo artefacto web granular. Cubre el punto que [[Consulta DNS saliente]] no ve — el SSRF a destino interno no genera consulta DNS ni cruza el perímetro, así que la telemetría de borde es ciega justo para el caso más grave.

**Deuda declarada:** el MOC enlaza `CWE-611 - XML External Entity`, que todavía no existe. Es enlace roto a propósito, igual que `T1558.003 - Kerberoasting` en el MOC de AD: marca el hueco en el grafo en vez de esconderlo.

### 2026-08-06 — Dominio XXE

Cuatro ejes: canal × mecanismo × obstáculo × impacto. El formato de entrada va a matriz, mismo criterio que la superficie en SSRF.

**El mecanismo sí es eje, el formato no.** Entidad general, entidad de parámetro y XInclude no son sintaxis distinta de lo mismo: cambian qué se puede hacer y bajo qué condiciones. XInclude en particular funciona sin `DOCTYPE`, que es justo lo que queda cuando la app inserta la entrada en un XML propio, y por eso tiene nota de criterio propia. El formato de entrada —SOAP, SVG, OOXML, SAML— es catálogo de reconocimiento y va entero a matriz.

**Deuda taxonómica saldada.** [[File upload - XXE por archivo]] pasó de `CWE-434` a [[CWE-611 - XML External Entity]]. Era el caso que hizo explícita la regla: **la `clase:` es la vulnerabilidad, no el vector de entrada**. La subida es cómo llega el XML; la vulnerabilidad es que el parser resuelve entidades. El MOC de upload lo sigue indexando —la navegación no depende de la taxonomía— y ahora ambos MOC se referencian.

Queda la otra mitad de esa deuda: [[LFI - phar deserialization]] sigue colgando de `CWE-98` y le corresponde `CWE-502`, que necesita el dominio de deserialización.

**Telemetría:** [[Log de errores del servidor web]], tercer artefacto web granular. Es el par complementario del log de acceso —uno registra qué se pidió, el otro qué se rompió— y es donde vive todo el reconocimiento fallido, que es la mayor parte de un ataque.

**Hueco de fuente, no de contenido.** Un XXE de lectura local con `file://` **no emite nada**: sin conexión de red, sin proceso hijo, sin error. Ninguna fuente por defecto lo ve. Es el primer caso del vault donde el hueco defensivo no se cierra escribiendo una detección, porque no hay artefacto que consumir — haría falta inspección del cuerpo de la petición o instrumentación del parser. Anotado como tal en el MOC.

### 2026-08-06 — Dominio Broken access control

Tres CWE en un MOC: [[CWE-639 - Authorization Bypass Through User-Controlled Key]] (IDOR), [[CWE-862 - Missing Authorization]] (vertical y `forced browsing`) y [[CWE-915 - Improperly Controlled Modification of Dynamically-Determined Object Attributes]] (mass assignment). Comparten lo único que importa a efectos operativos: **el mismo método de prueba**. La matriz actor × objeto × operación las encuentra a las tres, y separarlas obligaría a repetir ese método en tres mapas.

**El dominio no tiene payloads, y eso cambia la forma del MOC.** Es la primera divergencia estructural real desde que se fijó el patrón con SQLi. En los seis dominios anteriores la matriz principal es de sintaxis; acá es de **método**, porque no hay nada que romper: la petición es válida, la sesión legítima y la respuesta `200`. Lo único fuera de lugar es quién la manda. Consecuencia: [[Control de acceso - matriz de pruebas]] es la nota central del dominio y va antes que cualquier técnica en el orden de aprendizaje, al revés que en todos los demás.

**Los identificadores no predecibles no son mitigación**, y está escrito explícito en el MOC y en la CWE. Es la confusión más común del dominio: si el hallazgo se cierra cambiando un entero por un UUID, no se cerró — el control sigue ausente y el identificador se filtra igual.

**Telemetría:** [[Log de auditoría de la aplicación]], cuarto artefacto web y el primero que **no se activa: se construye**. Ninguna configuración lo enciende. Y hay un segundo problema encima: la mayoría de las implementaciones registran actor y acción pero no el **dueño del objeto** ni los **campos modificados**, que son justo los dos campos de los que depende toda la cara azul del dominio. Sin ellos queda un historial, no una detección.

**Hueco de tipo nuevo, otra vez.** [[Control de acceso - salto de contexto]] no se detecta con una regla sobre un evento sino verificando un invariante sobre una **secuencia** de eventos. El vault no modela ese tipo de detección: el esquema de `deteccion` asume una regla sobre un artefacto. Queda anotado; si aparece un segundo caso, habrá que revisar el esquema.

### 2026-08-08 — Dominio Autenticación

Se separó de **Gestión de sesión** en dos dominios encadenados, mismo precedente que file inclusion / file upload. Los ejes no se solapan: uno va de credenciales, el otro de tokens, y juntos serían un MOC de veinte notas con dos juegos de ejes que no se cruzan. Autenticación termina en el momento en que se emite la sesión; ahí empieza el otro.

**Organizado por fase del ciclo de vida, no por técnica.** Las fases se encadenan —lo que da una es el insumo de la siguiente— y saltearse la primera multiplica el costo de todas. Por eso el árbol raíz es una secuencia numerada y no una bifurcación, cosa que ningún otro MOC del vault hace.

Cuatro CWE, cada una con tradecraft propio: [[CWE-204 - Observable Response Discrepancy]], [[CWE-307 - Improper Restriction of Excessive Authentication Attempts]], [[CWE-287 - Improper Authentication]], [[CWE-640 - Weak Password Recovery Mechanism for Forgotten Password]].

**Spraying y stuffing son valores distintos del eje vector, no sinónimos.** La elección entre ellos depende de un solo dato —si hay corpus de credenciales filtradas— y las huellas son opuestas: spraying genera cientos de fallos, stuffing acierta a la primera y no genera ninguno. Esa oposición es lo que justifica dos notas en vez de una.

**Telemetría:** [[Log de autenticación de la aplicación]], quinto artefacto web. A diferencia de [[Log de auditoría de la aplicación]], este casi siempre existe; el problema es que nadie lo agrega.

**Tercer caso de detección sobre agregados.** Acá la señal no está nunca en el evento: un fallo de acceso no es nada, y la proporción de fallos contra cuentas inexistentes lo es todo. Sumado a [[Control de acceso - salto de contexto]] —que necesita invariantes sobre secuencias— ya son suficientes casos para decidir si el esquema de `deteccion` necesita distinguir reglas puntuales de funciones sobre ventana. Pendiente explícito, ver abajo.

Y un detalle que no encaja en ninguna tabla: en [[Autenticación - abuso de recuperación de contraseña]] el mejor detector **no es un artefacto de telemetría**, es una persona avisando que recibió un correo que no pidió. Es el único caso así en el vault.

### 2026-08-08 — Dominio Gestión de sesión

Cierra el par con [[MOC - Autenticación]]. Cinco CWE: [[CWE-384 - Session Fixation]], [[CWE-330 - Use of Insufficiently Random Values]], [[CWE-613 - Insufficient Session Expiration]], [[CWE-522 - Insufficiently Protected Credentials]], [[CWE-347 - Improper Verification of Cryptographic Signature]].

**El árbol se ordena por independencia de la víctima**, no por impacto ni por coste. Es el criterio que decide la viabilidad real: falsificar un JWT y predecir un token no necesitan a nadie —y el primero da cualquier cuenta, incluidas las administrativas—; robar necesita otra vulnerabilidad; fijar necesita que la víctima se autentique después, lo que implica ingeniería social y una ventana de tiempo. Ordenarlo por impacto habría puesto el robo primero, que es justo el que menos se sostiene solo.

**Segundo árbol, y no da acceso: da permanencia.** La rama de expiración se prueba siempre aunque el acceso venga de otro lado, porque responde una pregunta distinta — si el compromiso sobrevive a la reacción de la víctima. El caso del cambio de contraseña que no invalida sesiones es el que hay que destacar en un informe: anula la acción defensiva más elemental **en silencio**.

**Sin telemetría nueva, y eso es una señal buena.** Es el primer dominio que se cierra reutilizando artefactos existentes: todo cuelga de [[Log de autenticación de la aplicación]]. La contracara es que lo vuelve el punto único de fallo defensivo más claro del vault — vale correr `consultas.py spof` cuando existan las detecciones.

**Cuarto caso de detección que no es una regla sobre un evento.** [[Sesión - expiración insuficiente]] necesita verificar un invariante: ninguna sesión activa después del evento que la termina. Con cuatro casos en cinco dominios, revisar el esquema de `deteccion` deja de ser opcional y pasa a bloquear la primera detección web.

Y una asimetría que conviene recordar: en [[Sesión - token predecible]] la recolección es ruidosa y el uso es **invisible** — un token predicho es indistinguible de uno legítimo. Si la detección no está sobre la fase de pedir muchas sesiones, no está en ningún lado.

### 2026-08-08 — La cara azul de web, y el campo que la desbloqueó

`consultas.py huecos` daba **cero detecciones contra treinta emisores** al abrir la sesión. Ahora da `sin huecos`. Es el pendiente que estuvo arriba de todo desde la fundación, porque era el único que ponía en duda la fusión del vault.

**Primero hubo que arreglar el esquema.** Cuatro dominios seguidos —control de acceso, autenticación, sesión, y el agregado de todo el lado web— pidieron detecciones que no son una regla sobre un evento suelto, que era lo único que `deteccion` contemplaba. Se agregó `forma:` con cuatro valores y `ventana:` para los dos que la necesitan:

| Valor | Qué evalúa |
|---|---|
| `evento` | un registro en aislamiento |
| `correlacion` | dos o más registros que hay que unir |
| `agregado` | una función sobre una ventana: tasa, cardinalidad, proporción |
| `invariante` | una condición que nunca debería violarse sobre una secuencia |

No es taxonomía: cambia el lenguaje (Sigma alcanza para `evento`, no para `correlacion` ni `invariante`), cambia el coste (una ventana necesita estado) y cambia cómo se valida — **un disparo único valida una regla de `evento` y no dice nada de una de `agregado`**, que necesita volumen y línea base. `higiene` ahora lo verifica.

**Once detecciones nuevas**, cubriendo los siete artefactos web y las cuatro formas.

Lo que se aprendió escribiéndolas, y vale más que las reglas:

**Las detecciones que valen son de efecto, no de firma.** [[Intérprete de comandos como hijo del servidor web]] y [[Petición al servicio de metadatos de instancia]] son de altísima fidelidad porque anclan en una relación que no tiene explicación legítima. [[Payload de inyección en parámetros de la URL]] es la única de firma del vault, tiene `fidelidad: baja` declarada, y su propia nota dice que **no se despliega para alertar sino para cazar hacia atrás** — cualquier evasión de las matrices la anula, y mandar el payload por POST la evade sin saber nada.

**Tres reglas dependen de un campo que casi nunca está instrumentado.** [[Acceso a un objeto de otro usuario]] necesita el dueño del objeto; [[Cambio de privilegio fuera del flujo administrativo]] necesita los campos modificados; [[Fallos de acceso contra cuentas inexistentes]] necesita el motivo del fallo. Sin ellos las reglas no son difíciles: **son imposibles de escribir**. Las tres notas lo dicen en una sección propia, porque la recomendación defensiva de mayor retorno no es la regla sino instrumentar el campo.

**Dos técnicas rojas quedan sin detección posible y está declarado.** [[Argument injection - abuso de flags]] no produce ninguna anomalía en el árbol de procesos, y un XXE de lectura local con `file://` no emite absolutamente nada. No son huecos de contenido: son límites de las fuentes disponibles.

Todas quedan en `estado: idea` y sin `validada:`. Ninguna se probó en laboratorio, y eso es lo que ese campo significa.

### 2026-08-08 — Los tres artefactos que faltaban, y el hueco que `huecos` no veía

**Al ir a escribir la telemetría pendiente apareció un problema peor.** Tres notas de XSS —[[XSS - DOM-based]], [[XSS - mutation XSS]], [[XSS - CSP]]— tenían `telemetria: []` **vacío**. Es la regla 3 del `CLAUDE.md` incumplida, y `huecos` no lo veía por construcción: esa consulta recorre artefactos y pregunta quién los consume, así que una nota que no declara **ningún** artefacto es invisible para ella.

`higiene` ahora falla si un tradecraft no declara telemetría. El check que faltaba no era una mejora: era el que verifica la bisagra.

El vacío era honesto, además, y ahí está lo interesante: **XSS DOM-based no toca el servidor**. La carga viaja en el fragmento de la URL o se construye en el navegador, así que ninguna fuente del lado del servidor la ve. No había artefacto que declarar hasta ahora.

**Tres artefactos nuevos:**

- [[Informe de violación de CSP]] — el único del vault que **no lo emite un sistema propio** sino el navegador de la víctima. Es la única fuente que ve el lado del cliente, y por lo tanto la única que ve DOM-based y mXSS. Sus límites vienen de ahí: la emite un cliente no confiable, y el ruido de las extensiones del navegador puede sepultarla.
- [[Escritura de archivo en la raíz web]] — el de mejor relación coste/valor del vault. Barato de encender y difícil de evadir, porque es el **efecto compartido** de seis técnicas que no comparten ni payload ni vector: webshell, upload, LFI a RCE, `INTO OUTFILE` de SQLi, gopher a Redis, y el canal ciego de command injection.
- [[Registro del WAF]] — cubre el punto ciego estructural del lado web: [[Log de acceso del servidor web]] **no registra el cuerpo**, así que todo payload por POST era invisible. Es la única fuente que lo tapa sin instrumentar la aplicación. Vale como contexto, no como detección primaria: hereda todos los límites de las firmas.

**Cuatro detecciones más**, hasta 16. Dos hallazgos de escribirlas:

[[Archivo ejecutable nuevo en la raíz web]] cubre **seis técnicas con una sola regla** porque todas convergen en el mismo efecto. Es el mejor argumento del vault a favor de detectar efecto en vez de firma, y quedó escrito ahí.

[[Puntaje de anomalía alto sin bloqueo]] apunta a algo que se lee mal todo el tiempo: un WAF en modo detección produce **los mismos registros** que uno que bloquea. Sin distinguir el campo de acción, se leen como ataques frustrados cosas que llegaron enteras a la aplicación.

### 2026-08-08 — Dominio Deserialización

Cierra [[CWE-502 - Deserialization of Untrusted Data]], que había quedado como paraguas sin MOC al saldar la deuda del `phar`.

**El formato va a matriz, no a eje.** Decidido por precedente y sin brainstorming: es el mismo criterio que el motor en [[MOC - SQL injection]] y la shell en [[MOC - Command injection]]. PHP, Java, `pickle`, Ruby y .NET cambian el formato, las cadenas y la herramienta — no cambian ninguna decisión. Lo que decide es si hay gadget, si hay firma, y si alcanza con manipular sin ejecutar.

**El árbol está ordenado contra la fama del dominio.** "Deserialización" evoca `ysoserial` y RCE, y esa asociación hace descartar casos explotables. La rama que más veces resuelve —[[Deserialización - manipulación de objeto]]— no necesita ninguna cadena: un objeto de sesión con un campo de rol adentro es escalada completa. Por eso [[Deserialización - cadena de gadgets]] va **última** en el orden de aprendizaje, al revés de como suele enseñarse.

**Tres formatos ejecutan por diseño** —`pickle`, YAML con cargador inseguro, `node-serialize`— y no necesitan que ninguna biblioteca sea vulnerable. Buscar cadenas ahí es perder el tiempo, y está marcado en el árbol.

**Segundo dominio que se cierra sin escribir una sola detección.** [[Intérprete de comandos como hijo del servidor web]] lo detecta sin saber que hubo deserialización de por medio, y [[Cambio de privilegio fuera del flujo administrativo]] cubre la manipulación. Es la mejor evidencia acumulada de que detectar **efecto** en vez de firma paga: las reglas cubren técnicas que no existían cuando se escribieron.

Y una inversión incómoda para el defensor, anotada en el MOC: **lo fallido es más visible que lo exitoso**. Una cadena que no funciona lanza excepción; la que funciona, no. La ráfaga de excepciones de deserialización precede al intento que sale bien, y es la ventana de detección real.

### 2026-08-08 — Andamiaje azul: fundamentos y Windows

Cambio de propósito respecto de todo lo anterior. Hasta acá cada nota azul nació como contracara de una técnica roja concreta. Estas nacieron **primero**, para que haya dónde colgar lo que se aprenda en un curso.

**El diagnóstico que lo motivó:** el vault tenía once dominios web y dieciséis detecciones, y `100-notas/` tenía **una sola nota, de rojo**. No había ningún lugar para un concepto. `550-telemetria/` tenía doce artefactos y once eran web.

**Ocho zettels de fundamentos.** Ninguno es resumen de material externo: cada uno está destilado de algo con lo que este vault se chocó al construirse. `forma:` existe porque cuatro dominios seguidos lo pidieron; [[Un log sin identidad es un historial, no una detección]] existe porque tres reglas resultaron imposibles de escribir por falta de un campo; [[Ausencia de alertas no es ausencia de ataque]] existe porque dos técnicas rojas quedaron declaradas como no detectables.

**Catorce artefactos de Windows.** Sysmon (1, 3, 7, 8, 10, 11, 13, 22), Security (4624, 4625, 4688, 4768, 4769, 4662, 5145) y PowerShell 4104.

**Están declarados como andamiaje, y el MOC lo dice en un callout.** El campo *Quién lo emite* está en pendiente en casi todas, porque el lado rojo de Windows sigue siendo una sola nota. La instrucción explícita es **no rellenarlo de memoria**: una nota de telemetría que declara emisores que nadie observó es la misma clase de mentira que `probado:` existe para evitar.

**Dos MOC nuevos que no son de una tecnología ni de una clase de vulnerabilidad**, que es una forma que el vault no tenía: [[MOC - Fundamentos de detección]] ordena los conceptos como secuencia de lectura y da dos árboles —por dónde empezar a detectar algo, y qué revisar cuando una regla no sirve—; [[MOC - Telemetría de Windows]] ordena las fuentes por relación valor/coste y responde "quiero ver X, qué fuente".

Un detalle que quedó anotado en el segundo y vale la pena: **el único ciclo rojo↔azul cerrado del vault sigue siendo el de LSASS**. Es el único lugar donde se puede seguir una técnica, ver qué artefacto emite y leer la detección que lo consume. Ese recorrido es el modelo del vault funcionando, y hay exactamente uno.

### 2026-08-08 — El lado rojo de Active Directory

Corrección de rumbo pedida por el usuario: **no le toca a él completar campos**. El error fue tratar "qué técnica emite qué artefacto" como si fuera `probado:` —una observación personal que no se puede inventar— cuando en realidad es conocimiento documentado, o sea la nota que me toca escribir a mí. Lo que faltaba no eran campos para que él llene: era el **lado rojo de Windows** entero.

Ocho técnicas ATT&CK y ocho tradecraft, organizados por **lo que tenés** —nada, una credencial, admin local, admin de dominio— y no por técnica, porque en AD cada nivel de acceso abre unas ramas y cierra otras.

Con esto, [[Sysmon EID 10 - ProcessAccess]] deja de sostener una sola técnica: ahora los catorce artefactos de Windows que antes eran andamiaje tienen emisores reales declarados, escritos y no supuestos. El campo *Quién lo emite* se llenó solo al escribir el rojo, que es como tenía que ser.

Tres lecciones del dominio quedaron en el MOC, y son las que más enseñan de detección:

**Ataque fuera de línea → se detecta la petición, no el ataque.** Roasting rompe el material sin conexión; la única ventana es pedir los tickets.

**Uso invisible → se detecta el paso anterior.** Pasar el ticket es Kerberos legítimo; lo que se ve es robarlo de memoria, que es el mismo acceso a LSASS que ya tiene detección. Es el mismo principio que en [[Sesión - token predecible]] del lado web.

**Fidelidad altísima puede no dejar rastro si la fuente está mal configurada.** [[DCSync]] no emite nada si la auditoría no está sobre el objeto raíz del dominio — el segundo paso que nadie hace. Es el caso más claro de [[Ausencia de alertas no es ausencia de ataque]] en todo el vault.

**`huecos` ahora marca los artefactos de Windows**, y está bien: el rojo de AD existe y las detecciones azules no. Es el mismo estado que tenía el web antes de escribir su cara azul, y el trabajo que HTB va a alimentar directamente.

### 2026-08-08 — La cara azul de Active Directory

Cerrada igual que la de web: escribir las detecciones que consumen los artefactos que el rojo de AD dejó emitiendo. `huecos` volvió a dar cero, ahora con AD dentro de la cuenta.

Seis detecciones. Lo que enseñan sobre por qué las fuentes de Kerberos importan tanto:

**Dos de alta fidelidad y forma `evento`**, porque su condición casi no ocurre legítimamente: [[Solicitud de TGT sin preautenticación]] (AS-REP roasting) y [[Replicación de directorio desde un origen no autorizado]] (DCSync). No se evaden bajando el volumen — no dependen del volumen.

**La de DCSync tiene el requisito previo más severo del vault.** Depende de que la auditoría esté configurada **sobre el objeto raíz del dominio**, no solo habilitada. Sin ese segundo paso, la técnica de mayor fidelidad del dominio no emite nada. La nota lo pone en un callout: verificar que el evento se genera es el primer paso, no escribir la lógica.

**La de golden ticket llega tarde por diseño**, y quedó escrito. Cuando el ticket forjado se usa, el compromiso que consiguió la clave ya ocurrió. La regla detecta el uso —un ticket de servicio sin ticket inicial previo, forma `invariante`— pero la prevención está aguas arriba, en el robo de la clave.

Dos artefactos secundarios del volcado de LSASS —creación de proceso y del archivo de volcado— se cerraron **sin regla nueva**: se agregaron como telemetría corroborante a la detección de acceso a LSASS que ya existía, que es lo que son. Inventar dos reglas débiles habría sido peor que declarar la corroboración.

Queda una técnica de AD sin detección **a propósito**: [[Enumeración LDAP del directorio]]. Es el punto ciego del dominio —tráfico legítimo indistinguible— y está declarado como hueco en el MOC, no escondido. Mismo criterio que argument injection y el XXE local del lado web: nombrar lo que no se detecta es parte del trabajo.

### 2026-08-10 — El campo que mentía, y los cheatsheets que faltaban

Sesión de revisión, no de contenido nuevo. Salieron tres cosas y las tres eran de honestidad del vault, no de cobertura.

**`probado:` mentía en 63 de 67 notas.** Cuarenta y dos decían `2026-08-06` y veintiuna `2026-08-08`: exactamente los días en que se escribieron. Ninguna técnica del vault se corrió nunca en un laboratorio. El campo existe para que el conocimiento caduco se vea, y relleno con la fecha de escritura hacía lo contrario — `revalidacion` daba "sin backlog" y en febrero de 2027 iba a escupir 63 falsos de golpe.

Las 67 pasaron a `probado: nunca`, que es el valor honesto y ahora el que trae la plantilla. Tres consecuencias en la herramienta:

- `higiene` rechaza un `probado:`/`validada:` que no sea `nunca` ni fecha ISO pasada. Sin ese control, una fecha mal escrita caía en el mismo hueco que "nunca probado" y no se distinguía de una nota recién nacida.
- `revalidacion` **resume** las nunca probadas en una línea y las lista con `--nunca`. A 67 filas la consulta dejaba de leerse, y el backlog que exige trabajo es el de las que sí tienen fecha y venció.
- Mientras `probado:` sea `nunca`, `contexto:` es el entorno **contra el que hay que probarla** — plan de laboratorio, no registro. Queda escrito en el esquema.

**Doce checkboxes de "Huecos conocidos" estaban vencidos.** Seis MOCs web decían "Cara azul sin escribir" dos días después de escribirla; [[MOC - Active Directory]] decía que no había ninguna detección de AD cuando hay seis; [[MOC - Telemetría de Windows]] daba el lado rojo por inexistente. Es el mismo desfase que ya había tenido esta bitácora, ahora en la capa de navegación, que es peor: el MOC es lo primero que se lee. Barridos y reemplazados por lo que de verdad falta, que en casi todos los casos es **validación en laboratorio**, no contenido.

**Los cheatsheets estaban repartidos mal.** Cuarenta y una matrices y **cuarenta eran de web**: cero de AD, cero del lado azul. El usuario aclaró que el producto que usa es la matriz, así que el desbalance no era cosmético — era la mitad de lo que usa, faltando.

Nueve matrices nuevas. Cinco de AD, ordenadas por la misma pregunta que ordena su MOC —qué tengo—: [[AD enumeración - matriz de referencia]], [[AD roasting - matriz de referencia]], [[AD volcado de credenciales - matriz de referencia]], [[AD movimiento lateral - matriz de referencia]], [[AD persistencia - matriz de referencia]].

Cuatro azules, que es la novedad de forma: **es la primera vez que el vault tiene sintaxis del lado defensivo**. [[Sigma - matriz de referencia]], [[KQL - matriz de referencia]], [[Sysmon - matriz de configuración]] y [[Detección por forma - matriz de referencia]].

La última es la que importa y no existía en ningún corpus externo: traduce cada valor de `forma:` a una consulta concreta. Escribirla dejó explícito algo que estaba implícito desde que se agregó el campo — **Sigma no puede expresar `invariante`**. No hay tipo de correlación que diga "esto no debería existir sin aquello", y las tres reglas de esa forma van obligatoriamente en KQL con `leftanti`. Es la razón concreta por la que `logica:` es un campo por detección y no una constante del vault.

### 2026-08-10 — Dominios CSRF y SSTI

Los dos siguientes del roadmap de web. Ninguno necesitó telemetría ni detección nueva, y eso ya no es casualidad: son el tercero y el cuarto que se cierran reutilizando reglas existentes.

**CSRF — el dominio que parece muerto y no lo está.** Lo que mató `SameSite` por defecto fue el `POST` de origen cruzado, que era la única forma que se enseñaba. Quedaron vivas cuatro, y son las que aparecen en aplicaciones modernas: acciones por `GET`, cookies con `SameSite=None` explícito, peticiones desde subdominios —que para las cookies no son otro sitio— y API con sesión por cookie.

El eje que genera notas es **qué defensa hay que romper**, y solo ese. La entrega —`GET`, autoenvío, `text/plain`, multipart— va entera a matriz por el mismo criterio que la shell en command injection: cambia el HTML, no cambia la decisión. Cinco tradecraft, uno por defensa.

Dos cosas que quedaron escritas en el MOC y valen más que las técnicas:

- **La primera pregunta descarta el dominio entero.** Si la sesión viaja en una cabecera y no en una cookie, el navegador no adjunta nada solo y no hay CSRF. Una petición para saberlo.
- **La severidad va de informativa a crítica con la misma vulnerabilidad.** Es el dominio donde esa distancia es mayor, y por eso tiene un segundo árbol que no es de técnica sino de impacto. El CSRF de inicio de sesión es el que más se pasa por alto: no le saca nada a la víctima, la deja operando en la cuenta del atacante.

**SSTI — se enseña al revés.** La imagen de "SSTI igual a RCE" produce dos errores caros: tirar payloads antes de identificar el motor, y abandonar el hallazgo cuando no se llega a ejecutar. El árbol está ordenado contra las dos: identificar es obligatorio y **pedir el contexto va antes que escalar**, porque cuesta una petición y devuelve la clave de firma con frecuencia suficiente. Con la clave se falsifican sesiones sin tocar el sistema operativo — o sea que la rama "sin ejecución" es toma de cuenta, no un consuelo.

El eje es la **capacidad del motor** —ejecución directa, entorno restringido, sin lógica, del lado del cliente—, no el motor. Fue la decisión más difícil del dominio: el motor cambia el payload por completo, que es justo el argumento que lo haría parecer eje. No lo es, porque no cambia la decisión; lo que decide es qué capacidad expone. Mismo precedente que el motor de base de datos en [[MOC - SQL injection]].

**Una ventaja defensiva rara, anotada en el MOC.** En casi todos los dominios el atacante puede saltear el reconocimiento si ya sabe lo que busca. En SSTI no: identificar el motor exige provocar errores, y cada payload equivocado deja una excepción con el nombre de la plantilla. La ventana de detección es **anterior** al ataque exitoso, no simultánea — y la cubre [[Ráfaga de errores del servidor desde un mismo origen]], que ya existía.

**Un límite de fuente nuevo:** [[SSTI - lectura sin ejecución]] no emite absolutamente nada. No nace proceso, no sale conexión, no hay excepción. Es el tercer caso del vault —con el XXE local y [[Argument injection - abuso de flags]]— donde el hueco no se cierra escribiendo una detección porque no hay artefacto que consumir.

Cuatro matrices nuevas: [[CSRF entrega - matriz de referencia]], [[CSRF bypass - matriz de referencia]], [[SSTI - matriz de identificación]] y [[SSTI payloads - matriz de referencia]].

### 2026-08-11 — Dominio OAuth, y el primero sin CWE propia

El siguiente del roadmap, y el que puso a prueba la regla 7 del `CLAUDE.md` de verdad.

**OAuth no es una vulnerabilidad, así que no tiene nota paraguas.** Es un protocolo con seis puntos donde se rompen cosas distintas, y cada nota cuelga de la clase que le corresponde: `CWE-601` la redirección, `CWE-352` la falta de `state`, `CWE-287` el flujo implícito y PKCE, `CWE-347` el `id_token`, `CWE-918` el registro dinámico. **Cinco de las seis ya existían** por otros dominios; hubo que escribir una sola técnica nueva.

Es el mejor caso acumulado a favor de que la `clase:` sea la vulnerabilidad y no el vector. La navegación no sufre —se llega por el MOC— y a cambio `cobertura` sigue diciendo la verdad: no aparecen seis técnicas nuevas con una nota cada una, aparecen seis notas más colgando de clases que ya tenían contenido.

**El eje es la fase del flujo que se rompe.** El flujo en sí —código, implícito, híbrido— va a matriz por el mismo criterio que el motor en SQLi: cambia qué parámetros hay y por dónde vuelven los datos, no cambia qué se decide.

**El árbol se ordena por requisito, no por impacto**, y es la primera vez que se hace así. Las ramas que no necesitan víctima —flujo implícito, y el SSRF contra el proveedor— van antes que las de mayor impacto, porque las que dependen de que alguien abra un enlace tienen un techo de severidad que hay que reflejar en el informe. Ordenar por impacto lleva a construir cadenas que después no se pueden demostrar.

Tres cosas que quedaron escritas y valen más que las técnicas:

**PKCE no protege lo que la gente cree.** Protege el código en tránsito, no la dirección a la que se manda. Sin una primitiva previa para ver el código, esa rama es teórica — y por eso va última con una condición explícita.

**La redirección abierta del propio cliente vale tanto como una validación laxa de `redirect_uri`.** El código llega a la dirección registrada y el cliente lo reenvía. Nadie la busca porque no está en la implementación de OAuth, y en aplicaciones grandes es la vía que más veces resuelve.

**Primer dominio donde la mejor telemetría pertenece a un tercero.** Cuatro de las siete firmas viven en el registro del proveedor de identidad, que casi nunca es el sistema auditado. Sin acceso a esos registros, la mitad del dominio es ciega por construcción, y el informe tiene que decirlo en vez de recomendar una regla que nadie puede desplegar.

Y una vuelta de tuerca sobre [[Un log sin identidad es un historial, no una detección]]: tres ramas se detectarían registrando el sujeto del token junto al usuario autenticado. Si la aplicación distinguiera esos dos valores **no sería vulnerable** — la ausencia del campo es a la vez la vulnerabilidad y el motivo por el que no se detecta. Es la forma más pura de ese zettel que apareció hasta ahora.

Quinto dominio consecutivo que se cierra sin telemetría ni detección nueva. Tres matrices: [[OAuth - matriz de reconocimiento]], [[OAuth redirect_uri - matriz de referencia]] y [[OAuth tokens - matriz de referencia]].

### 2026-08-11 — Dominio Prototype pollution

El siguiente del roadmap, y el que había quedado anotado como hueco en [[MOC - Deserialización]] desde que se cerró aquel dominio. Es deserialización-adyacente pero con ejes propios, así que fue MOC aparte, no una rama.

**El lado es el eje raíz, no el gadget.** Fue la decisión de taxonomía del dominio. Servidor y cliente comparten el mecanismo de contaminación y divergen en todo lo demás —qué gadget existe, qué impacto se alcanza, qué fuente lo ve—. Un XSS por contaminación del cliente no tiene nada que ver operativamente con un `NODE_OPTIONS` del servidor, aunque la primera petición se parezca. El gadget, el vector y la clave (`__proto__` contra `constructor.prototype`) van a matriz.

**El reparto contaminación/gadget es el mismo que en deserialización.** Contaminar es la mitad barata; convertirlo en algo requiere un gadget, que es un lugar del código que lee una propiedad que normalmente no existe. Y por eso los dos dominios se enseñan al revés: la fama del caso caro —la cadena a RCE— tapa el caso frecuente. Acá el caso frecuente es [[Prototype pollution - propiedad que gobierna una decisión]], que no necesita gadget ni conocer la pila: contamina un lote de banderas de autorización y mira qué cambia. Es [[Control de acceso - mass assignment]] por otro camino, con la misma lista de campos.

**El agravante que lo separa de mass assignment es el alcance.** Aquel escribe en un objeto; esto escribe en todos los del proceso, incluidos los de otros usuarios. Una contaminación de baja severidad aparente puede estar afectando peticiones ajenas, y eso va en el informe.

**El dominio donde la firma sí funciona, y es la única excepción del vault.** Todo lo demás insiste en detectar efecto y no firma. Acá las cadenas `__proto__` y `constructor[prototype]` no aparecen en tráfico legítimo casi nunca, así que [[Payload de inyección en parámetros de la URL]] —la única detección de firma del vault, con `fidelidad: baja` declarada— rinde mejor en este dominio que en ningún otro. Quedó escrito en el MOC como la excepción que confirma la regla, con la letra chica de siempre: el payload por `POST` solo lo ve el WAF, y el del fragmento no lo ve nadie del lado del servidor.

Sexto dominio consecutivo cerrado sin telemetría ni detección nueva. Dos matrices: [[Prototype pollution - matriz de identificación]] y [[Prototype pollution gadgets - matriz de referencia]].

### 2026-08-12 — Dominio CORS mal configurado

El siguiente del roadmap, y el vecino de CSRF que quedó anotado como hueco cuando se cerró aquel dominio.

**El dominio se define por la confusión que hay que desarmar.** CORS se cruza con CSRF más que ningún otro par del vault, y son opuestos: CSRF abusa que el navegador **manda** la petición, CORS mal configurado abusa que el atacante **lee** la respuesta. Uno escribe a ciegas, el otro lee. La nota paraguas arranca por ahí porque sin esa separación las tres técnicas parecen resolver un problema que no es el suyo.

**El eje es cómo falla la validación del origen** —reflejo, subcadena, `null`, comodín—. `Allow-Credentials` no es eje: es el agravante que fija la severidad. La autenticación por cookie tampoco: es el filtro que decide si hay ataque. Tres tradecraft, porque `null` y el comodín comparten el patrón "la lista está bien salvo una entrada" y van juntos.

**El catálogo de bypass es el mismo que OAuth y open redirect.** Reflejo, prefijo, sufijo, subcadena, confusión del analizador: la validación de origen falla igual en `Access-Control-Allow-Origin`, en `redirect_uri` y en `Location`. Tres dominios, tres cabeceras, un solo problema — las matrices se referencian entre sí en vez de repetirse.

**El encadenamiento que eleva el dominio:** CORS lee, y lo que más rinde leer es el token anti-CSRF. Con el token robado se habilita el CSRF que estaba cerrado. Los dos dominios opuestos se complementan, y por eso [[MOC - CSRF]] y [[MOC - CORS]] se referencian en las dos direcciones.

**Primer dominio cuya cara azul entera depende de un campo ausente.** Las cuatro variantes se detectarían por la cabecera `Origin`, y [[Log de acceso del servidor web]] no la registra por defecto. Dos serían de altísima fidelidad si estuviera —`Origin: null` sobre endpoint autenticado no pasa por accidente, y un origen reflejado fuera de la lista blanca real es por definición el ataque—. La recomendación de mayor retorno no es una regla sino instrumentar el campo. Es [[Un log sin identidad es un historial, no una detección]] aplicado a `Origin`, y el caso más extremo hasta ahora: no es que falte una detección, es que la fuente no captura lo único que la haría posible.

Séptimo dominio consecutivo cerrado sin telemetría ni detección nueva. Una matriz: [[CORS bypass de origen - matriz de referencia]].

### 2026-08-12 — Dominio SAML

El siguiente del roadmap, y el segundo dominio sin CWE propia después de OAuth. Ocupa el mismo lugar en la arquitectura —federación de identidad— con ejes distintos, así que fue MOC aparte y no una rama de aquel.

**Las cuatro clases ya existían; no hubo técnica nueva.** `CWE-347` la firma, `CWE-287` el comentario en el NameID, `CWE-611` el XXE del parser. Es el segundo caso —OAuth fue el primero— donde un protocolo entero se modela sin escribir una sola nota de `500-tecnicas/`, porque SAML es una superficie sobre vulnerabilidades conocidas. La regla 7 lo coloca solo.

**El ataque que le da nombre no tiene equivalente en el vault: la envoltura de firma.** Es lo que justifica que SAML sea dominio aparte de OAuth en vez de una fila en la matriz de tokens. Una firma XML no firma el documento, firma un elemento identificado por su `ID`; el ataque mete dos aserciones —la firmada donde el verificador la busca, la falsa donde el lector toma los datos— y explota que **verificar y leer miran elementos distintos**. Es [[Control de acceso - salto de contexto]] en la capa de firma. Ocho patrones de envoltura, a matriz.

**El comentario en el NameID es el mismo desacople por otro mecanismo.** No mueve elementos: parte el texto con un comentario XML que la canonicalización de la firma y la función de lectura colapsan distinto. Fue un fallo real y masivo en 2018 porque la utilidad de lectura de texto era compartida entre bibliotecas.

**El XXE da vuelta el dominio.** Las tres ramas de firma buscan la sesión; esta busca el servidor. Y ocurre **aguas arriba de la firma**: el parseo pasa antes de validar, así que ni siquiera hace falta una firma válida. `clase: CWE-611`, mismo puente que ya había abierto [[File upload - XXE por archivo]] — el formato que se parsea como XML arrastra toda la superficie de XXE.

**La cara azul se parte en dos, limpio.** Las tres ramas de firma son silenciosas: producen un inicio de sesión que el SP considera legítimo, detectable solo inspeccionando el XML de la aserción, que ninguna fuente parsea. La de XXE es ruidosa: abre una conexión y la ven las reglas de SSRF que ya existen. Las firmas de las ramas silenciosas serían de buena fidelidad si se instrumentara —dos aserciones, `ID` duplicado, comentario en el NameID no ocurren en tráfico legítimo—, así que es el mismo hueco de fuente que [[CORS - reflejo del origen con credenciales]] con `Origin`: la recomendación de mayor retorno es registrar la estructura cruda, no escribir una regla.

Octavo dominio consecutivo cerrado sin telemetría ni detección nueva. Dos matrices: [[SAML - matriz de identificación]] y [[SAML XSW - matriz de referencia]].

### 2026-08-12 — Dominio EL injection

El siguiente del roadmap, y el hueco que [[MOC - SSTI]] había dejado anotado explícito. Tiene CWE propia —`CWE-917`—, así que no es de la familia sin-clase de OAuth y SAML: es un dominio pleno, primo de SSTI por mecanismo.

**El eje raíz es la superficie, y es la divergencia deliberada respecto de SSTI.** En SSTI el eje fue la capacidad del motor y la superficie de origen se mandó a matriz. Acá se invierte, con razón: los motores de Java —SpEL, OGNL, MVEL— ejecutan todos directo, así que la capacidad casi no discrimina. Lo que decide el trabajo es **cómo llega la entrada al evaluador**, porque de eso depende si se ve el resultado y dónde buscar. El motor va a matriz, mismo criterio que el motor de plantillas en SSTI. Es el primer dominio donde dos vecinos por mecanismo eligen ejes raíz opuestos, y quedó escrito por qué.

**Lo que separa EL de SSTI es la evaluación ciega.** En SSTI la entrada se refleja y `${7*7}` vuelve como `49`. En EL la mayoría de los casos son ciegos: la expresión se evalúa en un mensaje de validación de bean, en el ruteo, en un registro —lugares que no devuelven el resultado—. Por eso las dos ramas ciegas pesan más que la reflejada, al revés que en SSTI, y por eso el dominio se modela por superficie: para poder encontrarlo cuando no se ve.

**El OGNL del framework es una rama aparte porque el fallo no es de la aplicación.** Los CVE de Struts no están en el código del desarrollador: están en que el framework evaluaba entrada como OGNL en lugares que nadie marcó —nombre de parámetro, cabecera `Content-Type`—. Se ataca por versión y CVE, no por reconocimiento de un reflejo.

**JUEL corrige la expectativa del dominio:** es el EL de las JSP y no da RCE por defecto. Un EL que resulta ser JUEL puro es lectura de contexto, no ejecución — análogo a [[SSTI - lectura sin ejecución]]. Tratarlo como RCE es perder el tiempo, y quedó marcado en los dos árboles.

**Segundo dominio donde la firma rinde**, después de prototype pollution. Las cadenas OGNL de los CVE de Struts —`#_memberAccess`, `@java.lang.Runtime@`— son largas y no tienen forma legítima, así que [[Registro del WAF]] y [[Payload de inyección en parámetros de la URL]] las cazan. Misma excepción a "efecto sobre firma", misma letra chica: entran por cabecera y cuerpo, que solo ve el WAF.

Noveno dominio consecutivo cerrado sin telemetría ni detección nueva. Dos matrices: [[EL injection - matriz de identificación]] y [[EL injection payloads - matriz de referencia]].

### 2026-08-12 — Dominio Request smuggling

El siguiente del roadmap, y el que rompe con algo que había sido constante en los dieciocho dominios anteriores.

**No ataca la aplicación, ataca la cadena de servidores que hay delante.** No hay entrada que la aplicación evalúe mal: hay dos servidores —frente y back— que miden la misma petición HTTP distinto, uno por `Content-Length` y otro por `Transfer-Encoding`. Eso cambia el alcance respecto de todo lo demás del vault: afecta a **otros usuarios**, saltea los controles del frente, y la mitigación es de arquitectura, no de código.

**El eje raíz es la primitiva de desincronización**, agrupada por dónde vive la ambigüedad: HTTP/1.1 clásico (CL.TE, TE.CL, TE.TE), degradación de HTTP/2 (H2.CL, H2.TE) y sin proxy (CL.0, desync del cliente). La explotación —saltar el frente, capturar peticiones, envenenar la cola, caché— va a matriz porque es **ortogonal** a cómo se logró el desync: una vez que hay sobrante controlado, se hace igual sea cual sea la primitiva. Es la separación más limpia entre "cómo entro" y "qué consigo" de todo el vault.

**La degradación de HTTP/2 va primero, contra la antigüedad de las técnicas.** El HTTP/1.1 clásico está cada vez más mitigado; la degradación reintroduce el problema en cadenas que se creen seguras por hablar H2. Es la rama de mayor rendimiento hoy.

**Primer dominio donde sondear mal daña a usuarios reales**, y eso cambió la estructura: la matriz de sondeo va **antes** que las técnicas en el orden de lectura, con una advertencia en callout, porque una prueba de confirmación mal calibrada antepone bytes a la petición de la siguiente persona. Se detecta por tiempo —que no daña— y solo se confirma con el sobrante apuntado a algo inocuo. No es preferencia: es seguridad operativa.

**El que más tensa el esquema de `deteccion`.** Décimo dominio cerrado sin detección nueva, pero por primera vez no es porque otra regla lo cubra bien: es porque **la detección natural no cabe en el modelo de una fuente**. La señal más fuerte —el frente contó N peticiones y el back N+1 en la misma conexión— es una correlación entre dos telemetrías distintas unidas por identificador de conexión, y `deteccion` asume una fuente por regla. Es el mismo tipo de presión que llevó a agregar `forma:` en su momento: si aparece un segundo caso de telemetría de dos capas, hay que revisar el esquema. Anotado como hueco explícito, no escondido.

Tercer dominio donde la firma rinde —cabeceras duplicadas `CL`+`TE` no tienen forma legítima, las ve el WAF—, después de prototype pollution y OGNL. Dos matrices: [[Request smuggling - matriz de sondeo]] y [[Request smuggling - matriz de explotación]].

### 2026-08-12 — Dominio Web cache

El siguiente del roadmap, el hueco que [[MOC - Request smuggling]] dejó anotado, y el segundo dominio de **capa de infraestructura**: no ataca la aplicación sino la caché compartida entre el usuario y el servidor.

**Dos técnicas opuestas, como el par CSRF/CORS.** Envenenamiento (`CWE-349`) empuja contenido malo hacia todos; engaño (`CWE-524`) roba la respuesta privada de la víctima. Comparten la capa y casi nada más: distinto fallo, distinta víctima, sentido del flujo contrario. Por eso la **dirección es el eje raíz** y separarla va antes que nada — confundirlas lleva a buscar entradas sin clave cuando lo que se quería era robar una página privada. Dos CWE reales y bien diferenciadas; ninguna inventada.

**El envenenamiento es un multiplicador, no una vulnerabilidad sola.** Lo que se cachea casi siempre es otra clase —un XSS reflejado, una redirección abierta— que sin la caché afectaría solo al atacante. La caché lo vuelve masivo y persistente. Por eso el dominio **referencia** a XSS y a open redirect en vez de reimplementarlos, y la severidad sale de cruzar la entrada sin clave con lo que refleja.

**Tercer dominio donde sondear mal daña a usuarios reales** —tras request smuggling y su primo—, así que la matriz de sondeo va antes que las técnicas, con el cache buster como regla: mientras se prueba, un parámetro único aísla las pruebas en una entrada propia. Envenenar sin buster envenena la entrada que pide todo el mundo.

**El caso que rompe la racha de huecos imposibles.** Once dominios seguidos cerrados sin detección nueva, casi todos porque la señal dependía de un campo no instrumentado. El **engaño de caché es el primero en varios dominios cuya detección propia sería escribible con la fuente que ya existe**: una respuesta con `Set-Cookie` o `Cache-Control: private` que aun así se cacheó es firma de alta fidelidad sobre las **cabeceras de respuesta**, que sí se registran. Quedó anotado como candidato a detección propia —hueco de trabajo, no de fuente—, a diferencia de `Origin` en CORS o el XML de SAML.

La cara azul del envenenamiento, en cambio, sigue el patrón conocido: el momento del envenenamiento solo lo ve el WAF, pero el **efecto** —el XSS cacheado disparándose en cada víctima— lo ve [[Violación de CSP por script inline]] aguas abajo. Detectar efecto en vez de firma vuelve a pagar.

Dos matrices: [[Web cache - matriz de sondeo]] y [[Web cache entradas sin clave - matriz de referencia]].

### 2026-08-13 — Dominio GraphQL

El siguiente del roadmap, y el **tercer dominio sin CWE propia** tras OAuth y SAML. GraphQL es una tecnología de API, no una vulnerabilidad: varias clases conocidas reaparecen con mecánicas suyas, más dos que son características. Cada nota cuelga de su clase real.

**Dos clases nuevas, dos reusadas.** `CWE-200` (introspección) y `CWE-770` (denegación por complejidad) no tenían dónde colgar y se crearon. `CWE-862` (autorización por resolver) y `CWE-307` (fuerza bruta por lotes) reusan Broken access control y Autenticación. Y la inyección a través de un argumento **no genera nota**: la clase es la del sink —SQLi, NoSQL, command—, GraphQL es solo el vector, mismo criterio que [[File upload - XXE por archivo]].

**El esquema va antes que todo, y es lo que hace a GraphQL más fácil que REST.** En REST se adivinan endpoints y parámetros; la introspección los entrega. Todo el resto es leer el esquema y elegir el campo. Y la trampa del defensor quedó escrita: apagar la introspección no cierra nada, porque la sugerencia de campos reconstruye el esquema igual — la recomendación es proteger el dato en cada resolver, no esconder el mapa.

**La observación de fondo, que es sobre la unidad de medida.** GraphQL rompe la correspondencia una-petición-una-operación que toda la telemetría web asume. Mete N operaciones en una petición HTTP, así que [[Log de acceso del servidor web]] ve una URL a `/graphql` y qué hizo —mil logins, una lectura administrativa, una consulta que tira el servidor— es invisible ahí. Es el mismo problema que el desajuste de conteo de [[MOC - Request smuggling]] en otra capa, y hace que [[GraphQL - lotes y alias]] sea ruidoso en intentos pero silencioso en peticiones: rompe el 2FA con mil intentos que el log de tráfico ve como una sola petición.

**Consecuencia azul:** la única cara bien cubierta es la denegación, por efecto —un pico de latencia y `5xx` lo ve cualquier monitoreo—. El resto necesita registro por operación y por resolver, que casi nunca está. La recomendación transversal no es una regla sino instrumentar esa unidad de conteo. Es [[Un log sin identidad es un historial, no una detección]] llevado al extremo: falta no un campo sino la unidad entera.

Duodécimo dominio cerrado sin detección nueva. Como en web cache, hay un candidato escribible ya: la firma de `__schema` sobre el WAF detecta el reconocimiento. Dos matrices: [[GraphQL - matriz de reconocimiento]] y [[GraphQL - matriz de explotación]].

### 2026-08-13 — Dominio NoSQL injection

El siguiente del roadmap, la hermana de SQLi, y el hueco que [[MOC - GraphQL]] dejó anotado —NoSQL aparece como sink de sus argumentos—. Tiene CWE propia, `CWE-943`, así que es dominio pleno, no de capa.

**El eje raíz es la familia de inyección, y es la divergencia respecto de SQLi.** Allá el eje fue el canal de extracción, porque todos los motores rompen una cadena igual. Acá lo primero que decide es **manipular la estructura o evaluar código**: la inyección de operador (`{"$ne":null}`) y la de JavaScript (`$where`) son dos mundos con payloads, impacto y mitigación distintos. El canal de extracción es el segundo eje, heredado de SQLi casi tal cual — [[NoSQL - extracción ciega]] y [[SQLi ciego - matriz de referencia]] comparten estructura.

**La inyección de operador no tiene equivalente en SQLi, y es lo que define el dominio.** En SQL la consulta es una cadena y la inyección es romperla. En Mongo la consulta es un objeto, así que el atacante no rompe nada: **cambia el tipo del dato**, mandando un operador donde iba un valor. No hay comilla que escapar, y por eso la mitigación no es escapar sino forzar el tipo. El contexto de entrada —JSON contra query string parseada a objetos— decide si el operador entra, y por eso el reconocimiento empieza ahí.

**Asimetría defensiva anotada:** la rama barata es la más silenciosa. El salto de operador acierta a la primera y no deja ráfaga de fallos, así que las reglas de fuerza bruta no lo ven — solo la firma del `$` en el cuerpo. La extracción ciega, en cambio, es cientos de consultas casi idénticas: `forma: agregado` sobre la repetición con variación mínima, detectable por volumen sin instrumentar el cuerpo.

**Cuarto dominio donde la firma rinde** —tras prototype pollution, OGNL y request smuggling—: una clave que empieza con `$` en la entrada no tiene forma legítima. Décimo tercer dominio cerrado sin detección nueva, con dos candidatos escribibles: la firma del `$` sobre el WAF y el agregado de la extracción ciega.

Dos matrices: [[NoSQL operadores - matriz de referencia]] y [[NoSQL extracción ciega - matriz de referencia]].

### 2026-08-13 — Dominio Race conditions

El siguiente del roadmap. `clase: CWE-362`, dominio pleno.

**Es sobre cuándo, no sobre qué, y eso lo hace único en el vault.** En casi todos los demás dominios el ataque está en el contenido de la petición; acá la petición es perfectamente válida —canjear la tarjeta una vez es legítimo— y lo único anómalo es que llegan varias en la misma ventana de milisegundos. No hay payload: el exploit es la sincronización.

**El eje raíz es el tipo de ventana**, porque decide todo el reconocimiento: buscar un contador (superación de límite), buscar dos operaciones que se cruzan (colisión entre endpoints), o sospechar una operación no atómica (subestado oculto). La técnica de disparo es ortogonal —la misma para las tres— y va a matriz.

**La particularidad de estructura: el "cómo se dispara" es más difícil que el "qué se ataca"**, al revés de casi todos los dominios. Por eso [[Race - matriz de disparo]] va antes que las técnicas en el orden de lectura. El ataque de un solo paquete sobre HTTP/2 —20-30 peticiones en un paquete TCP, sin jitter— es lo que volvió el dominio explotable de forma fiable; sin él las tres ramas son teóricas. Comparte instrumental con [[MOC - Request smuggling]] (HTTP/2 crudo, Turbo Intruder), y las dos matrices de disparo se referencian.

**El argumento más fuerte del vault a favor de `forma: invariante`.** Es el dominio que pide detección por invariante y prohíbe la de firma: cada petición es individualmente válida, así que ninguna firma distingue el ataque — la única señal es que **el resultado es imposible**. Saldo negativo, token de un solo uso con dos efectos, dos cuentas con el mismo identificador. Eso es exactamente `forma: invariante`, la misma de [[Actividad de sesión posterior a su cierre]] y [[Ticket de servicio sin ticket inicial previo]]. El agregado ayuda como señal temprana pero es débil en la colisión entre endpoints; el invariante confirma las tres ramas por igual.

Décimo cuarto dominio cerrado sin detección nueva. Dos candidatos escribibles sobre [[Log de auditoría de la aplicación]]: el agregado de la ráfaga simultánea y el invariante sobre el resultado. Dos matrices: [[Race - matriz de disparo]] y [[Race - superficies y sub-estados]].

### 2026-08-13 — Dominio WebSocket

El siguiente del roadmap (CSWSH), y el hueco que [[MOC - CSRF]] dejó anotado. Tecnología de transporte, así que —como GraphQL— cada nota cuelga de su clase, con una CWE nueva propia.

**Abre dos superficies que el resto del vault no cubre, y esa es la razón de ser dominio.** El handshake, que es un CSRF con defensas propias (`CWE-1385`, falta de validación de origen), y el canal de mensajes, que casi ninguna fuente inspecciona. La superficie es el eje.

**El secuestro (CSWSH) supera al CSRF que le da familia.** El handshake es un `GET` con `Upgrade` que lleva las cookies solo; sin validación de origen, la página del atacante abre un socket con la sesión de la víctima. Y a diferencia del CSRF clásico, **lee las respuestas** —el canal queda bidireccional—, así que el impacto es el de [[MOC - CORS]], no el del CSRF ciego. Por eso `CWE-1385` y no `CWE-352`: `SameSite` y el control previo de CORS no aplican al handshake, la validación de origen es la única defensa. El bypass de un origen laxo reusa [[CORS bypass de origen - matriz de referencia]].

**La inyección por mensaje es un vector, no una nota** —la clase es la del sink—, mismo criterio que GraphQL y File upload XXE.

**La asimetría de visibilidad que ordena la cara azul.** El handshake se ve —`Origin` externo sobre `Upgrade`, firma escribible y de fuente disponible, análoga a la de CORS—. El canal es ciego: una vez abierto el socket, **ninguna fuente de tráfico inspecciona los mensajes**. La acción no autorizada, el payload de inyección, el precio manipulado — todos pasan sin rastro, el WAF ve el handshake y después nada. Es el punto ciego de fuente más amplio del vault: no falta un campo, falta instrumentar un canal entero. [[Un log sin identidad es un historial, no una detección]] llevado al canal.

Décimo quinto dominio cerrado sin detección nueva, con un candidato escribible: la firma del `Origin` externo en el handshake. Dos matrices: [[WebSocket - matriz de reconocimiento]] y [[WebSocket - matriz de manipulación]].

### 2026-08-13 — Dominio LDAP injection

El siguiente del roadmap, y la tercera hermana de inyección de consulta con SQLi y NoSQL. `clase: CWE-90`, dominio pleno.

**El canal es el eje raíz, como en SQLi, no la familia como en NoSQL.** LDAP no tiene la bifurcación operador-contra-código: hay un solo mecanismo —manipular el filtro— y lo que decide es si el resultado se refleja o hay que inferirlo. Dos tradecraft, no tres: manipulación del filtro (salto de auth + divulgación reflejada) y extracción ciega.

**La sintaxis prefija es lo que lo separa de las hermanas.** El filtro es notación polaca con paréntesis —`(&(uid=x)(pass=y))`, operadores adelante—, así que romperlo no es cerrar una comilla sino **cerrar paréntesis y reescribir la lógica booleana**. El comodín `*` es la herramienta central: en la contraseña la vuelve "cualquiera", como patrón es el oráculo de la extracción ciega.

**La limitación propia: LDAP no tiene canal temporal.** SQLi tiene `SLEEP`, NoSQL tiene `sleep` en JavaScript; LDAP no ofrece ninguno. Si no hay oráculo booleano, la extracción ciega se corta. Hay que saberlo antes de invertir.

**Quinta firma de cuerpo que rinde, y la conclusión transversal.** Los metacaracteres `*)(` en un campo de usuario no tienen forma legítima —tras prototype pollution, OGNL, request smuggling y NoSQL—. Y la misma asimetría de NoSQL: el salto de auth acierta a la primera sin ráfaga de fallos (solo la firma lo ve), la extracción ciega es cientos de consultas casi idénticas (`forma: agregado`). Quedó anotado que **una sola detección de firma de inyección sobre el cuerpo cubriría SQLi, NoSQL y LDAP juntas**: los metacaracteres difieren (`'`, `$`, `*)(`) pero el patrón es idéntico —caracteres de estructura de consulta en un campo de datos—.

Décimo sexto dominio cerrado sin detección nueva. Dos matrices: [[LDAP filtro - matriz de referencia]] y [[LDAP extracción ciega - matriz de referencia]].

### 2026-08-13 — Dominio XPath injection, y el cierre de las cuatro hermanas

El siguiente del roadmap, y la **cuarta y última hermana de inyección de consulta** con SQLi, NoSQL y LDAP. `clase: CWE-643`.

**La más parecida a SQLi de las cuatro.** Rompe comillas y balancea expresiones, no cierra paréntesis como LDAP ni cambia el tipo del dato como NoSQL. Eje por canal, como SQLi y LDAP. Dos tradecraft. Quien conoce SQLi tiene medio dominio ganado; lo eficiente es aprender solo lo que cambia.

**Dos diferencias con SQLi que sí importan:** no hay comentarios —XPath 1.0 no tiene `--`, así que hay que **balancear** las comillas (`' or '1'='1' or 'a'='a`) en vez de comentar el resto—; y no hay control de acceso dentro del documento —una vez inyectado, todo el XML es alcanzable sin `UNION` ni permisos, y `name()`/`count()` reconstruyen el esquema entero—. XPath 2.0 agrega `doc('file://')` y `doc('http://')`, que cruzan el dominio con [[MOC - XXE]] y [[MOC - SSRF]].

**El cierre de las cuatro hermanas consolida el candidato azul transversal.** Con SQLi, NoSQL, LDAP y XPath cerradas, la cara azul de las cuatro es idéntica, y eso deja de ser repetición para volverse conclusión: **una detección de firma sobre el cuerpo y una de agregado de consultas casi idénticas cubrirían las cuatro juntas**. Los metacaracteres difieren —`'`, `$`, `*)(`— pero el patrón es el mismo: caracteres de estructura de consulta en un campo de datos. Y las cuatro comparten la asimetría: salto de autenticación silencioso (acierta a la primera, solo la firma lo ve) contra extracción ciega ruidosa (`forma: agregado`). Escribir esas dos reglas es el mayor retorno azul del vault —una de cada una cubre cuatro dominios—, y es el argumento más fuerte a favor de detectar por **clase de patrón** en vez de por dominio.

Décimo séptimo dominio cerrado sin detección nueva. Dos matrices: [[XPath consulta - matriz de referencia]] y [[XPath extracción ciega - matriz de referencia]].

### 2026-08-13 — Mass assignment descartado, dominio Host header en su lugar

**Corrección de roadmap.** "Mass assignment como dominio propio" estaba mal anotado: ya existe como [[Control de acceso - mass assignment]] bajo `CWE-915`, referenciada desde prototype pollution y deserialización. Hacerla dominio propio duplicaría, contra la regla del vault. Se saltea.

**En su lugar, HTTP Host header attacks**, dominio de capa como OAuth, SAML, GraphQL y WebSocket: el hilo común es que **el `Host` y las cabeceras de reenvío las controla el cliente y la aplicación confía en ellas** para tres cosas distintas —construir enlaces, enrutar, decidir acceso—, y cada uso mal hecho es una clase distinta.

**Solo una CWE nueva, `CWE-290` (bypass por spoofing).** El reset poisoning reusa `CWE-640`, el SSRF por enrutamiento reusa `CWE-918`, y el envenenamiento de caché por `Host` ya lo cubre [[MOC - Web cache]] —se referencia, no se duplica—. Es el mismo patrón de OAuth: un vector transversal cuyas ramas son clases conocidas.

**`X-Forwarded-Host` es el vector que más rinde**, y quedó como el aprendizaje central: la app valida el `Host` real —parece segura— pero construye el enlace o decide con la cabecera de reenvío, que no valida. El agujero más común y el menos auditado justamente porque el `Host` directo sí está protegido.

**La vuelta de tuerca defensiva: confiar en `X-Forwarded-For` rompe el control y su detección a la vez.** Si la app cuenta intentos por la IP de esa cabecera, rotarla evade el límite **y** las reglas de fuerza bruta por IP —cada intento parece de otra IP—. El ataque envenena la telemetría que debería verlo. La única detección que sobrevive agrupa por algo que el atacante no controla.

**Tercera familia de dominios con cara azul escribible** (con CORS y WebSocket): las firmas son cabeceras que no matchean la lista blanca —`Host` externo en un reset, `X-Forwarded-For: 127.0.0.1` desde afuera—, de fuente disponible. Sugiere una detección transversal de "cabecera de confianza contradictoria", hermana del candidato de firma de inyección de las cuatro hermanas.

Décimo octavo dominio cerrado sin detección nueva. Dos matrices: [[Host header inyección - matriz de referencia]] y [[Host header cabeceras de confianza - matriz de referencia]].

### 2026-08-16 — Dominio CRLF injection / response splitting

El siguiente del roadmap. `clase: CWE-113`, dominio pleno.

**Gira alrededor de un solo átomo: el `\r\n` que separa las cabeceras HTTP.** El eje raíz es el alcance —un `\r\n` inyecta una cabecera, un `\r\n\r\n` parte la respuesta entera y da un cuerpo controlado—. Dos tradecraft. La codificación (cómo se cuela el salto de línea) va a matriz.

**Hermano por átomo de request smuggling.** El `\r\n` controla la estructura HTTP en los dos: allá desincroniza dónde termina una **petición**, acá controla la estructura de una **respuesta**. Los dos viven sobre HTTP/1.1, HTTP/2 los mitiga, la degradación los reintroduce. Quedó escrito como la relación central del dominio.

**Dos observaciones que lo distinguen del resto del grupo de inyección:**

La firma es la más limpia del grupo: el `%0d%0a` es inconfundible y —a diferencia de las otras inyecciones— suele viajar en la **URL** de una redirección, así que lo ve el log de acceso sin instrumentar cuerpos. Consolida el candidato transversal: una regla de firma de metacaracteres de estructura cubriría las cuatro hermanas + Host + CRLF, y el CRLF es el caso más fácil porque el salto de línea codificado no tiene uso legítimo en un parámetro.

Y la inyección de logs **ataca la capa defensiva directamente** —único en el vault—. Todas las demás técnicas dejan rastro en la telemetría; esta puede falsificarlo, insertando líneas de log que ocultan el ataque o incriminan. Es el único caso donde el rojo ataca al azul en su propio terreno, y refuerza [[Un log sin identidad es un historial, no una detección]] desde el otro lado: un log que acepta `\r\n` sin escapar no es fuente confiable — la telemetría también es una superficie.

Décimo noveno dominio cerrado sin detección nueva. Dos matrices: [[CRLF inyección - matriz de referencia]] y [[CRLF impacto - matriz de referencia]].

### 2026-08-16 — Dominio Email header injection

El siguiente del roadmap, y el hueco que [[MOC - CRLF injection]] dejó anotado. `clase: CWE-93` —la inyección de CRLF genérica, clase padre de la `CWE-113` de HTTP—.

**Hermana directa de CRLF con el sink cambiado.** El mismo átomo `\r\n`: allá estructura una respuesta HTTP, acá un mensaje de correo. Mismo eje raíz (alcance: una cabecera contra el cuerpo/MIME), mismas codificaciones, mismo árbol. Lo que cambia es el destino —cabeceras de correo— y el impacto —exfiltración, spam, phishing—. El sink clásico es `mail()` de PHP con las cabeceras concatenadas en el quinto parámetro.

**La joya es el `Bcc` en el flujo de reset**, y conecta con la autenticación por un ángulo opuesto al de [[Host header - envenenamiento del restablecimiento]]: aquel cambia el dominio del enlace y espera el clic de la víctima; este se manda una copia del correo entero de reset —con el token— y no depende de nada que haga la víctima. Los dos atacan el mismo flujo desde lados contrarios, y quedó escrito como el paralelo del dominio.

**Un hueco de fuente de tipo nuevo: el servidor de correo.** La firma de la petición —`\r\n` + `Bcc:`/`From:` en un campo de correo— es escribible sobre el WAF. Pero el impacto —el correo con el destinatario o el remitente inyectados— **no lo ve ninguna fuente del vault**, porque no hay artefacto de telemetría del MTA modelado. Es un hueco de fuente distinto de todos los anteriores: no es web, es correo.

**Consolida el candidato de firma transversal sobre dos sinks.** El `\r\n` codificado seguido de un nombre de cabecera —HTTP o de correo— es el mismo patrón. Con las cuatro hermanas de inyección + Host + CRLF + correo, una regla de firma de metacaracteres de estructura en la entrada cubre **siete dominios**; el `\r\n` + nombre de cabecera es su sub-patrón más limpio.

Vigésimo dominio cerrado sin detección nueva. Dos matrices: [[Email header inyección - matriz de referencia]] y [[Email header impacto - matriz de referencia]].

### 2026-08-16 — Dominio XSLT injection

El siguiente del roadmap. `clase: CWE-94` (Code Injection), primo de SSTI sobre XML.

**Modelado por capacidad del procesador, exactamente como SSTI.** XSLT es un lenguaje de transformación evaluado del lado del servidor; la inyección se modela por qué permite el procesador —lectura, SSRF, ejecución—, no por cuál es. El procesador (libxslt/PHP, Xalan/Java, .NET, Saxon) va a matriz, mismo criterio que el motor de plantillas en SSTI. Dos tradecraft: lectura/SSRF y ejecución por extensión.

**La lectura va antes que la ejecución porque necesita menos.** `document()` y `unparsed-text()` están activos más seguido que las funciones de extensión, así que lectura de archivos y SSRF se consiguen sin RCE. Las funciones de extensión —`registerPHPFunctions`, Xalan, `msxsl:script`— son el techo y están apagadas más seguido que las plantillas de SSTI; un XSLT sin extensiones tiene la lectura como límite, y tratarlo como RCE es perder el tiempo. Quedó marcado en los dos árboles.

**La mejor evidencia acumulada de que detectar efecto paga.** El dominio entero se cierra reutilizando SSRF, XXE, command injection y escritura de archivo: la ejecución la ve [[Intérprete de comandos como hijo del servidor web]], el SSRF las reglas de conexión saliente, la escritura por `exsl:document` [[Archivo ejecutable nuevo en la raíz web]]. Un dominio que no existía cuando se escribieron esas reglas queda cubierto porque converge en los mismos efectos —proceso hijo, conexión saliente, archivo nuevo—. El único hueco es la lectura local con `file://`, que no emite nada, mismo límite de fuente que el XXE local.

Vigésimo primer dominio cerrado sin detección nueva. Dos matrices: [[XSLT - matriz de identificación]] y [[XSLT payloads - matriz de referencia]].

### 2026-08-16 — Dominio Clickjacking

El siguiente del roadmap. `clase: CWE-1021`, dominio pleno, y el más del lado del cliente del vault.

**No ataca el servidor, ataca la percepción de la víctima.** El objetivo recibe un clic autenticado perfectamente legítimo; lo que se manipula es qué cree la víctima que está clickeando. No hay payload, la víctima es el objetivo, y —lo que lo hace único— la defensa es prevención pura. Eje raíz: la interacción (un clic contra arrastre/multipaso). La factibilidad del encuadre va a matriz.

**Primo de CSRF, y lo sortea.** Los dos hacen que la víctima ejecute una acción que no quiso: CSRF falsifica la petición, clickjacking engaña el clic. Pero clickjacking **sortea las defensas de CSRF** —el clic genera la petición real con su token anti-CSRF válido incluido—, así que un formulario protegido contra CSRF sigue cayendo. Quedó escrito como la relación clave: proteger contra CSRF no protege contra clickjacking.

**El primer dominio cuya cara azul es puramente preventiva, y donde eso no es un hueco a llenar sino la naturaleza del dominio.** El ataque vive en la página del atacante y el navegador de la víctima; el objetivo solo recibe un clic indistinguible de uno real. No hay efecto anómalo aguas abajo como en las inyecciones: el efecto **es** la acción legítima. La carga del marco deja un `Sec-Fetch-Dest: iframe` con `Referer` externo, pero encuadrar es legítimo (widgets, vistas previas), así que la firma tiene fidelidad demasiado baja. La defensa es la cabecera `frame-ancestors`, no una regla. Es el caso más puro de [[Ausencia de alertas no es ausencia de ataque]]: la ausencia de alertas es estructural, no hay nada fiable que alertar.

Vigésimo segundo dominio cerrado sin detección nueva, y el primero donde eso no es un hueco: no hay detección posible, hay prevención. Dos matrices: [[Clickjacking - encuadre - matriz de referencia]] y [[Clickjacking - superposición - matriz de referencia]].

### 2026-08-16 — Dominio Tabnabbing

El siguiente del roadmap. `clase: CWE-1022`, dominio **compacto** del lado del cliente, hermano de clickjacking.

**Primer dominio con una sola matriz, a propósito.** Tabnabbing es genuinamente chico —una mecánica, `window.opener` sin `noopener`—, así que forzar dos matrices sería relleno, contra la ética del vault ("tres líneas > abstracción prematura"). Dos tradecraft por entrega (enlace saliente contra enlace plantado en contenido de usuario) y una matriz que cubre mecánica, sinks, reconocimiento y mitigación. Es la primera vez que un dominio no lleva dos cheatsheets, y es la decisión correcta: el tamaño del contenido manda, no el patrón.

**El eje es la entrega —quién pone el enlace vulnerable—.** El enlace plantado en contenido de usuario es la variante más explotable: almacenada, las víctimas llegan solas, y **pasa los filtros de XSS porque no inyecta script**, solo un enlace legítimo con `target="_blank"` sin `noopener`.

**Segundo dominio de cara azul puramente preventiva, y consolida el patrón.** Con clickjacking, son los dos donde no hay detección fiable —el ataque vive en el navegador de la víctima— y la defensa es una cabecera/atributo: `noopener`, COOP. Junto con [[XSS - DOM-based]], forman el grupo de ataques del lado del cliente puros que el vault venía nombrando: **el servidor es ciego a lo que pasa en el navegador**, y la defensa se corre a lo que el navegador respeta. Refuerza [[Ausencia de alertas no es ausencia de ataque]]: la ausencia de alertas es estructural. La única diferencia con clickjacking: la variante de enlace plantado deja el enlace almacenado como evidencia de la preparación —detección de tipo distinto, no del ataque en vivo—.

Vigésimo tercer dominio cerrado sin detección nueva, el segundo puramente preventivo. Una matriz: [[Tabnabbing - matriz de referencia]].

### 2026-08-16 — Dominio CSV / formula injection

El siguiente del roadmap. `clase: CWE-1236`, dominio **compacto** (una matriz, como tabnabbing).

**El más desplazado del vault.** El atacante escribe la carga en un campo de la aplicación web, pero se ejecuta **en otro programa, en la máquina de otra persona, después** —cuando un administrador exporta a CSV y lo abre en Excel/LibreOffice/Sheets—. No hay sink en el servidor; el sink es la planilla del analista.

**La víctima es un administrador, no un usuario.** El que abre el export descarga el informe —más privilegios, máquina interna—. Es lo que hace peligroso un dominio de nombre inocuo, y va en el informe.

**Eje por capacidad, como SSTI y XSLT.** Exfiltración (`WEBSERVICE`/`IMPORT*` leen el resto de la planilla y la mandan afuera al abrir, sin requisito del cliente) contra ejecución (DDE, que necesita DDE habilitado —raro hoy— y aceptar advertencias). La exfiltración va primero por ser la fiable.

**Una variante nueva del patrón "el servidor es ciego a lo que pasa afuera".** En clickjacking y tabnabbing lo de afuera es el navegador de la víctima; acá es la hoja de cálculo del analista. La diferencia: CSV injection **sí tiene un punto de entrada en el servidor** —el campo se almacena—, así que la firma de entrada es escribible (`=WEBSERVICE`, `=cmd|` no tienen forma legítima), mientras que en los puramente del lado del cliente ni eso. La ejecución por DDE nace `excel.exe → cmd.exe`, detectable en el endpoint pero sin detección escrita para Office en [[MOC - Telemetría de Windows]] — hueco de cobertura, no de fuente.

**Otro sub-patrón del candidato de firma transversal:** el `=` inicial es un metacarácter de estructura en un campo de datos, del mismo grupo que las cuatro hermanas, el Host, el CRLF y el correo, aunque el sink sea una planilla.

Vigésimo cuarto dominio cerrado sin detección nueva. Una matriz: [[CSV - matriz de referencia]].

### 2026-08-16 — Dominio HTTP parameter pollution

El siguiente del roadmap. `clase: CWE-235`, y el **tercer dominio de discrepancia de parseo** con request smuggling y web cache.

**Los tres abusan que dos componentes interpreten lo mismo distinto**: en smuggling, dónde termina la petición; en caché, cómo se normaliza la clave; en HPP, qué valor tiene un parámetro que aparece dos veces. La tabla de cómo resuelve cada marco un duplicado —PHP el último, Tomcat el primero, ASP.NET concatena, Express lista— **es** el dominio.

**Eje por uso de la discrepancia:** bypass (dos capas discrepan, se cuela un valor) contra inyección de parámetro (un `&` agrega parámetros a una URL que la app construye). HPP es sobre todo un **vehículo de evasión** —el sobre para meter SQLi/XSS por un WAF que discrepa con la aplicación—, así que se combina con la matriz de evasión de cada dominio.

**La ironía del dominio, y la lección defensiva:** el WAF —la fuente natural— es justo el que la técnica ciega. Si valida un valor y la app usa otro, el WAF **registra el inocente que validó**, no el malicioso que se ejecutó. La firma —parámetro duplicado con valores discrepantes— es escribible, pero sobre el **log de acceso** (que ve la query entera), no sobre el WAF. La lección: validar después de resolver el duplicado, no antes, y que WAF y app resuelvan igual. Mismo patrón de "la defensa falla cuando dos componentes ven cosas distintas" de request smuggling, a nivel de parámetro.

Vigésimo quinto dominio cerrado sin detección nueva. Una matriz: [[HPP - matriz de referencia]].

### 2026-08-19 — Delegación de Kerberos, y el pivote a AD

Cambio de rumbo pedido: el vault estaba desbalanceado —84 matrices web contra 5 de AD—, así que se abre el lado de AD por el hueco que su propio MOC declaró como "un eje propio de escalada". Antes: **open redirect descartado como dominio** —`CWE-601` ya existe como técnica referenciada desde 12 lugares y sus payloads de bypass viven enteros en [[OAuth redirect_uri - matriz de referencia]]; un MOC propio duplicaría, mismo caso que mass assignment—.

**Delegación es la primera ampliación de AD desde el núcleo.** Técnica paraguas [[T1558 - Steal or Forge Kerberos Tickets]] (el padre de golden/kerberoast/as-rep, más el eje de delegación), tres tradecraft por tipo, una matriz de comandos y una detección azul. Sigue la estructura de AD —clase ATT&CK, eje "qué tenés", ciclo rojo↔azul con telemetría de Windows— y no la de web.

**Los tres tipos son tres formas de impersonar sin robar una contraseña**, ordenadas por lo que hace falta: sin restricciones (admin local en el host + coacción del DC → su TGT → DCSync), restringida (`S4U2Self`/`S4U2Proxy` hacia SPNs permitidos, con el truco de reescribir el servicio del SPN), RBCD (escribir `msDS-AllowedToActOnBehalfOfOtherIdentity` en el destino → `S4U`). RBCD es la que más rinde hoy porque el permiso de escritura sobre una máquina aparece por todos lados en BloodHound.

**La lección azul del eje:** la delegación no forja tickets, los pide legítimos, así que no hay firma criptográfica. Solo RBCD tiene señal escribible —la escritura del atributo es de altísima fidelidad, [[Escritura del atributo de delegación RBCD]] sobre `4662`, análoga a la de DCSync—. Las otras dos se detectan por anomalía de relación (cuenta de alto valor a host con delegación, `S4U` privilegiado) que necesita línea base y queda como hueco declarado. RBCD cierra su ciclo rojo↔azul; las otras dos no.

`huecos` sigue en cero: los tres tradecraft enlazan `4768`/`4769`/`4662`, todos consumidos por detecciones existentes o por la nueva de RBCD.

### 2026-08-19 — La rama sin credencial de AD: LLMNR/NBT-NS + relay NTLM

Segundo paso del pivote a AD. Cierra la rama que faltaba: **el primer punto de apoyo cuando solo hay acceso a la red, sin usuario ni contraseña**. Antes la cadena de AD arrancaba en "una credencial cualquiera"; ahora arranca antes.

Técnica paraguas [[T1557.001 - LLMNR NBT-NS Poisoning and SMB Relay]], dos tradecraft, una matriz, una detección. Dos ramas que se encadenan:

- **Capturar** — Responder envenena las consultas por difusión (LLMNR/NBT-NS) y la víctima manda un NetNTLMv2 que se rompe fuera de línea. Es el primer hash del pentest interno, y la alternativa sin credencial a [[AS-REP roasting]].
- **Retransmitir** — en vez de romper el hash, se reenvía la autenticación a un objetivo sin firma. Relay a LDAP configura RBCD, a SMB da ejecución, a la CA da un certificado (ESC8). No depende de romper nada.

**El relay es el que rinde**, y conecta las dos ampliaciones de AD: relay a LDAP para escribir RBCD es la cadena moderna a admin de dominio, y cae exactamente en la detección [[Escritura del atributo de delegación RBCD]] que se escribió con la delegación —la misma regla, sin saber que el vector fue un relay—.

**Cara azul asimétrica, y estrena un artefacto.** El envenenamiento vive en la red y es difícil de ver; su única ventana es la conexión de la víctima al host del atacante, que estrena [[Sysmon EID 3 - NetworkConnect]] —el primero de los artefactos de red de Sysmon con emisor y consumidor reales, dejando de ser andamiaje— con la detección [[Conexión a host de resolución de nombres no autorizado]] (`forma: correlacion`, fidelidad media, necesita lista blanca de servidores). El relay, en cambio, aterriza en hosts monitoreados —un logon NTLM anómalo, una escritura de RBCD— y converge en detecciones que ya existen.

AD pasa a 7 matrices y 8 detecciones. `huecos` sigue en cero.

### 2026-08-19 — ADCS completo, más allá de ESC1

Tercer paso del pivote a AD. Hasta ahora ADCS era una sola nota (ESC1) y un catálogo apretado dentro de la matriz de persistencia. Se lo extrae a **matriz propia** —[[ADCS - matriz de referencia]], el catálogo `ESC1`–`ESC15` con el comando de cada uno, THEFT y Shadow Credentials— y se agregan dos notas de criterio que completan las familias.

**El eje es dónde vive el fallo:** la plantilla o la CA. [[ADCS - certificado con SAN arbitrario]] (ESC1) ya cubría "la plantilla deja poner el sujeto"; se agregan [[ADCS - plantilla abusable por propósito o ACL]] (ESC2/3/4/13/15 — EKU, agente de inscripción, ACL escribible que se vuelve ESC1, política de emisión, EKUwu) y [[ADCS - abuso de la configuración de la CA]] (ESC6/7/8/11 — la bandera de SAN global, la ACL de la CA, y los endpoints relayables). Un fallo de plantilla afecta una plantilla; un fallo de CA afecta todas.

**ESC8/11 cierran el círculo con el relay.** El relay a la inscripción de la CA —que [[Relay de NTLM]] ya mencionaba— es la cadena que convierte una autenticación de máquina capturada en un certificado de DC, y por eso ADCS y el relay se referencian: coacción del DC → relay a la CA → cert del DC → DCSync.

**Extracción sin duplicar.** La matriz de persistencia dejó de hospedar el catálogo ESC y ahora apunta a [[ADCS - matriz de referencia]]; conserva solo el porqué el certificado es persistencia —sobrevive al cambio de contraseña—. Es la misma regla de no duplicar que descartó open redirect y mass assignment.

**Dos huecos azules declarados:** falta una detección de autenticación por certificado (el `4768` con cert se consume por las reglas de TGT pero ninguna distingue el cert-as-anyone) y un artefacto de la CA (`4886`/`4887`) para ver la emisión, no solo el uso. La señal escribible hoy es la modificación de plantilla/CA sobre `4662` (ESC4/7/13), análoga a RBCD. `huecos` sigue en cero.

### 2026-08-19 — Confianzas entre dominios y bosques

Cuarto y último paso del pivote a AD, y el que **completa la cadena**: desde la delegación y el relay ya se llega a admin de dominio; esto lleva de admin de dominio al **bosque entero**. Con esto la cadena de AD va de "solo acceso a la red" a "control del bosque" sin huecos de eslabón.

Técnica paraguas [[T1134.005 - SID-History Injection]] para la escalada intra-bosque, más [[T1558 - Steal or Forge Kerberos Tickets]] (ya existía) para el cruce inter-bosque. Dos tradecraft, una matriz.

**El principio que ordena el eje, y que queda escrito:** *el límite de seguridad es el bosque, no el dominio*. Dentro de un bosque el filtrado de SID está apagado por defecto, así que comprometer **cualquier** dominio —el más débil, un laboratorio olvidado— permite forjar un ticket con el SID de *Enterprise Admins* de la raíz inyectado y tomar el bosque en dos pasos. No hay que comprometer la raíz; alcanza con el eslabón flojo. [[Escalada intra-bosque por SID History]].

**Entre bosques distintos es otra cosa:** el filtrado de SID sí está activo por defecto y bloquea el SID inyectado, así que el cruce va por la **clave de la confianza** —extraerla y forjar un TGT de referencia inter-reino—, con el alcance limitado por el filtrado salvo mala configuración. [[Movimiento entre bosques por la clave de confianza]]. La distinción intra/inter bosque es el eje del dominio.

**Hueco azul declarado:** ninguna detección distingue el SID de escalada en el PAC ni el ticket inter-reino anómalo —se consumen como golden cualquiera—. La señal en reposo de mayor retorno es auditar el atributo `SIDHistory`: una cuenta con el SID de un grupo privilegiado de otro dominio, sin migración, es la firma del ataque parado. `huecos` sigue en cero.

Con esto **AD queda con su cadena completa** —sin credencial, credencial, admin local, admin de dominio, bosque— y 9 matrices contra las 5 con que arrancó el pivote. El desbalance con web (84 matrices) sigue, pero AD ya cubre el recorrido entero de un ataque real.

### 2026-08-19 — Cerrar los huecos azules de las ampliaciones de AD

Las cuatro ampliaciones de AD (delegación, sin credencial, ADCS, confianzas) dejaron el lado rojo completo y varios huecos azules declarados. Se cierran los dos **más limpios de escribir** —los que anclan en un campo concreto de un artefacto ya modelado— y se dejan declarados los que necesitan línea base o eventos no modelados.

**[[Autenticación por certificado a cuenta privilegiada]]** cierra el hueco de ADCS: el `4768` con información de certificado (PKINIT) marca que alguien se autenticó con un cert, y el filtro por cuenta privilegiada lo vuelve señal —un administrador autenticándose con certificado es raro—. No distingue el cert forjado del legítimo, pero cubre el **uso** de cualquier rama de ADCS, que todas terminan en `certipy auth`.

**[[Impersonación por delegación S4U]]** cierra el hueco de delegación restringida: el `4769` con `Transited Services` no vacío es la marca de S4U2Proxy, y con impersonación de cuenta privilegiada es el abuso. Cubre restringida y RBCD en su fase de uso —RBCD queda **doblemente cubierta**, la escritura del atributo y el uso—.

**Lo que queda declarado**, porque no ancla en un campo sino en una relación con línea base o en un evento no modelado: la delegación **sin restricciones** (cuenta de alto valor a host con `TRUSTED_FOR_DELEGATION`), el **abuso de confianza** (`SIDHistory` en el PAC, o auditar el atributo en reposo), y la **emisión** de certificados (`4886`/`4887` de la CA, sin artefacto).

AD pasa a **10 detecciones**. `sin-probar` da "todas fueron atacadas" y `huecos` sigue en cero: cada detección tiene su tradecraft que la dispara, y cada artefacto rojo tiene quién lo consuma. El ciclo rojo↔azul de AD queda cerrado salvo los tres huecos declarados, que son de instrumentación o de línea base, no de contenido.

### 2026-08-19 — El artefacto de la CA y la detección de emisión de ADCS

El tercero de los huecos azules de AD, y el más limpio de los que quedaban: en vez de una regla de línea base, es **modelar un artefacto nuevo** y escribir su detección.

**[[Windows 4887 - Certificate Services issued]]** es el registro operativo de la CA —la emisión de cada certificado—, y la única fuente que ve el certificado **al nacer**, antes de que se lo use. Su campo clave es el `SubjectAltName` pedido: en ESC1 y ESC6 el atacante pone ahí el UPN de un administrador, y queda registrado junto a la cuenta real que lo pidió.

**[[Certificado emitido con sujeto ajeno al solicitante]]** ancla en esa discrepancia —SAN ≠ solicitante— y es la detección de ADCS de **mayor fidelidad y la más temprana**: [[Autenticación por certificado a cuenta privilegiada]] ve el uso del cert (tardío), esta lo ve en la emisión, con la evidencia del abuso en el propio evento. Con las dos, ADCS queda cubierto en emisión y uso.

**El requisito es el mismo punto ciego de siempre:** la auditoría de AD CS no viene encendida —`certutil -setreg CA\AuditFilter 127`—, igual que el `4662` de DCSync necesita la auditoría sobre el objeto raíz. Sin ella el `4887` no existe y la emisión es invisible. Es otro caso de [[Ausencia de alertas no es ausencia de ataque]], y está escrito en un callout de la detección.

AD pasa a **15 artefactos de Windows y 11 detecciones**. `huecos` en cero, `sin-probar` "todas fueron atacadas". Quedan dos huecos azules, los dos de línea base y no de campo: delegación sin restricciones y abuso de confianza (`SIDHistory`).

### 2026-08-19 — Delegación sin restricciones detectada; queda un solo hueco azul

Penúltimo hueco azul de AD, cerrado. [[Cuenta de alto valor autenticándose a host con delegación]] ancla en el `4624` como **intersección de dos listas de activos** —los hosts con `TRUSTED_FOR_DELEGATION` y las cuentas sensibles—: un DC no tiene razón para autenticarse a un servidor de aplicación cualquiera, y que lo haga contra uno que acumula TGT es la coacción de [[Delegación sin restricciones]] en curso. Es escribible sobre un artefacto ya modelado, con la salvedad de que la fidelidad depende del inventario, no de un campo del evento.

**Queda un único hueco azul en AD, y está bien diagnosticado por qué no se cierra con una regla:** la escalada por SID History del vault inyecta el SID en el **PAC de un ticket forjado**, no en el atributo, así que no dispara el evento `4765` ("SID History agregado") y solo la cubre en parte la detección de golden. Cerrarlo de verdad no es calibrar una regla sino **agregar una técnica roja nueva** —la persistencia por escritura del atributo `SIDHistory` (DSInternals/mimikatz), que sí emite `4765`— más su artefacto y su detección. Queda declarado con ese diagnóstico, no como "falta una regla".

Con esto AD tiene **12 detecciones** y su ciclo rojo↔azul cerrado salvo ese hueco de técnica. `huecos` en cero, `sin-probar` "todas fueron atacadas", `higiene` limpio. El pivote a AD —cuatro ampliaciones rojas y siete detecciones azules nuevas— deja el dominio con el recorrido completo de un ataque real y su contracara defensiva.

### 2026-08-19 — SID History por sus dos caras: el ciclo rojo↔azul de AD, cerrado

El último hueco azul de AD, cerrado del modo correcto: no forzando una regla sobre la escalada por ticket forjado, sino **agregando la técnica roja que faltaba** —la persistencia por escritura del atributo—, que sí deja firma.

**[[Persistencia por SID History]]** escribe el atributo `SIDHistory` de una cuenta con el SID de *Domain Admins*/*Enterprise Admins*: la cuenta queda como **miembro silencioso** del grupo, sin aparecer en las membresías, y sobrevive a la rotación de credenciales. Es persistencia más limpia que agregar la cuenta al grupo o que el golden ticket. La escritura deja el nuevo artefacto [[Windows 4765 - SID History added]], y [[SID History agregado a una cuenta]] ancla en el `SourceSid`: un SID administrativo agregado a una cuenta común, fuera de una migración, es firma casi inequívoca —de las de mayor fidelidad de AD, con la de DCSync y RBCD—.

**La distinción que quedó escrita en la técnica paraguas:** SID History se inyecta de dos formas con huella opuesta. En el **ticket** ([[Escalada intra-bosque por SID History]]) el SID va en el PAC de un ticket forjado, no toca el directorio, y no deja firma de escritura —es un límite de la técnica, no un hueco—. En el **atributo** (la persistencia) sí deja el `4765`. Una es escalada de un momento, la otra persistencia duradera; una se ve en la escritura, la otra no.

**Con esto el ciclo rojo↔azul de AD queda cerrado.** Cada rama roja tiene su artefacto y, salvo el ticket forjado que por diseño no deja escritura, su detección. AD: 18 tradecraft, 16 artefactos de Windows, 13 detecciones. `huecos` en cero, `sin-probar` "todas fueron atacadas", `higiene` limpio.

El pivote a AD completo, en cinco pasos: delegación · rama sin credencial (LLMNR/relay) · ADCS completo · confianzas · y el cierre de los huecos azules. AD pasó de un núcleo de 8 técnicas y 5 matrices a la cadena entera de un ataque real —de "solo red" al bosque— con su contracara defensiva. El desbalance de matrices con web (84 contra 9) queda, pero AD ya cubre el recorrido completo, que era el objetivo del pivote.

### 2026-08-23 — AD partido en nueve MOCs por fase; Inicio por familias; tablas anchas saldadas

Tres cambios de estructura, disparados por un problema de render: tablas más anchas que la ventana de nvim se ven mal, y ningún plugin reflota una tabla —es límite del terminal—. El arreglo real es de contenido.

- **La tabla Cara azul del MOC de AD** pasó de 315 a <120 cols de render: la columna *Firma* en prosa duplicaba el nombre de la nota de detección, así que se sacó (la firma vive en cada detección) y los artefactos se aliasearon a su EID (`[[Windows 4624…|4624]]`). Columnas nuevas: `Técnica | Emite | Detección`.
- **Inicio por familias.** Los 34 MOCs web eran una lista plana; ahora cuelgan de un `### Web` con seis familias por **mecanismo** (inyección · identidad y acceso · el servidor trae · cliente/navegador · parseo y cabeceras · lógica y estado), orden clásico→avanzado. `### Active Directory` y `### Azul` quedan como paraguas paralelos. No hay nota-taxonomía: la agrupación vive en Inicio.
- **AD partido en nueve MOCs por fase**, 1:1 con las nueve matrices, para quedar paralelo a la granularidad de web (un MOC por unidad coherente). [[MOC - Active Directory]] pasa a **hub**: conserva el árbol maestro *lo que tenés → qué se abre* y la bisagra roja↔azul (ambos transversales), e indexa las fases. Cada fase —envenenamiento y relay, enumeración, roasting, volcado, movimiento lateral, delegaciones, ADCS, persistencia, confianzas— es un MOC con su árbol, su matriz como cheatsheet y su cara azul. De paso, la tabla Cheatsheets del hub (157 cols) se volvió lista.

**Por qué el hub sobrevive y no se reparte:** el árbol *lo que tenés* cruza todas las fases —es la decisión que define el dominio— y la tabla Cara azul es la bisagra completa. Repartirlos rompería el mapa. Web no tiene hub porque sus clases son ortogonales; AD sí lo necesita porque es una sola kill chain.

Vault: 427 notas (9 MOCs nuevos). `higiene` exit 0, `huecos` cero, ningún alias duplicado, todo MOC indexado en Inicio.

### 2026-08-24 — Cheatsheets de MOC: tabla → lista, en los 36

Extensión del criterio de la entrada anterior a todo el vault. La sección *Cheatsheets* de cada MOC era una tabla `Matriz | Cubre` cuya columna de descripción la hacía desbordar (155-176 cols de render). Se convirtieron las **36** a lista (`- [[matriz]] — cubre…`): sin ancho de columna que exceda la ventana, y **presentación uniforme** con el hub de AD, que ya era lista. 91 filas convertidas, cero con `|` interno.

**Convención que queda fijada:** la sección *Cheatsheets* de un MOC se escribe como **lista**, no como tabla. Una tabla de dos columnas cuya segunda columna es prosa siempre desborda; la lista envuelve como párrafo.

Las tablas *Cara azul* de los MOCs web (5 quedan en 141-162) **no** se tocaron: a diferencia de la de AD —donde la columna *Firma* duplicaba el nombre de la detección—, acá la *Firma* es contenido real y la telemetría no tiene alias corto natural. Achicarlas sería perder contenido. `<leader>uw` las cubre. También se recortó la fila web de la tabla de estado de este archivo, que enumeraba los 34 dominios inline (640 cols) — la lista vive en la bitácora y en [[Inicio]].

### 2026-08-28 — La teoría entra al vault: `050-teoria/` y la segunda regla de filtro

Con web prácticamente agotado y AD cerrado, el eje que quedaba sin abrir es el de abajo: **lo que los ataques presuponen y ninguna nota explica**. Treinta y cuatro dominios web escritos y ninguno decía qué es `Transfer-Encoding`.

**Carpeta y tipo nuevos: `050-teoria/`, `tipo: teoria`.** Numerada por debajo de `100-notas/` porque es upstream de todo. Se evaluó meterla en `100-notas/` y se descartó por dos razones: las nueve notas de ahí son **principios propios** en frase declarativa —otro género que una descripción de un sistema externo—, y el volumen las enterraría (HTTP solo son ~14 notas; con TLS, DNS, Kerberos, LDAP y el DOM son cientos). También se descartó `450-superficies/`: eso es producto con superficie de ataque y telemetría propia, y HTTP no emite logs.

**La decisión de fondo: la teoría reprueba la regla de filtro.** "Cuándo elijo esto en vez de la alternativa" no aplica a una pieza de un protocolo. Sin una segunda regla igual de filosa, la carpeta degenera en una copia de MDN en seis meses. La regla que queda escrita en [[Estructura del vault]] es **¿qué ataque deja de tener sentido si no sabés esto?**, y no se queda en retórica: se declara en `habilita:`, obligatorio y no vacío, verificado por `higiene`.

**La dirección del enlace es lo que hace barata la decisión.** `habilita:` va de teoría hacia ataque, nunca al revés. Si `600-tradecraft/` hubiera recibido un campo `teoria:`, cada pieza nueva de HTTP obligaría a editar decenas de notas; así, agregar teoría cuesta exactamente una nota y los backlinks dan el reverso. Copia la forma de `telemetria:` pero **no es una tercera bisagra**: las bisagras unen rojo con azul, esto es una dependencia de abajo hacia arriba.

**Piloto: HTTP, 3 de 14.** [[MOC - HTTP]] con el árbol *qué pieza estoy mirando*, el orden de aprendizaje por dependencia y —la sección que lo salva de ser un índice de tutorial— **qué ataque habilita cada pieza**, que mapea las 14 contra los MOCs ya escritos. Escritas [[HTTP - delimitación del cuerpo]], [[HTTP - el modelo de conexión]] y [[HTTP - el modelo de caché]]: las tres de las que cuelga smuggling, cache y races. Las once restantes quedan enlazadas y vacías, como roadmap explícito.

`Inicio` estrena la familia **Fundamentos**, arriba de Web. Nueva plantilla, `consultas.py` con el check de teoría huérfana (verificado con una nota de prueba), y `higiene` en exit 0 sobre 431 notas.

### 2026-09-01 — ARP, ICMP y el mapa de red: la teoría deja de ser sólo web

Tres notas de red (ARP, ICMP, TCP) y el mapa que las ordena. Lo que se aprendió abriendo la segunda familia de teoría:

**La regla de admisión funciona y ya rechazó cosas.** ICMP como canal encubierto —túneles y exfiltración sobre `echo`— quedó **sin escribir** porque no hay tradecraft en el vault que lo consuma; lo mismo con `SYN` flood en TCP, que además es DoS y no acceso. Las dos exclusiones quedaron escritas en su nota con el motivo, así que son roadmap y no olvido. Es la primera vez que `habilita:` decide qué *no* se escribe, que era exactamente el punto.

**Los consumidores que justificaron cada nota:** ARP por el `requisitos: acceso-a-la-red-en-el-mismo-dominio-de-difusión` de [[Envenenamiento de resolución de nombres]] —esa línea no significa nada sin saber qué delimita un segmento, y LLMNR es ARP con nombres—; ICMP por la ternaria del escaneo de [[SSRF - escaneo de la red interna]], donde *rápido con error* contra *lento y mudo* es el único bit por petición del canal ciego.

**Se abre [[MOC - Red]] con tres notas, y TCP sigue sin MOC.** No es contradictorio: la unidad de un mapa es el dominio, no el protocolo. Tres protocolos de tres capas distintas ya forman un árbol de decisión real —*¿qué capa contesta?*— mientras que TCP solo, con una pieza escrita, daría un árbol de una rama. Cuando TCP sume ventana, cierre y fragmentación se separa, y `MOC - Red` lo enlaza como hermano.

**El hueco que destapó:** las tres capas comparten un punto ciego y no es de configuración. La telemetría de endpoint del vault arranca por encima de ellas — [[Sysmon EID 3 - NetworkConnect]] ve la conexión, no el ARP que la desvió ni el ICMP que explica los cien fallos. Cubrirlas pide artefactos que `550-telemetria/` no modela: flow logs, conntrack, DAI del switch. Es deuda de telemetría, no de detecciones, y queda anotada en la cara azul del mapa.

### 2026-09-01 — Reconocimiento de red: el dominio que faltaba, y la herramienta que no manda

Se pidió "una nota de nmap" y la regla 6 ya tenía decidido dónde va —`400-entidades/`, nunca una carpeta—. Lo que la pregunta destapó es otra cosa: **nmap no tenía a qué apuntar**. `400-entidades/sqlmap.md` es corta porque enlaza cinco notas de canal de SQLi que existen; con 143 notas de tradecraft y cero sobre reconocimiento, la nota de nmap habría sido un cheatsheet con frontmatter.

Así que se abrió el dominio entero, y el reparto siguió las reglas que ya estaban escritas: la herramienta a entidad, la sintaxis a matriz, **el criterio a tradecraft** y el porqué protocolar a teoría.

**El eje raíz es el sondeo**, y las cinco notas son valores suyos y de dos ejes más (alcance, profundidad). El sigilo —velocidad, fragmentación, señuelos— quedó en matriz por ortogonal: cualquier sondeo se puede hacer lento, así que no es una decisión distinta sino un parámetro de todas.

**Tres cosas que el dominio dejó escritas y que valen más que las notas:**

- **`SYN` no es sigiloso, es preciso.** La fama de *half-open* viene de cuando lo único que registraba conexiones era la aplicación. Se elige por rápido y exacto.
- **En UDP, apurarse corrompe el resultado.** La limitación de tasa de ICMP hace que los puertos cerrados dejen de contestar y empiecen a parecer abiertos. Es el único sondeo del vault donde la velocidad no sólo hace ruido: miente.
- **La asimetría que ordena la cara azul.** El escaneo se ve mucho mejor en el que escanea que en el escaneado: un sondeo `SYN` no completa el handshake, no llega a ninguna aplicación y no hay log de servicio. Por eso [[Abanico de conexiones fallidas desde un host]] mira el tráfico saliente del host que corre la herramienta, y por eso es `forma: agregado` con dos umbrales —cardinalidad de destinos **y** proporción de fallos—: el primero solo no separa un escáner de un navegador.

**La pieza de teoría que faltaba** es [[TCP - respuestas a segmentos inesperados]]: la tabla de qué responde cada estado a cada bandera. De ahí sale *cada* tipo de sondeo, incluida la inversión de los FIN/NULL/Xmas —silencio es abierto— y su modo de falla, que es el peor posible: contra pilas que responden `RST` con el puerto abierto, todo aparece cerrado y nada en la salida avisa que la premisa no se cumple.

`huecos` sigue en cero: el ciclo rojo↔azul del dominio cerró con la telemetría que ya existía. Lo que **no** cerró, y queda anotado en el MOC, es el escaneo desde fuera del parque instrumentado y el barrido ARP: no falta la regla, falta la fuente.

### 2026-09-05 — Transferencia de archivos: primer dominio de post-explotación

Dominio nuevo y **transversal** — se usa tras un RCE web y dentro de un compromiso de AD, así que no cuelga de web ni de AD, ni de [[MOC - Red]] (que es teoría, no ataque). Abre una sección propia en [[Inicio]]: **Post-explotación**.

**Los ejes que se fijaron** (brainstorming antes de escribir, como manda el modelo): **dirección** (ingress / exfiltración) y **restricción del canal** (abierto HTTP/SMB/FTP / encubierto DNS/ICMP). Lo que se descartó como eje y se mandó a matriz: el protocolo puntual, el LOLBin disponible y el OS — cambian sintaxis, no decisión. El precedente del vault (motor de BD, shell, formato serializado) ya decía dónde va cada cosa.

**Notas:** 2 técnicas ([[T1105 - Ingress Tool Transfer]], [[T1048 - Exfiltration Over Alternative Protocol]]), 3 tradecraft ([[Traer herramientas al objetivo]], [[Exfiltración por canal abierto]], [[Exfiltración por canal encubierto]]), 2 matrices (transferencia y exfiltración, por sistema), y [[MOC - Transferencia de archivos]].

**Cara azul, dos lecciones que el dominio deja escritas.** El ingress se detecta por **firma** —una utilidad del sistema con una URL en la línea de comando—, y se creó [[Descarga de herramienta por utilidad del sistema]] sobre [[Sysmon EID 1 - ProcessCreate]]. La exfiltración abierta **no** se detecta por firma: es tráfico legítimo, solo la delata la línea base de destino/volumen que el vault no modela. Y la exfil por DNS es la excepción donde la firma azul rinde: cerró ciclo con [[Exfiltración por subdominios de alta entropía]], que ya existía y ahora también apunta a `T1048`.

**Huecos declarados, no escondidos:** exfil abierta sin detección propia (falta flow logs), e ICMP sin artefacto en `550-telemetria/`. Pivoting/túneles y C2 quedan como vecinos sin abrir, con lugar reservado en la sección.

`higiene` exit 0, `huecos` cero.

### 2026-09-06 — SMB entra por la capa correcta: teoría y superficie, no un dominio nuevo

SMB no es una clase de vulnerabilidad sino un **protocolo + servicio**, y sus ataques —relay, enum por sesión nula, exec lateral— **ya viven en AD**. Recrearlos habría duplicado (rompe las reglas 2 y 6). El hueco real era la capa de abajo: MOC-HTTP listaba "SMB sin abrir" y no había superficie.

Se llenó esa capa y solo esa: dos notas de teoría —[[SMB - dialectos y firma]] (la negociación que decide el relay) y [[SMB - sesión nula e IPC$]] (la superficie anónima y el canal RPC)— y la superficie [[SMB]]. Los ataques quedan donde estaban, ahora con la teoría que los explica enlazada: [[Relay de NTLM]] apunta a la nota de firma, que es su precondición exacta.

`habilita:` de las dos piezas apunta a los ataques que dependen de ellas —relay y transferencia—, la regla de admisión de la teoría. Decisión de alcance registrada: **no** se abrió MOC - SMB ni tradecraft de ataque nuevo (EternalBlue, caza de shares, coerción) — quedan como pendiente si se quiere, pero SMB como clase de vuln sería el error de organizar por servicio en vez de por eje.

Se sumó además [[SMB - matriz de referencia]]: el cheatsheet de `nxc`/`smbclient`/`smbmap`/`rpcclient`. Organizado **por tarea** en grid (fila = tarea, columnas = las cuatro herramientas), por preferencia del usuario, aceptando cuadros anchos —con aviso en la nota y `<leader>uw`—. Descartadas una nota por comando (la sintaxis va a matriz, no a notas) y una sección por herramienta (no dejaría comparar una tarea entre las cuatro). La excepción a la convención "no tablas anchas" es deliberada y está anotada. Las herramientas como entidad (regla 6) quedan pendientes, como el resto de las que el vault menciona en texto plano.

`higiene` exit 0, `huecos` cero.

### 2026-09-06 — DNS: se cierra el hueco de teoría de mayor deuda

[[MOC - Red]] declaraba DNS como "el que más deuda tiene — ninguna nota explica la resolución recursiva". Se cerró con [[DNS - resolución recursiva]]: la cadena stub → recursivo → raíz → TLD → autoritativo, y por qué esa obediencia del recursivo **es** el canal de exfil. Su `habilita:` apunta a [[Exfiltración por canal encubierto]], que ahora tiene su teoría enlazada —la que faltaba—.

Del lado ofensivo, [[DNS - matriz de referencia]] (dominio/red): `dig`/`host`/`nslookup` en grid, registros que importan (incluido `SRV` para ubicar DC), transferencia de zona (AXFR), fuerza bruta de subdominios, y la config de BIND con `allow-transfer`/`recursion`. Indexada en [[MOC - Reconocimiento de red]].

Sin MOC ni superficie propios: las decisiones de DNS ya viven repartidas —recon en Reconocimiento, exfil en Transferencia—, y un MOC sería una lista, no un árbol. Queda sin abrir la cara de caché/envenenamiento y DNSSEC.

`higiene` exit 0.

### 2026-09-27 — Dominio Shells: se saca la reverse shell de adentro de command injection

Segundo dominio de **post-explotación**, hermano de Transferencia de archivos. El conocimiento de shells estaba atrapado y **duplicado** dentro de command injection ([[Command injection impacto - matriz de referencia]] §2/§3) y de [[Webshells - matriz de referencia]], cuando una reverse shell se necesita igual tras file upload, deserialización, SSTI→RCE o una credencial. Se extrajo como dominio transversal propio.

**Ejes fijados** (brainstorming antes de escribir): **dirección de conexión** (reverse / bind / sin socket) y **origen del payload** (one-liner nativo / binario generado con msfvenom, y dentro de éste staged / stageless). A matriz —cambian sintaxis, no decisión—: el lenguaje del one-liner, la plataforma, y la estabilización a TTY (que además no es un "en vez de", es un paso).

**Refinamiento sobre el diseño aprobado:** las dos decisiones de payload (nativo/generado, staged/stageless) **no** se escribieron como tradecraft — piden `opsec`/`probado`/`contexto` y son decisiones, no variantes que se ejecutan. Viven en el árbol del [[MOC - Shells]] (regla 8: el MOC *es* procedimiento de decisión) + [[msfvenom - matriz de referencia]]. El tradecraft de payload quedó como una variante real: [[Payload generado con msfvenom]].

**Notas:** 1 técnica paraguas ([[T1059 - Command and Scripting Interpreter]], la primera con `tacticas: [execution]`), 3 tradecraft ([[Shell - conexión reversa]], [[Shell - conexión bind]], [[Payload generado con msfvenom]]), 1 entidad ([[metasploit]] — msfvenom/msfconsole/Meterpreter), 3 matrices ([[Reverse y bind shells - matriz de referencia]], [[Estabilización de shell - matriz de referencia]], [[msfvenom - matriz de referencia]]) y [[MOC - Shells]]. Matrices en **grid** por preferencia del usuario (cuadros anchos con aviso y `<leader>uw`), con las tuberías escapadas `\|` para no romper la tabla.

**Dedup (regla 6):** las reverse shells y la estabilización de las matrices de command injection y webshells se reemplazaron por punteros a las matrices nuevas — una sola copia que se corrige en un lado. [[Command injection - a shell interactiva]] queda como la vista específica de CI y enlaza al dominio general.

**Cara azul sin telemetría nueva:** reverse reusa [[Sysmon EID 3 - NetworkConnect]] + [[Proceso hijo del servidor web]], que ya tienen consumidor azul. **Huecos declarados, no escondidos:** el puerto en escucha del bind shell no tiene telemetría (mismo hueco de red que Transferencia y Reconocimiento), la reverse no-web genérica no tiene detección propia, y Meterpreter en memoria migra a process injection (`T1055`, sin abrir) sobre EID 7/8 que ninguna detección consume.

`higiene` exit 0, `huecos` cero.

### 2026-09-27 — MOC - Web como hub, e indexación transitiva en higiene

Inicio linkeaba los 34 MOCs de web planos; con el tiempo no escala. Se creó [[MOC - Explotación web]] como **hub** —espejo de [[MOC - Active Directory]]—: árbol de triage *dónde falla la app* que enruta a las seis familias (inyección, identidad, el servidor trae/incluye, cliente, discrepancia de parseo, lógica), más una rama de **reconocimiento de la superficie web** (crawling, fingerprint, fuzzing de subdominios) que antes no tenía casa. La filosofía "web se organiza por mecanismo, no por nombre" migró del cuerpo de Inicio al hub.

**Cambio de infra en `consultas.py higiene`:** la regla "todo MOC debe estar en Inicio.md" asumía un Inicio plano y rompía con cualquier hub. Ahora la indexación es **transitiva**: un MOC cuenta si Inicio lo cita **o** lo cita otro MOC alcanzable (BFS sobre enlaces MOC→MOC, resueltos por nombre o alias). Esto habilita la jerarquía Inicio → hub → MOC de dominio → notas sin listar cada dominio en Inicio.

**Principio que queda fijado:** un MOC es una **vista**, no un contenedor exclusivo —una nota puede vivir en varias—; y una sección de Inicio se colapsa en un hub-MOC cuando pasa de ~6 hijos. Web y AD ya son hubs; el resto (fundamentos, recon, post-ex) son encabezados con pocos MOCs hasta que crezcan.

**Pendiente, decidido dejar para después:** la **reorganización del nivel superior de Inicio**. Se descartó anidar por fase (una superficie cruza todas las fases → duplicaría el hub) y anidar por un `MOC - Post-explotación` wrapper (embolsa cosas heterogéneas sin un árbol común). El eje de anidación será la **superficie**; la fase, orden interno. Falta cerrar cómo quedan las categorías top (superficies vs transversal), y sacar Azul de Inicio. Hasta entonces, la sección Web de Inicio mantiene la lista plana con un aviso de transitoria, ya indexada dentro del hub. La actualización de [[Estructura del vault]] con el patrón de hubs va con esa decisión.

`higiene` exit 0.

### 2026-09-27 — Inicio pasa a capa de fases; los hubs quedan como vista por dominio

Se cerró la reorganización que la entrada anterior dejó pendiente. **Inicio lista solo MOCs de fase**, en orden de recorrido del engagement: [[MOC - Reconocimiento]], [[MOC - Explotación]], [[MOC - Post-explotación]], [[MOC - Movimiento lateral]], [[MOC - Persistencia]], [[MOC - Procedimientos]]. Cada fase es un router por superficie/necesidad hacia los MOCs de dominio.

**Cómo se resolvió la tensión fase vs superficie.** Una superficie cruza todas las fases (web tiene recon y explotación; AD es una kill-chain entera), así que anidar por fase obligaría a duplicar o partir los hubs. La decisión: **un MOC es una vista, no un contenedor exclusivo** — un dominio puede aparecer en varias fases sin problema. Así, [[MOC - Explotación web]] figura en Reconocimiento (su rama de mapeo) y en Explotación; los MOCs de fase de AD figuran en la fase que corresponde y también dentro de [[MOC - Active Directory]], que sigue existiendo como "la cadena contada entera". Los hubs de superficie sobreviven como vista por dominio; las fases son la vista por recorrido.

**Fundamentos y Azul salen de Inicio.** No son fases. La teoría ([[MOC - Red]], [[MOC - HTTP]]) y la cara azul ([[MOC - Fundamentos de detección]], [[MOC - Telemetría de Windows]]) se llegan transitivamente desde los dominios que las usan — Reconocimiento enlaza `MOC - Red`, Web enlaza `MOC - HTTP`, y el hub de AD enlaza las dos de azul.

**Notas:** 6 MOCs de fase nuevos (`dominio: fase`, `tags: [fase]`). Movimiento lateral y Persistencia hoy son casi solo AD: se escribieron como **routers livianos** que enlazan a los MOCs de AD **sin reproducir su árbol** (evita duplicación; regla 6), con el hueco de "lateral/persistencia no-AD" declarado. Procedimientos es un índice naciente (un solo runbook), marcado como tal.

**Regla de escala fijada:** Inicio no crece — nuevas superficies entran bajo la fase que las usa; nuevas fases son excepción. La indexación transitiva de `higiene` (entrada anterior) es lo que lo permite: los ~50 MOCs de dominio ya no se listan en Inicio, se alcanzan por BFS desde las seis fases. Documentado en [[Estructura del vault]].

`higiene` exit 0, `huecos` cero.

### 2026-09-27 — MOC - Servicios de red: el directorio puerto → protocolo → matriz

Faltaba el mapa que junta **todos los servicios/protocolos** que se enumeran tras el escaneo. Se creó [[MOC - Servicios de red]]: tabla por categoría (compartición de archivos, correo, bases de datos, acceso remoto, nombres/directorio, gestión de hardware) con puerto, qué rinde cada uno y su matriz — 17 servicios (SMB, FTP, NFS, rsync, SMTP, IMAP/POP3, MySQL, MSSQL, Oracle, SSH, RDP, WinRM, WMI, R-services, DNS, SNMP, IPMI). Es exactamente la tabla puerto→servicio que [[Estructura del vault]] declara que **no** debe vivir en la matriz de un escáner: ahora tiene casa.

**Dedup:** el catálogo de servicios estaba listado plano dentro de [[MOC - Reconocimiento de red]], mezclado con los escáneres. Se reemplazó por un puntero al MOC nuevo; en recon quedan solo los escáneres (Sondeos, Nmap, Rustscan, Masscan) y el recon web/pasivo. No va en Inicio —no es fase—: se llega desde [[MOC - Reconocimiento]].

`higiene` exit 0.

### 2026-09-27 — Split de MOC - Web: explotación y reconocimiento por separado

El hub `MOC - Web` mezclaba dos fases: una sección de reconocimiento y mapeo, y el grueso —las seis familias de explotación—. Se partió por fase: la parte de recon salió a [[MOC - Reconocimiento web]] (footprinting, subdominios, fingerprint, crawling, rutas sensibles, con su propio árbol pasivo→activo), y el resto quedó como [[MOC - Explotación web]] (el árbol *dónde falla la app* + las 34 familias). Ya no hay un único "MOC - Web".

Encaja con el Inicio por fases: [[MOC - Reconocimiento]] enruta a [[MOC - Reconocimiento web]], [[MOC - Explotación]] a [[MOC - Explotación web]]. Referencias actualizadas en las dos fases, en [[Inicio]] y en [[Estructura del vault]]. Es el primer split de una serie —hay más MOCs que se van a dividir por fase—.

**Decisión de alcance:** los MOCs de la capa nueva (fases, splits, [[MOC - Shells]], [[MOC - Servicios de red]]) van **rojo-only por ahora** — sin sección "Cara azul" ni split rojo/azul. Se les quitó lo que se había escrito. Los MOCs de dominio viejos conservan su cara azul; la fusión con azul de esta capa se hace cuando corresponda, no ahora.

`higiene` exit 0.

### 2026-09-27 — Fase Pre-explotación (weaponización), tomada de una estructura de referencia

Se sumó [[MOC - Pre-explotación]] entre Reconocimiento y Explotación, a partir de una estructura de notas de referencia (rojo puro, por fases) que el usuario tomó como base. Le da un significado concreto a "pre-explotación" —el término que antes se había descartado por difuso—: **weaponización**, preparar el arsenal antes de disparar. Enruta a [[MOC - Shells]] (qué shell recibir) y a la generación de payloads ([[msfvenom - matriz de referencia]], [[Payload generado con msfvenom]]).

**MOC - Shells no se movió ni se borró** — es una vista: [[MOC - Pre-explotación]] decide *cuál* shell preparar, [[MOC - Post-explotación]] *opera* la sesión ya viva. Se reencuadró Post-explotación siguiendo el ejemplo: deja de ser "la sesión" y pasa a ser operar el foothold (estabilizar, **escalar privilegios**, credenciales, transferencia). El privesc local Linux/Windows queda declarado como el hueco más grande.

**Del ejemplo se copió lo útil y se descartó lo que rompe reglas:** se adoptó el corte por fases y "shells/payloads = pre-explotación"; se **rechazó** organizar web por producto (WordPress/Drupal — anti-patrón de organizar por herramienta) y las secciones "Tools" por fase (las herramientas son entidades en `400-entidades/`, no una sección). Huecos que el ejemplo confirma como forma-objetivo: privesc Linux/Windows, acceso inicial client-side, pivoting/tunneling en movimiento lateral, y Procedimientos como playbooks de punta a punta. **Todo 100% rojo, y sigue así.**

`higiene` exit 0.

### 2026-12-07 — Notas de fuente de PortSwigger como walkthrough por módulo

Se fijó la forma de las notas de `200-fuentes/` de la Web Security Academy: **una nota por módulo** (`@portswigger-<módulo>-labs`), no una por lab ni una monolítica de "respuestas". Cada lab es una sección con `^block-id` y un callout `[!example]-` plegable (pasos + payload + línea `Aísla:` que enlaza al tradecraft/matriz del eje). Así la nota se lee de corrido sin spoilear y cada lab se cita individual (`[[@portswigger-xxe-labs#^dtd-local]]`).

Por qué acá y no en tradecraft/matriz: un walkthrough es literatura (`200-fuentes/`), donde los pasos concretos están permitidos; el criterio de *cuándo elijo esto* sigue en el MOC. El payload de un lab no caduca (el lab es fijo), así que copiarlo no viola la regla de perecibilidad del rojo.

29 notas cubriendo los ~25 módulos con labs. Los módulos expert (request smuggling, web cache poisoning, deserialización con gadget chains, prototype pollution servidor, OAuth OpenID, JWT algorithm confusion) llevan los pasos inexactos marcados con `[!warning] verificar`: son de memoria, byte-sensibles, y se confirman resolviendo el lab. Los `Aísla:` apuntan a muchas notas de tradecraft aún no escritas (enlaces naranjas), que es el backlog de destilación. `web-llm` queda sin MOC: dominio nuevo, modelar ejes antes de escribir (`brainstorming`).

El cierre del ciclo es poner `probado:` a fecha real y `contexto: portswigger-academy` en la variante correspondiente cuando el lab se resuelve de verdad — [[Validación de tradecraft en laboratorio]]. PortSwigger es el laboratorio más barato para las variantes web, como AD/Windows lo son para las suyas.

`higiene` exit 0.

### 2026-12-19 — Writeups de máquinas (HTB) como nota índice en 200-fuentes

Se fijó dónde van las **resoluciones de máquinas**: nota índice del writeup en `200-fuentes/`, prefijo `@htb-<nombre>`, `formato: máquina`. No es decisión nueva — la formaliza el anti-patrón "una nota por máquina de HTB" de [[Estructura del vault]]: un box da 3-6 zettels atómicos **+ una nota índice**, nunca un monolito. El writeup enlaza las técnicas a su nota (`Técnica:`) en vez de recopiarlas (regla 6), igual que los `Aísla:` de PortSwigger. Cada fase lleva `^block-id` para que un zettel futuro pueda citarla.

Primera: [[@htb-twomillion]] (web → root). Enlaza a [[Control de acceso - mass assignment]], [[MOC - Command injection]], [[Búsqueda de credenciales en Linux - matriz de referencia]]. Deja dos candidatos marcados: zettel de `CVE-2023-0386` (OverlayFS, enlace naranja) y una matriz de descubrimiento de API por capas de codificación. El CVE de kernel va con `[!warning] verificar`.

**`leido:`** en una nota de máquina = fecha en que **la resolví yo** (vacío si solo la adapté de una fuente). Reusa el campo del esquema `fuente` como señal de "la corrí", que es la precondición para poner `probado:` real en las técnicas que el box alimenta — sin inventar metadata nueva. Un box con `leido:` en fecha es candidato directo al ciclo [[Validación de tradecraft en laboratorio]].

`higiene` exit 0.

### 2026-12-24 — Checklists de pentest como procedimiento, no como MOC

Se fijó dónde van los **checklists de "no olvidarme nada"**: `700-procedimientos/`, no `300-mapas/`. La distinción es de función, no de tema: el MOC es un **árbol de decisión** ("dado este síntoma, andá a esta familia") y sirve para navegar y enseñar; el checklist es un **rastreador de cobertura** ("¿revisé esta superficie?") y sirve para no olvidarse en engagement. Son ejes distintos de la misma materia, así que coexisten sin duplicar: el checklist **enlaza** al MOC/matriz donde vive el cómo (regla 6), no recopia payloads ni criterio. Esto cubre el hueco "metodología de engagement de punta a punta" que [[MOC - Procedimientos]] listaba abierto.

Forma fijada para checklists: arco del engagement como backbone, anotado contra un corpus externo de cobertura (para web, los 12 ejes de **OWASP WSTG** — IDs en inglés, regla 7) para que la completitud sea verificable contra el estándar y no contra la memoria. Ítems como casillas `- [ ]`, cada una con un enlace al MOC del eje. La nota maestra es **read-only**: se copia al vault de engagements cifrado para tildarla por target (marcar acá mezclaría estados y arrastraría contexto de cliente, regla 5).

Primero: [[Checklist de pentest web]]. Quedan como extensión natural el runbook general de engagement (alcance, evidencia, informe) y los checklists de otras superficies (red/AD, cloud, móvil).

`higiene` exit 0.

## Pendientes

> La estructura roja objetivo, como checklist para tildar de a poco, en [[Roadmap de la estructura por fases]]. Prioridad actual: privesc local Linux/Windows.

### Inmediatos

- [x] `900-meta/consultas.py` — las siete consultas corriendo, verificadas contra las notas semilla
- [x] Setup nvim: `obsidian.nvim` v3.16.6 + `render-markdown.nvim` sobre LazyVim ([[Puesta a punto de Obsidian]])
- [ ] Crear el vault de engagements, cifrado, fuera de este árbol (decidir ubicación y método: gocryptfs / LUKS / repo con git-crypt)

### Contenido

- [x] ~~Cara azul de web~~ — cerrada el 2026-08-08. `huecos` da `sin huecos`. La regla 3 del `CLAUDE.md` se cumple y la fusión del vault se justifica
- [ ] **Laboratorio — el cuello de botella, y ahora el único.** 67 tradecraft en `probado: nunca` y 22 detecciones en `estado: idea`. Empezar por las **7 detecciones de `forma: evento`**: se validan con un disparo. Las 10 de `agregado` necesitan volumen **y línea base**, que es el trabajo caro, y las 3 de `invariante` necesitan reproducir una secuencia entera. Pasar a `borrador` y poner `validada:` lo que se pruebe
- [x] ~~Telemetría web que falta~~ — [[Registro del WAF]], [[Informe de violación de CSP]] y [[Escritura de archivo en la raíz web]], escritos el 2026-08-08
- [x] ~~Cheatsheets de AD y del lado azul~~ — nueve matrices el 2026-08-10. Era el desbalance más grande del vault: 40 de 41 matrices eran de web
- [ ] Completar los ejes de SQLi que faltan (ver huecos en [[MOC - SQL injection]])
- [x] ~~CSRF y SSTI~~ — cerrados el 2026-08-10, sin telemetría ni detección nueva
- [x] ~~OAuth/OIDC~~ — cerrado el 2026-08-11. Primer dominio sin CWE propia: cada nota cuelga de su clase real
- [x] ~~Prototype pollution (`CWE-1321`)~~ — cerrado el 2026-08-11. El eje raíz es el lado (servidor/cliente); el dominio donde la firma sí rinde
- [x] ~~CORS mal configurado (`CWE-942`)~~ — cerrado el 2026-08-12. Cara azul entera bloqueada por la falta del campo `Origin`
- [x] ~~SAML~~ — cerrado el 2026-08-12. Segundo dominio sin CWE propia; la envoltura de firma no tiene equivalente en el vault
- [x] ~~Expression Language de Java (`CWE-917`)~~ — cerrado el 2026-08-12. Primo de SSTI con eje raíz opuesto: la superficie, no el motor
- [x] ~~Request smuggling (`CWE-444`)~~ — cerrado el 2026-08-12. Ataca la cadena, no la app; su detección natural no cabe en el esquema de una fuente
- [x] ~~Web cache (`CWE-349` + `CWE-524`)~~ — cerrado el 2026-08-12. Envenenamiento y engaño opuestos; el engaño es el primer hueco azul escribible con la fuente actual
- [x] ~~GraphQL~~ — cerrado el 2026-08-13. Tercer dominio sin CWE propia; rompe la unidad una-petición-una-operación de la telemetría
- [x] ~~NoSQL injection (`CWE-943`)~~ — cerrado el 2026-08-13. Hermana de SQLi; el eje raíz es la familia (operador/JS), no el canal
- [x] ~~Race conditions (`CWE-362`)~~ — cerrado el 2026-08-13. Sobre cuándo, no qué; el argumento más fuerte a favor de `forma: invariante`
- [x] ~~CSWSH / WebSocket (`CWE-1385`)~~ — cerrado el 2026-08-13. Dos superficies: handshake (se ve) y canal (ciego, el mayor punto ciego de fuente del vault)
- [x] ~~LDAP injection (`CWE-90`)~~ — cerrado el 2026-08-13. Tercera hermana de inyección; eje por canal, sin canal temporal, sintaxis prefija
- [x] ~~XPath injection (`CWE-643`)~~ — cerrado el 2026-08-13. Cuarta hermana, la más cercana a SQLi; cierra el grupo de inyección de consulta
- [x] ~~Host header attacks (`CWE-290` + reusadas)~~ — cerrado el 2026-08-13. Dominio de capa; X-Forwarded-Host el vector clave; el ataque envenena su propia detección
- [x] ~~mass assignment~~ — descartado: ya existe como [[Control de acceso - mass assignment]], no se duplica
- [x] ~~CRLF / response splitting (`CWE-113`)~~ — cerrado el 2026-08-16. Hermano de smuggling por el átomo `\r\n`; la inyección de logs ataca al azul
- [x] ~~Email header injection (`CWE-93`)~~ — cerrado el 2026-08-16. Hermana de CRLF, sink de correo; el Bcc de reset ataca el mismo flujo que host header poisoning
- [x] ~~XSLT injection (`CWE-94`)~~ — cerrado el 2026-08-16. Primo de SSTI sobre XML, eje por capacidad del procesador; cerrado con detecciones existentes
- [x] ~~Clickjacking (`CWE-1021`)~~ — cerrado el 2026-08-16. Del lado del cliente; primer dominio de cara azul puramente preventiva (frame-ancestors, no detección)
- [x] ~~Tabnabbing (`CWE-1022`)~~ — cerrado el 2026-08-16. Compacto (1 matriz); segundo dominio puramente preventivo (noopener/COOP)
- [x] ~~CSV / formula injection (`CWE-1236`)~~ — cerrado el 2026-08-16. El más desplazado: sink en la planilla del analista, no el servidor
- [x] ~~HTTP parameter pollution (`CWE-235`)~~ — cerrado el 2026-08-16. Tercer dominio de discrepancia de parseo; el WAF es la fuente que la técnica ciega
- [x] ~~open redirect como dominio~~ — descartado: `CWE-601` ya existe y sus payloads viven en [[OAuth redirect_uri - matriz de referencia]]; no se duplica
- [x] ~~Delegación de Kerberos (unconstrained/constrained/RBCD)~~ — cerrado el 2026-08-19, primer pivote a AD para balancear el vault
- [x] ~~LLMNR/NBT-NS + relay NTLM~~ — cerrado el 2026-08-19, la rama sin credencial de AD
- [x] ~~ADCS más allá de ESC1~~ — cerrado el 2026-08-19, catálogo ESC1–15 extraído a matriz propia
- [x] ~~Confianzas entre dominios y bosques~~ — cerrado el 2026-08-19. Cadena de AD completa (sin credencial → bosque)
- [x] ~~SID History~~ — cerrado el 2026-08-19 agregando la persistencia por atributo ([[Persistencia por SID History]]) + `4765` + su detección. Ciclo rojo↔azul de AD completo
- [ ] Web: prácticamente agotado (34 dominios). Quedan nichos si aparecen (GraphQL subscriptions, JWT algorithm confusion en detalle, prototype pollution en Python/Ruby)
- [ ] **Teoría de HTTP**: faltan 11 de las 14 piezas. Prioridad por deuda: sintaxis de cabeceras y la línea de petición, que son las que más dominios ya escritos presuponen
- [ ] **Teoría, sistemas siguientes**: DNS es el de mayor deuda ([[Exfiltración por subdominios de alta entropía]] y [[Sysmon EID 22 - DnsQuery]] ya existen sin nota que explique la resolución). Después TLS (SNI, cadena, ALPN), IPv6/NDP, Kerberos como protocolo, el DOM
- [ ] **Telemetría de red**: `550-telemetria/` no modela ninguna fuente por debajo del endpoint. Flow logs, conntrack y DAI del switch son el hueco que destaparon [[MOC - Red]] y [[MOC - Reconocimiento de red]]; sin ellos no se puede escribir la cara azul de ARP, ni la del escaneo desde fuera del parque instrumentado
- [ ] **Reconocimiento pasivo**: lo que se averigua sin mandar un paquete al objetivo (certificate transparency, DNS histórico, metadatos). Es otro eje del mismo dominio, no otro sondeo
- [ ] **Herramientas sin entidad**, contadas por notas que las nombran en texto plano: Burp (20), Responder (15), mimikatz (12), BloodHound (11), hashcat (5), impacket (4), ysoserial (4). Con `400-entidades/` en 4 notas, la regla 6 se cumple en la estructura pero no en el contenido
- [ ] **Las cinco de reconocimiento son el laboratorio más barato del vault.** Un escaneo contra una VM propia valida `Escaneo - descubrimiento de hosts`, los tres sondeos y la identificación de servicio en una tarde, y son las únicas 5 de las 148 con `probado: nunca` que no necesitan montar un dominio ni un WAF
- [x] ~~Revisar el esquema de `deteccion`~~ — resuelto con `forma:` y `ventana:` el 2026-08-08
- [x] ~~Deuda taxonómica~~ — saldada. [[File upload - XXE por archivo]] → `CWE-611`, [[LFI - phar deserialization]] → `CWE-502`. En ambos casos la `clase:` apuntaba al vector de entrada y ahora apunta a la vulnerabilidad; el MOC de origen los sigue indexando
- [ ] [[MOC - Active Directory]]: delegaciones, confianzas y relay NTLM. ADCS existe como técnica y como matriz, falta el resto de las plantillas abusables
- [ ] Ocho artefactos de Windows siguen sin emisor ni detección: Sysmon 3, 7, 8, 13, 22, PowerShell 4104, Windows 4625 y 4688
- [ ] **Carpetas que existen y no se usan**: `750-hallazgos/` (1 nota, y es la de mayor retorno en un engagement), `400-entidades/` (1, mientras ysoserial, BloodHound, mimikatz y responder aparecen 20 veces como texto plano), `450-superficies/` (1, ninguna web), `200-fuentes/` (3, todas de un mismo sitio)

### Decisiones abiertas

- **Cuál se usa día a día.** Sin decidir. `Hack` **se queda como está** — no se toca, no se migra en bloque. Los dos modelos son incompatibles por diseño: acá los cheatsheets **no** son notas.
  - Postura recomendada: NewHack como vault de conocimiento; `Hack` congelado como capa de comandos que se consulta y no se edita. Cuando se trabaja un tema acá, se destila de `Hack` lo que corresponda — la decisión al zettel, la sintaxis a una matriz de `900-meta/`. Migración por demanda, nunca big-bang.
  - Lo que `Hack` gana: velocidad de recall durante un examen o engagement. Lo que NewHack gana: escala, caducidad modelada, consultas cruzadas y temario para clase.
- **Publicación para alumnos.** Descartada (2026-08-06). No hay plan de export, así que se quitó el campo `visibilidad:` de todas las notas — ver la entrada de bitácora de esa fecha.
