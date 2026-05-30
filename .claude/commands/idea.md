---
description: Agrega una idea con timestamp a ideas.md
argument-hint: <texto de la idea>
---

El usuario quiere registrar una idea para el proyecto alojamiento-calafate.

**Texto de la idea:** $ARGUMENTS

## Pasos

1. Leer `ideas.md`.
2. Obtener la fecha de hoy en formato `YYYY-MM-DD`.
3. Inferir una categoría apropiada del texto. Categorías válidas: `huerta`, `diferencial`, `logística`, `construcción`, `negocio`, `branding`, `propiedad`. Si no encaja claramente en ninguna, omitir la categoría.
4. Agregar la línea al final de la sección "Ideas activas" (NO al final del archivo — antes de la sección "descartadas/pausadas"):
   ```
   - [YYYY-MM-DD] (categoría) <texto>
   ```
   Si no hay categoría:
   ```
   - [YYYY-MM-DD] <texto>
   ```
5. Confirmar al usuario en una línea: "Idea agregada a ideas.md (categoría: X)". Si la idea conecta con alguna otra ya listada (ej: la nueva idea complementa una existente), mencionarlo brevemente.

## Reglas

- No modificar otras secciones del archivo.
- Si el texto está vacío, pedir al usuario que lo escriba.
- No duplicar ideas: si una idea muy similar ya existe, avisar al usuario y preguntar si quiere agregarla igual o reemplazar la existente.
