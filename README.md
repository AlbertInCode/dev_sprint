# 🚀 DevSprint — El teu Tauler Àgil de Tasques, Bugs i Sprints de Desenvolupament

## 🎯 Objectiu de la Pràctica

En aquesta pràctica construiràs **una aplicació web completa i funcional des de zero** en Vanilla JavaScript (sense frameworks ni llibreries externes), integrant de manera orgànica tots els conceptes clau de la sessió:

- Lectura de paràmetres d'URL (`URLSearchParams`), persistència amb `localStorage`, còpia al portapapers amb `navigator.clipboard`, detecció de preferències del sistema amb `matchMedia` i temporitzadors (`window`).
- Encapsulament d'àmbits (`const`/`let`, funcions pures, patró *Early Return* i *Closures* amb **Debounce**).
- Modificació segura de contingut (`textContent`), propietats natives del DOM (`disabled`), atributs de dades (`dataset`), gestió de classes (`classList`) i **CSS Custom Properties** dinàmiques.
- Cirurgia de nodes (`closest`, germans `previousElementSibling`/`nextElementSibling`, `cloneNode`, `before`/`after`, `remove`).
- Renderitzat d'alt rendiment amb `DocumentFragment` i defensa activa contra atacs **XSS**.
- Gestió eficient d'esdeveniments amb `FormData`, dreceres de teclat globals i **Event Delegation** (1 sol listener per a tota la llista).

---

## 🗂️ Fase 0: Preparació del Repositori a GitHub i Base HTML/CSS (10 min)

Abans d'escriure una sola línia de JavaScript, prepara un entorn de desenvolupament professional:

1. Crea un nou repositori a GitHub anomenat `devsprint-dom-elTeuNom` i clona'l al teu ordinador (o crea una branca `feature/sprint-core-elTeuNom` si treballes amb Git Flow, podeu preguntar aquí).
2. Crea aquests tres fitxers a l'arrel del projecte:
   - `index.html`
   - `styles.css`
   - `app.js`
3. Recorda enllaçar `app.js` al `<head>` de `index.html` utilitzant l'atribut **`defer`** (per què és vital? Per evitar el *Parser Blocking* i assegurar que el DOM estigui parsejat!).

<details>
<summary>📋 Codi inicial d'<code>index.html</code> i <code>styles.css</code> (Clica per desplegar i copiar)</summary>

### `index.html`
```html
<!DOCTYPE html>
<html lang="ca">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DevSprint · Tauler de Tasques</title>
  <link rel="stylesheet" href="styles.css">
  <script src="app.js" defer></script>
</head>
<body>
  <div class="app-shell">
    <header class="topbar">
      <div>
        <span class="pill">🚀 Sprint Backlog Actiu</span>
        <h1 id="app-title">DevSprint</h1>
        <p id="app-subtitle" class="muted">Gestiona tasques, bugs i desplegaments de l'equip</p>
      </div>
      <div class="topbar-actions">
        <button id="btn-theme" type="button" class="btn-secondary">🎨 Tema</button>
        <button id="btn-share" type="button" class="btn-secondary">📋 Copiar resum</button>
      </div>
    </header>

    <section class="stats-bar">
      <div class="stat-card">
        <span class="stat-label">Total tasques</span>
        <strong id="stat-total">0</strong>
      </div>
      <div class="stat-card">
        <span class="stat-label">Pendents (To Do)</span>
        <strong id="stat-pending">0</strong>
      </div>
      <div class="stat-card">
        <span class="stat-label">Completades (Done)</span>
        <strong id="stat-completed">0</strong>
      </div>
      <div class="stat-card">
        <span class="stat-label">Progrés</span>
        <strong id="stat-progress">0%</strong>
      </div>
    </section>

    <div class="progress-track">
      <div id="progress-fill" class="progress-fill"></div>
    </div>

    <section class="controls-panel">
      <form id="add-form" class="add-form">
        <input name="title" type="text" placeholder="Ex: Integrar OAuth amb GitHub, Optimitzar SQL..." required>
        <select name="module">
          <option value="Frontend">Frontend</option>
          <option value="Backend">Backend</option>
          <option value="DevOps">DevOps</option>
          <option value="Database">Database</option>
          <option value="QA / Bug">QA / Bug</option>
        </select>
        <input name="points" type="number" min="1" max="50" value="3" title="Punts d'història o hores estimades">
        <button id="btn-submit" type="submit" class="btn-primary">Afegir al sprint</button>
      </form>

      <div class="filters-row">
        <input id="search-input" type="search" placeholder="🔍 Cerca tasques per nom o mòdul... (Ctrl+K)">
        <select id="filter-status">
          <option value="all">Tots els estats</option>
          <option value="pending">Només pendents</option>
          <option value="completed">Només completades</option>
        </select>
      </div>
    </section>

    <main>
      <ul id="task-list" class="task-list"></ul>
      <p id="empty-state" class="empty-state hidden">No hi ha tasques al sprint. Afegeix la primera user story o bug! 💻</p>
    </main>
  </div>

  <div id="toast" class="toast hidden" role="status" aria-live="polite"></div>
</body>
</html>
```

