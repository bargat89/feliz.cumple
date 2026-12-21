<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Álbum para Natalia 💖</title>
<style>
  :root{
    --rosa:#ff7eb3;
    --violeta:#a07bff;
    --azul:#6ec8ff;
    --texto:#3b2a45;
  }
  *{margin:0;padding:0;box-sizing:border-box;}

  body{
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:24px 16px;
    font-family:'Segoe UI', system-ui, -apple-system, sans-serif;
    color:var(--texto);
    background:linear-gradient(135deg,#ffe3f0 0%,#f0e2ff 45%,#e0f0ff 100%);
    background-attachment:fixed;
  }

  .album{ width:100%; max-width:920px; }

  /* ---------- TÍTULO ---------- */
  .titulo{ text-align:center; margin-bottom:18px; }
  .titulo h1{
    font-size:clamp(1.6rem,4vw,2.6rem);
    background:linear-gradient(90deg,var(--rosa),var(--violeta),var(--azul));
    -webkit-background-clip:text;
    background-clip:text;
    color:transparent;
    letter-spacing:.5px;
  }
  .titulo p{
    font-size:.95rem;
    color:#8a7595;
    margin-top:6px;
  }

  /* ---------- LIBRO ---------- */
  .libro{
    background:rgba(255,255,255,.85);
    backdrop-filter:blur(10px);
    border:1px solid rgba(255,255,255,.9);
    border-radius:26px;
    padding:22px;
    box-shadow:0 22px 50px rgba(160,123,255,.28);
    position:relative;
    overflow:hidden;
  }

  /* ---------- PÁGINAS ---------- */
  .pagina{ display:none; gap:14px; }

  /* Páginas de 4 fotos (2x2) */
  .pagina.activa{
    display:grid;
    grid-template-columns:1fr 1fr;
    animation:entrar .5s ease both;
  }

  /* Última página: foto grande + texto + foto 14 */
  .pagina.final.activa{
    display:flex;
    align-items:stretch;
    gap:20px;
    animation:entrar .5s ease both;
  }

  @keyframes entrar{
    from{ opacity:0; transform:translateY(14px) scale(.98); }
    to  { opacity:1; transform:translateY(0) scale(1); }
  }

  /* ---------- FOTOS ---------- */
  .foto{
    position:relative;
    border-radius:16px;
    overflow:hidden;
    background:#f3e9ff;
    aspect-ratio:1/1;
    box-shadow:0 8px 20px rgba(160,123,255,.18);
    transition:transform .3s ease, box-shadow .3s ease;
  }
  .foto img{
    width:100%; height:100%;
    object-fit:cover;
    display:block;
    transition:transform .5s ease;
  }
  .foto:hover{
    transform:translateY(-4px);
    box-shadow:0 14px 28px rgba(255,126,179,.35);
  }
  .foto:hover img{ transform:scale(1.08); }

  .foto::after{
    content:"";
    position:absolute; inset:0;
    background:linear-gradient(to top, rgba(255,126,179,.30), transparent 55%);
    opacity:0;
    transition:opacity .3s ease;
  }
  .foto:hover::after{ opacity:1; }

  /* Foto grande de la última página */
  .foto.grande{
    flex:1 1 50%;
    aspect-ratio:3/4;
    border-radius:20px;
    box-shadow:0 14px 32px rgba(160,123,255,.30);
  }

  /* Columna derecha de la última página */
  .lado-final{
    flex:1 1 50%;
    display:flex;
    flex-direction:column;
    gap:14px;
  }

  /* Foto 14 */
  .foto.mini{
    width:100%;
    max-width:220px;
    aspect-ratio:1/1;
    border-radius:14px;
    box-shadow:0 8px 18px rgba(160,123,255,.22);
  }

  /* ---------- TEXTO FINAL ---------- */
  .texto-final{ padding:2px 4px; flex:1; }
  .texto-final h2{
    font-size:clamp(1.2rem,2.4vw,1.6rem);
    background:linear-gradient(90deg,var(--rosa),var(--violeta));
    -webkit-background-clip:text;
    background-clip:text;
    color:transparent;
    margin-bottom:10px;
  }
  .texto-final p{
    font-size:.93rem;
    line-height:1.7;
    color:#5d4a68;
    margin-bottom:9px;
  }
  .texto-final .firma{
    margin-top:12px;
    font-weight:700;
    color:var(--violeta);
    font-size:1rem;
  }

  /* ---------- CONTROLES ---------- */
  .controles{
    display:flex; align-items:center; justify-content:center;
    gap:16px; margin-top:20px;
  }
  .btn{
    width:46px; height:46px;
    border:none; border-radius:50%;
    background:linear-gradient(135deg,var(--rosa),var(--violeta));
    color:#fff; font-size:1.3rem; line-height:1; cursor:pointer;
    display:grid; place-items:center;
    box-shadow:0 8px 18px rgba(160,123,255,.35);
    transition:transform .2s ease, opacity .2s ease;
  }
  .btn:hover:not(:disabled){ transform:scale(1.08); }
  .btn:disabled{ opacity:.35; cursor:not-allowed; box-shadow:none; }

  .indicador{
    font-size:.9rem; color:#8a7595; font-weight:600;
    min-width:120px; text-align:center;
  }

  .puntos{
    display:flex; justify-content:center; gap:8px; margin-top:14px;
  }
  .punto{
    width:10px; height:10px; border-radius:50%;
    background:#e2d3f5; border:none; padding:0; cursor:pointer;
    transition:all .25s ease;
  }
  .punto.activo{
    width:28px; border-radius:6px;
    background:linear-gradient(90deg,var(--rosa),var(--violeta));
  }

  /* ---------- RESPONSIVE ---------- */
  @media (max-width:700px){
    .libro{ padding:16px; border-radius:20px; }
    .pagina.activa{ gap:10px; }
    .pagina.final.activa{ flex-direction:column; }
    .foto.grande{ width:100%; aspect-ratio:4/5; }
    .foto.mini{ max-width:100%; }
    .texto-final{ text-align:center; }
  }
</style>
</head>
<body>

<div class="album">

  <!-- TÍTULO -->
  <div class="titulo">
    <h1>Para Natalia 💖</h1>
    <p>14 recuerdos inolvidables entre amigos</p>
  </div>

  <!-- LIBRO -->
  <div class="libro">

    <!-- ===== PÁGINA 1: FOTOS 1 a 4 ===== -->
    <section class="pagina activa">
      <div class="foto"><img src="1.jpg" alt="Foto 1"></div>
      <div class="foto"><img src="2.jpg" alt="Foto 2"></div>
      <div class="foto"><img src="3.jpg" alt="Foto 3"></div>
      <div class="foto"><img src="4.jpg" alt="Foto 4"></div>
    </section>

    <!-- ===== PÁGINA 2: FOTOS 5 a 8 ===== -->
    <section class="pagina">
      <div class="foto"><img src="5.jpg" alt="Foto 5"></div>
      <div class="foto"><img src="6.jpg" alt="Foto 6"></div>
      <div class="foto"><img src="7.jpg" alt="Foto 7"></div>
      <div class="foto"><img src="8.jpg" alt="Foto 8"></div>
    </section>

    <!-- ===== PÁGINA 3: FOTOS 9 a 12 ===== -->
    <section class="pagina">
      <div class="foto"><img src="9.jpg" alt="Foto 9"></div>
      <div class="foto"><img src="10.jpg" alt="Foto 10"></div>
      <div class="foto"><img src="11.jpg" alt="Foto 11"></div>
      <div class="foto"><img src="12.jpg" alt="Foto 12"></div>
    </section>

    <!-- ===== PÁGINA 4: FOTO GRANDE (13) + TEXTO + FOTO 14 ===== -->
    <section class="pagina final">

      <div class="foto grande">
        <img src="13.jpg" alt="Foto 13">
      </div>

      <div class="lado-final">

        <div class="texto-final">
          <h2>¡Felicidades, Natalia!</h2>
          <p>
            Hoy quería tomarme un momento para decirte lo mucho que significas
            para mí. Gracias por tu amistad, por las risas que no se acaban,
            por escucharme cuando lo necesito y por estar siempre ahí.
          </p>
          <p>
            Eres una persona increíble, con un corazón enorme y una luz que
            contagia a todos los que te rodean. Ojalá este pequeño álbum te
            recuerde lo especial que eres para quienes tenemos la suerte de
            conocerte.
          </p>
          <p class="firma">Con cariño, tu amigo/a 💕</p>
        </div>

        <div class="foto mini">
          <img src="14.jpg" alt="Foto 14">
        </div>

      </div>

    </section>

  </div>

  <!-- CONTROLES -->
  <div class="controles">
    <button class="btn" id="prev" aria-label="Página anterior">‹</button>
    <span class="indicador" id="indicador">Página 1 de 4</span>
    <button class="btn" id="next" aria-label="Página siguiente">›</button>
  </div>

  <!-- PUNTOS -->
  <div class="puntos" id="puntos"></div>

</div>

<script>
  const paginas   = Array.from(document.querySelectorAll('.pagina'));
  const prevBtn   = document.getElementById('prev');
  const nextBtn   = document.getElementById('next');
  const indicador = document.getElementById('indicador');
  const puntosBox = document.getElementById('puntos');
  let actual = 0;

  // Crear los puntos de navegación
  paginas.forEach((_, i) => {
    const b = document.createElement('button');
    b.className = 'punto';
    b.setAttribute('aria-label', 'Ir a la página ' + (i + 1));
    b.addEventListener('click', () => irA(i));
    puntosBox.appendChild(b);
  });
  const puntos = Array.from(document.querySelectorAll('.punto'));

  function irA(i){
    actual = Math.min(Math.max(i, 0), paginas.length - 1);

    paginas.forEach((p, idx) => p.classList.toggle('activa', idx === actual));
    puntos.forEach((p, idx) => p.classList.toggle('activo', idx === actual));

    indicador.textContent = 'Página ' + (actual + 1) + ' de ' + paginas.length;
    prevBtn.disabled = actual === 0;
    nextBtn.disabled = actual === paginas.length - 1;
  }

  prevBtn.addEventListener('click', () => irA(actual - 1));
  nextBtn.addEventListener('click', () => irA(actual + 1));

  // Navegar con el teclado
  document.addEventListener('keydown', (e) => {
    if (e.key === 'ArrowRight') irA(actual + 1);
    if (e.key === 'ArrowLeft')  irA(actual - 1);
  });

  irA(0);
</script>

</body>
</html>
