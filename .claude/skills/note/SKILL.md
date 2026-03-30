---
name: note
description: Crea una nueva nota estructurada en la carpeta correcta del vault. Usalo cuando el usuario diga "crea una nota sobre X", "nueva nota", "anota esto", "guardar idea sobre X".
allowed-tools:
  - Read
  - Write
  - Glob
  - Bash
---

# Skill: /note — Nueva Nota Estructurada

## Objetivo
Crear una nueva nota bien formateada en la carpeta correcta segun el tipo de contenido.

## Instrucciones

1. Analizar el texto del usuario para determinar:
   - **Titulo**: extraer un titulo claro y descriptivo.
   - **Tipo**: clasificar segun estas reglas:
     - `knowledge` → concepto, idea elaborada, aprendizaje permanente → carpeta `Knowledge/`
     - `project` → proyecto activo, plan, objetivo → carpeta `Projects/NombreProyecto/index.md`
     - `resource` → libro, articulo, enlace, referencia → carpeta `Knowledge/Resources/`
     - `idea` → idea en desarrollo, pensamiento rapido → carpeta `Inbox/`
     - `person` → persona de contacto → carpeta `Knowledge/People/`
2. Generar el nombre de archivo en PascalCase o frase corta (sin espacios, guiones para separar).
3. Obtener la fecha de hoy: `date +%Y-%m-%d`.
4. Crear la nota con el frontmatter correcto y el contenido proporcionado.
5. Mostrar al usuario la ruta donde se creo la nota.

## Plantilla base

```markdown
---
title: {Titulo}
date: YYYY-MM-DD
tags: [{type}, {tags-adicionales}]
type: {type}
---

# {Titulo}

## Resumen
{contenido-principal}

## Notas
-

## Referencias
-
```

## Plantilla para tipo `person`

```markdown
---
title: {Nombre Completo}
date: YYYY-MM-DD
tags: [person]
type: person
---

# {Nombre Completo}

**Rol / Relacion:**
**Contacto:**

## Notas
-

## Conversaciones / Reuniones
-
```

## Plantilla para tipo `project`

```markdown
---
title: {Nombre Proyecto}
date: YYYY-MM-DD
tags: [project]
type: project
status: active
---

# {Nombre Proyecto}

## Objetivo
{objetivo-claro}

## Tareas
- [ ]

## Notas
-

## Recursos relacionados
-
```

## Reglas
- Nombre de archivo: PascalCase o kebab-case, sin caracteres especiales.
- Si la nota ya existe, preguntar al usuario antes de sobreescribir.
- No crear carpetas fuera de la estructura del vault.
- Incluir siempre frontmatter YAML completo.

## Ejemplo
```
/note Ley de Parkinson — el trabajo se expande para llenar el tiempo disponible
→ Crea Knowledge/LeyDeParkinson.md (tipo: knowledge)

/note Proyecto nuevo: rediseno web corporativa
→ Crea Projects/ReisenoWebCorporativa/index.md (tipo: project)

/note Ana Lopez, directora de marketing en Empresa X
→ Crea Knowledge/People/AnaLopez.md (tipo: person)
```
