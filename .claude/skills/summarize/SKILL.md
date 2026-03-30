---
name: summarize
description: Resume una nota, un conjunto de notas sobre un tema, o todos los proyectos activos. Usalo cuando el usuario diga "resumeme", "dame un resumen de", "que dice la nota X", "resumen de mis proyectos", "tl;dr".
allowed-tools:
  - Read
  - Write
  - Glob
  - Grep
---

# Skill: /summarize — Resumir Notas

## Objetivo
Leer una o varias notas del vault y producir un resumen claro, estructurado y accionable.

## Modos de operacion

### Modo 1: Resumir una nota especifica
Si el usuario indica una nota concreta (`/summarize Knowledge/LeyDeParkinson.md`):
1. Leer la nota.
2. Producir un resumen en 3-5 puntos clave.
3. Extraer cualquier tarea o accion pendiente.
4. Listar los backlinks presentes.

### Modo 2: Resumir un tema
Si el usuario pide un resumen sobre un tema (`/summarize sobre gestion del tiempo`):
1. Buscar con Grep el termino en todo el vault.
2. Leer todas las notas relevantes encontradas.
3. Sintetizar en un resumen cohesivo del conocimiento acumulado.
4. Indicar que notas se consultaron.

### Modo 3: Resumen de proyectos activos
Si el usuario dice "resumeme mis proyectos" o `/summarize proyectos`:
1. Glob: `Projects/*/index.md`
2. Leer cada index de proyecto.
3. Para cada proyecto extraer: objetivo, estado, siguiente paso, tareas pendientes.
4. Presentar tabla resumen.

### Modo 4: Resumen del vault completo
Si el usuario dice "resumen del vault" o `/summarize vault`:
1. Contar notas por carpeta.
2. Leer los titulos y tags de todas las notas.
3. Presentar un mapa de alto nivel del conocimiento acumulado.

## Formato de salida

**Para nota individual:**
```
## Resumen: [[NombreNota]]

**En una frase:** {idea central}

**Puntos clave:**
- {punto 1}
- {punto 2}
- {punto 3}

**Acciones pendientes:**
- [ ] {accion si existe}

**Notas relacionadas:** [[nota1]], [[nota2]]
```

**Para proyectos:**
```
## Estado de Proyectos — YYYY-MM-DD

| Proyecto | Estado | Siguiente paso | Pendientes |
|---|---|---|---|
| [[ProyectoA]] | En curso | {paso} | 3 tareas |
| [[ProyectoB]] | Bloqueado | {paso} | 1 tarea |
```

## Reglas
- Ser conciso: preferir bullets sobre parrafos largos.
- No inventar contenido — resumir solo lo que esta en las notas.
- Si una nota no tiene suficiente contenido para resumir, decirlo.
- Preguntar si el usuario quiere guardar el resumen como nueva nota.

## Ejemplo
```
/summarize
→ Pregunta que quiere resumir

/summarize Knowledge/LeyDeParkinson.md
→ Lee la nota y entrega resumen en bullets

/summarize proyectos
→ Lee todos los Projects/*/index.md y entrega tabla de estado

/summarize sobre comunicacion
→ Busca "comunicacion" en el vault, lee notas relevantes, sintetiza
```
