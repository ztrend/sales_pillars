<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Lab to Sales — Pillar Architecture</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Instrument+Serif:ital@0;1&family=JetBrains+Mono:wght@300;400;500&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #eef2f7;
    --bg-soft: #f6f8fb;
    --card: #ffffff;
    --card-hover: #fbfcfe;
    --title: #6aa8e0;
    --title-deep: #4a8fcc;
    --text: #1a2b4a;
    --text-soft: #4a5a7a;
    --text-muted: #8a97b0;
    --border: #dce4ef;
    --shadow-sm: 0 2px 8px rgba(26,43,74,0.06);
    --shadow-md: 0 8px 28px rgba(26,43,74,0.08);
    --shadow-lg: 0 16px 48px rgba(26,43,74,0.12);
    --serif: 'Instrument Serif', Georgia, serif;
    --mono: 'JetBrains Mono', ui-monospace, monospace;
    --sans: 'Inter', system-ui, sans-serif;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  html, body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--sans);
    font-weight: 400;
    line-height: 1.6;
    min-height: 100vh;
    -webkit-font-smoothing: antialiased;
  }

  .frame {
    max-width: 1140px;
    margin: 0 auto;
    padding: 56px 32px 120px;
  }

  header {
    text-align: center;
    margin-bottom: 72px;
  }

  .eyebrow {
    font-family: var(--mono);
    font-size: 11px;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-bottom: 20px;
  }

  h1 {
    font-family: var(--serif);
    font-weight: 400;
    font-size: clamp(40px, 6vw, 68px);
    line-height: 1.05;
    letter-spacing: -0.02em;
    color: var(--title);
    margin-bottom: 20px;
  }

  h1 em { font-style: italic; color: var(--title-deep); }

  .subtitle {
    font-family: var(--sans);
    font-size: 15px;
    color: var(--text-soft);
    max-width: 560px;
    margin: 0 auto;
    font-weight: 400;
    line-height: 1.7;
  }

  /* Landing grid — 5 cards, 3+2 layout */
  .pillar-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
  }

  .pillar-grid .pillar-card:nth-child(4) { grid-column: 1; }
  .pillar-grid .pillar-card:nth-child(5) { grid-column: 2; }

  .pillar-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 32px 28px 28px;
    box-shadow: var(--shadow-sm);
    cursor: pointer;
    transition: transform 0.3s cubic-bezier(0.2,0.8,0.2,1), box-shadow 0.3s ease, background 0.3s ease;
    display: flex;
    flex-direction: column;
    gap: 14px;
    min-height: 200px;
  }

  .pillar-card:hover {
    transform: translateY(-4px);
    box-shadow: var(--shadow-lg);
    background: var(--card-hover);
  }

  .pillar-num {
    font-family: var(--mono);
    font-size: 10px;
    letter-spacing: 0.3em;
    color: var(--title);
    font-weight: 500;
  }

  .pillar-name {
    font-family: var(--serif);
    font-size: 26px;
    line-height: 1.1;
    color: var(--title);
    font-weight: 400;
    letter-spacing: -0.01em;
  }

  .pillar-essence {
    font-size: 14px;
    color: var(--text);
    line-height: 1.6;
    margin-top: auto;
  }

  /* View toggling */
  .landing { display: block; }
  .landing.hidden { display: none; }

  .detail { display: none; animation: fadeIn 0.4s ease; }
  .detail.active { display: block; }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(12px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .back-btn {
    background: transparent;
    border: none;
    color: var(--title);
    font-family: var(--mono);
    font-size: 11px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    cursor: pointer;
    padding: 0;
    margin-bottom: 40px;
    display: inline-flex;
    align-items: center;
    gap: 10px;
    transition: color 0.2s ease, gap 0.2s ease;
  }

  .back-btn:hover { color: var(--title-deep); gap: 14px; }
  .back-btn::before { content: '←'; font-size: 16px; font-family: var(--sans); }

  .detail-header { margin-bottom: 48px; max-width: 820px; }

  .detail-num {
    font-family: var(--mono);
    font-size: 11px;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-bottom: 16px;
  }

  .detail-title {
    font-family: var(--serif);
    font-size: clamp(36px, 5vw, 56px);
    font-weight: 400;
    letter-spacing: -0.02em;
    line-height: 1.05;
    color: var(--title);
    margin-bottom: 28px;
  }

  .why-matters {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 28px 32px;
    font-size: 15px;
    line-height: 1.75;
    color: var(--text);
    box-shadow: var(--shadow-sm);
  }

  .why-label {
    font-family: var(--mono);
    font-size: 10px;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--title);
    display: block;
    margin-bottom: 12px;
    font-weight: 500;
  }

  .subpillars { display: flex; flex-direction: column; gap: 20px; }

  .subpillar {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 28px 32px;
    box-shadow: var(--shadow-sm);
    transition: box-shadow 0.3s ease;
  }

  .subpillar:hover { box-shadow: var(--shadow-md); }

  .subpillar-head {
    display: flex;
    align-items: baseline;
    gap: 18px;
    margin-bottom: 22px;
    padding-bottom: 18px;
    border-bottom: 1px solid var(--border);
  }

  .subpillar-index {
    font-family: var(--mono);
    font-size: 11px;
    color: var(--title);
    letter-spacing: 0.15em;
    min-width: 32px;
    font-weight: 500;
  }

  .subpillar-title {
    font-family: var(--serif);
    font-size: 24px;
    font-weight: 400;
    letter-spacing: -0.01em;
    color: var(--title);
  }

  .posts {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 12px;
  }

  .post-slot {
    background: var(--bg-soft);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 16px 18px;
    min-height: 120px;
    transition: all 0.2s ease;
  }

  .post-slot:hover { background: var(--card); border-color: var(--title); }
  .post-slot:focus-within {
    background: var(--card);
    border-color: var(--title);
    box-shadow: 0 0 0 3px rgba(106,168,224,0.15);
  }

  .post-type {
    font-family: var(--mono);
    font-size: 9px;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    color: var(--title);
    margin-bottom: 10px;
    font-weight: 500;
  }

  .post-content {
    font-size: 13px;
    color: var(--text);
    line-height: 1.55;
    outline: none;
    min-height: 70px;
  }

  .post-content:empty::before {
    content: attr(data-placeholder);
    color: var(--text-muted);
    font-style: italic;
    font-size: 12px;
  }

  .export-bar { position: fixed; bottom: 28px; right: 28px; z-index: 100; }

  .export-btn {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 999px;
    color: var(--text);
    font-family: var(--mono);
    font-size: 10px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    padding: 14px 22px;
    cursor: pointer;
    transition: all 0.25s ease;
    box-shadow: var(--shadow-md);
    font-weight: 500;
  }

  .export-btn:hover { color: var(--title); transform: translateY(-2px); box-shadow: var(--shadow-lg); }
  .export-btn.success { color: var(--title); border-color: var(--title); }

  footer {
    margin-top: 96px;
    padding-top: 32px;
    border-top: 1px solid var(--border);
    font-family: var(--mono);
    font-size: 10px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--text-muted);
    display: flex;
    justify-content: space-between;
  }

  @media (max-width: 900px) {
    .pillar-grid { grid-template-columns: repeat(2, 1fr); }
    .pillar-grid .pillar-card:nth-child(4),
    .pillar-grid .pillar-card:nth-child(5) { grid-column: auto; }
  }

  @media (max-width: 640px) {
    .frame { padding: 36px 20px 100px; }
    .pillar-grid { grid-template-columns: 1fr; }
    .pillar-grid .pillar-card:nth-child(4),
    .pillar-grid .pillar-card:nth-child(5) { grid-column: auto; }
    .pillar-card { min-height: 0; padding: 26px 24px 24px; }
    .posts { grid-template-columns: 1fr; }
    .subpillar { padding: 22px 20px; }
    .subpillar-head { flex-direction: column; gap: 6px; align-items: flex-start; }
    .why-matters { padding: 22px 20px; }
    footer { flex-direction: column; gap: 10px; text-align: center; justify-content: center; }
    .export-bar { bottom: 16px; right: 16px; }
    .export-btn { padding: 12px 18px; font-size: 9px; }
    .form-card { padding: 28px 20px 36px; }
    .interest-bar { padding: 36px 20px 0; }
  }

  /* ── INTEREST BUTTON ── */
  .interest-bar {
    text-align: center;
    padding: 48px 32px 0;
    margin-top: 16px;
  }

  .interest-btn {
    display: inline-block;
    background: var(--title);
    color: #ffffff;
    font-family: var(--mono);
    font-size: 11px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    border: none;
    padding: 18px 36px;
    border-radius: 999px;
    box-shadow: var(--shadow-md);
    cursor: pointer;
    transition: background 0.25s ease, transform 0.25s ease, box-shadow 0.25s ease;
    font-weight: 500;
  }

  .interest-btn:hover {
    background: var(--title-deep);
    transform: translateY(-3px);
    box-shadow: var(--shadow-lg);
  }

  /* ── FORM VIEW ── */
  .form-view { display: none; animation: fadeIn 0.4s ease; }
  .form-view.active { display: block; }

  .form-back {
    background: transparent;
    border: none;
    color: var(--title);
    font-family: var(--mono);
    font-size: 11px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    cursor: pointer;
    padding: 0;
    margin-bottom: 40px;
    display: inline-flex;
    align-items: center;
    gap: 10px;
    transition: color 0.2s ease, gap 0.2s ease;
  }

  .form-back:hover { color: var(--title-deep); gap: 14px; }
  .form-back::before { content: '←'; font-size: 16px; font-family: var(--sans); }

  .form-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 40px 40px 48px;
    box-shadow: var(--shadow-sm);
    max-width: 680px;
    margin: 0 auto;
  }

  .form-title {
    font-family: var(--serif);
    font-size: clamp(28px, 4vw, 40px);
    font-weight: 400;
    color: var(--title);
    letter-spacing: -0.02em;
    line-height: 1.1;
    margin-bottom: 10px;
  }

  .form-sub {
    font-size: 14px;
    color: var(--text-soft);
    margin-bottom: 36px;
    line-height: 1.65;
  }

  .form-group {
    display: flex;
    flex-direction: column;
    gap: 8px;
    margin-bottom: 24px;
  }

  .form-label {
    font-family: var(--mono);
    font-size: 10px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--title);
    font-weight: 500;
  }

  .form-select,
  .form-input {
    background: var(--bg-soft);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 14px 16px;
    font-family: var(--sans);
    font-size: 14px;
    color: var(--text);
    outline: none;
    transition: border-color 0.2s ease, box-shadow 0.2s ease;
    width: 100%;
    -webkit-appearance: none;
    appearance: none;
  }

  .form-select:focus,
  .form-input:focus {
    border-color: var(--title);
    box-shadow: 0 0 0 3px rgba(106,168,224,0.15);
    background: var(--card);
  }

  .form-select {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%238a97b0' stroke-width='1.5' fill='none' stroke-linecap='round'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 16px center;
    padding-right: 40px;
    cursor: pointer;
  }

  .form-divider {
    border: none;
    border-top: 1px solid var(--border);
    margin: 32px 0;
  }

  .form-submit {
    width: 100%;
    background: var(--title);
    color: #ffffff;
    font-family: var(--mono);
    font-size: 11px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    border: none;
    padding: 18px 36px;
    border-radius: 999px;
    box-shadow: var(--shadow-md);
    cursor: pointer;
    transition: background 0.25s ease, transform 0.25s ease, box-shadow 0.25s ease;
    font-weight: 500;
    margin-top: 8px;
  }

  .form-submit:hover {
    background: var(--title-deep);
    transform: translateY(-2px);
    box-shadow: var(--shadow-lg);
  }

  .form-success { display: none; text-align: center; padding: 48px 20px; }
  .form-success.active { display: block; }

  .form-success-icon { font-size: 44px; margin-bottom: 20px; }

  .form-success-title {
    font-family: var(--serif);
    font-size: 32px;
    color: var(--title);
    margin-bottom: 12px;
    font-weight: 400;
  }

  .form-success-text {
    font-size: 15px;
    color: var(--text-soft);
    line-height: 1.7;
  }
