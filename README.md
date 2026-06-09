<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Dinamika Sosial – IPAS SMA/SMK</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0d0f14;
    --bg2: #13161e;
    --bg3: #1a1e2a;
    --card: #1e2330;
    --card2: #252b3b;
    --accent: #4f8ef7;
    --accent2: #a78bfa;
    --accent3: #34d399;
    --accent4: #f59e0b;
    --danger: #f87171;
    --text: #e8eaf0;
    --text2: #9aa3b8;
    --border: rgba(79,142,247,0.15);
    --glow: rgba(79,142,247,0.25);
    --font-display: 'Syne', sans-serif;
    --font-body: 'Inter', sans-serif;
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--font-body);
    overflow-x: hidden;
  }

  /* ─── SCROLLBAR ─── */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--accent); border-radius: 3px; }

  /* ─── NOISE OVERLAY ─── */
  body::before {
    content: '';
    position: fixed; inset: 0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.65' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.03'/%3E%3C/svg%3E");
    pointer-events: none; z-index: 0; opacity: .4;
  }

  /* ─── NAV ─── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    background: rgba(13,15,20,0.85);
    backdrop-filter: blur(16px);
    border-bottom: 1px solid var(--border);
    padding: 0 2rem;
    display: flex; align-items: center; justify-content: space-between;
    height: 60px;
  }
  .nav-logo {
    font-family: var(--font-display);
    font-weight: 800; font-size: 1.1rem;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
  }
  .nav-links { display: flex; gap: 1.5rem; list-style: none; }
  .nav-links a {
    color: var(--text2); text-decoration: none;
    font-size: .85rem; font-weight: 500;
    transition: color .2s;
  }
  .nav-links a:hover { color: var(--accent); }

  /* ─── HERO ─── */
  #hero {
    min-height: 100vh;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    text-align: center;
    position: relative; padding: 5rem 1.5rem 3rem;
    background: radial-gradient(ellipse 80% 60% at 50% 0%, rgba(79,142,247,.12) 0%, transparent 70%);
  }
  .hero-tag {
    display: inline-block;
    background: rgba(79,142,247,.15);
    border: 1px solid rgba(79,142,247,.35);
    color: var(--accent);
    font-size: .75rem; font-weight: 600; letter-spacing: .1em;
    padding: .35rem .9rem; border-radius: 99px; margin-bottom: 1.5rem;
    text-transform: uppercase;
    animation: fadeDown .6s ease both;
  }
  .hero-title {
    font-family: var(--font-display);
    font-size: clamp(2.8rem, 7vw, 5.5rem);
    font-weight: 800; line-height: 1.05;
    background: linear-gradient(135deg, #fff 30%, var(--accent2) 70%);
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    animation: fadeDown .6s .1s ease both;
  }
  .hero-sub {
    margin-top: 1.2rem; color: var(--text2);
    font-size: clamp(.95rem, 2vw, 1.15rem);
    max-width: 560px; line-height: 1.7;
    animation: fadeDown .6s .2s ease both;
  }
  .hero-meta {
    margin-top: 2rem;
    display: flex; flex-wrap: wrap; gap: .75rem; justify-content: center;
    animation: fadeDown .6s .3s ease both;
  }
  .hero-meta span {
    background: var(--card); border: 1px solid var(--border);
    padding: .45rem 1.1rem; border-radius: 99px;
    font-size: .82rem; color: var(--text2);
  }
  .hero-cta {
    margin-top: 2.5rem;
    display: flex; gap: 1rem; flex-wrap: wrap; justify-content: center;
    animation: fadeDown .6s .4s ease both;
  }
  .btn {
    padding: .7rem 1.8rem; border-radius: 8px; font-size: .9rem; font-weight: 600;
    cursor: pointer; border: none; transition: all .2s; text-decoration: none; display: inline-block;
  }
  .btn-primary { background: var(--accent); color: #fff; box-shadow: 0 0 20px var(--glow); }
  .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 0 30px var(--glow); }
  .btn-outline { background: transparent; color: var(--text); border: 1px solid var(--border); }
  .btn-outline:hover { border-color: var(--accent); color: var(--accent); }

  .hero-scroll {
    margin-top: 3rem;
    color: var(--text2); font-size: .78rem; letter-spacing: .1em;
    display: flex; flex-direction: column; align-items: center; gap: .5rem;
    animation: fadeDown .6s .5s ease both;
  }
  .scroll-line {
    width: 1px; height: 40px;
    background: linear-gradient(to bottom, var(--accent), transparent);
    animation: scrollPulse 1.5s ease infinite;
  }

  /* ─── SECTION BASE ─── */
  section { padding: 5rem 1.5rem; position: relative; }
  .section-inner { max-width: 1100px; margin: 0 auto; }
  .section-label {
    font-size: .72rem; font-weight: 700; letter-spacing: .15em;
    text-transform: uppercase; color: var(--accent); margin-bottom: .6rem;
  }
  .section-title {
    font-family: var(--font-display);
    font-size: clamp(1.6rem, 3.5vw, 2.4rem);
    font-weight: 800; color: var(--text);
    line-height: 1.2;
  }
  .section-desc {
    margin-top: .8rem; color: var(--text2);
    font-size: .97rem; line-height: 1.75; max-width: 660px;
  }
  .divider { width: 48px; height: 3px; background: var(--accent); border-radius: 2px; margin: 1rem 0; }

  /* ─── GRID CARDS ─── */
  .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px,1fr)); gap: 1.5rem; margin-top: 2.5rem; }
  .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px,1fr)); gap: 1.25rem; margin-top: 2.5rem; }
  .card {
    background: var(--card); border: 1px solid var(--border);
    border-radius: 16px; padding: 1.75rem;
    transition: all .25s; position: relative; overflow: hidden;
  }
  .card::before {
    content: ''; position: absolute; inset: 0;
    background: linear-gradient(135deg, rgba(79,142,247,.05) 0%, transparent 60%);
    opacity: 0; transition: opacity .25s;
  }
  .card:hover { transform: translateY(-4px); border-color: rgba(79,142,247,.4); box-shadow: 0 12px 40px rgba(0,0,0,.4); }
  .card:hover::before { opacity: 1; }
  .card-icon { font-size: 2rem; margin-bottom: 1rem; }
  .card-title {
    font-family: var(--font-display);
    font-weight: 700; font-size: 1.05rem;
    color: var(--text); margin-bottom: .6rem;
  }
  .card-text { color: var(--text2); font-size: .9rem; line-height: 1.65; }

  /* ─── DEFINITION ─── */
  #pengertian { background: var(--bg2); }
  .def-box {
    background: var(--card); border: 1px solid var(--border);
    border-left: 4px solid var(--accent);
    border-radius: 12px; padding: 2rem;
    margin-top: 2rem;
  }
  .def-box p { font-size: 1.05rem; line-height: 1.8; color: var(--text2); }
  .def-box strong { color: var(--accent); }

  /* ─── CIRI-CIRI ─── */
  .ciri-list { list-style: none; margin-top: 2rem; display: flex; flex-direction: column; gap: .75rem; }
  .ciri-list li {
    display: flex; align-items: flex-start; gap: 1rem;
    background: var(--card); border: 1px solid var(--border);
    border-radius: 10px; padding: 1rem 1.25rem;
    transition: border-color .2s;
  }
  .ciri-list li:hover { border-color: var(--accent); }
  .ciri-num {
    min-width: 28px; height: 28px;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    border-radius: 50%; display: flex; align-items: center; justify-content: center;
    font-size: .75rem; font-weight: 700; color: #fff;
  }

  /* ─── FAKTOR TABLE ─── */
  .table-wrap { overflow-x: auto; margin-top: 2rem; border-radius: 12px; border: 1px solid var(--border); }
  table { width: 100%; border-collapse: collapse; }
  thead tr { background: var(--card2); }
  th {
    padding: 1rem 1.25rem; text-align: left;
    font-family: var(--font-display); font-size: .85rem; font-weight: 700;
    color: var(--accent); letter-spacing: .05em;
  }
  td {
    padding: .85rem 1.25rem; font-size: .88rem; color: var(--text2);
    border-top: 1px solid var(--border); line-height: 1.5;
  }
  tr:hover td { background: rgba(79,142,247,.04); }

  /* ─── FAKTOR CARDS ─── */
  .faktor-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; margin-top: 2rem; }
  @media(max-width:640px){ .faktor-grid { grid-template-columns: 1fr; } }
  .faktor-card {
    background: var(--card); border: 1px solid var(--border);
    border-radius: 14px; padding: 1.5rem; overflow: hidden; position: relative;
  }
  .faktor-card.internal { border-top: 3px solid var(--accent); }
  .faktor-card.external { border-top: 3px solid var(--accent2); }
  .faktor-card h3 {
    font-family: var(--font-display); font-size: 1rem; font-weight: 700;
    margin-bottom: 1rem;
  }
  .faktor-card.internal h3 { color: var(--accent); }
  .faktor-card.external h3 { color: var(--accent2); }
  .faktor-item {
    display: flex; align-items: center; gap: .7rem;
    background: var(--bg3); border-radius: 8px;
    padding: .6rem .9rem; margin-bottom: .5rem;
    font-size: .87rem; color: var(--text2);
  }
  .faktor-dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; }
  .dot-blue { background: var(--accent); }
  .dot-purple { background: var(--accent2); }

  /* ─── DAMPAK ─── */
  .dampak-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5rem; margin-top: 2rem; }
  @media(max-width:640px){ .dampak-grid { grid-template-columns: 1fr; } }
  .dampak-card { border-radius: 14px; padding: 1.5rem; border: 1px solid; }
  .dampak-positif { background: rgba(52,211,153,.07); border-color: rgba(52,211,153,.25); }
  .dampak-negatif { background: rgba(248,113,113,.07); border-color: rgba(248,113,113,.25); }
  .dampak-card h3 { font-family: var(--font-display); font-size: 1rem; font-weight: 700; margin-bottom: 1rem; }
  .dampak-positif h3 { color: var(--accent3); }
  .dampak-negatif h3 { color: var(--danger); }
  .dampak-item { display: flex; align-items: flex-start; gap: .7rem; margin-bottom: .65rem; font-size: .88rem; color: var(--text2); line-height: 1.5; }
  .dampak-icon { font-size: 1rem; flex-shrink: 0; }

  /* ─── VIDEO SLIDES ─── */
  #video { background: var(--bg2); }
  .video-slider { margin-top: 2.5rem; position: relative; }
  .video-tabs { display: flex; gap: .75rem; flex-wrap: wrap; margin-bottom: 1.5rem; }
  .video-tab {
    padding: .55rem 1.25rem; border-radius: 99px; border: 1px solid var(--border);
    background: transparent; color: var(--text2); font-size: .85rem; font-weight: 600;
    cursor: pointer; transition: all .2s; font-family: var(--font-body);
  }
  .video-tab.active { background: var(--accent); border-color: var(--accent); color: #fff; box-shadow: 0 0 16px var(--glow); }
  .video-panel { display: none; }
  .video-panel.active { display: block; }
  .video-frame-wrap {
    border-radius: 16px; overflow: hidden;
    border: 1px solid var(--border);
    box-shadow: 0 20px 60px rgba(0,0,0,.5);
    aspect-ratio: 16/9; width: 100%;
    background: #000;
  }
  .video-frame-wrap iframe { width: 100%; height: 100%; border: 0; }
  .video-caption { margin-top: 1rem; color: var(--text2); font-size: .88rem; line-height: 1.6; }

  /* ─── CONTOH PERUBAHAN ─── */
  .perubahan-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px,1fr)); gap: 1.25rem; margin-top: 2rem; }
  .perubahan-card {
    background: var(--card); border: 1px solid var(--border);
    border-radius: 14px; padding: 1.5rem; text-align: center;
    transition: all .25s;
  }
  .perubahan-card:hover { transform: translateY(-4px); border-color: var(--accent3); }
  .perubahan-card .icon { font-size: 2.5rem; margin-bottom: .75rem; }
  .perubahan-card h4 { font-family: var(--font-display); font-weight: 700; font-size: .95rem; color: var(--text); margin-bottom: .4rem; }
  .perubahan-card p { font-size: .82rem; color: var(--text2); line-height: 1.55; }

  /* ─── CARA MENGHADAPI ─── */
  .cara-list { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px,1fr)); gap: 1.25rem; margin-top: 2rem; }
  .cara-item {
    display: flex; gap: 1rem; align-items: flex-start;
    background: var(--card); border: 1px solid var(--border);
    border-radius: 12px; padding: 1.25rem;
    transition: all .2s;
  }
  .cara-item:hover { border-color: var(--accent4); }
  .cara-num {
    min-width: 36px; height: 36px;
    background: linear-gradient(135deg, var(--accent4), #f97316);
    border-radius: 8px; display: flex; align-items: center; justify-content: center;
    font-weight: 800; font-size: .9rem; color: #fff; flex-shrink: 0;
  }
  .cara-text { font-size: .88rem; color: var(--text2); line-height: 1.6; }

  /* ─── QUIZ ─── */
  #quiz { background: var(--bg); }
  .quiz-wrap {
    max-width: 720px; margin: 2.5rem auto 0;
    background: var(--card); border: 1px solid var(--border);
    border-radius: 20px; padding: 2.5rem;
    box-shadow: 0 20px 60px rgba(0,0,0,.4);
  }
  .quiz-progress { margin-bottom: 1.5rem; }
  .quiz-progress-bar-bg {
    background: var(--bg3); border-radius: 99px; height: 6px; overflow: hidden;
  }
  .quiz-progress-bar {
    height: 100%; border-radius: 99px;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    transition: width .4s ease;
  }
  .quiz-progress-label {
    display: flex; justify-content: space-between;
    font-size: .78rem; color: var(--text2); margin-bottom: .5rem;
  }
  .quiz-score-badge {
    display: inline-flex; align-items: center; gap: .35rem;
    background: rgba(79,142,247,.15); border: 1px solid rgba(79,142,247,.3);
    color: var(--accent); padding: .3rem .75rem; border-radius: 99px;
    font-size: .8rem; font-weight: 600;
  }
  .quiz-q-num { font-size: .78rem; color: var(--text2); margin-bottom: .75rem; font-weight: 600; }
  .quiz-question {
    font-family: var(--font-display); font-size: 1.15rem; font-weight: 700;
    color: var(--text); line-height: 1.5; margin-bottom: 1.75rem;
  }
  .quiz-options { display: flex; flex-direction: column; gap: .75rem; }
  .quiz-opt {
    background: var(--bg3); border: 2px solid var(--border);
    border-radius: 10px; padding: .9rem 1.25rem;
    font-size: .92rem; color: var(--text);
    cursor: pointer; text-align: left;
    transition: all .2s; font-family: var(--font-body);
    display: flex; gap: .75rem; align-items: center;
  }
  .quiz-opt:hover { border-color: var(--accent); background: rgba(79,142,247,.08); }
  .quiz-opt.correct { border-color: var(--accent3); background: rgba(52,211,153,.12); color: var(--accent3); }
  .quiz-opt.wrong { border-color: var(--danger); background: rgba(248,113,113,.12); color: var(--danger); }
  .quiz-opt:disabled, .quiz-opt[disabled] { cursor: not-allowed; }
  .quiz-opt-letter {
    min-width: 26px; height: 26px; border-radius: 50%;
    background: var(--border); display: flex; align-items: center; justify-content: center;
    font-size: .75rem; font-weight: 700; flex-shrink: 0;
  }
  .quiz-feedback {
    margin-top: 1.25rem; padding: 1rem 1.25rem; border-radius: 10px;
    font-size: .9rem; line-height: 1.55; display: none;
  }
  .quiz-feedback.correct { background: rgba(52,211,153,.12); border: 1px solid rgba(52,211,153,.3); color: var(--accent3); }
  .quiz-feedback.wrong { background: rgba(248,113,113,.12); border: 1px solid rgba(248,113,113,.3); color: var(--danger); }
  .quiz-next {
    margin-top: 1.5rem; width: 100%;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    color: #fff; border: none; border-radius: 10px;
    padding: .9rem; font-size: .95rem; font-weight: 700;
    cursor: pointer; display: none; font-family: var(--font-body);
    transition: opacity .2s; box-shadow: 0 4px 20px var(--glow);
  }
  .quiz-next:hover { opacity: .9; }
  .quiz-result { text-align: center; display: none; }
  .quiz-result .score-big {
    font-family: var(--font-display); font-size: 4rem; font-weight: 800;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    line-height: 1; margin: 1rem 0;
  }
  .quiz-result p { color: var(--text2); font-size: .95rem; margin-bottom: 1.5rem; }
  .quiz-result .result-emoji { font-size: 3rem; margin-bottom: .5rem; }
  .quiz-restart {
    background: var(--accent); color: #fff; border: none; border-radius: 10px;
    padding: .8rem 2rem; font-size: .95rem; font-weight: 700;
    cursor: pointer; font-family: var(--font-body); transition: opacity .2s;
  }
  .quiz-restart:hover { opacity: .85; }
  .life-bar { display: flex; gap: .35rem; margin-bottom: 1.25rem; }
  .life { font-size: 1.2rem; }

  /* ─── KESIMPULAN ─── */
  #kesimpulan { background: var(--bg2); }
  .kesimpulan-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px,1fr)); gap: 1.25rem; margin-top: 2rem; }
  .kes-card {
    background: var(--card); border: 1px solid var(--border);
    border-radius: 14px; padding: 1.5rem; border-bottom: 3px solid var(--accent);
    transition: all .25s;
  }
  .kes-card:hover { transform: translateY(-3px); }
  .kes-card h4 { font-family: var(--font-display); font-weight: 700; font-size: .95rem; color: var(--accent); margin-bottom: .6rem; }
  .kes-card p { font-size: .87rem; color: var(--text2); line-height: 1.6; }

  /* ─── FOOTER ─── */
  footer {
    background: var(--bg);
    border-top: 1px solid var(--border);
    text-align: center; padding: 3rem 1.5rem;
  }
  footer .footer-title {
    font-family: var(--font-display); font-size: 1.8rem; font-weight: 800;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    -webkit-background-clip: text; -webkit-text-fill-color: transparent;
    margin-bottom: .5rem;
  }
  footer p { color: var(--text2); font-size: .88rem; margin-top: .5rem; }

  /* ─── ANIMATIONS ─── */
  @keyframes fadeDown {
    from { opacity: 0; transform: translateY(-16px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes scrollPulse {
    0%,100% { opacity: .4; transform: scaleY(1); }
    50% { opacity: 1; transform: scaleY(1.2); }
  }
  .reveal {
    opacity: 0; transform: translateY(24px);
    transition: opacity .5s ease, transform .5s ease;
  }
  .reveal.visible { opacity: 1; transform: none; }

  /* ─── IMAGE GRID ─── */
  .img-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px,1fr)); gap: 1rem; margin-top: 2rem; }
  .img-card {
    border-radius: 12px; overflow: hidden;
    border: 1px solid var(--border); position: relative;
    aspect-ratio: 4/3; background: var(--card2);
    display: flex; align-items: center; justify-content: center;
    font-size: 3.5rem;
    transition: transform .25s;
  }
  .img-card:hover { transform: scale(1.03); }
  .img-label {
    position: absolute; bottom: 0; left: 0; right: 0;
    background: linear-gradient(to top, rgba(0,0,0,.8), transparent);
    color: #fff; font-size: .78rem; font-weight: 600; padding: .6rem .8rem;
    font-family: var(--font-display);
  }

  /* ─── RESPONSIVE NAV ─── */
  @media(max-width:640px){
    .nav-links { display: none; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="nav-logo">⚡ Dinamika Sosial</div>
  <ul class="nav-links">
    <li><a href="#pengertian">Pengertian</a></li>
    <li><a href="#faktor">Faktor</a></li>
    <li><a href="#dampak">Dampak</a></li>
    <li><a href="#video">Video</a></li>
    <li><a href="#quiz">Quiz</a></li>
  </ul>
</nav>

<!-- HERO -->
<section id="hero">
  <span class="hero-tag">📚 Materi IPAS SMA / SMK</span>
  <h1 class="hero-title">Dinamika<br>Sosial</h1>
  <p class="hero-sub">Memahami bagaimana masyarakat terus berubah dan berkembang — dari akar penyebabnya hingga dampak yang kita rasakan sehari-hari.</p>
  <div class="hero-meta">
    <span>📖 12 Topik Materi</span>
    <span>🎬 3 Video Animasi</span>
    <span>🎮 10 Soal Quiz</span>
  </div>
  <div class="hero-cta">
    <a href="#pengertian" class="btn btn-primary">Mulai Belajar</a>
    <a href="#quiz" class="btn btn-outline">Langsung ke Quiz</a>
  </div>
  <div class="hero-scroll">
    <span style="letter-spacing:.1em;font-size:.7rem">SCROLL KE BAWAH</span>
    <div class="scroll-line"></div>
  </div>
</section>

<!-- PENGERTIAN -->
<section id="pengertian">
  <div class="section-inner reveal">
    <div class="section-label">Slide 2</div>
    <h2 class="section-title">Pengertian Dinamika Sosial</h2>
    <div class="divider"></div>
    <div class="def-box">
      <p><strong>Dinamika Sosial</strong> adalah proses perubahan yang terjadi dalam struktur dan fungsi masyarakat secara terus-menerus. Perubahan ini mencakup pola pikir, nilai-nilai, norma, serta cara hidup masyarakat yang selalu berkembang dari waktu ke waktu.</p>
      <br>
      <p>Secara sederhana, dinamika sosial menjelaskan bahwa <strong>masyarakat tidak pernah diam</strong> — selalu ada gerakan, pergeseran, dan penyesuaian yang terjadi sebagai respons terhadap berbagai faktor, baik dari dalam maupun luar komunitas itu sendiri.</p>
    </div>
    <div class="img-grid" style="margin-top:2rem">
      <div class="img-card">🏙️<div class="img-label">Perkembangan Kota</div></div>
      <div class="img-card">🤝<div class="img-label">Interaksi Sosial</div></div>
      <div class="img-card">🌐<div class="img-label">Globalisasi</div></div>
      <div class="img-card">📱<div class="img-label">Teknologi Digital</div></div>
    </div>
  </div>
</section>

<!-- CIRI-CIRI -->
<section id="ciri" style="background: var(--bg)">
  <div class="section-inner reveal">
    <div class="section-label">Slide 3 & 4</div>
    <h2 class="section-title">Ciri-Ciri & Karakteristik</h2>
    <div class="divider"></div>
    <p class="section-desc">Dinamika sosial memiliki ciri dan karakteristik khas yang membedakannya dari kondisi sosial yang statis. Berikut penjelasannya:</p>
    <ul class="ciri-list">
      <li><span class="ciri-num">1</span><div><strong style="color:var(--text)">Terjadi Perubahan dalam Masyarakat</strong><br><span style="color:var(--text2);font-size:.88rem">Setiap saat, entah disadari atau tidak, ada elemen masyarakat yang berubah — mulai dari cara berpakaian, cara bicara, hingga sistem nilai.</span></div></li>
      <li><span class="ciri-num">2</span><div><strong style="color:var(--text)">Bersifat Terus-Menerus (Berkelanjutan)</strong><br><span style="color:var(--text2);font-size:.88rem">Perubahan tidak berhenti pada satu titik. Setelah satu perubahan terjadi, perubahan lain akan segera menyusul secara berkesinambungan.</span></div></li>
      <li><span class="ciri-num">3</span><div><strong style="color:var(--text)">Adanya Interaksi Sosial</strong><br><span style="color:var(--text2);font-size:.88rem">Dinamika sosial didorong oleh interaksi antar individu, kelompok, dan komunitas. Tanpa interaksi, perubahan sosial sulit terjadi.</span></div></li>
      <li><span class="ciri-num">4</span><div><strong style="color:var(--text)">Dipengaruhi Berbagai Faktor</strong><br><span style="color:var(--text2);font-size:.88rem">Ada faktor internal seperti pertumbuhan penduduk dan konflik, serta faktor eksternal seperti globalisasi dan pengaruh budaya asing.</span></div></li>
      <li><span class="ciri-num">5</span><div><strong style="color:var(--text)">Menimbulkan Dampak Sosial</strong><br><span style="color:var(--text2);font-size:.88rem">Setiap perubahan pasti membawa dampak, baik positif maupun negatif, bagi kehidupan bermasyarakat.</span></div></li>
    </ul>
    <div style="margin-top:2.5rem">
      <h3 style="font-family:var(--font-display);font-size:1.15rem;font-weight:700;color:var(--text);margin-bottom:1.25rem">Karakteristik Tambahan:</h3>
      <div class="grid-2">
        <div class="card">
          <div class="card-icon">🔄</div>
          <div class="card-title">Masyarakat Selalu Berkembang</div>
          <div class="card-text">Tidak ada masyarakat yang benar-benar stagnan. Perkembangan selalu terjadi seiring waktu berjalan.</div>
        </div>
        <div class="card">
          <div class="card-icon">🧬</div>
          <div class="card-title">Perubahan Pola Hidup</div>
          <div class="card-text">Cara makan, cara belajar, cara bekerja — semua berubah mengikuti perkembangan zaman dan teknologi.</div>
        </div>
        <div class="card">
          <div class="card-icon">⚙️</div>
          <div class="card-title">Faktor Internal & Eksternal</div>
          <div class="card-text">Perubahan bisa dipicu dari dalam (inovasi lokal, konflik) maupun dari luar (globalisasi, budaya asing).</div>
        </div>
        <div class="card">
          <div class="card-icon">⏳</div>
          <div class="card-title">Berkaitan dengan Perkembangan Zaman</div>
          <div class="card-text">Setiap era membawa tantangan dan peluang unik yang mendorong masyarakat beradaptasi dengan cara baru.</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FAKTOR -->
<section id="faktor" style="background:var(--bg2)">
  <div class="section-inner reveal">
    <div class="section-label">Slide 5 & 6</div>
    <h2 class="section-title">Faktor Penyebab Dinamika Sosial</h2>
    <div class="divider"></div>
    <p class="section-desc">Dinamika sosial tidak terjadi begitu saja. Ada dua kelompok faktor besar yang mendorong perubahan dalam masyarakat.</p>
    <div class="faktor-grid">
      <div class="faktor-card internal">
        <h3>🏠 Faktor Internal</h3>
        <p style="font-size:.83rem;color:var(--text2);margin-bottom:1rem">Berasal dari dalam masyarakat itu sendiri</p>
        <div class="faktor-item"><span class="faktor-dot dot-blue"></span>👶 Pertumbuhan Penduduk — jumlah penduduk yang terus meningkat membutuhkan penyesuaian sistem dan infrastruktur</div>
        <div class="faktor-item"><span class="faktor-dot dot-blue"></span>⚔️ Konflik Sosial — ketegangan antar kelompok mendorong negosiasi dan perubahan norma sosial</div>
        <div class="faktor-item"><span class="faktor-dot dot-blue"></span>💡 Penemuan Baru — inovasi dan penemuan lokal mengubah cara kerja dan hidup masyarakat</div>
      </div>
      <div class="faktor-card external">
        <h3>🌍 Faktor Eksternal</h3>
        <p style="font-size:.83rem;color:var(--text2);margin-bottom:1rem">Berasal dari luar masyarakat / pengaruh global</p>
        <div class="faktor-item"><span class="faktor-dot dot-purple"></span>🌐 Globalisasi — interkoneksi dunia yang mempercepat pertukaran informasi, budaya, dan ekonomi</div>
        <div class="faktor-item"><span class="faktor-dot dot-purple"></span>🎌 Budaya Asing — masuknya tradisi, gaya hidup, dan nilai dari luar negeri</div>
        <div class="faktor-item"><span class="faktor-dot dot-purple"></span>📱 Teknologi Modern — perkembangan digital yang merevolusi cara manusia berkomunikasi dan bekerja</div>
      </div>
    </div>

    <!-- TABEL PERBEDAAN -->
    <h3 style="font-family:var(--font-display);font-weight:700;font-size:1.1rem;color:var(--text);margin-top:3rem;margin-bottom:.5rem">Tabel Perbedaan Faktor Internal vs Eksternal</h3>
    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th>Aspek</th>
            <th>🏠 Faktor Internal</th>
            <th>🌍 Faktor Eksternal</th>
          </tr>
        </thead>
        <tbody>
          <tr><td><strong style="color:var(--text)">Asal Perubahan</strong></td><td>Dari dalam masyarakat itu sendiri</td><td>Dari luar / pengaruh asing</td></tr>
          <tr><td><strong style="color:var(--text)">Penyebab Utama</strong></td><td>Pertumbuhan penduduk, konflik, penemuan baru</td><td>Globalisasi, budaya asing, teknologi impor</td></tr>
          <tr><td><strong style="color:var(--text)">Contoh Konkret</strong></td><td>Revolusi industri lokal, perubahan politik</td><td>Masuknya media sosial, tren K-Pop, e-commerce</td></tr>
          <tr><td><strong style="color:var(--text)">Kecepatan Perubahan</strong></td><td>Cenderung bertahap dan lambat</td><td>Bisa sangat cepat dan masif</td></tr>
          <tr><td><strong style="color:var(--text)">Kontrol Masyarakat</strong></td><td>Lebih mudah dikontrol dari dalam</td><td>Lebih sulit dicegah karena datang dari luar</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</section>

<!-- CONTOH PERUBAHAN -->
<section id="perubahan" style="background:var(--bg)">
  <div class="section-inner reveal">
    <div class="section-label">Slide 7</div>
    <h2 class="section-title">Perubahan yang Terlihat</h2>
    <div class="divider"></div>
    <p class="section-desc">Dinamika sosial tidak hanya teori — kita bisa melihat buktinya langsung di kehidupan sehari-hari. Berikut contoh nyata perubahan yang terjadi:</p>
    <div class="perubahan-grid">
      <div class="perubahan-card">
        <div class="icon">💬</div>
        <h4>Komunikasi Digital</h4>
        <p>Dari surat dan telepon kabel, kini manusia berkomunikasi lewat WhatsApp, Instagram, dan Zoom dalam hitungan detik tanpa batas jarak.</p>
      </div>
      <div class="perubahan-card">
        <div class="icon">🛒</div>
        <h4>Belanja Online</h4>
        <p>Pasar tradisional bertransformasi ke platform digital. Konsumen kini bisa membeli apa saja dari rumah melalui Tokopedia, Shopee, dll.</p>
      </div>
      <div class="perubahan-card">
        <div class="icon">🎓</div>
        <h4>Pembelajaran Online</h4>
        <p>Kelas tatap muka diperkaya dengan e-learning, video YouTube, dan platform seperti Ruangguru atau Google Classroom.</p>
      </div>
      <div class="perubahan-card">
        <div class="icon">🚗</div>
        <h4>Transportasi Modern</h4>
        <p>Ojek tradisional berevolusi menjadi Gojek/Grab. Mobil konvensional mulai digantikan oleh kendaraan listrik ramah lingkungan.</p>
      </div>
    </div>
  </div>
</section>

<!-- DAMPAK -->
<section id="dampak" style="background:var(--bg2)">
  <div class="section-inner reveal">
    <div class="section-label">Slide 8 & 9</div>
    <h2 class="section-title">Dampak Dinamika Sosial</h2>
    <div class="divider"></div>
    <p class="section-desc">Setiap perubahan membawa dua sisi — ada yang menguntungkan, ada pula yang perlu diwaspadai. Penting bagi kita untuk mengenali keduanya.</p>
    <div class="dampak-grid">
      <div class="dampak-card dampak-positif">
        <h3>✅ Dampak Positif</h3>
        <div class="dampak-item"><span class="dampak-icon">⚡</span><div><strong style="color:var(--text)">Mempermudah Aktivitas</strong><br>Teknologi membuat banyak pekerjaan bisa diselesaikan lebih cepat dan efisien.</div></div>
        <div class="dampak-item"><span class="dampak-icon">📚</span><div><strong style="color:var(--text)">Menambah Pengetahuan</strong><br>Akses informasi yang luas memudahkan masyarakat untuk terus belajar hal baru.</div></div>
        <div class="dampak-item"><span class="dampak-icon">🔬</span><div><strong style="color:var(--text)">Teknologi Berkembang</strong><br>Inovasi terus bermunculan, menciptakan solusi bagi berbagai masalah kehidupan.</div></div>
        <div class="dampak-item"><span class="dampak-icon">📡</span><div><strong style="color:var(--text)">Komunikasi Lebih Cepat</strong><br>Informasi tersebar instan, mempererat hubungan antar manusia di seluruh dunia.</div></div>
      </div>
      <div class="dampak-card dampak-negatif">
        <h3>⚠️ Dampak Negatif</h3>
        <div class="dampak-item"><span class="dampak-icon">🎭</span><div><strong style="color:var(--text)">Lunturnya Budaya Lokal</strong><br>Masuknya budaya asing yang masif bisa mengikis identitas dan tradisi asli daerah.</div></div>
        <div class="dampak-item"><span class="dampak-icon">📵</span><div><strong style="color:var(--text)">Kecanduan Gadget</strong><br>Ketergantungan berlebihan pada perangkat digital mengganggu produktivitas dan kesehatan.</div></div>
        <div class="dampak-item"><span class="dampak-icon">👥</span><div><strong style="color:var(--text)">Kurangnya Interaksi Langsung</strong><br>Komunikasi digital mengurangi pertemuan tatap muka yang membangun ikatan sosial sejati.</div></div>
        <div class="dampak-item"><span class="dampak-icon">📊</span><div><strong style="color:var(--text)">Kesenjangan Sosial</strong><br>Tidak semua orang punya akses yang sama terhadap teknologi, menciptakan ketimpangan baru.</div></div>
      </div>
    </div>
  </div>
</section>

<!-- CARA MENGHADAPI -->
<section id="cara" style="background:var(--bg)">
  <div class="section-inner reveal">
    <div class="section-label">Slide 10</div>
    <h2 class="section-title">Cara Menghadapi Dinamika Sosial</h2>
    <div class="divider"></div>
    <p class="section-desc">Menghadapi perubahan bukan berarti menolaknya, tapi menyikapinya dengan bijak agar dampak positif dapat dimaksimalkan.</p>
    <div class="cara-list">
      <div class="cara-item"><div class="cara-num">1</div><div class="cara-text"><strong style="color:var(--text)">Gunakan Teknologi dengan Bijak</strong><br>Manfaatkan kemajuan digital untuk hal-hal produktif dan edukatif. Batasi penggunaan gadget yang tidak perlu.</div></div>
      <div class="cara-item"><div class="cara-num">2</div><div class="cara-text"><strong style="color:var(--text)">Jaga Budaya Daerah</strong><br>Bangga menggunakan produk lokal, mempelajari seni tradisional, dan melestarikan bahasa daerah.</div></div>
      <div class="cara-item"><div class="cara-num">3</div><div class="cara-text"><strong style="color:var(--text)">Sesuaikan Diri dengan Perubahan Positif</strong><br>Terbuka terhadap hal baru yang membawa kebaikan. Adaptasi adalah kunci bertahan di era perubahan.</div></div>
      <div class="cara-item"><div class="cara-num">4</div><div class="cara-text"><strong style="color:var(--text)">Jaga Norma Masyarakat</strong><br>Pegang teguh nilai-nilai moral dan norma sosial yang menjadi fondasi kehidupan bermasyarakat yang harmonis.</div></div>
    </div>
  </div>
</section>

<!-- VIDEO -->
<section id="video">
  <div class="section-inner reveal">
    <div class="section-label">Video Interaktif Animasi</div>
    <h2 class="section-title">Tonton Video Penjelasan</h2>
    <div class="divider"></div>
    <p class="section-desc">Perkuat pemahaman kamu tentang Dinamika Sosial lewat video animasi edukatif berikut ini.</p>
    <div class="video-slider">
      <div class="video-tabs">
        <button class="video-tab active" onclick="switchVideo(0, this)">📺 Video 1 – Pengantar</button>
        <button class="video-tab" onclick="switchVideo(1, this)">📺 Video 2 – Faktor Perubahan</button>
        <button class="video-tab" onclick="switchVideo(2, this)">📺 Video 3 – Dampak Sosial</button>
      </div>
      <div class="video-panel active" id="vp0">
        <div class="video-frame-wrap">
          <iframe src="https://www.youtube.com/embed/tjjN5QlJ_rQ" allowfullscreen allow="autoplay; encrypted-media"></iframe>
        </div>
        <p class="video-caption">🎬 <strong style="color:var(--text)">Video 1: Pengantar Dinamika Sosial</strong> — Video ini memperkenalkan konsep dasar dinamika sosial, bagaimana masyarakat berubah, dan mengapa perubahan adalah hal yang wajar dan penting untuk dipahami.</p>
      </div>
      <div class="video-panel" id="vp1">
        <div class="video-frame-wrap">
          <iframe src="https://www.youtube.com/embed/p5_smykgeqU" allowfullscreen allow="autoplay; encrypted-media"></iframe>
        </div>
        <p class="video-caption">🎬 <strong style="color:var(--text)">Video 2: Faktor-Faktor Perubahan Sosial</strong> — Pelajari lebih dalam tentang faktor internal (dari dalam masyarakat) dan faktor eksternal (pengaruh luar) yang mendorong terjadinya dinamika sosial.</p>
      </div>
      <div class="video-panel" id="vp2">
        <div class="video-frame-wrap">
          <iframe src="https://www.youtube.com/embed/NL92NdPjrfU" allowfullscreen allow="autoplay; encrypted-media"></iframe>
        </div>
        <p class="video-caption">🎬 <strong style="color:var(--text)">Video 3: Dampak Dinamika Sosial</strong> — Analisis mendalam tentang dampak positif dan negatif yang ditimbulkan oleh perubahan sosial, serta cara masyarakat beradaptasi menghadapinya.</p>
      </div>
    </div>
  </div>
</section>

<!-- QUIZ -->
<section id="quiz">
  <div class="section-inner">
    <div class="section-label reveal">Game Kuis Interaktif</div>
    <h2 class="section-title reveal">Uji Pemahamanmu! 🎮</h2>
    <div class="divider reveal"></div>
    <p class="section-desc reveal">Jawab 10 soal berikut untuk mengukur seberapa paham kamu tentang Dinamika Sosial. Setiap jawaban benar = +10 poin!</p>

    <div class="quiz-wrap">
      <!-- QUIZ GAME -->
      <div id="quiz-game">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1rem">
          <div class="quiz-score-badge">⭐ Skor: <span id="score-display">0</span></div>
          <div class="life-bar" id="life-bar">
            <span class="life">❤️</span><span class="life">❤️</span><span class="life">❤️</span>
          </div>
        </div>
        <div class="quiz-progress">
          <div class="quiz-progress-label">
            <span id="q-label">Soal 1 dari 10</span>
            <span id="q-pct">0%</span>
          </div>
          <div class="quiz-progress-bar-bg">
            <div class="quiz-progress-bar" id="q-bar" style="width:0%"></div>
          </div>
        </div>
        <div class="quiz-q-num" id="q-num">Pertanyaan 1</div>
        <div class="quiz-question" id="q-text"></div>
        <div class="quiz-options" id="q-opts"></div>
        <div class="quiz-feedback" id="q-feedback"></div>
        <button class="quiz-next" id="btn-next" onclick="nextQuestion()">Lanjut →</button>
      </div>
      <!-- RESULT -->
      <div class="quiz-result" id="quiz-result">
        <div class="result-emoji" id="result-emoji"></div>
        <div class="score-big" id="result-score"></div>
        <p id="result-msg"></p>
        <div id="result-detail" style="background:var(--bg3);border-radius:10px;padding:1rem;margin-bottom:1.5rem;font-size:.85rem;color:var(--text2);text-align:left"></div>
        <button class="quiz-restart" onclick="restartQuiz()">🔄 Main Lagi</button>
      </div>
    </div>
  </div>
</section>

<!-- KESIMPULAN -->
<section id="kesimpulan">
  <div class="section-inner reveal">
    <div class="section-label">Slide 11</div>
    <h2 class="section-title">Kesimpulan</h2>
    <div class="divider"></div>
    <div class="kesimpulan-grid">
      <div class="kes-card">
        <h4>🔁 Perubahan Konstan</h4>
        <p>Dinamika sosial adalah perubahan yang selalu terjadi dalam masyarakat — tidak ada yang bisa menghentikannya, hanya menyikapinya.</p>
      </div>
      <div class="kes-card">
        <h4>⚙️ Dua Sumber Perubahan</h4>
        <p>Perubahan dipengaruhi faktor internal (dalam masyarakat) dan eksternal (pengaruh luar) yang saling berinteraksi.</p>
      </div>
      <div class="kes-card">
        <h4>⚖️ Dua Sisi Dampak</h4>
        <p>Setiap perubahan membawa dampak positif dan negatif yang perlu disadari dan dikelola dengan baik oleh masyarakat.</p>
      </div>
      <div class="kes-card">
        <h4>🧠 Adaptasi adalah Kunci</h4>
        <p>Masyarakat yang mampu beradaptasi dengan bijak akan dapat memanfaatkan perubahan sebagai peluang, bukan ancaman.</p>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-title">Terima Kasih! 🙏</div>
  <p>Materi IPAS – Dinamika Sosial | SMA / SMK</p>
  <p style="margin-top:.5rem;font-size:.78rem">Dibuat dengan ❤️ untuk pembelajaran yang menyenangkan</p>
  <div style="margin-top:2rem;display:flex;gap:1rem;justify-content:center;flex-wrap:wrap">
    <a href="#pengertian" style="color:var(--accent);font-size:.82rem;text-decoration:none">Pengertian</a>
    <a href="#ciri" style="color:var(--accent);font-size:.82rem;text-decoration:none">Ciri-Ciri</a>
    <a href="#faktor" style="color:var(--accent);font-size:.82rem;text-decoration:none">Faktor</a>
    <a href="#dampak" style="color:var(--accent);font-size:.82rem;text-decoration:none">Dampak</a>
    <a href="#video" style="color:var(--accent);font-size:.82rem;text-decoration:none">Video</a>
    <a href="#quiz" style="color:var(--accent);font-size:.82rem;text-decoration:none">Quiz</a>
  </div>
</footer>

<script>
// ─── SCROLL REVEAL ───
const revealEls = document.querySelectorAll('.reveal');
const obs = new IntersectionObserver(entries => {
  entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); obs.unobserve(e.target); } });
}, { threshold: 0.1 });
revealEls.forEach(el => obs.observe(el));

