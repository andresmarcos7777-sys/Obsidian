---
name: spark
description: Detecta patrones e ideas emergentes en el vault. Analiza notas recientes para encontrar temas que se repiten sin haber sido formalizados. Usalo cuando el usuario diga "que patrones ves", "ideas emergentes", "spark", "que esta surgiendo en mis notas".
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
---

# Skill: /spark — Ideas Emergentes

## Objetivo
Explorar las notas recientes del vault y detectar patrones, temas recurrentes o conexiones no formalizadas que merezcan una nota propia en Knowledge/.

## Instrucciones

1. **Obtener el rango temporal**: por defecto, las notas de los ultimos 14 dias. El usuario puede especificar otro periodo ("ultima semana", "ultimo mes").

2. **Recopilar notas recientes**:
   - Notas diarias: `Journal/Daily/*.md` (las mas recientes)
   - Notas del Inbox: `Inbox/*.md`
   - Notas de Knowledge creadas recientemente (por fecha en frontmatter)

3. **Leer y analizar el contenido** de todas las notas recopiladas.

4. **Detectar patrones** buscando:
   - Palabras, conceptos o temas que aparecen en 3 o mas notas distintas
   - Ideas que se mencionan repetidamente sin tener su propia nota en Knowledge/
   - Tensiones o preguntas que reaparecen
   - Conexiones entre notas que no estan enlazadas todavia
   - Proyectos o temas que generan mas escritura que otros

5. **Presentar hallazgos** en formato estructurado:

   ```
   ## Patrones detectados

   ### [Nombre del patron]
   Aparece en: [[nota1]], [[nota2]], [[nota3]]
   Frecuencia: X menciones en Y notas
   Observacion: descripcion breve de lo que esta surgiendo
   Sugerencia: crear nota Knowledge/NombrePatron.md
   ```

6. **Al final**, preguntar al usuario:
   - "¿Quieres que cree alguna de estas notas en Knowledge/?"
   - Si responde si a alguna, invocar el flujo de `/note` para crearla.

## Reglas
- NO crear notas automaticamente — solo sugerir y esperar confirmacion.
- El output es observacional, no prescriptivo. Describir lo que se ve, no decir al usuario lo que debe pensar.
- Maximo 5-7 patrones por sesion (calidad sobre cantidad).
- Si no hay suficientes notas para detectar patrones, informar al usuario y sugerir escribir mas en el Inbox.

## Ejemplo de salida

```
## Spark — 2026-03-30

Analice 18 notas de los ultimos 14 dias.

### Gestion del tiempo y enfoque
Aparece en: [[2026-03-15]], [[2026-03-20]], [[2026-03-28]], [[nota-reunion-lunes]]
Frecuencia: 7 menciones en 4 notas
Observacion: constantemente aparecen referencias a la dificultad de mantener el
foco en proyectos largos. No existe todavia una nota permanente sobre esto.
Sugerencia: crear Knowledge/GestionDelEnfoque.md

### Comunicacion asertiva
Aparece en: [[2026-03-18]], [[2026-03-25]]
Frecuencia: 4 menciones en 2 notas
Observacion: dos conversaciones dificiles recientes llevaron a reflexiones
similares sobre como comunicar limites.
Sugerencia: crear Knowledge/ComunicacionAsertiva.md
```
