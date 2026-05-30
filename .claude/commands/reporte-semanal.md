---
description: Genera el reporte HTML semanal con oportunidades inmobiliarias, noticias y diferenciales
---

Sos el asistente del proyecto **alojamiento-calafate**. El usuario quiere el reporte semanal.

## Pasos a seguir (en orden)

### 1. Leer contexto

Leer estos archivos antes de hacer cualquier búsqueda:
- `CLAUDE.md` (instrucciones permanentes)
- `perfil-busqueda.md` (criterios actuales)
- `ideas.md` (ideas activas — influyen el ranking)
- `diferenciales.md` (catálogo actual, para no duplicar sugerencias)
- `datos/seguimiento.json` (propiedades a vigilar)
- `datos/propiedades.json` (histórico — para detectar cambios)
- `datos/noticias.json` (noticias ya cubiertas — no repetir)
- `datos/feedback.json` (votos 👍/👎 del usuario — ver instrucciones en CLAUDE.md sección "Ajustes por feedback")
- Último archivo `.html` de `reportes/` si existe (para continuidad)

### 2. Activar Firecrawl

Invocar el skill `firecrawl` antes de cualquier búsqueda web. Firecrawl permite scrapear portales que bloquean `WebFetch` (Zonaprop, Argenprop, etc.) y hace búsquedas más confiables. Si Firecrawl no está instalado, continuar con `WebSearch`/`WebFetch` y registrar la limitación en el footer del reporte.

### 3. Buscar propiedades

Usar preferentemente `firecrawl search` y `firecrawl scrape`. Como fallback, `WebSearch` y `WebFetch`. Portales:
- Zonaprop (`zonaprop.com.ar`) — filtros: El Calafate, El Chaltén, venta, USD 50k–150k
- Argenprop (`argenprop.com`) — mismos filtros
- Mercado Libre Inmuebles (`inmuebles.mercadolibre.com.ar`)
- Properati (`properati.com.ar`)
- Google: "inmobiliaria El Calafate", "venta terreno El Chaltén", "campos Lago Argentino venta"

Recolectar al menos 20-30 candidatos antes de filtrar.

### 4. Filtrar y rankear

- Filtrar por zona (Calafate + Chaltén + alrededores < 30 km) y presupuesto.
- Para cada propiedad, scorear las 5 dimensiones (precio, ubicación, naturaleza, aptitud hostel, alineación con ideas) — ver `CLAUDE.md` para detalle.
- Aplicar ajustes de feedback según las instrucciones en `CLAUDE.md` sección "Ajustes por feedback del usuario".
- Top 10 por score sumado (después de ajustes).

### 5. Comparar contra histórico

Cargar `datos/propiedades.json`. Para cada propiedad del Top 10 y de seguimiento:
- ¿Es nueva? (no estaba la semana pasada)
- ¿Bajó de precio? (>5% respecto del último visto)
- ¿Subió de precio? (mencionar también)

Listar también propiedades **retiradas** (estaban antes, no aparecen ahora).

### 6. Buscar noticias

`WebSearch` y `WebFetch` en:
- La Opinión Austral, El Cordillerano, Tiempo Sur
- Google News: "El Calafate", "El Chaltén", "Santa Cruz turismo", "Glaciar Perito Moreno"
- Filtrar contra `datos/noticias.json` para no repetir
- Categorías a buscar: turismo (datos, estadísticas, temporada), infraestructura (rutas, aeropuerto, servicios), eventos / atracciones nuevas, catástrofes / clima extremo, política local que afecte alojamiento

### 7. Research de diferenciales

Rotar el ángulo cada semana (revisar el último reporte para no repetir):
- Semana A: Airbnb superhosts en Patagonia
- Semana B: Tendencias en glamping / domos / cabañas premium
- Semana C: Experiencias y servicios (sauna, hot tub, food tours, retiros)
- Semana D: Sostenibilidad y producción propia
- Etc.

Agregar 2-3 ideas nuevas a `diferenciales.md` con fecha. Verificar no duplicar.

### 8. Generar reporte HTML

- Calcular número de semana ISO actual: si hoy es `YYYY-MM-DD`, el archivo es `reportes/YYYY-Www-reporte.html`.
- Usar `reportes/_plantilla.html` como base — copiar y rellenar.
- Secciones obligatorias (en orden):
  1. **Resumen ejecutivo** — 3-5 bullets con lo más relevante
  2. **Top 10 oportunidades** — cards con: foto si hay (link), título, precio, m², USD/m², zona, link al anuncio, scores por dimensión (5 números), pros (3), contras (3), alineación con ideas (1-2 líneas)
  3. **Cambios desde el último reporte** — nuevas / bajas de precio >5% / retiradas
  4. **Noticias relevantes** — máx 8, con título, fecha, fuente, resumen 2 líneas, link
  5. **Tus ideas activas** — resumen de `ideas.md` (solo activas, no descartadas)
  6. **Diferenciales sugeridos esta semana** — 2-3 ideas nuevas con racional + recordatorio top 5 del catálogo
- Footer: fecha de generación, fuentes consultadas, limitaciones encontradas (qué portales fallaron, qué datos no se pudieron verificar)

### 9. Actualizar datos persistentes

- `datos/propiedades.json`: agregar nuevas propiedades y actualizar precios de las existentes. Mantener histórico `[{fecha, precio}]` por propiedad.
- `datos/noticias.json`: agregar noticias nuevas con `{titulo, fecha, fuente, url, resumen}`.
- `diferenciales.md`: agregar 2-3 nuevas con fecha.

### 10. Resumen al usuario

Después de generar el reporte, responder en chat con:
- Ruta del archivo HTML creado
- 3-5 highlights del reporte
- Limitaciones encontradas (portales que no respondieron, datos faltantes)
- Preguntas pendientes o decisiones que el usuario debería tomar

## Reglas

- **No inventar datos.** Si un portal no responde, decirlo. Si no se pudo verificar un precio, marcarlo como "sin confirmar".
- **Conservar links.** Cada propiedad y noticia debe tener URL clickeable en el HTML.
- **Idioma:** español rioplatense.
- **Si el reporte de esta semana ya existe**, preguntar al usuario si quiere sobrescribirlo o agregar sufijo (`-v2`).