</style>
</head>
<body>
<div class="frame">

  <!-- LANDING -->
  <div class="landing" id="landing">
    <header>
      <div class="eyebrow">Knowledge Architecture · v2</div>
      <h1>Lab to <em>Sales</em></h1>
      <p class="subtitle">Five pillars of sales training for scientists and technical operators.</p>
    </header>

    <div class="pillar-grid">
      <div class="pillar-card" data-pillar="p1">
        <div class="pillar-num">Pillar 01</div>
        <div class="pillar-name">Business Environment Diagnosis</div>
        <div class="pillar-essence">The diagnostic lens. Know the terrain, the technology cycle, and the competitive field before you choose a path.</div>
      </div>

      <div class="pillar-card" data-pillar="p2">
        <div class="pillar-num">Pillar 02</div>
        <div class="pillar-name">Sales Strategy</div>
        <div class="pillar-essence">Which relationships earn your finite hours, and over what horizon. Revenue logic, ICP, and multiyear positioning.</div>
      </div>

      <div class="pillar-card" data-pillar="p3">
        <div class="pillar-num">Pillar 03</div>
        <div class="pillar-name">From First Contact to Closing a Sale</div>
        <div class="pillar-essence">The weekly workflow. From prospecting to post-sale — each stage with its own skills and discipline.</div>
      </div>

      <div class="pillar-card" data-pillar="p4">
        <div class="pillar-num">Pillar 04</div>
        <div class="pillar-name">Conversations That Matter (Communication Competencies)</div>
        <div class="pillar-essence">The human layer. Presence, listening, trust — what knowledge alone can never deliver.</div>
      </div>

      <div class="pillar-card" data-pillar="p5">
        <div class="pillar-num">Pillar 05</div>
        <div class="pillar-name">Sales Management Systems</div>
        <div class="pillar-essence">The CRM and rhythm that think for you, so you can be fully human in the room.</div>
      </div>
    </div>

    <div class="interest-bar">
      <button class="interest-btn" onclick="showForm()">I want a specific training request</button>
    </div>

    <footer>
      <div>Lab to Sales</div>
      <div>Five Pillars · v2.0</div>
    </footer>
  </div>

  <!-- PILLAR 1 -->
  <section class="detail" id="p1">
    <button class="back-btn" onclick="showLanding()">Back to pillars</button>
    <div class="detail-header">
      <div class="detail-num">Pillar 01 · Diagnostic Lens</div>
      <h2 class="detail-title">Business Environment Diagnosis</h2>
      <div class="why-matters">
        <span class="why-label">Why this matters</span>
        You can't sell effectively without knowing what complexity tier you're operating in and what the surrounding environment demands. A consumables cycle and a pharma cycle are different sports. This pillar is the diagnostic lens that tells you which playbook to apply, which market forces to track, and how long your horizon needs to be.
      </div>
    </div>
    <div class="subpillars">
      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">1.1</span><h3 class="subpillar-title">Product Complexity Tiers</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="Personal story showing the complexity spectrum…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Framework to diagnose your tier…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Company examples across tiers…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">1.2</span><h3 class="subpillar-title">Technology Waves &amp; Cycle Positioning</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="A wave you rode, missed, or repositioned inside…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="How to read your tech's life-cycle position and act on it…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="NGS / biotech wave data and positioning examples…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">1.3</span><h3 class="subpillar-title">Market Context &amp; Regulation</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="When a macro shift or regulation changed a deal…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="How to scan market signals and regulatory changes weekly…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Current biotech macro indicators and regulatory landscape…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">1.4</span><h3 class="subpillar-title">Competitive Landscape</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="Story about losing or winning against competition…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Frame for competitive positioning and differentiation…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Competitor teardown example…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">1.5</span><h3 class="subpillar-title">Company Context</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="When company goals reshaped your entire strategy…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="How to align your selling to company goals and stage…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Context audit template…"></div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- PILLAR 2 -->
  <section class="detail" id="p2">
    <button class="back-btn" onclick="showLanding()">Back to pillars</button>
    <div class="detail-header">
      <div class="detail-num">Pillar 02 · Knowledge Base</div>
      <h2 class="detail-title">Sales Strategy</h2>
      <div class="why-matters">
        <span class="why-label">Why this matters</span>
        You have finite hours. Strategy is deciding which relationships deserve them. In biotech, you're building multiyear partnerships, not transactions — the map of who to invest in, and why, matters more than any single conversation.
      </div>
    </div>
    <div class="subpillars">
      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">2.1</span><h3 class="subpillar-title">Yearly Target &amp; Revenue Mapping</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="Story about a year shaped by the target…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="How to decompose a target into segments and relationships…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Target-mapping and revenue logic examples…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">2.2</span><h3 class="subpillar-title">Relationship Prioritization</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="A relationship worth years of patience…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Frame for ranking relationships by potential and fit…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Patterns from multiyear accounts…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">2.3</span><h3 class="subpillar-title">Multiyear Positioning</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="Playing the long game in a short-term culture…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="How to structure a 3-year relationship position…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Companies and sellers that won via patience…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">2.4</span><h3 class="subpillar-title">Ideal Client Profile &amp; Buyer Spectrum</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="Story about learning your ICP the hard way — and the buyer persona that surprised you…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="How to write and test an ICP, then map the technical-depth spectrum of who you'll actually meet…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="ICP examples in biotech + persona archetypes across the technical spectrum…"></div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- PILLAR 3 -->
  <section class="detail" id="p3">
    <button class="back-btn" onclick="showLanding()">Back to pillars</button>
    <div class="detail-header">
      <div class="detail-num">Pillar 03 · Knowledge Base</div>
      <h2 class="detail-title">From First Contact to Closing a Sale</h2>
      <div class="why-matters">
        <span class="why-label">Why this matters</span>
        The day-to-day workflow. Leads, prospecting, conversations, closing, account management — each stage has its own skills and pitfalls. Most sellers drift between stages without awareness. Clarity here is what makes a disciplined operator.
      </div>
    </div>
    <div class="subpillars">
      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">3.1</span><h3 class="subpillar-title">Prospecting &amp; Lead Generation</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="A prospecting breakthrough or failure…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="A prospecting rhythm that works…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Source quality comparison…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">3.2</span><h3 class="subpillar-title">Discovery &amp; Qualification</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="The question that opened a deal…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Discovery conversation structure…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Qualification frameworks compared…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">3.3</span><h3 class="subpillar-title">Consultative Conversation</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="A meeting that became a partnership…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="How to run a consultative call…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Consulting vs selling — the evidence…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">3.4</span><h3 class="subpillar-title">Objection Handling</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="An objection that was really a signal…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Handling resistance with curiosity and empathy…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Most common biotech objections and patterns…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">3.5</span><h3 class="subpillar-title">Closing</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="The close that taught you the most…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="How to ask without pushing…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Closing patterns that work in biotech…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">3.6</span><h3 class="subpillar-title">Post-Sales &amp; Account Management</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="A client who referred three more…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Post-sale rhythm that deepens trust…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Retention data in B2B biotech…"></div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- PILLAR 4 -->
  <section class="detail" id="p4">
    <button class="back-btn" onclick="showLanding()">Back to pillars</button>
    <div class="detail-header">
      <div class="detail-num">Pillar 04 · Human Element</div>
      <h2 class="detail-title">Conversations That Matter (Communication Competencies)</h2>
      <div class="why-matters">
        <span class="why-label">Why this matters</span>
        Knowledge doesn't close deals — humans do. The capacity to listen, stay present, build trust, and hold an authentic conversation is what separates information delivery from genuine partnership. This is the layer your training teaches that nobody else does.
      </div>
    </div>
    <div class="subpillars">
      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">4.1</span><h3 class="subpillar-title">Presence &amp; Emotional Awareness</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="A moment where presence changed everything…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Pre-meeting presence practice…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Why presence outperforms scripts…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">4.2</span><h3 class="subpillar-title">Active Listening &amp; Questioning</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="The answer you got from shutting up…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Questions that unlock insight…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Listening as hypothesis testing…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">4.3</span><h3 class="subpillar-title">Trust Building</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="Trust earned by saying no…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Trust micro-moves across a sales cycle…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Trust signals scientists respond to…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">4.4</span><h3 class="subpillar-title">Authentic Communication</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="When scripts failed and honesty worked…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Finding your voice as a seller…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Authenticity bias in technical buyers…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">4.5</span><h3 class="subpillar-title">Stakeholder Navigation</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="The champion you didn't know you had…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Stakeholder map template…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Stakeholder count vs deal complexity…"></div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- PILLAR 5 -->
  <section class="detail" id="p5">
    <button class="back-btn" onclick="showLanding()">Back to pillars</button>
    <div class="detail-header">
      <div class="detail-num">Pillar 05 · Knowledge Base</div>
      <h2 class="detail-title">Sales Management Systems</h2>
      <div class="why-matters">
        <span class="why-label">Why this matters</span>
        Your CRM and operational rhythm should think for you, so your energy goes to strategy and human interaction, not remembering. Good systems create space for good selling.
      </div>
    </div>
    <div class="subpillars">
      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">5.1</span><h3 class="subpillar-title">CRM Architecture</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="A CRM rebuild that changed your week…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Minimum viable CRM for a biotech seller…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Simple vs enterprise CRM trade-offs…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">5.2</span><h3 class="subpillar-title">Pipeline Management</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="When the pipeline lied to you…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="How to run a weekly pipeline review…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Pipeline hygiene metrics…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">5.3</span><h3 class="subpillar-title">Operational Rhythm</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="The day that broke you into a rhythm…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Daily/weekly/monthly cadence design…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Focus blocks and deep work for sellers…"></div></div>
        </div>
      </div>

      <div class="subpillar">
        <div class="subpillar-head"><span class="subpillar-index">5.4</span><h3 class="subpillar-title">Follow-up &amp; Cadence Systems</h3></div>
        <div class="posts">
          <div class="post-slot"><div class="post-type">Story</div><div class="post-content" contenteditable="true" data-placeholder="A follow-up that reopened a dead deal…"></div></div>
          <div class="post-slot"><div class="post-type">How-To</div><div class="post-content" contenteditable="true" data-placeholder="Follow-up sequence templates…"></div></div>
          <div class="post-slot"><div class="post-type">Research</div><div class="post-content" contenteditable="true" data-placeholder="Optimal touch cadence data…"></div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- FORM VIEW -->
  <section class="form-view" id="formView">
    <button class="form-back" onclick="showLanding()">Back to pillars</button>

    <div class="form-card">
      <h2 class="form-title">Tell me what you need.</h2>
      <p class="form-sub">Share your training focus and I'll be in touch with the right next step.</p>
      <iframe data-tally-src="https://tally.so/embed/81jjy5?alignLeft=1&hideTitle=1&transparentBackground=1&dynamicHeight=1" loading="lazy" width="100%" height="465" frameborder="0" marginheight="0" marginwidth="0" title="Sales training request"></iframe>
      <script>var d=document,w="https://tally.so/widgets/embed.js",v=function(){"undefined"!=typeof Tally?Tally.loadEmbeds():d.querySelectorAll("iframe[data-tally-src]:not([src])").forEach((function(e){e.src=e.dataset.tallySrc}))};if("undefined"!=typeof Tally)v();else if(d.querySelector('script[src="'+w+'"]')==null){var s=d.createElement("script");s.src=w,s.onload=v,s.onerror=v,d.body.appendChild(s);}</script>
    </div>

    <div class="form-success" id="formSuccess">
      <div class="form-success-icon">✦</div>
      <h3 class="form-success-title">Request received.</h3>
      <p class="form-success-text">I'll be in touch within 48 hours.<br>Thank you for your interest.</p>
    </div>
  </section>