// ─── VIDEO TABS ───
function switchVideo(idx, btn) {
  document.querySelectorAll('.video-panel').forEach((p,i) => p.classList.toggle('active', i===idx));
  document.querySelectorAll('.video-tab').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
}

// ─── QUIZ DATA ───
const questions = [
  {
    q: "Apa yang dimaksud dengan dinamika sosial?",
    opts: ["Keadaan masyarakat yang diam dan tidak berubah","Proses perubahan yang terjadi dalam struktur dan fungsi masyarakat secara terus-menerus","Konflik yang terjadi antar kelompok masyarakat","Perbedaan budaya antara satu daerah dengan daerah lainnya"],
    ans: 1,
    feedback: "Benar! Dinamika sosial adalah proses perubahan yang terus-menerus dalam struktur dan fungsi masyarakat, mencakup pola pikir, nilai, norma, dan cara hidup."
  },
  {
    q: "Manakah yang termasuk faktor INTERNAL penyebab dinamika sosial?",
    opts: ["Globalisasi","Budaya asing yang masuk","Pertumbuhan penduduk","Teknologi dari luar negeri"],
    ans: 2,
    feedback: "Tepat! Pertumbuhan penduduk adalah faktor internal karena berasal dari dalam masyarakat itu sendiri. Globalisasi, budaya asing, dan teknologi luar adalah faktor eksternal."
  },
  {
    q: "Contoh perubahan sosial akibat teknologi modern yang paling tepat adalah...",
    opts: ["Bertambahnya jumlah penduduk di kota","Masyarakat berbelanja melalui platform online","Terjadinya konflik antar suku","Meningkatnya kelahiran bayi"],
    ans: 1,
    feedback: "Betul! Belanja online adalah contoh nyata perubahan sosial akibat teknologi — pasar tradisional bertransformasi ke platform digital seperti Tokopedia dan Shopee."
  },
  {
    q: "Lunturnya budaya lokal akibat masuknya budaya asing merupakan contoh...",
    opts: ["Dampak positif dinamika sosial","Faktor internal dinamika sosial","Dampak negatif dinamika sosial","Ciri-ciri masyarakat statis"],
    ans: 2,
    feedback: "Benar! Lunturnya budaya lokal adalah dampak NEGATIF dari dinamika sosial, di mana identitas budaya asli tergerus oleh pengaruh budaya asing yang masif."
  },
  {
    q: "Mana yang merupakan cara tepat menghadapi dinamika sosial?",
    opts: ["Menolak semua teknologi baru","Menggunakan teknologi dengan bijak dan menjaga budaya daerah","Mengikuti semua budaya asing tanpa seleksi","Mengabaikan perubahan yang terjadi di masyarakat"],
    ans: 1,
    feedback: "Tepat! Menghadapi dinamika sosial secara bijak artinya memanfaatkan perubahan positif (teknologi) sambil tetap menjaga identitas budaya lokal."
  },
  {
    q: "Ciri dinamika sosial yang menyatakan bahwa perubahan tidak pernah berhenti disebut...",
    opts: ["Perubahan sporadis","Bersifat terus-menerus / berkelanjutan","Perubahan siklus","Perubahan parsial"],
    ans: 1,
    feedback: "Benar! Salah satu ciri utama dinamika sosial adalah bersifat terus-menerus. Setelah satu perubahan terjadi, perubahan lain akan segera menyusul."
  },
  {
    q: "Globalisasi termasuk dalam kategori faktor apa dalam dinamika sosial?",
    opts: ["Faktor internal","Faktor budaya lokal","Faktor eksternal","Faktor demografis"],
    ans: 2,
    feedback: "Betul! Globalisasi adalah faktor EKSTERNAL karena berasal dari luar masyarakat. Ia membawa interkoneksi dunia yang mempercepat pertukaran informasi dan budaya."
  },
  {
    q: "Salah satu dampak POSITIF dinamika sosial adalah...",
    opts: ["Kesenjangan sosial yang semakin besar","Kecanduan gadget pada remaja","Komunikasi menjadi lebih cepat dan efisien","Kurangnya interaksi tatap muka antar manusia"],
    ans: 2,
    feedback: "Tepat! Komunikasi yang lebih cepat dan efisien adalah dampak positif teknologi dalam dinamika sosial — informasi tersebar instan dan mempererat hubungan antar manusia."
  },
  {
    q: "Apa yang mendorong terjadinya perubahan dalam masyarakat berdasarkan faktor internal?",
    opts: ["Masuknya turis asing ke daerah","Pengaruh media sosial dari luar negeri","Adanya penemuan baru dan konflik sosial dalam masyarakat","Perdagangan internasional"],
    ans: 2,
    feedback: "Benar! Penemuan baru dan konflik sosial adalah faktor internal — keduanya berasal dari dalam masyarakat dan mendorong perubahan secara organik dari dalam."
  },
  {
    q: "Mengapa masyarakat harus mampu beradaptasi terhadap dinamika sosial?",
    opts: ["Agar bisa menolak semua bentuk perubahan","Agar dapat memanfaatkan perubahan sebagai peluang dan meminimalkan dampak negatifnya","Agar kehidupan sosial tetap stagnan dan tidak berubah","Agar selalu mengikuti tren dari luar negeri"],
    ans: 1,
    feedback: "Tepat sekali! Adaptasi adalah kunci — masyarakat yang adaptif dapat memanfaatkan perubahan positif sebagai peluang berkembang, sekaligus meminimalkan dampak negatifnya."
  }
];

