# timertruenoproject
timmer para evento y control de escenarios
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <link rel="icon" type="image/png" href="logo-trueno.jpeg">
  <title>Trueno Stage Timer</title>
  <style>
    :root { --bg:#0b0d10; --panel:#14181f; --line:#28303d; --fg:#f3f4f6; --muted:#9ca3af; --acc:#facc15; --warn:#eab308; --over:#ef4444; --clock-vw:13vw; }
    * { box-sizing:border-box; font-family:system-ui,-apple-system,sans-serif; }
    body { margin:0; background:var(--bg); color:var(--fg); min-height:100vh; }
    .app { display:grid; grid-template-columns:1.35fr .9fr; min-height:100vh; }
    @media (max-width:860px){ .app{ grid-template-columns:1fr; } }
    .stage-panel { display:flex; flex-direction:column; justify-content:space-between; padding:24px; border-right:1px solid var(--line); }
    .stage-top { display:flex; align-items:center; justify-content:space-between; gap:20px; flex-wrap:wrap; }
    .brand-badge {
      display:inline-flex;
      align-items:center;
      justify-content:center;
      background:#f3f4f6;
      padding:10px 18px;
      border-radius:14px;
      border:1px solid var(--line);
      min-height:74px;
    }
    .brand-badge.hidden { display:none; }
    .brand-badge img {
      height:60px;
      width:auto;
      max-width:340px;
      display:block;
      object-fit:contain;
    }
    .cue-title { font-size:1.15rem; color:var(--muted); text-transform:uppercase; letter-spacing:.08em; }
    .clock { font-size:clamp(3.5rem,var(--clock-vw),18rem); font-weight:900; font-variant-numeric:tabular-nums; line-height:1; margin:12px 0; }
    .ok { color:var(--fg); } .warn { color:var(--warn); } .over { color:var(--over); animation:pulse 1s infinite; }
    @keyframes pulse { 50%{ opacity:.45; } }
    .msg-banner { min-height:48px; padding:10px 16px; border-radius:10px; background:#1c222d; border:1px solid var(--line); font-size:1.3rem; font-weight:700; color:var(--acc); display:flex; align-items:center; }
    .bar { display:flex; flex-wrap:wrap; gap:8px; margin-top:14px; align-items:center; }
    button,input { background:var(--panel); color:var(--fg); border:1px solid var(--line); border-radius:8px; padding:10px 12px; font-size:.95rem; }
    input[type="range"] { padding:0; accent-color:var(--acc); cursor:pointer; }
    button { cursor:pointer; font-weight:600; }
    button:disabled { opacity:.45; cursor:not-allowed; }
    button.primary { background:var(--acc); color:#111; border-color:var(--acc); }
    button.danger { border-color:#7f1d1d; color:#fca5a5; }
    button.unlock-alert { background:#ef4444; color:#fff; border-color:#ef4444; }
    .side { padding:20px; display:flex; flex-direction:column; gap:14px; }
    .row { display:flex; gap:8px; flex-wrap:wrap; align-items:center; }
    .cues { display:flex; flex-direction:column; gap:8px; max-height:52vh; overflow:auto; }
    .cue { display:flex; justify-content:space-between; align-items:center; gap:10px; padding:10px 12px; border-radius:8px; background:var(--panel); border:1px solid var(--line); }
    .cue.active { border-color:var(--acc); box-shadow:inset 3px 0 0 var(--acc); }
    .muted { color:var(--muted); font-size:.85rem; }
    .check { display:inline-flex; align-items:center; gap:6px; font-size:.85rem; color:var(--muted); cursor:pointer; }
    body.stage-only .side, body.stage-only .ctrl-only { display:none !important; }
    body.stage-only .app { grid-template-columns:1fr; }
    body.stage-only .stage-panel { border:0; justify-content:space-between; align-items:center; text-align:center; width:100%; padding:36px; }
    body.stage-only .stage-top { width:100%; flex-direction:column; justify-content:center; align-items:center; gap:18px; }
    body.stage-only .brand-badge { padding:14px 26px; border-radius:16px; }
    body.stage-only .brand-badge img { height:96px; max-width:500px; }
    body.stage-only .cue-title { font-size:1.6rem; }
    body.stage-only .msg-banner { justify-content:center; width:min(92vw,1100px); }
    body.blackout .clock, body.blackout .cue-title, body.blackout .msg-banner, body.blackout .brand-badge { opacity:0; }
    body.blackout { background:#000; }
  </style>
</head>
<body>
  <div class="app">
    <section class="stage-panel">
      <div class="stage-top">
        <div id="brandWrap" class="brand-badge hidden" title="Trueno Project">
          <img id="brandLogo" src="./logo-trueno.jpeg" alt="Trueno Project" />
        </div>
        <div id="cueLabel" class="cue-title">Sin bloque</div>
      </div>

      <div>
        <div id="clock" class="clock ok">00:00</div>
      </div>

      <div id="msgBanner" class="msg-banner">Listo para tarima</div>

      <div class="ctrl-only">
        <div class="bar">
          <button id="playBtn" type="button" class="primary">Iniciar (Space)</button>
          <button id="prevBtn" type="button">Cue anterior (P)</button>
          <button id="nextBtn" type="button">Siguiente cue (N)</button>
          <button id="resetBtn" type="button">Reiniciar</button>
          <button id="p10" type="button">+10s</button>
          <button id="m10" type="button">-10s</button>
          <button id="boBtn" type="button">Blackout (B)</button>
          <button id="lockBtn" type="button">Bloquear (L)</button>
        </div>
        <div class="bar">
          <span class="muted">Ajuste manual al cue:</span>
          <input id="adjMin" type="number" min="0" max="999" value="0" style="width:76px" title="Minutos a sumar o restar" />
          <span class="muted">min</span>
          <input id="adjSec" type="number" min="0" max="599" value="30" style="width:82px" title="Segundos a sumar o restar" />
          <span class="muted">seg</span>
          <button id="adjAdd" type="button">+ Sumar</button>
          <button id="adjSub" type="button">- Restar</button>
          <label class="check" title="Actualiza también la duración guardada del cue activo en la escaleta">
            <input id="adjPersistCue" type="checkbox" /> Guardar en cue
          </label>
        </div>
        <div class="bar">
          <input id="msgInput" placeholder="Mensaje al escenario (ej. 2 min, cierre...)" style="flex:1;min-width:200px" />
          <button id="sendMsg" type="button">Enviar</button>
          <button id="clearMsg" type="button">Limpiar</button>
          <button id="popStage" type="button">Abrir pantalla tarima</button>
        </div>
      </div>
    </section>

    <aside class="side">
      <div class="row">
        <input id="newTitle" placeholder="Nombre del bloque / acto" style="flex:1;min-width:140px" />
        <input id="newMin" type="number" min="1" max="240" value="10" style="width:76px" title="Minutos" />
        <input id="newWarn" type="number" min="10" max="600" value="120" style="width:84px" title="Aviso seg" />
        <button id="addCue" type="button" class="primary">+ Cue</button>
      </div>
      <div class="row">
        <label class="muted" for="clockScale">Tamaño reloj:</label>
        <input id="clockScale" type="range" min="6" max="22" step="1" value="13" style="flex:1;min-width:120px" />
        <span id="clockScaleVal" class="muted">13vw</span>
      </div>
      <div id="cueList" class="cues"></div>
      <div class="row">
        <label style="cursor:pointer;padding:10px 12px;border:1px solid var(--line);border-radius:8px;background:var(--panel)" class="muted" title="Este logo solo se mostrará en la ventana Abrir pantalla tarima">
          Cargar logo tarima <input id="logoFile" type="file" accept="image/*" hidden />
        </label>
        <button id="clearLogo" type="button" title="Quita el logo solo de la ventana Abrir pantalla tarima">Restaurar logo tarima</button>
        <button id="exportJson" type="button">Exportar JSON</button>
        <label style="cursor:pointer;padding:10px 12px;border:1px solid var(--line);border-radius:8px;background:var(--panel)" class="muted">
          Importar JSON <input id="importFile" type="file" accept="application/json" hidden />
        </label>
        <button id="resetStorage" type="button" class="danger">Reset datos</button>
      </div>
      <div class="muted">Atajos: Espacio = play/pausa · P = anterior · N = siguiente · B = blackout · L = bloquear</div>
    </aside>
  </div>

  <script>
    (function () {
      const DEFAULT_LOGO_FILE = "./logo-trueno.jpeg";
      const STEP_SECONDS = 10;

      const KEY = "trueno_stage_timer_pro_v8";
      const STAGE_LOGO_KEY = "trueno_stage_timer_stage_logo_v1";
      let ch = null;
      try {
        if ("BroadcastChannel" in window) ch = new BroadcastChannel("trueno_timer_sync");
      } catch (err) {}

      const isStageView = new URLSearchParams(location.search).get("view") === "stage";
      if (isStageView) document.body.classList.add("stage-only");

      const defaultCues = [
        { id: "1", title: "Apertura / Presentación", sec: 300, warn: 60 },
        { id: "2", title: "Bloque Principal", sec: 1800, warn: 180 },
        { id: "3", title: "Cierre / Avisos", sec: 180, warn: 45 }
      ];

      const s = {
        cues: defaultCues.map(function (x) { return { id: x.id, title: x.title, sec: x.sec, warn: x.warn }; }),
        idx: 0,
        remaining: 300,
        running: false,
        lastTick: null,
        message: "Listo para tarima",
        blackout: false,
        locked: false,
        clockScale: 13
      };

      try {
        const saved = JSON.parse(localStorage.getItem(KEY) || "null");
        if (saved && Array.isArray(saved.cues) && saved.cues.length) {
          s.cues = saved.cues;
          s.idx = Math.min(Math.max(0, Number(saved.idx) || 0), s.cues.length - 1);
          s.remaining = typeof saved.remaining === "number" ? saved.remaining : s.cues[s.idx].sec;
          s.message = typeof saved.message === "string" ? saved.message : "Listo para tarima";
          s.blackout = Boolean(saved.blackout);
          if (typeof saved.clockScale === "number") {
            s.clockScale = Math.min(22, Math.max(6, saved.clockScale));
          }
        }
      } catch (err) {}

      function $(id) { return document.getElementById(id); }

      function fmt(n) {
        const sign = n < 0 ? "-" : "";
        const a = Math.abs(Math.trunc(n));
        return sign + String(Math.floor(a / 60)).padStart(2, "0") + ":" + String(a % 60).padStart(2, "0");
      }

      function applyClockScale() {
        document.documentElement.style.setProperty("--clock-vw", s.clockScale + "vw");
        if ($("clockScale")) $("clockScale").value = String(s.clockScale);
        if ($("clockScaleVal")) $("clockScaleVal").textContent = s.clockScale + "vw";
      }

      function applyLogo() {
        const img = $("brandLogo");
        const wrap = $("brandWrap");
        if (!img || !wrap) return;

        if (!isStageView) {
          img.onload = function () { wrap.classList.remove("hidden"); };
          img.onerror = function () { wrap.classList.add("hidden"); };
          img.src = DEFAULT_LOGO_FILE;
          return;
        }

        let stageLogo = null;
        try { stageLogo = localStorage.getItem(STAGE_LOGO_KEY); } catch (err) {}

        if (stageLogo) {
          img.onload = function () { wrap.classList.remove("hidden"); };
          img.onerror = function () {
            try { localStorage.removeItem(STAGE_LOGO_KEY); } catch (err) {}
            img.removeAttribute("src");
            wrap.classList.add("hidden");
          };
          img.src = stageLogo;
        } else {
          img.removeAttribute("src");
          wrap.classList.add("hidden");
        }
      }

      function saveState() {
        try {
          localStorage.setItem(KEY, JSON.stringify({
            cues: s.cues,
            idx: s.idx,
            remaining: s.remaining,
            message: s.message,
            blackout: s.blackout,
            locked: false,
            clockScale: s.clockScale
          }));
        } catch (err) {}
      }

      function broadcast(payload) {
        if (!ch) return;
        try { ch.postMessage(payload); } catch (err) {}
      }

      function sync(doBroadcast) {
        if (doBroadcast === undefined) doBroadcast = true;
        saveState();
        if (doBroadcast) {
          broadcast({
            cues: s.cues,
            idx: s.idx,
            remaining: s.remaining,
            running: s.running,
            message: s.message,
            blackout: s.blackout,
            clockScale: s.clockScale
          });
        }
        render();
      }

      function loadCue(i) {
        if (!s.cues.length) return;
        s.idx = Math.max(0, Math.min(i, s.cues.length - 1));
        s.remaining = Number(s.cues[s.idx].sec) || 300;
        s.running = false;
        sync(true);
      }

      function adjustActiveCue(deltaSeconds) {
        if (s.locked) return;
        if (!Number.isFinite(deltaSeconds) || deltaSeconds === 0) return;
        s.remaining += deltaSeconds;
        if ($("adjPersistCue") && $("adjPersistCue").checked && s.cues[s.idx]) {
          s.cues[s.idx].sec = Math.max(10, (Number(s.cues[s.idx].sec) || 0) + deltaSeconds);
        }
        sync(true);
      }

      function readManualDelta() {
        const mins = Math.max(0, Math.floor(Number($("adjMin").value) || 0));
        const secs = Math.max(0, Math.floor(Number($("adjSec").value) || 0));
        return mins * 60 + secs;
      }

      function render() {
        applyClockScale();
        const cue = s.cues[s.idx];
        $("cueLabel").textContent = cue ? ((s.idx + 1) + "/" + s.cues.length + " · " + cue.title) : "Sin bloque";
        $("clock").textContent = fmt(s.remaining);
        const warn = cue ? (Number(cue.warn) || 120) : 120;
        $("clock").className = "clock " + (s.remaining < 0 ? "over" : s.remaining <= warn ? "warn" : "ok");
        $("msgBanner").textContent = s.message || "";
        $("playBtn").textContent = s.running ? "Pausar (Space)" : "Iniciar (Space)";
        $("prevBtn").disabled = s.idx <= 0;
        $("nextBtn").disabled = s.idx >= s.cues.length - 1;
        $("lockBtn").textContent = s.locked ? "Desbloquear (L)" : "Bloquear (L)";
        $("lockBtn").classList.toggle("unlock-alert", s.locked);
        document.body.classList.toggle("blackout", Boolean(s.blackout));

        const list = $("cueList");
        list.innerHTML = "";
        s.cues.forEach(function (c, i) {
          const el = document.createElement("div");
          el.className = "cue" + (i === s.idx ? " active" : "");
          const left = document.createElement("div");
          left.innerHTML = "<strong>" + c.title + "</strong><div class='muted'>" + Math.round((c.sec || 0) / 60) + " min · aviso " + (c.warn || 60) + "s</div>";
          const right = document.createElement("div");
          right.className = "row";
          const go = document.createElement("button");
          go.type = "button";
          go.textContent = "Cargar";
          go.onclick = function () { if (!s.locked) loadCue(i); };
          const del = document.createElement("button");
          del.type = "button";
          del.className = "danger";
          del.textContent = "×";
          del.onclick = function () {
            if (s.locked) return;
            s.cues.splice(i, 1);
            if (s.idx >= s.cues.length) s.idx = Math.max(0, s.cues.length - 1);
            s.remaining = s.cues[s.idx] ? s.cues[s.idx].sec : 0;
            s.running = false;
            sync(true);
          };
          right.append(go, del);
          el.append(left, right);
          list.appendChild(el);
        });
      }

      setInterval(function () {
        if (!s.running) return;
        const now = Date.now();
        const prev = s.lastTick || now;
        s.remaining -= (now - prev) / 1000;
        s.lastTick = now;
        render();
        broadcast({ remaining: s.remaining, idx: s.idx, blackout: s.blackout, message: s.message, running: true, clockScale: s.clockScale });
      }, 100);

      if (ch) {
        ch.onmessage = function (e) {
          const d = e.data;
          if (!d) return;
          if (d.type === "stage_logo") {
            if (isStageView) applyLogo();
            return;
          }
          if (Array.isArray(d.cues)) s.cues = d.cues;
          if (typeof d.idx === "number") s.idx = d.idx;
          if (typeof d.remaining === "number") s.remaining = d.remaining;
          if (typeof d.message === "string") s.message = d.message;
          if (typeof d.blackout === "boolean") s.blackout = d.blackout;
          if (typeof d.clockScale === "number") s.clockScale = d.clockScale;
          s.running = Boolean(d.running);
          s.lastTick = Date.now();
          render();
        };
      }

      window.addEventListener("storage", function (e) {
        if (e.key === STAGE_LOGO_KEY && isStageView) applyLogo();
      });

      function togglePlay() { if (s.locked) return; s.running = !s.running; s.lastTick = Date.now(); sync(true); }
      function prevCue() { if (!s.locked && s.idx > 0) loadCue(s.idx - 1); }
      function nextCue() { if (!s.locked && s.idx + 1 < s.cues.length) loadCue(s.idx + 1); }
      function toggleBo() { if (s.locked) return; s.blackout = !s.blackout; sync(true); }
      function toggleLock() { s.locked = !s.locked; render(); }

      $("playBtn").onclick = togglePlay;
      $("prevBtn").onclick = prevCue;
      $("nextBtn").onclick = nextCue;
      $("resetBtn").onclick = function () { if (!s.locked) loadCue(s.idx); };
      $("p10").onclick = function () { adjustActiveCue(STEP_SECONDS); };
      $("m10").onclick = function () { adjustActiveCue(-STEP_SECONDS); };
      $("adjAdd").onclick = function () { adjustActiveCue(readManualDelta()); };
      $("adjSub").onclick = function () { adjustActiveCue(-readManualDelta()); };
      $("boBtn").onclick = toggleBo;
      $("lockBtn").onclick = toggleLock;

      $("clockScale").oninput = function () {
        s.clockScale = Math.min(22, Math.max(6, Number($("clockScale").value) || 13));
        sync(true);
      };

      $("sendMsg").onclick = function () { if (!s.locked) { s.message = $("msgInput").value.trim() || "Atención tarima"; sync(true); } };
      $("clearMsg").onclick = function () { if (!s.locked) { s.message = ""; $("msgInput").value = ""; sync(true); } };
      $("popStage").onclick = function () { window.open(location.pathname + "?view=stage", "TruenoStageDisplay", "noopener"); };

      $("addCue").onclick = function () {
        if (s.locked) return;
        const title = $("newTitle").value.trim() || ("Bloque " + (s.cues.length + 1));
        const sec = Math.max(10, (Number($("newMin").value) || 5) * 60);
        const warn = Math.max(5, Number($("newWarn").value) || 60);
        s.cues.push({ id: String(Date.now()), title: title, sec: sec, warn: warn });
        $("newTitle").value = "";
        if (s.cues.length === 1) loadCue(0); else sync(true);
      };

      $("logoFile").onchange = function (e) {
        const f = e.target.files && e.target.files[0];
        if (!f) return;
        const reader = new FileReader();
        reader.onload = function () {
          try { localStorage.setItem(STAGE_LOGO_KEY, String(reader.result)); } catch (err) {}
          e.target.value = "";
          if (isStageView) applyLogo();
          broadcast({ type: "stage_logo" });
        };
        reader.readAsDataURL(f);
      };

      $("clearLogo").onclick = function () {
        try { localStorage.removeItem(STAGE_LOGO_KEY); } catch (err) {}
        if (isStageView) applyLogo();
        broadcast({ type: "stage_logo" });
      };

      $("exportJson").onclick = function () {
        const blob = new Blob([JSON.stringify(s.cues, null, 2)], { type: "application/json" });
        const a = document.createElement("a");
        a.href = URL.createObjectURL(blob);
        a.download = "escaleta-timer.json";
        a.click();
      };

      $("importFile").onchange = async function (e) {
        const f = e.target.files && e.target.files[0];
        if (!f) return;
        try {
          const data = JSON.parse(await f.text());
          if (Array.isArray(data) && data.length) { s.cues = data; loadCue(0); }
        } catch (err) {}
      };

      $("resetStorage").onclick = function () {
        try { localStorage.removeItem(KEY); localStorage.removeItem(STAGE_LOGO_KEY); } catch (err) {}
        s.locked = false; s.running = false; s.blackout = false; s.clockScale = 13;
        s.cues = defaultCues.map(function (x) { return { id: x.id, title: x.title, sec: x.sec, warn: x.warn }; });
        s.idx = 0; s.remaining = s.cues[0].sec; s.message = "Listo para tarima";
        applyLogo();
        broadcast({ type: "stage_logo" });
        render();
      };

      window.addEventListener("keydown", function (e) {
        if (["INPUT", "TEXTAREA"].includes(document.activeElement.tagName)) return;
        if (e.code === "Space") { e.preventDefault(); togglePlay(); }
        if (e.key.toLowerCase() === "p") prevCue();
        if (e.key.toLowerCase() === "n") nextCue();
        if (e.key.toLowerCase() === "b") toggleBo();
        if (e.key.toLowerCase() === "l") toggleLock();
      });

      applyLogo();
      render();
    })();
  </script>
</body>
</html>
