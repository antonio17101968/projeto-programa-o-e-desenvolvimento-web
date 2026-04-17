# projeto-programa-o-e-desenvolvimento-web


<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VitaCare — Clínica de Saúde Integrada</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display:ital@0;1&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;1,9..40,300&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --sage: #4a7c59;
      --sage-light: #6b9e7a;
      --sage-pale: #e8f2eb;
      --sage-mist: #f4f8f5;
      --cream: #faf8f3;
      --warm-white: #ffffff;
      --ink: #1a2420;
      --ink-mid: #3d4f48;
      --ink-soft: #6b7c74;
      --ink-faint: #a8b5af;
      --terracotta: #c2714f;
      --gold: #c9a227;
      --border: #dce8e0;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'DM Sans', sans-serif;
      background: var(--cream);
      color: var(--ink);
      line-height: 1.7;
      font-size: 16px;
    }

    /* ── NAV ── */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      background: rgba(250,248,243,.92);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
      padding: 0 clamp(1.5rem, 5vw, 4rem);
      display: flex; align-items: center; justify-content: space-between;
      height: 64px;
    }
    .nav-brand {
      font-family: 'DM Serif Display', serif;
      font-size: 1.4rem;
      color: var(--sage);
      text-decoration: none;
      display: flex; align-items: center; gap: .5rem;
    }
    .nav-brand span { color: var(--terracotta); }
    .nav-links { display: flex; gap: 2rem; list-style: none; }
    .nav-links a {
      text-decoration: none; color: var(--ink-mid);
      font-size: .9rem; font-weight: 400;
      transition: color .2s;
    }
    .nav-links a:hover { color: var(--sage); }
    .nav-cta {
      background: var(--sage); color: #fff;
      border: none; padding: .55rem 1.4rem;
      border-radius: 100px; font-family: 'DM Sans', sans-serif;
      font-size: .88rem; font-weight: 500; cursor: pointer;
      text-decoration: none; transition: background .2s, transform .15s;
    }
    .nav-cta:hover { background: var(--sage-light); transform: translateY(-1px); }

    /* ── HERO ── */
    .hero {
      min-height: 100vh;
      padding-top: 64px;
      display: grid; grid-template-columns: 1fr 1fr;
      align-items: center;
      padding-inline: clamp(1.5rem, 5vw, 4rem);
      gap: 4rem;
      background: var(--cream);
      position: relative; overflow: hidden;
    }
    .hero::before {
      content: '';
      position: absolute; right: -10%; top: 10%;
      width: 60vw; height: 80vh;
      background: radial-gradient(ellipse at center, var(--sage-pale) 0%, transparent 70%);
      pointer-events: none;
    }
    .hero-text { position: relative; z-index: 1; }
    .hero-eyebrow {
      display: inline-flex; align-items: center; gap: .5rem;
      background: var(--sage-pale); color: var(--sage);
      padding: .35rem .9rem; border-radius: 100px;
      font-size: .8rem; font-weight: 500; letter-spacing: .04em;
      text-transform: uppercase; margin-bottom: 1.5rem;
    }
    .hero-eyebrow::before { content: '✦'; font-size: .65rem; }
    h1 {
      font-family: 'DM Serif Display', serif;
      font-size: clamp(2.8rem, 5vw, 4rem);
      line-height: 1.15;
      color: var(--ink);
      margin-bottom: 1.5rem;
    }
    h1 em { color: var(--sage); font-style: italic; }
    .hero-desc {
      font-size: 1.05rem; color: var(--ink-soft);
      max-width: 480px; margin-bottom: 2.5rem;
      font-weight: 300;
    }
    .hero-actions { display: flex; gap: 1rem; align-items: center; flex-wrap: wrap; }
    .btn-primary {
      background: var(--sage); color: #fff;
      padding: .8rem 2rem; border-radius: 100px;
      text-decoration: none; font-weight: 500;
      transition: background .2s, transform .15s;
      display: inline-block;
    }
    .btn-primary:hover { background: var(--sage-light); transform: translateY(-2px); }
    .btn-outline {
      border: 1.5px solid var(--sage); color: var(--sage);
      padding: .8rem 2rem; border-radius: 100px;
      text-decoration: none; font-weight: 500;
      transition: all .2s; display: inline-block;
    }
    .btn-outline:hover { background: var(--sage); color: #fff; }

    .hero-image {
      position: relative; z-index: 1;
      display: flex; justify-content: center;
    }
    .hero-img-wrap {
      position: relative; width: 100%; max-width: 500px;
    }
    .hero-img-wrap img {
      width: 100%; border-radius: 2rem;
      object-fit: cover; height: 520px;
      display: block;
    }
    .hero-badge {
      position: absolute; bottom: 2rem; left: -2rem;
      background: #fff; border-radius: 1rem;
      padding: 1rem 1.4rem;
      box-shadow: 0 8px 32px rgba(74,124,89,.15);
      display: flex; align-items: center; gap: .75rem;
    }
    .hero-badge-icon { font-size: 1.8rem; }
    .hero-badge-text { font-size: .8rem; color: var(--ink-soft); }
    .hero-badge-text strong { display: block; color: var(--ink); font-size: 1rem; font-weight: 500; }

    /* ── STATS ── */
    .stats-bar {
      background: var(--sage); color: #fff;
      padding: 2rem clamp(1.5rem, 5vw, 4rem);
      display: grid; grid-template-columns: repeat(4, 1fr);
      gap: 2rem;
    }
    .stat { text-align: center; }
    .stat-number {
      font-family: 'DM Serif Display', serif;
      font-size: 2.4rem; display: block;
    }
    .stat-label { font-size: .85rem; opacity: .8; }

    /* ── SECTION BASE ── */
    section { padding: 5rem clamp(1.5rem, 5vw, 4rem); }

    h2 {
      font-family: 'DM Serif Display', serif;
      font-size: clamp(2rem, 3.5vw, 2.8rem);
      color: var(--ink);
      margin-bottom: .75rem;
    }
    h2 em { color: var(--sage); font-style: italic; }

    .section-label {
      display: inline-block;
      font-size: .78rem; font-weight: 500; letter-spacing: .08em;
      text-transform: uppercase; color: var(--terracotta);
      margin-bottom: .6rem;
    }
    .section-sub {
      color: var(--ink-soft); font-size: 1rem; font-weight: 300;
      max-width: 560px;
    }

    /* ── SERVICES ── */
    .services { background: var(--cream); }
    .services-header { text-align: center; margin-bottom: 3rem; }
    .services-header .section-sub { margin: 0 auto; }

    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.5rem;
    }
    .service-card {
      background: var(--warm-white);
      border: 1px solid var(--border);
      border-radius: 1.2rem;
      padding: 2rem 1.8rem;
      transition: transform .25s, box-shadow .25s;
      position: relative; overflow: hidden;
    }
    .service-card::after {
      content: '';
      position: absolute; bottom: 0; left: 0;
      width: 100%; height: 3px;
      background: var(--sage);
      transform: scaleX(0); transform-origin: left;
      transition: transform .3s;
    }
    .service-card:hover { transform: translateY(-4px); box-shadow: 0 12px 40px rgba(74,124,89,.12); }
    .service-card:hover::after { transform: scaleX(1); }

    .service-icon {
      width: 52px; height: 52px;
      background: var(--sage-pale);
      border-radius: .75rem;
      display: flex; align-items: center; justify-content: center;
      font-size: 1.5rem; margin-bottom: 1.25rem;
    }
    h3 {
      font-family: 'DM Serif Display', serif;
      font-size: 1.25rem; color: var(--ink);
      margin-bottom: .6rem;
    }
    .service-card p { font-size: .92rem; color: var(--ink-soft); line-height: 1.65; }

    /* ── ABOUT / IMAGE SECTION ── */
    .about {
      background: var(--sage-mist);
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 4rem; align-items: center;
    }
    .about-image img {
      width: 100%; border-radius: 1.5rem;
      height: 460px; object-fit: cover;
    }
    .about-text { }
    .about-list { list-style: none; margin: 1.8rem 0; }
    .about-list li {
      display: flex; gap: .75rem; align-items: flex-start;
      margin-bottom: .9rem; font-size: .95rem; color: var(--ink-mid);
    }
    .about-list li::before {
      content: '✓';
      color: var(--sage); font-weight: 700;
      margin-top: .1rem; flex-shrink: 0;
    }

    /* ── TEAM ── */
    .team { background: var(--cream); }
    .team-header { text-align: center; margin-bottom: 3rem; }
    .team-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 2rem;
    }
    .team-card {
      text-align: center;
      background: var(--warm-white);
      border: 1px solid var(--border);
      border-radius: 1.2rem;
      padding: 2rem 1.5rem;
      transition: transform .25s;
    }
    .team-card:hover { transform: translateY(-4px); }
    .team-photo-wrap {
      width: 100px; height: 100px;
      border-radius: 50%;
      margin: 0 auto 1.25rem;
      overflow: hidden;
      border: 3px solid var(--sage-pale);
    }
    .team-photo-wrap img {
      width: 100%; height: 100%;
      object-fit: cover;
    }
    .team-name {
      font-family: 'DM Serif Display', serif;
      font-size: 1.15rem; color: var(--ink);
      margin-bottom: .2rem;
    }
    .team-role {
      font-size: .82rem; color: var(--sage);
      font-weight: 500; text-transform: uppercase;
      letter-spacing: .06em; margin-bottom: .75rem;
    }
    .team-bio { font-size: .87rem; color: var(--ink-soft); line-height: 1.6; }
    .team-crm {
      display: inline-block; margin-top: .75rem;
      background: var(--sage-pale); color: var(--sage);
      font-size: .75rem; font-weight: 500;
      padding: .25rem .75rem; border-radius: 100px;
    }

    /* ── CONTACT / FORM ── */
    .contact { background: var(--sage-mist); }
    .contact-inner {
      display: grid; grid-template-columns: 1fr 1.4fr;
      gap: 4rem; align-items: start;
    }
    .contact-info h2 { margin-bottom: 1rem; }
    .contact-detail {
      display: flex; gap: .75rem; align-items: flex-start;
      margin-bottom: 1.2rem;
    }
    .contact-detail-icon {
      width: 38px; height: 38px; flex-shrink: 0;
      background: var(--sage-pale); border-radius: .6rem;
      display: flex; align-items: center; justify-content: center;
      font-size: 1rem;
    }
    .contact-detail-text { font-size: .9rem; color: var(--ink-mid); }
    .contact-detail-text strong { display: block; color: var(--ink); margin-bottom: .1rem; }

    .form-card {
      background: var(--warm-white);
      border: 1px solid var(--border);
      border-radius: 1.5rem;
      padding: 2.5rem;
    }
    .form-title {
      font-family: 'DM Serif Display', serif;
      font-size: 1.5rem; margin-bottom: 1.8rem; color: var(--ink);
    }
    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1.2rem; }
    .form-group { margin-bottom: 1.2rem; }
    label {
      display: block; font-size: .82rem; font-weight: 500;
      color: var(--ink-mid); margin-bottom: .4rem;
      text-transform: uppercase; letter-spacing: .05em;
    }
    input, select, textarea {
      width: 100%; border: 1.5px solid var(--border);
      border-radius: .65rem; padding: .75rem 1rem;
      font-family: 'DM Sans', sans-serif; font-size: .95rem;
      color: var(--ink); background: var(--cream);
      transition: border-color .2s, box-shadow .2s;
      outline: none;
    }
    input:focus, select:focus, textarea:focus {
      border-color: var(--sage);
      box-shadow: 0 0 0 3px rgba(74,124,89,.12);
    }
    textarea { resize: vertical; min-height: 100px; }
    .form-submit {
      width: 100%; background: var(--sage); color: #fff;
      border: none; padding: .9rem; border-radius: 100px;
      font-family: 'DM Sans', sans-serif; font-size: 1rem;
      font-weight: 500; cursor: pointer;
      transition: background .2s, transform .15s;
    }
    .form-submit:hover { background: var(--sage-light); transform: translateY(-1px); }

    /* ── FOOTER ── */
    footer {
      background: var(--ink); color: rgba(255,255,255,.65);
      padding: 3rem clamp(1.5rem, 5vw, 4rem);
      display: grid; grid-template-columns: 2fr 1fr 1fr;
      gap: 3rem;
    }
    .footer-brand {
      font-family: 'DM Serif Display', serif;
      font-size: 1.5rem; color: #fff;
      margin-bottom: .75rem;
    }
    .footer-brand span { color: var(--sage-light); }
    footer p { font-size: .88rem; line-height: 1.7; }
    .footer-col h4 {
      color: #fff; font-size: .82rem; letter-spacing: .08em;
      text-transform: uppercase; margin-bottom: 1rem;
    }
    .footer-col a {
      display: block; color: rgba(255,255,255,.55);
      text-decoration: none; font-size: .88rem;
      margin-bottom: .5rem; transition: color .2s;
    }
    .footer-col a:hover { color: var(--sage-light); }
    .footer-bottom {
      background: rgba(0,0,0,.2);
      text-align: center; padding: 1rem clamp(1.5rem, 5vw, 4rem);
      font-size: .8rem; color: rgba(255,255,255,.35);
    }

    /* ── SVG PLACEHOLDER IMAGES ── */
    .img-placeholder {
      width: 100%; background: var(--sage-pale);
      border-radius: inherit;
      display: flex; align-items: center; justify-content: center;
      flex-direction: column; gap: .5rem;
      color: var(--sage); font-size: .85rem;
    }
    .img-placeholder svg { opacity: .5; }

    /* ── RESPONSIVE ── */
    @media (max-width: 900px) {
      .hero { grid-template-columns: 1fr; text-align: center; }
      .hero-desc { max-width: 100%; }
      .hero-actions { justify-content: center; }
      .hero-image { display: none; }
      .about { grid-template-columns: 1fr; }
      .stats-bar { grid-template-columns: repeat(2, 1fr); }
      footer { grid-template-columns: 1fr 1fr; }
      .contact-inner { grid-template-columns: 1fr; }
      .form-row { grid-template-columns: 1fr; }
    }
    @media (max-width: 600px) {
      .stats-bar { grid-template-columns: 1fr 1fr; }
      footer { grid-template-columns: 1fr; }
      .nav-links { display: none; }
    }
  </style>
