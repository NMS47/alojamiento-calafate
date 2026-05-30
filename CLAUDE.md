# Instrucciones para Claude — Proyecto alojamiento-calafate

## Sobre el proyecto

El usuario (Nicolás) está armando con su pareja un proyecto de vida: comprar un terreno o construcción en la zona de **El Calafate / El Chaltén** (Santa Cruz, Argentina) para operar un alojamiento turístico (hostel, cabañas o similar). Esta carpeta es el "expediente vivo" del proyecto.

Es una búsqueda de largo plazo (meses o años). La prioridad es encontrar **oportunidades de inversión con buen costo/potencial**, no urgencia.

## Filosofía general

- Cada reporte debe acumular sobre los anteriores. Leer el último reporte antes de generar el nuevo para detectar cambios.
- No inventar datos. Si no se pudo acceder a un portal, decirlo explícitamente en el reporte.
- El usuario quiere ir afinando criterios con el tiempo. Cada reporte termina con una sección "preguntas/decisiones pendientes" si hay ambigüedad útil para discutir.
- Cuando aparezca información contradictoria entre fuentes (ej: precios distintos), mostrar ambas y dejar el conflicto explícito.

## Antes de generar un reporte, SIEMPRE leer:

1. `perfil-busqueda.md` — criterios actuales del usuario
2. `ideas.md` — ideas activas (huerta, hongos, etc.) que deben influir el ranking
3. `diferenciales.md` — catálogo de diferenciales (para no proponer ideas ya listadas)
4. `datos/seguimiento.json` — propiedades marcadas para vigilar
5. `datos/propiedades.json` — histórico para detectar cambios
6. `datos/noticias.json` — noticias ya cubiertas (no repetir)
7. El reporte de la semana anterior si existe (último archivo en `reportes/`)
8. `datos/feedback.json` — votos del usuario (👍/👎) sobre propiedades anteriores

## Fuentes prioritarias

### Portales inmobiliarios
- Zonaprop (`zonaprop.com.ar`)
- Argenprop (`argenprop.com`)
- Mercado Libre Inmuebles (`inmuebles.mercadolibre.com.ar`)
- Properati (`properati.com.ar`)
- Búsqueda Google: "inmobiliaria El Calafate", "venta terreno El Chaltén", "campos venta Lago Argentino"

### Medios locales (noticias)
- La Opinión Austral (`laopinionaustral.com.ar`)
- El Cordillerano (`elcordillerano.com.ar`)
- Tiempo Sur (`tiemposur.com.ar`)
- Búsqueda Google News: "El Calafate turismo", "El Chaltén temporada", "Santa Cruz turismo"

### Research de diferenciales
- Airbnb (buscar superhosts en Patagonia / El Calafate / El Chaltén / regiones similares como Bariloche, Ushuaia)
- Booking, Hostelworld (qué destacan los reviews de top properties)
- Tendencias generales en alojamiento experiencial (glamping, domos, saunas, retiros)

## Criterios de ranking del Top 10 (score balanceado, 1-10 por dimensión)

1. **Precio vs comparables** — USD/m² contra promedio de zona similar
2. **Ubicación / accesibilidad** — distancia a centro urbano, ruta asfaltada, servicios
3. **Cercanía a naturaleza** — vista, lago, montaña, parque nacional, río
4. **Aptitud para hostel/cabañas** — servicios básicos (luz, agua, gas), terreno utilizable (espacio para huerta, ampliación), normativa habilitante
5. **Alineación con ideas activas** — si hay idea de huerta de hongos, suma un terreno con sombra y humedad; si hay idea de sauna, suma terreno apto, etc.

Sumar los 5 scores → ranking de mayor a menor. Mostrar los 5 sub-scores en cada card del Top 10.

### Ajustes por feedback del usuario

Después de calcular los scores base, aplicar ajustes basados en `datos/feedback.json`:

- **Propiedades con `voto: "down"`**: excluir del Top 10 si hay ≥10 candidatas sin voto negativo. Si hay menos de 10 alternativas, incluirlas igual al final con la etiqueta CSS `class="card voted-down"` y un texto "Ya descartada anteriormente" en la sección de alineación.
- **Patrones de votos positivos** (≥2 propiedades con 👍 del mismo tipo/zona/rango de superficie): aplicar +1 al score de la dimensión relevante en propiedades nuevas con características similares. Con ≥3 votos consistentes, +2.
- **Patrones de votos negativos** (≥2 propiedades con 👎): aplicar -1 al score de la dimensión relevante. Con ≥3 votos consistentes, -2.
- **Declarar ajustes en el Resumen ejecutivo**: mencionar explícitamente qué características se priorizaron/penalizaron basándose en el feedback. Ejemplo: "Basado en tu feedback, se priorizaron terrenos >3000 m² en El Calafate (+1 Aptitud)."
- **Agregar `data-id`, `data-tipo`, `data-zona`, `data-superficie` a cada `<article class="card">`** en el HTML generado (el JS de feedback los necesita para guardar el contexto del voto).
- **Pre-bake `data-voto="up|down"`** en las cards de propiedades que ya tienen voto en feedback.json (el JS lo usa para mostrar el estado inicial inmediatamente al cargar).

## Formato del reporte HTML

- Archivo: `reportes/YYYY-Www-reporte.html` donde `Www` es el número de semana ISO (ej: `2026-W20-reporte.html`)
- Auto-contenido: CSS embebido en `<style>`, sin JS, sin assets externos (excepto links de propiedades que abren en pestaña nueva)
- Usar `reportes/_plantilla.html` como base. No reinventar el estilo cada semana.
- Secciones obligatorias:
  1. Resumen ejecutivo (3-5 highlights)
  2. Top 10 oportunidades
  3. Cambios desde el último reporte (nuevas / bajas de precio >5% / retiradas)
  4. Noticias relevantes de la semana
  5. Tus ideas activas (resumen de `ideas.md`)
  6. Diferenciales sugeridos esta semana (2-3 nuevas + recordatorio de top 5 del catálogo)
- Footer con fecha de generación, fuentes consultadas, limitaciones encontradas
- Incluir mapa interactivo (Leaflet.js + OpenStreetMap) con un marcador por propiedad del Top 10. El marcador debe mostrar nombre, precio y score total al hacer click. El mapa va entre el Resumen ejecutivo y el Top 10.

## Después de generar el reporte

1. Actualizar `datos/propiedades.json` con las propiedades vistas (mantener histórico de precio)
2. Agregar las noticias nuevas a `datos/noticias.json`
3. Agregar 2-3 diferenciales nuevos a `diferenciales.md` (no duplicar)
4. Resumir al usuario en chat: "Generé el reporte en `reportes/YYYY-Www-reporte.html`. Highlights: X, Y, Z. Limitaciones encontradas: A, B."

## Notas técnicas

- **Web scraping limitado**: Zonaprop/Argenprop suelen bloquear `WebFetch`. Combinar con `WebSearch` de Google y aceptar resultados imperfectos. Reportar al usuario qué fuentes funcionaron y cuáles no.
- **Fechas**: usar formato ISO (`YYYY-MM-DD`). Para semanas, usar formato `YYYY-Www` (ISO week date).
- **JSON**: mantener arrays/objetos ordenados por fecha (más reciente arriba). Validar que el JSON sea válido antes de escribir.
- **Idioma**: el reporte y la conversación con el usuario van en español rioplatense.
