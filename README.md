<_index.html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>BioSnap</title>
  <style>
    /* ============================
       BioSnap — Apariencia refinada
       Mantengo intacto todo el contenido y la lógica.
       Solo cambian estilos visuales (sin tocar texto ni JS).
       ============================ */

    /* Tipografía moderna y variables de color */
    :root{
      --green-700: #2e7d32;
      --green-600: #388e3c;
      --green-500: #43a047;
      --accent: #7bd389;
      --muted: #f4f4f4;
      --card-bg: #ffffff;
      --soft-shadow: 0 6px 18px rgba(18, 52, 71, 0.06);
      --glass: rgba(255,255,255,0.6);
      --radius: 12px;
    }

    /* Fuente preferida (fall back a Arial si no disponible) */
    body {
      font-family: "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      margin: 0;
      background-color: var(--muted);
      color: #243033;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height: 1.45;
      font-size: 16px;
    }

    /* Header con degradado suave y separación */
    header {
      background: linear-gradient(90deg, rgba(46,125,50,1) 0%, rgba(67,160,71,1) 100%);
      color: #fff;
      padding: 28px 18px;
      text-align: center;
      box-shadow: 0 4px 18px rgba(0,0,0,0.08);
    }

    header img {
      height: 96px;
      width: 96px;
      border-radius: 50%;
      object-fit: cover;
      box-shadow: 0 6px 18px rgba(0,0,0,0.12);
      display: block;
      margin: 0 auto 10px;
      border: 4px solid rgba(255,255,255,0.08);
      background: linear-gradient(180deg, rgba(255,255,255,0.04), rgba(255,255,255,0.02));
    }

    header h1 {
      margin: 4px 0 6px;
      font-size: 28px;
      letter-spacing: 0.6px;
      font-weight: 700;
    }

    header p {
      margin: 0;
      opacity: 0.95;
      font-size: 14px;
    }

    /* NAV refinado: pill buttons with subtle hover */
    nav {
      background: linear-gradient(90deg, rgba(56,142,60,0.95) 0%, rgba(67,160,71,0.96) 100%);
      padding: 12px;
      text-align: center;
      box-shadow: 0 2px 10px rgba(0,0,0,0.04);
    }

    nav a {
      color: white;
      margin: 0 10px;
      text-decoration: none;
      font-weight: 600;
      cursor: pointer;
      display: inline-block;
      padding: 10px 18px;
      border-radius: 999px;
      transition: transform .14s ease, box-shadow .14s ease, background .14s ease;
      background: rgba(255,255,255,0.03);
      border: 1px solid rgba(255,255,255,0.04);
      box-shadow: 0 2px 6px rgba(0,0,0,0.03);
      font-size: 14px;
    }

    nav a:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 24px rgba(0,0,0,0.08);
      background: rgba(255,255,255,0.06);
    }

    /* Section base: cards centered with consistent radius */
    section {
      padding: 34px;
      max-width: 880px;
      margin: 22px auto;
      background-color: var(--card-bg);
      box-shadow: var(--soft-shadow);
      border-radius: 14px;
      transition: box-shadow .18s ease, transform .18s ease;
      overflow: visible;
    }

    section h2 {
      margin-top: 0;
      font-size: 20px;
      color: #16302b;
    }

    section p {
      color: #334b48;
      margin-bottom: 12px;
    }

    footer {
      background-color: var(--green-700);
      color: white;
      text-align: center;
      padding: 22px;
      margin-top: 36px;
      border-top-left-radius: 8px;
      border-top-right-radius: 8px;
      box-shadow: 0 -6px 16px rgba(0,0,0,0.04);
    }

    input[type="file"] {
      margin-top: 12px;
    }

    #resultadoColores {
      margin-top: 18px;
    }

    /* Ocultas por defecto (se controlan por JS) */
    #inicio, #museo, #colors {
      display: none;
    }

    /* —————————————————————
       Estilos para Colors (mejorados visualmente)
       ————————————————————— */
    .btn-upload {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 12px 18px;
      background: linear-gradient(180deg, var(--green-500), var(--green-600));
      color: white;
      border-radius: 12px;
      font-weight: 700;
      border: none;
      cursor: pointer;
      box-shadow: 0 8px 22px rgba(46,125,50,0.18);
      transition: transform .12s ease, box-shadow .12s ease, opacity .12s ease;
      text-decoration: none;
      font-size: 14px;
    }

    .btn-upload:hover {
      transform: translateY(-3px);
      box-shadow: 0 16px 34px rgba(46,125,50,0.16);
      opacity: 0.98;
    }

    .palette-table { 
      width:100%; 
      border-collapse:collapse; 
      margin-top:18px; 
      font-size: 0.95rem;
      border-radius: 8px;
      overflow: hidden;
      background: linear-gradient(180deg, rgba(255,255,255,0.985), rgba(250,250,250,0.98));
      border: 1px solid rgba(20,40,30,0.03);
    }

    .palette-table thead tr {
      background: linear-gradient(90deg, rgba(240,247,240,0.9), rgba(250,252,250,0.95));
    }

    .palette-table th, .palette-table td { 
      padding:12px 14px; 
      border-bottom:1px solid rgba(0,0,0,0.04); 
    }

    .palette-table th { 
      text-align:left; 
      font-size:.85rem; 
      color:#40604f; 
      text-transform: uppercase;
      letter-spacing: 0.6px;
      font-weight: 700;
    }

    .palette-chip { 
      width:42px; 
      height:42px; 
      border-radius:10px; 
      border:1px solid rgba(0,0,0,0.06); 
      box-shadow: 0 6px 14px rgba(0,0,0,0.06);
      transition: transform 0.18s ease, box-shadow 0.18s ease;
      display:inline-block;
      vertical-align: middle;
    }

    .palette-chip:hover {
      transform: scale(1.08);
      box-shadow: 0 12px 26px rgba(0,0,0,0.10);
    }

    .text-right { text-align:right; }
    .tnum { font-variant-numeric: tabular-nums; }

    .dom-card { 
      display:flex; 
      align-items:center; 
      gap:14px; 
      padding:14px; 
      border:1px solid rgba(0,0,0,0.04); 
      border-radius:12px; 
      margin-top:18px; 
      background: linear-gradient(180deg, #ffffff, #fbfffb);
      box-shadow: 0 10px 24px rgba(6,18,12,0.04);
    }

    .rgb-wrap { margin-top:16px; }
    .rgb-row { display:flex; align-items:center; gap:10px; margin:8px 0; }
    .rgb-label { width:28px; font-weight:700; color:#334d40; font-size:13px; }
    .rgb-bar { 
      height:14px; 
      border-radius:7px; 
      background:linear-gradient(90deg,#eeeeee,#f7f7f7); 
      position:relative; 
      overflow:hidden; 
      flex:1; 
      border:1px solid rgba(0,0,0,0.03);
    }
    .rgb-fill { height:100%; border-radius:7px; transition: width .28s ease; }
    .rgb-value { width:48px; text-align:right; font-weight:700; color:#244233; }

    .clickable { 
      cursor:pointer; 
      color:var(--green-700); 
      font-weight:700; 
    }
    .clickable:hover {
      text-decoration: underline;
    }

    /* —————————————————————
       Estilos para Museo (mejorados)
       ————————————————————— */
    /* Use existing IDs/classes—only visual rules here */
    #museoAdmin {
      border-radius: 12px;
      padding: 18px;
      background: linear-gradient(180deg,#fbfff9,#f7fff6);
      border: 1px solid rgba(12,30,18,0.03);
      box-shadow: 0 8px 24px rgba(20,60,40,0.04);
    }

    #museoAdmin h3 {
      margin: 0 0 12px 0;
      color: #1e5a3f;
      font-size: 18px;
    }

    #museoAdmin input[type="text"],
    #museoAdmin textarea,
    #museoAdmin input[type="file"] {
      border: 1px solid rgba(10,20,18,0.06);
      background: #fff;
      padding: 10px;
      border-radius: 8px;
      box-shadow: inset 0 1px 4px rgba(0,0,0,0.02);
      transition: box-shadow .12s ease, transform .08s ease;
    }

    #museoAdmin input[type="text"]:focus,
    #museoAdmin textarea:focus,
    #museoAdmin input[type="url"]:focus {
      outline: none;
      box-shadow: 0 6px 18px rgba(34,139,34,0.06);
      transform: translateY(-1px);
    }

    #museoGrid {
      margin-top: 16px;
    }

    .m-card {
      transition: transform .16s ease, box-shadow .16s ease;
      border-radius: 12px;
      overflow: hidden;
      background: linear-gradient(180deg,#ffffff,#fcfffc);
      border: 1px solid rgba(10,30,18,0.03);
    }

    .m-card:hover {
      transform: translateY(-6px);
      box-shadow: 0 18px 44px rgba(6,20,10,0.06);
    }

    .m-card img {
      height: 160px;
      width: 100%;
      object-fit: cover;
      display:block;
      border-bottom: 1px solid rgba(0,0,0,0.03);
    }

    .m-body {
      padding: 12px;
    }

    .m-body h4 {
      margin: 6px 0 4px;
      color: #183b2e;
    }

    .m-actions {
      padding: 8px;
      display:flex;
      justify-content: flex-end;
      gap: 8px;
      border-top: 1px dashed rgba(0,0,0,0.03);
      background: linear-gradient(180deg, rgba(255,255,255,0.98), rgba(250,250,250,0.98));
    }

    .m-actions button {
      padding: 8px 10px;
      border-radius: 8px;
      border: none;
      cursor: pointer;
      font-weight: 700;
    }

    .m-btn-edit { background: linear-gradient(180deg,#fff3c4,#ffe082); }
    .m-btn-delete { background: linear-gradient(180deg,#ff8a80,#ef5350); color: #fff; }

    /* Responsive tweaks */
    @media (max-width:900px){
      section { padding: 22px; margin: 16px; }
      header h1 { font-size: 22px; }
      nav a { padding: 8px 12px; margin: 6px; font-size: 13px; }
      .m-card img { height: 140px; }
      .palette-chip { width:36px; height:36px; border-radius:8px; }
    }

    @media (max-width:520px){
      nav { padding: 8px; }
      .palette-table th, .palette-table td { padding:10px; font-size:13px; }
      header img { height:72px; width:72px; }
    }

    /* Small helpers */
    .muted { color:#6b8b7a; font-size:14px; }
    .spaced { margin-top:12px; margin-bottom:12px; }

    /* End of appearance CSS — no text/content changed below */
  </style>
</head>
<body>

  <header>
    <img src="logo.png.png" alt="Logo BioSnap">
    <h1>BioSnap</h1>
    <p>Captura. Identifica. Conserva.</p>
  </header>

  <nav>
    <a onclick="mostrarSeccion('inicio')">Inicio</a>
    <a onclick="mostrarSeccion('museo')">Museo</a>
    <a onclick="mostrarSeccion('colors')">Colors</a>
  </nav>

  <section id="inicio">
    <h2>Bienvenido a BioSnap</h2>
    <p>BioSnap es una herramienta ecológica que te permite identificar animales con solo una foto. Ideal para exploradores, conservacionistas y curiosos de la naturaleza.</p>
    <p>Sube una imagen, explora el museo de órdenes biológicos o analiza los colores dominantes de una especie.</p>
  </section>

  <!-- ——— SOLO ESTA SECCIÓN MUSEO FUE MODIFICADA ——— -->
  <section id="museo">
    <h2>Museo de Órdenes Biológicos</h2>
    <p>Explora los órdenes más representativos del reino animal. Cada grupo contiene especies fascinantes que cumplen funciones clave en los ecosistemas.</p>
    <ul>
      <li><strong>Lepidoptera</strong> – Mariposas y polillas</li>
      <li><strong>Odonata</strong> – Libélulas y caballitos del diablo</li>
      <li><strong>Orthoptera</strong> – Saltamontes y grillos</li>
      <li><strong>Hymenoptera</strong> – Abejas, avispas y hormigas</li>
      <li><strong>Coleoptera</strong> – Escarabajos</li>
    </ul>

    <!-- apartado privado para administrar el museo (solo tú lo usas) -->
    <div id="museoAdmin" style="margin-top:20px; padding:12px; border:1px solid #eee; border-radius:8px; background:#fafafa;">
      <h3 style="margin-top:0">Agregar especie (panel privado)</h3>

      <!-- Puedes subir archivo o pegar URL: si subes archivo se usará el archivo -->
      <label style="font-weight:600; display:block; margin-top:8px;">Nombre común</label>
      <input type="text" id="museo_nombreComun" placeholder="Ej. Golondrina" />

      <label style="font-weight:600; display:block; margin-top:8px;">Nombre científico</label>
      <input type="text" id="museo_nombreCientifico" placeholder="Ej. Hirundo rustica" />

      <label style="font-weight:600; display:block; margin-top:8px;">Orden biológico</label>
      <input type="text" id="museo_orden" placeholder="Ej. Passeriformes" />

      <label style="font-weight:600; display:block; margin-top:8px;">Descripción corta</label>
      <textarea id="museo_descripcion" rows="3" placeholder="Notas, hábitat, curiosidades..." style="width:100%;"></textarea>

      <label style="font-weight:600; display:block; margin-top:8px;">Imagen (archivo)</label>
      <input type="file" id="museo_imagenFile" accept="image/*" />

      <label style="font-weight:600; display:block; margin-top:8px;">-- o pegar URL de imagen --</label>
      <input type="text" id="museo_imagenURL" placeholder="https://ejemplo.com/miimagen.jpg" />

      <div style="margin-top:10px;">
        <button id="museoGuardarBtn">Guardar en museo</button>
        <button id="museoExportBtn" style="margin-left:8px;background:#555">Exportar (JSON)</button>
        <input type="file" id="museoImportFile" accept=".json" style="display:inline-block; margin-left:8px;" />
      </div>
      <p style="font-size:12px; color:#666; margin-top:8px;">Las entradas se guardan en tu navegador (LocalStorage). Solo tú puedes agregarlas desde este panel.</p>
    </div>

    <h3 style="margin-top:20px">Galería del Museo</h3>

    <!-- filtros / buscador simples -->
    <div style="display:flex; gap:8px; align-items:center; margin-bottom:12px;">
      <input id="museoFiltroOrden" placeholder="Filtrar por orden (ej. Lepidoptera)" style="flex:1; padding:8px" />
      <input id="museoBuscar" placeholder="Buscar por nombre..." style="flex:1; padding:8px" />
      <select id="museoSort" style="padding:8px;">
        <option value="fecha_desc">Recientes</option>
        <option value="nombre_asc">Nombre A-Z</option>
        <option value="nombre_desc">Nombre Z-A</option>
      </select>
      <button id="museoAplicar" style="padding:8px">Aplicar</button>
    </div>

    <div id="museoGrid" style="display:grid; grid-template-columns:repeat(auto-fill,minmax(220px,1fr)); gap:16px;"></div>

    <!-- Estilos y script específicos del museo se inyectan aquí para no tocar el resto del archivo -->
    <style>
      .m-card { background:#fff; border:1px solid #e6e6e6; border-radius:10px; overflow:hidden; box-shadow:0 2px 6px rgba(0,0,0,0.04); }
      .m-card img { width:100%; height:160px; object-fit:cover; display:block; }
      .m-card .m-body { padding:10px; }
      .m-card h4 { margin:6px 0 4px; font-size:16px; }
      .m-card em { color:#666; display:block; margin-bottom:6px; }
      .m-card p { font-size:14px; margin:4px 0; color:#333; }
      .m-card .m-actions { display:flex; gap:8px; justify-content:flex-end; padding:8px; border-top:1px solid #f1f1f1; }
      .m-card .m-actions button { padding:6px 10px; cursor:pointer; border: none; border-radius:6px; }
      .m-btn-edit { background:#ffd54f; }
      .m-btn-delete { background:#ef5350; color:white; }
    </style>

    <script>
      (function(){
        // Helper: obtener colección
        function museoLeer() {
          try {
            return JSON.parse(localStorage.getItem('museoColeccion')||'[]');
          } catch(e) { return []; }
        }

        // Helper: guardar colección
        function museoGuardarColeccion(arr) {
          localStorage.setItem('museoColeccion', JSON.stringify(arr));
        }

        // Renderizar tarjetas según filtros
        function museoRenderizar() {
          const grid = document.getElementById('museoGrid');
          grid.innerHTML = '';
          let colec = museoLeer();

          // Aplicar filtros
          const filtroOrden = (document.getElementById('museoFiltroOrden').value || '').trim().toLowerCase();
          const buscar = (document.getElementById('museoBuscar').value || '').trim().toLowerCase();
          const sort = document.getElementById('museoSort').value;

          if (filtroOrden) {
            colec = colec.filter(x => (x.orden||'').toLowerCase().includes(filtroOrden));
          }
          if (buscar) {
            colec = colec.filter(x => (x.nombreComun||'').toLowerCase().includes(buscar) || (x.nombreCientifico||'').toLowerCase().includes(buscar));
          }

          if (sort === 'nombre_asc') colec.sort((a,b)=> (a.nombreComun||'').localeCompare(b.nombreComun||''));
          else if (sort === 'nombre_desc') colec.sort((a,b)=> (b.nombreComun||'').localeCompare(a.nombreComun||''));
          else colec.sort((a,b)=> (b._ts||0) - (a._ts||0)); // fecha desc por defecto

          colec.forEach((item, idx) => {
            const card = document.createElement('div');
            card.className = 'm-card';
            card.innerHTML = `
              <img src="${item.imagen}" alt="${escapeHtml(item.nombreComun||'')}">
              <div class="m-body">
                <h4>${escapeHtml(item.nombreComun||'')}</h4>
                <em>${escapeHtml(item.nombreCientifico||'')}</em>
                <p><strong>Orden:</strong> ${escapeHtml(item.orden||'')}</p>
                <p>${escapeHtml(item.descripcion||'')}</p>
              </div>
              <div class="m-actions">
                <button class="m-btn-edit" data-idx="${idx}">Editar</button>
                <button class="m-btn-delete" data-idx="${idx}">Eliminar</button>
              </div>
            `;
            grid.appendChild(card);
          });

          // Attach events for edit/delete
          Array.from(document.getElementsByClassName('m-btn-delete')).forEach(btn=>{
            btn.onclick = function(){
              const idx = parseInt(this.getAttribute('data-idx'),10);
              if (confirm('Eliminar esta entrada del museo?')) {
                let c = museoLeer();
                c.splice(idx,1);
                museoGuardarColeccion(c);
                museoRenderizar();
              }
            };
          });

          Array.from(document.getElementsByClassName('m-btn-edit')).forEach(btn=>{
            btn.onclick = function(){
              const idx = parseInt(this.getAttribute('data-idx'),10);
              let c = museoLeer();
              const item = c[idx];
              if(!item) return;
              // Rellenar formulario con valores actuales
              document.getElementById('museo_nombreComun').value = item.nombreComun || '';
              document.getElementById('museo_nombreCientifico').value = item.nombreCientifico || '';
              document.getElementById('museo_orden').value = item.orden || '';
              document.getElementById('museo_descripcion').value = item.descripcion || '';
              document.getElementById('museo_imagenURL').value = item.imagen || '';
              // marcar un flag en el botón para indicar edición
              const guardarBtn = document.getElementById('museoGuardarBtn');
              guardarBtn.dataset.editIdx = idx;
              guardarBtn.textContent = 'Guardar cambios';
              window.scrollTo({ top: document.getElementById('museoAdmin').offsetTop - 20, behavior:'smooth' });
            };
          });
        }

        // Escape simple
        function escapeHtml(str) {
          return String(str).replace(/[&<>"']/g, function(m){ return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":"&#39;"}[m]; });
        }

        // Agregar / guardar especie (maneja crear y editar)
        function museoAgregar() {
          const nombreComun = document.getElementById('museo_nombreComun').value.trim();
          const nombreCientifico = document.getElementById('museo_nombreCientifico').value.trim();
          const orden = document.getElementById('museo_orden').value.trim();
          const descripcion = document.getElementById('museo_descripcion').value.trim();
          const fileInput = document.getElementById('museo_imagenFile');
          const urlInput = document.getElementById('museo_imagenURL').value.trim();

          if (!nombreComun || !nombreCientifico || !orden || !descripcion) {
            alert('Por favor completa los campos de texto.');
            return;
          }

          const guardarBtn = document.getElementById('museoGuardarBtn');
          const editIdx = guardarBtn.dataset.editIdx !== undefined ? parseInt(guardarBtn.dataset.editIdx,10) : null;

          function finalizeSave(imgData) {
            let colec = museoLeer();
            const item = {
              nombreComun,
              nombreCientifico,
              orden,
              descripcion,
              imagen: imgData,
              _ts: Date.now()
            };
            if (editIdx !== null && !isNaN(editIdx)) {
              colec[editIdx] = item;
              delete guardarBtn.dataset.editIdx;
              guardarBtn.textContent = 'Guardar en museo';
            } else {
              colec.push(item);
            }
            museoGuardarColeccion(colec);
            museoRenderizar();
            // limpiar formulario
            document.getElementById('museo_nombreComun').value = '';
            document.getElementById('museo_nombreCientifico').value = '';
            document.getElementById('museo_orden').value = '';
            document.getElementById('museo_descripcion').value = '';
            document.getElementById('museo_imagenFile').value = '';
            document.getElementById('museo_imagenURL').value = '';
          }

          // Prioriza el archivo si hay uno
          if (fileInput.files && fileInput.files[0]) {
            const f = fileInput.files[0];
            const reader = new FileReader();
            reader.onload = function(ev) {
              finalizeSave(ev.target.result);
            };
            reader.readAsDataURL(f);
          } else if (urlInput) {
            finalizeSave(urlInput);
          } else {
            alert('Sube un archivo o pega una URL de imagen.');
          }
        }

        // Exportar JSON
        function museoExportar() {
          const colec = museoLeer();
          const blob = new Blob([JSON.stringify(colec, null, 2)], {type:'application/json'});
          const url = URL.createObjectURL(blob);
          const a = document.createElement('a');
          a.href = url;
          a.download = 'museo_export.json';
          document.body.appendChild(a);
          a.click();
          a.remove();
          URL.revokeObjectURL(url);
        }

        // Importar JSON
        function museoImportar(file) {
          if (!file) return;
          const reader = new FileReader();
          reader.onload = function(e) {
            try {
              const data = JSON.parse(e.target.result);
              if (!Array.isArray(data)) throw new Error('Formato inválido');
              // añadir timestamps si faltan
              data.forEach(d => { if (!d._ts) d._ts = Date.now(); });
              museoGuardarColeccion(data);
              museoRenderizar();
              alert('Importación completada.');
            } catch(err) {
              alert('Error al importar: ' + err.message);
            }
          };
          reader.readAsText(file);
        }

        // Hook de botones
        document.addEventListener('click', function(ev){
          if (ev.target && ev.target.id === 'museoGuardarBtn') {
            ev.preventDefault();
            museoAgregar();
          }
          if (ev.target && ev.target.id === 'museoExportBtn') {
            ev.preventDefault();
            museoExportar();
          }
          if (ev.target && ev.target.id === 'museoAplicar') {
            ev.preventDefault();
            museoRenderizar();
          }
        });

        document.getElementById('museoImportFile').addEventListener('change', function(e){
          const f = e.target.files[0];
          if (f) museoImportar(f);
        });

        // Mostrar al inicio (carga)
        function museoCargar() {
          museoRenderizar();
        }

        // Exponer localmente para debug si necesitas
        window.museoCargar = museoCargar;

        // Cargar cuando DOM esté listo (no toca tu window.onload original)
        document.addEventListener('DOMContentLoaded', function(){
          try { museoCargar(); } catch(e){ /* silencioso */ }
        });

      })();
    </script>
  </section>
  <!-- ——— FIN DE MUSEO ——— -->

  <section id="colors">
    <h2>🎨 Reconocimiento de Colores</h2>
    <p>Sube una imagen <strong>PNG sin fondo</strong> para analizar los colores dominantes.</p>
    
    <label for="imagenInput" class="btn-upload">📂 Seleccionar imagen</label>
    <input type="file" id="imagenInput" accept="image/png" hidden>
    
    <canvas id="canvas" style="display:none;"></canvas>
    <div id="resultadoColores"></div>
  </section>

  <footer>
    <p>&copy; 2025 BioSnap. Todos los derechos reservados.</p>
  </footer>

  <script>
    function mostrarSeccion(id) {
      document.getElementById('inicio').style.display = 'none';
      document.getElementById('museo').style.display = 'none';
      document.getElementById('colors').style.display = 'none';
      document.getElementById(id).style.display = 'block';
      window.scrollTo(0, 0);
    }

    window.onload = function() {
      mostrarSeccion('inicio');
    };

    function rgbToHex(r, g, b) {
      return "#" + [r, g, b].map(x => {
        const hex = x.toString(16);
        return hex.length === 1 ? "0" + hex : hex;
      }).join("");
    }

    // === Paleta grande con nombres precisos ===
    let _LARGE_PALETTE = null;

    function rgbToHsl(r, g, b) {
      r /= 255; g /= 255; b /= 255;
      const max = Math.max(r, g, b), min = Math.min(r, g, b);
      let h, s, l = (max + min) / 2;
      if (max === min) {
        h = s = 0;
      } else {
        const d = max - min;
        s = l > 0.5 ? d / (2 - max - min) : d / (max + min);
        switch (max) {
          case r: h = (g - b) / d + (g < b ? 6 : 0); break;
          case g: h = (b - r) / d + 2; break;
          case b: h = (r - g) / d + 4; break;
        }
        h = h * 60;
      }
      return [Math.round(h), Math.round(s * 100), Math.round(l * 100)];
    }

    function nameFromHsl(h, s, l) {
      if (l <= 5) return "Negro";
      if (l >= 95) return "Blanco";
      if (s <= 10) {
        if (l < 15) return "Gris muy oscuro";
        if (l < 30) return "Gris oscuro";
        if (l < 60) return "Gris";
        if (l < 80) return "Gris claro";
        return "Gris muy claro";
      }
      let base;
      if (h < 15 || h >= 345) base = "Rojo";
      else if (h < 35) base = "Rojo anaranjado";
      else if (h < 50) base = "Naranja";
      else if (h < 65) base = "Amarillo anaranjado";
      else if (h < 85) base = "Amarillo verdoso";
      else if (h < 110) base = "Verde lima";
      else if (h < 140) base = "Verde";
      else if (h < 170) base = "Verde azulado";
      else if (h < 195) base = "Turquesa";
      else if (h < 220) base = "Azul";
      else if (h < 245) base = "Azul marino";
      else if (h < 275) base = "Violeta";
      else if (h < 305) base = "Magenta";
      else if (h < 330) base = "Rosa";
      else base = "Rojo";
      let adjParts = [];
      if (s < 25) adjParts.push("Pálido");
      else if (s > 80) adjParts.push("Vibrante");
      if (l < 30) adjParts.push("Oscuro");
      else if (l > 70) adjParts.push("Claro");
      if (base.includes("Verde") && h >= 80 && h <= 100 && s < 60 && l < 50) base = "Verde oliva";
      if (base.includes("Verde") && h >= 80 && h <= 100 && s < 50 && l < 40) base = "Verde militar";
      if (base === "Azul" && l < 25) base = "Azul marino";
      if (base === "Azul" && l > 70) base = "Azul cielo";
      if (base === "Rojo" && l < 35) base = "Granate";
      if (base === "Naranja" && l < 35) base = "Naranja quemado";
      if (base === "Turquesa" && l > 75) base = "Turquesa claro";
      const adj = adjParts.join(" ");
      return (adj ? adj + " " : "") + base;
    }

    function buildLargePalette(step = 17) {
      if (_LARGE_PALETTE) return _LARGE_PALETTE;
      const pal = [];
      for (let r = 0; r <= 255; r += step) {
        for (let g = 0; g <= 255; g += step) {
          for (let b = 0; b <= 255; b += step) {
            const [h, s, l] = rgbToHsl(r, g, b);
            const name = nameFromHsl(h, s, l);
            pal.push({ r, g, b, hex: rgbToHex(r, g, b), name });
          }
        }
      }
      _LARGE_PALETTE = pal;
      return pal;
    }

    function nombreDeColorMasCercano(r, g, b) {
      const pal = buildLargePalette();
      let bestIdx = -1;
      let bestDist = Infinity;
      for (let i = 0; i < pal.length; i++) {
        const p = pal[i];
        const dr = r - p.r, dg = g - p.g, db = b - p.b;
        const dist = dr*dr + dg*dg + db*db;
        if (dist < bestDist) {
          bestDist = dist;
          bestIdx = i;
          if (dist === 0) break;
        }
      }
      return pal[bestIdx].name;
    }

    function copiarAlPortapapeles(texto) {
      navigator.clipboard.writeText(texto).then(() => {
        alert("Copiado: " + texto);
      });
    }

    function analizarColores(img) {
      const canvas = document.getElementById("canvas");
      const ctx = canvas.getContext("2d");
      canvas.width = img.width;
      canvas.height = img.height;
      ctx.drawImage(img, 0, 0);

      const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height).data;
      const pixels = [];
      for (let i = 0; i < imageData.length; i += 4) {
        const [r, g, b, a] = [imageData[i], imageData[i+1], imageData[i+2], imageData[i+3]];
        if (a > 30) pixels.push([r, g, b]);
      }

      if (pixels.length === 0) {
        document.getElementById("resultadoColores").innerHTML = "<p>No se detectaron píxeles visibles.</p>";
        return;
      }

      const grupos = {};
      const paso = 32;
      pixels.forEach(([r, g, b]) => {
        const key = `${Math.round(r/paso)*paso},${Math.round(g/paso)*paso},${Math.round(b/paso)*paso}`;
        grupos[key] = (grupos[key] || 0) + 1;
      });

      const colores = Object.entries(grupos)
        .sort((a,b) => b[1] - a[1])
        .slice(0, 5)
        .map(([key, count]) => {
          const [r, g, b] = key.split(',').map(Number);
          return { hex: rgbToHex(r, g, b), r, g, b, count };
        });

      const total = pixels.length;
      const resultado = document.getElementById("resultadoColores");

      let tabla = `
        <h3>Paleta de colores dominantes</h3>
        <table class="palette-table">
          <thead>
            <tr>
              <th>Color</th><th>Nombre</th><th>Hex</th><th class="text-right">%</th>
            </tr>
          </thead><tbody>
      `;

      colores.forEach(c => {
        const porcentaje = ((c.count / total) * 100).toFixed(1);
        const nombre = nombreDeColorMasCercano(c.r, c.g, c.b);
        tabla += `
          <tr>
            <td><div class="palette-chip" title="RGB(${c.r},${c.g},${c.b})" style="background:${c.hex};"></div></td>
            <td>${nombre}</td>
            <td><span class="clickable" onclick="copiarAlPortapapeles('${c.hex}')">${c.hex.toUpperCase()}</span></td>
            <td class="text-right tnum">${porcentaje}</td>
          </tr>
        `;
      });

      tabla += `</tbody></table>`;

      const dominante = colores[0];
      const nombreDominante = nombreDeColorMasCercano(dominante.r, dominante.g, dominante.b);
      const pctDom = (dominante.count/total*100).toFixed(1);

      const dominanteCard = `
        <div class="dom-card">
          <div class="palette-chip" style="background:${dominante.hex};"></div>
          <div><strong>Color dominante:</strong> ${nombreDominante} (${dominante.hex.toUpperCase()}) — 
            <span class="tnum">${pctDom}%</span>
          </div>
        </div>
      `;

      const rPct = Math.round(dominante.r/255*100);
      const gPct = Math.round(dominante.g/255*100);
      const bPct = Math.round(dominante.b/255*100);

      const barras = `
        <h3>Diagrama de barras RGB</h3>
        <div class="rgb-wrap">
          <div class="rgb-row"><div class="rgb-label">R</div>
            <div class="rgb-bar"><div class="rgb-fill" style="width:${rPct}%; background:red;"></div></div>
            <div class="rgb-value tnum">${dominante.r}</div>
          </div>
          <div class="rgb-row"><div class="rgb-label">G</div>
            <div class="rgb-bar"><div class="rgb-fill" style="width:${gPct}%; background:green;"></div></div>
            <div class="rgb-value tnum">${dominante.g}</div>
          </div>
          <div class="rgb-row"><div class="rgb-label">B</div>
            <div class="rgb-bar"><div class="rgb-fill" style="width:${bPct}%; background:blue;"></div></div>
            <div class="rgb-value tnum">${dominante.b}</div>
          </div>
        </div>
      `;

      resultado.innerHTML = tabla + dominanteCard + barras;
    }

    document.getElementById("imagenInput").addEventListener("change", function(e) {
      const file = e.target.files[0];
      if (!file) return;
      const img = new Image();
      img.onload = () => analizarColores(img);
      img.src = URL.createObjectURL(file);
    });
  </script>

</body>
</html>