let current = 0, score = 0, lives = 3, answered = false;
let wrongAnswers = [];

function renderQuestion() {
  const q = questions[current];
  document.getElementById('q-num').textContent = `Pertanyaan ${current+1}`;
  document.getElementById('q-label').textContent = `Soal ${current+1} dari ${questions.length}`;
  const pct = Math.round(current/questions.length*100);
  document.getElementById('q-pct').textContent = pct + '%';
  document.getElementById('q-bar').style.width = pct + '%';
  document.getElementById('q-text').textContent = q.q;
  document.getElementById('q-feedback').style.display = 'none';
  document.getElementById('q-feedback').className = 'quiz-feedback';
  document.getElementById('btn-next').style.display = 'none';
  answered = false;

  const optsEl = document.getElementById('q-opts');
  optsEl.innerHTML = '';
  const letters = ['A','B','C','D'];
  q.opts.forEach((opt, i) => {
    const btn = document.createElement('button');
    btn.className = 'quiz-opt';
    btn.innerHTML = `<span class="quiz-opt-letter">${letters[i]}</span>${opt}`;
    btn.onclick = () => selectAnswer(i, btn);
    optsEl.appendChild(btn);
  });
}

function selectAnswer(idx, btn) {
  if (answered) return;
  answered = true;
  const q = questions[current];
  const allOpts = document.querySelectorAll('.quiz-opt');
  allOpts.forEach(b => b.disabled = true);

  const feedback = document.getElementById('q-feedback');
  if (idx === q.ans) {
    btn.classList.add('correct');
    score += 10;
    document.getElementById('score-display').textContent = score;
    feedback.className = 'quiz-feedback correct';
    feedback.innerHTML = `✅ <strong>Benar!</strong> ${q.feedback}`;
  } else {
    btn.classList.add('wrong');
    allOpts[q.ans].classList.add('correct');
    lives--;
    updateLives();
    wrongAnswers.push(current+1);
    feedback.className = 'quiz-feedback wrong';
    feedback.innerHTML = `❌ <strong>Kurang tepat.</strong> ${q.feedback}`;
  }
  feedback.style.display = 'block';
  document.getElementById('btn-next').style.display = 'block';
  document.getElementById('btn-next').textContent = current < questions.length-1 ? 'Soal Berikutnya →' : 'Lihat Hasil 🏆';
}

