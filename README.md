# mult
<!doctype html>
<html lang="kk">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f4f2e9">
  <meta name="description" content="Әртүрлі экранға бейімделетін мультимедиялық тәжірибе. Canvas анимациясын басқарып, браузерде синтезделген дыбысты тыңдаңыз.">
  <title>Медиа пішін — интерактивті веб-зертхана</title>
  <style>
    :root {
      color-scheme: light;
      --paper: #f4f2e9;
      --surface: #fffdf7;
      --ink: #172323;
      --muted: #67716d;
      --line: #d9ddd3;
      --coral: #ff5a45;
      --violet: #7967e8;
      --lime: #d6f36b;
      --deep: #151d1d;
      --soft-coral: #ffe1d8;
      --shadow: 0 24px 70px rgba(30, 42, 36, .12);
      font-family: "Aptos", "Segoe UI", Arial, sans-serif;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      min-width: 320px;
      background: var(--paper);
      color: var(--ink);
      line-height: 1.5;
      transition: background .25s ease, color .25s ease;
    }
    body.dark-theme {
      color-scheme: dark;
      --paper: #121a1a;
      --surface: #1d2827;
      --ink: #f0f1e8;
      --muted: #aab4ad;
      --line: #354340;
      --soft-coral: #482a25;
      --shadow: 0 24px 70px rgba(0, 0, 0, .28);
    }
    a { color: inherit; text-decoration: none; }
    button { color: inherit; font: inherit; }
    button:focus-visible, a:focus-visible { outline: 3px solid var(--violet); outline-offset: 4px; }
    .wrap { width: min(1180px, calc(100% - 48px)); margin-inline: auto; }
    .topbar {
      position: sticky; top: 0; z-index: 10;
      border-bottom: 1px solid var(--line);
      background: color-mix(in srgb, var(--paper) 92%, transparent);
      backdrop-filter: blur(14px);
    }
    .topbar-row { min-height: 76px; display: flex; align-items: center; justify-content: space-between; gap: 24px; }
    .brand { display: flex; align-items: center; gap: 11px; font-weight: 800; letter-spacing: -.04em; }
    .brand-mark {
      width: 37px; height: 37px; display: grid; place-items: center; border-radius: 12px;
      background: var(--coral); color: #fff; font-size: 15px; letter-spacing: -.08em;
      box-shadow: 4px 4px 0 var(--ink);
    }
    .brand-name { font-size: 16px; }
    .brand-name small { display: block; color: var(--muted); font-size: 9px; font-weight: 750; letter-spacing: .13em; text-transform: uppercase; }
    .nav { display: flex; align-items: center; gap: 28px; color: var(--muted); font-size: 13px; font-weight: 650; }
    .nav a:hover { color: var(--coral); }
    .top-actions { display: flex; align-items: center; gap: 9px; }
    .icon-button {
      width: 40px; height: 40px; display: grid; place-items: center;
      border: 1px solid var(--line); border-radius: 50%; background: transparent; cursor: pointer;
    }
    .icon-button:hover { border-color: var(--coral); }
    .menu-toggle { display: none; }

    .hero { padding: 74px 0 78px; }
    .hero-grid { display: grid; grid-template-columns: .93fr 1.07fr; align-items: center; gap: 42px; }
    .eyebrow {
      display: inline-flex; align-items: center; gap: 9px; margin-bottom: 19px;
      color: var(--coral); font-size: 11px; font-weight: 800; letter-spacing: .14em; text-transform: uppercase;
    }
    .eyebrow::before { content: ""; width: 23px; height: 2px; background: currentColor; }
    h1 { max-width: 560px; margin: 0; font-size: clamp(43px, 5.5vw, 72px); line-height: .98; letter-spacing: -.075em; }
    h1 em { color: var(--coral); font-style: normal; }
    .hero-copy { max-width: 470px; margin: 24px 0 0; color: var(--muted); font-size: 16px; }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 11px; margin-top: 29px; }
    .button {
      min-height: 47px; display: inline-flex; align-items: center; justify-content: center; gap: 10px;
      padding: 0 17px; border: 1px solid transparent; border-radius: 999px; cursor: pointer;
      font-size: 13px; font-weight: 750; transition: transform .18s ease, background .18s ease, border-color .18s ease;
    }
    .button:hover { transform: translateY(-2px); }
    .button-primary { background: var(--ink); color: var(--paper); }
    .button-primary:hover { background: var(--coral); color: #fff; }
    .button-secondary { border-color: var(--line); background: transparent; }
    .button-secondary:hover { border-color: var(--ink); }
    .hero-note { margin-top: 21px; color: var(--muted); font-size: 11px; }
    .hero-note span { display: inline-block; width: 7px; height: 7px; margin-right: 7px; border-radius: 50%; background: #72ad70; }

    .hero-visual {
      position: relative; min-height: 435px; overflow: hidden; border-radius: 29px;
      background: var(--deep); box-shadow: var(--shadow);
      transform: rotate(1.2deg);
    }
    #heroCanvas { position: absolute; inset: 0; width: 100%; height: 100%; }
    .visual-top, .visual-bottom { position: absolute; z-index: 1; left: 22px; right: 22px; display: flex; align-items: center; justify-content: space-between; color: #eef4ec; }
    .visual-top { top: 20px; font-size: 10px; font-weight: 750; letter-spacing: .14em; }
    .visual-bottom { bottom: 19px; color: #c2cdc5; font-size: 11px; }
    .live-label { display: inline-flex; align-items: center; gap: 7px; }
    .live-label::before { content: ""; width: 7px; height: 7px; border-radius: 50%; background: var(--lime); box-shadow: 0 0 12px var(--lime); }
    .visual-tag { padding: 7px 10px; border: 1px solid rgba(255,255,255,.23); border-radius: 999px; }
    .visual-index { color: var(--lime); font-size: 10px; letter-spacing: .12em; }
    .scroll-mark { position: absolute; right: -20px; bottom: 39px; color: var(--violet); font-size: 51px; font-weight: 300; transform: rotate(15deg); }

    .ticker { overflow: hidden; padding: 16px 0; border-block: 1px solid var(--line); color: var(--ink); }
    .ticker-line { display: flex; align-items: center; justify-content: space-around; gap: 30px; white-space: nowrap; font-size: 11px; font-weight: 800; letter-spacing: .13em; text-transform: uppercase; }
    .ticker-line span:nth-child(2n) { color: var(--coral); font-size: 18px; }

    .section { padding: 82px 0; }
    .section-head { display: flex; align-items: end; justify-content: space-between; gap: 30px; margin-bottom: 29px; }
    .section-kicker { margin: 0 0 10px; color: var(--violet); font-size: 11px; font-weight: 800; letter-spacing: .14em; text-transform: uppercase; }
    h2 { max-width: 660px; margin: 0; font-size: clamp(32px, 4vw, 49px); line-height: 1.02; letter-spacing: -.065em; }
    .section-intro { max-width: 410px; margin: 0; color: var(--muted); font-size: 14px; }

    .lab-grid { display: grid; grid-template-columns: 1.25fr .75fr; gap: 17px; }
    .lab-screen, .sound-panel { overflow: hidden; border: 1px solid var(--line); border-radius: 24px; background: var(--surface); }
    .lab-screen { padding: 13px; }
    .screen-frame { position: relative; min-height: 350px; overflow: hidden; border-radius: 16px; background: #1a2221; }
    #labCanvas { position: absolute; inset: 0; width: 100%; height: 100%; }
    .frame-label { position: absolute; top: 16px; left: 17px; color: #e6ede4; font-size: 10px; font-weight: 750; letter-spacing: .13em; }
    .frame-count { position: absolute; top: 14px; right: 15px; padding: 6px 9px; border: 1px solid rgba(255,255,255,.24); border-radius: 999px; color: #dce6dc; font-size: 10px; }
    .lab-toolbar { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; padding: 13px 4px 2px; }
    .mode-button {
      min-height: 34px; padding: 0 12px; border: 1px solid var(--line); border-radius: 999px;
      background: transparent; color: var(--muted); cursor: pointer; font-size: 11px; font-weight: 700;
    }
    .mode-button[aria-pressed="true"] { border-color: var(--ink); background: var(--ink); color: var(--paper); }
    .toolbar-spacer { flex: 1; }
    .motion-button { min-height: 36px; padding: 0 13px; border: 0; border-radius: 999px; background: var(--coral); color: #fff; cursor: pointer; font-size: 11px; font-weight: 750; }
    .sound-panel { display: flex; flex-direction: column; justify-content: space-between; padding: 23px; }
    .sound-head { display: flex; justify-content: space-between; align-items: center; }
    .sound-symbol { width: 46px; height: 46px; display: grid; place-items: center; border-radius: 15px; background: var(--soft-coral); color: var(--coral); font-size: 21px; }
    .sound-type { color: var(--muted); font-size: 10px; font-weight: 750; letter-spacing: .11em; }
    .sound-panel h3 { margin: 27px 0 9px; font-size: 23px; letter-spacing: -.04em; }
    .sound-panel p { margin: 0; color: var(--muted); font-size: 13px; }
    .sound-wave { display: flex; align-items: center; justify-content: center; gap: 5px; height: 90px; margin: 15px 0; }
    .sound-wave i { display: block; width: 4px; height: var(--bar); border-radius: 4px; background: var(--violet); opacity: .82; }
    .sound-wave.is-playing i { animation: pulse .55s ease-in-out infinite alternate; }
    .sound-wave.is-playing i:nth-child(2n) { animation-delay: -.3s; background: var(--coral); }
    @keyframes pulse { to { transform: scaleY(.42); opacity: .55; } }
    .sound-button { width: 100%; }

    .principles { display: grid; grid-template-columns: repeat(3, 1fr); border-top: 1px solid var(--line); }
    .principle { min-height: 205px; padding: 22px 25px 18px 0; }
    .principle + .principle { padding-left: 25px; border-left: 1px solid var(--line); }
    .principle-num { color: var(--coral); font-size: 11px; font-weight: 800; letter-spacing: .13em; }
    .principle h3 { margin: 22px 0 8px; font-size: 19px; letter-spacing: -.035em; }
    .principle p { max-width: 300px; margin: 0; color: var(--muted); font-size: 13px; }

    .devices-section { position: relative; overflow: hidden; background: #e9eadf; }
    body.dark-theme .devices-section { background: #1a2523; }
    .devices-top { display: flex; justify-content: space-between; align-items: end; gap: 24px; margin-bottom: 26px; }
    .device-stage { min-height: 340px; display: flex; align-items: end; justify-content: center; gap: 22px; padding: 22px; border-radius: 25px; background: var(--surface); }
    .device { display: flex; flex-direction: column; align-items: center; gap: 12px; }
    .device-shell { position: relative; padding: 8px; border: 2px solid var(--ink); background: #182322; box-shadow: 7px 7px 0 var(--lime); }
    .device-screen { overflow: hidden; background: #f4f2e9; }
    body.dark-theme .device-screen { background: #232f2c; }
    .device-screen::before { content: ""; display: block; height: 9px; margin: 7px 8px; border-radius: 5px; background: var(--coral); }
    .device-block { height: 35%; margin: 8px; border-radius: 7px; background: linear-gradient(135deg, var(--violet), var(--coral)); }
    .device-lines { height: 5px; margin: 6px 8px; border-radius: 5px; background: #9aa39b; }
    .device-label { color: var(--muted); font-size: 11px; font-weight: 700; }
    .device-phone .device-shell { width: 105px; height: 207px; border-radius: 22px; }
    .device-phone .device-screen { height: 100%; border-radius: 15px; }
    .device-phone .device-block { height: 65px; }
    .device-tablet .device-shell { width: 177px; height: 228px; border-radius: 19px; }
    .device-tablet .device-screen { height: 100%; border-radius: 11px; }
    .device-tablet .device-block { height: 83px; }
    .device-desktop .device-shell { width: 365px; height: 220px; border-radius: 15px; }
    .device-desktop .device-screen { height: 100%; border-radius: 8px; }
    .device-desktop .device-screen::after { content: ""; display: block; width: 74px; height: 12px; margin: 10px auto 0; border-radius: 8px; background: var(--ink); }
    .device-desktop .device-block { width: 43%; height: 95px; float: left; }
    .device-desktop .device-lines { width: 37%; margin-left: 51%; }

    .closing {
      display: grid; grid-template-columns: 1fr auto; align-items: center; gap: 30px;
      padding: 33px; border-radius: 24px; background: var(--ink); color: var(--paper);
    }
    .closing h2 { max-width: 700px; font-size: clamp(30px, 4vw, 43px); }
    .closing p { max-width: 650px; margin: 13px 0 0; color: #bac5bd; font-size: 14px; }
    .closing .button { background: var(--lime); color: var(--ink); white-space: nowrap; }
    .footer { padding: 27px 0 35px; border-top: 1px solid var(--line); color: var(--muted); font-size: 11px; }
    .footer-row { display: flex; justify-content: space-between; gap: 18px; }
    .footer strong { color: var(--ink); }

    @media (max-width: 900px) {
      .hero { padding-top: 57px; }
      .hero-grid { grid-template-columns: 1fr 1fr; gap: 25px; }
      .hero-visual { min-height: 365px; }
      .lab-grid { grid-template-columns: 1fr; }
      .sound-panel { min-height: 305px; }
      .sound-panel h3 { margin-top: 14px; }
      .sound-wave { height: 55px; }
      .device-stage { gap: 15px; }
      .device-desktop .device-shell { width: 305px; }
    }
    @media (max-width: 640px) {
      .wrap { width: min(100% - 32px, 520px); }
      .topbar-row { min-height: 66px; }
      .menu-toggle { display: grid; }
      .nav {
        position: absolute; top: 66px; left: 0; right: 0; display: none; flex-direction: column; align-items: stretch;
        gap: 0; padding: 8px 16px 15px; border-bottom: 1px solid var(--line); background: var(--paper);
      }
      .nav.is-open { display: flex; }
      .nav a { padding: 12px 8px; border-bottom: 1px solid var(--line); }
      .hero { padding: 43px 0 51px; }
      .hero-grid { grid-template-columns: 1fr; gap: 30px; }
      h1 { font-size: clamp(43px, 12vw, 60px); }
      .hero-copy { font-size: 14px; }
      .hero-visual { min-height: 300px; border-radius: 22px; transform: none; }
      .section { padding: 57px 0; }
      .section-head, .devices-top { align-items: start; flex-direction: column; gap: 13px; }
      .section-intro { font-size: 13px; }
      .ticker-line { justify-content: flex-start; gap: 18px; }
      .ticker-line span:nth-child(n+5) { display: none; }
      .screen-frame { min-height: 290px; }
      .lab-toolbar { gap: 6px; }
      .mode-button { padding-inline: 10px; }
      .toolbar-spacer { display: none; }
      .motion-button { margin-left: auto; }
      .sound-panel { padding: 19px; }
      .principles { grid-template-columns: 1fr; }
      .principle { min-height: 0; padding: 19px 0; }
      .principle + .principle { padding-left: 0; border-left: 0; border-top: 1px solid var(--line); }
      .principle h3 { margin-top: 10px; }
      .device-stage { min-height: 270px; justify-content: flex-start; overflow-x: auto; padding: 18px 20px; }
      .device { flex: 0 0 auto; }
      .device-phone .device-shell { width: 87px; height: 174px; }
      .device-tablet .device-shell { width: 138px; height: 185px; }
      .device-desktop .device-shell { width: 250px; height: 174px; }
      .device-desktop .device-block { height: 70px; }
      .closing { grid-template-columns: 1fr; padding: 24px; }
      .closing .button { justify-self: start; }
      .footer-row { flex-direction: column; }
    }
    @media (prefers-reduced-motion: reduce) {
      html { scroll-behavior: auto; }
      *, *::before, *::after { animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="wrap topbar-row">
      <a class="brand" href="#top" aria-label="Медиа пішін басты беті">
        <span class="brand-mark" aria-hidden="true">мп</span>
        <span class="brand-name">Медиа пішін<small>цифрлық зертхана</small></span>
      </a>
      <nav class="nav" id="mainNav" aria-label="Негізгі навигация">
        <a href="#experience">Тәжірибе</a>
        <a href="#approach">Қағидалар</a>
        <a href="#screens">Экрандар</a>
      </nav>
      <div class="top-actions">
        <button class="icon-button" id="themeToggle" type="button" aria-label="Түнгі режимді қосу" title="Түнгі режим">◐</button>
        <button class="icon-button menu-toggle" id="menuToggle" type="button" aria-label="Мәзірді ашу" aria-expanded="false" aria-controls="mainNav">☰</button>
      </div>
    </div>
  </header>

  <main id="top">
    <section class="hero">
      <div class="wrap hero-grid">
        <div>
          <div class="eyebrow">СРОП 2 · Мультимедиялық технологиялар</div>
          <h1>Медиа әр<br>экранда <em>жаңа</em><br>пішін алады.</h1>
          <p class="hero-copy">Бір веб-тәжірибе смартфонда ықшамдалып, компьютерде кеңейеді. Көріністі басқарып, браузерде жасалған дыбысты тыңдап көріңіз.</p>
          <div class="hero-actions">
            <a class="button button-primary" href="#experience">Тәжірибені бастау <span aria-hidden="true">↘</span></a>
            <a class="button button-secondary" href="#approach">Қағидаларды көру</a>
          </div>
          <p class="hero-note"><span aria-hidden="true"></span>Интерактивті медиа · экранға бейімделу</p>
        </div>
        <div class="hero-visual" aria-label="Қозғалмалы жарық бөлшектерінің иллюстрациясы">
          <canvas id="heroCanvas" aria-label="Түрлі түсті жарық бөлшектерінің абстрактілі анимациясы"></canvas>
          <div class="visual-top"><span class="visual-index">STUDIO / 01</span><span class="live-label">LIVE CANVAS</span></div>
          <div class="visual-bottom"><span>Жарық · қозғалыс · дыбыс</span><span class="visual-tag">16:9</span></div>
        </div>
      </div>
    </section>

    <div class="ticker" aria-label="Мультимедиа мүмкіндіктері">
      <div class="wrap ticker-line">
        <span>Көру</span><span aria-hidden="true">✳</span><span>Тыңдау</span><span aria-hidden="true">✳</span>
        <span>Қозғалыс</span><span aria-hidden="true">✳</span><span>Интерактив</span><span aria-hidden="true">✳</span>
      </div>
    </div>

    <section class="section" id="experience">
      <div class="wrap">
        <div class="section-head">
          <div><p class="section-kicker">Медиа зертханасы</p><h2>Көріністі өзің басқар</h2></div>
          <p class="section-intro">Режимді таңдап, қозғалысты тоқтатып көр. Дыбыс тек сен қосқанда басталады.</p>
        </div>
        <div class="lab-grid">
          <article class="lab-screen">
            <div class="screen-frame">
              <canvas id="labCanvas" aria-label="Режимге қарай өзгеретін интерактивті графикалық көрініс"></canvas>
              <span class="frame-label">CANVAS LAB</span>
              <span class="frame-count" id="modeReadout">01 / WAVE</span>
            </div>
            <div class="lab-toolbar" role="group" aria-label="Анимация режимін таңдау">
              <button class="mode-button" type="button" data-mode="wave" aria-pressed="true">Толқын</button>
              <button class="mode-button" type="button" data-mode="orbit" aria-pressed="false">Орбита</button>
              <button class="mode-button" type="button" data-mode="spectrum" aria-pressed="false">Спектр</button>
              <span class="toolbar-spacer"></span>
              <button class="motion-button" id="motionToggle" type="button" aria-pressed="true">Қозғалысты тоқтату</button>
            </div>
          </article>
          <article class="sound-panel">
            <div>
              <div class="sound-head"><span class="sound-symbol" aria-hidden="true">♫</span><span class="sound-type">WEB AUDIO</span></div>
              <h3>Дыбыс браузерде жасалады</h3>
              <p>Қысқа электронды әуенді қосып тыңда. Батырманы қайта бассаң, дыбыс өшеді.</p>
            </div>
            <div>
              <div class="sound-wave" id="soundWave" aria-hidden="true">
                <i style="--bar:18px"></i><i style="--bar:34px"></i><i style="--bar:51px"></i><i style="--bar:27px"></i><i style="--bar:42px"></i><i style="--bar:58px"></i><i style="--bar:31px"></i><i style="--bar:47px"></i><i style="--bar:22px"></i><i style="--bar:39px"></i><i style="--bar:54px"></i><i style="--bar:25px"></i><i style="--bar:43px"></i><i style="--bar:30px"></i><i style="--bar:49px"></i>
              </div>
              <button class="button button-secondary sound-button" id="soundToggle" type="button" aria-pressed="false"><span aria-hidden="true">▶</span><span>Дыбысты қосу</span></button>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="approach">
      <div class="wrap">
        <div class="section-head">
          <div><p class="section-kicker">Құрылымдық шешімдер</p><h2>Бейімделуді үш қадам құрайды</h2></div>
          <p class="section-intro">Viewport браузерге өлшемді береді, CSS торды өзгертеді, JavaScript медиаға әрекет қосады.</p>
        </div>
        <div class="principles">
          <article class="principle"><span class="principle-num">01 / ҚҰРЫЛЫМ</span><h3>Viewport</h3><p>Бет ені құрылғының нақты көрінетін өлшеміне сай ашылады.</p></article>
          <article class="principle"><span class="principle-num">02 / ОРНАЛАСУ</span><h3>CSS Grid және Flex</h3><p>Блоктар кең экранда қатар, шағын экранда тік орналасады.</p></article>
          <article class="principle"><span class="principle-num">03 / ӘРЕКЕТ</span><h3>Canvas және Web Audio</h3><p>Анимация мен дыбысты қолданушы батырмалар арқылы басқарады.</p></article>
        </div>
      </div>
    </section>

    <section class="section devices-section" id="screens">
      <div class="wrap">
        <div class="devices-top">
          <div><p class="section-kicker">Responsive layout</p><h2>Бір мазмұн, үш өлшем</h2></div>
          <p class="section-intro">Бет смартфонда бір бағанға өтеді, кеңейген сайын бөлімдер қатар орналасады.</p>
        </div>
        <div class="device-stage" aria-label="Смартфон, планшет және компьютердегі бет көрінісінің схемасы">
          <div class="device device-phone">
            <div class="device-shell"><div class="device-screen"><div class="device-block"></div><div class="device-lines"></div><div class="device-lines" style="width:65%"></div></div></div>
            <span class="device-label">Смартфон</span>
          </div>
          <div class="device device-tablet">
            <div class="device-shell"><div class="device-screen"><div class="device-block"></div><div class="device-lines"></div><div class="device-lines" style="width:73%"></div></div></div>
            <span class="device-label">Планшет</span>
          </div>
          <div class="device device-desktop">
            <div class="device-shell"><div class="device-screen"><div class="device-block"></div><div class="device-lines"></div><div class="device-lines" style="width:30%"></div></div></div>
            <span class="device-label">Компьютер</span>
          </div>
        </div>
      </div>
    </section>

    <section class="section">
      <div class="wrap closing">
        <div>
          <p class="section-kicker">СРОП 2 · Қорытынды</p>
          <h2>Медиа экранға емес, адамға бейімделсін.</h2>
          <p>Бұл бет экран өлшемін ескеріп, қозғалыс пен дыбысты қолданушының басқаруына береді.</p>
        </div>
        <a class="button" href="#top">Жоғарыға қайту ↑</a>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="wrap footer-row"><strong>Медиа пішін</strong><span>Мультимедиялық технологиялар пәні · СРОП 2</span></div>
  </footer>

  <script>
    const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)");
    const heroCanvas = document.getElementById("heroCanvas");
    const labCanvas = document.getElementById("labCanvas");
    const heroContext = heroCanvas.getContext("2d");
    const labContext = labCanvas.getContext("2d");
    let motionOn = !reduceMotion.matches;
    let activeMode = "wave";
    let pointer = { x: .5, y: .5 };

    function prepareCanvas(canvas, context) {
      const bounds = canvas.getBoundingClientRect();
      const ratio = Math.min(window.devicePixelRatio || 1, 2);
      const width = Math.max(1, Math.round(bounds.width * ratio));
      const height = Math.max(1, Math.round(bounds.height * ratio));
      if (canvas.width !== width || canvas.height !== height) {
        canvas.width = width;
        canvas.height = height;
      }
      context.setTransform(ratio, 0, 0, ratio, 0, 0);
      return { width: bounds.width, height: bounds.height };
    }

    function drawHero(time) {
      const { width, height } = prepareCanvas(heroCanvas, heroContext);
      const ctx = heroContext;
      ctx.clearRect(0, 0, width, height);
      ctx.fillStyle = "#151d1d";
      ctx.fillRect(0, 0, width, height);
      ctx.strokeStyle = "rgba(230,240,225,.09)";
      ctx.lineWidth = 1;
      for (let x = 0; x < width; x += 34) {
        ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, height); ctx.stroke();
      }
      for (let y = 0; y < height; y += 34) {
        ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(width, y); ctx.stroke();
      }
      const cx = width * (.5 + (pointer.x - .5) * .13);
      const cy = height * (.48 + (pointer.y - .5) * .13);
      const phase = motionOn ? time * .00055 : 0;
      const colors = ["#ff5a45", "#7967e8", "#d6f36b", "#f4f2e9"];
      for (let i = 0; i < 12; i++) {
        const angle = phase + i * Math.PI * 2 / 12;
        const radius = Math.min(width, height) * (.13 + (i % 3) * .045);
        const x = cx + Math.cos(angle) * radius;
        const y = cy + Math.sin(angle) * radius * .72;
        const r = 9 + (i % 4) * 4;
        ctx.beginPath();
        ctx.arc(x, y, r, 0, Math.PI * 2);
        ctx.fillStyle = colors[i % colors.length];
        ctx.shadowColor = colors[i % colors.length];
        ctx.shadowBlur = 19;
        ctx.fill();
      }
      ctx.shadowBlur = 0;
      ctx.beginPath();
      ctx.arc(cx, cy, Math.min(width, height) * .105, 0, Math.PI * 2);
      ctx.strokeStyle = "rgba(244,242,233,.8)";
      ctx.lineWidth = 2;
      ctx.stroke();
    }

    function drawLab(time) {
      const { width, height } = prepareCanvas(labCanvas, labContext);
      const ctx = labContext;
      ctx.clearRect(0, 0, width, height);
      ctx.fillStyle = "#182221";
      ctx.fillRect(0, 0, width, height);
      const phase = motionOn ? time * .0012 : .35;
      const mid = height * .52;
      if (activeMode === "wave") {
        for (let row = 0; row < 6; row++) {
          ctx.beginPath();
          for (let x = 0; x <= width; x += 3) {
            const y = mid + row * 22 - 55 + Math.sin(x * .012 + phase + row * .6) * (22 + row * 4);
            if (x === 0) ctx.moveTo(x, y); else ctx.lineTo(x, y);
          }
          ctx.strokeStyle = row % 2 ? "rgba(255,90,69,.72)" : "rgba(121,103,232,.76)";
          ctx.lineWidth = row === 2 ? 2.5 : 1.4;
          ctx.stroke();
        }
      } else if (activeMode === "orbit") {
        const cx = width * .5, cy = height * .52;
        for (let ring = 0; ring < 5; ring++) {
          const radius = 35 + ring * Math.min(width, height) * .075;
          ctx.beginPath();
          ctx.ellipse(cx, cy, radius, radius * .65, phase * (ring % 2 ? -1 : 1), 0, Math.PI * 2);
          ctx.strokeStyle = ring % 2 ? "rgba(255,90,69,.56)" : "rgba(214,243,107,.62)";
          ctx.lineWidth = 1.5;
          ctx.stroke();
          const px = cx + Math.cos(phase * (ring + 1)) * radius;
          const py = cy + Math.sin(phase * (ring + 1)) * radius * .65;
          ctx.beginPath(); ctx.arc(px, py, 5 + ring, 0, Math.PI * 2);
          ctx.fillStyle = ring % 2 ? "#ff5a45" : "#d6f36b"; ctx.fill();
        }
      } else {
        const count = Math.max(24, Math.floor(width / 13));
        const barGap = 5;
        const barWidth = Math.max(2, (width - count * barGap) / count);
        for (let i = 0; i < count; i++) {
          const wave = Math.abs(Math.sin(i * .36 + phase) * Math.cos(i * .12 - phase * .45));
          const barHeight = 12 + wave * height * .62;
          ctx.fillStyle = i % 3 === 0 ? "#d6f36b" : (i % 2 ? "#7967e8" : "#ff5a45");
          ctx.fillRect(i * (barWidth + barGap), (height - barHeight) / 2, barWidth, barHeight);
        }
      }
      ctx.beginPath(); ctx.moveTo(0, height - 25); ctx.lineTo(width, height - 25);
      ctx.strokeStyle = "rgba(240,245,238,.18)"; ctx.stroke();
    }

    function render(time) {
      drawHero(time);
      drawLab(time);
      window.requestAnimationFrame(render);
    }
    window.requestAnimationFrame(render);

    heroCanvas.addEventListener("pointermove", (event) => {
      const box = heroCanvas.getBoundingClientRect();
      pointer = { x: (event.clientX - box.left) / box.width, y: (event.clientY - box.top) / box.height };
      if (!motionOn) { drawHero(0); }
    });
    window.addEventListener("resize", () => { drawHero(0); drawLab(0); });

    document.querySelectorAll("[data-mode]").forEach((button) => {
      button.addEventListener("click", () => {
        activeMode = button.dataset.mode;
        document.querySelectorAll("[data-mode]").forEach((item) => item.setAttribute("aria-pressed", String(item === button)));
        document.getElementById("modeReadout").textContent =
          (activeMode === "wave" ? "01 / WAVE" : activeMode === "orbit" ? "02 / ORBIT" : "03 / SPECTRUM");
        drawLab(0);
      });
    });

    const motionButton = document.getElementById("motionToggle");
    motionButton.addEventListener("click", () => {
      motionOn = !motionOn;
      motionButton.setAttribute("aria-pressed", String(motionOn));
      motionButton.textContent = motionOn ? "Қозғалысты тоқтату" : "Қозғалысты ойнату";
      if (!motionOn) { drawHero(0); drawLab(0); }
    });

    let audioContext;
    let masterGain;
    let noteTimer;
    let noteIndex = 0;
    let oscillators = [];
    const soundToggle = document.getElementById("soundToggle");
    const soundWave = document.getElementById("soundWave");
    const notes = [220, 277.18, 329.63, 440, 329.63, 277.18, 246.94, 369.99];

    function playNote(frequency) {
      if (!audioContext || !masterGain) return;
      const oscillator = audioContext.createOscillator();
      const gain = audioContext.createGain();
      const now = audioContext.currentTime;
      oscillator.type = "sine";
      oscillator.frequency.value = frequency;
      gain.gain.setValueAtTime(.0001, now);
      gain.gain.exponentialRampToValueAtTime(.18, now + .035);
      gain.gain.exponentialRampToValueAtTime(.0001, now + .42);
      oscillator.connect(gain);
      gain.connect(masterGain);
      oscillator.start(now);
      oscillator.stop(now + .45);
      oscillators.push(oscillator);
      oscillators = oscillators.slice(-12);
    }

    async function startAudio() {
      const AudioContextType = window.AudioContext || window.webkitAudioContext;
      if (!AudioContextType) {
        soundToggle.querySelector("span:last-child").textContent = "Бұл браузер аудионы қолдамайды";
        return;
      }
      audioContext = audioContext || new AudioContextType();
      await audioContext.resume();
      masterGain = audioContext.createGain();
      masterGain.gain.value = .12;
      masterGain.connect(audioContext.destination);
      noteIndex = 0;
      playNote(notes[noteIndex++ % notes.length]);
      noteTimer = window.setInterval(() => playNote(notes[noteIndex++ % notes.length]), 460);
      soundWave.classList.add("is-playing");
      soundToggle.setAttribute("aria-pressed", "true");
      soundToggle.innerHTML = "<span aria-hidden=\"true\">Ⅱ</span><span>Дыбысты тоқтату</span>";
    }

    function stopAudio() {
      if (noteTimer) window.clearInterval(noteTimer);
      noteTimer = undefined;
      if (masterGain && audioContext) {
        masterGain.gain.cancelScheduledValues(audioContext.currentTime);
        masterGain.gain.setTargetAtTime(.0001, audioContext.currentTime, .07);
      }
      soundWave.classList.remove("is-playing");
      soundToggle.setAttribute("aria-pressed", "false");
      soundToggle.innerHTML = "<span aria-hidden=\"true\">▶</span><span>Дыбысты қосу</span>";
    }
    soundToggle.addEventListener("click", () => {
      if (soundToggle.getAttribute("aria-pressed") === "true") stopAudio();
      else startAudio();
    });

    const menuToggle = document.getElementById("menuToggle");
    const mainNav = document.getElementById("mainNav");
    menuToggle.addEventListener("click", () => {
      const open = menuToggle.getAttribute("aria-expanded") !== "true";
      menuToggle.setAttribute("aria-expanded", String(open));
      menuToggle.setAttribute("aria-label", open ? "Мәзірді жабу" : "Мәзірді ашу");
      menuToggle.textContent = open ? "×" : "☰";
      mainNav.classList.toggle("is-open", open);
    });
    mainNav.querySelectorAll("a").forEach((link) => link.addEventListener("click", () => {
      mainNav.classList.remove("is-open");
      menuToggle.setAttribute("aria-expanded", "false");
      menuToggle.setAttribute("aria-label", "Мәзірді ашу");
      menuToggle.textContent = "☰";
    }));

    document.getElementById("themeToggle").addEventListener("click", (event) => {
      const dark = document.body.classList.toggle("dark-theme");
      event.currentTarget.setAttribute("aria-label", dark ? "Күндізгі режимді қосу" : "Түнгі режимді қосу");
      event.currentTarget.setAttribute("aria-pressed", String(dark));
    });

    if (reduceMotion.matches) {
      motionOn = false;
      motionButton.setAttribute("aria-pressed", "false");
      motionButton.textContent = "Қозғалысты ойнату";
      drawHero(0);
      drawLab(0);
    }
  </script>
</body>
</html>