</head>
<body>

<!-- ───────────────── NAV ───────────────── -->
<nav>
  <a href="#" class="nav-brand">Vita<span>Care</span></a>
  <ul class="nav-links">
    <li><a href="#servicos">Serviços</a></li>
    <li><a href="#sobre">Sobre</a></li>
    <li><a href="#equipe">Equipe</a></li>
    <li><a href="#contato">Contato</a></li>
  </ul>
  <a href="#contato" class="nav-cta">Agendar consulta</a>
</nav>

<!-- ───────────────── HERO ───────────────── -->
<section class="hero">
  <div class="hero-text">
    <div class="hero-eyebrow">Cuidado integral de saúde</div>
    <h1>Sua saúde merece <em>cuidado</em> com excelência</h1>
    <p class="hero-desc">
      A VitaCare reúne medicina, nutrição, exames e bem-estar em um único lugar — com tecnologia moderna e uma equipe que cuida de você como pessoa, não como prontuário.
    </p>
    <div class="hero-actions">
      <a href="#contato" class="btn-primary">Agendar consulta</a>
      <a href="#servicos" class="btn-outline">Conhecer serviços</a>
    </div>
  </div>

  <div class="hero-image">
    <div class="hero-img-wrap">
      <!-- Imagem 1: Ilustração SVG de médico / ambiente clínico -->
      <svg width="500" height="520" viewBox="0 0 500 520" xmlns="http://www.w3.org/2000/svg" style="border-radius:2rem; background:#e8f2eb; display:block;">
        <!-- Background room -->
        <rect width="500" height="520" fill="#d4eadb" rx="32"/>
        <!-- Wall panel -->
        <rect x="0" y="0" width="500" height="320" fill="#c8e3d0" rx="0"/>
        <rect x="0" y="300" width="500" height="220" fill="#b5d6bc"/>
        <!-- Window -->
        <rect x="300" y="40" width="160" height="200" rx="12" fill="#a8cfe8" opacity=".6"/>
        <line x1="380" y1="40" x2="380" y2="240" stroke="#7ab5d8" stroke-width="2"/>
        <line x1="300" y1="140" x2="460" y2="140" stroke="#7ab5d8" stroke-width="2"/>
        <!-- Desk -->
        <rect x="20" y="310" width="460" height="16" rx="4" fill="#8ab89a"/>
        <rect x="40" y="326" width="12" height="80" rx="4" fill="#7aa88a"/>
        <rect x="448" y="326" width="12" height="80" rx="4" fill="#7aa88a"/>
        <!-- Monitor on desk -->
        <rect x="100" y="250" width="120" height="75" rx="6" fill="#2a3d35" opacity=".85"/>
        <rect x="108" y="258" width="104" height="58" rx="3" fill="#3de89a" opacity=".15"/>
        <rect x="108" y="258" width="104" height="58" rx="3" fill="none" stroke="#3de89a" stroke-width=".5" opacity=".4"/>
        <!-- ECG line on monitor -->
        <polyline points="112,285 122,285 128,268 134,298 140,272 146,285 200,285" stroke="#4bde8a" stroke-width="1.8" fill="none" opacity=".7"/>
        <rect x="148" y="322" width="24" height="20" rx="2" fill="#1a2420" opacity=".6"/>
        <!-- Doctor figure -->
        <circle cx="230" cy="155" r="38" fill="#f5d5b0"/><!-- head -->
        <rect x="192" y="188" width="76" height="130" rx="20" fill="#fff"/><!-- coat -->
        <!-- Coat details -->
        <rect x="214" y="196" width="8" height="40" rx="3" fill="#4a7c59" opacity=".3"/>
        <rect x="227" y="196" width="20" height="6" rx="2" fill="#4a7c59" opacity=".25"/>
        <!-- Stethoscope -->
        <path d="M218 200 Q200 230 205 250 Q210 265 225 265 Q240 265 245 250 Q250 230 232 200" stroke="#2a3d35" stroke-width="3" fill="none" opacity=".6"/>
        <circle cx="215" cy="270" r="8" fill="#2a3d35" opacity=".5"/>
        <!-- Clipboard in hand -->
        <rect x="262" y="230" width="45" height="58" rx="4" fill="#f5f0e8"/>
        <rect x="266" y="242" width="37" height="3" rx="1" fill="#b0bab5"/>
        <rect x="266" y="250" width="30" height="3" rx="1" fill="#b0bab5"/>
        <rect x="266" y="258" width="34" height="3" rx="1" fill="#b0bab5"/>
        <rect x="266" y="266" width="20" height="3" rx="1" fill="#4a7c59" opacity=".5"/>
        <!-- Hair -->
        <ellipse cx="230" cy="130" rx="38" ry="22" fill="#3d2b1a"/>
        <!-- Face features -->
        <ellipse cx="218" cy="158" rx="5" ry="6" fill="#e8c49a"/>
        <ellipse cx="242" cy="158" rx="5" ry="6" fill="#e8c49a"/>
        <circle cx="218" cy="158" r="2.5" fill="#2a1a0a"/>
        <circle cx="242" cy="158" r="2.5" fill="#2a1a0a"/>
        <path d="M220 170 Q230 177 240 170" stroke="#b07050" stroke-width="1.5" fill="none"/>
        <!-- Plants -->
        <rect x="420" y="255" width="20" height="60" rx="4" fill="#8ab89a"/>
        <ellipse cx="430" cy="240" rx="28" ry="22" fill="#5a9e6a"/>
        <ellipse cx="415" cy="255" rx="18" ry="14" fill="#4a8e5a"/>
        <ellipse cx="445" cy="253" rx="18" ry="14" fill="#4a8e5a"/>
        <!-- Cross symbol -->
        <rect x="55" y="50" width="36" height="36" rx="6" fill="#fff" opacity=".4"/>
        <rect x="70" y="55" width="6" height="26" rx="2" fill="#4a7c59"/>
        <rect x="61" y="64" width="24" height="6" rx="2" fill="#4a7c59"/>
        <!-- Caption -->
        <rect x="0" y="470" width="500" height="50" rx="0" fill="#1a2420" opacity=".4"/>
        <text x="250" y="500" text-anchor="middle" font-family="DM Sans, sans-serif" font-size="15" fill="#ffffff" opacity=".9">Atendimento humanizado e personalizado</text>
      </svg>

      <div class="hero-badge">
        <div class="hero-badge-icon">⭐</div>
        <div class="hero-badge-text">
          <strong>4.9 / 5.0</strong>
          +2.400 avaliações
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ───────────────── STATS ───────────────── -->
<div class="stats-bar">
  <div class="stat">
    <span class="stat-number">18+</span>
    <span class="stat-label">Anos de experiência</span>
  </div>
  <div class="stat">
    <span class="stat-number">12</span>
    <span class="stat-label">Especialidades</span>
  </div>
  <div class="stat">
    <span class="stat-number">24h</span>
    <span class="stat-label">Atendimento de urgência</span>
  </div>
  <div class="stat">
    <span class="stat-number">98%</span>
    <span class="stat-label">Satisfação dos pacientes</span>
  </div>
