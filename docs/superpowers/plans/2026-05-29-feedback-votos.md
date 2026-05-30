# Sistema de feedback (👍/👎) en reportes Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Agregar botones de pulgar arriba/abajo a las tarjetas de propiedades; guardar votos en `datos/feedback.json` vía GitHub API; usar el feedback para ajustar el ranking de reportes futuros.

**Architecture:** Los reportes HTML son estáticos y se sirven desde GitHub Pages. Un módulo JS inline maneja la UI de los botones, la persistencia en localStorage (inmediata) y la sincronización con `datos/feedback.json` vía GitHub API (asíncrona). Claude lee ese archivo antes de generar cada nuevo reporte y ajusta scores/filtros basándose en los votos.

**Tech Stack:** HTML/CSS/JS vanilla, GitHub REST API v3, localStorage.

---

## Mapeo de archivos

| Archivo | Acción | Responsabilidad |
|---|---|---|
| `datos/feedback.json` | Crear | Almacenamiento persistente de votos en el repo |
| `reportes/_plantilla.html` | Modificar | CSS, card template, config form, JS module |
| `reportes/2026-W22-reporte.html` | Modificar | Mismas adiciones para el reporte ya generado |
| `CLAUDE.md` | Modificar | Leer feedback.json antes de cada reporte |
| `.claude/commands/reporte-semanal.md` | Modificar | Aplicar feedback al filtrar y rankear |

---

## Referencia: slugs del Top 10 en `2026-W22-reporte.html`

| Rank | `data-id` | `data-tipo` | `data-zona` | `data-superficie` |
|---|---|---|---|---|
| #1 | `chacra-2ha-pedregoso-elhoyo` | `chacra` | `El Hoyo` | `20000` |
| #2 | `lote-2014m2-entre-rios-lagopuelo` | `terreno` | `Lago Puelo` | `2014` |
| #3 | `lote-6000m2-punta-soberana-lago-calafate` | `terreno` | `El Calafate` | `6000` |
| #4 | `lote-2003m2-laderas-nimez-calafate` | `terreno` | `El Calafate` | `2003` |
| #5 | `lotes-1250m2-golondrinas-lagopuelo` | `terreno` | `Lago Puelo` | `1250` |
| #6 | `lote-8040m2-500m-lago-calafate` | `terreno` | `El Calafate` | `8040` |
| #7 | `fracciones-3800m2-elhoyo` | `terreno` | `El Hoyo` | `3800` |
| #8 | `lotes-1244m2-vista-lago-calafate` | `terreno` | `El Calafate` | `1244` |
| #9 | `casa-2dptos-centro-bolson` | `casa+dptos` | `El Bolsón` | _(omitir atributo)_ |
| #10 | `casa-a-terminar-buena-vista-bolson` | `casa` | `El Bolsón` | _(omitir atributo)_ |

---

## CSS a agregar (mismo bloque para `_plantilla.html` y `2026-W22-reporte.html`)

Agregar justo antes de `</style>`:

```css
  /* FEEDBACK */
  .feedback-bar { display: flex; gap: 8px; margin-top: 12px; padding-top: 10px; border-top: 1px solid var(--border); }
  .btn-voto { flex: 1; padding: 6px 10px; border-radius: 6px; border: 1px solid var(--border); background: transparent; color: var(--text-muted); cursor: pointer; font-size: 13px; transition: all 0.15s; }
  .btn-voto:hover { border-color: var(--text-muted); color: var(--text); }
  .btn-voto.up.active { background: rgba(93,187,99,0.15); border-color: var(--good); color: var(--good); }
  .btn-voto.down.active { background: rgba(217,101,101,0.15); border-color: var(--bad); color: var(--bad); }
  .card.voted-up { border-left: 3px solid var(--good); }
  .card.voted-down { border-left: 3px solid var(--bad); }
  .feedback-setup { margin-top: 32px; padding: 16px; background: var(--bg-card); border: 1px solid var(--border); border-radius: 8px; font-size: 13px; color: var(--text-muted); }
  .feedback-setup label { display: block; }
  .feedback-setup input { width: 100%; margin: 4px 0 10px; padding: 6px 10px; background: var(--bg); border: 1px solid var(--border); border-radius: 4px; color: var(--text); font-size: 13px; }
  .feedback-setup .feedback-save-btn { padding: 6px 16px; border-radius: 4px; border: none; background: var(--accent); color: #fff; cursor: pointer; font-size: 13px; }
```

---

## HTML de config form (mismo para ambos archivos)

Agregar justo antes del `</div>` que cierra `.container` (antes de `</div>` + `</body>`):

```html
  <div class="feedback-setup" id="feedback-setup" style="display:none;">
    <span id="feedback-config-btn" style="cursor:pointer; color:var(--accent);">⚙ Configurar votos automáticos (GitHub)</span>
    <div id="feedback-config-form" style="display:none; margin-top:12px;">
      <label>GitHub Personal Access Token (scope: Contents → write)
        <input type="password" id="feedback-token" placeholder="ghp_...">
      </label>
      <label>Owner (tu usuario u organización de GitHub)
        <input type="text" id="feedback-owner" placeholder="tu-usuario">
      </label>
      <label>Repo (nombre del repositorio)
        <input type="text" id="feedback-repo" placeholder="alojamiento-calafate">
      </label>
      <button class="feedback-save-btn" id="feedback-config-save">Guardar configuración</button>
      <p style="margin-top:8px; color:var(--text-muted); font-size:12px;">El token se guarda solo en este navegador (localStorage). Necesita permiso de escritura en Contents del repo.</p>
    </div>
  </div>
```

---

## JS module (mismo para ambos archivos)

Agregar como `<script>` justo antes de `</body>`:

```html
<script>
(function() {
  var VOTES_KEY = 'calafate-votes';
  var CONFIG_KEY = 'calafate-config';
  var PENDING_KEY = 'calafate-pending';

  function getConfig() {
    try { return JSON.parse(localStorage.getItem(CONFIG_KEY)); } catch(e) { return null; }
  }
  function getObj(key) {
    try { return JSON.parse(localStorage.getItem(key)) || {}; } catch(e) { return {}; }
  }
  function setObj(key, val) { localStorage.setItem(key, JSON.stringify(val)); }

  function fetchGH(config) {
    return fetch(
      'https://raw.githubusercontent.com/' + config.owner + '/' + config.repo + '/main/datos/feedback.json?t=' + Date.now()
    ).then(function(r) {
      if (!r.ok) return null;
      return r.json().then(function(d) { return d.votos || {}; });
    }).catch(function() { return null; });
  }

  function pushGH(config, votes) {
    var url = 'https://api.github.com/repos/' + config.owner + '/' + config.repo + '/contents/datos/feedback.json';
    var hdrs = { 'Authorization': 'token ' + config.token, 'Accept': 'application/vnd.github.v3+json' };
    return fetch(url, { headers: hdrs })
      .then(function(r) {
        if (!r.ok) throw new Error('GET failed');
        return r.json();
      })
      .then(function(d) {
        var body = {
          _meta: { descripcion: 'Votos del usuario sobre propiedades.', ultima_actualizacion: new Date().toISOString().split('T')[0] },
          votos: votes
        };
        var encoded = btoa(unescape(encodeURIComponent(JSON.stringify(body, null, 2))));
        return fetch(url, {
          method: 'PUT',
          headers: Object.assign({}, hdrs, { 'Content-Type': 'application/json' }),
          body: JSON.stringify({ message: 'feedback: ' + new Date().toISOString().split('T')[0], content: encoded, sha: d.sha })
        });
      })
      .then(function(r) { if (!r.ok) throw new Error('PUT failed'); });
  }

  function paint(votes) {
    document.querySelectorAll('.card[data-id]').forEach(function(card) {
      var v = votes[card.dataset.id];
      card.classList.remove('voted-up', 'voted-down');
      card.querySelectorAll('.btn-voto').forEach(function(b) { b.classList.remove('active'); });
      if (v) {
        card.classList.add('voted-' + v.voto);
        var btn = card.querySelector('.btn-voto.' + v.voto);
        if (btn) btn.classList.add('active');
      }
    });
  }

  function vote(card, tipo) {
    var id = card.dataset.id;
    var votes = getObj(VOTES_KEY);
    var pending = getObj(PENDING_KEY);

    if (votes[id] && votes[id].voto === tipo) {
      delete votes[id];
      delete pending[id];
    } else {
      var entry = {
        voto: tipo,
        fecha: new Date().toISOString().split('T')[0],
        titulo: (card.querySelector('h3') || {}).textContent || '',
        tipo: card.dataset.tipo || '',
        zona: card.dataset.zona || '',
        superficie_m2: parseInt(card.dataset.superficie) || null
      };
      votes[id] = entry;
      pending[id] = entry;
    }
    setObj(VOTES_KEY, votes);
    setObj(PENDING_KEY, pending);
    paint(votes);

    var config = getConfig();
    if (!config) return;

    var activeBtn = card.querySelector('.btn-voto.' + tipo);
    var orig = activeBtn ? activeBtn.textContent : '';
    if (activeBtn) activeBtn.textContent = '···';

    pushGH(config, votes).then(function() {
      var p = getObj(PENDING_KEY);
      delete p[id];
      setObj(PENDING_KEY, p);
      if (activeBtn) {
        activeBtn.textContent = '✓';
        setTimeout(function() { activeBtn.textContent = orig; }, 1500);
      }
    }).catch(function() {
      if (activeBtn) {
        activeBtn.textContent = '!';
        setTimeout(function() { activeBtn.textContent = orig; }, 2000);
      }
    });
  }

  function init() {
    var config = getConfig();
    var votes = getObj(VOTES_KEY);
    var pending = getObj(PENDING_KEY);

    if (config) {
      fetchGH(config).then(function(ghVotes) {
        if (ghVotes) {
          votes = Object.assign({}, ghVotes, pending);
          setObj(VOTES_KEY, votes);
          paint(votes);
          if (Object.keys(pending).length > 0) {
            pushGH(config, votes).then(function() { setObj(PENDING_KEY, {}); }).catch(function() {});
          }
        }
      });
    }

    paint(votes);

    document.querySelectorAll('.btn-voto').forEach(function(btn) {
      btn.addEventListener('click', function(e) {
        e.preventDefault();
        var card = btn.closest('.card[data-id]');
        if (card) vote(card, btn.classList.contains('up') ? 'up' : 'down');
      });
    });

    var setup = document.getElementById('feedback-setup');
    var configBtn = document.getElementById('feedback-config-btn');
    var configForm = document.getElementById('feedback-config-form');
    var configSave = document.getElementById('feedback-config-save');

    if (setup) setup.style.display = config ? 'none' : 'block';

    if (configBtn) {
      configBtn.addEventListener('click', function() {
        configForm.style.display = configForm.style.display === 'none' ? 'block' : 'none';
      });
    }

    if (configSave) {
      configSave.addEventListener('click', function() {
        var token = (document.getElementById('feedback-token') || {}).value || '';
        var owner = (document.getElementById('feedback-owner') || {}).value || '';
        var repo = (document.getElementById('feedback-repo') || {}).value || '';
        token = token.trim(); owner = owner.trim(); repo = repo.trim();
        if (token && owner && repo) {
          setObj(CONFIG_KEY, { token: token, owner: owner, repo: repo });
          if (setup) setup.style.display = 'none';
          init();
        }
      });
    }
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
  } else {
    init();
  }
})();
</script>
```

---

## Feedback bar HTML (agregar a cada card)

Insertar justo antes de `<p><a href="..." target="_blank" rel="noopener">Ver anuncio`:

