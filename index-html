<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CESK Unofficial Discord Server</title>
  <meta name="description" content="The unofficial student community Discord server for Cambridge Educational Services - Kurdistan (Capital City)." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />

  <style>
    :root {
      --bg-deep: #160204;
      --bg-maroon: #3d050a;
      --primary-red: #7a0c16;
      --crimson-bright: #c81d2c;
      --glow-red: #ff2e43;
      --card-bg: rgba(58, 7, 12, 0.52);
      --card-bg-hover: rgba(82, 10, 17, 0.72);
      --card-border: rgba(255, 255, 255, 0.14);
      --white: #ffffff;
      --soft-rose: #f5d6d9;
      --muted-rose: #cca1a6;
      --discord-blurple: #5865f2;
      --online-green: #3ba55c;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: var(--white);
      background-color: var(--bg-deep);
      background-image:
        radial-gradient(ellipse 80% 50% at 50% -10%, rgba(185, 22, 38, 0.55), transparent 70%),
        radial-gradient(circle at 15% 40%, rgba(122, 12, 22, 0.35), transparent 45%),
        radial-gradient(circle at 85% 75%, rgba(122, 12, 22, 0.3), transparent 45%),
        linear-gradient(180deg, #2b0307 0%, #160204 100%);
      background-attachment: fixed;
      line-height: 1.6;
      min-height: 100vh;
      overflow-x: hidden;
    }

    .container {
      width: 100%;
      max-width: 1120px;
      margin: 0 auto;
      padding: 0 1.25rem;
    }

    /* Glass Navbar */
    header {
      position: sticky;
      top: 0;
      z-index: 60;
      background: rgba(22, 2, 4, 0.78);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    }

    .nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 72px;
      gap: 1rem;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      text-decoration: none;
      color: var(--white);
      font-weight: 800;
      font-size: 1.05rem;
      letter-spacing: -0.01em;
    }

    .brand span.sub {
      display: block;
      font-size: 0.7rem;
      font-weight: 600;
      color: var(--muted-rose);
      letter-spacing: 0.06em;
      text-transform: uppercase;
      line-height: 1;
      margin-top: 2px;
    }

    .brand-shield {
      width: 36px;
      height: 40px;
      filter: drop-shadow(0 0 10px rgba(255, 46, 67, 0.65));
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 2rem;
    }

    .nav-links a {
      color: var(--soft-rose);
      text-decoration: none;
      font-size: 0.92rem;
      font-weight: 500;
      transition: color 0.2s ease;
    }

    .nav-links a:hover {
      color: var(--white);
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.55rem;
      padding: 0.85rem 1.55rem;
      border-radius: 12px;
      font-weight: 700;
      font-size: 0.96rem;
      text-decoration: none;
      cursor: pointer;
      border: none;
      transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease, border-color 0.2s ease;
    }

    .btn-primary {
      background: var(--white);
      color: var(--primary-red);
      box-shadow: 0 6px 24px rgba(255, 46, 67, 0.4), inset 0 -2px 0 rgba(122, 12, 22, 0.12);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 32px rgba(255, 46, 67, 0.65), 0 0 20px rgba(255, 255, 255, 0.35);
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.08);
      color: var(--white);
      border: 1px solid rgba(255, 255, 255, 0.22);
      backdrop-filter: blur(8px);
    }

    .btn-secondary:hover {
      background: rgba(255, 255, 255, 0.16);
      border-color: rgba(255, 255, 255, 0.45);
      transform: translateY(-2px);
    }

    .btn-nav {
      padding: 0.58rem 1.15rem;
      font-size: 0.88rem;
      border-radius: 10px;
    }

    /* Hero Section with Banner-Inspired Art */
    .hero {
      position: relative;
      padding: 4.5rem 0 5.5rem;
      text-align: center;
      overflow: hidden;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }

    /* Diagonal Ribbon Sweep (Top Left & Bottom Right like the banner) */
    .ribbon-top {
      position: absolute;
      top: -60px;
      left: -80px;
      width: 480px;
      height: 180px;
      border-bottom: 6px solid rgba(255, 255, 255, 0.14);
      border-radius: 50%;
      transform: rotate(-16deg);
      pointer-events: none;
    }

    /* Subtle floating educational doodles */
    .doodle {
      position: absolute;
      color: rgba(255, 255, 255, 0.12);
      pointer-events: none;
      animation: drift 7s ease-in-out infinite;
    }

    .doodle-book { top: 14%; left: 7%; width: 64px; animation-delay: 0s; }
    .doodle-pencil { top: 36%; left: 14%; width: 46px; animation-delay: 1.5s; }
    .doodle-atom { top: 15%; right: 8%; width: 68px; animation-delay: 0.8s; }
    .doodle-bulb { top: 38%; right: 14%; width: 52px; animation-delay: 2.2s; }

    @keyframes drift {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-10px) rotate(3deg); }
    }

    /* Cityscape silhouette at bottom of hero */
    .skyline {
      position: absolute;
      bottom: 0;
      left: 0;
      width: 100%;
      height: 95px;
      opacity: 0.16;
      pointer-events: none;
      z-index: 0;
    }

    .hero-content {
      position: relative;
      z-index: 2;
    }

    .unofficial-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.55rem;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.2);
      color: var(--soft-rose);
      padding: 0.42rem 1rem;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      margin-bottom: 1.75rem;
      backdrop-filter: blur(8px);
    }

    .unofficial-badge .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--online-green);
      box-shadow: 0 0 10px var(--online-green);
    }

    .crest-stage {
      position: relative;
      width: 185px;
      height: 205px;
      margin: 0 auto 1.5rem;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .crest-glow {
      position: absolute;
      inset: 10px;
      background: radial-gradient(circle, rgba(255, 46, 67, 0.7) 0%, rgba(200, 29, 44, 0) 70%);
      filter: blur(22px);
      z-index: 0;
      animation: pulseGlow 4s ease-in-out infinite;
    }

    @keyframes pulseGlow {
      0%, 100% { opacity: 0.75; transform: scale(1); }
      50% { opacity: 1; transform: scale(1.08); }
    }

    .crest-svg {
      position: relative;
      z-index: 1;
      width: 100%;
      height: 100%;
      filter: drop-shadow(0 12px 24px rgba(0, 0, 0, 0.6));
      animation: float 5s ease-in-out infinite;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-7px); }
    }

    .hero h1 {
      font-size: clamp(2.2rem, 5vw, 3.6rem);
      font-weight: 900;
      line-height: 1.12;
      letter-spacing: -0.025em;
      margin-bottom: 1rem;
      text-shadow: 0 4px 24px rgba(0, 0, 0, 0.45);
    }

    .hero h1 span.accent {
      background: linear-gradient(135deg, #ffffff 30%, #f5b5bc 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero p.subtitle {
      max-width: 640px;
      margin: 0 auto 2.1rem;
      font-size: 1.1rem;
      color: var(--soft-rose);
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 1rem;
      margin-bottom: 1.25rem;
    }

    .invite-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.85rem;
      color: var(--muted-rose);
      background: rgba(0, 0, 0, 0.35);
      padding: 0.4rem 0.95rem;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    /* Sections */
    section {
      padding: 4.25rem 0;
    }

    .section-header {
      text-align: center;
      margin-bottom: 2.75rem;
    }

    .section-tag {
      display: inline-block;
      font-size: 0.78rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.1em;
      color: #ff8a95;
      margin-bottom: 0.5rem;
    }

    .section-header h2 {
      font-size: clamp(1.7rem, 3.2vw, 2.35rem);
      font-weight: 800;
      letter-spacing: -0.02em;
      margin-bottom: 0.6rem;
    }

    .section-header p {
      color: var(--muted-rose);
      max-width: 580px;
      margin: 0 auto;
    }

    /* Grids & Cards */
    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.35rem;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
      gap: 1.35rem;
    }

    .card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 18px;
      padding: 1.75rem;
      backdrop-filter: blur(10px);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.06);
      transition: transform 0.25s ease, background 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
    }

    .card:hover {
      transform: translateY(-4px);
      background: var(--card-bg-hover);
      border-color: rgba(255, 255, 255, 0.34);
      box-shadow: 0 16px 32px rgba(0, 0, 0, 0.4), 0 0 24px rgba(255, 46, 67, 0.18);
    }

    .card-icon {
      width: 46px;
      height: 46px;
      border-radius: 12px;
      background: linear-gradient(135deg, rgba(255, 255, 255, 0.16), rgba(255, 255, 255, 0.05));
      border: 1px solid rgba(255, 255, 255, 0.22);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.35rem;
      margin-bottom: 1.1rem;
    }

    .card h3 {
      font-size: 1.14rem;
      font-weight: 700;
      margin-bottom: 0.45rem;
    }

    .card p {
      color: var(--soft-rose);
      font-size: 0.94rem;
    }

    /* Discord Channel Preview Mockup */
    .preview-box {
      background: rgba(24, 5, 7, 0.82);
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-radius: 20px;
      overflow: hidden;
      display: grid;
      grid-template-columns: 260px 1fr;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55);
    }

    .preview-sidebar {
      background: rgba(40, 6, 10, 0.85);
      border-right: 1px solid rgba(255, 255, 255, 0.1);
      padding: 1.25rem;
    }

    .preview-server-name {
      font-weight: 800;
      font-size: 0.95rem;
      padding-bottom: 0.9rem;
      margin-bottom: 1rem;
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .channel-cat {
      font-size: 0.72rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--muted-rose);
      margin: 1rem 0 0.45rem;
    }

    .channel-item {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      padding: 0.45rem 0.65rem;
      border-radius: 7px;
      font-size: 0.9rem;
      color: var(--soft-rose);
      cursor: pointer;
      transition: background 0.15s ease, color 0.15s ease;
    }

    .channel-item:hover,
    .channel-item.active {
      background: rgba(255, 255, 255, 0.12);
      color: var(--white);
      font-weight: 600;
    }

    .preview-chat {
      padding: 1.5rem 1.75rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      min-height: 290px;
    }

    .preview-chat-header {
      font-weight: 700;
      font-size: 1rem;
      padding-bottom: 0.85rem;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
      margin-bottom: 1.15rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .preview-msg {
      display: flex;
      gap: 0.85rem;
      margin-bottom: 1.15rem;
    }

    .avatar {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--crimson-bright), var(--primary-red));
      border: 2px solid rgba(255, 255, 255, 0.35);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 0.85rem;
      flex-shrink: 0;
    }

    .msg-author {
      font-weight: 700;
      font-size: 0.92rem;
    }

    .msg-tag {
      font-size: 0.68rem;
      background: var(--white);
      color: var(--primary-red);
      padding: 0.1rem 0.4rem;
      border-radius: 4px;
      margin-left: 0.4rem;
      font-weight: 800;
      text-transform: uppercase;
    }

    .msg-text {
      color: var(--soft-rose);
      font-size: 0.92rem;
      margin-top: 0.15rem;
    }

    .preview-input {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.1);
      border-radius: 10px;
      padding: 0.7rem 1rem;
      color: var(--muted-rose);
      font-size: 0.88rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    /* Rules */
    .rule-item {
      display: flex;
      gap: 1.1rem;
      align-items: flex-start;
    }

    .rule-num {
      flex-shrink: 0;
      width: 36px;
      height: 36px;
      border-radius: 10px;
      background: var(--white);
      color: var(--primary-red);
      font-weight: 900;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.95rem;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
    }

    /* Final CTA */
    .cta-box {
      position: relative;
      overflow: hidden;
      background: linear-gradient(135deg, rgba(122, 12, 22, 0.92), rgba(45, 4, 8, 0.96));
      border: 1px solid rgba(255, 255, 255, 0.24);
      border-radius: 24px;
      padding: 3.5rem 1.75rem;
      text-align: center;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45), 0 0 40px rgba(255, 46, 67, 0.22);
    }

    .cta-box h2 {
      font-size: clamp(1.7rem, 3.2vw, 2.3rem);
      font-weight: 800;
      margin-bottom: 0.75rem;
    }

    .cta-box p {
      color: var(--soft-rose);
      max-width: 560px;
      margin: 0 auto 2rem;
    }

    /* Footer */
    footer {
      border-top: 1px solid rgba(255, 255, 255, 0.1);
      padding: 2.5rem 0;
      text-align: center;
      color: var(--muted-rose);
      font-size: 0.88rem;
      background: rgba(14, 1, 3, 0.65);
    }

    footer strong {
      color: var(--white);
    }

    .disclaimer {
      max-width: 720px;
      margin: 0.7rem auto 0;
      font-size: 0.8rem;
      opacity: 0.82;
    }

    /* Toast */
    .toast {
      position: fixed;
      bottom: 26px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: var(--white);
      color: var(--primary-red);
      font-weight: 700;
      padding: 0.75rem 1.4rem;
      border-radius: 999px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.5);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease, transform 0.25s ease;
      z-index: 100;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    @media (max-width: 820px) {
      .preview-box {
        grid-template-columns: 1fr;
      }
      .preview-sidebar {
        border-right: none;
        border-bottom: 1px solid rgba(255, 255, 255, 0.1);
      }
    }

    @media (max-width: 700px) {
      .nav-links {
        display: none;
      }
      .doodle {
        display: none;
      }
      .hero {
        padding: 3.25rem 0 4rem;
      }
    }
  </style>
