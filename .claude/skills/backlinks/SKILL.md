---
name: backlinks
description: Analiza una nota del vault y agrega wikilinks [[]] a todas las entidades mencionadas (personas, proyectos, conceptos, libros). Usalo cuando el usuario diga "agrega backlinks", "enlaza las menciones", "wikilinks en esta nota".
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
---

# Skill: /backlinks — Auto-Backlinks

## Objetivo
Leer una nota, detectar entidades mencionadas (personas, conceptos, proyectos, recursos) y agregar wikilinks `[[]]` apuntando a notas existentes en el vault.

## Instrucciones

1. **Identificar la nota objetivo**: usar la nota especificada por el usuario, o preguntar si no se indica ninguna.
2. **Leer la nota completa**.
3. **Escanear el vault** para obtener lista de notas existentes:
   - Usar Glob en `Knowledge/`, `Projects/`, `Knowledge/People/` para obtener nombres de archivos.
4. **Detectar entidades en el texto** de la nota:
   - Nombres de personas
   - Nombres de proyectos
   - Conceptos o terminos con nota propia
   - Titulos de libros o recursos
   - Otras notas del vault mencionadas por nombre
5. **Cruzar entidades con notas existentes**:
   - Si hay una nota en el vault que coincide → agregar `[[nombre-nota]]` o `[[nombre-nota|texto visible]]`
   - Si NO hay nota → NO crear el wikilink (salvo que el usuario lo pida explicitamente)
6. **Mostrar un resumen** de los cambios propuestos antes de aplicarlos. Pedir confirmacion.
7. **Aplicar los cambios** con Edit, reemplazando cada mencion por su wikilink.

## Reglas
- No modificar el frontmatter YAML.
- No agregar wikilinks a palabras comunes o genéricas — solo a entidades especificas con nota propia.
- Si un termino ya tiene wikilink, no duplicarlo.
- Preservar el texto original; solo envolver en `[[]]` donde corresponda.
- Usar `[[nombre-nota|texto visible]]` cuando el texto en la nota difiere del nombre del archivo.
- Maximo 1 wikilink por entidad por parrafo (no repetir la misma entidad enlazada en el mismo bloque).

## Ejemplo
```
/backlinks Journal/Daily/2026-03-30.md
→ Lee la nota diaria
→ Encuentra mencion de "Ana Lopez" → existe Knowledge/People/AnaLopez.md
→ Encuentra mencion de "Ley de Parkinson" → existe Knowledge/LeyDeParkinson.md
→ Muestra propuesta: 2 wikilinks a agregar
→ Aplica cambios tras confirmacion del usuario
```

## Salida esperada
Mostrar tabla resumen:

| Mencion encontrada | Nota existente | Accion |
|---|---|---|
| Ana Lopez | `Knowledge/People/AnaLopez.md` | Agregar `[[AnaLopez\|Ana Lopez]]` |
| Ley de Parkinson | `Knowledge/LeyDeParkinson.md` | Agregar `[[LeyDeParkinson\|Ley de Parkinson]]` |