function updateLives() {
  const bar = document.getElementById('life-bar');
  bar.innerHTML = '';
  for(let i=0;i<3;i++) bar.innerHTML += `<span class="life">${i<lives?'❤️':'🖤'}</span>`;
}

function nextQuestion() {
  current++;
  if (current < questions.length) {
    renderQuestion();
  } else {
    showResult();
  }
}

function showResult() {
  document.getElementById('quiz-game').style.display = 'none';
  const res = document.getElementById('quiz-result');
  res.style.display = 'block';
  const pct = (score/100)*100;
  let emoji = '😔', msg = 'Jangan menyerah! Pelajari lagi materinya dan coba sekali lagi.';
  if (pct >= 90) { emoji = '🏆'; msg = 'Luar biasa! Kamu menguasai materi Dinamika Sosial dengan sangat baik!'; }
  else if (pct >= 70) { emoji = '🎉'; msg = 'Bagus sekali! Sedikit lagi kamu akan benar-benar paham semua materinya.'; }
  else if (pct >= 50) { emoji = '👍'; msg = 'Lumayan! Ayo baca ulang materi dan coba tingkatkan skormu!'; }
  document.getElementById('result-emoji').textContent = emoji;
  document.getElementById('result-score').textContent = score + ' / 100';
  document.getElementById('result-msg').textContent = msg;
  let detail = `<strong style="color:var(--text)">Ringkasan:</strong><br>✅ Benar: ${(score/10)} soal &nbsp;|&nbsp; ❌ Salah: ${10-(score/10)} soal`;
  if (wrongAnswers.length) detail += `<br>📝 Soal yang perlu diulang: ${wrongAnswers.join(', ')}`;
  document.getElementById('result-detail').innerHTML = detail;
}

function restartQuiz() {
  current = 0; score = 0; lives = 3; answered = false; wrongAnswers = [];
  document.getElementById('score-display').textContent = '0';
  updateLives();
  document.getElementById('quiz-game').style.display = 'block';
  document.getElementById('quiz-result').style.display = 'none';
  renderQuestion();
}

renderQuestion();
</script>
</body>
</html>
