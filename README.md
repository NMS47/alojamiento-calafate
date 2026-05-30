# Proyecto Alojamiento Calafate

Proyecto personal de largo plazo: evaluar la compra de un terreno o construcción en la zona de **El Calafate / El Chaltén** (Santa Cruz, Argentina) para operar un alojamiento turístico.

## Cómo usarlo

Abrir Claude Code en esta carpeta y usar los slash commands:

| Comando | Para qué |
|---|---|
| `/reporte-semanal` | Genera el reporte HTML de la semana con Top 10 oportunidades, noticias, ideas y sugerencias de diferenciales. Tirarlo una vez por semana (idealmente domingo). |
| `/idea <texto>` | Anota una idea rápida en `ideas.md` con timestamp. Ej: `/idea sauna de leña con vista al lago`. |
| `/seguir <link o referencia>` | Marca una propiedad para vigilarla específicamente en futuros reportes. |

## Archivos clave que vos podés editar

- **`perfil-busqueda.md`** — Criterios de búsqueda (presupuesto, zonas, must-haves, deal-breakers). Actualizalo cuando cambien tus prioridades.
- **`ideas.md`** — Tus ideas para el proyecto. Editable libre + el comando `/idea` agrega abajo con fecha.
- **`diferenciales.md`** — Catálogo creciente de ideas de diferenciación. Claude lo va alimentando semana a semana.
- **`CLAUDE.md`** — Instrucciones permanentes para Claude. Editar si querés cambiar comportamiento general.

## Archivos que Claude mantiene

- `datos/propiedades.json` — Histórico de propiedades vistas y sus cambios de precio.
- `datos/seguimiento.json` — Lista de propiedades marcadas con `/seguir`.
- `datos/noticias.json` — Noticias ya cubiertas (para no repetir).
- `reportes/YYYY-Www-reporte.html` — Un reporte por semana, abrir en cualquier browser.

## Estado

Proyecto en construcción. Los criterios y fuentes se van afinando con cada reporte.
