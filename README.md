<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Rial Arifin Rajagukguk, PhD</title>
<meta name="description" content="Rial Arifin Rajagukguk, PhD — solar irradiance, remote sensing and applied machine learning.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,600;12..96,800&family=Figtree:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --paper:#fbfcfd;
    --haze:#edf3f7;
    --haze-2:#e1eaf0;
    --ink:#10233a;
    --ink-dim:#4d6074;
    --ink-faint:#8796a7;
    --sky:#2b6f97;
    --sky-deep:#164a69;
    --sun:#e99a1a;
    --sun-ink:#9a5c00;
    --line:rgba(16,35,58,.11);
    --line-strong:rgba(16,35,58,.2);
    --shadow:0 24px 50px -30px rgba(16,35,58,.35);
    --display:'Bricolage Grotesque', 'Segoe UI', system-ui, sans-serif;
    --body:'Figtree', 'Segoe UI', system-ui, -apple-system, sans-serif;
    color-scheme: light;
  }
  @media (prefers-color-scheme: dark){
    :root:not([data-theme="light"]){
      --paper:#0d1824; --haze:#14222f; --haze-2:#1b2c3b;
      --ink:#e6eef5; --ink-dim:#a3b4c4; --ink-faint:#6f8396;
      --sky:#6fb3d9; --sky-deep:#9ccbe6; --sun:#f3b241; --sun-ink:#f6c46a;
      --line:rgba(230,238,245,.10); --line-strong:rgba(230,238,245,.2);
      --shadow:0 24px 50px -30px rgba(0,0,0,.7);
      color-scheme: dark;
    }
  }
  :root[data-theme="dark"]{
    --paper:#0d1824; --haze:#14222f; --haze-2:#1b2c3b;
    --ink:#e6eef5; --ink-dim:#a3b4c4; --ink-faint:#6f8396;
    --sky:#6fb3d9; --sky-deep:#9ccbe6; --sun:#f3b241; --sun-ink:#f6c46a;
    --line:rgba(230,238,245,.10); --line-strong:rgba(230,238,245,.2);
    --shadow:0 24px 50px -30px rgba(0,0,0,.7);
    color-scheme: dark;
  }

  *{box-sizing:border-box;margin:0;padding:0}
  html{height:100%; scroll-padding-top:env(safe-area-inset-top,0px)}
  body{
    min-height:100%; display:flex; flex-direction:column;
    background:var(--paper); color:var(--ink);
    font-family:var(--body); font-size:16px; line-height:1.6;
    -webkit-font-smoothing:antialiased;
    padding-bottom:env(safe-area-inset-bottom,0px);
  }
  body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:60;background:var(--paper)}
  a{color:var(--sky);text-decoration:none}
  a:hover{text-decoration:underline;text-underline-offset:3px}
  :focus-visible{outline:2px solid var(--sun);outline-offset:3px;border-radius:6px}
  ::selection{background:rgba(233,154,26,.3)}
  img{max-width:100%}

  .wrap{width:100%;max-width:1040px;margin:0 auto;padding:0 28px}

  /* ---------- header ---------- */
  header{
    position:sticky; top:env(safe-area-inset-top,0px); z-index:50;
    background:color-mix(in srgb, var(--paper) 88%, transparent);
    backdrop-filter:blur(12px); -webkit-backdrop-filter:blur(12px);
    border-bottom:1px solid var(--line);
  }
  .bar{display:flex;align-items:center;justify-content:space-between;gap:20px;height:64px}
  .brand{display:flex;align-items:center;gap:10px;font-family:var(--display);font-weight:600;font-size:17px;color:var(--ink)}
  .brand:hover{text-decoration:none}
  .tabs{display:flex;gap:4px}
  .tabs a{
    color:var(--ink-dim);font-size:14.5px;font-weight:500;padding:8px 12px;border-radius:999px;
    transition:background .15s,color .15s;
  }
  .tabs a:hover{text-decoration:none;color:var(--ink);background:var(--haze)}
  .tabs a[aria-current="page"]{color:var(--paper);background:var(--ink)}
  .bar-actions{display:flex;align-items:center;gap:6px}
  .icon-btn{
    width:38px;height:38px;border-radius:50%;border:1px solid var(--line-strong);background:transparent;
    color:var(--ink);display:grid;place-items:center;cursor:pointer;
  }
  .icon-btn:hover{background:var(--haze)}
  .menu-btn{display:none}

  /* ---------- views ---------- */
  main{flex:1}
  .view{display:none;padding:64px 0 88px}
  .view.active{display:block;animation:enter .45s ease both}
  @keyframes enter{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}

  .page-title{font-family:var(--display);font-weight:800;font-size:clamp(36px,6vw,60px);line-height:1.02;letter-spacing:-.025em;margin-bottom:14px}
  .page-intro{color:var(--ink-dim);font-size:17px;max-width:60ch;margin-bottom:48px}

  /* ---------- home ---------- */
  .hero{display:grid;grid-template-columns:1.1fr .9fr;gap:56px;align-items:center}
  .hero h1{font-family:var(--display);font-weight:800;font-size:clamp(42px,7vw,76px);line-height:.98;letter-spacing:-.03em;margin-bottom:22px}
  .hero h1 small{display:block;font-size:.36em;font-weight:400;letter-spacing:0;color:var(--ink-dim);margin-top:14px;line-height:1.3}
  .lede{font-size:18.5px;color:var(--ink-dim);max-width:46ch;margin-bottom:30px}
  .links{display:flex;flex-wrap:wrap;gap:10px}
  .btn{
    display:inline-flex;align-items:center;gap:8px;padding:10px 18px;border-radius:999px;
    border:1px solid var(--line-strong);color:var(--ink);font-weight:500;font-size:14.5px;
    transition:border-color .15s,background .15s;
  }
  .btn:hover{text-decoration:none;border-color:var(--sky);background:var(--haze)}
  .btn.primary{background:var(--ink);color:var(--paper);border-color:var(--ink)}
  .btn.primary:hover{background:var(--sky-deep);border-color:var(--sky-deep);color:var(--paper)}

  /* sky dome: the signature element */
  .dome{position:relative;width:100%;max-width:400px;margin-left:auto;aspect-ratio:1}
  .dome-sky{
    position:absolute;inset:0;border-radius:50%;overflow:hidden;
    background:radial-gradient(circle at 50% 50%, #cfe6f3 0%, #8cc2e0 55%, #4c90ba 100%);
    box-shadow:var(--shadow), inset 0 0 0 1px rgba(255,255,255,.4);
    transition:background 1s;
  }
  .dome.night .dome-sky{background:radial-gradient(circle at 50% 50%, #26405a 0%, #142a40 60%, #0a1828 100%)}
  .dome-sky img{position:absolute;inset:14%;width:72%;height:72%;object-fit:cover;border-radius:50%;
    border:3px solid rgba(255,255,255,.75)}
  .dome svg{position:absolute;inset:0;width:100%;height:100%;overflow:visible}
  .dome-caption{margin-top:18px;text-align:center;font-size:13.5px;color:var(--ink-faint)}
  .dome-caption strong{color:var(--ink-dim);font-weight:600}

  .about-grid{display:grid;grid-template-columns:1fr 1fr;gap:48px;margin-top:88px;padding-top:56px;border-top:1px solid var(--line)}
  .about-grid h2{font-family:var(--display);font-size:28px;font-weight:600;letter-spacing:-.01em;line-height:1.2}
  .about-grid p{color:var(--ink-dim);margin-bottom:14px}
  .about-grid strong{color:var(--ink);font-weight:600}
  .topics{display:flex;flex-wrap:wrap;gap:8px;margin-top:20px}
  .topics span{font-size:13.5px;padding:5px 12px;border-radius:999px;background:var(--haze);color:var(--ink-dim)}

  .facts{display:grid;grid-template-columns:repeat(3,1fr);gap:0;margin-top:56px;border:1px solid var(--line);border-radius:20px;overflow:hidden}
  .fact{padding:26px 28px;border-right:1px solid var(--line)}
  .fact:last-child{border-right:none}
  .fact b{display:block;font-family:var(--display);font-size:40px;font-weight:800;line-height:1;color:var(--sky-deep)}
  .fact span{color:var(--ink-dim);font-size:14.5px}
  .fact a{font-size:14px;font-weight:500}

  /* ---------- education & experience ---------- */
  .jump{display:flex;gap:8px;flex-wrap:wrap;margin:-24px 0 48px}
  .jump a{font-size:14.5px;font-weight:500;padding:7px 16px;border-radius:999px;background:var(--haze);color:var(--ink-dim)}
  .jump a:hover{text-decoration:none;color:var(--ink);background:var(--haze-2)}
  .sub-head{font-family:var(--display);font-size:30px;font-weight:600;letter-spacing:-.01em;margin:0 0 28px;
    padding-top:12px;scroll-margin-top:calc(84px + env(safe-area-inset-top,0px))}
  .sub-head + .timeline{margin-bottom:72px}
  .timeline:last-child{margin-bottom:0}

  /* ---------- timeline ---------- */
  .timeline{position:relative;max-width:760px}
  .t-item{display:grid;grid-template-columns:150px 1fr;gap:28px;padding:28px 0;border-top:1px solid var(--line)}
  .t-item:first-child{border-top:none;padding-top:0}
  .t-date{font-weight:600;color:var(--sky);font-size:14.5px;padding-top:3px}
  .t-item.now .t-date{color:var(--sun-ink)}
  .t-item.now .t-date::after{content:"";display:inline-block;width:8px;height:8px;border-radius:50%;background:var(--sun);margin-left:8px;vertical-align:middle;box-shadow:0 0 0 4px rgba(233,154,26,.2)}
  .t-item h3{font-family:var(--display);font-size:21px;font-weight:600;line-height:1.25;margin-bottom:4px}
  .t-org{color:var(--ink-dim);font-size:15px;margin-bottom:10px}
  .t-org a{color:var(--ink-dim);text-decoration:underline;text-decoration-color:var(--line-strong);text-underline-offset:3px}
  .thesis{border-left:3px solid var(--sun);padding:4px 0 4px 14px;color:var(--ink);font-size:15.5px}
  .thesis span{display:block;font-size:13px;color:var(--ink-faint)}
  .t-item ul{padding-left:18px;color:var(--ink-dim);font-size:15px}
  .t-item li{margin-bottom:6px}
  .t-item li::marker{color:var(--sun)}

  /* ---------- publications ---------- */
  .filters{
    position:sticky;top:calc(64px + env(safe-area-inset-top,0px));z-index:20;
    background:var(--paper);padding:16px 0 18px;margin-bottom:12px;border-bottom:1px solid var(--line);
    display:grid;gap:14px;
  }
  .f-row{display:flex;align-items:center;gap:12px;flex-wrap:wrap}
  .f-label{font-size:13.5px;font-weight:600;color:var(--ink-faint);min-width:52px}
  .chips{display:flex;gap:6px;overflow-x:auto;scrollbar-width:none;padding:2px}
  .chips::-webkit-scrollbar{display:none}
  .chip{
    font:inherit;font-size:14px;font-weight:500;padding:6px 14px;border-radius:999px;cursor:pointer;
    border:1px solid var(--line-strong);background:transparent;color:var(--ink-dim);white-space:nowrap;
    transition:all .15s;
  }
  .chip:hover{border-color:var(--sky);color:var(--ink)}
  .chip[aria-pressed="true"]{background:var(--sky-deep);border-color:var(--sky-deep);color:var(--paper)}
  .chip .n{opacity:.65;margin-left:4px;font-size:12.5px}
  .chip:disabled{opacity:.4;cursor:default}
  .search{
    flex:1;min-width:200px;font:inherit;font-size:15px;padding:9px 16px;border-radius:999px;
    border:1px solid var(--line-strong);background:var(--haze);color:var(--ink);
  }
  .search::placeholder{color:var(--ink-faint)}
  .toggle{display:inline-flex;align-items:center;gap:8px;font-size:14px;color:var(--ink-dim);cursor:pointer;user-select:none}
  .toggle input{accent-color:var(--sky-deep);width:16px;height:16px}
  .result-count{font-size:14px;color:var(--ink-faint);margin:18px 0 6px}
  .result-count button{font:inherit;background:none;border:none;color:var(--sky);cursor:pointer;text-decoration:underline;text-underline-offset:3px;margin-left:6px}

  .pub-year{display:grid;grid-template-columns:110px 1fr;gap:24px;padding:28px 0;border-bottom:1px solid var(--line)}
  .pub-year:last-child{border-bottom:none}
  .pub-year .yr{font-family:var(--display);font-weight:800;font-size:34px;color:var(--sun);line-height:1;position:sticky;top:200px;align-self:start}
  .pub{padding:4px 0 20px}
  .pub:last-child{padding-bottom:0}
  .pub-title{font-family:var(--display);font-size:18.5px;font-weight:600;line-height:1.3;margin-bottom:6px}
  .pub-title a{color:var(--ink)}
  .pub-title a:hover{color:var(--sky)}
  .pub-authors{font-size:14px;color:var(--ink-dim);margin-bottom:8px}
  .pub-authors .me{color:var(--ink);font-weight:600;text-decoration:underline;text-decoration-color:var(--sun);text-decoration-thickness:2px;text-underline-offset:3px}
  .pub-meta{display:flex;flex-wrap:wrap;align-items:center;gap:8px;font-size:13.5px;color:var(--ink-dim)}
  .badge{font-size:12px;font-weight:600;padding:2px 9px;border-radius:6px;border:1px solid}
  .badge.SCIE{color:#1f6b46;border-color:#1f6b4655;background:#1f6b4612}
  .badge.ESCI{color:#6c4fb3;border-color:#6c4fb355;background:#6c4fb312}
  .badge.Scopus{color:#b0550f;border-color:#b0550f55;background:#b0550f12}
  .badge.KCI{color:#1f5f99;border-color:#1f5f9955;background:#1f5f9912}
  .badge.Proceedings{color:var(--ink-dim);border-color:var(--line-strong)}
  :root[data-theme="dark"] .badge.SCIE{color:#7fd3a7} :root[data-theme="dark"] .badge.ESCI{color:#b9a3f0}
  :root[data-theme="dark"] .badge.Scopus{color:#f2a76a} :root[data-theme="dark"] .badge.KCI{color:#86bdf0}
  @media (prefers-color-scheme: dark){
    :root:not([data-theme="light"]) .badge.SCIE{color:#7fd3a7} :root:not([data-theme="light"]) .badge.ESCI{color:#b9a3f0}
    :root:not([data-theme="light"]) .badge.Scopus{color:#f2a76a} :root:not([data-theme="light"]) .badge.KCI{color:#86bdf0}
  }
  .empty{padding:48px 0;text-align:center;color:var(--ink-dim)}
  .empty b{display:block;font-family:var(--display);font-size:22px;color:var(--ink);margin-bottom:6px}

  /* ---------- projects ---------- */
  .projects{display:grid;grid-template-columns:1fr 1fr;gap:20px}
  .project{border:1px solid var(--line);border-radius:20px;padding:26px;background:var(--haze)}
  .project.ongoing{background:var(--paper);border-color:var(--sun)}
  .project .when{font-size:13.5px;font-weight:600;color:var(--sky);margin-bottom:12px}
  .project.ongoing .when{color:var(--sun-ink)}
  .project h3{font-family:var(--display);font-size:20px;font-weight:600;line-height:1.25;margin-bottom:4px}
  .project .where{font-size:14px;color:var(--ink-faint);margin-bottom:14px}
  .project ul{padding-left:18px;color:var(--ink-dim);font-size:15px}
  .project li::marker{color:var(--sun)}

  /* ---------- awards ---------- */
  .awards{display:grid;gap:20px;max-width:820px}
  .award{display:grid;grid-template-columns:64px 1fr;gap:22px;align-items:start;padding:26px;border-radius:20px;border:1px solid var(--line)}
  .award .ico{width:64px;height:64px;border-radius:50%;display:grid;place-items:center;background:var(--haze);color:var(--sun-ink)}
  .award .kind{font-size:13.5px;font-weight:600;color:var(--sky);margin-bottom:2px}
  .award h3{font-family:var(--display);font-size:21px;font-weight:600;line-height:1.3;margin-bottom:6px}
  .award p{color:var(--ink-dim);font-size:15px}

  /* ---------- conferences ---------- */
  .confs{max-width:820px}
  .conf{padding:28px 0;border-top:1px solid var(--line)}
  .conf:first-child{border-top:none;padding-top:0}
  .conf .when{font-size:14px;font-weight:600;color:var(--sky);margin-bottom:6px}
  .conf h3{font-family:var(--display);font-size:21px;font-weight:600;line-height:1.3;margin-bottom:4px}
  .conf h3 a{color:var(--ink)}
  .conf .place{color:var(--ink-faint);font-size:14.5px;margin-bottom:12px}
  .talk{background:var(--haze);border-radius:12px;padding:12px 16px;margin-top:8px;font-size:15px;color:var(--ink-dim)}

  /* ---------- footer ---------- */
  footer{background:var(--sky-deep);color:#e8f1f7;margin-top:auto}
  :root[data-theme="dark"] footer{background:#081119}
  @media (prefers-color-scheme: dark){:root:not([data-theme="light"]) footer{background:#081119}}
  footer a{color:#e8f1f7}
  .foot{display:grid;grid-template-columns:1.4fr 1fr 1fr;gap:40px;padding:56px 0 36px}
  .foot h4{font-family:var(--display);font-size:15px;font-weight:600;margin-bottom:14px;color:#ffffff}
  .foot p{font-size:15px;color:#b7cfe0;max-width:36ch}
  .foot .name{font-family:var(--display);font-size:24px;font-weight:600;color:#fff;margin-bottom:8px}
  .foot ul{list-style:none;display:grid;gap:8px;font-size:15px}
  .foot ul a{color:#b7cfe0}
  .foot ul a:hover{color:#fff}
  .foot-bottom{border-top:1px solid rgba(255,255,255,.14);padding:20px 0 28px;display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px;font-size:13.5px;color:#8fb0c6}
  .foot-bottom button{background:none;border:none;color:#b7cfe0;font:inherit;cursor:pointer}
  .foot-bottom button:hover{color:#fff;text-decoration:underline}

  /* ---------- responsive ---------- */
  @media (max-width: 900px){
    .tabs{
      display:none;position:absolute;top:64px;left:0;right:0;flex-direction:column;
      background:var(--paper);border-bottom:1px solid var(--line);padding:12px 20px 18px;
    }
    .tabs.open{display:flex}
    .tabs a{padding:12px 16px;font-size:16px}
    .menu-btn{display:grid}
  }
  @media (max-width: 760px){
    .wrap{padding:0 20px}
    .view{padding:40px 0 64px}
    .hero{grid-template-columns:1fr;gap:36px}
    .dome{max-width:280px;margin:0 auto;order:-1}
    .about-grid{grid-template-columns:1fr;gap:20px;margin-top:56px;padding-top:40px}
    .facts{grid-template-columns:1fr}
    .fact{border-right:none;border-bottom:1px solid var(--line)}
    .fact:last-child{border-bottom:none}
    .t-item{grid-template-columns:1fr;gap:6px}
    .pub-year{grid-template-columns:1fr;gap:12px}
    .pub-year .yr{position:static;font-size:28px}
    .filters{position:static}
    .projects{grid-template-columns:1fr}
    .award{grid-template-columns:1fr;gap:14px}
    .foot{grid-template-columns:1fr;gap:28px}
  }
  @media (prefers-reduced-motion: reduce){
    .view.active{animation:none}
    *{transition:none !important}
  }
</style>
</head>
<body>

<header>
  <div class="wrap bar">
    <a class="brand" href="#home" aria-label="Home">
      <svg width="26" height="26" viewBox="0 0 40 40" aria-hidden="true">
        <circle cx="20" cy="20" r="18" fill="none" stroke="currentColor" stroke-width="1.5" opacity=".35"/>
        <path d="M5 26 A16 16 0 0 1 35 26" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="2 3" opacity=".5"/>
        <circle cx="27" cy="12" r="4" fill="#e99a1a"/>
      </svg>
      Rial A. Rajagukguk
    </a>
    <nav class="tabs" id="tabs" aria-label="Main">
      <a href="#home">Home</a>
      <a href="#background">Education &amp; Experience</a>
      <a href="#publications">Publications</a>
      <a href="#projects">Projects</a>
      <a href="#awards">Awards</a>
      <a href="#conferences">Conferences</a>
    </nav>
    <div class="bar-actions">
      <button class="icon-btn" id="themeBtn" aria-label="Switch light or dark mode">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><circle cx="12" cy="12" r="4.5"/><path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4"/></svg>
      </button>
      <button class="icon-btn menu-btn" id="menuBtn" aria-label="Open menu" aria-expanded="false" aria-controls="tabs">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><path d="M4 7h16M4 12h16M4 17h16"/></svg>
      </button>
    </div>
  </div>
</header>

<main>

  <!-- ================= HOME ================= -->
  <section class="view" id="view-home" data-title="Home">
    <div class="wrap">
      <div class="hero">
        <div>
          <h1>Rial Arifin Rajagukguk, PhD
            <small>Academic Research Professor, Chonnam National University</small>
          </h1>
          <p class="lede">I build machine learning models that read the sky, turning sky‑camera and satellite imagery into solar irradiance forecasts for electric vehicles, buildings, and livestock environments.</p>
          <div class="links">
            <a class="btn primary" href="#publications">See publications</a>
            <a class="btn" href="https://scholar.google.com/citations?user=WdMsyCMAAAAJ&hl=en" target="_blank" rel="noopener">Google Scholar</a>
            <a class="btn" href="https://github.com/rialarifin" target="_blank" rel="noopener">GitHub</a>
            <a class="btn" href="https://www.linkedin.com/in/rialarifin/" target="_blank" rel="noopener">LinkedIn</a>
            <a class="btn" href="https://www.researchgate.net/profile/Rial-Rajagukguk-2" target="_blank" rel="noopener">ResearchGate</a>
          </div>
        </div>

        <div>
          <div class="dome" id="dome">
            <div class="dome-sky">
              <img src="Rial.jpeg" alt="Portrait of Rial Arifin Rajagukguk" onerror="this.style.display='none'">
            </div>
            <svg viewBox="0 0 400 400" aria-hidden="true">
              <circle cx="200" cy="200" r="196" fill="none" stroke="rgba(255,255,255,.55)" stroke-width="1"/>
              <circle cx="200" cy="200" r="130" fill="none" stroke="rgba(255,255,255,.35)" stroke-width="1"/>
              <line x1="200" y1="8" x2="200" y2="392" stroke="rgba(255,255,255,.22)"/>
              <line x1="8" y1="200" x2="392" y2="200" stroke="rgba(255,255,255,.22)"/>
              <text x="200" y="26" text-anchor="middle" font-size="12" fill="rgba(255,255,255,.8)" font-family="Figtree, sans-serif">N</text>
              <text x="200" y="384" text-anchor="middle" font-size="12" fill="rgba(255,255,255,.8)" font-family="Figtree, sans-serif">S</text>
              <text x="378" y="204" text-anchor="middle" font-size="12" fill="rgba(255,255,255,.8)" font-family="Figtree, sans-serif">E</text>
              <text x="22" y="204" text-anchor="middle" font-size="12" fill="rgba(255,255,255,.8)" font-family="Figtree, sans-serif">W</text>
              <!-- sun path across the dome -->
              <path id="sunPath" d="M372 228 C 330 330, 70 330, 28 228" fill="none" stroke="#fff3d6" stroke-width="2" stroke-dasharray="3 6" opacity=".85"/>
              <g id="sun">
                <circle r="26" fill="#ffd27a" opacity=".35"/>
                <circle r="14" fill="#f5a623" stroke="#fff6e0" stroke-width="3"/>
              </g>
            </svg>
          </div>
          <p class="dome-caption" id="domeCaption">Sun over Gwangju right now</p>
        </div>
      </div>

      <div class="about-grid">
        <h2>Where atmospheric data becomes a usable prediction.</h2>
        <div>
          <p>My flagship project predicts solar irradiance by fusing sky‑camera and satellite imagery, feeding real‑time forecasts to <strong>electric vehicles in motion</strong> so they can manage energy ahead of the sun.</p>
          <p>Today I apply the same tools to <strong>livestock environments</strong>, from indoor heat stress estimated from satellites to safer, more welfare‑friendly animal transport. The goal stays the same: cut carbon emissions by making renewable energy and the climate easier to plan around.</p>
          <div class="topics">
            <span>Computer vision</span><span>Deep learning</span><span>Remote sensing</span>
            <span>Sky cameras</span><span>Satellite imagery</span><span>Solar energy</span><span>Electric vehicles</span>
          </div>
        </div>
      </div>

      <div class="facts">
        <div class="fact"><b id="factPubs">–</b><span>Published papers</span><br><a href="#publications">Browse by year and index</a></div>
        <div class="fact"><b id="factFirst">–</b><span>As first author</span><br><a href="#publications" data-first="1">Show first‑author papers</a></div>
        <div class="fact"><b>1</b><span>Korean patent, 2024</span><br><a href="#awards">Awards and patent</a></div>
      </div>
    </div>
  </section>

  <!-- ================= EDUCATION & EXPERIENCE ================= -->
  <section class="view" id="view-background" data-title="Education & Experience">
    <div class="wrap">
      <h1 class="page-title">Education &amp; experience</h1>
      <p class="page-intro">From supersonic wind tunnels in Bandung to sky cameras in Seoul and livestock environments in Gwangju.</p>
      <nav class="jump" aria-label="On this page">
        <a href="#background" data-jump="sub-exp">Work experience</a>
        <a href="#background" data-jump="sub-edu">Education</a>
      </nav>

      <h2 class="sub-head" id="sub-exp">Work experience</h2>
      <div class="timeline">
        <div class="t-item now">
          <div class="t-date">Sep 2026 – now</div>
          <div>
            <h3>Academic Research Professor</h3>
            <div class="t-org"><a href="https://www.afel-jnu.info/research-projects" target="_blank" rel="noopener">Agricultural Facilities and Environment Lab</a>, Chonnam National University</div>
            <ul><li>Livestock Transport 4.0: eco‑friendly animal welfare transport solutions.</li></ul>
          </div>
        </div>
        <div class="t-item">
          <div class="t-date">Jul 2025 – Aug 2026</div>
          <div>
            <h3>Postdoctoral Researcher</h3>
            <div class="t-org"><a href="https://www.afel-jnu.info/research-projects" target="_blank" rel="noopener">Agricultural Facilities and Environment Lab</a>, Chonnam National University</div>
            <ul><li>Livestock Transport 4.0: eco‑friendly animal welfare transport solutions.</li></ul>
          </div>
        </div>
        <div class="t-item">
          <div class="t-date">Sep 2024 – Jun 2025</div>
          <div>
            <h3>Postdoctoral Researcher</h3>
            <div class="t-org"><a href="https://relab.kookmin.ac.kr/home" target="_blank" rel="noopener">Renewable Energy Lab</a>, Kookmin University</div>
            <ul><li>Solar irradiance and cabin air temperature forecasting for moving electric vehicles.</li></ul>
          </div>
        </div>
        <div class="t-item">
          <div class="t-date">2019 – 2024</div>
          <div>
            <h3>Student Researcher, Master’s and PhD</h3>
            <div class="t-org"><a href="https://relab.kookmin.ac.kr/home" target="_blank" rel="noopener">Renewable Energy Lab</a>, Kookmin University</div>
            <ul>
              <li>Calculated cloud motion vectors from satellite images using optical flow and computer vision (Python/OpenCV) for solar irradiance forecasting.</li>
              <li>Estimated minute‑level solar radiation time series across South Korea with RNN, LSTM, GRU, and CNN models.</li>
              <li>Separated direct and diffuse irradiance from global horizontal irradiance using deep learning and transfer learning.</li>
              <li>Forecasted cloud fraction at very short‑term horizons using sky‑camera imagery.</li>
              <li>Forecasted solar irradiance, temperature, and humidity for electric‑vehicle energy saving.</li>
            </ul>
          </div>
        </div>
        <div class="t-item">
          <div class="t-date">2017</div>
          <div>
            <h3>CFD Engineer</h3>
            <div class="t-org"><a href="https://www.chromaintegrated.com/" target="_blank" rel="noopener">PT. Chroma International</a>, Bandung, Indonesia</div>
            <ul>
              <li>Designed and ran CFD analysis on a small‑scale blow‑down wind tunnel operating at supersonic (Mach 2.0) and subsonic (Mach 0.6) conditions.</li>
              <li>Designed and analyzed a 100 kW axial turbine.</li>
            </ul>
          </div>
        </div>
      </div>

      <h2 class="sub-head" id="sub-edu">Education</h2>
      <div class="timeline">
        <div class="t-item">
          <div class="t-date">2021 – 2024</div>
          <div>
            <h3>PhD, Kookmin University</h3>
            <div class="t-org">South Korea, <a href="https://english.kookmin.ac.kr" target="_blank" rel="noopener">english.kookmin.ac.kr</a></div>
            <p class="thesis"><span>Dissertation</span>Solar Radiation Prediction Based on the Images of Satellite and Sky Camera for the Energy Management of Electric Vehicles</p>
          </div>
        </div>
        <div class="t-item">
          <div class="t-date">2019 – 2021</div>
          <div>
            <h3>MSc, Kookmin University</h3>
            <div class="t-org">South Korea, <a href="https://english.kookmin.ac.kr" target="_blank" rel="noopener">english.kookmin.ac.kr</a></div>
            <p class="thesis"><span>Thesis</span>Solar Irradiance Forecasting using Sky Images</p>
          </div>
        </div>
        <div class="t-item">
          <div class="t-date">2012 – 2017</div>
          <div>
            <h3>BSc, Institut Teknologi Bandung</h3>
            <div class="t-org">Indonesia, <a href="https://www.itb.ac.id/" target="_blank" rel="noopener">itb.ac.id</a></div>
            <p class="thesis"><span>Thesis</span>Parametric Study of Cooling Film and Implementation on One Axial Turbine Blade Stage</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ================= PUBLICATIONS ================= -->
  <section class="view" id="view-publications" data-title="Publications">
    <div class="wrap">
      <h1 class="page-title">Publications</h1>
      <p class="page-intro">Filter by year or by index. My name is underlined in each author list.</p>

      <div class="filters" role="search">
        <div class="f-row">
          <span class="f-label" id="lblYear">Year</span>
          <div class="chips" id="yearChips" role="group" aria-labelledby="lblYear"></div>
        </div>
        <div class="f-row">
          <span class="f-label" id="lblIndex">Index</span>
          <div class="chips" id="indexChips" role="group" aria-labelledby="lblIndex"></div>
        </div>
        <div class="f-row">
          <input class="search" id="pubSearch" type="search" placeholder="Search title, journal, or co‑author" aria-label="Search publications">
          <label class="toggle"><input type="checkbox" id="firstOnly"> First author only</label>
        </div>
      </div>

      <p class="result-count" id="resultCount" aria-live="polite"></p>
      <div id="pubList"></div>
    </div>
  </section>

  <!-- ================= PROJECTS ================= -->
  <section class="view" id="view-projects" data-title="Projects">
    <div class="wrap">
      <h1 class="page-title">Projects</h1>
      <p class="page-intro">Funded research with utilities, government agencies, and industry in Korea and Indonesia.</p>
      <div class="projects">
        <article class="project ongoing">
          <div class="when">05/2024 – present</div>
          <h3>Perusahaan Listrik Negara (PT PLN)</h3>
          <div class="where">Jakarta, Indonesia</div>
          <ul>
            <li>Solar irradiance estimation using sky camera</li>
            <li>Solar irradiance forecasting using sky camera and satellite image</li>
          </ul>
        </article>
        <article class="project">
          <div class="when">04/2022 – 12/2025</div>
          <h3>Korea Evaluation Institute of Industrial Technology (KEIT)</h3>
          <div class="where">Seoul, Korea</div>
          <ul><li>Thermal management system to reduce energy consumption and optimize the mileage of electric vehicles</li></ul>
        </article>
        <article class="project">
          <div class="when">03/2019 – 02/2023</div>
          <h3>National Research Foundation of Korea (NRF)</h3>
          <div class="where">Seoul, Korea</div>
          <ul><li>Machine‑learning‑linked solar radiation model to predict solar irradiance</li></ul>
        </article>
        <article class="project">
          <div class="when">04/2021 – 10/2021</div>
          <h3>SONUSYS Co., Ltd</h3>
          <div class="where">Seoul, Korea</div>
          <ul><li>Controlling the window based on solar radiation components</li></ul>
        </article>
      </div>
    </div>
  </section>

  <!-- ================= AWARDS ================= -->
  <section class="view" id="view-awards" data-title="Awards">
    <div class="wrap">
      <h1 class="page-title">Awards and patent</h1>
      <p class="page-intro">Recognition from Korean scientific societies and a registered method for estimating irradiance from clouds.</p>
      <div class="awards">
        <div class="award">
          <div class="ico"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><circle cx="12" cy="9" r="6"/><path d="M8.5 14 7 22l5-3 5 3-1.5-8"/></svg></div>
          <div>
            <div class="kind">Award, 12 Jun 2026</div>
            <h3>Best Poster Presentation</h3>
            <p>Korean Society of Animal Environmental Science &amp; Technology (KSAEST) 2026, Cheongju, South Korea</p>
          </div>
        </div>
        <div class="award">
          <div class="ico"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><circle cx="12" cy="9" r="6"/><path d="M8.5 14 7 22l5-3 5 3-1.5-8"/></svg></div>
          <div>
            <div class="kind">Award, 8 Nov 2023</div>
            <h3>Best Paper</h3>
            <p>The Korean Solar Energy Society (KSES) 2023, Yeosu, South Korea</p>
          </div>
        </div>
        <div class="award">
          <div class="ico"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><path d="M6 3h9l4 4v14H6z"/><path d="M14 3v5h5M9 13h7M9 17h5"/></svg></div>
          <div>
            <div class="kind">Patent, 2024</div>
            <h3>구름 특성 기반 일사량 추정 시스템 및 방법</h3>
            <p>Cloud‑characteristic‑based solar irradiance estimation system and method. Korean Intellectual Property Office.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ================= CONFERENCES ================= -->
  <section class="view" id="view-conferences" data-title="Conferences">
    <div class="wrap">
      <h1 class="page-title">International conferences</h1>
      <p class="page-intro">Talks and presentations in Italy, the United States, Korea, and Japan.</p>
      <div class="confs">
        <div class="conf">
          <div class="when">24–26 Jun 2026</div>
          <h3><a href="https://www.cigr-eurageng-2026.org" target="_blank" rel="noopener">Joint CIGR–EurAgEng World Congress 2026</a></h3>
          <div class="place">Politecnico di Torino, Italy</div>
          <div class="talk">Satellite-Driven Estimation of Indoor Heat Stress in Livestock Facilities Using Machine Learning and GEO-KOMPSAT-2A Data</div>
          <div class="talk">Developing an Integrated Safety and Welfare Assessment System for Livestock Transport Vehicles in Korea</div>
        </div>
        <div class="conf">
          <div class="when">10–12 Jul 2023</div>
          <h3><a href="https://event.asme.org/ES-2023" target="_blank" rel="noopener">ASME Energy Sustainability (ASME ES 2023)</a></h3>
          <div class="place">The Madison Hotel, Washington, DC</div>
          <div class="talk">Minute-level solar irradiance estimation via sun-blocking index derived from sky images</div>
        </div>
        <div class="conf">
          <div class="when">27 Sep – 1 Oct 2022</div>
          <h3><a href="https://www.ksnre.or.kr/afore/2022/" target="_blank" rel="noopener">11th Asia-Pacific Forum in Renewable Energy (AFORE 2022)</a></h3>
          <div class="place">Ramada Plaza Jeju, South Korea</div>
          <div class="talk">Estimation of minute level of solar irradiance using sun-blocking index (SBI) derived from sky images</div>
        </div>
        <div class="conf">
          <div class="when">3–7 Oct 2021</div>
          <h3><a href="https://acts2020jp.org/" target="_blank" rel="noopener">2nd Asian Conference on Thermal Sciences (2nd ACTS)</a></h3>
          <div class="place">Japan</div>
          <div class="talk">Evaluation of decomposition models to estimate direct normal irradiance using sub-hour data</div>
        </div>
      </div>
    </div>
  </section>

</main>

<footer>
  <div class="wrap">
    <div class="foot">
      <div>
        <div class="name">Rial Arifin Rajagukguk, PhD</div>
        <p>Solar irradiance, remote sensing, and applied machine learning. Agricultural Facilities and Environment Lab, Chonnam National University, Gwangju.</p>
      </div>
      <div>
        <h4>Pages</h4>
        <ul>
          <li><a href="#home">Home</a></li>
          <li><a href="#background">Education &amp; Experience</a></li>
          <li><a href="#publications">Publications</a></li>
          <li><a href="#projects">Projects</a></li>
          <li><a href="#awards">Awards</a></li>
          <li><a href="#conferences">Conferences</a></li>
        </ul>
      </div>
      <div>
        <h4>Elsewhere</h4>
        <ul>
          <li><a href="https://scholar.google.com/citations?user=WdMsyCMAAAAJ&hl=en" target="_blank" rel="noopener">Google Scholar</a></li>
          <li><a href="https://github.com/rialarifin" target="_blank" rel="noopener">GitHub</a></li>
          <li><a href="https://www.linkedin.com/in/rialarifin/" target="_blank" rel="noopener">LinkedIn</a></li>
          <li><a href="https://www.researchgate.net/profile/Rial-Rajagukguk-2" target="_blank" rel="noopener">ResearchGate</a></li>
        </ul>
      </div>
    </div>
    <div class="foot-bottom">
      <span>© <span id="yearNow"></span> Rial Arifin Rajagukguk</span>
      <button id="toTop">Back to top</button>
    </div>
  </div>
</footer>

<script>
/* =========================================================
   PUBLICATIONS DATA
   To add a paper: copy one object and edit it.
   index: "SCIE" | "ESCI" | "KCI" | "Scopus" | "Proceedings"
   ========================================================= */
const ME = "Rial A. Rajagukguk";
const PUBS = [
  { year:2026, index:"SCIE", url:"https://doi.org/10.1038/s41598-026-64309-x",
    title:"Refining ammonia inventories through top-down inverse modelling in high-density swine farming regions",
    authors:["Chae-rin Lee","Se-yeon Lee","Ji-yeon Park",ME,"Jinseon Park","Yeonhoo Kim","Mijung Song","Beom-Keun Seo","Jongho Kim","Jinsik Kim","Hyung-Do Song","Chul Yoo","Se-woon Hong"],
    venue:"Scientific Reports", impact:"4.9" },
  { year:2026, index:"SCIE", url:"https://doi.org/10.4081/jae.2026.2096",
    title:"Estimating Indoor Heat Stress in Livestock Facilities Using High-Resolution Geo-KOMPSAT-2A Satellite Data",
    authors:[ME,"Jinseon Park","Heejou Kim","Chae-rin Lee","Se-yeon Lee","Ji-yeon Park","Taehwan Ha","Se-woon Hong"],
    venue:"Journal of Agricultural Engineering", impact:"3.1" },
  { year:2026, index:"Scopus", url:"https://www.espublisher.com/journals/articledetails/2171",
    title:"Feature Selection and Interpretability in Satellite-Based Solar Irradiance Estimation: Optimizing GEO-KOMPSAT-2A Multispectral Inputs for Tropical Environments",
    authors:[ME,"Rezi Delfianti","Se-Woon Hong","Indra Ardhanayudha Aditya","Arief Heru Kuncoro","Sudirman Palaloi","Nur Aryanto Aryono","La Ode Muhammad Abdul Wahid","Supratikno","Murbantan Tandirerung","Pranda M.P. Garniwa","Hyunjin Lee"],
    venue:"Engineered Science", impact:"7.09" },
  { year:2026, index:"KCI", url:"https://www.korseaj.org/selectArticleInfo.do?article_a_no=HGNHB8_2026_v45_1&ano=HGNHB8_2026_v45_1",
    title:"Field Evaluation of Human Exposure to Pesticides and Comparison with Exposure Assessment Models: Drone and Wide-area Sprayer Applications",
    authors:["Se-yeon Lee","Ji-yeon Park","Jinseon Park","Chae-rin Lee",ME,"Youngho Kang","Hyun Ho Noh","Se-woon Hong"],
    venue:"Agricultural and Environmental Sciences", impact:"3.3" },
  { year:2026, index:"SCIE", url:"https://www.sciencedirect.com/science/article/pii/S2352484726001095",
    title:"Solar Energy Estimation in Tropical Environments: A Novel Framework for Integrating Satellite and Sky Imager Data",
    authors:["I. A. Aditya","M. Soleh","H. Lee","P. M.P. Garniwa","M. F.B. Suhaimi","S.-W. Hong",ME],
    venue:"Energy Reports", impact:"6.6" },

  { year:2025, index:"SCIE", url:"https://www.nature.com/articles/s41598-025-31719-2",
    title:"Dynamic Solar Irradiance Estimation for Vehicle Thermal Management Using a Multi-Modal Machine Learning Framework",
    authors:[ME,"Hoseong Lee","Hyunjin Lee"], venue:"Scientific Reports", impact:"4.9" },
  { year:2025, index:"Scopus", url:"https://www.sciencedirect.com/science/article/pii/S2772375525007701",
    title:"Deep Learning for Visual Animal Monitoring (Detection, Tracking, Pose Estimation, and Behavior Classification): A Comprehensive Review",
    authors:[ME,"Se-yeon Lee","Ji-yeon Park","Kehinde FavourDaniel","Chae-rin Lee","ZhengChencDongLiu","TomásNorton","Jinseon Park","Se-woon Hong"],
    venue:"Smart Agricultural Technology", impact:"7.1" },
  { year:2025, index:"SCIE", url:"https://www.nature.com/articles/s41598-025-91158-x",
    title:"Application of Explainable Machine Learning for Estimating Direct and Diffuse Components of Solar Irradiance",
    authors:[ME,"Hyunjin Lee"], venue:"Scientific Reports", impact:"4.9" },

  { year:2024, index:"SCIE", url:"https://doi.org/10.1016/j.buildenv.2024.112429",
    title:"Sky-Image-Based Sun-Blocking Index and PredRNN++ for Accurate Short-Term Solar Irradiance Forecasting",
    authors:[ME,"Hyunjin Lee"], venue:"Building and Environment", impact:"8.4" },
  { year:2024, index:"Proceedings", url:"https://ieeexplore.ieee.org/document/10667941",
    title:"Estimating Irradiance through Satellite-Driven Deep Learning Models",
    authors:["Indra A. Aditya","Pranda M. Putra",ME,"Yessy Asri"],
    venue:"International Seminar on Intelligent Technology and Its Applications (ISITIA)" },

  { year:2023, index:"KCI", url:"https://www.ksesjournal.co.kr/articles/xml/qVn9/",
    title:"Enhancing the Performance of Solar Radiation Decomposition Models Using Deep Learning",
    authors:[ME,"Hyunjin Lee"], venue:"Journal of the Korean Solar Energy Society", impact:"0.46" },
  { year:2023, index:"SCIE", url:"https://doi.org/10.1016/j.solener.2023.01.037",
    title:"Intra-day Forecast of Global Horizontal Irradiance Using Optical Flow Method and Long Short-Term Memory Model",
    authors:["Pranda M. Putra",ME,"R. Kamil","Hyunjin Lee"], venue:"Solar Energy", impact:"7.9" },

  { year:2022, index:"SCIE", url:"https://doi.org/10.1016/j.buildenv.2022.109481",
    title:"Sun Blocking Index (SBI) from Sky Image to Estimate Solar Irradiance",
    authors:[ME,"Won-Ki Choi","Hyunjin Lee"], venue:"Building and Environment", impact:"8.4" },

  { year:2021, index:"SCIE", url:"https://www.mdpi.com/2076-3417/11/11/5049",
    title:"A Deep Learning Model to Forecast Solar Irradiance Using a Sky Camera",
    authors:[ME,"R. Kamil","Hyunjin Lee"], venue:"Applied Sciences", impact:"2.9" },

  { year:2020, index:"SCIE", url:"https://www.mdpi.com/1996-1073/13/24/6623",
    title:"A Review on Deep Learning Models for Forecasting Time Series Data of Solar Irradiance and Photovoltaic Power",
    authors:[ME,"Raden A. A. Ramadhan","Hyunjin Lee"], venue:"Energies", impact:"3.9" },
];

/* ---------- publication filters ---------- */
const INDEXES = ["SCIE","ESCI","KCI","Scopus"];
const state = { year:"all", index:"all", q:"", first:false };
const years = [...new Set(PUBS.map(p=>p.year))].sort((a,b)=>b-a);
const esc = s => String(s).replace(/[&<>"]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));

function matches(p, ignore){
  if (ignore!=="year" && state.year!=="all" && p.year!==state.year) return false;
  if (ignore!=="index" && state.index!=="all" && p.index!==state.index) return false;
  if (state.first && p.authors[0]!==ME) return false;
  if (state.q){
    const hay = (p.title+" "+p.venue+" "+p.authors.join(" ")).toLowerCase();
    if (!hay.includes(state.q)) return false;
  }
  return true;
}

function chip(label, value, key, count){
  const on = state[key]===value;
  return `<button class="chip" aria-pressed="${on}" data-key="${key}" data-value="${value}" ${count===0 && !on ? "disabled":""}>${label}<span class="n">${count}</span></button>`;
}

function renderChips(){
  const yCount = y => PUBS.filter(p => matches(p,"year") && (y==="all" || p.year===y)).length;
  const iCount = i => PUBS.filter(p => matches(p,"index") && (i==="all" || p.index===i)).length;
  document.getElementById("yearChips").innerHTML =
    chip("All","all","year",yCount("all")) + years.map(y=>chip(y,y,"year",yCount(y))).join("");
  document.getElementById("indexChips").innerHTML =
    chip("All","all","index",iCount("all")) + INDEXES.map(i=>chip(i,i,"index",iCount(i))).join("");
}

function renderPubs(){
  const list = PUBS.filter(p=>matches(p));
  const filtered = state.year!=="all" || state.index!=="all" || state.q || state.first;
  document.getElementById("resultCount").innerHTML =
    `Showing ${list.length} of ${PUBS.length} papers` + (filtered ? `<button id="clearF">Clear filters</button>` : "");
  const out = document.getElementById("pubList");
  if (!list.length){
    const what = state.index!=="all" ? `${state.index} papers` : "papers";
    out.innerHTML = `<div class="empty"><b>No ${what} match these filters</b>Choose another year or index, or clear the filters to see every paper.</div>`;
    return;
  }
  out.innerHTML = years.filter(y=>list.some(p=>p.year===y)).map(y=>`
    <div class="pub-year">
      <div class="yr">${y}</div>
      <div>${list.filter(p=>p.year===y).map(p=>`
        <article class="pub">
          <h3 class="pub-title"><a href="${esc(p.url)}" target="_blank" rel="noopener">${esc(p.title)}</a></h3>
          <p class="pub-authors">${p.authors.map(a=> a===ME ? `<span class="me">${esc(a)}</span>` : esc(a)).join(", ")}</p>
          <div class="pub-meta"><span class="badge ${p.index}">${p.index}</span><span>${esc(p.venue)}</span>${p.impact?`<span>IF ${p.impact}</span>`:""}</div>
        </article>`).join("")}
      </div>
    </div>`).join("");
}
function refresh(){ renderChips(); renderPubs(); }

document.addEventListener("click", e=>{
  const c = e.target.closest(".chip");
  if (c){
    const key=c.dataset.key, v=c.dataset.value;
    state[key] = (v==="all") ? "all" : (key==="year" ? Number(v) : v);
    refresh();
  }
  if (e.target.id==="clearF"){
    Object.assign(state,{year:"all",index:"all",q:"",first:false});
    document.getElementById("pubSearch").value="";
    document.getElementById("firstOnly").checked=false;
    refresh();
  }
  const j = e.target.closest("[data-jump]");
  if (j){ e.preventDefault(); document.getElementById(j.dataset.jump).scrollIntoView({behavior:"smooth"}); }
  const f = e.target.closest("[data-first]");
  if (f){ state.first=true; document.getElementById("firstOnly").checked=true; refresh(); }
});
document.getElementById("pubSearch").addEventListener("input", e=>{ state.q=e.target.value.trim().toLowerCase(); refresh(); });
document.getElementById("firstOnly").addEventListener("change", e=>{ state.first=e.target.checked; refresh(); });

document.getElementById("factPubs").textContent = PUBS.length;
document.getElementById("factFirst").textContent = PUBS.filter(p=>p.authors[0]===ME).length;

/* ---------- page routing (one page per menu) ---------- */
const PAGES = ["home","background","publications","projects","awards","conferences"];
const ALIASES = { education:"background", experience:"background" };
const tabs = document.getElementById("tabs");
const menuBtn = document.getElementById("menuBtn");

function show(){
  let name = location.hash.replace("#","");
  if (ALIASES[name]) name = ALIASES[name];
  const page = PAGES.includes(name) ? name : "home";
  document.querySelectorAll(".view").forEach(v=>v.classList.toggle("active", v.id==="view-"+page));
  tabs.querySelectorAll("a").forEach(a=>{
    if (a.getAttribute("href")==="#"+page) a.setAttribute("aria-current","page"); else a.removeAttribute("aria-current");
  });
  const t = document.getElementById("view-"+page).dataset.title;
  document.title = page==="home" ? "Rial Arifin Rajagukguk, PhD" : `${t} | Rial Arifin Rajagukguk`;
  tabs.classList.remove("open"); menuBtn.setAttribute("aria-expanded","false");
  window.scrollTo(0,0);
}
window.addEventListener("hashchange", show);
menuBtn.addEventListener("click", ()=>{
  const open = tabs.classList.toggle("open");
  menuBtn.setAttribute("aria-expanded", open);
});
document.getElementById("toTop").addEventListener("click", ()=>window.scrollTo({top:0,behavior:"smooth"}));
document.getElementById("yearNow").textContent = new Date().getFullYear();

/* ---------- theme toggle ---------- */
const root = document.documentElement;
try { const saved = localStorage.getItem("theme"); if (saved) root.dataset.theme = saved; } catch(e){}
document.getElementById("themeBtn").addEventListener("click", ()=>{
  const dark = root.dataset.theme ? root.dataset.theme==="dark" : matchMedia("(prefers-color-scheme: dark)").matches;
  root.dataset.theme = dark ? "light" : "dark";
  try { localStorage.setItem("theme", root.dataset.theme); } catch(e){}
});

/* ---------- live sun position over Gwangju (KST) ---------- */
(function sunNow(){
  const dome = document.getElementById("dome");
  const path = document.getElementById("sunPath");
  const sun  = document.getElementById("sun");
  const cap  = document.getElementById("domeCaption");
  const kst = new Date(new Date().toLocaleString("en-US",{timeZone:"Asia/Seoul"}));
  const h = kst.getHours() + kst.getMinutes()/60;
  const rise = 6.5, set = 18.5;
  const len = path.getTotalLength();
  const time = kst.toLocaleTimeString("en-GB",{hour:"2-digit",minute:"2-digit"});
  if (h < rise || h > set){
    dome.classList.add("night");
    sun.style.opacity = 0;
    cap.innerHTML = `<strong>${time} KST</strong> in Gwangju. The sun is below the horizon.`;
    return;
  }
  const target = (h - rise) / (set - rise);
  const reduce = matchMedia("(prefers-reduced-motion: reduce)").matches;
  const place = f => { const pt = path.getPointAtLength(f*len); sun.setAttribute("transform",`translate(${pt.x} ${pt.y})`); };
  cap.innerHTML = `<strong>${time} KST</strong> in Gwangju. The sun is ${Math.round(target*100)}% of the way across today’s sky.`;
  if (reduce){ place(target); return; }
  const start = performance.now(), dur = 1800;
  (function step(t){
    const k = Math.min(1,(t-start)/dur), e = 1-Math.pow(1-k,3);
    place(target*e);
    if (k<1) requestAnimationFrame(step);
  })(start);
})();

refresh();
show();
</script>
</body>
</html>
