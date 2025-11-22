<!doctype html>

<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Biomas del planeta — Interactivo</title>
  <style>
    :root{
      --bg:#0f1724;
      --card:#0b1220;
      --accent:#16a34a;
      --muted:#94a3b8;
      --glass: rgba(255,255,255,0.03);
      color-scheme: dark;
    }
    * { box-sizing: border-box; }
    body {
      font-family: Inter, system-ui, Segoe UI, Roboto, "Helvetica Neue", Arial;
      margin: 0;
      background: linear-gradient(180deg,#081022 0%, #071325 100%);
      color: #e6eef8;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      overflow-x: hidden;
    }
    header {
      padding: 28px 20px;
      display: flex;
      align-items: center;
      gap: 18px;
      border-bottom: 1px solid rgba(255,255,255,0.03);
      opacity: 0;
      transform: translateY(-20px);
      animation: fadeIn 0.7s ease forwards;
    }
    @keyframes fadeIn { to { opacity:1; transform: translateY(0); } }
    .logo { width: 56px; height: 56px; border-radius: 10px; background: linear-gradient(135deg,#134e4a,#16a34a); display:flex; align-items:center; justify-content:center; font-weight:700; }
    .container { max-width:1100px; margin:28px auto; padding:0 18px; }
    h1{ font-size:1.6rem; margin:0 }
    p.lead{ color:var(--muted); margin-top:6px }
    nav{ display:flex; gap:10px; flex-wrap:wrap; margin-top:14px }
    nav a{ background:var(--glass); padding:8px 12px; border-radius:8px; color:var(--muted); text-decoration:none; font-size:0.9rem; transition:background .2s, transform .2s }
    nav a:hover{ background:rgba(255,255,255,0.07); transform:translateY(-3px) }main{ display:grid; grid-template-columns:1fr; gap:18px; margin-top:22px }
.biome{ background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); padding:18px; border-radius:12px; border:1px solid rgba(255,255,255,0.03); display:grid; grid-template-columns:360px 1fr; gap:16px; align-items:start; opacity:0; transform:translateY(30px); transition:opacity .8s ease, transform .8s ease }
.biome.visible{ opacity:1; transform:translateY(0) }
.media{ border-radius:10px; overflow:hidden; height:220px }
.media img{ width:100%; height:100%; object-fit:cover; display:block; transition:transform .5s ease, filter .4s ease }
.media img:hover{ transform:scale(1.05); filter:brightness(1) }
.meta h2{ margin:0 0 6px 0 }
.tags{ display:flex; gap:8px; flex-wrap:wrap; margin-top:8px }
.tag{ background:rgba(255,255,255,0.03); padding:6px 8px; border-radius:8px; color:var(--muted); font-size:.85rem }
.section{ margin-top:10px }
.small{ color:var(--muted); font-size:.95rem }
.grid-two{ display:grid; grid-template-columns:1fr 1fr; gap:12px }
.card{ background:rgba(255,255,255,0.02); padding:12px; border-radius:10px; border:1px solid rgba(255,255,255,0.02) }
.prevention ul{ margin:8px 0 0 18px }
footer{ margin:28px 0 60px 0; color:var(--muted); text-align:center }

/* modal */
.modal-backdrop{ position:fixed; inset:0; background:rgba(2,6,23,0.7); display:flex; align-items:center; justify-content:center; padding:20px; z-index:60 }
.modal{ background:var(--card); padding:18px; border-radius:12px; max-width:900px; width:100%; box-shadow:0 10px 30px rgba(2,6,23,0.6) }
.modal img{ width:100%; height:300px; object-fit:cover; border-radius:8px }
.close-btn{ margin-top:12px; background:var(--accent); color:#022; border:none; padding:8px 12px; border-radius:8px; cursor:pointer }

@media(max-width:900px){ .biome{ grid-template-columns:1fr } .media{ height:180px } .grid-two{ grid-template-columns:1fr } }

  </style>
</head>
<body>
  <header>
    <div class="logo">B</div>
    <div>
      <h1>Biomas del planeta — Interactivo</h1>
      <p class="lead">Explora los biomas: flora, fauna, clima, aporte ecológico, amenazas y curiosidades.</p>
      <nav id="toc"></nav>
    </div>
  </header>  <div class="container">
    <main id="content"></main><section class="card" style="margin-top:18px">
  <h3>Cómo usar esta página</h3>
  <ol>
    <li>Usa la navegación superior para ir a cualquier bioma.</li>
    <li>Cada bioma incluye secciones de información completa, curiosidades y gráficas.</li>
    <li>Puedes editar los datos en la variable <code>BIOMES</code>.</li>
  </ol>
</section>

<footer>
  <small>Biomas del mundo — Flora, fauna y curiosidades.</small>
</footer>

  </div>  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>  <script>
    const BIOMES = [
      {
        id: 'selva',
        name: 'Selva tropical',
        image: 'https://drive.google.com/uc?export=view&id=1GYZUqm0uAYq2J5Bo2YTcBMf4RHY-TpHg',
        description: 'Bosques densos y húmedos cercanos al ecuador, con enorme biodiversidad y varios estratos de vegetación.',
        flora: 'Árboles altos (ceibas, laureles), epífitas, lianas, helechos.',
        fauna: 'Primates, aves tropicales, anfibios, insectos, jaguares, tapires.',
        climate: 'Cálido y muy húmedo todo el año, con precipitaciones abundantes.',
        contribution: 'Regula el clima global, secuestra carbono, mantiene gran diversidad genética y recursos hídricos.',
        composition: { flora: 55, fauna: 30, otros: 15 },
        threats: { deforestación: 55, agricultura: 25, clima: 10, incendios: 5, urbanización: 5 },
        prevention: ['Crear reservas y corredores biológicos','Promover uso sostenible de la tierra','Consumo responsable de madera y productos','Apoyo a comunidades locales'],
        curiosities: ['Las selvas tropicales cubren solo el 6% de la superficie terrestre pero albergan más del 50% de las especies animales y vegetales.','Los jaguares son los depredadores tope de estos ecosistemas.']
      },
      {
        id: 'desierto',
        name: 'Desierto',
        image: 'https://drive.google.com/uc?export=view&id=1M9zGTEXKRuf4pl-OuFHty-oU1Hstrhgg',
        description: 'Regiones con muy poca precipitación anual; la vida desarrolla adaptaciones extremas.',
        flora: 'Cactus, suculentas, matorrales resistentes a la sequía.',
        fauna: 'Reptiles, mamíferos nocturnos, aves migratorias, zorros, camellos.',
        climate: 'Muy seco, con amplitud térmica alta entre día y noche.',
        contribution: 'Reservas de biodiversidad especializada y paisajes culturales.',
        composition: { flora: 40, fauna: 40, otros: 20 },
        threats: { sobrepastoreo: 30, extracción: 25, clima: 25, urbano: 10, contaminación: 10 },
        prevention: ['Manejo sostenible del ganado','Protección de acuíferos y oasis','Prohibir minería en zonas sensibles','Educación ambiental local'],
        curiosities: ['El desierto del Sahara puede superar los 50°C durante el día.','Algunas plantas almacenan agua durante años para sobrevivir sequías.']
      },
      {
        id: 'taiga',
        name: 'Taiga (Bosque boreal)',
        image: 'https://drive.google.com/uc?export=view&id=1LGhfVMDRvXPPf6xXf48XC5gTuGIQaZql',
        description: 'Bosques de coníferas del hemisferio norte con veranos cortos e inviernos largos.',
        flora: 'Pinos, abetos, musgos, líquenes.',
        fauna: 'Alces, lobos, osos, aves migratorias, linces.',
        climate: 'Frío continental con inviernos largos y nevados.',
        contribution: 'Almacén de carbono en suelos y biomasa; hábitat de especies migratorias.',
        composition: { flora: 60, fauna: 25, otros: 15 },
        threats: { tala: 45, minería: 20, incendios: 15, clima: 15, desarrollo: 5 },
        prevention: ['Manejo forestal sostenible','Zonas protegidas y control de incendios','Restauración de suelos','Regulación de minería'],
        curiosities: ['La taiga es el mayor ecosistema terrestre continuo del planeta.','Los incendios forestales ayudan a la regeneración de algunas especies de coníferas.']
      },
      {
        id: 'pradera',
        name: 'Pradera / Pastizal',
        image: 'https://drive.google.com/uc?export=view&id=1YgIVq-3V0dKCE6OD0ev_aA1kWgnhb1KJ',
        description: 'Ecosistemas dominados por pastos, con estaciones marcadas y suelos fértiles.',
        flora: 'Pastos perennes, hierbas, pocos arbustos y árboles dispersos.',
        fauna: 'Grandes herbívoros (bisontes, antílopes), aves en tierra, pequeños mamíferos.',
        climate: 'Varía de templado a tropical; estaciones secas y húmedas.',
        contribution: 'Suelos productivos y soporte para agricultura; biodiversidad de pastizales.',
        composition: { flora: 50, fauna: 35, otros: 15 },
        threats: { agricultura: 50, sobrepastoreo: 20, urbano: 15, invasoras: 10, clima: 5 },
        prevention: ['Rotación y prácticas agrícolas sostenibles','Restauración de pastizales','Corredores para fauna','Control de especies invasoras'],
        curiosities: ['Las praderas conservan suelos muy fértiles.','Los bisontes ayudan a mantener el equilibrio ecológico.']
      },
      {
        id: 'sabana',
        name: 'Sabana',
        image: 'https://drive.google.com/uc?export=view&id=1WtJtbUbM3kdf-aPrdEPs8Gg9j7EV17p4',
        description: 'Pastos altos con árboles dispersos; presente en África, Sudamérica y Australia.',
        flora: 'Acacias, baobabs, pastos resistentes al fuego.',
        fauna: 'Elefantes, leones, jirafas, cebras, antílopes.',
        climate: 'Tropical con estación lluviosa corta y estación seca larga.',
        contribution: 'Regula ciclos de nutrientes, alberga migraciones y fauna icónica.',
        composition: { flora: 45, fauna: 40, otros: 15 },
        threats: { agricultura: 40, incendios: 25, caza: 20, clima: 10, urbano: 5 },
        prevention: ['Control de caza furtiva','Manejo del fuego','Áreas protegidas','Educación ambiental'],
        curiosities: ['La sabana africana tiene la mayor migración terrestre del planeta.','Los baobabs pueden vivir miles de años.']
      },
      {
        id: 'oceano',
        name: 'Océano',
        image: 'https://drive.google.com/uc?export=view&id=1aI0NU_cKkBQRv4-R2NuGdwDVeQOQ8HLe',
        description: 'Ecosistema más grande del planeta, cubre más del 70% de la superficie terrestre.',
        flora: 'Fitoplancton, algas, pastos marinos.',
        fauna: 'Peces, mamíferos marinos, tiburones, invertebrados.',
        climate: 'Muy variable; regula el clima global.',
        contribution: 'Produce más del 50% del oxígeno y regula temperatura global.',
        composition: { flora: 35, fauna: 50, otros: 15 },
        threats: { contaminación: 40, sobrepesca: 35, clima: 15, plásticos: 10 },
        prevention: ['Reducir plásticos','Pesca sostenible','Protección de arrecifes','Restauración de manglares'],
        curiosities: ['El océano alberga la mayor biodiversidad del planeta.','El fitoplancton produce más oxígeno que todos los bosques juntos.']
      },
      {
        id: 'tundra',
        name: 'Tundra',
        image: 'https://drive.google.com/uc?export=view&id=1wgf8ioqQ3yq5rETN1Pe2zS915s91Tno5',
        description: 'Regiones frías con suelos congelados (permafrost) y vegetación baja.',
        flora: 'Musgos, líquenes, arbustos bajos.',
        fauna: 'Caribúes, zorros árticos, búhos nivales.',
        climate: 'Frío extremo con veranos cortos.',
        contribution: 'Regula el clima, almacena carbono, hábitat ártico.',
        composition: { flora: 50, fauna: 30, otros: 20 },
        threats: { clima: 60, desarrollo: 20, contaminación: 10, invasoras: 10 },
        prevention: ['Reducir emisiones globales','Proteger hábitats árticos','Monitoreo científico','Control de especies invasoras'],
        curiosities: ['El permafrost puede contener bacterias y virus antiguos.','Los zorros árticos cambian de color según la estación.']
      }
    ];

    const toc = document.getElementById('toc');
    const content = document.getElementById('content');

    BIOMES.forEach((b,i)=>{
      const a = document.createElement('a');
      a.href = `#${b.id}`;
      a.textContent = b.name;
      toc.appendChild(a);

      const sec = document.createElement('section');
      sec.className = 'biome';
      sec.id = b.id;
      sec.innerHTML = `
        <div class="media"><img src="${b.image}" alt="Imagen de ${b.name}"></div>
        <div class="meta">
          <h2>${b.name}</h2>
          <div class="tags">
            <span class="tag">Clima: ${b.climate}</span>
            <span class="tag">Aporte: ${b.contribution}</span>
          </div>
          <div class="section"><p class="small"><strong>¿Qué es?</strong> ${b.description}</p></div>
          <div class="grid-two section">
            <div class="card"><h4>Flora</h4><p class="small">${b.flora}</p></div>
            <div class="card"><h4>Fauna</h4><p class="small">${b.fauna}</p></div>
          </div>
          <div class="grid-two section">
            <div class="card"><h4>Aporte ecológico</h4><p class="small">${b.contribution}</p></div>
            <div class="card prevention"><h4>Prevención y conservación</h4><ul>${b.prevention.map(p=>`<li>${p}</li>`).join('')}</ul></div>
          </div>
          <div class="grid-two section">
            <div class="card"><h4>Composición del ecosistema</h4><canvas id="comp-${i}" width="400" height="300"></canvas></div>
            <div class="card"><h4>Amenazas principales</h4><canvas id="threat-${i}" width="400" height="300"></canvas></div>
          </div>
          <div class="section card"><h4>Curiosidades</h4><ul>${b.curiosities.map(c=>`<li>${c}</li>`).join('')}</ul></div>
        </div>
      `;
      content.appendChild(sec);
    });

    function makePie(ctxId, labels, values){
      const ctx = document.getElementById(ctxId).getContext('2d');
      new Chart(ctx,{type:'pie',data:{labels, datasets:[{data:values}]}, options:{responsive:true, plugins:{legend:{position:'bottom', labels:{boxWidth:12}}, tooltip:{callbacks:{label:ctx=>`${ctx.label}: ${ctx.parsed}%`}}}}});
    }

    BIOMES.forEach((b,i)=>{
      makePie(`comp-${i}`, ['Flora','Fauna','Otros'], [b.composition.flora,b.composition.fauna,b.composition.otros]);
      makePie(`threat-${i}`, Object.keys(b.threats), Object.values(b.threats));
    });

    document.querySelectorAll('nav a').forEach(a=>{
      a.addEventListener('click',(e)=>{
        e.preventDefault();
        document.querySelector(a.getAttribute('href')).scrollIntoView({behavior:'smooth', block:'start'});
      });
    });

    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => { if(entry.isIntersecting) entry.target.classList.add('visible'); });
    },{threshold:0.2});
    document.querySelectorAll('.biome').forEach(el => observer.observe(el));
  </script></body>
</html>