```html
        <div class="feedback-bar">
          <button class="btn-voto up">👍 Me interesa</button>
          <button class="btn-voto down">👎 Descartar</button>
        </div>
```

---

## Task 1: Crear `datos/feedback.json`

**Files:**
- Create: `datos/feedback.json`

- [ ] **Crear el archivo con estructura vacía**

Contenido exacto:
```json
{
  "_meta": {
    "descripcion": "Votos del usuario sobre propiedades vistas en los reportes.",
    "ultima_actualizacion": "2026-05-29"
  },
  "votos": {}
}
```

- [ ] **Verificar que el JSON es válido**

```powershell
Get-Content "datos/feedback.json" | ConvertFrom-Json
```
Expected: objeto con `_meta` y `votos`.

- [ ] **Commit**

```bash
git add datos/feedback.json
git commit -m "feat: crear datos/feedback.json vacío para votos de propiedades"
```

---

## Task 2: Actualizar `_plantilla.html`

**Files:**
- Modify: `reportes/_plantilla.html`

La plantilla tiene estas líneas clave (leer el archivo antes de editar):
- `</style>` al final del bloque CSS
- `      <article class="card">` en el bloque de ejemplo de card
- `        <div class="alineacion">{{ALINEACION_IDEAS}}</div>` antes del link
- `        <p><a href="{{URL_PROPIEDAD}}"` — el link
- `</div>` que cierra `.container` (última línea antes de `</body>`)

- [ ] **Agregar CSS de feedback** — insertar el bloque CSS completo (ver sección "CSS a agregar" arriba) justo antes de `</style>`

El old_string a buscar en la plantilla:
```
  @media (max-width: 720px) {
    .cambios-grid { grid-template-columns: 1fr; }
  }
</style>
```

El new_string:
```
  @media (max-width: 720px) {
    .cambios-grid { grid-template-columns: 1fr; }
  }
  /* FEEDBACK */
  .feedback-bar { display: flex; gap: 8px; margin-top: 12px; padding-top: 10px; border-top: 1px solid var(--border); }
  .btn-voto { flex: 1; padding: 6px 10px; border-radius: 6px; border: 1px solid var(--border); background: transparent; color: var(--text-muted); cursor: pointer; font-size: 13px; transition: all 0.15s; }
  .btn-voto:hover { border-color: var(--text-muted); color: var(--text); }
  .btn-voto.up.active { background: rgba(93,187,99,0.15); border-color: var(--good); color: var(--good); }
  .btn-voto.down.active { background: rgba(217,101,101,0.15); border-color: var(--bad); color: var(--bad); }
  .card.voted-up { border-left: 3px solid var(--good); }
  .card.voted-down { border-left: 3px solid var(--bad); }
  .feedback-setup { margin-top: 32px; padding: 16px; background: var(--bg-card); border: 1px solid var(--border); border-radius: 8px; font-size: 13px; color: var(--text-muted); }
  .feedback-setup label { display: block; }
  .feedback-setup input { width: 100%; margin: 4px 0 10px; padding: 6px 10px; background: var(--bg); border: 1px solid var(--border); border-radius: 4px; color: var(--text); font-size: 13px; }
  .feedback-setup .feedback-save-btn { padding: 6px 16px; border-radius: 4px; border: none; background: var(--accent); color: #fff; cursor: pointer; font-size: 13px; }
</style>
```

- [ ] **Actualizar el tag de apertura de la card de ejemplo** — agregar data attributes al `<article class="card">`

old_string:
```
      <article class="card">
```

new_string:
```
      <article class="card" data-id="{{PROP_ID}}" data-tipo="{{TIPO}}" data-zona="{{ZONA_SIMPLE}}" data-superficie="{{SUPERFICIE_M2}}">
```

- [ ] **Agregar feedback bar dentro de la card de ejemplo** — insertar antes del link

old_string:
```
        <div class="alineacion">{{ALINEACION_IDEAS}}</div>
        <p><a href="{{URL_PROPIEDAD}}" target="_blank" rel="noopener">Ver anuncio →</a></p>
```

new_string:
```
        <div class="alineacion">{{ALINEACION_IDEAS}}</div>
        <div class="feedback-bar">
          <button class="btn-voto up">👍 Me interesa</button>
          <button class="btn-voto down">👎 Descartar</button>
        </div>
        <p><a href="{{URL_PROPIEDAD}}" target="_blank" rel="noopener">Ver anuncio →</a></p>
```

- [ ] **Agregar config form** — insertar antes del `</div>` que cierra `.container`

old_string:
```
</div>
</body>
</html>
```

new_string:
```
  <div class="feedback-setup" id="feedback-setup" style="display:none;">
    <span id="feedback-config-btn" style="cursor:pointer; color:var(--accent);">⚙ Configurar votos automáticos (GitHub)</span>
    <div id="feedback-config-form" style="display:none; margin-top:12px;">
      <label>GitHub Personal Access Token (scope: Contents → write)
        <input type="password" id="feedback-token" placeholder="ghp_...">
      </label>
      <label>Owner (tu usuario u organización de GitHub)
        <input type="text" id="feedback-owner" placeholder="tu-usuario">
      </label>
      <label>Repo (nombre del repositorio)
        <input type="text" id="feedback-repo" placeholder="alojamiento-calafate">
      </label>
      <button class="feedback-save-btn" id="feedback-config-save">Guardar configuración</button>
      <p style="margin-top:8px; color:var(--text-muted); font-size:12px;">El token se guarda solo en este navegador (localStorage). Necesita permiso de escritura en Contents del repo.</p>
    </div>
  </div>
</div>
</body>
</html>
```

- [ ] **Agregar JS module** — insertar el `<script>` completo de la sección **"JS module"** definida al inicio de este plan (el bloque que empieza con `<script>\n(function() {` y termina en `})();\n</script>`) justo antes del `</body>` recién puesto.

