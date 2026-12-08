# ceskUnofficialServer.github.io
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CESK Unofficial Discord Server</title>
  <meta name="description" content="The unofficial student community Discord server for Campus Idees Educational Services - Kurdistan (Capital City)." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <style>
    :root {
      /* Colors extracted from the CESK logo & banner */
      --bg-dark: #220306;
      --bg-maroon: #4a070d;
      --card-bg: rgba(74, 7, 13, 0.55);
      --card-border: rgba(255, 255, 255, 0.16);
      --primary-red: #7a0c16;
      --accent-glow: #e02438;
      --white: #ffffff;
      --soft-rose: #f2cfd3;
      --muted-rose: #cfa2a8;
      --gold-accent: #d4af37;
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
      background: radial-gradient(circle at top center, #7a0c16 0%, #3d050a 45%, #1c0204 100%);
      background-attachment: fixed;
      line-height: 1.6;
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* Subtle starry/grid backdrop inspired by the banner */
    .bg-overlay {
      position: fixed;
      inset: 0;
      pointer-events: none;
      background-image:
        radial-gradient(rgba(255, 255, 255, 0.15) 1px, transparent 1px);
      background-size: 48px 48px;
      opacity: 0.25;
      z-index: -1;
    }

    .container {
      width: 100%;
      max-width: 1100px;
      margin: 0 auto;
      padding: 0 1.25rem;
    }

    /* Navigation */
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(34, 3, 6, 0.8);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--card-border);
    }

    .nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 70px;
      gap: 1rem;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      text-decoration: none;
      color: var(--white);
      font-weight: 800;
      letter-spacing: 0.02em;
      font-size: 1.05rem;
    }

    .brand-shield {
      width: 34px;
      height: 38px;
      filter: drop-shadow(0 0 8px rgba(224, 36, 56, 0.7));
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 1.75rem;
    }

    .nav-links a {
      color: var(--soft-rose);
      text-decoration: none;
      font-size: 0.95rem;
      font-weight: 500;
      transition: color 0.2s ease;
    }

    .nav-links a:hover {
      color: var(--white);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.55rem;
      padding: 0.75rem 1.4rem;
      border-radius: 10px;
      font-weight: 700;
      font-size: 0.95rem;
      text-decoration: none;
      cursor: pointer;
      border: none;
      transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
    }

    .btn-primary {
      background: var(--white);
      color: var(--primary-red);
      box-shadow: 0 0 22px rgba(224, 36, 56, 0.55);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 30px rgba(255, 255, 255, 0.45), 0 0 24px rgba(224, 36, 56, 0.8);
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.1);
      color: var(--white);
      border: 1px solid rgba(255, 255, 255, 0.28);
    }

    .btn-secondary:hover {
      background: rgba(255, 255, 255, 0.18);
      transform: translateY(-2px);
    }

    .btn-nav {
      padding: 0.55rem 1.1rem;
      font-size: 0.88rem;
    }

    /* Hero Section */
    .hero {
      padding: 4.5rem 0 3.5rem;
      text-align: center;
    }

    .unofficial-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      background: rgba(255, 255, 255, 0.1);
      border: 1px solid rgba(255, 255, 255, 0.22);
      color: var(--soft-rose);
      padding: 0.4rem 0.95rem;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      margin-bottom: 1.75rem;
    }

    .unofficial-badge .dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #43b581;
      box-shadow: 0 0 8px #43b581;
    }

    .crest-wrapper {
      margin: 0 auto 1.75rem;
      width: 150px;
      height: 170px;
      display: flex;
      align-items: center;
      justify-content: center;
      filter: drop-shadow(0 0 28px rgba(224, 36, 56, 0.75));
      animation: float 4.5s ease-in-out infinite;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-6px); }
    }

    .hero h1 {
      font-size: clamp(2.1rem, 5vw, 3.4rem);
      font-weight: 800;
      line-height: 1.15;
      margin-bottom: 1rem;
      letter-spacing: -0.02em;
    }

    .hero p.subtitle {
      max-width: 650px;
      margin: 0 auto 2rem;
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
      display: inline-block;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.85rem;
      color: var(--muted-rose);
      background: rgba(0, 0, 0, 0.25);
      padding: 0.35rem 0.85rem;
      border-radius: 8px;
      border: 1px solid rgba(255, 255, 255, 0.1);
    }

    /* Sections */
    section {
      padding: 3.5rem 0;
    }

    .section-header {
      text-align: center;
      margin-bottom: 2.5rem;
    }

    .section-header h2 {
      font-size: clamp(1.6rem, 3vw, 2.2rem);
      font-weight: 800;
      margin-bottom: 0.6rem;
    }

    .section-header p {
      color: var(--muted-rose);
      max-width: 580px;
      margin: 0 auto;
    }

    /* Grid & Cards */
    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.35rem;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 1.35rem;
    }

    .card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 16px;
      padding: 1.65rem;
      backdrop-filter: blur(8px);
      transition: transform 0.22s ease, border-color 0.22s ease, box-shadow 0.22s ease;
    }

    .card:hover {
      transform: translateY(-4px);
      border-color: rgba(255, 255, 255, 0.38);
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.35), 0 0 18px rgba(224, 36, 56, 0.25);
    }

    .card-icon {
      width: 44px;
      height: 44px;
      border-radius: 11px;
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.22);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.35rem;
      margin-bottom: 1rem;
    }

    .card h3 {
      font-size: 1.15rem;
      font-weight: 700;
      margin-bottom: 0.45rem;
    }

    .card p {
      color: var(--soft-rose);
      font-size: 0.95rem;
    }

    /* Rules List */
    .rule-item {
      display: flex;
      gap: 1rem;
      align-items: flex-start;
    }

    .rule-num {
      flex-shrink: 0;
      width: 34px;
      height: 34px;
      border-radius: 50%;
      background: var(--white);
      color: var(--primary-red);
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.95rem;
    }

    /* CTA Banner */
    .cta-box {
      background: linear-gradient(135deg, rgba(122, 12, 22, 0.9), rgba(55, 5, 10, 0.95));
      border: 2px solid rgba(255, 255, 255, 0.25);
      border-radius: 20px;
      padding: 3rem 1.75rem;
      text-align: center;
      box-shadow: 0 0 40px rgba(224, 36, 56, 0.3);
    }

    .cta-box h2 {
      font-size: clamp(1.6rem, 3.2vw, 2.2rem);
      margin-bottom: 0.75rem;
    }

    .cta-box p {
      color: var(--soft-rose);
      max-width: 560px;
      margin: 0 auto 1.75rem;
    }

    /* Footer */
    footer {
      border-top: 1px solid var(--card-border);
      padding: 2.25rem 0;
      margin-top: 2rem;
      text-align: center;
      color: var(--muted-rose);
      font-size: 0.88rem;
    }

    footer strong {
      color: var(--white);
    }

    .disclaimer {
      max-width: 720px;
      margin: 0.65rem auto 0;
      font-size: 0.8rem;
      opacity: 0.85;
    }

    /* Toast notification */
    .toast {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: var(--white);
      color: var(--primary-red);
      font-weight: 700;
      padding: 0.75rem 1.35rem;
      border-radius: 999px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease, transform 0.25s ease;
      z-index: 100;
    }

    .toast.show {
      opacity: 1;
      transform: translateX(-50%) translateY(0);
    }

    @media (max-width: 720px) {
      .nav-links {
        display: none;
      }
      .hero {
        padding: 3rem 0 2.5rem;
      }
    }
  </style>