</div>
  <button class="export-btn" id="exportBtn">Export Markdown</button>
</div>

<script>
  const landing = document.getElementById('landing');
  const details = document.querySelectorAll('.detail');
  const cards = document.querySelectorAll('.pillar-card');

  function showPillar(id) {
    landing.classList.add('hidden');
    details.forEach(d => d.classList.remove('active'));
    document.getElementById(id).classList.add('active');
    window.scrollTo({ top: 0, behavior: 'instant' });
  }

  function showForm() {
    landing.classList.add('hidden');
    details.forEach(d => d.classList.remove('active'));
    document.getElementById('formView').classList.add('active');
    window.scrollTo({ top: 0, behavior: 'instant' });
  }

  function showLanding() {
    landing.classList.remove('hidden');
    details.forEach(d => d.classList.remove('active'));
    document.getElementById('formView').classList.remove('active');
    window.scrollTo({ top: 0, behavior: 'instant' });
  }

  cards.forEach(card => {
    card.addEventListener('click', () => showPillar(card.dataset.pillar));
  });

  document.getElementById('exportBtn').addEventListener('click', async () => {
    const btn = document.getElementById('exportBtn');
    let md = '# The Empathetic Seller — Pillar Architecture\n\n';

    document.querySelectorAll('.detail').forEach(panel => {
      const title = panel.querySelector('.detail-title').textContent.trim();
      const number = panel.querySelector('.detail-num').textContent.trim();
      const why = panel.querySelector('.why-matters').textContent.replace('Why this matters', '').trim();
      md += `## ${number} — ${title}\n\n`;
      md += `**Why this matters:** ${why}\n\n`;
      panel.querySelectorAll('.subpillar').forEach(sp => {
        const idx = sp.querySelector('.subpillar-index').textContent.trim();
        const spTitle = sp.querySelector('.subpillar-title').textContent.trim();
        md += `### ${idx} ${spTitle}\n\n`;
        sp.querySelectorAll('.post-slot').forEach(slot => {
          const type = slot.querySelector('.post-type').textContent.trim();
          const content = slot.querySelector('.post-content').textContent.trim();
          md += `- **${type}:** ${content || '_(empty)_'}\n`;
        });
        md += '\n';
      });
      md += '---\n\n';
    });

    try {
      await navigator.clipboard.writeText(md);
      btn.textContent = 'Copied ✓';
      btn.classList.add('success');
      setTimeout(() => { btn.textContent = 'Export Markdown'; btn.classList.remove('success'); }, 2000);
    } catch (err) {
      const blob = new Blob([md], { type: 'text/markdown' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = 'lab_to_sales_pillars.md'; a.click();
      URL.revokeObjectURL(url);
      btn.textContent = 'Downloaded ✓';
      btn.classList.add('success');
      setTimeout(() => { btn.textContent = 'Export Markdown'; btn.classList.remove('success'); }, 2000);
    }
  });
</script>
</body>
</html>