</div>

<!-- ───────────────── SERVIÇOS ───────────────── -->
<section class="services" id="servicos">
  <div class="services-header">
    <span class="section-label">O que oferecemos</span>
    <h2>Serviços para o seu <em>bem-estar completo</em></h2>
    <p class="section-sub">Desde a consulta até o acompanhamento, cuidamos de cada detalhe da sua saúde com tecnologia de ponta e atenção personalizada.</p>
  </div>

  <div class="services-grid">
    <div class="service-card">
      <div class="service-icon">👨‍⚕️</div>
      <h3>Atendimento Médico</h3>
      <p>Consultas com clínicos gerais e especialistas. Diagnóstico preciso, prescrições claras e acompanhamento contínuo do seu estado de saúde.</p>
    </div>

    <div class="service-card">
      <div class="service-icon">🧪</div>
      <h3>Exames Laboratoriais</h3>
      <p>Laboratório próprio com resultados rápidos. Hemograma, bioquímica, hormônios, urina e muito mais — com coleta confortável e laudo digital.</p>
    </div>

    <div class="service-card">
      <div class="service-icon">🩻</div>
      <h3>Exames de Imagem</h3>
      <p>Ultrassonografia, raio-X, eletrocardiograma e ecocardiograma. Equipamentos modernos e laudos emitidos por médicos especialistas.</p>
    </div>

    <div class="service-card">
      <div class="service-icon">🥗</div>
      <h3>Nutrição Clínica</h3>
      <p>Acompanhamento nutricional individualizado para emagrecimento, ganho de massa, doenças crônicas, gestação e saúde intestinal.</p>
    </div>

    <div class="service-card">
      <div class="service-icon">💊</div>
      <h3>Medicina Preventiva</h3>
      <p>Check-ups completos, vacinação, rastreamento de doenças e programas de saúde preventiva para você e sua família.</p>
    </div>

    <div class="service-card">
      <div class="service-icon">🧠</div>
      <h3>Saúde Mental</h3>
      <p>Psicologia clínica e psiquiatria integradas. Suporte emocional, tratamento de ansiedade, depressão e outros transtornos com humanidade.</p>
    </div>
  </div>