old_string:
```
</body>
</html>
```

new_string: el `<script>...(function() { ... })();\n</script>` completo de la sección "JS module", seguido de `\n</body>\n</html>`. El script es idéntico al incluido en Task 5 — copiar de allí para evitar divergencias.

- [ ] **Commit**

```bash
git add reportes/_plantilla.html
git commit -m "feat: agregar feedback buttons a _plantilla.html (CSS + card template + JS)"
```

---

## Task 3: Actualizar `2026-W22-reporte.html` — CSS

**Files:**
- Modify: `reportes/2026-W22-reporte.html`

- [ ] **Agregar CSS de feedback** — insertar el bloque CSS justo antes de `</style>` (que está en la línea 193)

old_string:
```
  .limitaciones { background: rgba(229, 169, 59, 0.08); border-left: 3px solid var(--warn); padding: 12px 16px; border-radius: 0 8px 8px 0; }
  .badge-nuevo { display: inline-block; background: rgba(93,187,99,0.15); color: var(--good); font-size: 11px; padding: 1px 7px; border-radius: 8px; margin-left: 6px; }
  @media (max-width: 720px) {
    .cambios-grid { grid-template-columns: 1fr; }
  }
</style>
```

new_string:
```
  .limitaciones { background: rgba(229, 169, 59, 0.08); border-left: 3px solid var(--warn); padding: 12px 16px; border-radius: 0 8px 8px 0; }
  .badge-nuevo { display: inline-block; background: rgba(93,187,99,0.15); color: var(--good); font-size: 11px; padding: 1px 7px; border-radius: 8px; margin-left: 6px; }
  @media (max-width: 720px) {
    .cambios-grid { grid-template-columns: 1fr; }
  }
  /* FEEDBACK */
  .feedback-bar { display: flex; gap: 8px; margin-top: 12px; padding-top: 10px; border-top: 1px solid var(--border); }
  .btn-voto { flex: 1; padding: 6px 10px; border-radius: 6px; border: 1px solid var(--border); background: transparent; color: var(--text-muted); cursor: pointer; font-size: 13px; transition: all 0.15s; }
  .btn-voto:hover { border-color: var(--text-muted); color: var(--text); }
  .btn-voto.up.active { background: rgba(93,187,99,0.15); border-color: var(--good); color: var(--good); }
  .btn-voto.down.active { background: rgba(217,101,101,0.15); border-color: var(--bad); color: var(--bad); }
  .card.voted-up { border-left: 3px solid var(--good); }
  .card.voted-down { border-left: 3px solid var(--bad); }
  .feedback-setup { margin-top: 32px; padding: 16px; background: var(--bg-card); border: 1px solid var(--border); border-radius: 8px; font-size: 13px; color: var(--text-muted); }
  .feedback-setup label { display: block; }
  .feedback-setup input { width: 100%; margin: 4px 0 10px; padding: 6px 10px; background: var(--bg); border: 1px solid var(--border); border-radius: 4px; color: var(--text); font-size: 13px; }
  .feedback-setup .feedback-save-btn { padding: 6px 16px; border-radius: 4px; border: none; background: var(--accent); color: #fff; cursor: pointer; font-size: 13px; }
</style>
```

- [ ] **Commit parcial**

```bash
git add reportes/2026-W22-reporte.html
git commit -m "feat: agregar CSS de feedback a 2026-W22-reporte.html"
```

---

## Task 4: Actualizar `2026-W22-reporte.html` — data attributes y botones en los 10 cards

**Files:**
- Modify: `reportes/2026-W22-reporte.html`

Para cada card: (1) agregar data attributes al `<article>`, (2) agregar feedback bar antes del link.

- [ ] **Card #1 — Chacra El Hoyo**

old_string:
```
      <!-- #1 -->
      <article class="card">
```
new_string:
```
      <!-- #1 -->
      <article class="card" data-id="chacra-2ha-pedregoso-elhoyo" data-tipo="chacra" data-zona="El Hoyo" data-superficie="20000">
```