</head>
<body>

  <!-- Navbar -->
  <header>
    <div class="container nav">
      <a href="#" class="brand">
        <svg class="brand-shield" viewBox="0 0 100 112" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <path d="M50 5L92 20V54C92 80 73 99 50 107C27 99 8 80 8 54V20L50 5Z" fill="#7A0C16" stroke="#FFFFFF" stroke-width="6"/>
          <path d="M27 50L43 35L51 42L64 30L75 41V50" stroke="#FFFFFF" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
          <rect x="21" y="58" width="58" height="12" rx="2" fill="#FFFFFF"/>
        </svg>
        <div>
          CESK Discord
          <span class="sub">Unofficial Server</span>
        </div>
      </a>

      <nav class="nav-links">
        <a href="#preview">Channels</a>
        <a href="#features">Community</a>
        <a href="#rules">Rules</a>
        <a href="#join">Join</a>
      </nav>

      <div class="nav-actions">
        <a href="https://discord.gg/XzMPdWYC8" target="_blank" rel="noopener noreferrer" class="btn btn-primary btn-nav">
          Join Server
        </a>
      </div>
    </div>
  </header>

  <main>
    <!-- Hero Section -->
    <section class="hero">
      <div class="ribbon-top"></div>

      <!-- Subtle Educational Line Art Doodles (Inspired by the CESK banner) -->
      <svg class="doodle doodle-book" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <path d="M8 14c8-4 18-4 24 2v36c-6-5-16-5-24-2V14z"/>
        <path d="M56 14c-8-4-18-4-24 2v36c6-5 16-5 24-2V14z"/>
        <path d="M14 24h10M14 32h10M40 24h10M40 32h10"/>
      </svg>

      <svg class="doodle doodle-pencil" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <path d="M44 10l10 10-30 30-14 4 4-14 30-30z"/>
        <path d="M38 16l10 10"/>
      </svg>

      <svg class="doodle doodle-atom" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="2.2">
        <ellipse cx="32" cy="32" rx="26" ry="10" transform="rotate(35 32 32)"/>
        <ellipse cx="32" cy="32" rx="26" ry="10" transform="rotate(-35 32 32)"/>
        <ellipse cx="32" cy="32" rx="26" ry="10" transform="rotate(90 32 32)"/>
        <circle cx="32" cy="32" r="3.5" fill="currentColor"/>
      </svg>

      <svg class="doodle doodle-bulb" viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <path d="M22 40c-4-4-6-9-6-14a16 16 0 1 1 32 0c0 5-2 10-6 14v5H22v-5z"/>
        <path d="M25 51h14M27 56h10"/>
      </svg>

      <!-- Subtle Skyline Silhouette -->
      <svg class="skyline" viewBox="0 0 1200 120" preserveAspectRatio="none" fill="#ffffff" xmlns="http://www.w3.org/2000/svg">
        <path d="M0 120V85h45V55h40v30h30V35h55v50h25V65h45v55h35V45h60v75h30V25h50v95h45V60h40v60h35V40h65v80h30V70h45v50h40V20h55v100h35V55h50v65h40V38h60v82h40V68h55v52h35V48h50v72h35z"/>
      </svg>

      <div class="container hero-content">
        <div class="unofficial-badge">
          <span class="dot"></span>
          Unofficial Student Community
        </div>

        <!-- Upgraded CESK Crest SVG -->
        <div class="crest-stage">
          <div class="crest-glow"></div>
          <svg class="crest-svg" viewBox="0 0 260 290" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="CESK Cambridge Educational Services Kurdistan Logo">
            <defs>
              <linearGradient id="shieldGrad" x1="0%" y1="0%" x2="0%" y2="100%">
                <stop offset="0%" stop-color="#8A0E19"/>
                <stop offset="55%" stop-color="#680811"/>
                <stop offset="100%" stop-color="#3E0409"/>
              </linearGradient>
              <clipPath id="innerShieldClip">
                <path d="M130 22 L232 56 V138 C232 199 189 241 130 265 C71 241 28 199 28 138 V56 L130 22 Z"/>
              </clipPath>
            </defs>

            <!-- Outer White Shield Frame -->
            <path d="M130 10 L244 48 V138 C244 207 195 254 130 280 C65 254 16 207 16 138 V48 L130 10 Z"
                  fill="url(#shieldGrad)" stroke="#FFFFFF" stroke-width="9" stroke-linejoin="round"/>

            <!-- Inner Chamber Clipped Contents -->
            <g clip-path="url(#innerShieldClip)">
              <!-- Thin Inner Trim -->
              <path d="M130 22 L232 56 V138 C232 199 189 241 130 265 C71 241 28 199 28 138 V56 L130 22 Z"
                    fill="none" stroke="rgba(255,255,255,0.45)" stroke-width="2.5"/>

              <!-- Crisp White Banner Ribbon across the shield -->
              <rect x="16" y="144" width="228" height="44" fill="#FFFFFF"/>

              <!-- Schoolhouse / Campus Graphic -->
              <path d="M52 114 L88 80 L108 98" fill="none" stroke="#FFFFFF" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/>
              <path d="M110 114 V74 L134 50 L158 74 V114" fill="none" stroke="#FFFFFF" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"/>
              <path d="M104 76 L134 46 L164 76" fill="none" stroke="#FFFFFF" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round"/>
              <rect x="127" y="82" width="14" height="19" rx="1.5" fill="#FFFFFF"/>
              <path d="M158 94 L182 114" fill="none" stroke="#FFFFFF" stroke-width="4.5" stroke-linecap="round"/>

              <!-- CESK Title -->
              <text x="130" y="136" text-anchor="middle" fill="#FFFFFF" font-family="Inter, sans-serif" font-weight="900" font-size="22" letter-spacing="2.5">CESK</text>

              <!-- Corrected School Name on White Band -->
              <text x="130" y="163" text-anchor="middle" fill="#6E0B14" font-family="Inter, sans-serif" font-weight="800" font-size="11.2" letter-spacing="0.45">CAMBRIDGE EDUCATIONAL</text>
              <text x="130" y="179" text-anchor="middle" fill="#6E0B14" font-family="Inter, sans-serif" font-weight="800" font-size="11.2" letter-spacing="0.45">SERVICES - KURDISTAN</text>

              <!-- Capital City Text -->
              <text x="130" y="216" text-anchor="middle" fill="#FFFFFF" font-family="Inter, sans-serif" font-weight="800" font-size="16" letter-spacing="1.4">CAPITAL CITY</text>
            </g>
          </svg>
        </div>

        <h1>CESK <span class="accent">Unofficial</span> Discord Server</h1>
        <p class="subtitle">
          The student-run community hub for <strong>Cambridge Educational Services – Kurdistan</strong> (Capital City). Study together, share notes, prep for exams, and hang out after school.
        </p>

        <div class="hero-actions">
          <a href="https://discord.gg/XzMPdWYC8" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M20.317 4.37a19.791 19.791 0 0 0-4.885-1.515.074.074 0 0 0-.079.037c-.21.375-.444.864-.608 1.25a18.27 18.27 0 0 0-5.487 0 12.64 12.64 0 0 0-.617-1.25.077.077 0 0 0-.079-.037A19.736 19.736 0 0 0 3.677 4.37a.07.07 0 0 0-.032.027C.533 9.046-.32 13.58.099 18.057a.082.082 0 0 0 .031.057 19.9 19.9 0 0 0 5.993 3.03.078.078 0 0 0 .084-.028c.462-.63.874-1.295 1.226-1.994.021-.041.001-.09-.041-.106a13.107 13.107 0 0 1-1.872-.892.077.077 0 0 1-.008-.128 10.2 10.2 0 0 0 .372-.292.074.074 0 0 1 .077-.01c3.928 1.793 8.18 1.793 12.062 0a.074.074 0 0 1 .078.01c.12.098.246.198.373.292a.077.077 0 0 1-.006.127 12.299 12.299 0 0 1-1.873.892.077.077 0 0 0-.041.107c.36.698.772 1.362 1.225 1.993a.076.076 0 0 0 .084.028 19.839 19.839 0 0 0 6.002-3.03.077.077 0 0 0 .032-.054c.5-5.177-.838-9.674-3.549-13.66a.061.061 0 0 0-.031-.028z"/>
            </svg>
            Join the Discord Server
          </a>

          <button type="button" id="copyBtn" class="btn btn-secondary">
            Copy Invite Link
          </button>
        </div>

        <div class="invite-pill">
          <span>Invite:</span>
          <strong>discord.gg/XzMPdWYC8</strong>
        </div>
      </div>
    </section>

    <!-- Interactive Channel Preview -->
    <section id="preview">
      <div class="container">
        <div class="section-header">
          <span class="section-tag">Inside the Server</span>
          <h2>Explore Our Channels</h2>
          <p>Click a channel below to preview how students use the CESK Discord server every day.</p>
        </div>

        <div class="preview-box">
          <div class="preview-sidebar">
            <div class="preview-server-name">
              <span>CESK Unofficial</span>
              <span style="font-size: 0.72rem; color: #3ba55c;">● Online</span>
            </div>

            <div class="channel-cat">Academics</div>
            <div class="channel-item active" data-channel="homework"># homework-help</div>
            <div class="channel-item" data-channel="exams"># exam-prep</div>

            <div class="channel-cat">Community</div>
            <div class="channel-item" data-channel="general"># general-chat</div>
            <div class="channel-item" data-channel="gaming"># gaming-hangout</div>

            <div class="channel-cat">Voice Lounges</div>
            <div class="channel-item" data-channel="voice">🔊 Study Lounge</div>
          </div>

          <div class="preview-chat">
            <div>
              <div class="preview-chat-header" id="chatHeader"># homework-help</div>
              <div id="chatMessages">
                <div class="preview-msg">
                  <div class="avatar">AS</div>
                  <div>
                    <div class="msg-author">Ahmad <span class="msg-tag">Student</span></div>
                    <div class="msg-text">Anyone free to double-check question 4 on the physics worksheet?</div>
                  </div>
                </div>
                <div class="preview-msg">
                  <div class="avatar">LN</div>
                  <div>
                    <div class="msg-author">Lana <span class="msg-tag">Mod</span></div>
                    <div class="msg-text">Yep! Make sure you convert cm to meters before using F = ma. I pinned the formula sheet above!</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="preview-input">
              <span id="chatPlaceholder">Join the server to message #homework-help...</span>
              <a href="https://discord.gg/XzMPdWYC8" target="_blank" rel="noopener noreferrer" style="color: #ffffff; font-weight: 700; text-decoration: none; font-size: 0.84rem;">Open Discord &rarr;</a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Features Grid -->
    <section id="features">
      <div class="container">
        <div class="section-header">
          <span class="section-tag">Why Join</span>
          <h2>Built for CESK Students</h2>
          <p>Everything you need to stay connected with classmates across Capital City.</p>
        </div>

        <div class="grid-3">
          <div class="card">
            <div class="card-icon">📚</div>
            <h3>Homework & Study Help</h3>
            <p>Get help with math, sciences, English, and coursework from classmates who are taking the same subjects.</p>
          </div>

          <div class="card">
            <div class="card-icon">💡</div>
            <h3>Notes & Exam Prep</h3>
            <p>Share revision guides, flashcards, and past-paper walkthroughs before midterms, mocks, and finals.</p>
          </div>

          <div class="card">
            <div class="card-icon">🎧</div>
            <h3>Voice Study Rooms</h3>
            <p>Join quiet Pomodoro study calls or work together live with friends on school presentations.</p>
          </div>

          <div class="card">
            <div class="card-icon">💬</div>
            <h3>General Chat & Memes</h3>
            <p>Unwind after school, talk about daily campus life, share school-friendly memes, and make new friends.</p>
          </div>

          <div class="card">
            <div class="card-icon">🎮</div>
            <h3>Gaming & Hobbies</h3>
            <p>Find teammates for Valorant, FC, Minecraft, or talk about coding, sports, music, and art.</p>
          </div>

          <div class="card">
            <div class="card-icon">📢</div>
            <h3>Student Updates</h3>
            <p>Helpful reminders, student polls, server events, and grade-level roles to keep everything organized.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Rules -->
    <section id="rules">
      <div class="container">
        <div class="section-header">
          <span class="section-tag">Guidelines</span>
          <h2>Server Rules</h2>
          <p>Simple ground rules to keep our community safe, respectful, and helpful.</p>
        </div>

        <div class="grid-2">
          <div class="card rule-item">
            <div class="rule-num">1</div>
            <div>
              <h3>Respect Everyone</h3>
              <p>Treat all students and staff members with kindness. Bullying, harassment, or hate speech will result in removal.</p>
            </div>
          </div>

          <div class="card rule-item">
            <div class="rule-num">2</div>
            <div>
              <h3>Keep It School-Friendly</h3>
              <p>No NSFW content, excessive swearing, or inappropriate media. This is a student community for all grades.</p>
            </div>
          </div>

          <div class="card rule-item">
            <div class="rule-num">3</div>
            <div>
              <h3>Academic Integrity</h3>
              <p>Help each other understand concepts—do not ask for or distribute leaked exams or active test answers.</p>
            </div>
          </div>

          <div class="card rule-item">
            <div class="rule-num">4</div>
            <div>
              <h3>No Spam & Follow Discord TOS</h3>
              <p>Keep conversations in the right channels, avoid mass pings or self-promo spam, and follow Discord’s Terms of Service.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Final CTA -->
    <section id="join">
      <div class="container">
        <div class="cta-box">
          <h2>Hop In & Say Hello</h2>
          <p>Ready to connect with fellow Cambridge Educational Services – Kurdistan students? Grab your invite below.</p>
          <a href="https://discord.gg/XzMPdWYC8" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
            Join CESK Discord &rarr; discord.gg/XzMPdWYC8
          </a>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <p><strong>CESK Unofficial Discord Server</strong> &bull; Capital City Student Community</p>
      <p class="disclaimer">
        Disclaimer: This is an unofficial, student-created community server and website. It is not officially affiliated with, endorsed by, or managed by Cambridge Educational Services – Kurdistan (CESK) administration.
      </p>
    </div>
  </footer>

  <div id="toast" class="toast">Invite link copied: discord.gg/XzMPdWYC8</div>

  <script>
    // Copy invite link button
    const copyBtn = document.getElementById('copyBtn');
    const toast = document.getElementById('toast');
    const inviteUrl = 'https://discord.gg/XzMPdWYC8';

    copyBtn.addEventListener('click', async () => {
      try {
        await navigator.clipboard.writeText(inviteUrl);
        showToast();
      } catch (err) {
        const tempInput = document.createElement('input');
        tempInput.value = inviteUrl;
        document.body.appendChild(tempInput);
        tempInput.select();
        document.execCommand('copy');
        document.body.removeChild(tempInput);
        showToast();
      }
    });

    function showToast() {
      toast.classList.add('show');
      setTimeout(() => toast.classList.remove('show'), 2500);
    }

    // Interactive Channel Preview Data
    const channelData = {
      homework: {
        title: '# homework-help',
        placeholder: 'Join the server to message #homework-help...',
        messages: [
          { initials: 'AS', name: 'Ahmad', tag: 'Student', text: 'Anyone free to double-check question 4 on the physics worksheet?' },
          { initials: 'LN', name: 'Lana', tag: 'Mod', text: 'Yep! Make sure you convert cm to meters before using F = ma. I pinned the formula sheet above!' }
        ]
      },
      exams: {
        title: '# exam-prep',
        placeholder: 'Join the server to message #exam-prep...',
        messages: [
          { initials: 'ZR', name: 'Zana', tag: 'Student', text: 'I uploaded my Biology Unit 3 summary notes—hope it helps for Sunday’s quiz!' },
          { initials: 'MR', name: 'Miran', tag: 'Student', text: 'Lifesaver!! Also hosting a quick revision call at 7 PM if anyone wants to join.' }
        ]
      },
      general: {
        title: '# general-chat',
        placeholder: 'Join the server to message #general-chat...',
        messages: [
          { initials: 'DR', name: 'Darya', tag: 'Student', text: 'Who else is excited for the weekend? This week felt so long 😅' },
          { initials: 'KR', name: 'Karwan', tag: 'Student', text: 'Same here, grabbing coffee and hopping on Discord later.' }
        ]
      },
      gaming: {
        title: '# gaming-hangout',
        placeholder: 'Join the server to message #gaming-hangout...',
        messages: [
          { initials: 'HB', name: 'Hawar', tag: 'Student', text: 'Need 1 more for a full 5-stack in Valorant tonight around 8:30 PM!' },
          { initials: 'RY', name: 'Rayan', tag: 'Student', text: 'Count me in, I’ll hop into the voice channel once I finish my essay.' }
        ]
      },
      voice: {
        title: '🔊 Study Lounge',
        placeholder: 'Join the server to hop into Study Lounge...',
        messages: [
          { initials: 'SN', name: 'Sara', tag: 'Student', text: 'Doing 50/10 Pomodoro study blocks right now—mic muted while reading, feel free to join!' },
          { initials: 'YS', name: 'Yousif', tag: 'Student', text: 'Just joined! Good luck with studying everyone.' }
        ]
      }
    };

    const channelItems = document.querySelectorAll('.channel-item');
    const chatHeader = document.getElementById('chatHeader');
    const chatMessages = document.getElementById('chatMessages');
    const chatPlaceholder = document.getElementById('chatPlaceholder');

    channelItems.forEach(item => {
      item.addEventListener('click', () => {
        channelItems.forEach(el => el.classList.remove('active'));
        item.classList.add('active');

        const data = channelData[item.dataset.channel];
        chatHeader.textContent = data.title;
        chatPlaceholder.textContent = data.placeholder;
        chatMessages.innerHTML = data.messages.map(m => `
          <div class="preview-msg">
            <div class="avatar">${m.initials}</div>
            <div>
              <div class="msg-author">${m.name} <span class="msg-tag">${m.tag}</span></div>
              <div class="msg-text">${m.text}</div>
            </div>
          </div>
        `).join('');
      });
    });
  </script>
</body>
</html>