</section>

<!-- ───────────────── SOBRE ───────────────── -->
<section class="about" id="sobre">
  <div class="about-image">
    <!-- Imagem 2: Ilustração SVG do ambiente / laboratório -->
    <svg width="500" height="460" viewBox="0 0 500 460" xmlns="http://www.w3.org/2000/svg" style="border-radius:1.5rem; display:block;">
      <!-- Background -->
      <rect width="500" height="460" fill="#e0f0e6" rx="24"/>
      <rect width="500" height="280" fill="#d0e8d8" rx="0"/>
      <!-- Lab bench -->
      <rect x="0" y="270" width="500" height="18" rx="4" fill="#7aa88a"/>
      <rect x="0" y="288" width="500" height="172" fill="#b5d6bc"/>
      <!-- Shelf on wall -->
      <rect x="30" y="60" width="440" height="10" rx="3" fill="#8ab89a"/>
      <!-- Items on shelf -->
      <rect x="50" y="30" width="18" height="32" rx="6" fill="#e87c6a" opacity=".7"/>
      <rect x="75" y="22" width="18" height="40" rx="6" fill="#6ab0de" opacity=".7"/>
      <rect x="100" y="35" width="18" height="27" rx="6" fill="#f5c842" opacity=".7"/>
      <rect x="125" y="28" width="18" height="34" rx="6" fill="#a87ed4" opacity=".7"/>
      <rect x="150" y="38" width="14" height="24" rx="4" fill="#4ab888" opacity=".7"/>
      <!-- Microscope -->
      <rect x="240" y="188" width="30" height="88" rx="4" fill="#2a3d35" opacity=".7"/>
      <rect x="220" y="268" width="70" height="8" rx="4" fill="#1a2d25" opacity=".6"/>
      <ellipse cx="255" cy="185" rx="20" ry="12" fill="#1a2d25" opacity=".65"/>
      <rect x="247" y="140" width="16" height="50" rx="3" fill="#2a3d35" opacity=".6"/>
      <circle cx="255" cy="135" r="12" fill="#3d5545" opacity=".7"/>
      <circle cx="255" cy="135" r="6" fill="#a8cfe8" opacity=".5"/>
      <!-- Test tube rack -->
      <rect x="360" y="225" width="90" height="50" rx="4" fill="#4a7c59" opacity=".5"/>
      <rect x="372" y="200" width="12" height="52" rx="6" fill="#e87c6a" opacity=".8"/>
      <rect x="390" y="195" width="12" height="57" rx="6" fill="#f5c842" opacity=".8"/>
      <rect x="408" y="205" width="12" height="47" rx="6" fill="#6ab0de" opacity=".8"/>
      <rect x="426" y="198" width="12" height="54" rx="6" fill="#a87ed4" opacity=".8"/>
      <!-- Computer -->
      <rect x="80" y="210" width="130" height="68" rx="6" fill="#1a2d25" opacity=".8"/>
      <rect x="86" y="216" width="118" height="52" rx="3" fill="#2de8a0" opacity=".08"/>
      <rect x="86" y="216" width="118" height="52" rx="3" fill="none" stroke="#2de8a0" stroke-width=".5" opacity=".3"/>
      <!-- Chart on screen -->
      <rect x="92" y="222" width="12" height="28" rx="1" fill="#4bde8a" opacity=".6"/>
      <rect x="108" y="230" width="12" height="20" rx="1" fill="#4bde8a" opacity=".6"/>
      <rect x="124" y="225" width="12" height="25" rx="1" fill="#4bde8a" opacity=".6"/>
      <rect x="140" y="218" width="12" height="32" rx="1" fill="#4bde8a" opacity=".6"/>
      <rect x="156" y="228" width="12" height="22" rx="1" fill="#4bde8a" opacity=".6"/>
      <rect x="172" y="220" width="12" height="30" rx="1" fill="#4bde8a" opacity=".6"/>
      <rect x="104" y="278" width="42" height="8" rx="2" fill="#2a3d35" opacity=".5"/>
      <!-- Researcher figure -->
      <circle cx="370" cy="158" r="30" fill="#f5d5b0"/>
      <rect x="342" y="184" width="56" height="94" rx="16" fill="#4a7c59" opacity=".8"/>
      <ellipse cx="370" cy="140" rx="30" ry="18" fill="#6b4226"/>
      <!-- Face -->
      <circle cx="360" cy="160" r="3" fill="#2a1a0a"/>
      <circle cx="380" cy="160" r="3" fill="#2a1a0a"/>
      <path d="M363 170 Q370 175 377 170" stroke="#b07050" stroke-width="1.5" fill="none"/>
      <!-- Glasses -->
      <circle cx="360" cy="160" r="7" fill="none" stroke="#2a3d35" stroke-width="1.5" opacity=".5"/>
      <circle cx="380" cy="160" r="7" fill="none" stroke="#2a3d35" stroke-width="1.5" opacity=".5"/>
      <line x1="367" y1="160" x2="373" y2="160" stroke="#2a3d35" stroke-width="1.2" opacity=".5"/>
      <!-- Caption bar -->
      <rect x="0" y="415" width="500" height="45" rx="0" fill="#1a2420" opacity=".4"/>
      <text x="250" y="443" text-anchor="middle" font-family="DM Sans, sans-serif" font-size="14" fill="#ffffff" opacity=".9">Laboratório equipado com tecnologia de última geração</text>
    </svg>
  </div>

  <div class="about-text">
    <span class="section-label">Nossa história</span>
    <h2>Mais de 18 anos <em>transformando</em> vidas</h2>
    <p class="section-sub" style="margin-bottom:1rem;">
      A VitaCare nasceu da convicção de que saúde de qualidade deve ser acessível, humanizada e integrada. Com uma nova gestão comprometida com a inovação, estamos modernizando cada ponto de contato com nossos pacientes.
    </p>
    <ul class="about-list">
      <li>Prontuário eletrônico integrado — resultados na palma da mão</li>
      <li>Equipe multidisciplinar trabalhando de forma colaborativa</li>
      <li>Instalações modernas e climatizadas em área central</li>
      <li>Convênios com os principais planos de saúde do Brasil</li>
      <li>Atendimento presencial e via telemedicina disponível</li>
    </ul>
    <a href="#equipe" class="btn-primary">Conheça nossa equipe</a>
  </div>
