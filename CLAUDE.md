# Obsidian Vault — Manifiesto para Claude Code

## Descripcion del vault
Este es un vault de Obsidian para gestion de conocimiento personal (PKM). Todos los archivos son Markdown con enlaces wiki `[[nombre]]`. Claude Code tiene acceso completo para leer, crear y modificar notas segun las instrucciones de este archivo.

## Estructura de carpetas

```
Obsidian/
├── CLAUDE.md           # Este archivo — manifiesto del vault
├── Inbox/              # Captura rapida de ideas sin procesar
├── Projects/           # Proyectos activos (una carpeta por proyecto)
├── Knowledge/          # Notas permanentes — ideas elaboradas y conceptos
├── Journal/
│   └── Daily/          # Notas diarias — formato YYYY-MM-DD.md
├── Archive/            # Notas inactivas o proyectos terminados
├── Templates/          # Plantillas reutilizables
└── _meta/              # Archivos del sistema (assets, scripts, configs)
```

## Convenciones de nombres
- **Notas diarias**: `Journal/Daily/YYYY-MM-DD.md`
- **Proyectos**: `Projects/Nombre-Proyecto/index.md`
- **Knowledge**: titulos descriptivos en PascalCase o frases cortas
- **Templates**: nombre descriptivo + `.md`

## Formato de notas
Todas las notas deben tener frontmatter YAML al inicio:

```yaml
---
title: Titulo de la nota
date: YYYY-MM-DD
tags: [tag1, tag2]
type: note | daily | project | knowledge | template
---
```

## Reglas de enlazado
- Usar `[[nombre-nota]]` para enlaces internos (wikilinks)
- Usar `[[nombre-nota|texto visible]]` cuando el texto debe ser diferente
- No crear enlaces a notas que no existen, salvo en el contexto de `/backlinks`
- Las notas de Knowledge deben tener al menos 2 backlinks cuando sea posible

## Tags permitidos
- `#daily` — notas diarias
- `#project` — notas de proyecto
- `#knowledge` — notas permanentes
- `#idea` — ideas en desarrollo
- `#resource` — recursos externos (libros, articulos, links)
- `#person` — notas de personas
- `#todo` — tareas pendientes
- `#archived` — notas archivadas

## Skills disponibles
- `/daily` — Crea o abre la nota diaria de hoy
- `/note` — Crea una nueva nota estructurada en la carpeta correcta
- `/backlinks` — Analiza una nota y agrega wikilinks a entidades mencionadas
- `/inbox-cleanup` — Procesa y clasifica las notas del Inbox
- `/spark` — Detecta patrones e ideas emergentes en el vault
- `/weekly` — Genera el resumen y plan de revision semanal
- `/summarize` — Resume una nota o conjunto de notas sobre un tema

## Que NO hacer
- No eliminar notas sin confirmacion del usuario
- No modificar el frontmatter de notas ya existentes sin aviso
- No crear carpetas fuera de la estructura definida
- No usar rutas absolutas en los enlaces — solo wikilinks relativos
- No agregar contenido a `Archive/` sin indicacion del usuario
