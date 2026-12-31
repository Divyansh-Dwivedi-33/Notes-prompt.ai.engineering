[Module1_PromptEngineering_Notes.html](https://github.com/user-attachments/files/37058889/Module1_PromptEngineering_Notes.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Module I — Introduction to Prompt Engineering</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Source+Serif+4:ital,wght@0,300;0,400;0,600;1,300;1,400&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #1a1814;
    --ink2: #3d3a34;
    --ink3: #6b6760;
    --paper: #faf8f3;
    --paper2: #f3f0e8;
    --paper3: #ece8dc;
    --accent: #c84b2f;
    --accent2: #1a5c8a;
    --accent3: #2d7a4f;
    --accent4: #8b4a9c;
    --gold: #b8860b;
    --border: #d4cfc2;
    --highlight: #fff3cd;
    --highlight2: #d4edda;
    --highlight3: #d1ecf1;
    --code-bg: #1e1e1e;
    --code-text: #d4d4d4;
    --tag-bg: #e8e3d8;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    font-family: 'Source Serif 4', Georgia, serif;
    background: var(--paper);
    color: var(--ink);
    font-size: 16px;
    line-height: 1.8;
  }

  /* ── COVER PAGE ── */
  .cover {
    min-height: 100vh;
    background: var(--ink);
    color: var(--paper);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 3rem;
    position: relative;
    overflow: hidden;
  }
  .cover::before {
    content: '';
    position: absolute;
    top: -50%;
    left: -50%;
    width: 200%;
    height: 200%;
    background: repeating-linear-gradient(
      45deg,
      transparent,
      transparent 40px,
      rgba(255,255,255,0.015) 40px,
      rgba(255,255,255,0.015) 41px
    );
  }
  .cover-tag {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 1.5rem;
    border: 1px solid rgba(200,75,47,0.4);
    padding: 6px 16px;
    border-radius: 2px;
  }
  .cover h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(2.5rem, 6vw, 4.5rem);
    font-weight: 900;
    line-height: 1.1;
    margin-bottom: 1rem;
    letter-spacing: -0.02em;
  }
  .cover h1 span { color: var(--accent); }
  .cover-subtitle {
    font-size: 1.1rem;
    color: rgba(250,248,243,0.6);
    max-width: 500px;
    margin: 1rem auto 3rem;
    font-weight: 300;
    font-style: italic;
  }
  .cover-stats {
    display: flex;
    gap: 3rem;
    margin-top: 2rem;
  }
  .cover-stat { text-align: center; }
  .cover-stat .num {
    font-family: 'Playfair Display', serif;
    font-size: 2.5rem;
    font-weight: 700;
    color: var(--accent);
    display: block;
  }
  .cover-stat .label {
    font-size: 11px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: rgba(250,248,243,0.5);
  }
  .cover-divider {
    width: 80px;
    height: 2px;
    background: var(--accent);
    margin: 2rem auto;
  }

  /* ── TOC ── */
  .toc {
    max-width: 860px;
    margin: 0 auto;
    padding: 4rem 2rem;
  }
  .toc-title {
    font-family: 'Playfair Display', serif;
    font-size: 1.8rem;
    font-weight: 700;
    margin-bottom: 2rem;
    color: var(--ink);
    border-bottom: 2px solid var(--ink);
    padding-bottom: 0.75rem;
  }
  .toc-list { list-style: none; }
  .toc-list li {
    display: flex;
    align-items: baseline;
    gap: 0.5rem;
    padding: 0.4rem 0;
    border-bottom: 1px dotted var(--border);
    cursor: pointer;
    transition: color 0.2s;
  }
  .toc-list li:hover { color: var(--accent); }
  .toc-num {
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    color: var(--accent);
    min-width: 2.5rem;
    font-weight: 500;
  }
  .toc-text { flex: 1; font-size: 15px; }
  .toc-dots { flex: 1; border-bottom: 1px dotted var(--border); margin: 0 0.5rem 4px; }
  .toc-sub {
    list-style: none;
    padding-left: 2rem;
  }
  .toc-sub li {
    border-bottom: none !important;
    padding: 0.2rem 0;
    font-size: 14px;
    color: var(--ink3);
  }

  /* ── MAIN CONTENT ── */
  .content {
    max-width: 860px;
    margin: 0 auto;
    padding: 2rem 2rem 6rem;
  }

  /* ── SECTION HEADERS ── */
  .section-header {
    margin: 4rem 0 2rem;
    padding-top: 2rem;
    border-top: 3px solid var(--ink);
    position: relative;
  }
  .section-number {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 0.5rem;
    display: block;
  }
  .section-header h2 {
    font-family: 'Playfair Display', serif;
    font-size: 2rem;
    font-weight: 700;
    line-height: 1.2;
    color: var(--ink);
  }
  .section-header h3 {
    font-family: 'Playfair Display', serif;
    font-size: 1.4rem;
    font-weight: 700;
    margin: 2rem 0 1rem;
    color: var(--ink);
  }

  /* ── SUBSECTION ── */
  .subsection { margin: 2.5rem 0; }
  .subsection-title {
    font-family: 'Source Serif 4', serif;
    font-size: 1.15rem;
    font-weight: 600;
    color: var(--accent2);
    margin-bottom: 0.75rem;
    padding-left: 1rem;
    border-left: 3px solid var(--accent2);
  }

  /* ── DEFINITION BOX ── */
  .def-box {
    background: var(--ink);
    color: var(--paper);
    border-radius: 4px;
    padding: 1.5rem 1.75rem;
    margin: 1.5rem 0;
    position: relative;
  }
  .def-box::before {
    content: 'DEFINITION';
    position: absolute;
    top: -10px;
    left: 16px;
    background: var(--accent);
    color: white;
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.2em;
    padding: 2px 10px;
    border-radius: 2px;
  }
  .def-box p {
    font-size: 1.05rem;
    line-height: 1.7;
    color: rgba(250,248,243,0.92);
  }
  .def-box strong { color: var(--accent); }

  /* ── KEY CONCEPT BOX ── */
  .key-box {
    border: 1.5px solid var(--border);
    border-left: 4px solid var(--accent3);
    background: var(--paper2);
    border-radius: 0 4px 4px 0;
    padding: 1.25rem 1.5rem;
    margin: 1.5rem 0;
  }
  .key-box-title {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--accent3);
    margin-bottom: 0.5rem;
  }

  /* ── EXAMPLE BOX ── */
  .example-box {
    border: 1px solid var(--border);
    border-radius: 4px;
    overflow: hidden;
    margin: 1.5rem 0;
  }
  .example-header {
    background: var(--paper3);
    padding: 0.6rem 1rem;
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--ink3);
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }
  .example-header .dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    background: var(--accent);
    display: inline-block;
  }
  .example-body { padding: 1.25rem 1.5rem; }
  .example-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 0.15em;
    color: var(--ink3);
    margin-bottom: 0.3rem;
  }
  .prompt-block {
    background: #1e2433;
    color: #c8d8f0;
    border-radius: 4px;
    padding: 1rem 1.25rem;
    font-family: 'JetBrains Mono', monospace;
    font-size: 13.5px;
    line-height: 1.6;
    margin: 0.5rem 0 1rem;
    white-space: pre-wrap;
    word-break: break-word;
    position: relative;
  }
  .prompt-block .kw { color: #569cd6; }
  .prompt-block .str { color: #ce9178; }
  .prompt-block .cmt { color: #6a9955; font-style: italic; }
  .response-block {
    background: #f0f7f0;
    border: 1px solid #b8d8b8;
    border-radius: 4px;
    padding: 1rem 1.25rem;
    font-size: 14.5px;
    line-height: 1.7;
    color: var(--ink2);
    margin: 0.5rem 0;
  }
  .vs-row {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
    margin: 1rem 0;
  }
  .vs-bad { border-top: 3px solid #dc3545; }
  .vs-good { border-top: 3px solid #28a745; }
  .vs-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 0.15em;
    padding: 4px 0;
    margin-bottom: 0.5rem;
  }
  .vs-bad .vs-label { color: #dc3545; }
  .vs-good .vs-label { color: #28a745; }

  /* ── NOTE / REMEMBER ── */
  .note {
    background: var(--highlight);
    border: 1px solid #ffc107;
    border-radius: 4px;
    padding: 1rem 1.25rem;
    margin: 1.25rem 0;
    font-size: 14.5px;
  }
  .note::before {
    content: '📌 NOTE: ';
    font-weight: 600;
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.1em;
  }
  .tip {
    background: var(--highlight2);
    border: 1px solid #28a745;
    border-radius: 4px;
    padding: 1rem 1.25rem;
    margin: 1.25rem 0;
    font-size: 14.5px;
  }
  .tip::before {
    content: '✅ TIP: ';
    font-weight: 600;
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.1em;
  }
  .remember {
    background: var(--highlight3);
    border: 1px solid #17a2b8;
    border-radius: 4px;
    padding: 1rem 1.25rem;
    margin: 1.25rem 0;
    font-size: 14.5px;
  }
  .remember::before {
    content: '🔑 REMEMBER: ';
    font-weight: 600;
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.1em;
  }

  /* ── FIGURE CAPTIONS ── */
  .fig-wrap {
    margin: 2rem 0;
    border: 1px solid var(--border);
    border-radius: 4px;
    overflow: hidden;
  }
  .fig-inner { padding: 1.5rem; background: var(--paper2); }
  .fig-caption {
    background: var(--paper3);
    border-top: 1px solid var(--border);
    padding: 0.6rem 1rem;
    font-size: 13px;
    color: var(--ink3);
    font-style: italic;
  }

  /* ── DIAGRAM SVG ── */
  svg { max-width: 100%; display: block; margin: 0 auto; }

  /* ── TABLE ── */
  .data-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 14.5px;
    margin: 1.5rem 0;
  }
  .data-table th {
    background: var(--ink);
    color: var(--paper);
    padding: 0.7rem 1rem;
    text-align: left;
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    font-weight: 500;
  }
  .data-table td {
    padding: 0.7rem 1rem;
    border-bottom: 1px solid var(--border);
    vertical-align: top;
    line-height: 1.6;
  }
  .data-table tr:nth-child(even) td { background: var(--paper2); }
  .data-table tr:hover td { background: var(--paper3); }

  /* ── COMPONENT ANATOMY ── */
  .anatomy-wrap {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
    margin: 1.5rem 0;
  }
  .anatomy-card {
    border: 1.5px solid var(--border);
    border-radius: 6px;
    padding: 1.25rem;
    background: white;
  }
  .anatomy-card-title {
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    font-weight: 500;
    margin-bottom: 0.6rem;
  }
  .anatomy-card p { font-size: 14px; color: var(--ink2); line-height: 1.6; }

  /* ── TIMELINE / EVOLUTION ── */
  .timeline {
    position: relative;
    padding-left: 2rem;
    margin: 2rem 0;
  }
  .timeline::before {
    content: '';
    position: absolute;
    left: 7px;
    top: 0;
    bottom: 0;
    width: 2px;
    background: var(--border);
  }
  .timeline-item {
    position: relative;
    margin-bottom: 1.5rem;
    padding-left: 1rem;
  }
  .timeline-item::before {
    content: '';
    position: absolute;
    left: -1.6rem;
    top: 0.4rem;
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background: var(--accent);
    border: 2px solid var(--paper);
    box-shadow: 0 0 0 2px var(--accent);
  }
  .timeline-year {
    font-family: 'JetBrains Mono', monospace;
    font-size: 12px;
    font-weight: 500;
    color: var(--accent);
    margin-bottom: 0.2rem;
  }
  .timeline-item h4 { font-size: 15px; font-weight: 600; margin-bottom: 0.2rem; }
  .timeline-item p { font-size: 14px; color: var(--ink2); }

  /* ── CHALLENGE TYPES ── */
  .challenge-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 1rem;
    margin: 1.5rem 0;
  }
  .challenge-card {
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 1.25rem;
    background: white;
    border-top: 3px solid var(--accent4);
  }
  .challenge-card h4 {
    font-size: 14px;
    font-weight: 600;
    margin-bottom: 0.5rem;
    color: var(--accent4);
  }
  .challenge-card p { font-size: 13.5px; color: var(--ink2); line-height: 1.6; }

  /* ── TOOLS TABLE ── */
  .tools-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1rem;
    margin: 1.5rem 0;
  }
  .tool-card {
    background: var(--ink);
    color: var(--paper);
    border-radius: 6px;
    padding: 1.25rem;
  }
  .tool-card h4 {
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px;
    font-weight: 500;
    margin-bottom: 0.5rem;
    color: var(--accent);
  }
  .tool-card p { font-size: 13px; color: rgba(250,248,243,0.75); line-height: 1.5; }

  /* ── MULTIMODAL SECTION ── */
  .multimodal-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1rem;
    margin: 1.5rem 0;
  }
  .mm-card {
    background: var(--paper2);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 1.25rem;
    text-align: center;
  }
  .mm-icon {
    font-size: 2rem;
    margin-bottom: 0.75rem;
    display: block;
  }
  .mm-card h4 { font-size: 14px; font-weight: 600; margin-bottom: 0.4rem; }
  .mm-card p { font-size: 13px; color: var(--ink3); }

  /* ── REVIEW / SUMMARY BOX ── */
  .summary-box {
    background: var(--ink);
    color: var(--paper);
    border-radius: 6px;
    padding: 2rem;
    margin: 3rem 0;
  }
  .summary-box h3 {
    font-family: 'Playfair Display', serif;
    font-size: 1.3rem;
    color: var(--accent);
    margin-bottom: 1.25rem;
    border-bottom: 1px solid rgba(200,75,47,0.4);
    padding-bottom: 0.5rem;
  }
  .summary-box ul { list-style: none; padding: 0; }
  .summary-box ul li {
    padding: 0.3rem 0 0.3rem 1.5rem;
    position: relative;
    font-size: 14.5px;
    color: rgba(250,248,243,0.88);
    border-bottom: 1px solid rgba(255,255,255,0.06);
  }
  .summary-box ul li::before {
    content: '→';
    position: absolute;
    left: 0;
    color: var(--accent);
  }

  /* ── PAGE BREAK ── */
  p { margin-bottom: 0.9rem; }
  .indent { text-indent: 1.5rem; }
  .highlight { background: rgba(255,215,0,0.3); padding: 1px 3px; border-radius: 2px; }
  .mono { font-family: 'JetBrains Mono', monospace; font-size: 0.9em; background: var(--paper3); padding: 2px 6px; border-radius: 3px; }
  .accent-text { color: var(--accent); font-weight: 600; }
  .badge {
    display: inline-block;
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 3px 10px;
    border-radius: 3px;
    margin: 0 3px;
    vertical-align: middle;
  }
  .badge-red { background: #fde8e8; color: #c0392b; border: 1px solid #e5a8a8; }
  .badge-green { background: #e8f5e9; color: #2e7d32; border: 1px solid #a8d5a8; }
  .badge-blue { background: #e3f2fd; color: #1565c0; border: 1px solid #a8c8f0; }
  .badge-purple { background: #f3e5f5; color: #6a1b9a; border: 1px solid #d0a8e0; }

  .page-footer {
    background: var(--ink);
    color: rgba(250,248,243,0.4);
    text-align: center;
    padding: 1.5rem;
    font-size: 12px;
    font-family: 'JetBrains Mono', monospace;
    letter-spacing: 0.1em;
  }

  @media print {
    .cover { min-height: auto; padding: 3rem 2rem; }
    .content { padding: 1rem; }
  }
</style>
</head>
<body>

<!-- ═══════════════════════════════════════════════════ COVER -->
<div class="cover">
  <div class="cover-tag">University Notes · Summer Preparation</div>
  <h1>Introduction to<br><span>Prompt Engineering</span></h1>
  <p class="cover-subtitle">A complete, exam-ready guide covering all 8 lecture hours of Module I — from first principles to industry applications</p>
  <div class="cover-divider"></div>
  <div class="cover-stats">
    <div class="cover-stat"><span class="num">6</span><span class="label">Major Topics</span></div>
    <div class="cover-stat"><span class="num">8</span><span class="label">Lecture Hours</span></div>
    <div class="cover-stat"><span class="num">30+</span><span class="label">Examples</span></div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════ TOC -->
<div class="toc">
  <p class="toc-title">Table of Contents</p>
  <ul class="toc-list">
    <li onclick="document.getElementById('s1').scrollIntoView({behavior:'smooth'})">
      <span class="toc-num">1.0</span><span class="toc-text">Overview of Prompt Engineering</span>
    </li>
    <ul class="toc-sub">
      <li>1.1 — What is Prompt Engineering?</li>
      <li>1.2 — Significance & Why It Matters</li>
      <li>1.3 — Evolution & History</li>
      <li>1.4 — Industry Applications</li>
    </ul>
    <li onclick="document.getElementById('s2').scrollIntoView({behavior:'smooth'})">
      <span class="toc-num">2.0</span><span class="toc-text">Basics of Prompt Design</span>
    </li>
    <ul class="toc-sub">
      <li>2.1 — Structure of a Prompt</li>
      <li>2.2 — Components of a Prompt</li>
      <li>2.3 — Types of Prompts</li>
      <li>2.4 — Tools for Basic Prompt Generation</li>
    </ul>
    <li onclick="document.getElementById('s3').scrollIntoView({behavior:'smooth'})">
      <span class="toc-num">3.0</span><span class="toc-text">Crafting Effective Prompts</span>
    </li>
    <ul class="toc-sub">
      <li>3.1 — Clarity</li>
      <li>3.2 — Specificity</li>
      <li>3.3 — Contextual Appropriateness</li>
    </ul>
    <li onclick="document.getElementById('s4').scrollIntoView({behavior:'smooth'})">
      <span class="toc-num">4.0</span><span class="toc-text">Key Challenges in Prompt Engineering</span>
    </li>
    <ul class="toc-sub">
      <li>4.1 — Handling Ambiguity</li>
      <li>4.2 — Ensuring Consistency</li>
      <li>4.3 — Managing Prompt Length</li>
    </ul>
    <li onclick="document.getElementById('s5').scrollIntoView({behavior:'smooth'})">
      <span class="toc-num">5.0</span><span class="toc-text">Latest Advancements</span>
    </li>
    <ul class="toc-sub">
      <li>5.1 — Interactive AI</li>
      <li>5.2 — Multimodal Inputs</li>
      <li>5.3 — Implications for Prompt Engineering</li>
    </ul>
    <li onclick="document.getElementById('s6').scrollIntoView({behavior:'smooth'})">
      <span class="toc-num">6.0</span><span class="toc-text">Module Summary & Quick Revision</span>
    </li>
  </ul>
</div>

<!-- ═══════════════════════════════════════════════════ CONTENT -->
<div class="content">

  <!-- ══ SECTION 1: OVERVIEW ══ -->
  <div class="section-header" id="s1">
    <span class="section-number">Section 01 / 05</span>
    <h2>Overview of Prompt Engineering</h2>
  </div>

  <!-- 1.1 Definition -->
  <div class="subsection">
    <div class="subsection-title">1.1 — What is Prompt Engineering?</div>

    <div class="def-box">
      <p><strong>Prompt Engineering</strong> is the discipline of designing, constructing, and optimising the text inputs (called "prompts") given to AI language models in order to produce desired, accurate, and useful outputs. It is the art and science of <strong>communicating effectively with AI systems</strong> to control their behaviour and extract maximum value.</p>
    </div>

    <p>Think of it this way: an LLM (Large Language Model) like ChatGPT, Claude, or Gemini is an extraordinarily capable tool — but like any tool, how you use it determines the result. A carpenter with the world's finest chisel still needs to know how to hold it. Prompt engineering is exactly that knowledge for AI.</p>

    <div class="key-box">
      <div class="key-box-title">💡 Simple Analogy</div>
      <p>If an LLM is a genie, your prompt is the wish. Vague wishes get unexpected results. Precise, well-structured wishes get exactly what you want. Prompt Engineering teaches you to <em>wish well</em>.</p>
    </div>

    <p>Prompt engineering sits at the interface between <em>human language</em> and <em>machine intelligence</em>. It does not require writing code — it requires writing <em>intelligently</em>. This makes it accessible yet deeply powerful.</p>

    <div class="example-box">
      <div class="example-header"><span class="dot"></span>Example 1.1 — The Difference a Prompt Makes</div>
      <div class="example-body">
        <div class="vs-row">
          <div>
            <div class="vs-label vs-bad">❌ Poor Prompt</div>
            <div class="prompt-block">Tell me about AI.</div>
            <div class="response-block">
              "AI stands for Artificial Intelligence. It is a branch of computer science that aims to create intelligent machines…" (generic, 500+ words, unfocused)
            </div>
          </div>
          <div>
            <div class="vs-label vs-good">✅ Engineered Prompt</div>
            <div class="prompt-block">In 3 bullet points, explain how AI is used in healthcare diagnostics, written for a first-year university student.</div>
            <div class="response-block">
              • AI analyses medical images (X-rays, MRIs) to detect tumours with accuracy matching senior radiologists.<br>
              • Predictive models use patient history to flag high-risk patients before symptoms appear.<br>
              • AI-powered chatbots perform initial symptom triage, reducing hospital wait times.
            </div>
          </div>
        </div>
        <p style="font-size:13px;color:#6b6760;margin-top:0.5rem">Both prompts ask about AI — but the engineered prompt controls <em>scope</em>, <em>format</em>, <em>audience</em>, and <em>domain</em>.</p>
      </div>
    </div>
  </div>

  <!-- 1.2 Significance -->
  <div class="subsection">
    <div class="subsection-title">1.2 — Significance & Why It Matters</div>

    <p>Prompt engineering has become one of the most valuable skills in the modern technology landscape. Here is why it is significant across multiple dimensions:</p>

    <table class="data-table">
      <thead>
        <tr>
          <th>Dimension</th>
          <th>Why Prompt Engineering Matters</th>
          <th>Real-World Impact</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><strong>Productivity</strong></td>
          <td>Transforms hours of work into minutes by getting AI to do complex tasks correctly on the first try</td>
          <td>A lawyer drafting contracts, a developer writing code, a marketer generating campaigns</td>
        </tr>
        <tr>
          <td><strong>Quality of Output</strong></td>
          <td>The same model gives radically different quality depending on how it is prompted</td>
          <td>A well-prompted model beats a poorly-prompted model even if the latter is more powerful</td>
        </tr>
        <tr>
          <td><strong>Cost Efficiency</strong></td>
          <td>LLM API calls cost money per token — good prompts are shorter and produce fewer re-tries</td>
          <td>Companies save thousands of dollars monthly through optimised prompting</td>
        </tr>
        <tr>
          <td><strong>Democratisation</strong></td>
          <td>Non-technical users can build powerful AI applications without coding</td>
          <td>A teacher can build a personalised tutor; a small business owner can automate customer support</td>
        </tr>
        <tr>
          <td><strong>Safety & Alignment</strong></td>
          <td>Proper prompting steers AI away from harmful, biased, or inaccurate outputs</td>
          <td>Medical, legal, and financial applications require carefully engineered prompts</td>
        </tr>
      </tbody>
    </table>

    <div class="note">
      Industry data shows that <strong>prompt quality alone can improve AI output quality by 40–60%</strong> on complex tasks — without changing the underlying model. This is why prompt engineers are among the highest-paid AI roles today, with salaries ranging from ₹8–35 LPA in India.
    </div>
  </div>

  <!-- 1.3 Evolution -->
  <div class="subsection">
    <div class="subsection-title">1.3 — Evolution & History of Prompt Engineering</div>

    <p>Prompt engineering did not appear overnight. It evolved alongside the development of AI language models. Understanding this timeline gives you deep context for <em>why</em> the field exists.</p>

    <div class="timeline">
      <div class="timeline-item">
        <div class="timeline-year">Pre-2017 — Rule-Based AI Era</div>
        <h4>Explicit Programming, No Prompting</h4>
        <p>AI systems (like ELIZA, 1966) used hard-coded decision trees. There were no language models; you programmed every response explicitly. No concept of "prompting" existed.</p>
      </div>
      <div class="timeline-item">
        <div class="timeline-year">2017 — Transformer Architecture</div>
        <h4>The Foundation is Laid (Attention Is All You Need)</h4>
        <p>Google's landmark paper introduced the Transformer. This enabled models to understand context across long text sequences — the prerequisite for prompt-following behaviour.</p>
      </div>
      <div class="timeline-item">
        <div class="timeline-year">2018–2020 — GPT-1, GPT-2, GPT-3</div>
        <h4>First Glimpses of Prompt Sensitivity</h4>
        <p>OpenAI's GPT-2 (2019) and GPT-3 (2020) showed that the phrasing of input text dramatically changed outputs. Researchers began documenting prompt patterns — the birth of prompt engineering as a practice.</p>
      </div>
      <div class="timeline-item">
        <div class="timeline-year">2021 — Few-Shot Prompting Formalised</div>
        <h4>Systematic Study Begins</h4>
        <p>Research papers formally studied how providing examples in prompts (few-shot learning) improved model performance without fine-tuning. Prompt patterns started becoming reproducible techniques.</p>
      </div>
      <div class="timeline-item">
        <div class="timeline-year">2022 — Instruction Tuning & InstructGPT</div>
        <h4>Models Learn to Follow Instructions</h4>
        <p>Models were fine-tuned specifically to respond to instructions (RLHF — Reinforcement Learning from Human Feedback). Prompts became less about "pattern-matching" and more about giving clear, natural directives.</p>
      </div>
      <div class="timeline-item">
        <div class="timeline-year">2023 — ChatGPT Explosion</div>
        <h4>Prompt Engineering Goes Mainstream</h4>
        <p>ChatGPT reaches 100 million users in 2 months. Prompt engineering becomes a publicly-discussed skill. Chain-of-Thought, Role Prompting, and System Prompts become widely used techniques.</p>
      </div>
      <div class="timeline-item">
        <div class="timeline-year">2024–Present — Multimodal & Agentic Era</div>
        <h4>Prompts Now Control Vision, Audio, and Autonomous Agents</h4>
        <p>GPT-4V, Claude 3, Gemini 1.5 handle text + images + audio. Prompts now orchestrate multi-step agents that browse the web, write code, and take real-world actions. Prompt engineering becomes systems design.</p>
      </div>
    </div>
  </div>

  <!-- 1.4 Industry Applications -->
  <div class="subsection">
    <div class="subsection-title">1.4 — Industry Applications of Prompt Engineering</div>

    <p>Prompt engineering is not an academic exercise — it is directly applied across virtually every industry today. The following shows where it is making the most impact:</p>

    <div class="fig-wrap">
      <div class="fig-inner">
        <svg width="100%" viewBox="0 0 780 340" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <style>
              .ind-title { font-family: 'Source Serif 4', Georgia, serif; font-size: 13px; font-weight: 600; fill: #1a1814; }
              .ind-sub { font-family: 'Source Serif 4', Georgia, serif; font-size: 11px; fill: #6b6760; }
              .ind-center { font-family: 'Playfair Display', Georgia, serif; font-size: 15px; font-weight: 700; fill: #1a1814; }
            </style>
          </defs>
          <!-- Center hub -->
          <ellipse cx="390" cy="170" rx="70" ry="45" fill="#1a1814"/>
          <text class="ind-center" x="390" y="163" text-anchor="middle">Prompt</text>
          <text class="ind-center" x="390" y="182" text-anchor="middle">Engineering</text>

          <!-- Healthcare -->
          <rect x="20" y="20" width="160" height="70" rx="6" fill="#fde8e8" stroke="#e5a8a8" stroke-width="1"/>
          <text class="ind-title" x="100" y="50" text-anchor="middle">🏥 Healthcare</text>
          <text class="ind-sub" x="100" y="66" text-anchor="middle">Diagnosis, drug discovery,</text>
          <text class="ind-sub" x="100" y="80" text-anchor="middle">clinical documentation</text>
          <line x1="180" y1="55" x2="322" y2="145" stroke="#c0392b" stroke-width="1" stroke-dasharray="4,3"/>

          <!-- Education -->
          <rect x="20" y="130" width="160" height="70" rx="6" fill="#e8f5e9" stroke="#a8d5a8" stroke-width="1"/>
          <text class="ind-title" x="100" y="160" text-anchor="middle">📚 Education</text>
          <text class="ind-sub" x="100" y="176" text-anchor="middle">AI tutors, content gen,</text>
          <text class="ind-sub" x="100" y="190" text-anchor="middle">personalised learning</text>
          <line x1="180" y1="165" x2="320" y2="170" stroke="#2e7d32" stroke-width="1" stroke-dasharray="4,3"/>

          <!-- Finance -->
          <rect x="20" y="240" width="160" height="70" rx="6" fill="#fff3cd" stroke="#ffc107" stroke-width="1"/>
          <text class="ind-title" x="100" y="270" text-anchor="middle">💰 Finance</text>
          <text class="ind-sub" x="100" y="286" text-anchor="middle">Fraud detection, reports,</text>
          <text class="ind-sub" x="100" y="300" text-anchor="middle">customer support bots</text>
          <line x1="180" y1="275" x2="322" y2="200" stroke="#b8860b" stroke-width="1" stroke-dasharray="4,3"/>

          <!-- Legal -->
          <rect x="600" y="20" width="160" height="70" rx="6" fill="#e3f2fd" stroke="#a8c8f0" stroke-width="1"/>
          <text class="ind-title" x="680" y="50" text-anchor="middle">⚖️ Legal</text>
          <text class="ind-sub" x="680" y="66" text-anchor="middle">Contract drafting, case</text>
          <text class="ind-sub" x="680" y="80" text-anchor="middle">research, due diligence</text>
          <line x1="600" y1="55" x2="458" y2="145" stroke="#1565c0" stroke-width="1" stroke-dasharray="4,3"/>

          <!-- Marketing -->
          <rect x="600" y="130" width="160" height="70" rx="6" fill="#f3e5f5" stroke="#d0a8e0" stroke-width="1"/>
          <text class="ind-title" x="680" y="160" text-anchor="middle">📣 Marketing</text>
          <text class="ind-sub" x="680" y="176" text-anchor="middle">Ad copy, SEO, social</text>
          <text class="ind-sub" x="680" y="190" text-anchor="middle">media content at scale</text>
          <line x1="600" y1="165" x2="460" y2="170" stroke="#6a1b9a" stroke-width="1" stroke-dasharray="4,3"/>

          <!-- Software Dev -->
          <rect x="600" y="240" width="160" height="70" rx="6" fill="#e8f5e9" stroke="#a8d5a8" stroke-width="1"/>
          <text class="ind-title" x="680" y="270" text-anchor="middle">💻 Software Dev</text>
          <text class="ind-sub" x="680" y="286" text-anchor="middle">Code gen, debugging,</text>
          <text class="ind-sub" x="680" y="300" text-anchor="middle">documentation, review</text>
          <line x1="600" y1="275" x2="458" y2="200" stroke="#2e7d32" stroke-width="1" stroke-dasharray="4,3"/>
        </svg>
      </div>
      <div class="fig-caption">Figure 1.1 — Prompt Engineering radiates across all major industries. The central skill enables domain-specific AI applications everywhere.</div>
    </div>

    <div class="example-box">
      <div class="example-header"><span class="dot"></span>Real Industry Examples</div>
      <div class="example-body">
        <p><strong>Customer Support (Finance):</strong> Bank of America's "Erica" AI assistant uses carefully engineered prompts to handle 1.5 billion customer interactions, resolving 98% without human escalation.</p>
        <p style="margin-top:0.75rem"><strong>Healthcare (Diagnostics):</strong> Clinicians use prompts with GPT-4 to summarise patient notes: <em>"Summarise this clinical note in 3 bullet points, flagging any medication interactions or critical values."</em></p>
        <p style="margin-top:0.75rem"><strong>Software Development:</strong> GitHub Copilot uses system-level prompts to generate code suggestions — the entire product is a prompt engineering system running invisibly in background.</p>
        <p style="margin-top:0.75rem"><strong>Legal:</strong> Harvey AI uses prompt engineering to draft contracts and perform case research: <em>"Identify all indemnification clauses in this agreement and flag any that are unusually broad."</em></p>
      </div>
    </div>
  </div>

  <!-- ══ SECTION 2: BASICS OF PROMPT DESIGN ══ -->
  <div class="section-header" id="s2">
    <span class="section-number">Section 02 / 05</span>
    <h2>Basics of Prompt Design</h2>
  </div>

  <!-- 2.1 Structure -->
  <div class="subsection">
    <div class="subsection-title">2.1 — Structure of a Prompt</div>

    <p>A prompt is not just a sentence — it has internal architecture. Understanding this architecture is the foundation of all effective prompting.</p>

    <div class="def-box">
      <p>A <strong>prompt</strong> is any text input provided to a language model to elicit a response. The structure of a prompt refers to <strong>how that text is organised</strong> — its sections, their order, and the relationship between them. Just as an essay has introduction, body, and conclusion, a well-designed prompt has deliberate structural elements.</p>
    </div>

    <div class="fig-wrap">
      <div class="fig-inner">
        <svg width="100%" viewBox="0 0 780 480" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <style>
              .s-label { font-family: 'JetBrains Mono', monospace; font-size: 11px; letter-spacing: 0.12em; text-transform: uppercase; fill: white; font-weight: 500; }
              .s-title { font-family: 'Source Serif 4', Georgia, serif; font-size: 14px; font-weight: 600; fill: #1a1814; }
              .s-body { font-family: 'Source Serif 4', Georgia, serif; font-size: 12px; fill: #3d3a34; }
              .s-code { font-family: 'JetBrains Mono', monospace; font-size: 12px; fill: #1e2433; }
              .s-arrow { stroke: #b0a898; stroke-width: 1.5; stroke-dasharray: 4,3; fill: none; }
            </style>
            <marker id="arr2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
              <path d="M2 1L8 5L2 9" fill="none" stroke="#b0a898" stroke-width="1.5"/>
            </marker>
          </defs>

          <!-- Layer 1: System Instruction -->
          <rect x="30" y="20" width="720" height="72" rx="6" fill="#1a1814"/>
          <text class="s-label" x="50" y="44">1. System Instruction (Role / Context)</text>
          <text class="s-body" x="50" y="62" fill="rgba(250,248,243,0.75)">Defines who the AI should be and the rules of the conversation. Sets the overall tone and constraints.</text>
          <text class="s-body" x="50" y="79" fill="#c84b2f" font-style="italic">"You are an expert Python developer who writes clean, well-commented code. Never use deprecated functions."</text>

          <!-- Arrow -->
          <line x1="390" y1="92" x2="390" y2="108" class="s-arrow" marker-end="url(#arr2)"/>

          <!-- Layer 2: Context / Background -->
          <rect x="30" y="110" width="720" height="72" rx="6" fill="#2d3a2e" stroke="#3d5040" stroke-width="1"/>
          <text class="s-label" x="50" y="134" fill="#a8d5a8">2. Context / Background</text>
          <text class="s-body" x="50" y="152" fill="rgba(232,245,233,0.8)">Provides relevant information the model needs. Includes documents, previous messages, domain knowledge.</text>
          <text class="s-body" x="50" y="169" fill="#7bbf7b" font-style="italic">"The application uses FastAPI and connects to a PostgreSQL database. The current error log is: [...]"</text>

          <!-- Arrow -->
          <line x1="390" y1="182" x2="390" y2="198" class="s-arrow" marker-end="url(#arr2)"/>

          <!-- Layer 3: Examples (optional) -->
          <rect x="30" y="200" width="720" height="72" rx="6" fill="#2a2040" stroke="#3d3260" stroke-width="1"/>
          <text class="s-label" x="50" y="224" fill="#c9b8f0">3. Examples — Few-Shot (Optional)</text>
          <text class="s-body" x="50" y="242" fill="rgba(240,235,255,0.8)">Shows the model what a good input-output pair looks like. Dramatically improves accuracy for formatting tasks.</text>
          <text class="s-body" x="50" y="259" fill="#9f88d8" font-style="italic">"Input: 'is not working' → Output: 'The system is experiencing technical difficulties.'"</text>

          <!-- Arrow -->
          <line x1="390" y1="272" x2="390" y2="288" class="s-arrow" marker-end="url(#arr2)"/>

          <!-- Layer 4: Task / Instruction -->
          <rect x="30" y="290" width="720" height="72" rx="6" fill="#3a1a10" stroke="#5a2a18" stroke-width="1"/>
          <text class="s-label" x="50" y="314" fill="#f0a898">4. Task / Main Instruction (Required)</text>
          <text class="s-body" x="50" y="332" fill="rgba(255,240,235,0.85)">The actual ask. Clearly states what the model should DO. Uses action verbs: summarise, explain, generate, classify.</text>
          <text class="s-body" x="50" y="349" fill="#f0a898" font-style="italic">"Debug the following function and explain each error you find:"</text>

          <!-- Arrow -->
          <line x1="390" y1="362" x2="390" y2="378" class="s-arrow" marker-end="url(#arr2)"/>

          <!-- Layer 5: Output Format -->
          <rect x="30" y="380" width="720" height="72" rx="6" fill="#1a2e3a" stroke="#2a4050" stroke-width="1"/>
          <text class="s-label" x="50" y="404" fill="#a8d0f0">5. Output Format Specification</text>
          <text class="s-body" x="50" y="422" fill="rgba(230,240,255,0.8)">Tells the model exactly how to format its answer: JSON, bullet list, table, word limit, markdown, etc.</text>
          <text class="s-body" x="50" y="439" fill="#78b8e8" font-style="italic">"Respond in JSON with keys: error_line, description, fix. Keep each description under 20 words."</text>
        </svg>
      </div>
      <div class="fig-caption">Figure 2.1 — The 5-Layer Prompt Structure. Every element is optional except Layer 4 (the task). However, including more layers improves output quality, consistency, and safety.</div>
    </div>

    <div class="remember">
      The most common beginner mistake is writing <strong>only Layer 4</strong> (just the task) and wondering why the model gives a generic answer. Adding layers 1, 2, 3, and 5 is what separates beginner prompting from expert prompt engineering.
    </div>
  </div>

  <!-- 2.2 Components -->
  <div class="subsection">
    <div class="subsection-title">2.2 — Components of a Prompt (The RICCE Framework)</div>

    <p>While Section 2.1 describes the layers (structure), components describe the <em>building blocks</em> within each layer. The <strong>RICCE framework</strong> is a practical mental model widely used in the field:</p>

    <div class="anatomy-wrap">
      <div class="anatomy-card" style="border-top:4px solid #c84b2f">
        <div class="anatomy-card-title" style="color:#c84b2f">R — Role</div>
        <p>Who is the AI playing? Assigning a role drastically improves the quality and tone of responses.</p>
        <div class="prompt-block" style="margin-top:0.75rem;font-size:12px">"You are a senior data scientist at Google with 10 years of ML experience."</div>
      </div>
      <div class="anatomy-card" style="border-top:4px solid #1a5c8a">
        <div class="anatomy-card-title" style="color:#1a5c8a">I — Instruction</div>
        <p>The core directive. What should the model do? Begins with a verb: <em>write, analyse, summarise, create, explain, compare</em>.</p>
        <div class="prompt-block" style="margin-top:0.75rem;font-size:12px">"Explain the concept of overfitting to a first-year engineering student."</div>
      </div>
      <div class="anatomy-card" style="border-top:4px solid #2d7a4f">
        <div class="anatomy-card-title" style="color:#2d7a4f">C — Context</div>
        <p>Background information the model needs. Can include prior conversation, documents, data, domain constraints.</p>
        <div class="prompt-block" style="margin-top:0.75rem;font-size:12px">"The student has completed calculus but not linear algebra. They understand basic statistics."</div>
      </div>
      <div class="anatomy-card" style="border-top:4px solid #8b4a9c">
        <div class="anatomy-card-title" style="color:#8b4a9c">C — Constraints</div>
        <p>Boundaries that shape the output. Word limits, tone, language, format, things to avoid, safety restrictions.</p>
        <div class="prompt-block" style="margin-top:0.75rem;font-size:12px">"Use no jargon. Keep explanation under 150 words. Include one real-world analogy."</div>
      </div>
      <div class="anatomy-card" style="border-top:4px solid #b8860b" style="grid-column: span 2">
        <div class="anatomy-card-title" style="color:#b8860b">E — Examples</div>
        <p>Demonstrates the desired input-output pattern. One example = one-shot. Multiple = few-shot. Enormously powerful for formatting and style.</p>
        <div class="prompt-block" style="margin-top:0.75rem;font-size:12px">"Example: Input: 'decision tree overfits' → Output: 'Imagine memorising your class notes word-for-word but failing to apply the concepts in a new exam — that's overfitting.'"</div>
      </div>
    </div>

    <div class="example-box">
      <div class="example-header"><span class="dot"></span>Example 2.1 — Full RICCE Prompt</div>
      <div class="example-body">
        <div class="example-label">Complete prompt using all 5 components:</div>
        <div class="prompt-block"><span class="cmt">// ROLE</span>
You are an expert Python tutor helping university students.

<span class="cmt">// CONTEXT</span>
The student is in their 2nd year of a B.Tech CSE program and is learning about sorting algorithms for the first time.

<span class="cmt">// EXAMPLE</span>
Example format: "Algorithm Name: [name] | How it works: [2 sentences] | Time complexity: O(...)"

<span class="cmt">// INSTRUCTION</span>
Explain bubble sort and merge sort.

<span class="cmt">// CONSTRAINTS</span>
Use simple English, no advanced math. Each explanation should be exactly 2 sentences. End with one tip on when to use each.</div>
      </div>
    </div>
  </div>

  <!-- 2.3 Types of Prompts -->
  <div class="subsection">
    <div class="subsection-title">2.3 — Types of Prompts</div>

    <p>Different tasks call for different prompt types. Each type has specific strengths, use cases, and limitations. This is one of the most tested topics in university exams.</p>

    <table class="data-table">
      <thead>
        <tr>
          <th>Prompt Type</th>
          <th>Definition</th>
          <th>When to Use</th>
          <th>Example</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><strong>Zero-Shot</strong> <span class="badge badge-blue">Most Common</span></td>
          <td>Give the model a task with no examples — just the instruction.</td>
          <td>When the task is simple, well-defined, or the model has strong prior training on it.</td>
          <td>"Translate this sentence to French: 'How are you?'"</td>
        </tr>
        <tr>
          <td><strong>One-Shot</strong></td>
          <td>Provide exactly one example before the task.</td>
          <td>When the output format matters but providing many examples is impractical.</td>
          <td>"Input: 'dog' → Output: 'canine'. Now do: Input: 'cat' → Output:"</td>
        </tr>
        <tr>
          <td><strong>Few-Shot</strong> <span class="badge badge-green">Highly Effective</span></td>
          <td>Provide 2–8 examples before the task to show the desired pattern.</td>
          <td>Classification tasks, formatting tasks, style matching, domain-specific outputs.</td>
          <td>3 examples of (customer complaint → response category), then ask the model to classify a new complaint.</td>
        </tr>
        <tr>
          <td><strong>Chain-of-Thought</strong> <span class="badge badge-purple">Advanced</span></td>
          <td>Ask the model to reason step-by-step before giving a final answer.</td>
          <td>Complex reasoning, maths, logic, multi-step problem solving.</td>
          <td>"Solve this step by step: A train travels at 80km/h..."</td>
        </tr>
        <tr>
          <td><strong>Instruction Prompt</strong></td>
          <td>Directly tells the model what to do using explicit directives.</td>
          <td>Most everyday tasks — writing, summarisation, coding, analysis.</td>
          <td>"Write a 500-word blog post about machine learning in agriculture."</td>
        </tr>
        <tr>
          <td><strong>Role Prompt</strong></td>
          <td>Assigns a persona/role to the model before giving the task.</td>
          <td>Domain expertise, tone matching, specialised knowledge, creative tasks.</td>
          <td>"Act as a financial advisor. My client has ₹5 lakhs to invest..."</td>
        </tr>
        <tr>
          <td><strong>Conversational Prompt</strong></td>
          <td>Multi-turn dialogue where each message builds on previous context.</td>
          <td>When the task requires refinement, follow-up, or iterative exploration.</td>
          <td>Chat history + "Now make it more formal" or "Can you expand on point 2?"</td>
        </tr>
        <tr>
          <td><strong>Template Prompt</strong></td>
          <td>A reusable prompt with placeholders that are filled in for each use.</td>
          <td>Repeated workflows, automated pipelines, consistent formatting at scale.</td>
          <td>"Summarise the following {document_type} in {word_count} words: {document}"</td>
        </tr>
      </tbody>
    </table>

    <div class="example-box">
      <div class="example-header"><span class="dot"></span>Example 2.2 — Zero-Shot vs Few-Shot Comparison</div>
      <div class="example-body">
        <div class="vs-row">
          <div>
            <div class="vs-label" style="color:#1a5c8a">ZERO-SHOT PROMPT</div>
            <div class="prompt-block" style="font-size:12px">Classify the sentiment of this review as Positive, Negative, or Neutral:
"The food was okay but the service was terrible."</div>
            <div class="response-block" style="font-size:13px">
              <strong>Output:</strong> Negative<br>
              <em style="color:#6b6760">(Model uses general knowledge — works, but can be inconsistent)</em>
            </div>
          </div>
          <div>
            <div class="vs-label" style="color:#2d7a4f">FEW-SHOT PROMPT</div>
            <div class="prompt-block" style="font-size:12px">Classify sentiment as Positive, Negative, or Mixed:

"Amazing food and great service!" → Positive
"Horrible experience, never going back." → Negative
"Good food but slow service." → Mixed

Now classify:
"The food was okay but the service was terrible."</div>
            <div class="response-block" style="font-size:13px">
              <strong>Output:</strong> Mixed<br>
              <em style="color:#6b6760">(Model follows the demonstrated pattern exactly — more accurate!)</em>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- 2.4 Tools -->
  <div class="subsection">
    <div class="subsection-title">2.4 — Tools for Basic Prompt Generation</div>

    <p>Several industry-standard platforms allow you to write, test, and refine prompts without building your own infrastructure:</p>

    <div class="tools-grid">
      <div class="tool-card">
        <h4>OpenAI Playground</h4>
        <p>The most widely used tool. Allows you to control temperature, max tokens, system/user/assistant roles. Built-in for GPT-4 and GPT-3.5. Essential for understanding model parameters.</p>
      </div>
      <div class="tool-card">
        <h4>Anthropic Claude.ai</h4>
        <p>Advanced system prompt control, long context window (200K tokens). Excellent for document analysis and complex multi-step reasoning tasks.</p>
      </div>
      <div class="tool-card">
        <h4>Google AI Studio</h4>
        <p>Access to Gemini models. Free tier. Excellent multimodal support — test text, image, and video prompts in one platform.</p>
      </div>
      <div class="tool-card">
        <h4>LangChain + Python</h4>
        <p>Framework for building prompt-driven applications. Enables prompt templates, chaining, memory, and connecting to external tools and databases.</p>
      </div>
      <div class="tool-card">
        <h4>PromptLayer</h4>
        <p>Professional tool for tracking, logging, and A/B testing prompts in production. Used by teams to monitor which prompts perform best over time.</p>
      </div>
      <div class="tool-card">
        <h4>Hugging Face Spaces</h4>
        <p>Run open-source models (Llama, Mistral) with your own prompts. Great for understanding how model architecture affects prompt sensitivity.</p>
      </div>
    </div>

    <div class="note">
      For university coursework, <strong>OpenAI Playground</strong> is your primary tool. It has the most educational interface — you can see exactly how temperature, system prompts, and conversation history affect outputs. You can access it free at: <span class="mono">platform.openai.com/playground</span>
    </div>
  </div>

  <!-- ══ SECTION 3: CRAFTING EFFECTIVE PROMPTS ══ -->
  <div class="section-header" id="s3">
    <span class="section-number">Section 03 / 05</span>
    <h2>Crafting Effective Prompts</h2>
  </div>

  <p>Three master principles govern all effective prompt crafting. Every advanced technique ultimately comes back to these three: <strong>Clarity</strong>, <strong>Specificity</strong>, and <strong>Contextual Appropriateness</strong>.</p>

  <!-- 3.1 Clarity -->
  <div class="subsection">
    <div class="subsection-title">3.1 — Clarity</div>

    <div class="def-box">
      <p><strong>Clarity</strong> in prompt engineering means that the model can parse your instruction without ambiguity — there is exactly one reasonable interpretation of what you are asking. A clear prompt removes all guesswork from the model's side.</p>
    </div>

    <p>Lack of clarity is the #1 cause of poor AI outputs. When a prompt can be interpreted multiple ways, the model chooses <em>some</em> interpretation — often not the one you intended.</p>

    <div class="key-box">
      <div class="key-box-title">How to Achieve Clarity</div>
      <p>
        <strong>1. Use action verbs</strong> — Start with a clear verb: <em>Summarise, List, Compare, Generate, Classify, Explain, Translate, Convert, Identify, Rewrite.</em><br><br>
        <strong>2. Specify the subject completely</strong> — Not "explain recursion" but "explain recursion to a beginner who knows loops but not functions."<br><br>
        <strong>3. Avoid pronouns without clear referents</strong> — Not "explain it" but "explain the merge sort algorithm."<br><br>
        <strong>4. Use delimiters to separate parts</strong> — Triple quotes, XML tags, or labels make it clear what is instruction vs data.
      </p>
    </div>

    <div class="example-box">
      <div class="example-header"><span class="dot"></span>Example 3.1 — Clarity in Action</div>
      <div class="example-body">
        <div class="vs-row">
          <div>
            <div class="vs-label" style="color:#dc3545">❌ Unclear</div>
            <div class="prompt-block" style="font-size:12.5px">Make this better.

"The algorithm is not very fast and could be improved."</div>
            <p style="font-size:13px;color:#6b6760;margin-top:0.5rem"><em>Better how? More concise? More technical? Better code? Better English? The model guesses.</em></p>
          </div>
          <div>
            <div class="vs-label" style="color:#28a745">✅ Clear</div>
            <div class="prompt-block" style="font-size:12.5px">Rewrite the following sentence to be more concise and technical, suitable for a computer science research paper:

"""The algorithm is not very fast and could be improved."""</div>
            <p style="font-size:13px;color:#6b6760;margin-top:0.5rem"><em>Action: Rewrite. Goal: More concise and technical. Context: CS research paper. Delimiters: triple quotes.</em></p>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- 3.2 Specificity -->
  <div class="subsection">
    <div class="subsection-title">3.2 — Specificity</div>

    <div class="def-box">
      <p><strong>Specificity</strong> means providing precise details about what you want rather than leaving things open-ended. It controls the <em>depth, scope, format, length, audience, tone, and domain</em> of the output. Specificity is the difference between a generic answer and the exact answer you need.</p>
    </div>

    <p>Think of specificity as giving the model more "constraints to satisfy." The more constraints, the narrower the solution space, and the closer the output is to what you actually need.</p>

    <div class="key-box">
      <div class="key-box-title">Dimensions of Specificity — The FAST Checklist</div>
      <p>
        <strong>F — Format:</strong> What structure should the output take? (bullet list, JSON, table, markdown, paragraph, numbered list, code block)<br><br>
        <strong>A — Audience:</strong> Who is the output for? (5-year-old, PhD student, business executive, non-native English speaker)<br><br>
        <strong>S — Scope:</strong> How much detail and breadth? (overview vs deep dive, 3 points vs comprehensive analysis, one algorithm vs comparison of five)<br><br>
        <strong>T — Tone:</strong> What voice and register? (formal, casual, persuasive, neutral, enthusiastic, academic, empathetic)
      </p>
    </div>

    <div class="example-box">
      <div class="example-header"><span class="dot"></span>Example 3.2 — Adding Specificity Step by Step</div>
      <div class="example-body">
        <div class="example-label">Base prompt (no specificity):</div>
        <div class="prompt-block">Write about neural networks.</div>

        <div class="example-label" style="margin-top:1rem">After adding FORMAT:</div>
        <div class="prompt-block">Write a 5-bullet-point overview of neural networks.</div>

        <div class="example-label" style="margin-top:1rem">After adding AUDIENCE:</div>
        <div class="prompt-block">Write a 5-bullet-point overview of neural networks for a B.Tech first-year student with no prior AI knowledge.</div>

        <div class="example-label" style="margin-top:1rem">After adding SCOPE + TONE:</div>
        <div class="prompt-block">Write a 5-bullet-point overview of neural networks for a B.Tech first-year student with no prior AI knowledge. Focus on intuitive understanding, not mathematics. Use simple analogies. Keep each bullet under 25 words.</div>

        <div class="response-block" style="margin-top:0.75rem">
          <strong>✅ Result:</strong> Exactly the right depth, format, length, vocabulary, and conceptual level — no wasted tokens, no irrelevant information.
        </div>
      </div>
    </div>
  </div>

  <!-- 3.3 Contextual Appropriateness -->
  <div class="subsection">
    <div class="subsection-title">3.3 — Contextual Appropriateness</div>

    <div class="def-box">
      <p><strong>Contextual Appropriateness</strong> means that the prompt is designed with full awareness of <em>the model's capabilities</em>, <em>the deployment context</em>, <em>the end user</em>, and <em>any ethical, cultural, or domain-specific constraints</em>. Even a clear, specific prompt can fail if it is contextually wrong.</p>
    </div>

    <p>Contextual appropriateness has three sub-dimensions:</p>

    <p><strong>Model Context:</strong> Different LLMs have different strengths. GPT-4 excels at reasoning; Claude excels at long documents; Gemini at multimodal tasks. A prompt optimised for one model may not work equally well on another.</p>

    <p><strong>Deployment Context:</strong> A prompt for an internal business tool differs from one for a public chatbot. A medical application requires factual, cautious language. A creative writing tool can be more playful and open-ended.</p>

    <p><strong>Cultural & Linguistic Context:</strong> Prompts must account for the background of the end user. Dates, currencies, units, idioms, and references need to be appropriate. <em>"Explain cricket for someone who has never heard of it"</em> will produce different (better) results than <em>"Explain cricket."</em></p>

    <div class="example-box">
      <div class="example-header"><span class="dot"></span>Example 3.3 — Context Changes Everything</div>
      <div class="example-body">
        <table class="data-table">
          <thead><tr><th>Same Task</th><th>Different Context</th><th>Appropriate Prompt</th></tr></thead>
          <tbody>
            <tr>
              <td rowspan="3">Explain blood pressure</td>
              <td>Patient education (public)</td>
              <td>"Explain high blood pressure in simple terms a 60-year-old patient with no medical background can understand. Avoid jargon."</td>
            </tr>
            <tr>
              <td>Medical student</td>
              <td>"Explain the pathophysiology of hypertension including the RAAS system and its role in arterial compliance."</td>
            </tr>
            <tr>
              <td>Pharmaceutical sales rep</td>
              <td>"Explain high blood pressure in terms that highlight the market opportunity for antihypertensive drugs. Business-appropriate tone."</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <div class="tip">
      Always ask yourself before finalising a prompt: <em>"Is this prompt appropriate for the model I'm using, the audience reading the output, and the platform where this will be deployed?"</em> — If any answer is uncertain, revise.
    </div>
  </div>

  <!-- ══ SECTION 4: KEY CHALLENGES ══ -->
  <div class="section-header" id="s4">
    <span class="section-number">Section 04 / 05</span>
    <h2>Key Challenges in Prompt Engineering</h2>
  </div>

  <p>Even with knowledge of structure, components, and principles, prompt engineers face real and persistent challenges. Understanding these challenges — and their solutions — is what separates a proficient prompt engineer from a beginner.</p>

  <!-- 4.1 Ambiguity -->
  <div class="subsection">
    <div class="subsection-title">4.1 — Handling Ambiguity</div>

    <div class="def-box">
      <p><strong>Ambiguity</strong> in prompting occurs when a prompt can be interpreted in multiple valid ways, leading the model to choose one interpretation unpredictably. Ambiguity exists at three levels: <strong>lexical</strong> (word meanings), <strong>syntactic</strong> (sentence structure), and <strong>pragmatic</strong> (implied intent).</p>
    </div>

    <div class="challenge-grid">
      <div class="challenge-card">
        <h4>Lexical Ambiguity</h4>
        <p>"Write about Python." — Does this mean the programming language or the snake? The model will guess based on context, but you should never rely on guessing.</p>
        <p style="margin-top:0.5rem;font-size:12px;color:#2d7a4f"><strong>Fix:</strong> "Write about Python the programming language, specifically list comprehensions."</p>
      </div>
      <div class="challenge-card">
        <h4>Syntactic Ambiguity</h4>
        <p>"Explain ML models that are fast and accurate." — Explain only fast+accurate ones? Or explain all models and note which are fast and accurate?</p>
        <p style="margin-top:0.5rem;font-size:12px;color:#2d7a4f"><strong>Fix:</strong> "For each ML model I list, rate it on speed (1–5) and accuracy (1–5), then explain the trade-off."</p>
      </div>
      <div class="challenge-card">
        <h4>Pragmatic Ambiguity</h4>
        <p>"Can you help me with my code?" — What kind of help? Debug? Explain? Optimise? Write new code? The intent is unclear from the words alone.</p>
        <p style="margin-top:0.5rem;font-size:12px;color:#2d7a4f"><strong>Fix:</strong> "Review this code for bugs, explain each bug, and suggest the corrected version."</p>
      </div>
      <div class="challenge-card">
        <h4>Reference Ambiguity</h4>
        <p>"Summarise it." — Summarise what? If the context window contains multiple documents, "it" is undefined. Models may summarise the wrong thing.</p>
        <p style="margin-top:0.5rem;font-size:12px;color:#2d7a4f"><strong>Fix:</strong> Always name the specific document/section explicitly: "Summarise Document A in the context above."</p>
      </div>
    </div>

    <div class="key-box">
      <div class="key-box-title">The 3-Step Ambiguity Resolution Method</div>
      <p>
        <strong>Step 1 — Identify:</strong> Re-read your prompt and ask "how many ways could this be interpreted?"<br><br>
        <strong>Step 2 — Specify:</strong> Add qualifiers, domain nouns, scope boundaries, or format requirements to close off alternative interpretations.<br><br>
        <strong>Step 3 — Test:</strong> Run the prompt 3 times. If you get meaningfully different outputs each time, ambiguity remains. Refine until outputs are consistent.
      </p>
    </div>
  </div>

  <!-- 4.2 Consistency -->
  <div class="subsection">
    <div class="subsection-title">4.2 — Ensuring Consistency</div>

    <div class="def-box">
      <p><strong>Consistency</strong> challenges arise because LLMs are probabilistic — they generate different outputs each time even for identical inputs (controlled by the <em>temperature</em> parameter). In production systems, inconsistent outputs are unacceptable. Prompt engineers must design prompts that produce reliably consistent results.</p>
    </div>

    <p>Consistency has two dimensions: <strong>output-level consistency</strong> (the same prompt gives the same answer) and <strong>format-level consistency</strong> (the output always follows the same structure). Both are critical for automated pipelines.</p>

    <table class="data-table">
      <thead>
        <tr><th>Technique</th><th>How It Works</th><th>When to Use</th></tr>
      </thead>
      <tbody>
        <tr>
          <td><strong>Set Temperature = 0</strong></td>
          <td>Temperature controls randomness. At 0, the model always picks the most probable next token — maximally deterministic output.</td>
          <td>Data extraction, classification, factual question answering, structured output generation.</td>
        </tr>
        <tr>
          <td><strong>Output Format Instructions</strong></td>
          <td>Explicitly defining the output structure (JSON schema, table with specific columns, bullet format) constrains the model to a predictable shape.</td>
          <td>Any automated pipeline where downstream code parses the model's output.</td>
        </tr>
        <tr>
          <td><strong>Chain-of-Thought + Format</strong></td>
          <td>Ask the model to reason step-by-step AND then format the final answer. The reasoning reduces errors; the format ensures consistent structure.</td>
          <td>Complex reasoning tasks where you need both correct results and structured output.</td>
        </tr>
        <tr>
          <td><strong>Validation Prompts</strong></td>
          <td>Run a second prompt that checks the output of the first. "Does the previous answer follow the required JSON schema? If not, fix it."</td>
          <td>High-stakes applications, medical/legal contexts, or when format compliance is critical.</td>
        </tr>
        <tr>
          <td><strong>Few-Shot Examples</strong></td>
          <td>Providing 3–5 examples of the exact output format you want strongly anchors the model's style and structure.</td>
          <td>Format-sensitive tasks where the output structure is complex or non-standard.</td>
        </tr>
      </tbody>
    </table>

    <div class="example-box">
      <div class="example-header"><span class="dot"></span>Example 4.1 — Consistency via Structured Output</div>
      <div class="example-body">
        <div class="example-label">Inconsistent (unstructured) prompt:</div>
        <div class="prompt-block">Tell me about this product review: "Absolutely love this phone! Battery lasts all day."</div>
        <p style="font-size:13px;margin:0.5rem 0 1rem;color:#6b6760">Output varies: sometimes a paragraph, sometimes bullet points, sometimes just a sentiment word.</p>

        <div class="example-label">Consistent (structured) prompt:</div>
        <div class="prompt-block">Analyse this product review and respond ONLY in this exact JSON format, nothing else:
{
  "sentiment": "Positive|Negative|Neutral|Mixed",
  "key_feature_mentioned": "string",
  "confidence_score": 0.0 to 1.0
}

Review: "Absolutely love this phone! Battery lasts all day."</div>
        <div class="response-block">
          {"sentiment": "Positive", "key_feature_mentioned": "battery life", "confidence_score": 0.97}
        </div>
      </div>
    </div>
  </div>

  <!-- 4.3 Prompt Length -->
  <div class="subsection">
    <div class="subsection-title">4.3 — Managing Prompt Length</div>

    <div class="def-box">
      <p><strong>Prompt length management</strong> is the discipline of including exactly as much information in a prompt as needed — no more, no less. This balances <em>completeness</em> (enough context for quality output) against <em>cost and performance</em> (tokens cost money, and overly long prompts can confuse models). The challenge is finding the optimal prompt length for each task.</p>
    </div>

    <p>Every word in a prompt consumes <strong>tokens</strong>. Tokens are the chunks of text models process (roughly 1 token ≈ 0.75 words in English). Token limits and token costs make length management both a quality and an economic challenge.</p>

    <div class="key-box">
      <div class="key-box-title">The "Goldilocks" Principle of Prompt Length</div>
      <p>
        <strong>Too short:</strong> Missing context leads to generic, irrelevant, or wrong outputs. The model fills gaps with assumptions that may not match your intent.<br><br>
        <strong>Too long:</strong> "Lost in the middle" — research shows models tend to give less attention to information in the middle of very long prompts. Also wastes tokens and increases cost.<br><br>
        <strong>Just right:</strong> Contains all information the model <em>needs</em> and nothing it doesn't. Every sentence in the prompt earns its place.
      </p>
    </div>

    <table class="data-table">
      <thead>
        <tr><th>Situation</th><th>Appropriate Prompt Length</th><th>Rationale</th></tr>
      </thead>
      <tbody>
        <tr>
          <td>Simple Q&amp;A, translation, sentiment classification</td>
          <td>Short — 1 to 3 sentences</td>
          <td>Task is self-contained; more context adds no value</td>
        </tr>
        <tr>
          <td>Content generation (blog, essay, story)</td>
          <td>Medium — 3 to 8 sentences</td>
          <td>Needs role, tone, length, audience, format instructions</td>
        </tr>
        <tr>
          <td>Code generation or debugging</td>
          <td>Medium-long — include the full relevant code</td>
          <td>Model needs to see the actual code to reason about it</td>
        </tr>
        <tr>
          <td>Document summarisation</td>
          <td>Instruction short; input document as-is</td>
          <td>The instruction is brief; the content drives length</td>
        </tr>
        <tr>
          <td>Complex multi-step task with constraints</td>
          <td>Long — include all constraints, examples, formats</td>
          <td>Each constraint reduces output variance and improves accuracy</td>
        </tr>
      </tbody>
    </table>

    <div class="tip">
      <strong>Prompt Compression Technique:</strong> If your prompt is very long, ask yourself: "If I remove this sentence, does the output quality change?" If not, remove it. Keep cutting until removing anything would hurt quality. This is the minimal sufficient prompt — ideal for production systems.
    </div>

    <div class="example-box">
      <div class="example-header"><span class="dot"></span>Example 4.2 — Prompt Length Optimisation</div>
      <div class="example-body">
        <div class="example-label">Bloated prompt (inefficient):</div>
        <div class="prompt-block" style="font-size:12px">Hello! I hope you're doing well. I'm a student studying machine learning and I've been reading about neural networks. I wanted to ask you about something. I find deep learning interesting and I've been wondering about it for some time now. Could you perhaps, when you have time, explain what backpropagation is? I'd really appreciate it. It would be great if you could explain it clearly. Thank you so much in advance for your help!</div>

        <div class="example-label" style="margin-top:1rem">Optimised prompt (efficient, same quality output):</div>
        <div class="prompt-block" style="font-size:12px">Explain backpropagation in neural networks. Audience: ML student familiar with forward pass but not calculus. Format: 3-step numbered explanation + one analogy. Max 150 words.</div>
        <p style="font-size:13px;color:#6b6760;margin-top:0.5rem">The optimised version uses ~30% of the tokens and produces a better-structured answer.</p>
      </div>
    </div>
  </div>

  <!-- ══ SECTION 5: LATEST ADVANCEMENTS ══ -->
  <div class="section-header" id="s5">
    <span class="section-number">Section 05 / 05</span>
    <h2>Latest Advancements</h2>
  </div>

  <!-- 5.1 Interactive AI -->
  <div class="subsection">
    <div class="subsection-title">5.1 — Interactive AI</div>

    <div class="def-box">
      <p><strong>Interactive AI</strong> refers to AI systems that engage in multi-turn, adaptive conversations where each exchange builds on previous context. Unlike single-shot question answering, interactive AI maintains conversational memory, adapts its responses based on user feedback, and supports iterative refinement — making prompt engineering dynamic and collaborative rather than static.</p>
    </div>

    <p>Interactive AI changes prompt engineering fundamentally. Rather than crafting one perfect prompt, you design a <em>conversational strategy</em> — knowing when to add context, when to redirect, how to correct the model, and how to build toward complex outputs over multiple turns.</p>

    <div class="key-box">
      <div class="key-box-title">Key Interactive AI Concepts for Prompt Engineers</div>
      <p>
        <strong>System Prompts:</strong> The persistent instruction layer that frames the entire conversation. In ChatGPT/Claude, this is set once and influences every response. Well-designed system prompts eliminate the need to repeat instructions.<br><br>
        <strong>Conversation History:</strong> LLMs use the entire conversation as context. This is why conversations degrade over time — early context gets "pushed out" as the window fills. Prompt engineers must manage this deliberately.<br><br>
        <strong>Iterative Refinement:</strong> Using follow-up prompts to progressively improve an output: "Make it more formal." / "Shorten by 50%." / "Add a section on risks." This is more efficient than trying to specify everything upfront.<br><br>
        <strong>Memory Systems:</strong> Advanced systems (using tools like LangChain Memory or vector databases) can recall conversations from previous sessions — enabling truly personalised AI experiences.
      </p>
    </div>

    <div class="example-box">
      <div class="example-header"><span class="dot"></span>Example 5.1 — Interactive Refinement Strategy</div>
      <div class="example-body">
        <div class="prompt-block" style="font-size:12.5px"><span class="cmt">// Turn 1 — Establish scope</span>
Write a brief introduction for a research paper on AI in agriculture.

<span class="cmt">// Turn 2 — Refine tone</span>
Make it more academic. Cite the problem of food security as the motivation.

<span class="cmt">// Turn 3 — Adjust format</span>
Condense to exactly 3 sentences. Add a compelling opening statistic.

<span class="cmt">// Turn 4 — Final polish</span>
Replace the phrase "very important" with more precise academic vocabulary.</div>
        <div class="response-block" style="font-size:13px">
          <strong>Result after 4 turns:</strong> A polished, academic, precisely-worded 3-sentence introduction with a real statistic and no vague language — achieved through strategic incremental prompting, not one perfect prompt.
        </div>
      </div>
    </div>
  </div>

  <!-- 5.2 Multimodal -->
  <div class="subsection">
    <div class="subsection-title">5.2 — Multimodal Inputs</div>

    <div class="def-box">
      <p><strong>Multimodal AI</strong> refers to AI systems that can process and generate multiple types of data — text, images, audio, video, and structured data — within a single model and conversation. <strong>Multimodal prompt engineering</strong> involves crafting prompts that effectively combine these different modalities to produce richer, more contextually grounded outputs.</p>
    </div>

    <div class="multimodal-grid">
      <div class="mm-card">
        <span class="mm-icon">🖼️</span>
        <h4>Text + Image</h4>
        <p>GPT-4V, Claude 3, Gemini Vision. Upload images and describe, analyse, or reason about them alongside text instructions.</p>
        <p style="font-size:12px;color:#c84b2f;margin-top:0.5rem"><em>"Describe what is wrong with this Python code screenshot and provide the fixed version."</em></p>
      </div>
      <div class="mm-card">
        <span class="mm-icon">🎵</span>
        <h4>Text + Audio</h4>
        <p>GPT-4o, Gemini 1.5. Transcribe, translate, and analyse spoken audio. Enables voice-to-structured-data pipelines.</p>
        <p style="font-size:12px;color:#c84b2f;margin-top:0.5rem"><em>"Transcribe this meeting recording and list all action items with assignees."</em></p>
      </div>
      <div class="mm-card">
        <span class="mm-icon">🎬</span>
        <h4>Text + Video</h4>
        <p>Gemini 1.5 Pro processes entire videos (up to 1 hour). Can answer questions about events, identify objects, and summarise narratives.</p>
        <p style="font-size:12px;color:#c84b2f;margin-top:0.5rem"><em>"Watch this lecture video and create a structured study guide with timestamps."</em></p>
      </div>
      <div class="mm-card">
        <span class="mm-icon">📊</span>
        <h4>Text + Data</h4>
        <p>Upload CSVs, PDFs, Excel files. Models can reason about structured data, find trends, and generate reports.</p>
        <p style="font-size:12px;color:#c84b2f;margin-top:0.5rem"><em>"Analyse this sales CSV and identify the top 3 performing regions with supporting data."</em></p>
      </div>
      <div class="mm-card">
        <span class="mm-icon">🎨</span>
        <h4>Text → Image Generation</h4>
        <p>DALL-E 3, Midjourney, Stable Diffusion. Text prompts generate images. Prompt engineering here controls style, composition, lighting, realism.</p>
        <p style="font-size:12px;color:#c84b2f;margin-top:0.5rem"><em>"A futuristic city powered by solar energy, photorealistic, golden hour lighting, wide angle."</em></p>
      </div>
      <div class="mm-card">
        <span class="mm-icon">🔄</span>
        <h4>Cross-Modal Reasoning</h4>
        <p>The most powerful use case — combining modalities in one prompt. E.g., image + text + data together to produce a comprehensive analysis.</p>
        <p style="font-size:12px;color:#c84b2f;margin-top:0.5rem"><em>"Given this chart image and the raw data CSV, explain the anomaly visible in March."</em></p>
      </div>
    </div>

    <div class="key-box">
      <div class="key-box-title">Multimodal Prompt Engineering — Key Principles</div>
      <p>
        <strong>Ground Your Instructions in the Modality:</strong> When providing an image, explicitly reference what you want the model to look at. <em>"In the diagram on the left side of the image, identify..."</em><br><br>
        <strong>Specify Cross-Modal Tasks Clearly:</strong> <em>"Using the audio transcript AND the slide image, create a summary that connects the speaker's words to the visual content."</em><br><br>
        <strong>Handle Modality Limitations:</strong> Models cannot see very small text in images, may struggle with handwriting, and have variable performance on non-English text in images. Account for this in your prompts with fallback instructions.
      </p>
    </div>
  </div>

  <!-- 5.3 Implications -->
  <div class="subsection">
    <div class="subsection-title">5.3 — Implications for Prompt Engineering</div>

    <p>Interactive AI and multimodal inputs are not just new features — they fundamentally change what prompt engineering means and requires. The following table summarises the key implications for practitioners:</p>

    <table class="data-table">
      <thead>
        <tr><th>Advancement</th><th>Implication for Prompt Engineers</th><th>New Skill Required</th></tr>
      </thead>
      <tbody>
        <tr>
          <td><strong>Interactive / Conversational AI</strong></td>
          <td>Prompts are no longer one-off. Must design entire conversation flows, manage context windows, and create system prompts that persist.</td>
          <td>Conversation architecture, context management, system prompt design</td>
        </tr>
        <tr>
          <td><strong>Multimodal Inputs</strong></td>
          <td>Prompts must coordinate multiple data types. Instructions need to specify which modality to attend to and how to combine information across modalities.</td>
          <td>Cross-modal referencing, modality-specific constraints, grounding language</td>
        </tr>
        <tr>
          <td><strong>Longer Context Windows</strong></td>
          <td>Models can now process entire books or codebases. Prompts must direct attention to the right sections. "Needle in a haystack" placement matters.</td>
          <td>Position-aware prompting, explicit section referencing, attention direction</td>
        </tr>
        <tr>
          <td><strong>AI Agents / Tool Use</strong></td>
          <td>Models can call tools, browse the web, and execute code. Prompts now orchestrate multi-step autonomous workflows — become like programming logic.</td>
          <td>Agent orchestration, tool specification, error handling in prompts</td>
        </tr>
        <tr>
          <td><strong>Real-Time AI</strong></td>
          <td>Voice and streaming interfaces require prompts that work in real-time. Latency, interruption handling, and spoken-language naturalness become important.</td>
          <td>Streaming-aware prompting, voice interface design, interruptibility</td>
        </tr>
      </tbody>
    </table>

    <div class="remember">
      The core principle remains constant across all advancements: <strong>clarity, specificity, and contextual appropriateness</strong>. What changes is the vocabulary and surface area these principles apply to — adding vision, audio, memory, and agency to the equation does not replace good prompting foundations, it builds on them.
    </div>
  </div>

  <!-- ══ SECTION 6: MODULE SUMMARY ══ -->
  <div class="section-header" id="s6">
    <span class="section-number">Section 06 / 06</span>
    <h2>Module Summary &amp; Quick Revision</h2>
  </div>

  <div class="summary-box">
    <h3>1.0 — Overview of Prompt Engineering</h3>
    <ul>
      <li>Prompt Engineering = the discipline of designing inputs to AI models to get desired outputs</li>
      <li>It matters because prompt quality alone can improve output quality by 40–60%</li>
      <li>Evolution: Rule-based AI (pre-2017) → Transformers (2017) → GPT era (2020) → Interactive AI (2023+) → Multimodal &amp; Agents (2024+)</li>
      <li>Applied across healthcare, education, finance, legal, marketing, software development — all major industries</li>
    </ul>
  </div>

  <div class="summary-box" style="margin-top:1rem">
    <h3>2.0 — Basics of Prompt Design</h3>
    <ul>
      <li>5-Layer prompt structure: System Instruction → Context → Examples → Task → Output Format</li>
      <li>RICCE framework: Role + Instruction + Context + Constraints + Examples</li>
      <li>8 prompt types: Zero-shot, One-shot, Few-shot, Chain-of-Thought, Instruction, Role, Conversational, Template</li>
      <li>Key tools: OpenAI Playground, Claude.ai, Google AI Studio, LangChain, PromptLayer</li>
    </ul>
  </div>

  <div class="summary-box" style="margin-top:1rem">
    <h3>3.0 — Crafting Effective Prompts</h3>
    <ul>
      <li><strong>Clarity</strong>: One interpretation only. Use action verbs, name things explicitly, use delimiters</li>
      <li><strong>Specificity</strong>: FAST — Format + Audience + Scope + Tone. Each dimension narrows the solution space</li>
      <li><strong>Contextual Appropriateness</strong>: Match the model, deployment, and user. Same task = different prompt for different contexts</li>
    </ul>
  </div>

  <div class="summary-box" style="margin-top:1rem">
    <h3>4.0 — Key Challenges</h3>
    <ul>
      <li><strong>Ambiguity</strong>: Lexical, syntactic, pragmatic, reference. Fix by specifying domain, adding qualifiers, naming things explicitly</li>
      <li><strong>Consistency</strong>: Use Temperature=0, structured output formats, few-shot examples, validation prompts</li>
      <li><strong>Length management</strong>: Goldilocks principle — too short loses context, too long loses attention. Minimal sufficient prompt is the goal</li>
    </ul>
  </div>

  <div class="summary-box" style="margin-top:1rem">
    <h3>5.0 — Latest Advancements</h3>
    <ul>
      <li><strong>Interactive AI</strong>: System prompts, conversation history, iterative refinement, memory systems</li>
      <li><strong>Multimodal</strong>: Text+Image (GPT-4V), Text+Audio (GPT-4o), Text+Video (Gemini), Text+Data, Image Generation (DALL-E)</li>
      <li>Core implications: prompts now orchestrate agents, manage multi-step workflows, coordinate multiple modalities</li>
      <li>Foundational skills (clarity, specificity, context) remain essential regardless of advancement level</li>
    </ul>
  </div>

  <!-- QUICK REVISION TABLE -->
  <div class="section-header" style="margin-top:3rem">
    <span class="section-number">Quick Reference</span>
    <h2>Exam Cheat Sheet</h2>
  </div>

  <table class="data-table">
    <thead>
      <tr><th>Term</th><th>One-Line Definition</th><th>Key Example / Association</th></tr>
    </thead>
    <tbody>
      <tr><td>Prompt Engineering</td><td>Designing inputs to AI models to control outputs</td><td>The art of "wishing well" to an LLM genie</td></tr>
      <tr><td>Zero-Shot Prompt</td><td>Task instruction with no examples</td><td>"Translate to French: Hello" — no examples given</td></tr>
      <tr><td>Few-Shot Prompt</td><td>2–8 examples before the task to anchor the model</td><td>Most effective for classification and formatting tasks</td></tr>
      <tr><td>Chain-of-Thought</td><td>Asking the model to reason step-by-step</td><td>"Solve this step by step..." — for complex reasoning</td></tr>
      <tr><td>Temperature</td><td>Parameter controlling randomness (0=deterministic, 1=creative)</td><td>Set to 0 for consistent, predictable outputs</td></tr>
      <tr><td>Token</td><td>The unit of text processed by an LLM (~0.75 words)</td><td>Determines cost and context window limits</td></tr>
      <tr><td>System Prompt</td><td>Persistent instructions that frame the entire conversation</td><td>"You are an expert medical assistant. Always cite sources."</td></tr>
      <tr><td>Context Window</td><td>The maximum text an LLM can process at once</td><td>GPT-4: 128K tokens; Claude: 200K tokens</td></tr>
      <tr><td>RICCE Framework</td><td>Role + Instruction + Context + Constraints + Examples</td><td>The 5 components of a complete prompt</td></tr>
      <tr><td>FAST Checklist</td><td>Format + Audience + Scope + Tone</td><td>The 4 dimensions of specificity in a prompt</td></tr>
      <tr><td>Multimodal AI</td><td>AI that processes text, images, audio, video together</td><td>GPT-4V, Claude 3, Gemini 1.5</td></tr>
      <tr><td>Prompt Template</td><td>Reusable prompt with {placeholders} for automation</td><td>"Summarise this {document_type} in {n} words: {content}"</td></tr>
      <tr><td>Hallucination</td><td>When an LLM generates plausible but factually wrong information</td><td>Fix: ask model to cite sources or say "I don't know"</td></tr>
      <tr><td>Prompt Injection</td><td>Malicious input that overrides system prompt instructions</td><td>Security challenge in deployed AI applications</td></tr>
    </tbody>
  </table>

  <!-- PRACTICE QUESTIONS -->
  <div class="section-header" style="margin-top:3rem">
    <span class="section-number">University Exam Prep</span>
    <h2>Practice Questions</h2>
  </div>

  <div class="key-box">
    <div class="key-box-title">Short Answer Questions (2–4 marks)</div>
    <p>
      1. Define prompt engineering and explain its significance in the current AI landscape.<br>
      2. What is the difference between zero-shot and few-shot prompting? Give one example of each.<br>
      3. Explain three types of ambiguity that can occur in prompts with examples.<br>
      4. What is the role of "temperature" in prompt engineering and when should it be set to 0?<br>
      5. List and briefly describe the five layers of prompt structure.<br>
      6. What is multimodal prompt engineering? Name two multimodal AI models.<br>
      7. Describe the RICCE framework with an example prompt that uses all five components.
    </p>
  </div>

  <div class="key-box" style="margin-top:1rem">
    <div class="key-box-title">Long Answer Questions (8–10 marks)</div>
    <p>
      1. "Prompt quality is more important than model quality for practical AI applications." Discuss with examples from at least three industries.<br>
      2. Compare and contrast zero-shot, one-shot, and few-shot prompting. Provide a practical scenario where each is most appropriate and explain why.<br>
      3. Describe the key challenges in prompt engineering (ambiguity, consistency, length) and for each challenge, provide two concrete solutions with examples.<br>
      4. Explain the evolution of prompt engineering from 2017 to 2024. How have advancements in interactive AI and multimodal inputs changed what prompt engineers need to know?<br>
      5. Design a complete prompt for a university student help chatbot using the RICCE framework. Justify each component you include and explain how it improves the output.
    </p>
  </div>

</div>
<!-- ═══════════════════════════════════════════════════ FOOTER -->
<div class="page-footer">
  Module I — Introduction to Prompt Engineering &nbsp;·&nbsp; 8 Lecture Hours &nbsp;·&nbsp; Complete Study Notes &nbsp;·&nbsp; Prepared for University Exam Readiness
</div>

</body>
</html>