</section>

<!-- ───────────────── EQUIPE ───────────────── -->
<section class="team" id="equipe">
  <div class="team-header">
    <span class="section-label">Quem cuida de você</span>
    <h2>Nossa <em>equipe</em> de especialistas</h2>
    <p class="section-sub" style="margin: 0 auto;">Profissionais altamente qualificados, apaixonados por saúde e comprometidos com o seu bem-estar.</p>
  </div>

  <div class="team-grid">
    <!-- Membro 1 -->
    <div class="team-card">
      <div class="team-photo-wrap">
        <svg width="100" height="100" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
          <rect width="100" height="100" fill="#d0e8d8"/>
          <circle cx="50" cy="38" r="22" fill="#f5d5b0"/>
          <ellipse cx="50" cy="30" rx="22" ry="13" fill="#3d2b1a"/>
          <circle cx="43" cy="40" r="3" fill="#2a1a0a"/>
          <circle cx="57" cy="40" r="3" fill="#2a1a0a"/>
          <path d="M45 50 Q50 55 55 50" stroke="#b07050" stroke-width="1.5" fill="none"/>
          <rect x="22" y="58" width="56" height="55" rx="14" fill="#fff"/>
          <rect x="34" y="65" width="6" height="22" rx="2" fill="#4a7c59" opacity=".4"/>
        </svg>
      </div>
      <p class="team-name">Dra. Ana Beatriz Ramos</p>
      <p class="team-role">Clínica Geral · Diretora Médica</p>
      <p class="team-bio">Formada pela USP com residência em Medicina Interna. 15 anos de experiência em diagnósticos complexos e saúde preventiva.</p>
      <span class="team-crm">CRM/SP 123.456</span>
    </div>

    <!-- Membro 2 -->
    <div class="team-card">
      <div class="team-photo-wrap">
        <svg width="100" height="100" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
          <rect width="100" height="100" fill="#dce8f8"/>
          <circle cx="50" cy="38" r="22" fill="#e8c49a"/>
          <ellipse cx="50" cy="29" rx="23" ry="14" fill="#1a1a1a"/>
          <circle cx="43" cy="40" r="3" fill="#2a1a0a"/>
          <circle cx="57" cy="40" r="3" fill="#2a1a0a"/>
          <path d="M45 50 Q50 55 55 50" stroke="#a06040" stroke-width="1.5" fill="none"/>
          <rect x="22" y="58" width="56" height="55" rx="14" fill="#1a3a6a" opacity=".8"/>
          <path d="M46 62 Q44 80 46 90" stroke="#fff" stroke-width="2" fill="none" opacity=".3"/>
        </svg>
      </div>
      <p class="team-name">Dr. Carlos Henrique Lima</p>
      <p class="team-role">Cardiologista</p>
      <p class="team-bio">Especialista em cardiologia intervencionista pelo InCor. Referência em ecocardiografia e prevenção cardiovascular.</p>
      <span class="team-crm">CRM/SP 234.567</span>
    </div>

    <!-- Membro 3 -->
    <div class="team-card">
      <div class="team-photo-wrap">
        <svg width="100" height="100" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
          <rect width="100" height="100" fill="#f0e8d8"/>
          <circle cx="50" cy="38" r="22" fill="#f0c8a0"/>
          <ellipse cx="50" cy="28" rx="23" ry="15" fill="#8b5e3c"/>
          <circle cx="43" cy="40" r="3" fill="#2a1a0a"/>
          <circle cx="57" cy="40" r="3" fill="#2a1a0a"/>
          <path d="M45 50 Q50 56 55 50" stroke="#a06040" stroke-width="1.5" fill="none"/>
          <rect x="22" y="58" width="56" height="55" rx="14" fill="#2a6a3a" opacity=".8"/>
          <circle cx="50" cy="58" r="5" fill="none" stroke="#fff" stroke-width="1.5" opacity=".4"/>
        </svg>
      </div>
      <p class="team-name">Dra. Fernanda Costa Souza</p>
      <p class="team-role">Nutricionista Clínica</p>
      <p class="team-bio">Mestre em Nutrição Clínica e Funcional pela UNIFESP. Especializada em nutrição esportiva, oncológica e metabólica.</p>
      <span class="team-crm">CRN 3·45678</span>
    </div>

    <!-- Membro 4 -->
    <div class="team-card">
      <div class="team-photo-wrap">
        <svg width="100" height="100" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
          <rect width="100" height="100" fill="#e8d8f0"/>
          <circle cx="50" cy="38" r="22" fill="#f5d5b0"/>
          <ellipse cx="50" cy="29" rx="23" ry="14" fill="#2a1a0a"/>
          <circle cx="43" cy="40" r="3" fill="#2a1a0a"/>
          <circle cx="57" cy="40" r="3" fill="#2a1a0a"/>
          <path d="M45 50 Q50 55 55 50" stroke="#b07050" stroke-width="1.5" fill="none"/>
          <rect x="22" y="58" width="56" height="55" rx="14" fill="#5a3a8a" opacity=".8"/>
          <!-- glasses -->
          <circle cx="43" cy="40" r="6" fill="none" stroke="#c8a87a" stroke-width="1.2" opacity=".6"/>
          <circle cx="57" cy="40" r="6" fill="none" stroke="#c8a87a" stroke-width="1.2" opacity=".6"/>
          <line x1="49" y1="40" x2="51" y2="40" stroke="#c8a87a" stroke-width="1" opacity=".6"/>
        </svg>
      </div>
      <p class="team-name">Dr. Rafael Moreira Neto</p>
      <p class="team-role">Psiquiatra · Saúde Mental</p>
      <p class="team-bio">Especialista em transtornos de humor e ansiedade. Coordena o programa de saúde mental integrada da clínica.</p>
      <span class="team-crm">CRM/SP 345.678</span>
    </div>
  </div>
