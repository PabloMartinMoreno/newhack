---
tipo: moc
dominio: fase
aliases:
  - MOC procedimientos
  - Procedimientos
tags:
  - fase
---

# MOC - Procedimientos

> [!abstract] Metodología, no una fase de ataque
> Cómo se hacen las cosas de punta a punta: runbooks que cruzan las fases en vez de vivir dentro de una. Va al final de Inicio porque no es un paso del engagement sino el "cómo" de todo el vault (`700-procedimientos/`).

> [!warning] Naciente
> Índice que crece a medida que se escriban más runbooks; todavía no es un árbol de decisión.

## Runbooks

- [[Validación de tradecraft en laboratorio]] — cómo se pasa una variante de `probado: nunca` a una fecha real: montar el laboratorio, correrla, y qué se registra. Es el cuello de botella del vault (decenas de tradecraft sin probar).
- [[Checklist de pentest web]] — rastreador de cobertura de una evaluación web/API, con el arco del engagement anotado contra los 12 ejes de OWASP WSTG. No enseña: cada ítem enlaza al MOC/matriz donde vive el cómo. Se copia al vault de engagements para tildarlo por target.

## Huecos conocidos

- [ ] Metodología de engagement de punta a punta (alcance, evidencia, informe) — [[Checklist de pentest web]] cubre la **ejecución web**; falta el runbook general (alcance, cadena de evidencia, redacción del informe) y los checklists de otras superficies (red/AD, cloud, móvil).
- [ ] El armado del vault de engagements cifrado, aparte de este — decisión abierta en [[Avances]].
