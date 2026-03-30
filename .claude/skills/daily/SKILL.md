---
name: daily
description: Crea o abre la nota diaria de hoy en Journal/Daily/. Usalo cuando el usuario diga "nota de hoy", "diario", "daily note", "que tengo hoy", o pida la nota del dia.
allowed-tools:
  - Read
  - Write
  - Bash
  - Glob
---

# Skill: /daily — Nota Diaria

## Objetivo
Crear la nota diaria de hoy si no existe, o mostrar su contenido si ya existe.

## Instrucciones

1. Obtener la fecha de hoy: ejecutar `date +%Y-%m-%d`.
2. Construir la ruta: `Journal/Daily/YYYY-MM-DD.md`
3. Verificar si la nota ya existe con Glob.
   - **Si existe**: leer y mostrar el contenido. Preguntar si el usuario quiere agregar algo.
   - **Si no existe**: crear la nota con la plantilla de abajo.
4. Si el usuario proporcionó texto adicional al invocar `/daily`, agregarlo en la seccion "Notas del dia".

## Plantilla

```markdown
---
title: Diario YYYY-MM-DD
date: YYYY-MM-DD
tags: [daily]
type: daily
---

# YYYY-MM-DD

## Focus del dia
> La UNA cosa mas importante de hoy:

-

## Notas del dia


## Tareas
- [ ]

## Reflexion
**¿Que salio bien?**

**¿Que aprendi?**

**Gratitud:**
-
```

## Reglas
- NUNCA sobreescribir una nota que ya existe. Solo leer o appendear.
- La fecha en frontmatter y titulo `# YYYY-MM-DD` debe ser exactamente la de hoy.
- Ruta siempre relativa a la raiz del vault: `Journal/Daily/`.

## Ejemplo
```
/daily
→ Crea Journal/Daily/2026-03-30.md si no existe, o lo abre

/daily Tuve reunion con el equipo de marketing
→ Crea/abre la nota y agrega el texto en "Notas del dia"
```