</section>

<!-- ───────────────── CONTATO / FORMULÁRIO ───────────────── -->
<section class="contact" id="contato">
  <div class="contact-inner">
    <div class="contact-info">
      <span class="section-label">Fale conosco</span>
      <h2>Agende sua <em>consulta</em> hoje mesmo</h2>
      <p class="section-sub" style="margin-bottom:2rem;">
        Nossa equipe está pronta para atendê-lo presencialmente ou via telemedicina. Preencha o formulário e entraremos em contato em até 2 horas.
      </p>

      <div class="contact-detail">
        <div class="contact-detail-icon">📍</div>
        <div class="contact-detail-text">
          <strong>Endereço</strong>
          Av. Paulista, 1000 — Sala 502<br>Bela Vista, São Paulo — SP
        </div>
      </div>

      <div class="contact-detail">
        <div class="contact-detail-icon">📞</div>
        <div class="contact-detail-text">
          <strong>Telefone / WhatsApp</strong>
          (11) 3000-4000 · (11) 99000-4000
        </div>
      </div>

      <div class="contact-detail">
        <div class="contact-detail-icon">🕐</div>
        <div class="contact-detail-text">
          <strong>Horário de atendimento</strong>
          Seg–Sex: 7h–20h · Sáb: 8h–14h<br>Urgências: 24h
        </div>
      </div>

      <div class="contact-detail">
        <div class="contact-detail-icon">✉️</div>
        <div class="contact-detail-text">
          <strong>E-mail</strong>
          contato@vitacare.com.br
        </div>
      </div>
    </div>

    <!-- FORMULÁRIO ESTÁTICO -->
    <div class="form-card">
      <p class="form-title">Solicitar agendamento</p>

      <form>
        <div class="form-row">
          <div class="form-group">
            <label for="nome">Nome completo</label>
            <input type="text" id="nome" name="nome" placeholder="Seu nome completo" />
          </div>
          <div class="form-group">
            <label for="email">E-mail</label>
            <input type="email" id="email" name="email" placeholder="seu@email.com" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="cidade">Cidade</label>
            <input type="text" id="cidade" name="cidade" placeholder="Sua cidade" />
          </div>
          <div class="form-group">
            <label for="estado">Estado</label>
            <select id="estado" name="estado">
              <option value="">Selecione...</option>
              <option>SP</option><option>RJ</option><option>MG</option>
              <option>BA</option><option>PR</option><option>RS</option>
              <option>PE</option><option>CE</option><option>GO</option>
              <option>DF</option><option>SC</option><option>ES</option>
              <option>AM</option><option>PA</option><option>MT</option>
              <option>MS</option><option>RN</option><option>AL</option>
              <option>PB</option><option>SE</option><option>PI</option>
              <option>MA</option><option>TO</option><option>RO</option>
              <option>AC</option><option>RR</option><option>AP</option>
            </select>
          </div>
        </div>

        <div class="form-group">
          <label for="especialidade">Especialidade desejada</label>
          <select id="especialidade" name="especialidade">
            <option value="">Selecione uma especialidade...</option>
            <option>Clínica Geral</option>
            <option>Cardiologia</option>
            <option>Nutrição Clínica</option>
            <option>Psiquiatria</option>
            <option>Psicologia</option>
            <option>Medicina Preventiva</option>
            <option>Exames Laboratoriais</option>
            <option>Exames de Imagem</option>
          </select>
        </div>

        <div class="form-group">
          <label for="mensagem">Mensagem (opcional)</label>
          <textarea id="mensagem" name="mensagem" placeholder="Descreva brevemente sua necessidade ou dúvida..."></textarea>
        </div>

        <button type="submit" class="form-submit">Solicitar agendamento →</button>
      </form>
    </div>
  </div>