### `styles.css`
```css
:root {
  --bg: #0a0e17;
  --surface: #111827;
  --surface-2: #1e293b;
  --border: #334155;
  --text: #f8fafc;
  --muted: #94a3b8;
  --accent: #8b5cf6;
  --progress-pct: 0%;
}

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  background: var(--bg);
  color: var(--text);
  line-height: 1.5;
}

.app-shell { max-width: 860px; margin: 2rem auto; padding: 0 1rem; }

.topbar {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.pill {
  display: inline-block;
  font-size: 0.75rem;
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  border: 1px solid var(--accent);
  color: var(--accent);
  margin-bottom: 0.4rem;
  font-weight: 600;
}

h1 { margin: 0; font-size: 1.9rem; letter-spacing: -0.02em; }
.muted { margin: 0.2rem 0 0; color: var(--muted); font-size: 0.9rem; }
.topbar-actions { display: flex; gap: 0.5rem; flex-wrap: wrap; }

.stats-bar {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 0.75rem;
  margin-bottom: 0.75rem;
}

.stat-card {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 0.75rem 1rem;
  display: flex;
  flex-direction: column;
}

.stat-label { font-size: 0.75rem; color: var(--muted); }
.stat-card strong { font-size: 1.35rem; color: var(--accent); }

.progress-track {
  height: 8px;
  background: var(--surface-2);
  border-radius: 999px;
  overflow: hidden;
  margin-bottom: 1.5rem;
}

.progress-fill {
  height: 100%;
  width: var(--progress-pct);
  background: var(--accent);
  transition: width 0.25s ease;
}

.controls-panel {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 1rem;
  margin-bottom: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.add-form { display: grid; grid-template-columns: 1fr auto 90px auto; gap: 0.5rem; }
.filters-row { display: grid; grid-template-columns: 1fr auto; gap: 0.5rem; }

input, select, button {
  font: inherit;
  padding: 0.55rem 0.75rem;
  border-radius: 8px;
  border: 1px solid var(--border);
  background: var(--surface-2);
  color: var(--text);
}

button { cursor: pointer; font-weight: 600; transition: transform 0.1s ease, opacity 0.15s; }
button:hover:not(:disabled) { opacity: 0.9; }
button:active:not(:disabled) { transform: scale(0.97); }
button:disabled { opacity: 0.45; cursor: not-allowed; }

.btn-primary { background: var(--accent); color: #080d1a; border-color: var(--accent); }
.btn-secondary { background: var(--surface-2); color: var(--text); }

.task-list { list-style: none; padding: 0; margin: 0; display: flex; flex-direction: column; gap: 0.6rem; }

.task-item {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 0.85rem 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  transition: border-color 0.2s, opacity 0.2s;
}

.task-item.is-completed { opacity: 0.6; border-color: #10b981; }
.task-item.is-completed .item-title { text-decoration: line-through; }

.item-meta { display: flex; flex-direction: column; gap: 0.2rem; }
.item-title { font-weight: 600; font-size: 1rem; }
.item-tags { font-size: 0.78rem; color: var(--muted); }
.item-actions { display: flex; gap: 0.35rem; flex-wrap: wrap; }
.item-actions button { padding: 0.35rem 0.55rem; font-size: 0.8rem; }

.empty-state { text-align: center; color: var(--muted); padding: 2rem; font-style: italic; }
.hidden { display: none !important; }

.toast {
  position: fixed;
  bottom: 1.5rem;
  right: 1.5rem;
  background: var(--surface-2);
  border: 1px solid var(--accent);
  color: var(--text);
  padding: 0.75rem 1.1rem;
  border-radius: 10px;
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
  z-index: 50;
  display: flex;
  align-items: center;
  gap: 0.75rem;
}
```

