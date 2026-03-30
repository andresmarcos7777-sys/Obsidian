---
name: inbox-cleanup
description: Procesa y clasifica todas las notas en Inbox/. Mueve cada nota a su carpeta correcta segun el contenido. Usalo cuando el usuario diga "limpia el inbox", "procesa el inbox", "clasificar notas", "inbox cleanup".
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
---

# Skill: /inbox-cleanup — Procesar Inbox

## Objetivo
Revisar todas las notas en `Inbox/`, clasificar cada una y moverla a su carpeta correcta. Pedir confirmacion por lotes antes de actuar.

## Instrucciones

1. **Listar todas las notas en Inbox/** usando Glob (`Inbox/*.md`).
2. Si el Inbox esta vacio, informar al usuario y terminar.
3. **Para cada nota**:
   a. Leer el contenido completo.
   b. Clasificar segun estas reglas:

   | Si el contenido es... | Mover a... | Tipo |
   |---|---|---|
   | Concepto, idea elaborada, aprendizaje | `Knowledge/` | knowledge |
   | Proyecto o plan activo | `Projects/NombreProyecto/` | project |
   | Persona o contacto | `Knowledge/People/` | person |
   | Recurso (libro, articulo, link) | `Knowledge/Resources/` | resource |
   | Nota demasiado breve o vaga | Mantener en `Inbox/` | — |
   | Viejo, irrelevante, sin valor | `Archive/` | archived |

   c. Proponer: titulo limpio, carpeta destino, tags sugeridos.

4. **Presentar el plan completo** en una tabla antes de actuar:

   | Nota | Accion | Destino | Razon |
   |---|---|---|---|
   | `idea-rapida.md` | Mover | `Knowledge/IdeaRapida.md` | Concepto util |
   | `borrador.md` | Archivar | `Archive/borrador.md` | Sin desarrollo |
   | `notas-reunion.md` | Mover | `Projects/ClienteX/notas-reunion.md` | Relacionado a proyecto |

5. **Pedir confirmacion** del usuario: "¿Aplico estos cambios? (si/no/editar)"
6. **Ejecutar solo tras confirmacion**:
   - Mover archivos con `mv` via Bash.
   - Si la nota carece de frontmatter, agregarlo al moverla.
   - Actualizar el tag a `#archived` si se mueve a Archive.

## Reglas
- NUNCA mover ni borrar sin confirmacion del usuario.
- Si una nota no tiene titulo claro, proponer uno basado en el contenido.
- No crear carpetas nuevas fuera de la estructura definida en CLAUDE.md.
- Si hay dudas sobre la clasificacion de una nota, mantenerla en Inbox y anotarlo.
- Agregar frontmatter si no existe al procesar la nota.

## Ejemplo
```
/inbox-cleanup
→ Encuentra 5 notas en Inbox/
→ Clasifica y presenta tabla con propuesta
→ Usuario confirma
→ Mueve 4 notas, deja 1 en Inbox por ser muy vaga
→ Muestra resumen: "4 notas procesadas, 1 pendiente"
```
