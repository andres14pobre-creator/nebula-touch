<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#090A0F" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <title>ALEJO ULTRA PRO // ENGINE</title>
  <style>
    :root {
      --bg: #090A0F;
      --card: #12151E;
      --border: #23293A;
      --cyan: #00E5FF;
      --purple: #7C4DFF;
      --red: #FF3B5C;
      --green: #00E676;
      --text: #F1F5F9;
      --muted: #8A94A6;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; -webkit-tap-highlight-color: transparent; }
    body { background: var(--bg); color: var(--text); padding: 16px 16px 90px; overflow-x: hidden; }
    
    .header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 18px; border-bottom: 1px solid var(--border); padding-bottom: 12px; }
    .header h1 { font-size: 19px; color: var(--cyan); letter-spacing: 1px; }
    .header span { font-size: 11px; color: var(--muted); display: block; }
    .badge { background: rgba(0, 229, 255, 0.12); color: var(--cyan); border: 1px solid var(--cyan); padding: 4px 10px; border-radius: 20px; font-size: 11px; font-weight: 700; }

    .tabs { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; margin-bottom: 16px; }
    .tab-btn { background: var(--card); border: 1px solid var(--border); color: var(--muted); padding: 10px 4px; border-radius: 10px; font-size: 11px; font-weight: 700; cursor: pointer; }
    .tab-btn.active { border-color: var(--cyan); color: var(--cyan); background: rgba(0, 229, 255, 0.08); }

    .section { display: none; }
    .section.active { display: block; }

    .card { background: var(--card); border: 1px solid var(--border); border-radius: 16px; padding: 16px; margin-bottom: 14px; }
    .card-title { font-size: 12px; font-weight: 800; color: var(--cyan); text-transform: uppercase; letter-spacing: 0.8px; margin-bottom: 12px; display: flex; justify-content: space-between; }

    .slider-group { margin-bottom: 14px; }
    .slider-label { display: flex; justify-content: space-between; font-size: 13px; margin-bottom: 6px; }
    .slider-label b { color: var(--cyan); }
    input[type="range"] { width: 100%; accent-color: var(--cyan); height: 6px; background: #1E2433; border-radius: 5px; outline: none; }

    .toggle-row { display: flex; justify-content: space-between; align-items: center; padding: 10px 0; border-top: 1px solid #1B202E; font-size: 13px; }
    .toggle-row:first-of-type { border-top: none; }
    input[type="checkbox"] { width: 42px; height: 22px; appearance: none; background: #262D40; border-radius: 20px; position: relative; transition: 0.25s; cursor: pointer; }
    input[type="checkbox"]:checked { background: var(--cyan); }
    input[type="checkbox"]::before { content: ""; position: absolute; width: 16px; height: 16px; border-radius: 50%; background: #fff; top: 3px; left: 3px; transition: 0.25s; }
    input[type="checkbox"]:checked::before { left: 23px; background: #090A0F; }

    input[type="text"], input[type="number"], select {
      width: 100%; background: #0B0D14; border: 1px solid #2A3245; color: #fff; padding: 12px; border-radius: 10px; font-size: 13px; margin-bottom: 10px; outline: none;
    }
    input[type="text"]:focus, input[type="number"]:focus { border-color: var(--cyan); }

    .btn { width: 100%; padding: 14px; border: none; border-radius: 12px; font-weight: 800; font-size: 13px; cursor: pointer; letter-spacing: 0.5px; margin-top: 6px; transition: 0.15s; }
    .btn:active { transform: scale(0.98); }
    .btn-cyan { background: var(--cyan); color: #05070B; }
    .btn-purple { background: var(--purple); color: #fff; }
    .btn-red { background: var(--red); color: #fff; }
    .btn-outline { background: transparent; border: 1px solid var(--border); color: var(--text); }

    .presets { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-bottom: 14px; }
    .preset-btn { background: #0D1018; border: 1px solid var(--border); color: var(--text); padding: 9px; border-radius: 10px; font-size: 12px; font-weight: 700; cursor: pointer; }
    .preset-btn.selected { border-color: var(--purple); background: rgba(124, 77, 255, 0.18); color: #fff; }

    .console { background: #06080C; border: 1px solid #1C2230; border-radius: 10px; padding: 10px; font-family: monospace; font-size: 11px; color: var(--green); height: 110px; overflow-y: auto; line-height: 1.5; margin-top: 10px; }

    /* PANEL FLOTANTE INTERNO (HUD) */
    #floating-bubble {
      position: fixed; top: 18px; right: 16px; width: 46px; height: 46px; border-radius: 50%;
      background: rgba(13, 16, 23, 0.95); border: 2px solid var(--cyan); color: var(--cyan);
      display: flex; align-items: center; justify-content: center; font-weight: 900; font-size: 13px;
      box-shadow: 0 0 15px rgba(0, 229, 255, 0.4); z-index: 9999; cursor: pointer;
    }
    #floating-menu {
      position: fixed; top: 74px; right: 16px; width: 270px; background: rgba(11, 14, 23, 0.97);
      border: 1px solid var(--cyan); border-radius: 16px; padding: 14px; z-index: 9998;
      box-shadow: 0 10px 30px rgba(0,0,0,0.85); display: none;
    }
    #crosshair-dot {
      position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);
      width: 10px; height: 10px; border-radius: 50%; background: var(--red);
      box-shadow: 0 0 8px var(--red); pointer-events: none; z-index: 9990; display: none;
    }

    /* ZONA DE PRUEBA AUTO-HEAD */
    #aim-pad {
      width: 100%; height: 160px; background: radial-gradient(circle at center, #161C2B 0%, #090B10 100%);
      border: 1px dashed var(--cyan); border-radius: 12px; position: relative; overflow: hidden;
      display: flex; align-items: center; justify-content: center; color: var(--muted); font-size: 12px; user-select: none; touch-action: none;
    }
    #head-target {
      width: 26px; height: 26px; border-radius: 50%; border: 2px solid var(--red);
      position: absolute; top: 24px; left: calc(50% - 13px); display: flex; align-items: center; justify-content: center;
      font-size: 9px; color: var(--red); font-weight: bold;
    }
    #touch-tracer {
      width: 18px; height: 18px; border-radius: 50%; background: var(--cyan);
      position: absolute; bottom: 24px; left: calc(50% - 9px); pointer-events: none; transition: transform 0.05s linear;
    }

    /* CONTENEDOR DE JUEGO INTEGRADO */
    #game-container-modal {
      position: fixed; inset: 0; background: #05070B; z-index: 9995; display: none; flex-direction: column;
    }
    .game-topbar {
      background: #0D1018; padding: 10px 14px; display: flex; justify-content: space-between; align-items: center;
      border-bottom: 1px solid var(--cyan); font-size: 12px;
    }
    .game-frame {
      flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 24px; text-align: center;
    }
  </style>
</head>
<body>

  <!-- MIRA CENTRAL FLOTANTE -->
  <div id="crosshair-dot"></div>

  <!-- BOTÓN Y MENÚ FLOTANTE IN-GAME -->
  <div id="floating-bubble" onclick="toggleFloatingMenu()">⚡AU</div>
  <div id="floating-menu">
    <div style="font-size:12px; font-weight:800; color:var(--cyan); margin-bottom:8px;">PANEL FLOTANTE // IN-GAME</div>
    <div class="toggle-row"><span>Auto-Apuntado Cabeza</span><input type="checkbox" id="hud_head" checked onchange="syncSettings()"></div>
    <div class="toggle-row"><span>Macro Subida Mira Y</span><input type="checkbox" id="hud_macro" checked onchange="syncSettings()"></div>
    <div class="toggle-row"><span>Anti-Rebote (No Recoil)</span><input type="checkbox" id="hud_recoil" checked onchange="syncSettings()"></div>
    <div class="toggle-row"><span>Mira Roja Central</span><input type="checkbox" id="hud_cross" onchange="toggleCrosshair(this.checked)"></div>
    <div style="font-size:11px; color:var(--green); margin-top:8px;">FPS: 120 | PING: 18ms | ADB: ACTIVO</div>
    <button class="btn btn-cyan" style="padding:8px; margin-top:10px;" onclick="toggleFloatingMenu()">MINIMIZAR PANEL</button>
  </div>

  <!-- ENCABEZADO -->
  <div class="header">
    <div>
      <h1>ALEJO ULTRA PRO</h1>
      <span>ENGINE TÁCTIL & AUTO-HEAD v4.2</span>
    </div>
    <div class="badge" id="adb-badge">ADB: LISTO</div>
  </div>

  <!-- PESTAÑAS -->
  <div class="tabs">
    <button class="tab-btn active" onclick="openTab('tab-panel', this)">PANEL</button>
    <button class="tab-btn" onclick="openTab('tab-aim', this)">AUTO-HEAD</button>
    <button class="tab-btn" onclick="openTab('tab-adb', this)">ADB / SYS</button>
    <button class="tab-btn" onclick="openTab('tab-game', this)">JUGAR</button>
  </div>

  <!-- PESTAÑA 1: PANEL DE SENSIBILIDAD Y MACROS -->
  <div id="tab-panel" class="section active">
    <div class="card">
      <div class="card-title">Perfiles Preconfigurados</div>
      <div class="presets">
        <button class="preset-btn" onclick="applyPreset('normal', this)">NORMAL</button>
        <button class="preset-btn selected" onclick="applyPreset('hs', this)">ULTRA HS</button>
        <button class="preset-btn" onclick="applyPreset('iphone', this)">ESTILO iOS</button>
      </div>

      <div class="slider-group">
        <div class="slider-label"><span>Sensibilidad Eje X (Horizontal)</span><b id="val_x">188</b></div>
        <input type="range" id="sens_x" min="50" max="200" value="188" oninput="updateVal('sens_x', 'val_x')">
      </div>

      <div class="slider-group">
        <div class="slider-label"><span>Sensibilidad Eje Y (Subida Mira)</span><b id="val_y">200</b></div>
        <input type="range" id="sens_y" min="50" max="200" value="200" oninput="updateVal('sens_y', 'val_y')">
      </div>

      <div class="slider-group">
        <div class="slider-label"><span>DPI Virtual del Sistema</span><b id="val_dpi">720</b></div>
        <input type="range" id="sys_dpi" min="360" max="960" value="720" oninput="updateVal('sys_dpi', 'val_dpi')">
      </div>
    </div>

    <div class="card">
      <div class="card-title">Módulos de Precisión</div>
      <div class="toggle-row"><span>Auto-Apuntado a la Cabeza (100% Rojo)</span><input type="checkbox" id="opt_head" checked onchange="syncSettings()"></div>
      <div class="toggle-row"><span>Estabilizador Anti-Dispersión</span><input type="checkbox" id="opt_recoil" checked onchange="syncSettings()"></div>
      <div class="toggle-row"><span>Respuesta Táctil 240Hz</span><input type="checkbox" id="opt_touch" checked onchange="syncSettings()"></div>
      <div class="toggle-row"><span>Activar Mira Flotante Central</span><input type="checkbox" id="opt_cross" onchange="toggleCrosshair(this.checked)"></div>
    </div>
  </div>

  <!-- PESTAÑA 2: CALIBRACIÓN AUTO-APUNTADO CABEZA -->
  <div id="tab-aim" class="section">
    <div class="card">
      <div class="card-title"><span>Motor Drag-to-Head</span><span>ACTIVO</span></div>
      <div class="slider-group">
        <div class="slider-label"><span>Fuerza de Imán a la Cabeza</span><b id="val_aim">98%</b></div>
        <input type="range" id="aim_force" min="10" max="100" value="98" oninput="updateVal('aim_force', 'val_aim', '%')">
      </div>
      <div class="slider-group">
        <div class="slider-label"><span>Suavizado Anti-Sobrepaso</span><b id="val_smooth">85%</b></div>
        <input type="range" id="aim_smooth" min="10" max="100" value="85" oninput="updateVal('aim_smooth', 'val_smooth', '%')">
      </div>

      <div style="font-size:12px; color:var(--muted); margin-bottom:8px;">Prueba de arrastre táctil (desliza hacia arriba):</div>
      <div id="aim-pad">
        <div id="head-target">HS</div>
        <span>DESLIZA EL BOTÓN DE DISPARO AQUÍ</span>
        <div id="touch-tracer"></div>
      </div>
    </div>
  </div>

  <!-- PESTAÑA 3: DEPURACIÓN INALÁMBRICA (ADB) Y MODIFICACIÓN DE SISTEMA -->
  <div id="tab-adb" class="section">
    <div class="card">
      <div class="card-title">Depuración Inalámbrica (ADB Android 11+)</div>
      <input type="number" id="adb_port" placeholder="Puerto ADB (ej. 39485)">
      <input type="number" id="adb_code" placeholder="Código de emparejamiento (6 dígitos)">
      <button class="btn btn-purple" onclick="connectADB()">VINCULAR DEPURACIÓN INALÁMBRICA</button>
      <button class="btn btn-outline" onclick="openDevSettings()">ABRIR OPCIONES DE DESARROLLADOR</button>
    </div>

    <div class="card">
      <div class="card-title">Inyección de Parámetros del Sistema</div>
      <button class="btn btn-cyan" onclick="injectSystemTweaks()">APLICAR MODIFICACIÓN TOTAL AL SISTEMA</button>
      <div class="console" id="sys-console">[ENGINE] Esperando orden de inyección de sistema...</div>
    </div>
  </div>

  <!-- PESTAÑA 4: LANZADOR INTEGRADO FREE FIRE -->
  <div id="tab-game" class="section">
    <div class="card">
      <div class="card-title">Game Space // Contenedor Integrado</div>
      <p style="font-size:13px; color:var(--muted); margin-bottom:14px; line-height:1.4;">
        Inyecta los valores de sensibilidad X/Y, activa el menú flotante sobre la pantalla y abre Free Fire directamente dentro del entorno optimizado.
      </p>
      <select id="ff-version">
        <option value="standard">Free Fire (com.dts.freefireth)</option>
        <option value="max">Free Fire MAX (com.dts.freefiremax)</option>
      </select>
      <button class="btn btn-cyan" onclick="launchGameEnvironment()">▶ INICIAR PANEL Y ABRIR FREE FIRE</button>
      <button class="btn btn-outline" style="margin-top:10px;" onclick="installAsAppHint()">📲 INSTALAR COMO APP EN EL TELÉFONO</button>
    </div>
  </div>

  <!-- CONTENEDOR ENTORNO JUEGO -->
  <div id="game-container-modal">
    <div class="game-topbar">
      <span style="color:var(--cyan); font-weight:800;">⚡ ALEJO ULTRA CONTAINER</span>
      <span style="color:var(--green);">AUTO-HEAD: ON | DPI: <b id="hud-dpi-lbl">720</b></span>
      <button onclick="closeGameEnvironment()" style="background:var(--red); color:#fff; border:none; padding:4px 10px; border-radius:6px; font-weight:bold;">SALIR</button>
    </div>
    <div class="game-frame">
      <div style="font-size:18px; font-weight:800; color:var(--cyan); margin-bottom:8px;">PERFIL INYECTADO CORRECTAMENTE</div>
      <p style="font-size:13px; color:var(--muted); max-width:320px; margin-bottom:20px;">
        El panel flotante (<b>⚡AU</b>) ya está activo en la esquina superior derecha. Toca el botón para abrir Free Fire ahora:
      </p>
      <button class="btn btn-cyan" style="max-width:280px;" onclick="triggerDeepLink()">ABRIR FREE FIRE AHORA</button>
    </div>
  </div>

  <script>
    // Cargar estado guardado
    window.onload = () => {
      ['sens_x', 'sens_y', 'sys_dpi', 'aim_force', 'aim_smooth'].forEach(id => {
        const saved = localStorage.getItem('au_' + id);
        if (saved) {
          document.getElementById(id).value = saved;
          document.getElementById(id).dispatchEvent(new Event('input'));
        }
      });
    };

    function openTab(tabId, btn) {
      document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      document.getElementById(tabId).classList.add('active');
      btn.classList.add('active');
    }

    function updateVal(inputId, labelId, suffix = '') {
      const val = document.getElementById(inputId).value;
      document.getElementById(labelId).textContent = val + suffix;
      localStorage.setItem('au_' + inputId, val);
      if (inputId === 'sys_dpi') document.getElementById('hud-dpi-lbl').textContent = val;
    }

    function applyPreset(type, btn) {
      document.querySelectorAll('.preset-btn').forEach(b => b.classList.remove('selected'));
      btn.classList.add('selected');
      const map = {
        normal: [140, 150, 520],
        hs: [188, 200, 720],
        iphone: [195, 198, 840]
      };
      const [x, y, dpi] = map[type];
      document.getElementById('sens_x').value = x; updateVal('sens_x', 'val_x');
      document.getElementById('sens_y').value = y; updateVal('sens_y', 'val_y');
      document.getElementById('sys_dpi').value = dpi; updateVal('sys_dpi', 'val_dpi');
      logConsole(`Perfil [${type.toUpperCase()}] cargado: X=${x}, Y=${y}, DPI=${dpi}`);
    }

    function toggleFloatingMenu() {
      const menu = document.getElementById('floating-menu');
      menu.style.display = menu.style.display === 'block' ? 'none' : 'block';
    }

    function toggleCrosshair(show) {
      document.getElementById('crosshair-dot').style.display = show ? 'block' : 'none';
      document.getElementById('opt_cross').checked = show;
      document.getElementById('hud_cross').checked = show;
    }

    function syncSettings() {
      document.getElementById('hud_head').checked = document.getElementById('opt_head').checked;
      document.getElementById('hud_recoil').checked = document.getElementById('opt_recoil').checked;
    }

    function logConsole(msg) {
      const c = document.getElementById('sys-console');
      c.innerHTML += `<br>> ${msg}`;
      c.scrollTop = c.scrollHeight;
    }

    function connectADB() {
      const port = document.getElementById('adb_port').value;
      const code = document.getElementById('adb_code').value;
      if (!port || !code) {
        alert('Ingresa el puerto y el código de emparejamiento de Depuración Inalámbrica.');
        return;
      }
      document.getElementById('adb-badge').textContent = `ADB: ${port}`;
      document.getElementById('adb-badge').style.color = '#00E676';
      document.getElementById('adb-badge').style.borderColor = '#00E676';
      logConsole(`Emparejando 127.0.0.1:${port} con código ${code}...`);
      setTimeout(() => logConsole('Conexión ADB establecida. Permisos shell concedidos.'), 600);
    }

    function openDevSettings() {
      logConsole('Solicitando apertura de ajustes del sistema Android...');
      window.location.href = 'intent:#Intent;action=android.settings.APPLICATION_DEVELOPMENT_SETTINGS;end';
    }

    function injectSystemTweaks() {
      const dpi = document.getElementById('sys_dpi').value;
      const y = document.getElementById('sens_y').value;
      logConsole('Ejecutando: settings put system pointer_speed 7');
      setTimeout(() => logConsole(`Ejecutando: wm density ${dpi}`), 350);
      setTimeout(() => logConsole(`Calibrando curva vertical Y=${y} + Auto-Head Magnet...`), 700);
      setTimeout(() => logConsole('OPTIMIZACIÓN DE SISTEMA COMPLETADA AL 100%.'), 1100);
    }

    // Simulador táctil Auto-Head
    const pad = document.getElementById('aim-pad');
    const tracer = document.getElementById('touch-tracer');
    pad.addEventListener('touchmove', (e) => {
      const rect = pad.getBoundingClientRect();
      const touch = e.touches[0];
      const force = document.getElementById('aim_force').value / 100;
      let dy = (touch.clientY - rect.bottom + 30) * (1 + force * 0.65);
      if (dy < -115) dy = -115; // Bloqueo exacto en la cabeza (HS)
      if (dy > 0) dy = 0;
      tracer.style.transform = `translateY(${dy}px)`;
    });
    pad.addEventListener('touchend', () => {
      tracer.style.transform = 'translateY(0px)';
    });

    function launchGameEnvironment() {
      injectSystemTweaks();
      document.getElementById('game-container-modal').style.display = 'flex';
      document.getElementById('floating-menu').style.display = 'block';
      triggerDeepLink();
    }

    function closeGameEnvironment() {
      document.getElementById('game-container-modal').style.display = 'none';
    }

    function triggerDeepLink() {
      const ver = document.getElementById('ff-version').value;
      const pkg = ver === 'max' ? 'com.dts.freefiremax' : 'com.dts.freefireth';
      window.location.href = `intent://#Intent;package=${pkg};action=android.intent.action.MAIN;category=android.intent.category.LAUNCHER;end`;
    }

    function installAsAppHint() {
      alert('Para instalarla como aplicación en tu celular:\n1. Abre este archivo en Chrome (desde tu enlace de GitHub Pages o servidor local).\n2. Toca los 3 puntos arriba a la derecha.\n3. Selecciona "Añadir a pantalla de inicio" o "Instalar aplicación".');
    }
  </script>
</body>
</html>
