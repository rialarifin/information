<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Rial Arifin Rajagukguk, PhD</title>
<meta name="description" content="Rial Arifin Rajagukguk, PhD — Founder & CEO of SATENSO and Academic Research Professor at Chonnam National University. AI, remote sensing, heat transfer, CFD, and model predictive control for solar energy and thermal environments.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,400;12..96,600;12..96,800&family=Figtree:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  /* Palette: deep ocean navy + teal (sky / satellite) + solar amber → sunset coral (sun / energy) on warm sand paper */
  :root{
    --paper:#fbf8f3;
    --haze:#f3eee6;
    --haze-2:#e9e1d4;
    --card:#ffffff;
    --ink:#0c1d2e;
    --ink-dim:#4a5a6b;
    --ink-faint:#8a96a3;
    --sky:#0f7c90;
    --sky-deep:#0b4f6c;
    --sun:#f59e0b;
    --sun-ink:#a35600;
    --coral:#f0644a;
    --grad:linear-gradient(120deg,#f59e0b 0%,#f0644a 100%);
    --grad-sky:linear-gradient(135deg,#0b4f6c 0%,#0f7c90 55%,#2fb5a8 100%);
    --line:rgba(12,29,46,.10);
    --line-strong:rgba(12,29,46,.2);
    --shadow:0 24px 50px -30px rgba(12,29,46,.38);
    --display:'Bricolage Grotesque', 'Segoe UI', system-ui, sans-serif;
    --body:'Figtree', 'Segoe UI', system-ui, -apple-system, sans-serif;
    color-scheme: light;
  }
  @media (prefers-color-scheme: dark){
    :root:not([data-theme="light"]){
      --paper:#0a1622; --haze:#112233; --haze-2:#18304a; --card:#0f1e2e;
      --ink:#eaf1f7; --ink-dim:#a6b6c6; --ink-faint:#6f8396;
      --sky:#4fc3d4; --sky-deep:#8ad8e4; --sun:#fbbf24; --sun-ink:#fcd07a; --coral:#ff8a70;
      --line:rgba(234,241,247,.10); --line-strong:rgba(234,241,247,.2);
      --shadow:0 24px 50px -30px rgba(0,0,0,.75);
      color-scheme: dark;
    }
  }
  :root[data-theme="dark"]{
    --paper:#0a1622; --haze:#112233; --haze-2:#18304a; --card:#0f1e2e;
    --ink:#eaf1f7; --ink-dim:#a6b6c6; --ink-faint:#6f8396;
    --sky:#4fc3d4; --sky-deep:#8ad8e4; --sun:#fbbf24; --sun-ink:#fcd07a; --coral:#ff8a70;
    --line:rgba(234,241,247,.10); --line-strong:rgba(234,241,247,.2);
    --shadow:0 24px 50px -30px rgba(0,0,0,.75);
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
    overflow-x:hidden;
  }
  body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:60;background:var(--paper)}
  a{color:var(--sky);text-decoration:none}
  a:hover{text-decoration:underline;text-underline-offset:3px}
  :focus-visible{outline:2px solid var(--sun);outline-offset:3px;border-radius:6px}
  ::selection{background:rgba(245,158,11,.3)}
  img{max-width:100%}
  .grad-text{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}

  .wrap{width:100%;max-width:1080px;margin:0 auto;padding:0 28px;position:relative}

  /* ---------- header ---------- */
  header{
    position:sticky; top:env(safe-area-inset-top,0px); z-index:50;
    background:color-mix(in srgb, var(--paper) 85%, transparent);
    backdrop-filter:blur(14px); -webkit-backdrop-filter:blur(14px);
    border-bottom:1px solid var(--line);
  }
  .bar{display:flex;align-items:center;justify-content:space-between;gap:20px;height:64px}
  .brand{display:flex;align-items:center;gap:10px;font-family:var(--display);font-weight:600;font-size:17px;color:var(--ink)}
  .brand:hover{text-decoration:none}
  .brand .mini-sun{transform-box:fill-box;transform-origin:center;animation:pulse 3.2s ease-in-out infinite}
  .tabs{display:flex;gap:4px}
  .tabs a{
    color:var(--ink-dim);font-size:14.5px;font-weight:500;padding:8px 12px;border-radius:999px;
    transition:background .15s,color .15s;
  }
  .tabs a:hover{text-decoration:none;color:var(--ink);background:var(--haze)}
  .tabs a[aria-current="page"]{color:#fff;background:var(--grad-sky)}
  .bar-actions{display:flex;align-items:center;gap:6px}
  .icon-btn{
    width:38px;height:38px;border-radius:50%;border:1px solid var(--line-strong);background:transparent;
    color:var(--ink);display:grid;place-items:center;cursor:pointer;
  }
  .icon-btn:hover{background:var(--haze)}
  .menu-btn{display:none}

  /* ---------- views ---------- */
  main{flex:1}
  .view{display:none;padding:64px 0 88px;position:relative}
  .view.active{display:block;animation:enter .5s ease both}
  @keyframes enter{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:none}}

  .page-title{font-family:var(--display);font-weight:800;font-size:clamp(36px,6vw,60px);line-height:1.02;letter-spacing:-.025em;margin-bottom:14px}
  .page-title::after{content:"";display:block;width:72px;height:5px;border-radius:5px;background:var(--grad);margin-top:18px}
  .page-intro{color:var(--ink-dim);font-size:17px;max-width:60ch;margin-bottom:48px}
  .eyebrow{font-size:12.5px;font-weight:600;letter-spacing:.14em;text-transform:uppercase;color:var(--sky);margin-bottom:14px;display:flex;align-items:center;gap:10px}
  .eyebrow::before{content:"";width:22px;height:2px;background:var(--grad);border-radius:2px}

  /* scroll reveal */
  .reveal{opacity:0;transform:translateY(22px);transition:opacity .7s ease, transform .7s ease}
  .reveal.in{opacity:1;transform:none}

  /* ---------- home: aurora background ---------- */
  .aurora{position:absolute;inset:0 0 auto 0;height:760px;overflow:hidden;pointer-events:none;z-index:0}
  .aurora i{position:absolute;border-radius:50%;filter:blur(70px);opacity:.45}
  .aurora i:nth-child(1){width:420px;height:420px;background:#f59e0b;top:-120px;right:6%;animation:float1 16s ease-in-out infinite}
  .aurora i:nth-child(2){width:360px;height:360px;background:#f0644a;top:180px;right:28%;opacity:.25;animation:float2 19s ease-in-out infinite}
  .aurora i:nth-child(3){width:480px;height:480px;background:#2fb5a8;top:-160px;left:-120px;opacity:.28;animation:float2 22s ease-in-out infinite reverse}
  .aurora::after{content:"";position:absolute;inset:0;
    background-image:radial-gradient(var(--line-strong) 1px, transparent 1px);background-size:26px 26px;
    -webkit-mask-image:linear-gradient(to bottom, rgba(0,0,0,.5), transparent 80%);mask-image:linear-gradient(to bottom, rgba(0,0,0,.5), transparent 80%)}
  @keyframes float1{0%,100%{transform:translate(0,0)}50%{transform:translate(-60px,50px)}}
  @keyframes float2{0%,100%{transform:translate(0,0)}50%{transform:translate(70px,-40px)}}
  #view-home .wrap{z-index:1}

  /* ---------- home: hero ---------- */
  .hero{display:grid;grid-template-columns:1.1fr .9fr;gap:56px;align-items:center}
  .hero h1{font-family:var(--display);font-weight:800;font-size:clamp(42px,7vw,76px);line-height:.98;letter-spacing:-.03em;margin-bottom:22px}
  .roles{display:flex;flex-wrap:wrap;gap:10px;margin-bottom:24px}
  .role{display:inline-flex;align-items:center;gap:9px;font-size:14.5px;font-weight:500;padding:7px 14px;border-radius:999px;
    background:var(--card);border:1px solid var(--line-strong);color:var(--ink-dim)}
  .role b{color:var(--ink);font-weight:600}
  a.role:hover{text-decoration:none;border-color:var(--sun)}
  .role.ceo{border-color:transparent;background:
    linear-gradient(var(--card),var(--card)) padding-box, var(--grad) border-box;border:1.5px solid transparent}
  .live{width:8px;height:8px;border-radius:50%;background:var(--sun);box-shadow:0 0 0 0 rgba(245,158,11,.6);animation:ping 2s infinite}
  @keyframes ping{0%{box-shadow:0 0 0 0 rgba(245,158,11,.55)}80%,100%{box-shadow:0 0 0 9px rgba(245,158,11,0)}}
  .lede{font-size:18.5px;color:var(--ink-dim);max-width:48ch;margin-bottom:30px}
  .links{display:flex;flex-wrap:wrap;gap:10px}
  .btn{
    display:inline-flex;align-items:center;gap:8px;padding:10px 18px;border-radius:999px;
    border:1px solid var(--line-strong);color:var(--ink);font-weight:500;font-size:14.5px;background:color-mix(in srgb,var(--card) 70%,transparent);
    transition:border-color .15s,background .15s,transform .15s;
  }
  .btn:hover{text-decoration:none;border-color:var(--sky);background:var(--haze);transform:translateY(-1px)}
  .btn.primary{background:var(--grad);color:#fff;border-color:transparent;box-shadow:0 12px 26px -12px rgba(240,100,74,.7)}
  .btn.primary:hover{background:var(--grad);filter:brightness(1.05);color:#fff}

  /* sky dome: the signature element */
  .dome{position:relative;width:100%;max-width:400px;margin-left:auto;aspect-ratio:1}
  .dome-sky{
    position:absolute;inset:0;border-radius:50%;overflow:hidden;
    background:radial-gradient(circle at 50% 45%, #d6eef6 0%, #8ccbe0 50%, #2f8fb0 100%);
    box-shadow:var(--shadow), inset 0 0 0 1px rgba(255,255,255,.4), 0 0 80px -10px rgba(245,158,11,.35);
    transition:background 1s;
  }
  .dome.night .dome-sky{background:radial-gradient(circle at 50% 50%, #26405a 0%, #142a40 60%, #0a1828 100%);box-shadow:var(--shadow)}
  .dome-sky img{position:absolute;inset:14%;width:72%;height:72%;object-fit:cover;border-radius:50%;
    border:3px solid rgba(255,255,255,.8);z-index:2}
  .cloud{position:absolute;z-index:1;width:90px;height:28px;border-radius:28px;background:rgba(255,255,255,.85);left:-30%;
    animation:drift linear infinite}
  .cloud::before,.cloud::after{content:"";position:absolute;background:inherit;border-radius:50%}
  .cloud::before{width:42px;height:42px;top:-20px;left:14px}
  .cloud::after{width:30px;height:30px;top:-13px;left:46px}
  .cloud.c1{top:9%;animation-duration:26s}
  .cloud.c2{top:80%;transform:scale(.8);animation-duration:34s;animation-delay:-14s}
  .cloud.c3{top:46%;transform:scale(.6);animation-duration:40s;animation-delay:-28s;opacity:.7}
  @keyframes drift{from{left:-30%}to{left:115%}}
  .dome.night .cloud{background:rgba(180,200,220,.18)}
  .stars{position:absolute;inset:0;z-index:1;opacity:0;transition:opacity 1s;
    background-image:radial-gradient(1.5px 1.5px at 20% 30%,#fff,transparent),radial-gradient(1px 1px at 70% 20%,#fff,transparent),
    radial-gradient(1.5px 1.5px at 85% 60%,#fff,transparent),radial-gradient(1px 1px at 30% 85%,#fff,transparent),
    radial-gradient(1px 1px at 55% 8%,#fff,transparent),radial-gradient(1.5px 1.5px at 10% 60%,#fff,transparent)}
  .dome.night .stars{opacity:1;animation:twinkle 3s ease-in-out infinite}
  @keyframes twinkle{50%{opacity:.5}}
  .dome svg{position:absolute;inset:0;width:100%;height:100%;overflow:visible;z-index:3}
  .rays{transform-box:fill-box;transform-origin:center;animation:spin 18s linear infinite}
  .glow{transform-box:fill-box;transform-origin:center;animation:pulse 3s ease-in-out infinite}
  .orbit{transform-box:view-box;transform-origin:200px 200px;animation:spin 28s linear infinite}
  .orbit .sat{transform-box:fill-box;transform-origin:center;animation:spin 28s linear infinite reverse}
  @keyframes spin{to{transform:rotate(360deg)}}
  @keyframes pulse{0%,100%{transform:scale(1);opacity:.4}50%{transform:scale(1.25);opacity:.15}}
  .dome-caption{margin-top:26px;text-align:center;font-size:13.5px;color:var(--ink-faint)}
  .dome-caption strong{color:var(--ink-dim);font-weight:600}

  /* topic marquee */
  .marquee{margin-top:72px;border-block:1px solid var(--line);overflow:hidden;padding:16px 0;
    -webkit-mask-image:linear-gradient(90deg,transparent,#000 10%,#000 90%,transparent);mask-image:linear-gradient(90deg,transparent,#000 10%,#000 90%,transparent)}
  .marquee-track{display:flex;gap:40px;width:max-content;animation:scroll 38s linear infinite}
  .marquee:hover .marquee-track{animation-play-state:paused}
  .marquee span{font-family:var(--display);font-size:22px;font-weight:600;color:var(--ink-dim);white-space:nowrap;display:flex;align-items:center;gap:40px}
  .marquee span::after{content:"";width:9px;height:9px;border-radius:50%;background:var(--grad)}
  @keyframes scroll{to{transform:translateX(-50%)}}

  /* about + venture */
  .about-grid{display:grid;grid-template-columns:1fr 1fr;gap:48px;margin-top:72px;align-items:start}
  .about-grid p{color:var(--ink-dim);margin-bottom:14px;font-size:16.5px}
  .about-grid strong{color:var(--ink);font-weight:600}

  .venture{position:relative;overflow:hidden;border-radius:24px;padding:30px;color:#e9f3f8;
    background:radial-gradient(120% 90% at 100% 0%, rgba(245,158,11,.35), transparent 55%), linear-gradient(150deg,#08263a 0%,#0b4f6c 60%,#0f7c90 100%);
    box-shadow:0 30px 60px -30px rgba(11,79,108,.8)}
  .venture::before{content:"";position:absolute;inset:0;
    background-image:radial-gradient(rgba(255,255,255,.14) 1px, transparent 1px);background-size:18px 18px;opacity:.6}
  .venture::after{content:"";position:absolute;left:0;right:0;height:60px;top:-60px;
    background:linear-gradient(to bottom,transparent,rgba(124,229,214,.22),transparent);animation:scan 5s ease-in-out infinite}
  @keyframes scan{0%{top:-60px}60%,100%{top:110%}}
  .venture > *{position:relative;z-index:1}
  .venture .v-top{display:flex;justify-content:space-between;align-items:flex-start;gap:12px}
  .venture .v-label{font-size:12.5px;font-weight:600;letter-spacing:.14em;text-transform:uppercase;color:#9fd8e4}
  .venture h3{font-family:var(--display);font-weight:800;font-size:40px;letter-spacing:.02em;line-height:1;margin:10px 0 6px;color:#fff}
  .venture .v-role{display:inline-block;font-size:13.5px;font-weight:600;padding:4px 12px;border-radius:999px;background:var(--grad);color:#fff;margin-bottom:16px}
  .venture p{color:#cfe3ec;font-size:15.5px;margin-bottom:18px}
  .v-steps{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:22px}
  .v-steps span{font-size:12.5px;font-weight:600;letter-spacing:.1em;padding:5px 12px;border-radius:999px;border:1px solid rgba(255,255,255,.25);color:#fff}
  .venture .btn{background:#fff;color:#0b2c40;border-color:#fff}
  .venture .btn:hover{background:#fff3dc;border-color:#fff3dc}
  .v-orbit{width:74px;height:74px;flex:none}
  .v-orbit .o{transform-box:view-box;transform-origin:37px 37px;animation:spin 9s linear infinite}

  /* research flow illustration */
  .flow{margin-top:88px}
  .flow h2{font-family:var(--display);font-size:clamp(26px,3.4vw,34px);font-weight:600;letter-spacing:-.01em;line-height:1.2;max-width:28ch;margin-bottom:36px}
  .flow-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:18px;position:relative}
  .flow-grid::before{content:"";position:absolute;top:44px;left:8%;right:8%;height:2px;z-index:0;
    background:repeating-linear-gradient(90deg,var(--sun) 0 8px,transparent 8px 16px);background-size:32px 2px;animation:flowline 1.2s linear infinite;opacity:.7}
  @keyframes flowline{to{background-position:32px 0}}
  .step{position:relative;z-index:1;background:var(--card);border:1px solid var(--line);border-radius:20px;padding:22px;transition:transform .25s, box-shadow .25s, border-color .25s}
  .step:hover{transform:translateY(-4px);box-shadow:var(--shadow);border-color:var(--sun)}
  .step .ic{width:46px;height:46px;border-radius:14px;display:grid;place-items:center;background:var(--grad-sky);color:#fff;margin-bottom:16px}
  .step:nth-child(2) .ic{background:linear-gradient(135deg,#0f7c90,#2fb5a8)}
  .step:nth-child(3) .ic{background:var(--grad)}
  .step:nth-child(4) .ic{background:linear-gradient(135deg,#f0644a,#c2410c)}
  .step .no{font-size:12.5px;font-weight:600;color:var(--ink-faint);letter-spacing:.1em}
  .step h3{font-family:var(--display);font-size:20px;font-weight:600;margin:2px 0 6px}
  .step p{font-size:14.5px;color:var(--ink-dim)}
  .curve{stroke-dasharray:60;stroke-dashoffset:60;animation:draw 2.4s ease-in-out infinite}
  @keyframes draw{0%{stroke-dashoffset:60}60%,100%{stroke-dashoffset:0}}
  .node{animation:blink 1.8s ease-in-out infinite}
  .node:nth-of-type(2){animation-delay:.3s}.node:nth-of-type(3){animation-delay:.6s}.node:nth-of-type(4){animation-delay:.9s}
  @keyframes blink{50%{opacity:.35}}

  .facts{display:grid;grid-template-columns:repeat(4,1fr);gap:0;margin-top:64px;border:1px solid var(--line);border-radius:22px;overflow:hidden;background:var(--card)}
  .fact{padding:26px 26px;border-right:1px solid var(--line);position:relative}
  .fact:last-child{border-right:none}
  .fact::before{content:"";position:absolute;left:26px;top:0;width:36px;height:3px;background:var(--grad);border-radius:0 0 3px 3px}
  .fact b{display:block;font-family:var(--display);font-size:44px;font-weight:800;line-height:1;color:var(--sky-deep);margin-bottom:4px}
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
  .timeline{position:relative;max-width:780px}
  .t-item{display:grid;grid-template-columns:150px 1fr;gap:28px;padding:28px 0;border-top:1px solid var(--line)}
  .t-item:first-child{border-top:none;padding-top:0}
  .t-date{font-weight:600;color:var(--sky);font-size:14.5px;padding-top:3px}
  .t-item.now .t-date{color:var(--sun-ink)}
  .t-item.now .t-date::after{content:"";display:inline-block;width:8px;height:8px;border-radius:50%;background:var(--sun);margin-left:8px;vertical-align:middle;animation:ping 2s infinite}
  .t-item h3{font-family:var(--display);font-size:21px;font-weight:600;line-height:1.25;margin-bottom:4px}
  .t-org{color:var(--ink-dim);font-size:15px;margin-bottom:10px}
  .t-org a{color:var(--ink-dim);text-decoration:underline;text-decoration-color:var(--line-strong);text-underline-offset:3px}
  .t-item.founder{background:linear-gradient(90deg,rgba(245,158,11,.10),transparent 70%);border-radius:16px;padding:22px 20px;margin:0 -20px 8px;border-top:none}
  .t-item.founder + .t-item{border-top:none}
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
  .chip[aria-pressed="true"]{background:var(--grad-sky);border-color:transparent;color:#fff}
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
  .pub-year .yr{font-family:var(--display);font-weight:800;font-size:34px;line-height:1;position:sticky;top:200px;align-self:start;
    background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}
  .pub{padding:12px 14px 14px;margin:0 -14px 8px;border-radius:14px;transition:background .2s;animation:enter .4s ease both}
  .pub:hover{background:var(--haze)}
  .pub:last-child{margin-bottom:0}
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
  .badge.new{color:#fff;background:var(--grad);border-color:transparent}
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
  .project{border:1px solid var(--line);border-radius:22px;padding:26px;background:var(--card);transition:transform .25s, box-shadow .25s}
  .project:hover{transform:translateY(-4px);box-shadow:var(--shadow)}
  .project.ongoing{border:1.5px solid transparent;background:linear-gradient(var(--card),var(--card)) padding-box, var(--grad) border-box}
  .project .when{font-size:13.5px;font-weight:600;color:var(--sky);margin-bottom:12px}
  .project.ongoing .when{color:var(--sun-ink)}
  .project h3{font-family:var(--display);font-size:20px;font-weight:600;line-height:1.25;margin-bottom:4px}
  .project .where{font-size:14px;color:var(--ink-faint);margin-bottom:14px}
  .project ul{padding-left:18px;color:var(--ink-dim);font-size:15px}
  .project li::marker{color:var(--sun)}

  /* ---------- awards ---------- */
  .awards{display:grid;gap:20px;max-width:840px}
  .award{display:grid;grid-template-columns:64px 1fr;gap:22px;align-items:start;padding:26px;border-radius:22px;border:1px solid var(--line);background:var(--card);transition:transform .25s, box-shadow .25s}
  .award:hover{transform:translateY(-3px);box-shadow:var(--shadow)}
  .award.latest{border:1.5px solid transparent;background:linear-gradient(var(--card),var(--card)) padding-box, var(--grad) border-box}
  .award .ico{width:64px;height:64px;border-radius:50%;display:grid;place-items:center;background:var(--grad);color:#fff;box-shadow:0 12px 24px -12px rgba(240,100,74,.7)}
  .award.patent .ico{background:var(--grad-sky);box-shadow:0 12px 24px -12px rgba(11,79,108,.7)}
  .award .kind{font-size:13.5px;font-weight:600;color:var(--sky);margin-bottom:2px;display:flex;gap:8px;align-items:center}
  .award h3{font-family:var(--display);font-size:21px;font-weight:600;line-height:1.3;margin-bottom:6px}
  .award p{color:var(--ink-dim);font-size:15px}

  /* ---------- conferences ---------- */
  .confs{max-width:840px}
  .conf{padding:28px 0;border-top:1px solid var(--line)}
  .conf:first-child{border-top:none;padding-top:0}
  .conf .when{font-size:14px;font-weight:600;color:var(--sky);margin-bottom:6px}
  .conf h3{font-family:var(--display);font-size:21px;font-weight:600;line-height:1.3;margin-bottom:4px}
  .conf h3 a{color:var(--ink)}
  .conf .place{color:var(--ink-faint);font-size:14.5px;margin-bottom:12px}
  .talk{background:var(--haze);border-left:3px solid var(--sun);border-radius:12px;padding:12px 16px;margin-top:8px;font-size:15px;color:var(--ink-dim)}

  /* ---------- footer ---------- */
  footer{background:linear-gradient(160deg,#08263a 0%,#0b4f6c 100%);color:#e8f1f7;margin-top:auto;position:relative}
  footer::before{content:"";position:absolute;top:0;left:0;right:0;height:3px;background:var(--grad)}
  :root[data-theme="dark"] footer{background:#061019}
  @media (prefers-color-scheme: dark){:root:not([data-theme="light"]) footer{background:#061019}}
  footer a{color:#e8f1f7}
  .foot{display:grid;grid-template-columns:1.4fr 1fr 1fr;gap:40px;padding:56px 0 36px}
  .foot h4{font-family:var(--display);font-size:15px;font-weight:600;margin-bottom:14px;color:#ffffff}
  .foot p{font-size:15px;color:#b7cfe0;max-width:38ch}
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
    .flow-grid{grid-template-columns:1fr 1fr}
    .flow-grid::before{display:none}
    .facts{grid-template-columns:1fr 1fr}
    .fact:nth-child(2){border-right:none}
    .fact:nth-child(-n+2){border-bottom:1px solid var(--line)}
  }
  @media (max-width: 760px){
    .wrap{padding:0 20px}
    .view{padding:40px 0 64px}
    .hero{grid-template-columns:1fr;gap:40px}
    .dome{max-width:260px;margin:30px auto 0}
    .about-grid{grid-template-columns:1fr;gap:28px;margin-top:56px}
    .flow-grid{grid-template-columns:1fr}
    .t-item{grid-template-columns:1fr;gap:6px}
    .t-item.founder{margin:0 -12px 8px;padding:18px 12px}
    .pub-year{grid-template-columns:1fr;gap:12px}
    .pub-year .yr{position:static;font-size:28px}
    .filters{position:static}
    .projects{grid-template-columns:1fr}
    .award{grid-template-columns:1fr;gap:14px}
    .foot{grid-template-columns:1fr;gap:28px}
    .marquee span{font-size:18px}
  }
  @media (max-width: 460px){
    .facts{grid-template-columns:1fr}
    .fact{border-right:none !important;border-bottom:1px solid var(--line)}
    .fact:last-child{border-bottom:none}
  }
  @media (prefers-reduced-motion: reduce){
    *,*::before,*::after{animation:none !important;transition:none !important}
    .reveal{opacity:1;transform:none}
    .cloud.c1{left:8%}.cloud.c2{left:60%}.cloud.c3{left:70%}
    .curve{stroke-dashoffset:0}
  }
</style>
</head>
<body>

<header>
  <div class="wrap bar">
    <a class="brand" href="#home" aria-label="Home">
      <svg width="26" height="26" viewBox="0 0 40 40" aria-hidden="true">
        <defs><linearGradient id="bg1" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#f59e0b"/><stop offset="1" stop-color="#f0644a"/></linearGradient></defs>
        <circle cx="20" cy="20" r="18" fill="none" stroke="currentColor" stroke-width="1.5" opacity=".35"/>
        <path d="M5 26 A16 16 0 0 1 35 26" fill="none" stroke="currentColor" stroke-width="1.5" stroke-dasharray="2 3" opacity=".5"/>
        <circle class="mini-sun" cx="27" cy="12" r="7" fill="#f59e0b" opacity=".35"/>
        <circle cx="27" cy="12" r="4" fill="url(#bg1)"/>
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
    <div class="aurora" aria-hidden="true"><i></i><i></i><i></i></div>
    <div class="wrap">
      <div class="hero">
        <div>
          <h1>Rial Arifin Rajagukguk, <span class="grad-text">PhD</span></h1>
          <div class="roles">
            <a class="role ceo" href="https://satenso.com" target="_blank" rel="noopener"><span class="live"></span><span><b>Founder &amp; CEO</b>, SATENSO</span></a>
            <span class="role"><span><b>Academic Research Professor</b>, Chonnam National University</span></span>
          </div>
          <p class="lede">My research brings together artificial intelligence, remote sensing, heat transfer, computational fluid dynamics, and model predictive control to predict and manage how solar energy and heat behave in vehicles, buildings, and livestock facilities.</p>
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
              <div class="stars"></div>
              <div class="cloud c1"></div><div class="cloud c2"></div><div class="cloud c3"></div>
              <img src="Rial.jpeg" alt="Portrait of Rial Arifin Rajagukguk" onerror="this.style.display='none'">
            </div>
            <svg viewBox="0 0 400 400" aria-hidden="true">
              <circle cx="200" cy="200" r="196" fill="none" stroke="rgba(255,255,255,.55)" stroke-width="1"/>
              <circle cx="200" cy="200" r="130" fill="none" stroke="rgba(255,255,255,.35)" stroke-width="1"/>
              <line x1="200" y1="8" x2="200" y2="62" stroke="rgba(255,255,255,.3)"/>
              <line x1="200" y1="338" x2="200" y2="392" stroke="rgba(255,255,255,.3)"/>
              <line x1="8" y1="200" x2="62" y2="200" stroke="rgba(255,255,255,.3)"/>
              <line x1="338" y1="200" x2="392" y2="200" stroke="rgba(255,255,255,.3)"/>
              <text x="200" y="26" text-anchor="middle" font-size="12" fill="rgba(255,255,255,.85)" font-family="Figtree, sans-serif">N</text>
              <text x="200" y="384" text-anchor="middle" font-size="12" fill="rgba(255,255,255,.85)" font-family="Figtree, sans-serif">S</text>
              <text x="378" y="204" text-anchor="middle" font-size="12" fill="rgba(255,255,255,.85)" font-family="Figtree, sans-serif">E</text>
              <text x="22" y="204" text-anchor="middle" font-size="12" fill="rgba(255,255,255,.85)" font-family="Figtree, sans-serif">W</text>
              <!-- satellite orbit -->
              <circle cx="200" cy="200" r="220" fill="none" stroke="var(--sky)" stroke-opacity=".35" stroke-width="1" stroke-dasharray="2 7"/>
              <g class="orbit">
                <g class="sat" transform="translate(200 -20)">
                  <g transform="translate(-22 -9)">
                    <rect x="0" y="5" width="13" height="8" rx="1.5" fill="#0f7c90"/>
                    <rect x="31" y="5" width="13" height="8" rx="1.5" fill="#0f7c90"/>
                    <line x1="13" y1="9" x2="31" y2="9" stroke="#8a96a3" stroke-width="1.5"/>
                    <rect x="16" y="2" width="12" height="14" rx="3" fill="#f59e0b"/>
                    <circle cx="22" cy="20" r="2" fill="#f0644a"/>
                  </g>
                </g>
              </g>
              <!-- sun path across the dome -->
              <path id="sunPath" d="M372 228 C 330 330, 70 330, 28 228" fill="none" stroke="#fff3d6" stroke-width="2" stroke-dasharray="3 6" opacity=".9"/>
              <g id="sun">
                <circle class="glow" r="30" fill="#ffd27a"/>
                <g class="rays" stroke="#ffe3a3" stroke-width="2.5" stroke-linecap="round">
                  <line x1="0" y1="-24" x2="0" y2="-19"/><line x1="0" y1="19" x2="0" y2="24"/>
                  <line x1="-24" y1="0" x2="-19" y2="0"/><line x1="19" y1="0" x2="24" y2="0"/>
                  <line x1="-17" y1="-17" x2="-13.5" y2="-13.5"/><line x1="13.5" y1="13.5" x2="17" y2="17"/>
                  <line x1="-17" y1="17" x2="-13.5" y2="13.5"/><line x1="13.5" y1="-13.5" x2="17" y2="-17"/>
                </g>
                <circle r="13" fill="#f5a623" stroke="#fff6e0" stroke-width="3"/>
              </g>
            </svg>
          </div>
          <p class="dome-caption" id="domeCaption">Sun over Gwangju right now</p>
        </div>
      </div>

      <div class="marquee" aria-hidden="true">
        <div class="marquee-track">
          <span>Artificial intelligence</span><span>Deep learning</span><span>Computer vision</span><span>Remote sensing</span>
          <span>Heat transfer</span><span>Computational fluid dynamics</span><span>Model predictive control</span><span>Solar energy</span>
          <span>Electric vehicles</span><span>Livestock environments</span>
          <span>Artificial intelligence</span><span>Deep learning</span><span>Computer vision</span><span>Remote sensing</span>
          <span>Heat transfer</span><span>Computational fluid dynamics</span><span>Model predictive control</span><span>Solar energy</span>
          <span>Electric vehicles</span><span>Livestock environments</span>
        </div>
      </div>

      <div class="about-grid">
        <div class="reveal">
          <div class="eyebrow">About</div>
          <p>My flagship project predicts solar irradiance by fusing sky‑camera and satellite imagery, feeding real‑time forecasts to <strong>electric vehicles in motion</strong> so they can manage energy ahead of the sun.</p>
          <p>Today I apply the same tools to <strong>livestock environments</strong>, from indoor heat stress estimated from satellites to safer, more welfare‑friendly animal transport. The goal stays the same: cut carbon emissions by making renewable energy and the climate easier to plan around.</p>
          <p>Through <strong>SATENSO</strong>, the company I founded, I take this research out of the lab and into the hands of energy and agriculture users across Southeast Asia.</p>
        </div>

        <div class="venture reveal">
          <div class="v-top">
            <div>
              <div class="v-label">My company</div>
              <h3>SATENSO</h3>
              <span class="v-role">Founder &amp; CEO</span>
            </div>
            <svg class="v-orbit" viewBox="0 0 74 74" aria-hidden="true">
              <circle cx="37" cy="37" r="30" fill="none" stroke="rgba(255,255,255,.3)" stroke-dasharray="2 4"/>
              <circle cx="37" cy="37" r="12" fill="#f59e0b"/><circle cx="37" cy="37" r="18" fill="#f59e0b" opacity=".25"/>
              <g class="o"><rect x="62" y="33" width="10" height="8" rx="2" fill="#7ce5d6"/></g>
            </svg>
          </div>
          <p>Satellite‑derived solar, weather, and heat‑stress data for locations across Southeast Asia: historical records, forecasts up to six hours ahead, PV energy reports, and low‑solar‑output warnings.</p>
          <div class="v-steps"><span>OBSERVE</span><span>ESTIMATE</span><span>PREDICT</span></div>
          <a class="btn" href="https://satenso.com" target="_blank" rel="noopener">Visit satenso.com
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" aria-hidden="true"><path d="M7 17 17 7M8 7h9v9"/></svg>
          </a>
        </div>
      </div>

      <div class="flow">
        <div class="eyebrow reveal">How the research works</div>
        <h2 class="reveal">From a picture of the sky to a forecast someone can act on.</h2>
        <div class="flow-grid">
          <div class="step reveal">
            <div class="ic"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><rect x="9" y="9" width="6" height="6" rx="1"/><path d="M3 6l4 4M17 14l4 4M7 10 3 14l4 4 4-4M17 14l4-4-4-4-4 4"/></svg></div>
            <div class="no">01</div><h3>Observe</h3>
            <p>Sky cameras and GEO‑KOMPSAT‑2A satellite images capture clouds as they form and move.</p>
          </div>
          <div class="step reveal">
            <div class="ic"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><path d="M5 6l7 6-7 6M12 12h7M5 6l14 6M5 18l14-6" opacity=".55"/><circle class="node" cx="5" cy="6" r="2.2" fill="currentColor"/><circle class="node" cx="5" cy="18" r="2.2" fill="currentColor"/><circle class="node" cx="12" cy="12" r="2.2" fill="currentColor"/><circle class="node" cx="19" cy="12" r="2.2" fill="currentColor"/></svg></div>
            <div class="no">02</div><h3>Estimate</h3>
            <p>Deep learning turns pixels into irradiance, cloud motion, and indoor heat stress.</p>
          </div>
          <div class="step reveal">
            <div class="ic"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M3 20h18" opacity=".5"/><path class="curve" d="M3 17c3 0 3-10 6-10s3 6 6 6 3-7 6-7"/></svg></div>
            <div class="no">03</div><h3>Predict</h3>
            <p>Minutes‑to‑hours forecasts of solar radiation, temperature, and humidity.</p>
          </div>
          <div class="step reveal">
            <div class="ic"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round" aria-hidden="true"><path d="M13 2 4 14h7l-1 8 9-12h-7z"/></svg></div>
            <div class="no">04</div><h3>Apply</h3>
            <p>Better energy decisions for electric vehicles, buildings, PV plants, and livestock facilities.</p>
          </div>
        </div>
      </div>

      <div class="facts reveal">
        <div class="fact"><b id="factPubs">–</b><span>Published papers</span><br><a href="#publications">Browse by year and index</a></div>
        <div class="fact"><b id="factFirst">–</b><span>As first or corresponding author</span><br><a href="#publications" data-first="1">Show these papers</a></div>
        <div class="fact"><b id="factAwards">–</b><span>Awards</span><br><a href="#awards">See awards</a></div>
        <div class="fact"><b data-count="1">1</b><span>Korean patent, 2024</span><br><a href="#awards">View patent</a></div>
      </div>
    </div>
  </section>

  <!-- ================= EDUCATION & EXPERIENCE ================= -->
  <section class="view" id="view-background" data-title="Education & Experience">
    <div class="wrap">
      <h1 class="page-title">Education &amp; experience</h1>
      <p class="page-intro">From supersonic wind tunnels in Bandung to sky cameras in Seoul, livestock environments in Gwangju, and a company of my own.</p>
      <nav class="jump" aria-label="On this page">
        <a href="#background" data-jump="sub-exp">Work experience</a>
        <a href="#background" data-jump="sub-edu">Education</a>
      </nav>

      <h2 class="sub-head" id="sub-exp">Work experience</h2>
      <div class="timeline">
        <div class="t-item now founder">
          <div class="t-date">Present</div>
          <div>
            <h3>Founder &amp; CEO</h3>
            <div class="t-org"><a href="https://satenso.com" target="_blank" rel="noopener">SATENSO</a>, satenso.com</div>
            <ul><li>Satellite‑derived solar, weather, and heat‑stress data for Southeast Asia, with short‑term forecasts, PV energy reports, and low‑solar‑output warnings.</li></ul>
          </div>
        </div>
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
      <p class="page-intro">Filter by year or by index. My name is underlined in each author list; * marks corresponding author.</p>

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
          <label class="toggle"><input type="checkbox" id="firstOnly"> First or corresponding author</label>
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
        <article class="project ongoing reveal">
          <div class="when">05/2024 – present</div>
          <h3>Perusahaan Listrik Negara (PT PLN)</h3>
          <div class="where">Jakarta, Indonesia</div>
          <ul>
            <li>Solar irradiance estimation using sky camera</li>
            <li>Solar irradiance forecasting using sky camera and satellite image</li>
          </ul>
        </article>
        <article class="project reveal">
          <div class="when">04/2022 – 12/2025</div>
          <h3>Korea Evaluation Institute of Industrial Technology (KEIT)</h3>
          <div class="where">Seoul, Korea</div>
          <ul><li>Thermal management system to reduce energy consumption and optimize the mileage of electric vehicles</li></ul>
        </article>
        <article class="project reveal">
          <div class="when">03/2019 – 02/2023</div>
          <h3>National Research Foundation of Korea (NRF)</h3>
          <div class="where">Seoul, Korea</div>
          <ul><li>Machine‑learning‑linked solar radiation model to predict solar irradiance</li></ul>
        </article>
        <article class="project reveal">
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
        <div class="award latest reveal">
          <div class="ico"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><circle cx="12" cy="9" r="6"/><path d="M8.5 14 7 22l5-3 5 3-1.5-8"/></svg></div>
          <div>
            <div class="kind">Award, Fall 2026 <span class="badge new">New</span></div>
            <h3>Best Paper</h3>
            <p>Korean Society of Animal Environmental Science &amp; Technology (KSAEST) Fall 2026, Boryeong, South Korea</p>
          </div>
        </div>
        <div class="award reveal">
          <div class="ico"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><circle cx="12" cy="9" r="6"/><path d="M8.5 14 7 22l5-3 5 3-1.5-8"/></svg></div>
          <div>
            <div class="kind">Award, 12 Jun 2026</div>
            <h3>Best Poster Presentation</h3>
            <p>Korean Society of Animal Environmental Science &amp; Technology (KSAEST) 2026, Cheongju, South Korea</p>
          </div>
        </div>
        <div class="award reveal">
          <div class="ico"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><circle cx="12" cy="9" r="6"/><path d="M8.5 14 7 22l5-3 5 3-1.5-8"/></svg></div>
          <div>
            <div class="kind">Award, 8 Nov 2023</div>
            <h3>Best Paper</h3>
            <p>The Korean Solar Energy Society (KSES) 2023, Yeosu, South Korea</p>
          </div>
        </div>
        <div class="award patent reveal">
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
        <div class="conf reveal">
          <div class="when">24–26 Jun 2026</div>
          <h3><a href="https://www.cigr-eurageng-2026.org" target="_blank" rel="noopener">Joint CIGR–EurAgEng World Congress 2026</a></h3>
          <div class="place">Politecnico di Torino, Italy</div>
          <div class="talk">Satellite-Driven Estimation of Indoor Heat Stress in Livestock Facilities Using Machine Learning and GEO-KOMPSAT-2A Data</div>
          <div class="talk">Developing an Integrated Safety and Welfare Assessment System for Livestock Transport Vehicles in Korea</div>
        </div>
        <div class="conf reveal">
          <div class="when">10–12 Jul 2023</div>
          <h3><a href="https://event.asme.org/ES-2023" target="_blank" rel="noopener">ASME Energy Sustainability (ASME ES 2023)</a></h3>
          <div class="place">The Madison Hotel, Washington, DC</div>
          <div class="talk">Minute-level solar irradiance estimation via sun-blocking index derived from sky images</div>
        </div>
        <div class="conf reveal">
          <div class="when">27 Sep – 1 Oct 2022</div>
          <h3><a href="https://www.ksnre.or.kr/afore/2022/" target="_blank" rel="noopener">11th Asia-Pacific Forum in Renewable Energy (AFORE 2022)</a></h3>
          <div class="place">Ramada Plaza Jeju, South Korea</div>
          <div class="talk">Estimation of minute level of solar irradiance using sun-blocking index (SBI) derived from sky images</div>
        </div>
        <div class="conf reveal">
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
        <p>Founder &amp; CEO of <a href="https://satenso.com" target="_blank" rel="noopener">SATENSO</a>. Academic Research Professor, Agricultural Facilities and Environment Lab, Chonnam National University, Gwangju.</p>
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
          <li><a href="https://satenso.com" target="_blank" rel="noopener">SATENSO</a></li>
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
   corresponding:true  → you are the corresponding author
   ========================================================= */
const ME = "Rial A. Rajagukguk";
const PUBS = [
  { year:2026, index:"SCIE", url:"https://www.sciencedirect.com/science/article/pii/S1537511026002709",
    title:"Integrated heat-transfer and computational fluid dynamics modelling of a double-skin roof broiler house",
    authors:["Se-Yeon Lee","Kehinde Favour Daniel","Ji-Yeon Park","Chae-Rin Lee","Jinseon Park",ME,"Kyeong-Seok Kwon","Se-Woon Hong"],
    venue:"Biosystems Engineering", impact:"7.8" },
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
    venue:"Energy Reports", impact:"6.6", corresponding:true },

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
const isLead = p => p.authors[0]===ME || p.corresponding;
const esc = s => String(s).replace(/[&<>"]/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));

function matches(p, ignore){
  if (ignore!=="year" && state.year!=="all" && p.year!==state.year) return false;
  if (ignore!=="index" && state.index!=="all" && p.index!==state.index) return false;
  if (state.first && !isLead(p)) return false;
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
          <p class="pub-authors">${p.authors.map(a=> a===ME ? `<span class="me">${esc(a)}${p.corresponding?"*":""}</span>` : esc(a)).join(", ")}</p>
          <div class="pub-meta"><span class="badge ${p.index}">${p.index}</span><span>${esc(p.venue)}</span>${p.impact?`<span>IF ${p.impact}</span>`:""}${p.corresponding?`<span class="badge Proceedings">Corresponding author</span>`:""}</div>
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

/* ---------- home facts (counted automatically) ---------- */
document.getElementById("factPubs").dataset.count = PUBS.length;
document.getElementById("factFirst").dataset.count = PUBS.filter(isLead).length;
document.getElementById("factAwards").dataset.count = document.querySelectorAll(".award:not(.patent)").length;
const REDUCE = matchMedia("(prefers-reduced-motion: reduce)").matches;
document.querySelectorAll(".fact b[data-count]").forEach(b=> b.textContent = b.dataset.count);
function countUp(){
  document.querySelectorAll(".fact b[data-count]").forEach(b=>{
    const n = +b.dataset.count; if (REDUCE){ b.textContent=n; return; }
    const t0 = performance.now(), dur = 1200;
    (function step(t){ const k=Math.min(1,(t-t0)/dur); b.textContent=Math.round(n*(1-Math.pow(1-k,3))); if(k<1) requestAnimationFrame(step); })(t0);
  });
}

/* ---------- scroll reveal ---------- */
if ("IntersectionObserver" in window && !REDUCE){
  const io = new IntersectionObserver(entries=>{
    entries.forEach(en=>{
      if (en.isIntersecting){
        en.target.classList.add("in");
        if (en.target.classList.contains("facts")) countUp();
        io.unobserve(en.target);
      }
    });
  },{threshold:.15});
  document.querySelectorAll(".reveal").forEach((el,i)=>{ el.style.transitionDelay = (i%4)*80+"ms"; io.observe(el); });
  /* safety net: anything already scrolled past (fast jumps, anchors) is revealed too */
  const sweep = ()=> document.querySelectorAll(".reveal:not(.in)").forEach(el=>{
    if (el.offsetParent!==null && el.getBoundingClientRect().top < innerHeight){
      el.classList.add("in"); if (el.classList.contains("facts")) countUp(); io.unobserve(el);
    }
  });
  addEventListener("scroll", sweep, {passive:true});
  addEventListener("hashchange", ()=>setTimeout(sweep,50));
} else {
  document.querySelectorAll(".reveal").forEach(el=>el.classList.add("in"));
}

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
  const place = f => { const pt = path.getPointAtLength(f*len); sun.setAttribute("transform",`translate(${pt.x} ${pt.y})`); };
  cap.innerHTML = `<strong>${time} KST</strong> in Gwangju. The sun is ${Math.round(target*100)}% of the way across today’s sky.`;
  if (REDUCE){ place(target); return; }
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
