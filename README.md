<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Faware — Criamos apps</title>
<meta name="description" content="Faware é uma organização que cria aplicativos simples, rápidos e bem feitos.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,600;12..96,800&family=DM+Sans:wght@400;500;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#F4F3FB;
    --ink:#211D3E;
    --ink-soft:#5A5578;
    --violet:#5B4DFF;
    --violet-deep:#3E32C7;
    --coral:#FF6B5E;
    --mint:#2FBF8F;
    --amber:#FFB13D;
    --card:#FFFFFF;
    --radius-app:30%;
  }
  *{margin:0;padding:0;box-sizing:border-box}
  html{scroll-behavior:smooth}
  body{
    background:var(--bg);
    color:var(--ink);
    font-family:'DM Sans',system-ui,sans-serif;
    font-size:17px;
    line-height:1.6;
    -webkit-font-smoothing:antialiased;
  }
  h1,h2,h3{font-family:'Bricolage Grotesque',sans-serif;line-height:1.1}
  a{color:inherit}
  .wrap{max-width:1060px;margin:0 auto;padding:0 24px}

  /* ---------- header ---------- */
  header{
    position:sticky;top:0;z-index:10;
    background:rgba(244,243,251,.85);
    backdrop-filter:blur(12px);
    border-bottom:1px solid rgba(33,29,62,.08);
  }
  .nav{display:flex;align-items:center;justify-content:space-between;height:64px}
  .logo{display:flex;align-items:center;gap:10px;font-family:'Bricolage Grotesque';font-weight:800;font-size:1.3rem;text-decoration:none}
  .logo-mark{
    width:32px;height:32px;border-radius:30%;
    background:linear-gradient(135deg,var(--violet),var(--violet-deep));
    display:grid;place-items:center;color:#fff;
    font-size:.95rem;font-weight:800;
  }
  nav ul{display:flex;gap:28px;list-style:none}
  nav a{text-decoration:none;font-weight:500;color:var(--ink-soft);transition:color .2s}
  nav a:hover,nav a:focus-visible{color:var(--violet)}
  a:focus-visible,button:focus-visible{outline:3px solid var(--violet);outline-offset:3px;border-radius:6px}

  /* ---------- hero ---------- */
  .hero{padding:90px 0 70px;text-align:center}
  .hero h1{
    font-size:clamp(2.6rem,7vw,4.6rem);
    font-weight:800;
    letter-spacing:-.02em;
    max-width:16ch;margin:0 auto;
  }
  .hero h1 .chip{
    display:inline-grid;place-items:center;
    width:.95em;height:.95em;border-radius:30%;
    vertical-align:-.12em;
    background:linear-gradient(135deg,var(--coral),var(--amber));
    color:#fff;font-size:.5em;
    animation:pop 4s ease-in-out infinite;
  }
  @keyframes pop{
    0%,100%{transform:rotate(-6deg) scale(1)}
    50%{transform:rotate(6deg) scale(1.08)}
  }
  .hero p{
    margin:22px auto 0;max-width:46ch;
    color:var(--ink-soft);font-size:1.15rem;
  }
  .hero .cta{
    display:inline-block;margin-top:36px;
    background:var(--violet);color:#fff;
    text-decoration:none;font-weight:700;
    padding:14px 32px;border-radius:16px;
    box-shadow:0 8px 24px rgba(91,77,255,.35);
    transition:transform .15s,box-shadow .15s;
  }
  .hero .cta:hover{transform:translateY(-2px);box-shadow:0 12px 28px rgba(91,77,255,.42)}
  .hero .cta:active{transform:translateY(0) scale(.98)}

  /* ---------- apps: "tela inicial" ---------- */
  .apps{padding:70px 0}
  .section-label{
    font-size:.85rem;font-weight:700;letter-spacing:.12em;
    text-transform:uppercase;color:var(--violet);
  }
  .apps h2{font-size:clamp(1.8rem,4vw,2.6rem);font-weight:800;margin:8px 0 40px}
  .app-grid{
    display:grid;
    grid-template-columns:repeat(auto-fill,minmax(240px,1fr));
    gap:20px;
  }
  .app{
    background:var(--card);
    border:1px solid rgba(33,29,62,.07);
    border-radius:24px;
    padding:26px;
    transition:transform .18s,box-shadow .18s;
  }
  .app:hover{transform:translateY(-4px);box-shadow:0 14px 34px rgba(33,29,62,.10)}
  .app-icon{
    width:64px;height:64px;border-radius:var(--radius-app);
    display:grid;place-items:center;
    font-size:1.7rem;color:#fff;margin-bottom:18px;
    box-shadow:inset 0 -6px 12px rgba(0,0,0,.12);
  }
  .app h3{font-size:1.25rem;font-weight:600;margin-bottom:6px}
  .app p{color:var(--ink-soft);font-size:.98rem}
  .badge{
    display:inline-block;margin-top:14px;
    font-size:.78rem;font-weight:700;
    padding:4px 12px;border-radius:99px;
    background:rgba(91,77,255,.1);color:var(--violet);
  }
  .badge.soon{background:rgba(33,29,62,.07);color:var(--ink-soft)}

  /* ---------- sobre ---------- */
  .sobre{padding:70px 0}
  .sobre-box{
    background:var(--ink);color:#fff;
    border-radius:32px;
    padding:clamp(36px,6vw,64px);
    display:grid;grid-template-columns:1fr 1fr;gap:40px;
  }
  .sobre-box h2{font-size:clamp(1.7rem,3.5vw,2.4rem);font-weight:800}
  .sobre-box p{color:rgba(255,255,255,.75)}
  .valores{list-style:none;display:grid;gap:18px}
  .valores li{display:flex;gap:14px;align-items:flex-start}
  .valores .dot{
    flex:none;width:34px;height:34px;border-radius:30%;
    display:grid;place-items:center;font-size:1rem;
  }
  .valores strong{display:block;color:#fff}
  .valores span{color:rgba(255,255,255,.7);font-size:.95rem}

  /* ---------- contato / footer ---------- */
  .contato{padding:80px 0;text-align:center}
  .contato h2{font-size:clamp(1.8rem,4vw,2.6rem);font-weight:800}
  .contato p{color:var(--ink-soft);margin:14px auto 30px;max-width:44ch}
  .contato a.btn{
    display:inline-block;background:var(--ink);color:#fff;
    text-decoration:none;font-weight:700;
    padding:14px 32px;border-radius:16px;
    transition:transform .15s;
  }
  .contato a.btn:hover{transform:translateY(-2px)}
  footer{
    border-top:1px solid rgba(33,29,62,.08);
    padding:28px 0;text-align:center;
    color:var(--ink-soft);font-size:.9rem;
  }

  @media (max-width:760px){
    nav ul{display:none}
    .sobre-box{grid-template-columns:1fr}
  }
  @media (prefers-reduced-motion:reduce){
    *,*::before,*::after{animation:none!important;transition:none!important}
    html{scroll-behavior:auto}
  }
</style>
</head>
<body>

<header>
  <div class="wrap nav">
    <a class="logo" href="#"><span class="logo-mark">F</span>Faware</a>
    <nav aria-label="Navegação principal">
      <ul>
        <li><a href="#apps">Apps</a></li>
        <li><a href="#sobre">Sobre</a></li>
        <li><a href="#contato">Contato</a></li>
      </ul>
    </nav>
  </div>
</header>

<main>
  <!-- HERO -->
  <section class="hero wrap">
    <h1>Criamos apps <span class="chip" aria-hidden="true">✦</span> que fazem parte do seu dia</h1>
    <p>A Faware cria aplicativos que simplificam a rotina de quem trabalha: cálculos rurais, consultas empresariais e documentos prontos em poucos cliques.</p>
    <a class="cta" href="#apps">Conheça nossos apps</a>
  </section>

  <!-- APPS -->
  <section class="apps wrap" id="apps">
    <span class="section-label">Nossos apps</span>
    <h2>Ferramentas que resolvem de verdade</h2>

    <!-- ✏️ EDITE AQUI: duplique um bloco .app para cada aplicativo da Faware.
         Troque o emoji, a cor de fundo, o nome e a descrição. -->
    <div class="app-grid">
      <article class="app">
        <div class="app-icon" style="background:linear-gradient(135deg,#2FBF8F,#1E8F6A)" aria-hidden="true">🌾</div>
        <h3>Cálculo de Funrural</h3>
        <p>Calcule a contribuição do Funrural de forma rápida e precisa, sem planilhas nem complicação.</p>
        <span class="badge">Disponível</span>
      </article>

      <article class="app">
        <div class="app-icon" style="background:linear-gradient(135deg,#5B4DFF,#3E32C7)" aria-hidden="true">🔍</div>
        <h3>Consulta de CNPJ</h3>
        <p>Consulte dados cadastrais de empresas em segundos: razão social, situação, endereço e mais.</p>
        <span class="badge">Disponível</span>
      </article>

      <article class="app">
        <div class="app-icon" style="background:linear-gradient(135deg,#FF6B5E,#FFB13D)" aria-hidden="true">📄</div>
        <h3>Contrato de Compra e Venda</h3>
        <p>Gere contratos de compra e venda prontos para imprimir e assinar, preenchendo apenas os dados das partes.</p>
        <span class="badge">Disponível</span>
      </article>
    </div>
  </section>

  <!-- SOBRE -->
  <section class="sobre wrap" id="sobre">
    <div class="sobre-box">
      <div>
        <span class="section-label" style="color:#B0A8FF">Sobre a Faware</span>
        <h2>Software com cuidado, do começo ao fim</h2>
        <p style="margin-top:14px">Somos uma equipe que gosta de resolver problemas reais com aplicativos bem construídos. Cada app da Faware nasce de uma necessidade concreta e é lapidado até ficar simples de usar.</p>
      </div>
      <ul class="valores">
        <li>
          <span class="dot" style="background:#5B4DFF">⚡</span>
          <div><strong>Rápidos</strong><span>Apps leves, que abrem na hora e não pesam no aparelho.</span></div>
        </li>
        <li>
          <span class="dot" style="background:#FF6B5E">🧭</span>
          <div><strong>Simples</strong><span>Interfaces claras, sem menus escondidos nem complicação.</span></div>
        </li>
        <li>
          <span class="dot" style="background:#2FBF8F">🔒</span>
          <div><strong>Confiáveis</strong><span>Respeitamos seus dados e sua privacidade, sempre.</span></div>
        </li>
      </ul>
    </div>
  </section>

  <!-- CONTATO -->
  <section class="contato wrap" id="contato">
    <span class="section-label">Contato</span>
    <h2>Vamos conversar?</h2>
    <p>Tem uma ideia de app, encontrou um problema ou quer saber mais sobre a Faware? Escreva pra gente.</p>
    <!-- ✏️ EDITE AQUI: troque pelo seu e-mail ou link do GitHub -->
    <a class="btn" href="mailto:contato@faware.com">contato@faware.com</a>
  </section>
</main>

<footer>
  <div class="wrap">© 2026 Faware — criamos apps.</div>
</footer>

</body>
</html>