old_string (buscar el link de la card #1):
```
        <p><a href="https://www.rioazulpropiedades.com/p/5065034-Chacra-en-Venta-en-El-Hoyo-el-hoyo" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #2 -->
```
new_string:
```
        <div class="feedback-bar">
          <button class="btn-voto up">👍 Me interesa</button>
          <button class="btn-voto down">👎 Descartar</button>
        </div>
        <p><a href="https://www.rioazulpropiedades.com/p/5065034-Chacra-en-Venta-en-El-Hoyo-el-hoyo" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #2 -->
```

- [ ] **Card #2 — Lote Paraje Entre Ríos, Lago Puelo**

old_string:
```
      <!-- #2 -->
      <article class="card">
```
new_string:
```
      <!-- #2 -->
      <article class="card" data-id="lote-2014m2-entre-rios-lagopuelo" data-tipo="terreno" data-zona="Lago Puelo" data-superficie="2014">
```

Leer el archivo para encontrar el link de la card #2 y agregar el feedback bar antes. El patrón es `href="https://www.rioazulpropiedades.com/p/4288358-Terreno-en-Venta-en-Lago-Puelo-lago-puelo"`.

old_string:
```
        <p><a href="https://www.rioazulpropiedades.com/p/4288358-Terreno-en-Venta-en-Lago-Puelo-lago-puelo" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #3 -->
```
new_string:
```
        <div class="feedback-bar">
          <button class="btn-voto up">👍 Me interesa</button>
          <button class="btn-voto down">👎 Descartar</button>
        </div>
        <p><a href="https://www.rioazulpropiedades.com/p/4288358-Terreno-en-Venta-en-Lago-Puelo-lago-puelo" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #3 -->
```

- [ ] **Card #3 — Lote 6000 m² Punta Soberana, El Calafate**

old_string:
```
      <!-- #3 -->
      <article class="card">
```
new_string:
```
      <!-- #3 -->
      <article class="card" data-id="lote-6000m2-punta-soberana-lago-calafate" data-tipo="terreno" data-zona="El Calafate" data-superficie="6000">
```

Buscar `href="https://www.zonaprop.com.ar/propiedades/clasificado/vecltrin-terreno-en-el-calafate-58923562.html"` y agregar feedback bar antes:

old_string:
```
        <p><a href="https://www.zonaprop.com.ar/propiedades/clasificado/vecltrin-terreno-en-el-calafate-58923562.html" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #4 -->
```
new_string:
```
        <div class="feedback-bar">
          <button class="btn-voto up">👍 Me interesa</button>
          <button class="btn-voto down">👎 Descartar</button>
        </div>
        <p><a href="https://www.zonaprop.com.ar/propiedades/clasificado/vecltrin-terreno-en-el-calafate-58923562.html" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #4 -->
```

- [ ] **Card #4 — Lote 2003 m² Laderas de Nimez**

old_string:
```
      <!-- #4 -->
      <article class="card">
```
new_string:
```
      <!-- #4 -->
      <article class="card" data-id="lote-2003m2-laderas-nimez-calafate" data-tipo="terreno" data-zona="El Calafate" data-superficie="2003">
```

Buscar `href="https://www.zonaprop.com.ar/propiedades/clasificado/vecltrin-terreno-en-laderas-de-nimez-el-calafate-59012220.html"` y agregar feedback bar antes:

old_string:
```
        <p><a href="https://www.zonaprop.com.ar/propiedades/clasificado/vecltrin-terreno-en-laderas-de-nimez-el-calafate-59012220.html" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #5 -->
```
new_string:
```
        <div class="feedback-bar">
          <button class="btn-voto up">👍 Me interesa</button>
          <button class="btn-voto down">👎 Descartar</button>
        </div>
        <p><a href="https://www.zonaprop.com.ar/propiedades/clasificado/vecltrin-terreno-en-laderas-de-nimez-el-calafate-59012220.html" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #5 -->
```

- [ ] **Card #5 — Lotes Las Golondrinas, Lago Puelo**

old_string:
```
      <!-- #5 -->
      <article class="card">
```
new_string:
```
      <!-- #5 -->
      <article class="card" data-id="lotes-1250m2-golondrinas-lagopuelo" data-tipo="terreno" data-zona="Lago Puelo" data-superficie="1250">
```

Buscar `href="https://www.rioazulpropiedades.com/p/549787-Terreno-en-Venta-en-Las-Golondrinas-Lago-Puelo,-Suizo-Argentina"` y agregar feedback bar:

old_string:
```
        <p><a href="https://www.rioazulpropiedades.com/p/549787-Terreno-en-Venta-en-Las-Golondrinas-Lago-Puelo,-Suizo-Argentina" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #6 -->
```
new_string:
```
        <div class="feedback-bar">
          <button class="btn-voto up">👍 Me interesa</button>
          <button class="btn-voto down">👎 Descartar</button>
        </div>
        <p><a href="https://www.rioazulpropiedades.com/p/549787-Terreno-en-Venta-en-Las-Golondrinas-Lago-Puelo,-Suizo-Argentina" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #6 -->
```

- [ ] **Card #6 — Lote 8040 m² a 500m del lago**

old_string:
```
      <!-- #6 -->
      <article class="card">
```
new_string:
```
      <!-- #6 -->
      <article class="card" data-id="lote-8040m2-500m-lago-calafate" data-tipo="terreno" data-zona="El Calafate" data-superficie="8040">
```

Buscar `href="https://www.zonaprop.com.ar/propiedades/clasificado/vecltrpa-oportunidad-unica-en-el-calafate-58123913.html"` y agregar feedback bar:

old_string:
```
        <p><a href="https://www.zonaprop.com.ar/propiedades/clasificado/vecltrpa-oportunidad-unica-en-el-calafate-58123913.html" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #7 -->
```
new_string:
```
        <div class="feedback-bar">
          <button class="btn-voto up">👍 Me interesa</button>
          <button class="btn-voto down">👎 Descartar</button>
        </div>
        <p><a href="https://www.zonaprop.com.ar/propiedades/clasificado/vecltrpa-oportunidad-unica-en-el-calafate-58123913.html" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #7 -->
```

- [ ] **Card #7 — Fracciones 3800 m² El Hoyo**

old_string:
```
      <!-- #7 -->
      <article class="card">
```
new_string:
```
      <!-- #7 -->
      <article class="card" data-id="fracciones-3800m2-elhoyo" data-tipo="terreno" data-zona="El Hoyo" data-superficie="3800">
```

Buscar `href="https://www.rioazulpropiedades.com/p/5068610-Terreno-en-Venta-en-El-Hoyo-El-Hoyo"` y agregar feedback bar:

old_string:
```
        <p><a href="https://www.rioazulpropiedades.com/p/5068610-Terreno-en-Venta-en-El-Hoyo-El-Hoyo" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #8 -->
```
new_string:
```
        <div class="feedback-bar">
          <button class="btn-voto up">👍 Me interesa</button>
          <button class="btn-voto down">👎 Descartar</button>
        </div>
        <p><a href="https://www.rioazulpropiedades.com/p/5068610-Terreno-en-Venta-en-El-Hoyo-El-Hoyo" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #8 -->
```

- [ ] **Card #8 — 2 Lotes 1244 m² vista lago**

old_string:
```
      <!-- #8 -->
      <article class="card">
```
new_string:
```
      <!-- #8 -->
      <article class="card" data-id="lotes-1244m2-vista-lago-calafate" data-tipo="terreno" data-zona="El Calafate" data-superficie="1244">
```

Buscar `href="https://www.zonaprop.com.ar/propiedades/clasificado/vecltrin-terreno-en-venta-en-el-calafate-con-vista-al-lago-56076929.html"` y agregar feedback bar:

old_string:
```
        <p><a href="https://www.zonaprop.com.ar/propiedades/clasificado/vecltrin-terreno-en-venta-en-el-calafate-con-vista-al-lago-56076929.html" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #9 -->
```
new_string:
```
        <div class="feedback-bar">
          <button class="btn-voto up">👍 Me interesa</button>
          <button class="btn-voto down">👎 Descartar</button>
        </div>
        <p><a href="https://www.zonaprop.com.ar/propiedades/clasificado/vecltrin-terreno-en-venta-en-el-calafate-con-vista-al-lago-56076929.html" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #9 -->
```

- [ ] **Card #9 — Casa céntrica + 2 dptos El Bolsón** _(sin data-superficie)_

old_string:
```
      <!-- #9 -->
      <article class="card">
```
new_string:
```
      <!-- #9 -->
      <article class="card" data-id="casa-2dptos-centro-bolson" data-tipo="casa+dptos" data-zona="El Bolsón">
```

Buscar `href="https://www.rioazulpropiedades.com/p/6251879-Casa-en-Venta-en-Centro-Casa-centrica-en-El-Bolson,-sobre-Calle-Viamonte"` y agregar feedback bar:

old_string:
```
        <p><a href="https://www.rioazulpropiedades.com/p/6251879-Casa-en-Venta-en-Centro-Casa-centrica-en-El-Bolson,-sobre-Calle-Viamonte" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #10 -->
```
new_string:
```
        <div class="feedback-bar">
          <button class="btn-voto up">👍 Me interesa</button>
          <button class="btn-voto down">👎 Descartar</button>
        </div>
        <p><a href="https://www.rioazulpropiedades.com/p/6251879-Casa-en-Venta-en-Centro-Casa-centrica-en-El-Bolson,-sobre-Calle-Viamonte" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

      <!-- #10 -->
```

- [ ] **Card #10 — Casa a terminar El Bolsón** _(sin data-superficie)_

old_string:
```
      <!-- #10 -->
      <article class="card">
```
new_string:
```
      <!-- #10 -->
      <article class="card" data-id="casa-a-terminar-buena-vista-bolson" data-tipo="casa" data-zona="El Bolsón">
```

Buscar `href="https://www.rioazulpropiedades.com/p/4625145-Casa-en-Venta-en-El-Bolson-bolson"` y agregar feedback bar. Esta es la última card; el `</article>` que sigue cierra el grid. Leer el contexto para asegurarse.

old_string:
```
        <p><a href="https://www.rioazulpropiedades.com/p/4625145-Casa-en-Venta-en-El-Bolson-bolson" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

    </div>
  </section>
```
new_string:
```
        <div class="feedback-bar">
          <button class="btn-voto up">👍 Me interesa</button>
          <button class="btn-voto down">👎 Descartar</button>
        </div>
        <p><a href="https://www.rioazulpropiedades.com/p/4625145-Casa-en-Venta-en-El-Bolson-bolson" target="_blank" rel="noopener">Ver anuncio &rarr;</a></p>
      </article>

    </div>
  </section>
```

- [ ] **Commit**

```bash
git add reportes/2026-W22-reporte.html
git commit -m "feat: agregar data-id y feedback bars a los 10 cards de 2026-W22"
```

---

## Task 5: Agregar config form y JS a `2026-W22-reporte.html`

**Files:**
- Modify: `reportes/2026-W22-reporte.html`

- [ ] **Agregar config form y JS** — reemplazar el cierre del documento

old_string (últimas 3 líneas del archivo):
```
</div>
</body>
</html>
```

new_string:
```
  <div class="feedback-setup" id="feedback-setup" style="display:none;">
    <span id="feedback-config-btn" style="cursor:pointer; color:var(--accent);">⚙ Configurar votos automáticos (GitHub)</span>
    <div id="feedback-config-form" style="display:none; margin-top:12px;">
      <label>GitHub Personal Access Token (scope: Contents → write)
        <input type="password" id="feedback-token" placeholder="ghp_...">
      </label>
      <label>Owner (tu usuario u organización de GitHub)
        <input type="text" id="feedback-owner" placeholder="tu-usuario">
      </label>
      <label>Repo (nombre del repositorio)
        <input type="text" id="feedback-repo" placeholder="alojamiento-calafate">
      </label>
      <button class="feedback-save-btn" id="feedback-config-save">Guardar configuración</button>
      <p style="margin-top:8px; color:var(--text-muted); font-size:12px;">El token se guarda solo en este navegador (localStorage). Necesita permiso de escritura en Contents del repo. <a href="https://github.com/settings/tokens/new?scopes=repo&description=alojamiento-calafate-feedback" target="_blank" rel="noopener" style="color:var(--link);">Generar token →</a></p>
    </div>
  </div>
</div>
<script>
(function() {
  var VOTES_KEY = 'calafate-votes';
  var CONFIG_KEY = 'calafate-config';
  var PENDING_KEY = 'calafate-pending';

  function getConfig() {
    try { return JSON.parse(localStorage.getItem(CONFIG_KEY)); } catch(e) { return null; }
  }
  function getObj(key) {
    try { return JSON.parse(localStorage.getItem(key)) || {}; } catch(e) { return {}; }
  }
  function setObj(key, val) { localStorage.setItem(key, JSON.stringify(val)); }

  function fetchGH(config) {
    return fetch(
      'https://raw.githubusercontent.com/' + config.owner + '/' + config.repo + '/main/datos/feedback.json?t=' + Date.now()
    ).then(function(r) {
      if (!r.ok) return null;
      return r.json().then(function(d) { return d.votos || {}; });
    }).catch(function() { return null; });
  }

  function pushGH(config, votes) {
    var url = 'https://api.github.com/repos/' + config.owner + '/' + config.repo + '/contents/datos/feedback.json';
    var hdrs = { 'Authorization': 'token ' + config.token, 'Accept': 'application/vnd.github.v3+json' };
    return fetch(url, { headers: hdrs })
      .then(function(r) {
        if (!r.ok) throw new Error('GET failed');
        return r.json();
      })
      .then(function(d) {
        var body = {
          _meta: { descripcion: 'Votos del usuario sobre propiedades.', ultima_actualizacion: new Date().toISOString().split('T')[0] },
          votos: votes
        };
        var encoded = btoa(unescape(encodeURIComponent(JSON.stringify(body, null, 2))));
        return fetch(url, {
          method: 'PUT',
          headers: Object.assign({}, hdrs, { 'Content-Type': 'application/json' }),
          body: JSON.stringify({ message: 'feedback: ' + new Date().toISOString().split('T')[0], content: encoded, sha: d.sha })
        });
      })
      .then(function(r) { if (!r.ok) throw new Error('PUT failed'); });
  }

  function paint(votes) {
    document.querySelectorAll('.card[data-id]').forEach(function(card) {
      var v = votes[card.dataset.id];
      card.classList.remove('voted-up', 'voted-down');
      card.querySelectorAll('.btn-voto').forEach(function(b) { b.classList.remove('active'); });
      if (v) {
        card.classList.add('voted-' + v.voto);
        var btn = card.querySelector('.btn-voto.' + v.voto);
        if (btn) btn.classList.add('active');
      }
    });
  }

  function vote(card, tipo) {
    var id = card.dataset.id;
    var votes = getObj(VOTES_KEY);
    var pending = getObj(PENDING_KEY);

    if (votes[id] && votes[id].voto === tipo) {
      delete votes[id];
      delete pending[id];
    } else {
      var entry = {
        voto: tipo,
        fecha: new Date().toISOString().split('T')[0],
        titulo: (card.querySelector('h3') || {}).textContent || '',
        tipo: card.dataset.tipo || '',
        zona: card.dataset.zona || '',
        superficie_m2: parseInt(card.dataset.superficie) || null
      };
      votes[id] = entry;
      pending[id] = entry;
    }
    setObj(VOTES_KEY, votes);
    setObj(PENDING_KEY, pending);
    paint(votes);

    var config = getConfig();
    if (!config) return;

    var activeBtn = card.querySelector('.btn-voto.' + tipo);
    var orig = activeBtn ? activeBtn.textContent : '';
    if (activeBtn) activeBtn.textContent = '···';

    pushGH(config, votes).then(function() {
      var p = getObj(PENDING_KEY);
      delete p[id];
      setObj(PENDING_KEY, p);
      if (activeBtn) {
        activeBtn.textContent = '✓';
        setTimeout(function() { activeBtn.textContent = orig; }, 1500);
      }
    }).catch(function() {
      if (activeBtn) {
        activeBtn.textContent = '!';
        setTimeout(function() { activeBtn.textContent = orig; }, 2000);
      }
    });
  }

  function init() {
    var config = getConfig();
    var votes = getObj(VOTES_KEY);
    var pending = getObj(PENDING_KEY);

    if (config) {
      fetchGH(config).then(function(ghVotes) {
        if (ghVotes) {
          votes = Object.assign({}, ghVotes, pending);
          setObj(VOTES_KEY, votes);
          paint(votes);
          if (Object.keys(pending).length > 0) {
            pushGH(config, votes).then(function() { setObj(PENDING_KEY, {}); }).catch(function() {});
          }
        }
      });
    }

    paint(votes);

    document.querySelectorAll('.btn-voto').forEach(function(btn) {
      btn.addEventListener('click', function(e) {
        e.preventDefault();
        var card = btn.closest('.card[data-id]');
        if (card) vote(card, btn.classList.contains('up') ? 'up' : 'down');
      });
    });

    var setup = document.getElementById('feedback-setup');
    var configBtn = document.getElementById('feedback-config-btn');
    var configForm = document.getElementById('feedback-config-form');
    var configSave = document.getElementById('feedback-config-save');

    if (setup) setup.style.display = config ? 'none' : 'block';

    if (configBtn) {
      configBtn.addEventListener('click', function() {
        configForm.style.display = configForm.style.display === 'none' ? 'block' : 'none';
      });
    }

    if (configSave) {
      configSave.addEventListener('click', function() {
        var token = (document.getElementById('feedback-token') || {}).value || '';
        var owner = (document.getElementById('feedback-owner') || {}).value || '';
        var repo = (document.getElementById('feedback-repo') || {}).value || '';
        token = token.trim(); owner = owner.trim(); repo = repo.trim();
        if (token && owner && repo) {
          setObj(CONFIG_KEY, { token: token, owner: owner, repo: repo });
          if (setup) setup.style.display = 'none';
          init();
        }
      });
    }
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
  } else {
    init();
  }
})();
</script>
</body>
</html>
```

- [ ] **Verificar en browser** — abrir `reportes/2026-W22-reporte.html` en el browser:
  1. Las 10 cards muestran dos botones al final (👍 Me interesa / 👎 Descartar)
  2. Hay un aviso "⚙ Configurar votos automáticos" al pie de la página
  3. Clic en 👍 en la card #1 → el botón se pone verde, el borde izquierdo de la card se vuelve verde
  4. Clic en 👎 en la card #2 → rojo
  5. Clic en el mismo botón activo → lo deselecciona (toggle)
  6. Clic en 👍 después de haber votado 👎 → cambia al nuevo voto
  7. Verificar en DevTools → Application → localStorage → `calafate-votes` tiene las entradas

- [ ] **Commit**

```bash
git add reportes/2026-W22-reporte.html
git commit -m "feat: agregar config form y JS de feedback a 2026-W22-reporte.html"
```

---

## Task 6: Actualizar `CLAUDE.md` y `reporte-semanal.md`

**Files:**
- Modify: `CLAUDE.md`
- Modify: `.claude/commands/reporte-semanal.md`

- [ ] **Agregar `feedback.json` a la lista de lectura en `CLAUDE.md`**

old_string:
```
## Antes de generar un reporte, SIEMPRE leer:

1. `perfil-busqueda.md` — criterios actuales del usuario
2. `ideas.md` — ideas activas (huerta, hongos, etc.) que deben influir el ranking
3. `diferenciales.md` — catálogo de diferenciales (para no proponer ideas ya listadas)
4. `datos/seguimiento.json` — propiedades marcadas para vigilar
5. `datos/propiedades.json` — histórico para detectar cambios
6. `datos/noticias.json` — noticias ya cubiertas (no repetir)
7. El reporte de la semana anterior si existe (último archivo en `reportes/`)
```

new_string:
```
## Antes de generar un reporte, SIEMPRE leer:

1. `perfil-busqueda.md` — criterios actuales del usuario
2. `ideas.md` — ideas activas (huerta, hongos, etc.) que deben influir el ranking
3. `diferenciales.md` — catálogo de diferenciales (para no proponer ideas ya listadas)
4. `datos/seguimiento.json` — propiedades marcadas para vigilar
5. `datos/propiedades.json` — histórico para detectar cambios
6. `datos/noticias.json` — noticias ya cubiertas (no repetir)
7. El reporte de la semana anterior si existe (último archivo en `reportes/`)
8. `datos/feedback.json` — votos del usuario (👍/👎) sobre propiedades anteriores
```

- [ ] **Agregar instrucciones de uso de feedback en `CLAUDE.md`**, después de los criterios de ranking:

Buscar el texto que empieza con `## Criterios de ranking del Top 10` y agregar una nueva sección después del bloque de criterios (después del ítem 5 de la lista numerada de dimensiones):

old_string:
```
5. **Alineación con ideas activas** — si hay idea de huerta de hongos, suma un terreno con sombra y humedad; si hay idea de sauna, suma terreno apto, etc.

Sumar los 5 scores → ranking de mayor a menor.
```

new_string:
```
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
```

- [ ] **Agregar lectura de feedback en `reporte-semanal.md`**, en el paso 1 (Leer contexto):

old_string:
```
- `datos/seguimiento.json` (propiedades a vigilar)
- `datos/propiedades.json` (histórico — para detectar cambios)
- `datos/noticias.json` (noticias ya cubiertas — no repetir)
- Último archivo `.html` de `reportes/` si existe (para continuidad)
```

new_string:
```
- `datos/seguimiento.json` (propiedades a vigilar)
- `datos/propiedades.json` (histórico — para detectar cambios)
- `datos/noticias.json` (noticias ya cubiertas — no repetir)
- `datos/feedback.json` (votos 👍/👎 del usuario — ver instrucciones en CLAUDE.md sección "Ajustes por feedback")
- Último archivo `.html` de `reportes/` si existe (para continuidad)
```

- [ ] **Agregar paso de aplicación de feedback en `reporte-semanal.md`**, en el paso 4 (Filtrar y rankear):

old_string:
```
### 4. Filtrar y rankear

- Filtrar por zona (Calafate + Chaltén + alrededores < 30 km) y presupuesto.
- Para cada propiedad, scorear las 5 dimensiones (precio, ubicación, naturaleza, aptitud hostel, alineación con ideas) — ver `CLAUDE.md` para detalle.
- Top 10 por score sumado.
```

new_string:
```
### 4. Filtrar y rankear

- Filtrar por zona (Calafate + Chaltén + alrededores < 30 km) y presupuesto.
- Para cada propiedad, scorear las 5 dimensiones (precio, ubicación, naturaleza, aptitud hostel, alineación con ideas) — ver `CLAUDE.md` para detalle.
- Aplicar ajustes de feedback según las instrucciones en `CLAUDE.md` sección "Ajustes por feedback del usuario".
- Top 10 por score sumado (después de ajustes).
```

- [ ] **Commit**

```bash
git add CLAUDE.md .claude/commands/reporte-semanal.md
git commit -m "feat: integrar feedback.json en instrucciones de generación de reportes"
```

---

## Task 7: Verificación end-to-end

- [ ] **Verificar que los 3 commits están en el log**

```bash
git log --oneline -6
```

Expected: los 6 commits del proyecto, incluyendo los de esta feature.

- [ ] **Verificar la plantilla** — abrir `reportes/_plantilla.html` en el browser y confirmar que el CSS de feedback está presente (inspeccionando el `<style>`).

- [ ] **Test de config form** — en el reporte W22:
  1. Desplazarse al pie — debe verse el aviso "⚙ Configurar votos automáticos"
  2. Clic en el aviso → aparece el formulario
  3. Ingresar datos de prueba (cualquier texto) y hacer clic en "Guardar configuración"
  4. El formulario debe desaparecer
  5. DevTools → localStorage → `calafate-config` debe tener `{ token, owner, repo }`
  6. Borrar la entrada de localStorage para no dejar datos de prueba

- [ ] **Test completo con token real** _(opcional, cuando GitHub Pages esté activo)_:
  1. Activar GitHub Pages en el repo (Settings → Pages → source: `master` branch, folder `/`)
  2. Esperar a que se despliegue (~1-2 min)
  3. Abrir el reporte desde `https://{usuario}.github.io/alojamiento-calafate/Desktop/alojamiento-calafate/reportes/2026-W22-reporte.html`
  4. Generar un PAT en GitHub: Settings → Developer settings → Personal access tokens → Fine-grained → New → repo: `alojamiento-calafate`, permissions: Contents (read/write)
  5. Configurar el token en el formulario
  6. Votar 👍 en 2 propiedades
  7. Esperar 2-3 segundos → verificar que aparece `✓` en los botones
  8. Abrir `datos/feedback.json` en GitHub → debe tener los votos
  9. Recargar la página → los botones deben volver a estar activos (verde)