</details>

✅ **Primer commit recomanat:**
```bash
git add index.html styles.css app.js
git commit -m "chore: inicialitza estructura base HTML i CSS de DevSprint"
```

---

## 🌐 Fase 1: El Radar del Navegador (`window`, `document`, `URLSearchParams` i `localStorage`) (20 min)

Volem que `app.js` sigui impecable des de la primera línia: **zero variables `var` contaminant l'objecte global `window`**.

### Tasques guiades a `app.js`:
1. **Encapsulació i Cicle de Vida:** Embolcalla la inicialització dins d'un listener `DOMContentLoaded` (o mantén tot el codi en funcions d'àmbit restringit que s'executin quan el DOM estigui llest gràcies a l'atribut `defer`).
2. **Personalització per URL (`URLSearchParams`):**
   - Llegeix `window.location.search`.
   - Si existeix el paràmetre `?dev=Laura` (o `?equip=Rocket`), actualitza el subtítol `#app-subtitle` a `"Sprint de Laura · Gestiona tasques, bugs i desplegaments"`.
   - Si existeix `?accent=cian` (o un color hexadecimal vàlid sense `#`, ex: `?accent=06b6d4`), aplica'l a la CSS Custom Property `--accent` mitjançant `document.documentElement.style.setProperty("--accent", `#${color}`)`.
3. **Persistència amb `localStorage`:**
   - Crea dues funcions auxiliars: `carregarTasques()` i `desarTasques(llista)` usant la clau `"devsprint_tasks"`.
   - Recorda: `localStorage` només guarda cadenes de text (*strings*). Usa `JSON.stringify` i `JSON.parse`. Si no hi ha cap dada desada prèviament, inicialitza amb 2 tasques de mostra:
     - `"Implementar login OAuth amb GitHub"` (Mòdul: `"Backend"`, 5 punts, completada: `false`).
     - `"Reparar overflow horitzontal a Safari mòbil"` (Mòdul: `"Frontend"`, 2 punts, completada: `true`).
4. **Sistema d'avisos temporals (Toast + `setTimeout` + Closure):**
   - Crea una funció `crearNotificador()` (un *Closure*!) que guardi en privat `let toastTimerId = null`.
   - Retorna una funció `mostrarToast(missatge)`:
     - Cancel·la qualsevol temporitzador anterior (`clearTimeout(toastTimerId)`).
     - Mostra `#toast` traient la classe `"hidden"` (`classList.remove("hidden")`).
     - Posa el text amb seguretat fent servir `textContent`.
     - Programa un `setTimeout` de `2500ms` per tornar a amagar-lo (`classList.add("hidden")`).