</section>

<!-- ───────────────── FOOTER ───────────────── -->
<footer>
  <div>
    <div class="footer-brand">Vita<span>Care</span></div>
    <p>Cuidado integral de saúde com tecnologia, humanidade e excelência. Sua saúde é nossa missão.</p>
    <p style="margin-top:.75rem; font-size:.8rem; opacity:.4;">© 2025 VitaCare Clínica de Saúde. Todos os direitos reservados.</p>
  </div>

  <div class="footer-col">
    <h4>Serviços</h4>
    <a href="#servicos">Atendimento Médico</a>
    <a href="#servicos">Exames Laboratoriais</a>
    <a href="#servicos">Exames de Imagem</a>
    <a href="#servicos">Nutrição Clínica</a>
    <a href="#servicos">Saúde Mental</a>
    <a href="#servicos">Medicina Preventiva</a>
  </div>

  <div class="footer-col">
    <h4>Clínica</h4>
    <a href="#sobre">Sobre nós</a>
    <a href="#equipe">Nossa equipe</a>
    <a href="#contato">Contato</a>
    <a href="#contato">Agendamento</a>
    <a href="#">Convênios aceitos</a>
    <a href="#">Telemedicina</a>
  </div>
</footer>
<div class="footer-bottom">
  VitaCare Clínica de Saúde · CNPJ 00.000.000/0001-00 · CRM Responsável Técnico: Dra. Ana Beatriz Ramos — CRM/SP 123.456
</div>

</body>
</html>
