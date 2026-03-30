---
name: weekly
description: Genera el resumen y plan de revision semanal. Lee todas las notas diarias de la semana y el estado de proyectos activos. Usalo cuando el usuario diga "revision semanal", "weekly review", "resumen de la semana", "como fue la semana".
allowed-tools:
  - Read
  - Write
  - Glob
  - Grep
  - Bash
---

# Skill: /weekly — Revision Semanal

## Objetivo
Generar un resumen inteligente de la semana pasada y un plan de revision/prioridades para la semana siguiente, guardarlo como nota en Journal/.

## Instrucciones

1. **Calcular el rango de la semana**:
   - Obtener la fecha de hoy con `date +%Y-%m-%d`.
   - Identificar el lunes y domingo de la semana en curso (o la semana anterior si hoy es lunes).
   - Formato: `YYYY-Wnn` (ej: `2026-W13`).

2. **Recopilar notas diarias de la semana**:
   - Glob: `Journal/Daily/YYYY-MM-DD.md` para cada dia de la semana.
   - Leer todas las que existan.

3. **Recopilar estado de proyectos activos**:
   - Glob: `Projects/*/index.md`
   - Buscar tareas `- [x]` (completadas) y `- [ ]` (pendientes) en cada proyecto.

4. **Analizar y sintetizar**:
   - Temas principales que aparecieron durante la semana
   - Tareas completadas (de notas diarias y proyectos)
   - Tareas pendientes sin resolver
   - Ideas o conceptos nuevos que merezcan desarrollo
   - Estado emocional / energia general (si hay reflexiones en las notas)

5. **Generar la nota semanal** con esta plantilla y guardarla en `Journal/YYYY-Wnn.md`.

6. **Mostrar el contenido** al usuario al terminar.

## Plantilla de nota semanal

```markdown
---
title: Revision Semanal YYYY-Wnn
date: YYYY-MM-DD
tags: [weekly]
type: weekly
semana: YYYY-Wnn
---

# Semana YYYY-Wnn (DD MMM — DD MMM)

## Resumen
{2-3 frases capturando la esencia de la semana}

## Logros y completados
- {tarea completada 1}
- {tarea completada 2}

## Pendientes que pasan a la siguiente semana
- [ ] {pendiente 1}
- [ ] {pendiente 2}

## Temas que emergieron esta semana
- {tema 1}: {breve descripcion}
- {tema 2}: {breve descripcion}

## Ideas para explorar
- {idea 1}

## Estado de proyectos activos

### [[Proyecto 1]]
- Estado: {en-curso / bloqueado / completado}
- Siguientes pasos: {paso concreto}

## Prioridades para la proxima semana
1. {prioridad 1}
2. {prioridad 2}
3. {prioridad 3}

## Reflexion
{observacion personal sobre la semana — patrones, aprendizajes, ajustes}
```

## Reglas
- Si no hay notas diarias de la semana, avisar al usuario y crear la nota con los proyectos activos solamente.
- La nota semanal va en `Journal/` (no en `Journal/Daily/`).
- Si ya existe la nota semanal, preguntar antes de sobreescribir.
- Ser concreto en los siguientes pasos — no frases vagas.

## Ejemplo
```
/weekly
→ Lee Journal/Daily/2026-03-23.md ... 2026-03-29.md
→ Lee Projects/*/index.md
→ Genera Journal/2026-W13.md con resumen y plan
→ Muestra el contenido al usuario
```
