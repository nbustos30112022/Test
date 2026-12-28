<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#060608" />
  <title>Timing! — Desafío Cronológico</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;900&family=Crimson+Pro:ital,wght@0,400;0,600;0,700;1,400&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-obsidian: #060608;
      --bg-card: #111217;
      --bg-card-elevated: #181a22;
      --gold: #fbbf24;
      --gold-bright: #fde68a;
      --gold-dark: #b45309;
      --accent-cyan: #38bdf8;
      --accent-amber: #fb923c;
      --text-main: #f8fafc;
      --text-soft: #cbd5e1;
      --text-muted: #94a3b8;
      --green: #059669;
      --green-bright: #34d399;
      --red: #dc2626;
      --red-bright: #f87171;
      --shadow: 0 22px 50px rgba(0, 0, 0, 0.9);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      min-height: 100dvh;
      font-family: 'Crimson Pro', Georgia, serif;
      color: var(--text-main);
      background-color: var(--bg-obsidian);
      background-image:
        radial-gradient(circle at 50% 0%, rgba(251, 191, 36, 0.12) 0%, transparent 50%),
        radial-gradient(circle at 85% 90%, rgba(56, 189, 248, 0.08) 0%, transparent 45%),
        repeating-linear-gradient(
          0deg,
          rgba(255, 255, 255, 0.015) 0px,
          rgba(255, 255, 255, 0.015) 1px,
          transparent 1px,
          transparent 96px
        ),
        repeating-linear-gradient(
          90deg,
          rgba(251, 191, 36, 0.015) 0px,
          rgba(251, 191, 36, 0.015) 1px,
          transparent 1px,
          transparent 64px
        );
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 14px;
      overflow-x: hidden;
    }

    .app-shell {
      width: 100%;
      max-width: 510px;
      position: relative;
    }

    /* Top Bar: Wiki Status & Language Switcher */
    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
      gap: 8px;
    }

    .wiki-feed-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: rgba(17, 18, 23, 0.92);
      border: 1px solid rgba(56, 189, 248, 0.35);
      border-radius: 999px;
      padding: 5px 12px;
      font-size: 0.78rem;
      color: var(--accent-cyan);
      letter-spacing: 0.02em;
    }

    .pulse-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--green-bright);
      box-shadow: 0 0 8px var(--green-bright);
      animation: pulse 1.8s infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.45; transform: scale(0.8); }
    }

    .lang-toggle {
      display: inline-flex;
      background: var(--bg-card);
      border: 1px solid rgba(251, 191, 36, 0.45);
      border-radius: 999px;
      padding: 3px;
    }

    .lang-btn {
      background: transparent;
      border: none;
      color: var(--text-muted);
      font-family: 'Cinzel', serif;
      font-size: 0.78rem;
      font-weight: 700;
      padding: 5px 12px;
      border-radius: 999px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .lang-btn.active {
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));
      color: #060608;
    }

    /* Collector's Cover Screen */
    .cover-card {
      background: linear-gradient(165deg, #13151c 0%, #090a0e 100%);
      border: 1.5px solid rgba(251, 191, 36, 0.65);
      border-radius: 20px;
      padding: 26px 20px;
      box-shadow: var(--shadow), inset 0 0 0 4px #090a0e, inset 0 0 0 5px rgba(251, 191, 36, 0.25);
      text-align: center;
      position: relative;
    }

    .emblem {
      width: 72px;
      height: 72px;
      margin: 0 auto 12px;
      border-radius: 50%;
      border: 2px solid var(--gold);
      background: radial-gradient(circle, rgba(251, 191, 36, 0.22), rgba(6, 6, 8, 0.95));
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 0 28px rgba(251, 191, 36, 0.3);
    }

    .emblem svg {
      width: 38px;
      height: 38px;
      stroke: var(--gold-bright);
    }

    .title-main {
      font-family: 'Cinzel', serif;
      font-size: 2.8rem;
      font-weight: 900;
      letter-spacing: 0.06em;
      background: linear-gradient(180deg, #ffffff 0%, var(--gold-bright) 48%, var(--gold) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      line-height: 1.05;
      margin-bottom: 6px;
    }

    .subtitle {
      font-size: 1.12rem;
      color: var(--accent-cyan);
      font-style: italic;
      margin-bottom: 18px;
    }

    .rules-box {
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(251, 191, 36, 0.25);
      border-radius: 12px;
      padding: 13px 15px;
      font-size: 0.98rem;
      line-height: 1.45;
      color: var(--text-soft);
      margin-bottom: 16px;
      text-align: left;
    }

    .rules-box strong {
      color: var(--gold-bright);
    }

    /* Trophy Showcase */
    .trophies-strip {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 18px;
    }

    .trophy-slot {
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid rgba(148, 163, 184, 0.22);
      border-radius: 10px;
      padding: 8px 6px;
      text-align: center;
      opacity: 0.55;
      transition: all 0.25s ease;
    }

    .trophy-slot.unlocked {
      opacity: 1;
      border-color: var(--gold);
      background: linear-gradient(180deg, rgba(251, 191, 36, 0.16), rgba(17, 18, 23, 0.9));
      box-shadow: 0 0 14px rgba(251, 191, 36, 0.2);
    }

    .trophy-icon {
      font-size: 1.35rem;
      display: block;
      margin-bottom: 2px;
    }

    .trophy-pts {
      font-family: 'Cinzel', serif;
      font-size: 0.76rem;
      font-weight: 700;
      color: var(--gold-bright);
      display: block;
    }

    .trophy-name {
      font-size: 0.75rem;
      color: var(--text-soft);
      display: block;
    }

    .level-label {
      font-family: 'Cinzel', serif;
      font-size: 0.82rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--gold);
      margin-bottom: 9px;
      display: block;
    }

    .level-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 20px;
    }

    .level-option {
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(251, 191, 36, 0.3);
      border-radius: 10px;
      padding: 10px 6px;
      color: var(--text-main);
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .level-option.selected {
      background: rgba(251, 191, 36, 0.18);
      border-color: var(--gold-bright);
      box-shadow: 0 0 16px rgba(251, 191, 36, 0.25);
    }

    .level-option .lvl-num {
      font-family: 'Cinzel', serif;
      font-weight: 700;
      font-size: 0.85rem;
      color: var(--gold-bright);
      display: block;
    }

    .level-option .lvl-name {
      font-size: 0.86rem;
      color: var(--text-soft);
      display: block;
      margin-top: 2px;
    }

    .btn-primary {
      width: 100%;
      padding: 15px 20px;
      font-family: 'Cinzel', serif;
      font-size: 1.08rem;
      font-weight: 900;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: #060608;
      background: linear-gradient(180deg, var(--gold-bright) 0%, var(--gold) 55%, #d97706 100%);
      border: none;
      border-radius: 12px;
      cursor: pointer;
      box-shadow: 0 8px 24px rgba(251, 191, 36, 0.35);
      transition: transform 0.14s ease;
    }

    .btn-primary:active {
      transform: scale(0.98);
    }

    /* Game Header HUD */
    .hud {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: var(--bg-card);
      border: 1px solid rgba(251, 191, 36, 0.45);
      border-radius: 14px;
      padding: 10px 14px;
      margin-bottom: 10px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.75);
    }

    .hud-brand {
      font-family: 'Cinzel', serif;
      font-weight: 900;
      font-size: 1.25rem;
      color: var(--gold-bright);
    }

    .hud-stats {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .stat-pill {
      background: #07080b;
      border: 1px solid rgba(251, 191, 36, 0.3);
      border-radius: 10px;
      padding: 5px 10px;
      text-align: center;
      position: relative;
    }

    .stat-pill span.lbl {
      display: block;
      font-size: 0.66rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--text-muted);
    }

    .stat-pill strong {
      font-family: 'Cinzel', serif;
      font-size: 1.12rem;
      color: var(--gold-bright);
    }

    .stat-pill.cyan strong {
      color: var(--accent-cyan);
    }

    /* Milestone Progress Bar */
    .milestone-bar-wrap {
      background: var(--bg-card);
      border: 1px solid rgba(251, 191, 36, 0.25);
      border-radius: 10px;
      padding: 7px 12px;
      margin-bottom: 12px;
    }

    .milestone-top {
      display: flex;
      justify-content: space-between;
      font-size: 0.78rem;
      color: var(--text-soft);
      margin-bottom: 5px;
    }

    .milestone-top strong {
      color: var(--gold-bright);
    }

    .progress-track {
      width: 100%;
      height: 6px;
      background: #060608;
      border-radius: 999px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      width: 20%;
      background: linear-gradient(90deg, var(--accent-cyan), var(--gold));
      border-radius: 999px;
      transition: width 0.35s ease;
    }

    /* Prize Toast Banner */
    .prize-toast {
      background: linear-gradient(135deg, #78350f 0%, #b45309 50%, #78350f 100%);
      border: 1.5px solid var(--gold-bright);
      border-radius: 12px;
      padding: 10px 14px;
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      gap: 10px;
      box-shadow: 0 0 25px rgba(251, 191, 36, 0.45);
      animation: popIn 0.35s cubic-bezier(0.16, 1, 0.3, 1);
    }

    @keyframes popIn {
      from { opacity: 0; transform: scale(0.92) translateY(-6px); }
      to { opacity: 1; transform: scale(1) translateY(0); }
    }

    .prize-toast-icon {
      font-size: 1.8rem;
    }

    .prize-toast-text strong {
      font-family: 'Cinzel', serif;
      color: var(--gold-bright);
      display: block;
      font-size: 0.92rem;
    }

    .prize-toast-text span {
      font-size: 0.88rem;
      color: #fffbeb;
    }

    /* Floating score animation */
    .float-delta {
      position: absolute;
      right: 4px;
      top: -6px;
      font-family: 'Cinzel', serif;
      font-weight: 900;
      font-size: 1.4rem;
      pointer-events: none;
      animation: floatUp 1.15s cubic-bezier(0.16, 1, 0.3, 1) forwards;
      text-shadow: 0 2px 10px rgba(0, 0, 0, 0.95);
      z-index: 20;
    }

    .float-delta.plus { color: var(--green-bright); }
    .float-delta.minus { color: var(--red-bright); }

    @keyframes floatUp {
      0% { opacity: 0; transform: translateY(8px) scale(0.85); }
      20% { opacity: 1; transform: translateY(-4px) scale(1.12); }
      100% { opacity: 0; transform: translateY(-36px) scale(1); }
    }

    /* Dark High-Contrast Question Card */
    .question-card {
      background: linear-gradient(180deg, var(--bg-card-elevated) 0%, var(--bg-card) 100%);
      color: var(--text-main);
      border: 1.5px solid rgba(251, 191, 36, 0.55);
      border-radius: 18px;
      padding: 18px 18px 20px;
      box-shadow: var(--shadow);
      position: relative;
      overflow: hidden;
    }

    .card-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--accent-cyan);
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
      padding-bottom: 8px;
      margin-bottom: 12px;
    }

    .source-tag {
      color: var(--gold-bright);
      font-size: 0.74rem;
    }

    .wiki-photo-frame {
      width: 100%;
      height: 160px;
      border-radius: 12px;
      border: 1px solid rgba(251, 191, 36, 0.25);
      background: #08090c;
      margin-bottom: 14px;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
    }

    .wiki-photo-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: opacity 0.3s ease;
    }

    .wiki-photo-placeholder {
      font-size: 0.88rem;
      font-style: italic;
      color: var(--text-muted);
      padding: 12px;
      text-align: center;
    }

    .event-title {
      font-family: 'Cinzel', serif;
      font-size: 1.32rem;
      font-weight: 700;
      line-height: 1.28;
      color: #ffffff;
      margin-bottom: 7px;
    }

    .event-hint {
      font-size: 1.03rem;
      color: var(--text-soft);
      line-height: 1.4;
      margin-bottom: 15px;
    }

    .prompt-banner {
      background: rgba(56, 189, 248, 0.1);
      border-left: 3px solid var(--accent-cyan);
      color: #e0f2fe;
      padding: 8px 12px;
      font-weight: 600;
      font-size: 0.98rem;
      margin-bottom: 14px;
      border-radius: 0 8px 8px 0;
    }

    /* Tactile Choice Buttons */
    .choices-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .choice-btn {
      background: linear-gradient(180deg, #1e222d 0%, #0d0f14 100%);
      color: var(--text-main);
      border: 1.5px solid rgba(251, 191, 36, 0.55);
      border-radius: 12px;
      padding: 15px 10px;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 4px;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.6);
      transition: transform 0.12s ease, border-color 0.2s ease, background 0.2s ease;
    }

    .choice-btn:active:not(:disabled) {
      transform: translateY(2px) scale(0.98);
    }

    .choice-btn:disabled {
      cursor: default;
      opacity: 0.6;
    }

    .choice-dir {
      font-family: 'Cinzel', serif;
      font-size: 0.84rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--gold-bright);
    }

    .choice-year {
      font-family: 'Cinzel', serif;
      font-size: 1.28rem;
      font-weight: 900;
      color: #ffffff;
    }

    /* Result Banner */
    .result-panel {
      margin-top: 14px;
      border-radius: 12px;
      padding: 13px 14px;
      color: #ffffff;
      animation: fadeIn 0.25s ease;
    }

    .result-panel.correct {
      background: linear-gradient(135deg, #065f46 0%, #064e3b 100%);
      border: 1.5px solid var(--green-bright);
    }

    .result-panel.wrong {
      background: linear-gradient(135deg, #991b1b 0%, #7f1d1d 100%);
      border: 1.5px solid var(--red-bright);
    }

    .result-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-family: 'Cinzel', serif;
      font-weight: 700;
      font-size: 1.05rem;
      margin-bottom: 5px;
    }

    .result-fact {
      font-size: 0.96rem;
      line-height: 1.38;
      color: #f8fafc;
      margin-bottom: 12px;
    }

    .result-actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .btn-wiki {
      flex: 1;
      min-width: 140px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      padding: 10px 12px;
      background: rgba(0, 0, 0, 0.35);
      border: 1px solid rgba(255, 255, 255, 0.55);
      border-radius: 9px;
      color: #ffffff;
      text-decoration: none;
      font-family: 'Cinzel', serif;
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.04em;
    }

    .btn-next {
      flex: 1;
      min-width: 130px;
      padding: 10px 14px;
      background: var(--gold-bright);
      color: #060608;
      border: none;
      border-radius: 9px;
      font-family: 'Cinzel', serif;
      font-size: 0.86rem;
      font-weight: 900;
      cursor: pointer;
    }

    /* Game Over Screen */
    .gameover-score {
      font-family: 'Cinzel', serif;
      font-size: 2.3rem;
      font-weight: 900;
      color: var(--gold-bright);
      margin: 10px 0;
    }

    .hidden {
      display: none !important;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <!-- Top Bar -->
    <div class="top-bar">
      <div class="wiki-feed-badge" id="wiki-feed-status">
        <span class="pulse-dot"></span>
        <span id="txt-feed-count">Wikipedia: 29 hitos listos</span>
      </div>
      <div class="lang-toggle" role="group" aria-label="Language">
        <button class="lang-btn active" id="btn-es" onclick="setLanguage('es')">ES</button>
        <button class="lang-btn" id="btn-en" onclick="setLanguage('en')">EN</button>
      </div>
    </div>

    <!-- START / COVER SCREEN -->
    <section id="screen-start" class="cover-card">
      <div class="emblem" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">
          <circle cx="12" cy="12" r="9"></circle>
          <polyline points="12 7 12 12 15 14"></polyline>
          <path d="M5 3L3 5M19 3l2 2"></path>
        </svg>
      </div>
      <h1 class="title-main">Timing!</h1>
      <p class="subtitle" id="txt-subtitle">Archivo cronológico infinito impulsado por Wikipedia</p>

      <div class="rules-box" id="txt-rules">
        Empiezas con <strong>10 puntos</strong>. Decide si cada hito ocurrió <strong>antes o después</strong> de la fecha indicada. El archivo incorpora nuevas efemérides reales desde <strong>Wikipedia</strong> mientras juegas y desbloquea premios al llegar a <strong>50, 100 y 1000 puntos</strong>.
      </div>

      <!-- Trophy Showcase -->
      <div class="trophies-strip" id="start-trophies">
        <div class="trophy-slot" data-prize="50">
          <span class="trophy-icon">🥉</span>
          <span class="trophy-pts">50 PTS</span>
          <span class="trophy-name" id="prize-name-50">Reloj de Bronce</span>
        </div>
        <div class="trophy-slot" data-prize="100">
          <span class="trophy-icon">🥈</span>
          <span class="trophy-pts">100 PTS</span>
          <span class="trophy-name" id="prize-name-100">Astrolabio de Plata</span>
        </div>
        <div class="trophy-slot" data-prize="1000">
          <span class="trophy-icon">👑</span>
          <span class="trophy-pts">1000 PTS</span>
          <span class="trophy-name" id="prize-name-1000">Cronómetro Eterno</span>
        </div>
      </div>

      <span class="level-label" id="txt-select-level">Elige tu nivel de inicio</span>
      <div class="level-grid">
        <button class="level-option selected" data-lvl="1" onclick="selectStartLevel(1)">
          <span class="lvl-num" id="lbl-lvl1-num">Nivel 1</span>
          <span class="lvl-name" id="lbl-lvl1-name">Aprendiz</span>
        </button>
        <button class="level-option" data-lvl="2" onclick="selectStartLevel(2)">
          <span class="lvl-num" id="lbl-lvl2-num">Nivel 2</span>
          <span class="lvl-name" id="lbl-lvl2-name">Historiador</span>
        </button>
        <button class="level-option" data-lvl="3" onclick="selectStartLevel(3)">
          <span class="lvl-num" id="lbl-lvl3-num">Nivel 3</span>
          <span class="lvl-name" id="lbl-lvl3-name">Erudito</span>
        </button>
      </div>

      <button class="btn-primary" id="btn-start" onclick="startGame()">Comenzar partida</button>
    </section>

    <!-- GAMEPLAY SCREEN -->
    <section id="screen-game" class="hidden">
      <div class="hud">
        <div class="hud-brand">Timing!</div>
        <div class="hud-stats">
          <div class="stat-pill cyan">
            <span class="lbl" id="hud-lvl-lbl">Nivel</span>
            <strong id="hud-level">1</strong>
          </div>
          <div class="stat-pill">
            <span class="lbl" id="hud-streak-lbl">Racha</span>
            <strong id="hud-streak">0</strong>
          </div>
          <div class="stat-pill" id="points-pill">
            <span class="lbl" id="hud-pts-lbl">Puntos</span>
            <strong id="hud-points">10</strong>
          </div>
        </div>
      </div>

      <!-- Next Prize Progress -->
      <div class="milestone-bar-wrap">
        <div class="milestone-top">
          <span id="txt-next-prize">Próximo premio: <strong>Reloj de Bronce (50 pts)</strong></span>
          <span id="txt-best-score">Récord: 10</span>
        </div>
        <div class="progress-track">
          <div class="progress-fill" id="prize-progress-fill"></div>
        </div>
      </div>

      <!-- Prize Unlocked Notification -->
      <div id="prize-toast" class="prize-toast hidden">
        <div class="prize-toast-icon" id="prize-toast-icon">🥉</div>
        <div class="prize-toast-text">
          <strong id="prize-toast-title">¡Premio Desbloqueado!</strong>
          <span id="prize-toast-desc">Has alcanzado 50 puntos: Reloj de Bronce</span>
        </div>
      </div>

      <article class="question-card">
        <div class="card-meta">
          <span id="card-category">Ciencia</span>
          <span class="source-tag" id="card-counter">Hito #1</span>
        </div>

        <div class="wiki-photo-frame" id="wiki-image-box">
          <div class="wiki-photo-placeholder" id="wiki-img-status">Consultando archivo ilustrado...</div>
        </div>

        <h2 class="event-title" id="event-title">Invención de la imprenta de tipos móviles</h2>
        <p class="event-hint" id="event-hint">Johannes Gutenberg perfecciona la prensa mecánica en Maguncia.</p>

        <div class="prompt-banner" id="prompt-question">¿Cuándo ocurrió este acontecimiento?</div>

        <div class="choices-grid">
          <button class="choice-btn" id="btn-before" onclick="submitAnswer('before')">
            <span class="choice-dir" id="lbl-before">Antes de</span>
            <span class="choice-year" id="year-before">1455</span>
          </button>
          <button class="choice-btn" id="btn-after" onclick="submitAnswer('after')">
            <span class="choice-dir" id="lbl-after">Después de</span>
            <span class="choice-year" id="year-after">1455</span>
          </button>
        </div>

        <div id="result-panel" class="result-panel hidden">
          <div class="result-header">
            <span id="result-badge">¡Correcto! +1 pt</span>
            <span id="result-exact-year">1440</span>
          </div>
          <p class="result-fact" id="result-fact">Gutenberg desarrolló su imprenta alrededor del año 1440.</p>
          <div class="result-actions">
            <a id="btn-wiki-link" class="btn-wiki" href="https://es.wikipedia.org" target="_blank" rel="noopener noreferrer">
              Leer más en Wikipedia ↗
            </a>
            <button class="btn-next" id="btn-next" onclick="nextQuestion()">Siguiente →</button>
          </div>
        </div>
      </article>
    </section>

    <!-- GAME OVER SCREEN -->
    <section id="screen-gameover" class="cover-card hidden">
      <h2 class="title-main" id="go-title" style="font-size: 2.1rem;">Archivo Cerrado</h2>
      <p class="subtitle" id="go-subtitle">Te has quedado sin puntos en la biblioteca</p>
      <div class="gameover-score" id="go-hits">0</div>
      <p class="rules-box" id="go-summary" style="text-align: center;">
        Aciertos totales en esta sesión.
      </p>
      <div class="trophies-strip" id="gameover-trophies"></div>
      <button class="btn-primary" id="btn-restart" onclick="resetToMenu()">Volver a jugar</button>
    </section>
  </div>

  <script>
    const BASE_EVENTS = [
      {
        year: -400000,
        wiki: { es: "Dominio_del_fuego_por_los_primeros_humanos", en: "Control_of_fire_by_early_humans" },
        es: { cat: "Prehistoria", title: "Dominio controlado del fuego", hint: "Los primeros homínidos logran encender y mantener hogueras de forma habitual.", fact: "Evidencias arqueológicas sitúan el uso habitual del fuego hace unos 400.000 años." },
        en: { cat: "Prehistory", title: "Controlled use of fire", hint: "Early hominins begin lighting and maintaining campfires regularly.", fact: "Archaeological evidence places habitual fire control around 400,000 BCE." }
      },
      {
        year: -3200,
        wiki: { es: "Escritura_cuneiforme", en: "Cuneiform" },
        es: { cat: "Antigüedad", title: "Invención de la escritura cuneiforme", hint: "Tablillas de arcilla en Mesopotamia inauguran los registros escritos.", fact: "Surgió en Sumeria hacia el 3200 a.C. para llevar registros administrativos." },
        en: { cat: "Antiquity", title: "Invention of cuneiform writing", hint: "Clay tablets in Mesopotamia inaugurate written human records.", fact: "Developed in Sumer around 3200 BCE for administrative accounting." }
      },
      {
        year: -2560,
        wiki: { es: "Gran_Pirámide_de_Guiza", en: "Great_Pyramid_of_Giza" },
        es: { cat: "Arquitectura", title: "Finalización de la Gran Pirámide de Guiza", hint: "Monumental tumba erigida para el faraón Keops en Egipto.", fact: "Fue completada alrededor del año 2560 a.C. y fue la estructura más alta durante milenios." },
        en: { cat: "Architecture", title: "Completion of the Great Pyramid of Giza", hint: "Monumental tomb built for Pharaoh Khufu in Egypt.", fact: "Completed around 2560 BCE, it remained the tallest structure for millennia." }
      },
      {
        year: -776,
        wiki: { es: "Juegos_Olímpicos_en_la_Antigüedad", en: "Ancient_Olympic_Games" },
        es: { cat: "Cultura", title: "Primeros Juegos Olímpicos de la Antigüedad", hint: "Competencias atléticas celebradas en Olimpia en honor a Zeus.", fact: "La primera edición documentada se celebró en Grecia en el 776 a.C." },
        en: { cat: "Culture", title: "First Ancient Olympic Games", hint: "Athletic competitions held in Olympia in honor of Zeus.", fact: "The first recorded edition took place in Greece in 776 BCE." }
      },
      {
        year: -44,
        wiki: { es: "Asesinato_de_Julio_César", en: "Assassination_of_Julius_Caesar" },
        es: { cat: "Política", title: "Asesinato de Julio César en Roma", hint: "Conspiración senatorial ejecutada durante los idus de marzo.", fact: "Ocurrió el 15 de marzo del año 44 a.C. en el Teatro de Pompeyo." },
        en: { cat: "Politics", title: "Assassination of Julius Caesar", hint: "Senatorial conspiracy carried out on the Ides of March.", fact: "Took place on March 15, 44 BCE, at the Theatre of Pompey." }
      },
      {
        year: 105,
        wiki: { es: "Historia_del_papel", en: "History_of_paper" },
        es: { cat: "Invenciones", title: "Perfeccionamiento del papel en China", hint: "Cai Lun presenta un método usando corteza de morera, cáñamo y trapos.", fact: "Fue presentado ante la corte imperial Han en el año 105 d.C." },
        en: { cat: "Inventions", title: "Refinement of papermaking in China", hint: "Cai Lun presents a method using mulberry bark, hemp, and rags.", fact: "Presented to the Han imperial court in 105 CE." }
      },
      {
        year: 476,
        wiki: { es: "Caída_del_Imperio_romano_de_Occidente", en: "Fall_of_the_Western_Roman_Empire" },
        es: { cat: "Historia", title: "Caída del Imperio romano de Occidente", hint: "El caudillo germánico Odoacro depone al joven emperador Rómulo Augústulo.", fact: "Sucedió en el año 476, marcando tradicionalmente el fin de la Edad Antigua." },
        en: { cat: "History", title: "Fall of the Western Roman Empire", hint: "Germanic leader Odoacer deposes young Emperor Romulus Augustulus.", fact: "Occurred in 476 CE, traditionally marking the end of Classical Antiquity." }
      },
      {
        year: 1088,
        wiki: { es: "Universidad_de_Bolonia", en: "University_of_Bologna" },
        es: { cat: "Educación", title: "Fundación de la Universidad de Bolonia", hint: "Considerada la universidad en funcionamiento continuo más antigua de Europa.", fact: "Inició su actividad académica organizada en el año 1088 en Italia." },
        en: { cat: "Education", title: "Founding of the University of Bologna", hint: "Considered the oldest continuously operating university in Europe.", fact: "Began organized academic activity in 1088 in Italy." }
      },
      {
        year: 1215,
        wiki: { es: "Carta_Magna", en: "Magna_Carta" },
        es: { cat: "Derecho", title: "Firma de la Carta Magna en Inglaterra", hint: "El rey Juan sin Tierra acepta límites legales frente a los barones.", fact: "Fue sellada en Runnymede en junio de 1215." },
        en: { cat: "Law", title: "Sealing of Magna Carta in England", hint: "King John accepts legal limits imposed by rebel barons.", fact: "Sealed at Runnymede in June 1215." }
      },
      {
        year: 1440,
        wiki: { es: "Imprenta", en: "Printing_press" },
        es: { cat: "Tecnología", title: "Imprenta de tipos móviles de Gutenberg", hint: "Revolucionó la difusión del conocimiento escrito en Europa.", fact: "Johannes Gutenberg la desarrolló alrededor de 1440 en Maguncia." },
        en: { cat: "Technology", title: "Gutenberg's movable-type printing press", hint: "Revolutionized the spread of written knowledge across Europe.", fact: "Johannes Gutenberg developed it around 1440 in Mainz." }
      },
      {
        year: 1453,
        wiki: { es: "Caída_de_Constantinopla", en: "Fall_of_Constantinople" },
        es: { cat: "Historia", title: "Caída de Constantinopla", hint: "Las tropas otomanas de Mehmed II conquistan la capital bizantina.", fact: "Ocurrió el 29 de mayo de 1453, poniendo fin al Imperio bizantino." },
        en: { cat: "History", title: "Fall of Constantinople", hint: "Ottoman forces led by Mehmed II capture the Byzantine capital.", fact: "Occurred on May 29, 1453, ending the Byzantine Empire." }
      },
      {
        year: 1492,
        wiki: { es: "Descubrimiento_de_América", en: "Voyages_of_Christopher_Columbus" },
        es: { cat: "Exploración", title: "Llegada de Cristóbal Colón a América", hint: "La expedición castellana desembarca en la isla de Guanahani.", fact: "El desembarco ocurrió el 12 de octubre de 1492." },
        en: { cat: "Exploration", title: "Christopher Columbus reaches the Americas", hint: "The Castilian expedition makes landfall at Guanahani.", fact: "Landfall took place on October 12, 1492." }
      },
      {
        year: 1517,
        wiki: { es: "Las_noventa_y_cinco_tesis", en: "Ninety-five_Theses" },
        es: { cat: "Religión", title: "Las 95 tesis de Martín Lutero", hint: "Documento crítico contra las indulgencias que inició la Reforma protestante.", fact: "Fueron divulgadas en Wittenberg en octubre de 1517." },
        en: { cat: "Religion", title: "Martin Luther's Ninety-five Theses", hint: "Critique of indulgences that sparked the Protestant Reformation.", fact: "Published in Wittenberg in October 1517." }
      },
      {
        year: 1543,
        wiki: { es: "De_revolutionibus_orbium_coelestium", en: "De_revolutionibus_orbium_coelestium" },
        es: { cat: "Astronomía", title: "Modelo heliocéntrico de Copérnico", hint: "Publicación de 'De revolutionibus', situando al Sol en el centro.", fact: "Nicolás Copérnico publicó su obra fundamental en 1543." },
        en: { cat: "Astronomy", title: "Copernicus publishes heliocentric model", hint: "Publication of 'De revolutionibus', placing the Sun at the center.", fact: "Nicolaus Copernicus published his landmark treatise in 1543." }
      },
      {
        year: 1609,
        wiki: { es: "Galileo_Galilei", en: "Galileo_Galilei" },
        es: { cat: "Astronomía", title: "Galileo apunta su telescopio al cielo", hint: "Descubre las lunas de Júpiter y los cráteres de la Luna.", fact: "Galileo comenzó sus observaciones astronómicas telescópicas en 1609." },
        en: { cat: "Astronomy", title: "Galileo turns his telescope to the sky", hint: "Discovers Jupiter's moons and the craters of the Moon.", fact: "Galileo began telescopic astronomical observations in 1609." }
      },
      {
        year: 1687,
        wiki: { es: "Philosophiæ_naturalis_principia_mathematica", en: "Philosophiæ_Naturalis_Principia_Mathematica" },
        es: { cat: "Física", title: "Publicación de los 'Principia' de Newton", hint: "Formula las leyes del movimiento y la gravitación universal.", fact: "Isaac Newton publicó la obra en julio de 1687." },
        en: { cat: "Physics", title: "Publication of Newton's 'Principia'", hint: "Formulates the laws of motion and universal gravitation.", fact: "Isaac Newton published the work in July 1687." }
      },
      {
        year: 1769,
        wiki: { es: "Máquina_de_vapor_de_Watt", en: "Watt_steam_engine" },
        es: { cat: "Industria", title: "Patente de la máquina de vapor de James Watt", hint: "El condensador separado dispara la eficiencia de la Revolución Industrial.", fact: "James Watt obtuvo su patente clave en 1769." },
        en: { cat: "Industry", title: "James Watt patents improved steam engine", hint: "The separate condenser accelerates the Industrial Revolution.", fact: "James Watt secured his pivotal patent in 1769." }
      },
      {
        year: 1789,
        wiki: { es: "Toma_de_la_Bastilla", en: "Storming_of_the_Bastille" },
        es: { cat: "Historia", title: "Toma de la Bastilla en París", hint: "Símbolo del estallido de la Revolución francesa.", fact: "Ocurrió el 14 de julio de 1789." },
        en: { cat: "History", title: "Storming of the Bastille in Paris", hint: "Flashpoint symbol of the French Revolution.", fact: "Occurred on July 14, 1789." }
      },
      {
        year: 1796,
        wiki: { es: "Edward_Jenner", en: "Edward_Jenner" },
        es: { cat: "Medicina", title: "Primera vacuna contra la viruela", hint: "Edward Jenner inocula virus vacuno para inmunizar contra la viruela.", fact: "Jenner realizó su experimento pionero en mayo de 1796." },
        en: { cat: "Medicine", title: "First smallpox vaccination", hint: "Edward Jenner inoculates cowpox to protect against smallpox.", fact: "Jenner performed his pioneering inoculation in May 1796." }
      },
      {
        year: 1859,
        wiki: { es: "El_origen_de_las_especies", en: "On_the_Origin_of_Species" },
        es: { cat: "Biología", title: "Publicación de 'El origen de las especies'", hint: "Charles Darwin expone la teoría de la evolución por selección natural.", fact: "El libro salió a la venta en Londres en noviembre de 1859." },
        en: { cat: "Biology", title: "Publication of 'On the Origin of Species'", hint: "Charles Darwin sets out evolution by natural selection.", fact: "Published in London in November 1859." }
      },
      {
        year: 1876,
        wiki: { es: "Teléfono", en: "Telephone" },
        es: { cat: "Comunicaciones", title: "Primera patente del teléfono", hint: "Alexander Graham Bell transmite la voz humana por cable eléctrico.", fact: "La patente estadounidense fue concedida en marzo de 1876." },
        en: { cat: "Communications", title: "First telephone patent granted", hint: "Alexander Graham Bell transmits speech over electrical wire.", fact: "The U.S. patent was granted in March 1876." }
      },
      {
        year: 1895,
        wiki: { es: "Rayos_X", en: "X-ray" },
        es: { cat: "Física", title: "Descubrimiento de los rayos X", hint: "Wilhelm Röntgen observa una radiación capaz de atravesar tejidos blandos.", fact: "Röntgen los descubrió en noviembre de 1895." },
        en: { cat: "Physics", title: "Discovery of X-rays", hint: "Wilhelm Röntgen observes radiation passing through soft tissue.", fact: "Röntgen discovered X-rays in November 1895." }
      },
      {
        year: 1903,
        wiki: { es: "Hermanos_Wright", en: "Wright_brothers" },
        es: { cat: "Aviación", title: "Primer vuelo propulsado de los hermanos Wright", hint: "El Wright Flyer despega en Kitty Hawk, Carolina del Norte.", fact: "El histórico vuelo ocurrió el 17 de diciembre de 1903." },
        en: { cat: "Aviation", title: "First powered flight by the Wright brothers", hint: "The Wright Flyer lifts off at Kitty Hawk, North Carolina.", fact: "Took place on December 17, 1903." }
      },
      {
        year: 1928,
        wiki: { es: "Penicilina", en: "Penicillin" },
        es: { cat: "Medicina", title: "Descubrimiento de la penicilina", hint: "Alexander Fleming observa el efecto antibacteriano del hongo Penicillium.", fact: "Fleming realizó el hallazgo en septiembre de 1928." },
        en: { cat: "Medicine", title: "Discovery of penicillin", hint: "Alexander Fleming notices antibacterial action from Penicillium mold.", fact: "Fleming made the discovery in September 1928." }
      },
      {
        year: 1953,
        wiki: { es: "Ácido_desoxirribonucleico", en: "DNA" },
        es: { cat: "Genética", title: "Estructura de doble hélice del ADN", hint: "Watson, Crick, Franklin y Wilkins desvelan la arquitectura molecular genética.", fact: "El artículo clave se publicó en la revista Nature en abril de 1953." },
        en: { cat: "Genetics", title: "Double-helix structure of DNA", hint: "Watson, Crick, Franklin, and Wilkins reveal DNA's molecular structure.", fact: "The landmark paper was published in Nature in April 1953." }
      },
      {
        year: 1957,
        wiki: { es: "Sputnik_1", en: "Sputnik_1" },
        es: { cat: "Espacio", title: "Lanzamiento del satélite Sputnik 1", hint: "Primer satélite artificial puesto en órbita terrestre.", fact: "Fue lanzado por la Unión Soviética el 4 de octubre de 1957." },
        en: { cat: "Space", title: "Launch of Sputnik 1 satellite", hint: "First artificial satellite placed into Earth orbit.", fact: "Launched by the Soviet Union on October 4, 1957." }
      },
      {
        year: 1969,
        wiki: { es: "Apolo_11", en: "Apollo_11" },
        es: { cat: "Espacio", title: "Llegada del Apolo 11 a la Luna", hint: "Neil Armstrong y Buzz Aldrin caminan sobre la superficie lunar.", fact: "El alunizaje ocurrió el 20 de julio de 1969." },
        en: { cat: "Space", title: "Apollo 11 Moon landing", hint: "Neil Armstrong and Buzz Aldrin walk on the lunar surface.", fact: "The lunar landing occurred on July 20, 1969." }
      },
      {
        year: 1989,
        wiki: { es: "World_Wide_Web", en: "World_Wide_Web" },
        es: { cat: "Informática", title: "Propuesta inicial de la World Wide Web", hint: "Tim Berners-Lee diseña el sistema de hipertexto en el CERN.", fact: "Berners-Lee redactó la propuesta original en marzo de 1989." },
        en: { cat: "Computing", title: "Initial proposal of the World Wide Web", hint: "Tim Berners-Lee drafts a hypertext information system at CERN.", fact: "Berners-Lee wrote the original proposal in March 1989." }
      },
      {
        year: 2007,
        wiki: { es: "IPhone_(1.ª_generación)", en: "IPhone_(1st_generation)" },
        es: { cat: "Tecnología", title: "Presentación del primer iPhone", hint: "Popularizó los teléfonos inteligentes con pantalla táctil capacitiva.", fact: "Fue presentado por Steve Jobs en enero de 2007." },
        en: { cat: "Technology", title: "Unveiling of the first iPhone", hint: "Popularized capacitive touchscreen smartphones worldwide.", fact: "Introduced by Steve Jobs in January 2007." }
      }
    ];

    const PRIZES = [
      { threshold: 50, icon: "🥉", es: "Reloj de Bronce", en: "Bronze Timepiece" },
      { threshold: 100, icon: "🥈", es: "Astrolabio de Plata", en: "Silver Astrolabe" },
      { threshold: 1000, icon: "👑", es: "Cronómetro Eterno", en: "Eternal Chronometer" }
    ];

    const UI_STRINGS = {
      es: {
        subtitle: "Archivo cronológico infinito impulsado por Wikipedia",
        rules: "Empiezas con <strong>10 puntos</strong>. Decide si cada hito ocurrió <strong>antes o después</strong> de la fecha indicada. El archivo incorpora nuevas efemérides reales desde <strong>Wikipedia</strong> mientras juegas y desbloquea premios al llegar a <strong>50, 100 y 1000 puntos</strong>.",
        feedCount: (n) => `Wikipedia: ${n} hitos en archivo`,
        selectLevel: "Elige tu nivel de inicio",
        lvl1Num: "Nivel 1", lvl1Name: "Aprendiz",
        lvl2Num: "Nivel 2", lvl2Name: "Historiador",
        lvl3Num: "Nivel 3", lvl3Name: "Erudito",
        startBtn: "Comenzar partida",
        hudLvl: "Nivel",
        hudStreak: "Racha",
        hudPts: "Puntos",
        nextPrize: (name, pts) => `Próximo premio: <strong>${name} (${pts} pts)</strong>`,
        allPrizes: "<strong>¡Todos los premios desbloqueados!</strong>",
        bestScore: (n) => `Récord: ${n}`,
        prizeUnlockedTitle: "¡Premio Desbloqueado!",
        prizeUnlockedDesc: (pts, name) => `Alcanzaste ${pts} puntos: ${name}`,
        counter: (n, isLive) => isLive ? `Wikipedia En Vivo · #${n}` : `Hito #${n}`,
        imgLoading: "Consultando archivo ilustrado...",
        imgFallback: "Documento histórico sin fotografía disponible",
        prompt: "¿Cuándo ocurrió este acontecimiento?",
        before: "Antes de",
        after: "Después de",
        correctBadge: (pts) => `¡Correcto! +${pts} pt${pts > 1 ? 's' : ''}`,
        wrongBadge: (pts) => `Incorrecto -${pts} pt${pts > 1 ? 's' : ''}`,
        wikiBtn: "Leer más en Wikipedia ↗",
        nextBtn: "Siguiente →",
        goTitle: "Archivo Cerrado",
        goSubtitle: "Te has quedado sin puntos en la biblioteca",
        goSummary: (hits, maxPts, lvl) => `Lograste <strong>${hits} aciertos</strong>, un pico de <strong>${maxPts} puntos</strong> y alcanzaste el <strong>Nivel ${lvl}</strong>.`,
        restartBtn: "Volver a jugar"
      },
      en: {
        subtitle: "Infinite chronological archive powered by Wikipedia",
        rules: "You start with <strong>10 points</strong>. Decide whether each milestone happened <strong>before or after</strong> the given year. The archive streams new historical milestones from <strong>Wikipedia</strong> as you play and unlocks prizes at <strong>50, 100, and 1000 points</strong>.",
        feedCount: (n) => `Wikipedia: ${n} milestones loaded`,
        selectLevel: "Choose your starting level",
        lvl1Num: "Level 1", lvl1Name: "Apprentice",
        lvl2Num: "Level 2", lvl2Name: "Historian",
        lvl3Num: "Level 3", lvl3Name: "Scholar",
        startBtn: "Start Game",
        hudLvl: "Level",
        hudStreak: "Streak",
        hudPts: "Points",
        nextPrize: (name, pts) => `Next prize: <strong>${name} (${pts} pts)</strong>`,
        allPrizes: "<strong>All prizes unlocked!</strong>",
        bestScore: (n) => `Peak: ${n}`,
        prizeUnlockedTitle: "Prize Unlocked!",
        prizeUnlockedDesc: (pts, name) => `You reached ${pts} points: ${name}`,
        counter: (n, isLive) => isLive ? `Live Wikipedia · #${n}` : `Milestone #${n}`,
        imgLoading: "Searching illustrated archive...",
        imgFallback: "Historical record without available photo",
        prompt: "When did this milestone occur?",
        before: "Before",
        after: "After",
        correctBadge: (pts) => `Correct! +${pts} pt${pts > 1 ? 's' : ''}`,
        wrongBadge: (pts) => `Incorrect -${pts} pt${pts > 1 ? 's' : ''}`,
        wikiBtn: "Read more on Wikipedia ↗",
        nextBtn: "Next →",
        goTitle: "Archive Closed",
        goSubtitle: "You ran out of points in the library",
        goSummary: (hits, maxPts, lvl) => `You scored <strong>${hits} correct answers</strong>, peaked at <strong>${maxPts} points</strong>, and reached <strong>Level ${lvl}</strong>.`,
        restartBtn: "Play Again"
      }
    };

    let state = {
      lang: 'es',
      startLevel: 1,
      level: 1,
      points: 10,
      peakPoints: 10,
      streak: 0,
      hits: 0,
      round: 0,
      allEvents: [...BASE_EVENTS],
      seenKeys: new Set(BASE_EVENTS.map(e => `${e.year}:${e.wiki.en}`)),
      deck: [],
      currentEvent: null,
      thresholdYear: 0,
      answered: false,
      lastResult: null,
      imageCache: {},
      unlockedPrizes: new Set(),
      fetchedDays: new Set(),
      isFetchingWiki: false
    };

    try {
      const saved = JSON.parse(localStorage.getItem('timing_unlocked_prizes') || '[]');
      saved.forEach(p => state.unlockedPrizes.add(p));
    } catch (_) {}

    function saveUnlockedPrizes() {
      try {
        localStorage.setItem('timing_unlocked_prizes', JSON.stringify([...state.unlockedPrizes]));
      } catch (_) {}
    }

    function formatYear(year, lang) {
      if (year < 0) {
        const abs = Math.abs(year).toLocaleString(lang === 'es' ? 'es-ES' : 'en-US');
        return lang === 'es' ? `${abs} a.C.` : `${abs} BCE`;
      }
      return String(year);
    }

    function updateTrophyDisplays() {
      PRIZES.forEach(p => {
        const nameEl = document.getElementById(`prize-name-${p.threshold}`);
        if (nameEl) nameEl.textContent = p[state.lang];
      });

      document.querySelectorAll('#start-trophies .trophy-slot').forEach(slot => {
        const threshold = Number(slot.dataset.prize);
        slot.classList.toggle('unlocked', state.unlockedPrizes.has(threshold));
      });

      const goContainer = document.getElementById('gameover-trophies');
      if (goContainer) {
        goContainer.innerHTML = PRIZES.map(p => {
          const isUnlocked = state.unlockedPrizes.has(p.threshold);
          return `
            <div class="trophy-slot ${isUnlocked ? 'unlocked' : ''}">
              <span class="trophy-icon">${p.icon}</span>
              <span class="trophy-pts">${p.threshold} PTS</span>
              <span class="trophy-name">${p[state.lang]}</span>
            </div>
          `;
        }).join('');
      }
    }

    function setLanguage(lang) {
      state.lang = lang;
      document.documentElement.lang = lang;
      document.getElementById('btn-es').classList.toggle('active', lang === 'es');
      document.getElementById('btn-en').classList.toggle('active', lang === 'en');

      const t = UI_STRINGS[lang];
      document.getElementById('txt-subtitle').textContent = t.subtitle;
      document.getElementById('txt-rules').innerHTML = t.rules;
      document.getElementById('txt-feed-count').textContent = t.feedCount(state.allEvents.length);
      document.getElementById('txt-select-level').textContent = t.selectLevel;
      document.getElementById('lbl-lvl1-num').textContent = t.lvl1Num;
      document.getElementById('lbl-lvl1-name').textContent = t.lvl1Name;
      document.getElementById('lbl-lvl2-num').textContent = t.lvl2Num;
      document.getElementById('lbl-lvl2-name').textContent = t.lvl2Name;
      document.getElementById('lbl-lvl3-num').textContent = t.lvl3Num;
      document.getElementById('lbl-lvl3-name').textContent = t.lvl3Name;
      document.getElementById('btn-start').textContent = t.startBtn;

      document.getElementById('hud-lvl-lbl').textContent = t.hudLvl;
      document.getElementById('hud-streak-lbl').textContent = t.hudStreak;
      document.getElementById('hud-pts-lbl').textContent = t.hudPts;
      document.getElementById('prompt-question').textContent = t.prompt;
      document.getElementById('lbl-before').textContent = t.before;
      document.getElementById('lbl-after').textContent = t.after;
      document.getElementById('btn-wiki-link').textContent = t.wikiBtn;
      document.getElementById('btn-next').textContent = t.nextBtn;

      document.getElementById('go-title').textContent = t.goTitle;
      document.getElementById('go-subtitle').textContent = t.goSubtitle;
      document.getElementById('btn-restart').textContent = t.restartBtn;

      updateTrophyDisplays();
      updateMilestoneProgress();

      if (state.currentEvent) {
        renderCurrentCard(false);
      }
    }

    function selectStartLevel(lvl) {
      state.startLevel = lvl;
      document.querySelectorAll('.level-option').forEach(btn => {
        btn.classList.toggle('selected', Number(btn.dataset.lvl) === lvl);
      });
    }

    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    async function harvestWikipediaEvents() {
      if (state.isFetchingWiki) return;
      state.isFetchingWiki = true;

      try {
        let month, day, dayKey;
        for (let attempt = 0; attempt < 15; attempt++) {
          month = String(Math.floor(Math.random() * 12) + 1).padStart(2, '0');
          day = String(Math.floor(Math.random() * 28) + 1).padStart(2, '0');
          dayKey = `${month}-${day}`;
          if (!state.fetchedDays.has(dayKey)) break;
        }
        state.fetchedDays.add(dayKey);

        const [resEn, resEs] = await Promise.allSettled([
          fetch(`https://en.wikipedia.org/api/rest_v1/feed/onthisday/events/${month}/${day}`),
          fetch(`https://es.wikipedia.org/api/rest_v1/feed/onthisday/events/${month}/${day}`)
        ]);

        const newItems = [];

        if (resEs.status === 'fulfilled' && resEs.value.ok) {
          const dataEs = await resEs.value.json();
          const eventsEs = shuffleArray(dataEs.events || []).slice(0, 12);
          for (const ev of eventsEs) {
            if (!ev.year || !ev.text || !ev.pages || !ev.pages.length) continue;
            const page = ev.pages[0];
            const slug = page.titles && page.titles.canonical ? page.titles.canonical : null;
            if (!slug) continue;
            const uniqueKey = `${ev.year}:${slug}`;
            if (state.seenKeys.has(uniqueKey)) continue;
            state.seenKeys.add(uniqueKey);

            const cleanText = ev.text.replace(/\s+/g, ' ').trim();
            const titleText = page.titles.normalized || cleanText.slice(0, 72);
            const thumb = (page.thumbnail && page.thumbnail.source) || null;

            newItems.push({
              year: Number(ev.year),
              isLiveWiki: true,
              preloadedImage: thumb,
              wiki: { es: slug, en: slug },
              es: {
                cat: "Archivo Wikipedia",
                title: titleText,
                hint: cleanText.length > 145 ? cleanText.slice(0, 142) + "..." : cleanText,
                fact: `${cleanText} (${formatYear(Number(ev.year), 'es')}).`
              },
              en: {
                cat: "Wikipedia Archive",
                title: titleText,
                hint: cleanText.length > 145 ? cleanText.slice(0, 142) + "..." : cleanText,
                fact: `${cleanText} (${formatYear(Number(ev.year), 'en')}).`
              }
            });
          }
        }

        if (resEn.status === 'fulfilled' && resEn.value.ok) {
          const dataEn = await resEn.value.json();
          const eventsEn = shuffleArray(dataEn.events || []).slice(0, 12);
          for (const ev of eventsEn) {
            if (!ev.year || !ev.text || !ev.pages || !ev.pages.length) continue;
            const page = ev.pages[0];
            const slug = page.titles && page.titles.canonical ? page.titles.canonical : null;
            if (!slug) continue;
            const uniqueKey = `${ev.year}:${slug}`;
            if (state.seenKeys.has(uniqueKey)) continue;
            state.seenKeys.add(uniqueKey);

            const cleanText = ev.text.replace(/\s+/g, ' ').trim();
            const titleText = page.titles.normalized || cleanText.slice(0, 72);
            const thumb = (page.thumbnail && page.thumbnail.source) || null;

            newItems.push({
              year: Number(ev.year),
              isLiveWiki: true,
              preloadedImage: thumb,
              wiki: { es: slug, en: slug },
              es: {
                cat: "Archivo Wikipedia",
                title: titleText,
                hint: cleanText.length > 145 ? cleanText.slice(0, 142) + "..." : cleanText,
                fact: `${cleanText} (${formatYear(Number(ev.year), 'es')}).`
              },
              en: {
                cat: "Wikipedia Archive",
                title: titleText,
                hint: cleanText.length > 145 ? cleanText.slice(0, 142) + "..." : cleanText,
                fact: `${cleanText} (${formatYear(Number(ev.year), 'en')}).`
              }
            });
          }
        }

        if (newItems.length > 0) {
          state.allEvents.push(...newItems);
          state.deck.unshift(...shuffleArray(newItems));
          document.getElementById('txt-feed-count').textContent = UI_STRINGS[state.lang].feedCount(state.allEvents.length);
        }
      } catch (_) {
        // Silent fallback to curated deck if offline
      } finally {
        state.isFetchingWiki = false;
      }
    }

    function computeThresholdYear(actualYear, level) {
      const absY = Math.abs(actualYear);
      let spread;
      if (absY >= 100000) {
        spread = level === 1 ? 150000 : level === 2 ? 80000 : 40000;
      } else if (absY >= 1000) {
        spread = level === 1 ? 900 : level === 2 ? 450 : 200;
      } else if (actualYear < 1500) {
        spread = level === 1 ? 120 : level === 2 ? 65 : 30;
      } else if (actualYear < 1900) {
        spread = level === 1 ? 45 : level === 2 ? 22 : 10;
      } else {
        spread = level === 1 ? 18 : level === 2 ? 10 : 5;
      }

      const direction = Math.random() < 0.5 ? -1 : 1;
      const jitter = Math.max(1, Math.round(spread * (0.65 + Math.random() * 0.55)));
      let candidate = actualYear + direction * jitter;
      if (candidate === 0) candidate = direction > 0 ? 1 : -1;
      if (candidate === actualYear) candidate += direction;
      return candidate;
    }

    function startGame() {
      state.level = state.startLevel;
      state.points = 10;
      state.peakPoints = 10;
      state.streak = 0;
      state.hits = 0;
      state.round = 0;
      state.deck = shuffleArray(state.allEvents);

      document.getElementById('prize-toast').classList.add('hidden');
      document.getElementById('screen-start').classList.add('hidden');
      document.getElementById('screen-gameover').classList.add('hidden');
      document.getElementById('screen-game').classList.remove('hidden');

      updateHUD();
      updateMilestoneProgress();
      harvestWikipediaEvents();
      nextQuestion();
    }

    function updateHUD() {
      document.getElementById('hud-level').textContent = state.level;
      document.getElementById('hud-streak').textContent = state.streak;
      document.getElementById('hud-points').textContent = state.points;
    }

    function updateMilestoneProgress() {
      const t = UI_STRINGS[state.lang];
      document.getElementById('txt-best-score').textContent = t.bestScore(state.peakPoints);

      const nextPrize = PRIZES.find(p => state.points < p.threshold);
      const fillEl = document.getElementById('prize-progress-fill');
      const labelEl = document.getElementById('txt-next-prize');

      if (!nextPrize) {
        labelEl.innerHTML = t.allPrizes;
        fillEl.style.width = '100%';
      } else {
        labelEl.innerHTML = t.nextPrize(nextPrize[state.lang], nextPrize.threshold);
        const pct = Math.min(100, Math.max(4, Math.round((state.points / nextPrize.threshold) * 100)));
        fillEl.style.width = `${pct}%`;
      }
    }

    function checkPrizeMilestones() {
      const t = UI_STRINGS[state.lang];
      let newlyUnlocked = null;

      for (const p of PRIZES) {
        if (state.points >= p.threshold && !state.unlockedPrizes.has(p.threshold)) {
          state.unlockedPrizes.add(p.threshold);
          newlyUnlocked = p;
        }
      }

      if (newlyUnlocked) {
        saveUnlockedPrizes();
        updateTrophyDisplays();
        const toast = document.getElementById('prize-toast');
        document.getElementById('prize-toast-icon').textContent = newlyUnlocked.icon;
        document.getElementById('prize-toast-title').textContent = t.prizeUnlockedTitle;
        document.getElementById('prize-toast-desc').textContent = t.prizeUnlockedDesc(
          newlyUnlocked.threshold,
          newlyUnlocked[state.lang]
        );
        toast.classList.remove('hidden');
      }
    }

    function triggerPointAnimation(delta) {
      const pill = document.getElementById('points-pill');
      const badge = document.createElement('div');
      badge.className = `float-delta ${delta > 0 ? 'plus' : 'minus'}`;
      badge.textContent = delta > 0 ? `+${delta}` : `${delta}`;
      pill.appendChild(badge);
      setTimeout(() => badge.remove(), 1200);
    }

    async function fetchCommonsFallbackImage(eventObj) {
      const langData = eventObj[state.lang] || eventObj.en;
      const rawQuery = (langData && (langData.title || eventObj.wiki.en || eventObj.wiki.es)) || '';
      const cleanQuery = rawQuery.replace(/_/g, ' ').trim();
      if (!cleanQuery) return null;

      const params = new URLSearchParams({
        action: 'query',
        generator: 'search',
        gsrnamespace: '6',
        gsrlimit: '1',
        prop: 'imageinfo',
        iiprop: 'url',
        iiurlwidth: '640',
        format: 'json',
        origin: '*',
        gsrsearch: cleanQuery
      });

      const res = await fetch(`https://commons.wikimedia.org/w/api.php?${params.toString()}`);
      if (!res.ok) throw new Error('Commons HTTP error');
      const data = await res.json();
      const pages = data && data.query && data.query.pages ? Object.values(data.query.pages) : [];
      const info = pages[0] && pages[0].imageinfo && pages[0].imageinfo[0];
      return (info && (info.thumburl || info.url)) || null;
    }

    async function loadWikipediaImage(eventObj) {
      const box = document.getElementById('wiki-image-box');
      const t = UI_STRINGS[state.lang];
      const slug = eventObj.wiki[state.lang] || eventObj.wiki.en;
      const altLang = state.lang === 'es' ? 'en' : 'es';
      const altSlug = eventObj.wiki[altLang] || slug;
      const cacheKey = `${state.lang}:${slug}`;

      box.innerHTML = `<div class="wiki-photo-placeholder">${t.imgLoading}</div>`;

      if (state.imageCache[cacheKey] !== undefined) {
        renderImageIntoBox(box, state.imageCache[cacheKey], t.imgFallback, eventObj);
        return;
      }

      if (eventObj.preloadedImage) {
        state.imageCache[cacheKey] = eventObj.preloadedImage;
        if (state.currentEvent === eventObj) {
          renderImageIntoBox(box, eventObj.preloadedImage, t.imgFallback, eventObj);
        }
        return;
      }

      const langsToTry = [
        { lang: state.lang, slug },
        { lang: altLang, slug: altSlug }
      ];

      let imgUrl = null;
      for (const item of langsToTry) {
        try {
          const res = await fetch(
            `https://${item.lang}.wikipedia.org/api/rest_v1/page/summary/${encodeURIComponent(item.slug)}`
          );
          if (!res.ok) continue;
          const data = await res.json();
          imgUrl =
            (data.thumbnail && data.thumbnail.source) ||
            (data.originalimage && data.originalimage.source) ||
            null;
          if (imgUrl) break;
        } catch (_) {
          // Probar siguiente idioma
        }
      }

      if (!imgUrl) {
        try {
          imgUrl = await fetchCommonsFallbackImage(eventObj);
        } catch (_) {
          imgUrl = null;
        }
      }

      state.imageCache[cacheKey] = imgUrl;
      if (state.currentEvent === eventObj) {
        renderImageIntoBox(box, imgUrl, t.imgFallback, eventObj);
      }
    }

    function renderImageIntoBox(box, url, fallbackText, eventObj = null) {
      if (!url) {
        box.innerHTML = `<div class="wiki-photo-placeholder">${fallbackText}</div>`;
        return;
      }

      const img = document.createElement('img');
      img.src = url;
      img.alt = '';
      img.loading = 'lazy';
      img.referrerPolicy = 'no-referrer';

      img.onerror = async () => {
        if (eventObj && !eventObj._commonsRetried) {
          eventObj._commonsRetried = true;
          try {
            const commonsUrl = await fetchCommonsFallbackImage(eventObj);
            if (commonsUrl && commonsUrl !== url && state.currentEvent === eventObj) {
              const cacheKey = `${state.lang}:${eventObj.wiki[state.lang] || eventObj.wiki.en}`;
              state.imageCache[cacheKey] = commonsUrl;
              renderImageIntoBox(box, commonsUrl, fallbackText, eventObj);
              return;
            }
          } catch (_) {
            // Caer al placeholder si falla el reintento
          }
        }
        box.innerHTML = `<div class="wiki-photo-placeholder">${fallbackText}</div>`;
      };

      box.innerHTML = '';
      box.appendChild(img);
    }

    function nextQuestion() {
      document.getElementById('prize-toast').classList.add('hidden');

      if (state.deck.length <= 6) {
        harvestWikipediaEvents();
      }
      if (state.deck.length === 0) {
        state.deck = shuffleArray(state.allEvents);
      }

      state.round += 1;
      state.currentEvent = state.deck.pop();
      state.thresholdYear = computeThresholdYear(state.currentEvent.year, state.level);
      state.answered = false;
      state.lastResult = null;

      renderCurrentCard(true);
    }

    function renderCurrentCard(fetchImage) {
      const ev = state.currentEvent;
      const langData = ev[state.lang];
      const t = UI_STRINGS[state.lang];

      document.getElementById('card-category').textContent = langData.cat;
      document.getElementById('card-counter').textContent = t.counter(state.round, Boolean(ev.isLiveWiki));
      document.getElementById('event-title').textContent = langData.title;
      document.getElementById('event-hint').textContent = langData.hint;

      const formattedThreshold = formatYear(state.thresholdYear, state.lang);
      document.getElementById('year-before').textContent = formattedThreshold;
      document.getElementById('year-after').textContent = formattedThreshold;

      const btnBefore = document.getElementById('btn-before');
      const btnAfter = document.getElementById('btn-after');
      btnBefore.disabled = state.answered;
      btnAfter.disabled = state.answered;

      const slug = ev.wiki[state.lang] || ev.wiki.en;
      const wikiHost = ev.isLiveWiki && ev.wiki.es === ev.wiki.en ? 'en' : state.lang;
      document.getElementById('btn-wiki-link').href = `https://${wikiHost}.wikipedia.org/wiki/${encodeURIComponent(slug)}`;

      const panel = document.getElementById('result-panel');
      if (state.answered && state.lastResult) {
        panel.classList.remove('hidden', 'correct', 'wrong');
        panel.classList.add(state.lastResult.isCorrect ? 'correct' : 'wrong');
        document.getElementById('result-badge').textContent = state.lastResult.isCorrect
          ? t.correctBadge(state.lastResult.delta)
          : t.wrongBadge(Math.abs(state.lastResult.delta));
        document.getElementById('result-exact-year').textContent = formatYear(ev.year, state.lang);
        document.getElementById('result-fact').textContent = langData.fact;
      } else {
        panel.classList.add('hidden');
      }

      if (fetchImage) {
        loadWikipediaImage(ev);
      }
    }

    function submitAnswer(choice) {
      if (state.answered) return;
      state.answered = true;

      const actualYear = state.currentEvent.year;
      const isBefore = actualYear < state.thresholdYear;
      const isCorrect = (choice === 'before' && isBefore) || (choice === 'after' && !isBefore);

      let delta;
      if (isCorrect) {
        state.streak += 1;
        state.hits += 1;
        delta = state.streak >= 3 ? 2 : 1;
        state.points += delta;
        if (state.points > state.peakPoints) {
          state.peakPoints = state.points;
        }
        if (state.hits % 4 === 0 && state.level < 3) {
          state.level += 1;
        }
        checkPrizeMilestones();
      } else {
        state.streak = 0;
        delta = state.level === 3 ? -2 : -1;
        state.points = Math.max(0, state.points + delta);
      }

      state.lastResult = { isCorrect, delta };
      updateHUD();
      updateMilestoneProgress();
      triggerPointAnimation(delta);
      renderCurrentCard(false);

      if (state.points <= 0) {
        document.getElementById('btn-next').onclick = showGameOver;
      } else {
        document.getElementById('btn-next').onclick = nextQuestion;
      }
    }

    function showGameOver() {
      const t = UI_STRINGS[state.lang];
      document.getElementById('screen-game').classList.add('hidden');
      document.getElementById('screen-gameover').classList.remove('hidden');
      document.getElementById('go-hits').textContent = `${state.hits} ✓`;
      document.getElementById('go-summary').innerHTML = t.goSummary(state.hits, state.peakPoints, state.level);
      updateTrophyDisplays();
    }

    function resetToMenu() {
      state.currentEvent = null;
      document.getElementById('screen-gameover').classList.add('hidden');
      document.getElementById('screen-game').classList.add('hidden');
      document.getElementById('screen-start').classList.remove('hidden');
      updateTrophyDisplays();
    }

    // Boot
    setLanguage('es');
    harvestWikipediaEvents();
  </script>
</body>
</html>