🔍 **Checkpoint 1:**  
Obre `index.html?dev=Marc` al navegador. Ha d'aparèixer `"Sprint de Marc..."` al subtítol. A més, obre la consola de Chrome (`F12`): si escrius `window.carregarTasques`, ha de respondre `undefined` (prova inequívoca que no has contaminat l'objecte global `window`!).

🔥 **Repte Pro 1 (Per a qui vulgui més nivell):**  
Comprova amb `window.matchMedia("(prefers-color-scheme: light)")` si el sistema operatiu de l'usuari està en mode clar. Si és així, adapta automàticament les variables `--bg` (`#f8fafc`), `--surface` (`#ffffff`) i `--text` (`#0f172a`) en arrencar l'aplicació (sempre que no s'hagi forçat un tema a `localStorage`).

---

## 🧠 Fase 2: El Cervell Pur — Àmbits, Funcions i Estat (20 min)

Abans de dibuixar res a la pantalla, recordem el principi de la indústria **Single Source of Truth** (*Única Font de Veritat*): el nostre array en memòria `let tasques = []` és qui mana; el DOM només reflecteix fidelment aquest estat.

### Tasques guiades:
1. **Model de dades de la tasca:** Cada element de `tasques` tindrà aquesta estructura:
   ```javascript
   {
     id: crypto.randomUUID(),
     titol: "Implementar login OAuth amb GitHub",
     modul: "Backend",
     punts: 5,
     completada: false
   }
   ```
2. **Funcions Pures (sense tocar `document` ni `localStorage`):**
   - `crearElementTasca(titol, modul, punts)`: Aplica el patró **Early Return**! Si `titol.trim()` és buit, o si `Number(punts) <= 0`, o si `Number.isNaN(Number(punts))`, retorna immediatament `null`. Si tot és vàlid, retorna el nou objecte amb `id: crypto.randomUUID()` i `completada: false`.
   - `filtrarTasques(llista, textCerca, estatFiltre)`: Retorna un nou array filtrat sense mutar l'original:
     - Si `estatFiltre === "pending"`, filtra només `!item.completada`.
     - Si `estatFiltre === "completed"`, filtra només `item.completada`.
     - Si `textCerca` té contingut, comprova amb `.toLowerCase().includes(...)` si coincideix amb el títol o el mòdul.
   - `calcularEstadistiques(llista)`: Retorna un objecte amb `{ total, pendents, completades, percentatge }`. Vigila la divisió per zero si `total === 0` (el percentatge ha de ser `0%`)!
3. **El Superpoder de la Sessió (`debounce`):**
   - Escriu la funció d'ordre superior `debounce(fn, esperaMs = 300)` utilitzant un *Closure* amb `let timerId` i `clearTimeout`/`setTimeout`. Així evitarem que el cercador en temps real col·lapsi el navegador a cada pulsació de tecla.

✅ **Commit recomanat:**
```bash
git add app.js
git commit -m "feat: afegeix gestió d'estat, persistència i funcions pures de càlcul de sprint"
```

---

## 🏭 Fase 3: La Fàbrica Segura del DOM (`DocumentFragment`, `dataset` i Defensa XSS) (25 min)

És l'hora de convertir les dades del sprint en nodes HTML reals sense provocar múltiples *Reflows* ni obrir forats de seguretat.

### Tasques guiades:
1. Crea la funció principal `renderitzar(tasquesFiltrades, tasquesTotals)`:
   - Selecciona `#task-list` i `#empty-state`.
   - Alterna la classe `"hidden"` a `#empty-state` fent servir `classList.toggle("hidden", tasquesFiltrades.length > 0)`.
   - Crea un contenidor intermedi eficient: `const fragment = document.createDocumentFragment()`.
2. Per a cada `item` de `tasquesFiltrades`, construeix la seva targeta `<li class="task-item">` fent servir **`document.createElement`**:
   - Assigna atributs de dades: `li.dataset.id = item.id` i `li.dataset.status = item.completada ? "completed" : "pending"`.
   - Afegeix la classe `"is-completed"` amb `li.classList.toggle("is-completed", item.completada)`.
   - Crea els elements interiors (`div.item-meta`, `span.item-title`, `span.item-tags`, `div.item-actions`) usant **exclusivament `.textContent`** (mai `.innerHTML`!).
   - A `span.item-tags`, mostra el mòdul i la puntuació (ex: `item.modul + " · " + item.punts + " pts"`).
   - Dins `div.item-actions`, fabrica 5 botons amb atributs `data-action`:
     - `data-action="toggle"` (`item.completada ? "↩ Reobrir" : "✓ Feta"`)
     - `data-action="up"` (`"▲"`)
     - `data-action="down"` (`"▼"`)
     - `data-action="clone"` (`"❐ Duplicar"`)
     - `data-action="delete"` (`"🗑️"`)
   - Afegeix cada `li` al fragment amb `fragment.appendChild(li)`.
3. Injecta tot el conjunt d'un sol cop fent `taskList.replaceChildren(fragment)` (**1 sol Reflow al navegador!**).
4. **Actualització de mètriques i variables CSS:**
   - Crida `calcularEstadistiques(tasquesTotals)` i actualitza els textos de `#stat-total`, `#stat-pending`, `#stat-completed` i `#stat-progress`.
   - Actualitza dinàmicament `document.title`: si hi ha tasques pendents, mostra `(${pendents}) DevSprint · Tasques pendents`; si no en queda cap, `"DevSprint · Tot completat! 🚀"`.
   - Actualitza la barra de progrés modificant la CSS Custom Property `--progress-pct` directament sobre el root:  
     `document.documentElement.style.setProperty("--progress-pct", `${percentatge}%`)`.

🔍 **Checkpoint 2 · Test de Ciberseguretat XSS:**  
Quan tinguis la fase 4 llesta (o afegint una tasca manualment per provar-ho), introdueix com a títol de tasca aquest vector d'atac:
```html
<img src=x onerror=alert('HACKEJAT!')>
```
Si salta una finestra d'alerta al navegador, el teu codi té una vulnerabilitat XSS crítica! Si el text `<img src=x...>` es renderitza literalment com a text pla a la targeta, **has superat el test de seguretat amb nota**.

🔥 **Repte Pro 2 (Optimització de rendiment amb `<template>`):**  
Investiga o recorda l'ús de `cloneNode(true)` combinat amb una etiqueta HTML `<template id="task-template">`. En lloc d'invocar múltiples `document.createElement` manualment a cada targeta, clona el fragment del template, omple els camps amb `textContent` i afegeix-lo al `DocumentFragment`!

---

## ⌨️ Fase 4: Formularis, Cerca en Temps Real i Dreceres (`FormData`, `input`, `keydown`) (20 min)

Donem vida als formularis i controls d'interacció:

### Tasques guiades:
1. **Enviament del formulari (`submit` + `FormData`):**
   - Escolta l'esdeveniment `submit` sobre `#add-form`. Executa `e.preventDefault()`.
   - Llegeix les dades amb `new FormData(form)` (`title`, `module`, `points`).
   - Valida creant l'objecte amb `crearElementTasca(...)`. Si retorna `null`, avisa amb el toast d'error: `"Introdueix un títol vàlid i una estimació superior a 0"`.
   - Si és vàlid, afegeix la tasca a l'inici de `tasques`, desa a `localStorage`, neteja el formulari amb `form.reset()`, torna el focus al camp del títol (`form.elements.title.focus()`) i crida `renderitzar()`.
2. **Validació en viu de l'estat del botó (Propietat booleana `.disabled`):**
   - Escolta `input` sobre el camp `title` del formulari: si `input.value.trim().length === 0`, desactiva `#btn-submit` mitjançant **`btnSubmit.disabled = true`** (recorda: mai facis servir `setAttribute("disabled", "false")`, ja que qualsevol valor fa que l'atribut existeixi i desactivi el botó!).
3. **Cerca i Filtres amb Debounce:**
   - Escolta `input` a `#search-input` embolicat amb la teva funció `debounce(..., 250)` per actualitzar el llistat filtrat en temps real sense bloquejar el fil d'execució.
   - Escolta `change` a `#filter-status` per alternar entre `"all"`, `"pending"` i `"completed"`.
4. **Drecera de Teclat Global (`Ctrl + K` / `Cmd + K`):**
   - Escolta `keydown` sobre l'objecte `document`. Si l'usuari prem `(e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "k"`, fes `e.preventDefault()` i posa el focus a `#search-input`.
   - **Bonus UX:** Si l'usuari prem la tecla `"Escape"` mentre el focus està al cercador, buida el camp i torna a mostrar totes les tasques!
5. **Botó de Compartir Resum (`navigator.clipboard`):**
   - Quan es cliqui `#btn-share`, construeix un missatge estructurat amb les tasques pendents del sprint (ex: `"🚀 Resum del Sprint:\n- Integrar OAuth (Backend · 5 pts)\n- Optimitzar SQL (Database · 3 pts)"`).
   - Copia'l amb `await navigator.clipboard.writeText(text)` i mostra el toast `"📋 Resum del sprint copiat al portapapers!"`.

✅ **Commit recomanat:**
```bash
git add app.js
git commit -m "feat: connecta formulari FormData, filtres amb debounce, dreceres i portapapers"
```

---

## ⚡ Fase 5: Cirurgia del DOM i Event Delegation (25 min)

Aquesta és la peça mestra d'enginyeria de la sessió. **Està expressament prohibit** afegir un `addEventListener` a cada botó dins del bucle de `renderitzar()`!

### Tasques guiades:
1. **Un sol listener mestre:** Posa **1 sol** `addEventListener("click", ...)` sobre el contenidor pare `#task-list`.
2. **Localització segura (`closest`):**
   - Obté el botó premut amb `const btn = e.target.closest("[data-action]");`.
   - Si `!btn`, fes *Early Return* immediat (`return;`).
   - Troba la targeta pare amb `const card = btn.closest(".task-item");` i recupera el seu identificador únic amb `card.dataset.id`.
3. **Implementa les 5 accions dins aquest mateix listener:**
   - **`toggle`:** Troba la tasca a `tasques`, inverteix el booleà `item.completada = !item.completada`, desa a `localStorage` i re-renderitza.
   - **`delete`:**
     - Filtra l'array en memòria: `tasques = tasques.filter(item => item.id !== id)`.
     - Desa a `localStorage` i re-renderitza (d'aquesta manera s'elimina visualment i les estadístiques es recalculen a l'instant!).
   - **`up` / `down` (Reordenació física de nodes + sincronització d'estat):**
     - **A nivell visual:** Comprova si existeix germà anterior (`card.previousElementSibling`) o posterior (`card.nextElementSibling`). Si existeix, mou el node amb `anterior.before(card)` o `posterior.after(card)`.
     - **A nivell d'Estat (Imprescindible per a `localStorage`!):** Intercanvia les posicions `index` i `index - 1` (o `index + 1`) dins de l'array `tasques` i invoca `desarTasques(tasques)`. *(Pensa: si l'usuari té un filtre de cerca actiu, convé desactivar els botons de moure per evitar inconsistències d'índexs!).*
   - **`clone` (Clonació d'estat):**
     - Localitza la tasca original, genera un nou registre amb `id: crypto.randomUUID()`, `titol: original.titol + " (Còpia)"`, `completada: false`, insereix-la just després de l'original a l'array amb `.splice()`, desa i re-renderitza.

🔍 **Checkpoint 3:**  
Afegeix 3 tasques noves, mou la darrera al capdamunt amb `"▲"`, marca'n una com a completada, clona'n una altra i elimina la primera. Ara prem **F5** per recarregar completament la pàgina: **totes les tasques han de conservar exactament el mateix ordre, estat i progrés!**

---

## 🏆 Fase 6: Reptes "Nivell Arquitecte" (Per a qui vulgui excel·lència)

Si has completat les 5 fases i encara et sobra temps de classe, tria i implementa almenys **2 d'aquests 4 reptes avançats**:

### 🔥 Repte A: El Botó "Desfer (Undo)" amb Closure i `setTimeout`
Quan l'usuari cliqui `🗑️`, no destrueixis la tasca sense retorn:
- Desa temporalment la tasca eliminada i el seu índex original en una variable tancada dins d'un *Closure*.
- Mostra un toast amb un botó d'acció `"Desfer"` durant 4 segons (`setTimeout`).
- Si l'usuari prem `"Desfer"` abans que expiri el temporitzador, cancel·la el timeout, reincorpora la tasca a la seva posició exacta fent servir `.splice()`, desa i renderitza!

### 🔥 Repte B: Selector de Tema Dinàmic amb CSS Variables + `localStorage`
Fes que el botó `#btn-theme` alterni de manera cíclica entre una paleta de colors de desenvolupador (ex: *Dev Violet* `#8b5cf6`, *Cyber Cyan* `#06b6d4`, *Terminal Emerald* `#10b981`, *Monokai Amber* `#f59e0b`):
- Actualitza la variable `--accent` amb `document.documentElement.style.setProperty("--accent", nouColor)`.
- Desa el tema triat a `localStorage` i aplica'l automàticament cada vegada que l'usuari torni a la web.

### 🔥 Repte C: Càlcul de Càrrega de Treball de l'Sprint (Capacitat Total)
Afegeix un indicador addicional a la barra de mètriques que sumi els `punts` (o hores) de totes les tasques que estan **pendents** i mostri el volum total de feina que queda per lliurar (ex: `"⚡ Càrrega pendent: 18 pts"`).  
*Pista:* Utilitza el mètode funcional `.reduce()` sobre l'array filtrat dins d'una funció pura!

### 🔥 Repte D: Sincronització de Filtres amb la URL (`history.pushState`)
Quan l'usuari escrigui al cercador o commuti el filtre d'estat a `"pending"`, sincronitza la barra d'adreces del navegador sense recarregar la pàgina fent servir `history.pushState`:
- Exemple resultant: `?dev=Laura&estat=pending&cerca=oauth`
- D'aquesta manera, si l'usuari recarrega la pàgina o passa l'enllaç a un company d'equip, la web s'obrirà exactament amb la mateixa vista filtrada!

---

## 📦 Lliurament i Rúbrica d'Avaluació (GitHub)

Puja tot el projecte al teu repositori de GitHub amb un historial de commits net i ordenat:

```bash
git add .
git commit -m "feat: completa aplicació DevSprint amb Event Delegation i seguretat XSS"
git push origin main
```

### Checklist de Qualitat abans d'entregar:
- [ ] **Cap variable `var` ni funcions globals** exposades a l'objecte `window`.
- [ ] **Script vinculat amb l'atribut `defer`** dins del `<head>`.
- [ ] **Zero usos d'`innerHTML`** o `document.write()` amb dades introduïdes per l'usuari (supera amb èxit el test de ciberseguretat XSS `<img src=x onerror=alert(1)>`).
- [ ] **Renderitzat eficient** utilitzant `DocumentFragment` i el mètode modern `replaceChildren()`.
- [ ] **1 sol listener de clics** a `#task-list` fent servir la tècnica d'**Event Delegation** i el mètode `closest()`.
- [ ] **Estat sincronitzat** amb `localStorage` (sobreviu i manté l'ordre després de prémer F5).
- [ ] **Historial de Git professional** amb un mínim de 4-5 commits atòmics i missatges semàntics (`feat:`, `style:`, `fix:`, `chore:`).
