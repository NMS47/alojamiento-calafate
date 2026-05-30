# Spec: Sistema de feedback (👍/👎) en reportes semanales

**Fecha:** 2026-05-29  
**Proyecto:** alojamiento-calafate  
**Estado:** Aprobado por usuario

---

## Objetivo

Agregar botones de pulgar arriba/abajo en las tarjetas de propiedades de los reportes HTML. Los votos se persisten automáticamente en `datos/feedback.json` vía GitHub API, y Claude los usa al generar futuros reportes para ajustar el ranking.

---

## Arquitectura general

```
Browser (GitHub Pages)
  ├── Lee feedback.json (GitHub raw) al cargar → aplica estados visuales
  ├── localStorage → estado inmediato y fallback offline
  └── GitHub API (PUT) → actualiza datos/feedback.json en el repo

Claude (local, al generar reporte)
  ├── Lee datos/feedback.json
  ├── Filtra/ajusta ranking según votos
  └── Pre-bake data-voto en cada card del HTML generado
```

---

## Componentes

### 1. Botones en las cards

- Ubicación: al final de cada `.card`, antes del link "Ver anuncio →"
- HTML: dos botones con `data-id` heredado de la card
- Estados visuales:
  - Neutral: outline gris
  - 👍 activo: verde, borde izquierdo de la card en verde
  - 👎 activo: rojo, borde izquierdo de la card en rojo
  - Toggle off: clic en el mismo botón activo lo deselecciona
  - Sincronizando: muestra `···`, luego `✓` o `!` (error)

### 2. Atributos HTML en las cards

Cada `<article class="card">` generado recibe:
- `data-id="<slug>"` — identificador único de la propiedad (mismo que en propiedades.json)
- `data-voto="up|down"` — pre-baked desde feedback.json al momento de generación (opcional, solo si ya fue votada)

### 3. Módulo JS en los reportes

Inline en cada reporte (no archivo externo). Responsabilidades:
1. **Al cargar la página:**
   - Leer config de `localStorage['calafate-feedback-config']` (`{ token, owner, repo }`)
   - Fetch a `https://raw.githubusercontent.com/{owner}/{repo}/main/datos/feedback.json`
   - Merge con `localStorage['calafate-feedback-votes']` (GitHub es fuente de verdad; localStorage aporta votos no sincronizados aún)
   - Aplicar estados visuales a todas las cards
2. **Al votar:**
   - Actualizar localStorage inmediatamente
   - GET GitHub API para obtener SHA del archivo
   - PUT GitHub API con JSON actualizado
   - Mostrar estado de sync en el botón
3. **Si no hay token:**
   - Mostrar aviso al pie: *"Configurá tu token de GitHub para guardar votos automáticamente → [Configurar]"*
   - Formulario inline (no modal) con campos: Token, Owner, Repo
   - Al guardar: almacena en localStorage y recarga el módulo

### 4. `datos/feedback.json`

Schema:
```json
{
  "_meta": {
    "descripcion": "Votos del usuario sobre propiedades vistas en los reportes.",
    "ultima_actualizacion": "YYYY-MM-DD"
  },
  "votos": {
    "<slug-propiedad>": {
      "voto": "up | down",
      "fecha": "YYYY-MM-DD",
      "titulo": "Nombre de la propiedad",
      "tipo": "terreno | casa | chacra | ...",
      "zona": "El Calafate | El Bolsón | ...",
      "superficie_m2": 10000
    }
  }
}
```

Inicializado con `{ "_meta": {...}, "votos": {} }` al crear el sistema.

### 5. Plantilla `_plantilla.html`

Cambios:
- CSS: nuevas clases `.feedback-bar`, `.btn-voto`, `.btn-voto.up`, `.btn-voto.down`, `.btn-voto.active`, `.card.voted-up`, `.card.voted-down`, `.feedback-setup`
- JS: módulo feedback inline (plantilla base)
- Card template: agregar `data-id="{{PROP_ID}}"` y el bloque de botones

### 6. Comando `reporte-semanal.md`

Agregar paso al inicio: leer `datos/feedback.json` e identificar:
- Propiedades con `voto: "down"` → excluir del Top 10 si hay ≥10 candidatas sin voto negativo; si hay menos, incluirlas al final con etiqueta "Ya descartada"
- Patrones de votos positivos (tipo, zona, rango de superficie) → aplicar bonus de +1 a +2 en scores relevantes
- Patrones de votos negativos → aplicar penalización de -1 a -2
- Declarar ajustes explícitamente en el Resumen ejecutivo

### 7. `CLAUDE.md`

Agregar a la sección "Antes de generar un reporte, SIEMPRE leer:":
- `datos/feedback.json` — votos del usuario (filtrar down-votes, ajustar scores por similitud)

---

## Lógica de ajuste de scores

Claude aplica ajustes **moderados** (±1 máximo por dimensión salvo patrón muy claro) basados en:

| Patrón (≥2 votos del mismo tipo) | Dimensión ajustada | Ajuste |
|---|---|---|
| 👍 terrenos >3000m² | Aptitud | +1 |
| 👍 zona específica | Ubicación | +1 |
| 👎 tipo específico (ej: casas pequeñas) | Aptitud | -1 |
| 👎 zona específica | Ubicación | -1 |

Con un solo voto, no se aplica ajuste automático — Claude lo menciona como señal débil. Con 3+ votos consistentes, puede aplicar ±2.

---

## Flujo de datos completo

```
[Usuario vota en GitHub Pages]
  → localStorage actualizado (inmediato)
  → GitHub API actualiza datos/feedback.json (async)

[Usuario corre /reporte-semanal]
  → git pull (trae feedback.json actualizado)
  → Claude lee feedback.json
  → Ajusta ranking y scores
  → Genera HTML con data-id y data-voto pre-baked

[Usuario abre nuevo reporte en GitHub Pages]
  → JS lee feedback.json desde GitHub raw
  → Merge con localStorage
  → Cards muestran estado correcto
```

---

## Casos borde

- **Sin internet al votar:** voto queda en localStorage; se sincroniza al próximo reporte que abra con conexión (el fetch al cargar lo re-intenta)
- **Token vencido/inválido:** muestra `!` rojo en el botón; voto se guarda en localStorage igual
- **Repo privado:** el fetch raw necesita el token; si no hay token, los votos pre-baked del HTML igual muestran el estado correcto
- **Propiedad ya no aparece en el reporte:** el voto queda en feedback.json para historial pero no afecta el ranking si la propiedad no es candidata
- **Cambio de voto:** clic en el otro botón reemplaza el voto anterior en localStorage y en GitHub

---

## Archivos modificados / creados

| Archivo | Acción |
|---|---|
| `datos/feedback.json` | Crear (vacío inicial) |
| `reportes/_plantilla.html` | Modificar — CSS, JS, card template |
| `reportes/2026-W22-reporte.html` | Modificar — mismo CSS/JS/botones |
| `CLAUDE.md` | Modificar — agregar feedback.json a la lista de lectura pre-reporte |
| `.claude/commands/reporte-semanal.md` | Modificar — agregar lógica de feedback al inicio |
| `docs/superpowers/specs/2026-05-29-feedback-votos-design.md` | Este archivo |

---

## Fuera de alcance

- Panel de administración de votos (se manejan viendo los reportes)
- Exportación a CSV
- Feedback de noticias o diferenciales
- Notificaciones push