</head>
<body>
  <div class="bg-overlay"></div>

  <!-- Navbar -->
  <header>
    <div class="container nav">
      <a href="#" class="brand">
        <svg class="brand-shield" viewBox="0 0 100 115" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
          <path d="M50 4L93 20V56C93 83 74 102 50 111C26 102 7 83 7 56V20L50 4Z" fill="#7A0C16" stroke="#FFFFFF" stroke-width="6"/>
          <path d="M26 52L43 37L50 43L64 31L75 43V52" stroke="#FFFFFF" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
          <rect x="20" y="61" width="60" height="10" rx="2" fill="#FFFFFF"/>
        </svg>
        <span>CESK Discord</span>
      </a>

      <nav class="nav-links">
        <a href="#features">Channels</a>
        <a href="#rules">Rules</a>
        <a href="#join">Join</a>
      </nav>

      <a href="https://discord.gg/XzMPdWYC8" target="_blank" rel="noopener noreferrer" class="btn btn-primary btn-nav">
        Join Server
      </a>
    </div>
  </header>

  <main>
    <!-- Hero Section -->
    <section class="hero">
      <div class="container">
        <div class="unofficial-badge">
          <span class="dot"></span>
          Student-Run Unofficial Community
        </div>

        <!-- Custom Crest SVG matching the CESK Shield -->
        <div class="crest-wrapper">
          <svg viewBox="0 0 220 250" width="100%" height="100%" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="CESK Crest">
            <!-- Outer Shield -->
            <path d="M110 8 L206 42 V120 C206 178 164 218 110 240 C56 218 14 178 14 120 V42 L110 8 Z"
                  fill="#6E0B14" stroke="#FFFFFF" stroke-width="9"/>
            <!-- Inner Shield Trim -->
            <path d="M110 18 L196 48 V120 C196 172 158 208 110 229 C62 208 24 172 24 120 V48 L110 18 Z"
                  fill="none" stroke="#FFFFFF" stroke-width="3" opacity="0.9"/>

            <!-- Building / Rooftop Graphic -->
            <path d="M48 102 L78 72 L95 88" fill="none" stroke="#FFFFFF" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M96 102 V68 L116 48 L136 68 V102" fill="none" stroke="#FFFFFF" stroke-width="4.5" stroke-linejoin="round"/>
            <rect x="110" y="75" width="12" height="15" fill="#FFFFFF"/>
            <path d="M136 86 L154 102" fill="none" stroke="#FFFFFF" stroke-width="4" stroke-linecap="round"/>

            <!-- CESK Text -->
            <text x="110" y="122" text-anchor="middle" fill="#FFFFFF" font-family="Inter, sans-serif" font-weight="800" font-size="20" letter-spacing="2">CESK</text>

            <!-- White Banner Band -->
            <rect x="30" y="130" width="160" height="36" rx="4" fill="#FFFFFF"/>
            <text x="110" y="146" text-anchor="middle" fill="#6E0B14" font-family="Inter, sans-serif" font-weight="800" font-size="9.5" letter-spacing="0.4">CAMPUS IDEES EDUCATIONAL</text>
            <text x="110" y="159" text-anchor="middle" fill="#6E0B14" font-family="Inter, sans-serif" font-weight="800" font-size="9.5" letter-spacing="0.4">SERVICES - KURDISTAN</text>

            <!-- Capital City -->
            <text x="110" y="191" text-anchor="middle" fill="#FFFFFF" font-family="Inter, sans-serif" font-weight="700" font-size="14" letter-spacing="1">CAPITAL CITY</text>
          </svg>
        </div>

        <h1>CESK Unofficial Discord Server</h1>
        <p class="subtitle">
          A welcoming hangout and study hub for students at Campus Idees Educational Services – Kurdistan (Capital City). Share notes, team up on homework, and connect with classmates.
        </p>

        <div class="hero-actions">
          <a href="https://discord.gg/XzMPdWYC8" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
            <!-- Discord Logo SVG -->
            <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M20.317 4.37a19.791 19.791 0 0 0-4.885-1.515.074.074 0 0 0-.079.037c-.21.375-.444.864-.608 1.25a18.27 18.27 0 0 0-5.487 0 12.64 12.64 0 0 0-.617-1.25.077.077 0 0 0-.079-.037A19.736 19.736 0 0 0 3.677 4.37a.07.07 0 0 0-.032.027C.533 9.046-.32 13.58.099 18.057a.082.082 0 0 0 .031.057 19.9 19.9 0 0 0 5.993 3.03.078.078 0 0 0 .084-.028c.462-.63.874-1.295 1.226-1.994.021-.041.001-.09-.041-.106a13.107 13.107 0 0 1-1.872-.892.077.077 0 0 1-.008-.128 10.2 10.2 0 0 0 .372-.292.074.074 0 0 1 .077-.01c3.928 1.793 8.18 1.793 12.062 0a.074.074 0 0 1 .078.01c.12.098.246.198.373.292a.077.077 0 0 1-.006.127 12.299 12.299 0 0 1-1.873.892.077.077 0 0 0-.041.107c.36.698.772 1.362 1.225 1.993a.076.076 0 0 0 .084.028 19.839 19.839 0 0 0 6.002-3.03.077.077 0 0 0 .032-.054c.5-5.177-.838-9.674-3.549-13.66a.061.061 0 0 0-.031-.028z"/>
            </svg>
            Join the Discord Server
          </a>

          <button type="button" id="copyBtn" class="btn btn-secondary">
            Copy Invite Link
          </button>
        </div>

        <div class="invite-pill">discord.gg/XzMPdWYC8</div>
      </div>
    </section>

    <!-- Features / Channels -->
    <section id="features">
      <div class="container">
        <div class="section-header">
          <h2>What You’ll Find Inside</h2>
          <p>Organized spaces built by students, for students — whether you need help before an exam or just want to chill after class.</p>
        </div>

        <div class="grid-3">
          <div class="card">
            <div class="card-icon">📚</div>
            <h3>Homework & Study Help</h3>
            <p>Ask questions about math, science, English, and class assignments. Share notes and help each other prepare for quizzes.</p>
          </div>

          <div class="card">
            <div class="card-icon">💡</div>
            <h3>Exam Prep & Resources</h3>
            <p>Find pinned study guides, past review sheets, and group revision sessions before finals and midterms.</p>
          </div>

          <div class="card">
            <div class="card-icon">🎧</div>
            <h3>Voice Study Lounges</h3>
            <p>Hop into quiet study voice channels or collaborate live on group projects with classmates.</p>
          </div>

          <div class="card">
            <div class="card-icon">💬</div>
            <h3>General Chat & Memes</h3>
            <p>Take a break between classes, share school-friendly memes, and meet students from other grades.</p>
          </div>

          <div class="card">
            <div class="card-icon">🎮</div>
            <h3>Gaming & Hobbies</h3>
            <p>Squad up after school, talk about your favorite games, music, art, coding, and sports.</p>
          </div>

          <div class="card">
            <div class="card-icon">📢</div>
            <h3>Reminders & Events</h3>
            <p>Stay updated on student-shared schedule reminders, server polls, and community events.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Rules -->
    <section id="rules">
      <div class="container">
        <div class="section-header">
          <h2>Server Rules</h2>
          <p>Keep the community welcoming, safe, and helpful for everyone at CESK.</p>
        </div>

        <div class="grid-2">
          <div class="card rule-item">
            <div class="rule-num">1</div>
            <div>
              <h3>Be Respectful</h3>
              <p>Treat all students and members with kindness. Harassment, bullying, hate speech, or personal attacks are strictly not allowed.</p>
            </div>
          </div>

          <div class="card rule-item">
            <div class="rule-num">2</div>
            <div>
              <h3>Keep It School-Appropriate</h3>
              <p>No NSFW content, excessive profanity, or inappropriate links. Keep chats friendly for all grade levels.</p>
            </div>
          </div>

          <div class="card rule-item">
            <div class="rule-num">3</div>
            <div>
              <h3>No Cheating or Spam</h3>
              <p>Help each other learn—don’t ask for or share active test answers. Avoid spamming messages, pings, or self-promotion.</p>
            </div>
          </div>

          <div class="card rule-item">
            <div class="rule-num">4</div>
            <div>
              <h3>Follow Discord’s Terms</h3>
              <p>Follow Discord’s Community Guidelines and Terms of Service, and respect channel topics and moderator instructions.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Final Call to Action -->
    <section id="join">
      <div class="container">
        <div class="cta-box">
          <h2>Ready to Join the Community?</h2>
          <p>Click below to accept the invite and meet fellow Capital City students on the CESK Unofficial Discord Server.</p>
          <a href="https://discord.gg/XzMPdWYC8" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
            Accept Invite &rarr; discord.gg/XzMPdWYC8
          </a>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <p><strong>CESK Unofficial Discord Server</strong> &bull; Capital City Student Community</p>
      <p class="disclaimer">
        Disclaimer: This is an unofficial, student-created Discord server and website. It is not officially affiliated with, endorsed by, or managed by Campus Idees Educational Services – Kurdistan (CESK) administration.
      </p>
    </div>
  </footer>

  <div id="toast" class="toast">Invite link copied to clipboard!</div>

  <script>
    const copyBtn = document.getElementById('copyBtn');
    const toast = document.getElementById('toast');
    const inviteUrl = 'https://discord.gg/XzMPdWYC8';

    copyBtn.addEventListener('click', async () => {
      try {
        await navigator.clipboard.writeText(inviteUrl);
        showToast();
      } catch (err) {
        // Fallback for older browsers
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
      setTimeout(() => {
        toast.classList.remove('show');
      }, 2400);
    }
  </script>
</body>
</html>
