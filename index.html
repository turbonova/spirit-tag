<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Spirit Tag — A VR Tag Game</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0c0e13;
    --bg-soft:#13161d;
    --surface:#171a23;
    --ink:#eef1f5;
    --ink-dim:#9aa1b2;
    --line:#262b38;
    --wisp:#7ce8c8;
    --wisp-dim:#4ba98e;
    --tag:#ff6b6b;
    --radius:16px;
    --maxw:1100px;
    --transition: background-color .35s ease, color .35s ease, border-color .35s ease;
  }
  html[data-theme="light"]{
    --bg:#f6f5f1;
    --bg-soft:#ffffff;
    --surface:#ffffff;
    --ink:#13151a;
    --ink-dim:#5b6170;
    --line:#e2e0d8;
    --wisp:#1f9c79;
    --wisp-dim:#15705a;
    --tag:#d23f3f;
  }
  *{box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    margin:0;
    background:var(--bg);
    color:var(--ink);
    font-family:'Inter',sans-serif;
    transition: var(--transition);
    overflow-x:hidden;
  }
  h1,h2,h3,.display{
    font-family:'Space Grotesk',sans-serif;
    font-weight:600;
    letter-spacing:-0.01em;
    margin:0;
  }
  .mono{font-family:'JetBrains Mono',monospace; letter-spacing:0.02em;}
  a{color:inherit;}
  .wrap{max-width:var(--maxw); margin:0 auto; padding:0 28px;}

  /* NAV */
  nav{
    position:sticky; top:0; z-index:50;
    backdrop-filter: blur(10px);
    background:color-mix(in srgb, var(--bg) 80%, transparent);
    border-bottom:1px solid var(--line);
    transition: var(--transition);
  }
  nav .wrap{display:flex; align-items:center; justify-content:space-between; height:64px;}
  .logo{display:flex; align-items:center; gap:10px; font-size:1.1rem; font-weight:700;}
  .logo-mark{width:20px; height:20px; border-radius:50%; border:2px solid var(--wisp); position:relative;}
  .logo-mark::after{content:''; position:absolute; inset:5px; border-radius:50%; background:var(--wisp); opacity:.5;}
  .navlinks{display:flex; align-items:center; gap:28px; font-size:0.92rem; color:var(--ink-dim);}
  .navlinks a{text-decoration:none; transition:color .2s;}
  .navlinks a:hover{color:var(--ink);}
  .theme-toggle{
    display:flex; align-items:center; gap:6px;
    background:var(--surface); border:1px solid var(--line);
    border-radius:999px; padding:4px; cursor:pointer;
  }
  .theme-toggle button{
    border:none; background:transparent; color:var(--ink-dim);
    width:32px; height:32px; border-radius:999px; cursor:pointer;
    display:flex; align-items:center; justify-content:center;
    transition: background .2s, color .2s;
  }
  .theme-toggle button.active{background:var(--wisp); color:var(--bg);}
  .theme-toggle svg{width:16px; height:16px;}

  /* HERO */
  .hero{
    position:relative;
    min-height:92vh;
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    text-align:center;
    overflow:hidden;
    padding:80px 28px 60px;
  }
  #rings{position:absolute; inset:0; pointer-events:none;}
  .eyebrow{
    font-family:'JetBrains Mono',monospace; font-size:0.78rem; color:var(--wisp);
    text-transform:uppercase; letter-spacing:0.18em; margin-bottom:18px;
    z-index:2;
  }
  .hero h1{
    font-size: clamp(3rem, 9vw, 6.5rem);
    line-height:0.95;
    z-index:2;
  }
  .hero h1 span{color:var(--wisp);}
  .hero p.sub{
    max-width:520px; margin:22px auto 0; color:var(--ink-dim);
    font-size:1.05rem; line-height:1.6; z-index:2;
  }
  .cta-row{display:flex; gap:14px; margin-top:34px; z-index:2; flex-wrap:wrap; justify-content:center;}
  .btn{
    font-family:'Space Grotesk',sans-serif; font-weight:600; font-size:0.95rem;
    padding:13px 26px; border-radius:999px; cursor:pointer; border:1px solid transparent;
    transition: transform .15s ease, background .2s, color .2s, border-color .2s;
    text-decoration:none; display:inline-flex; align-items:center; gap:8px;
  }
  .btn-primary{background:var(--wisp); color:#06140f;}
  .btn-primary:hover{transform:translateY(-2px);}
  .btn-ghost{background:transparent; color:var(--ink); border-color:var(--line);}
  .btn-ghost:hover{border-color:var(--ink-dim); transform:translateY(-2px);}

  .hero-foot{
    position:absolute; bottom:24px; left:0; right:0;
    display:flex; justify-content:center; color:var(--ink-dim); font-size:0.78rem;
    font-family:'JetBrains Mono',monospace; letter-spacing:0.08em; z-index:2;
  }

  /* SECTIONS */
  section{padding:110px 0; border-bottom:1px solid var(--line);}
  section:last-of-type{border-bottom:none;}
  .tag-label{
    font-family:'JetBrains Mono',monospace; font-size:0.78rem; color:var(--tag);
    text-transform:uppercase; letter-spacing:0.16em; margin-bottom:14px; display:block;
  }
  .section-head{max-width:600px; margin-bottom:56px;}
  .section-head h2{font-size:clamp(2rem,4vw,2.8rem);}
  .section-head p{color:var(--ink-dim); margin-top:16px; font-size:1.05rem; line-height:1.6;}

  .roles{display:grid; grid-template-columns:repeat(2,1fr); gap:22px;}
  .role-card{
    background:var(--surface); border:1px solid var(--line); border-radius:var(--radius);
    padding:32px; transition: var(--transition), border-color .2s, transform .2s;
  }
  .role-card:hover{border-color:var(--wisp-dim); transform:translateY(-3px);}
  .role-card .tag-pill{
    font-family:'JetBrains Mono',monospace; font-size:0.7rem; padding:4px 10px;
    border-radius:999px; display:inline-block; margin-bottom:16px; letter-spacing:0.06em;
  }
  .pill-runner{background:color-mix(in srgb, var(--wisp) 18%, transparent); color:var(--wisp);}
  .pill-spirit{background:color-mix(in srgb, var(--tag) 18%, transparent); color:var(--tag);}
  .role-card h3{font-size:1.3rem; margin-bottom:10px;}
  .role-card p{color:var(--ink-dim); line-height:1.6; font-size:0.95rem;}

  .features{display:grid; grid-template-columns:repeat(3,1fr); gap:1px; background:var(--line); border:1px solid var(--line); border-radius:var(--radius); overflow:hidden;}
  .feature{background:var(--bg-soft); padding:30px; transition:var(--transition);}
  .feature h3{font-size:1.05rem; margin-bottom:8px;}
  .feature p{color:var(--ink-dim); font-size:0.9rem; line-height:1.55; margin:0;}
  .feature .num{font-family:'JetBrains Mono',monospace; color:var(--wisp); font-size:0.8rem; display:block; margin-bottom:14px;}

  .gallery{display:grid; grid-template-columns:1.3fr 1fr; gap:18px;}
  .ghost-frame{
    aspect-ratio:4/3; border-radius:var(--radius); border:1px solid var(--line);
    background:
      radial-gradient(circle at 30% 30%, color-mix(in srgb, var(--wisp) 35%, transparent), transparent 60%),
      linear-gradient(135deg, var(--surface), var(--bg-soft));
    position:relative; overflow:hidden;
  }
  .ghost-frame::after{
    content:'SPIRIT TAG — ARENA FEED';
    position:absolute; bottom:14px; left:16px; font-family:'JetBrains Mono',monospace;
    font-size:0.7rem; color:var(--ink-dim); letter-spacing:0.1em;
  }
  .gallery .stack{display:flex; flex-direction:column; gap:18px;}
  .gallery .stack .ghost-frame{aspect-ratio:auto; flex:1;}

  footer{padding:60px 0 40px;}
  .footer-grid{display:flex; justify-content:space-between; flex-wrap:wrap; gap:30px; padding-bottom:36px; border-bottom:1px solid var(--line);}
  .footer-links{display:flex; gap:14px; flex-wrap:wrap;}
  .link-btn{
    font-family:'Inter',sans-serif; font-size:0.88rem; color:var(--ink-dim);
    background:var(--surface); border:1px solid var(--line); padding:9px 16px;
    border-radius:999px; cursor:pointer; transition: color .2s, border-color .2s;
  }
  .link-btn:hover{color:var(--ink); border-color:var(--ink-dim);}
  .copyright{margin-top:24px; color:var(--ink-dim); font-size:0.82rem; display:flex; justify-content:space-between; flex-wrap:wrap; gap:10px;}

  /* MODAL */
  .modal-overlay{
    position:fixed; inset:0; background:rgba(5,6,9,0.6); backdrop-filter:blur(4px);
    display:none; align-items:center; justify-content:center; z-index:100; padding:24px;
  }
  .modal-overlay.open{display:flex;}
  .modal{
    background:var(--bg-soft); border:1px solid var(--line); border-radius:var(--radius);
    max-width:640px; width:100%; max-height:80vh; overflow-y:auto; padding:36px;
    position:relative; transition:var(--transition);
  }
  .modal h2{font-size:1.5rem; margin-bottom:6px;}
  .modal .modal-sub{color:var(--ink-dim); font-size:0.85rem; margin-bottom:24px; font-family:'JetBrains Mono',monospace;}
  .modal h4{font-size:0.95rem; margin:22px 0 8px; color:var(--wisp);}
  .modal p, .modal li{color:var(--ink-dim); font-size:0.92rem; line-height:1.65;}
  .modal ul{padding-left:20px; margin:8px 0;}
  .modal-close{
    position:absolute; top:20px; right:20px; background:var(--surface); border:1px solid var(--line);
    width:32px; height:32px; border-radius:50%; cursor:pointer; color:var(--ink);
    display:flex; align-items:center; justify-content:center; font-size:1rem;
  }
  .modal-close:hover{border-color:var(--ink-dim);}

  @media(max-width:760px){
    .roles{grid-template-columns:1fr;}
    .features{grid-template-columns:1fr;}
    .gallery{grid-template-columns:1fr;}
    .navlinks{display:none;}
    section{padding:70px 0;}
  }
</style>
</head>
<body>

<nav>
  <div class="wrap">
    <div class="logo"><span class="logo-mark"></span> SPIRIT TAG</div>
    <div class="navlinks">
      <a href="#roles">Roles</a>
      <a href="#features">Features</a>
      <a href="#arena">Arena</a>
      <a href="#contact">Contact</a>
    </div>
    <div class="theme-toggle" role="group" aria-label="Toggle theme">
      <button id="btn-dark" aria-label="Dark theme">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z"/></svg>
      </button>
      <button id="btn-light" aria-label="Light theme">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M4.93 19.07l1.41-1.41M17.66 6.34l1.41-1.41"/></svg>
      </button>
    </div>
  </div>
</nav>

<section class="hero" id="top">
  <canvas id="rings"></canvas>
  <span class="eyebrow">// multiplayer VR · tag mechanics</span>
  <h1>Run. Hide.<br>Become the <span>spirit</span>.</h1>
  <p class="sub">Spirit Tag is a multiplayer VR game of tag where the tagged player loses their body — and gains a trail of light that can pass through walls. One tap, and the whole hunt flips.</p>
  <div class="cta-row">
    <a href="#contact" class="btn btn-primary">Get support</a>
  </div>
  <div class="hero-foot">SCROLL TO EXPLORE ↓</div>
</section>

<section id="roles">
  <div class="wrap">
    <div class="section-head">
      <span class="tag-label">Two roles, one hunt</span>
      <h2>Everyone starts as a runner.<br>No one stays one for long.</h2>
      <p>The moment the spirit tags you, you don't just switch teams — you switch the way you play.</p>
    </div>
    <div class="roles">
      <div class="role-card">
        <span class="tag-pill pill-runner">RUNNER</span>
        <h3>Stay on the move</h3>
        <p>Use the arena's terrain, climb, jump, and hide. Runners have speed and height, but no spot stays safe for long — the spirit can peer through thin walls.</p>
      </div>
      <div class="role-card">
        <span class="tag-pill pill-spirit">SPIRIT</span>
        <h3>Become the unseen</h3>
        <p>No body, no footsteps — but no hands either. The spirit moves through obstacles and hunts by cues: vibrations, breathing, the fall of light. Tag a runner and trade back.</p>
      </div>
    </div>
  </div>
</section>

<section id="features">
  <div class="wrap">
    <div class="section-head">
      <span class="tag-label">What sets Spirit Tag apart</span>
      <h2>Built for VR, not adapted for it</h2>
    </div>
    <div class="features">
      <div class="feature"><span class="num">01</span><h3>Asymmetric hunt</h3><p>Every round flips perspective the moment you're tagged — no two rounds feel the same.</p></div>
      <div class="feature"><span class="num">02</span><h3>Physical arenas</h3><p>Fully scalable levels with vertical play, built for room-scale or teleport movement.</p></div>
      <div class="feature"><span class="num">03</span><h3>Cross-platform lobbies</h3><p>Play with friends on different headsets, same arena, same hunt.</p></div>
      <div class="feature"><span class="num">04</span><h3>Short, fast rounds</h3><p>Rounds run 3–6 minutes — perfect for a quick session or a whole night of rematches.</p></div>
      <div class="feature"><span class="num">05</span><h3>Directional voice chat</h3><p>Positional audio means whispering helps, and shouting gives you away.</p></div>
      <div class="feature"><span class="num">06</span><h3>Custom lobbies</h3><p>Host private or public lobbies with adjustable round time and spirit count.</p></div>
    </div>
  </div>
</section>

<section id="arena">
  <div class="wrap">
    <div class="section-head">
      <span class="tag-label">From the arena</span>
      <h2>A glimpse of the hunt</h2>
      <p>Screenshots and previews coming soon — real footage from the arenas will live here.</p>
    </div>
    <div class="gallery">
      <div class="ghost-frame"></div>
      <div class="stack">
        <div class="ghost-frame"></div>
        <div class="ghost-frame"></div>
      </div>
    </div>
  </div>
</section>

<section id="contact">
  <div class="wrap">
    <div class="section-head">
      <span class="tag-label">Need a hand?</span>
      <h2>Support &amp; contact</h2>
      <p>Run into a bug, have a question about your account, or want to report something? Our support team is ready to help via our external support page.</p>
    </div>
    <div class="cta-row" style="justify-content:flex-start;">
      <a href="https://discord.com" target="_blank" rel="noopener" class="btn btn-primary">Open external support ↗</a>
      <button class="btn btn-ghost" onclick="openModal('modal-privacy')">Privacy Policy</button>
      <button class="btn btn-ghost" onclick="openModal('modal-terms')">Terms of Service</button>
    </div>
  </div>
</section>

<footer>
  <div class="wrap">
    <div class="footer-grid">
      <div>
        <div class="logo"><span class="logo-mark"></span> SPIRIT TAG</div>
        <p style="color:var(--ink-dim); font-size:0.88rem; max-width:280px; margin-top:10px;">A multiplayer VR game of tag about light, shadow, and what happens when you can no longer be caught.</p>
      </div>
      <div class="footer-links">
        <button class="link-btn" onclick="openModal('modal-privacy')">Privacy Policy</button>
        <button class="link-btn" onclick="openModal('modal-terms')">Terms of Service</button>
        <a class="link-btn" href="https://discord.com" target="_blank" rel="noopener" style="text-decoration:none;">External support ↗</a>
      </div>
    </div>
    <div class="copyright">
      <span>© 2026 Spirit Tag. All rights reserved.</span>
      <span class="mono">Built for VR headsets &amp; PCVR</span>
    </div>
  </div>
</footer>

<!-- PRIVACY MODAL -->
<div class="modal-overlay" id="modal-privacy">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('modal-privacy')">✕</button>
    <h2>Privacy Policy</h2>
    <div class="modal-sub">Last updated: June 24, 2026</div>

    <h4>1. What data we collect</h4>
    <p>When you play Spirit Tag, we collect the following data to make the game work:</p>
    <ul>
      <li><strong>Account data:</strong> username, platform ID (e.g. Steam/Oculus ID), and avatar preferences.</li>
      <li><strong>Gameplay data:</strong> round statistics, lobby history, and reported incidents.</li>
      <li><strong>Technical data:</strong> device type, headset model, IP address, and crash logs, used for troubleshooting.</li>
      <li><strong>Voice chat data:</strong> voice is streamed live to other players in your lobby but is never recorded or stored by us.</li>
    </ul>

    <h4>2. How we use data</h4>
    <p>Data is used solely to power matchmaking, lobbies, statistics, and moderation (such as handling reports of misconduct). We do not use any data for advertising purposes.</p>

    <h4>3. Sharing with third parties</h4>
    <p>We do not share personal data with external parties for commercial purposes. Limited technical data (such as crash logs) may be shared with our hosting provider and analytics vendor, solely to keep the game stable. Platform providers (such as Steam or Oculus) separately process their own account data under their own policies.</p>

    <h4>4. Your rights &amp; data control</h4>
    <p>You have the right to request access to, correction of, or deletion of your data. You can submit a deletion request at any time through our external support page or by emailing us at the address below. Requests are processed within 30 days.</p>

    <h4>Contact</h4>
    <p>Questions about this privacy policy? Email <span class="mono">privacy@spirittag.example</span> or use the external support button on this page.</p>
  </div>
</div>

<!-- TERMS MODAL -->
<div class="modal-overlay" id="modal-terms">
  <div class="modal">
    <button class="modal-close" onclick="closeModal('modal-terms')">✕</button>
    <h2>Terms of Service</h2>
    <div class="modal-sub">Last updated: June 24, 2026</div>

    <h4>1. Acceptance of terms</h4>
    <p>By installing or playing Spirit Tag, you agree to these terms of service. If you do not agree, you may not use the game.</p>

    <h4>2. In-game conduct</h4>
    <p>We expect respectful behavior in lobbies and voice chat. Harassment, bullying, hate speech, or cheating may result in a warning, a temporary suspension, or a permanent ban, at the discretion of the moderation team.</p>

    <h4>3. Accounts</h4>
    <p>You are responsible for the security of your own account and platform login credentials. We are not liable for any loss arising from shared or stolen credentials.</p>

    <h4>4. Changes to the game</h4>
    <p>We may adjust content, balance, or features at any time to improve the game. Major changes will be announced through our channels.</p>

    <h4>5. Liability</h4>
    <p>Spirit Tag is provided "as is." We are not liable for indirect damages arising from use of the game, to the extent permitted by applicable law.</p>

    <h4>Contact</h4>
    <p>Questions about these terms? Reach out via the external support button on this page.</p>
  </div>
</div>

<script>
  // THEME
  const root = document.documentElement;
  const btnDark = document.getElementById('btn-dark');
  const btnLight = document.getElementById('btn-light');
  function setTheme(t){
    root.setAttribute('data-theme', t);
    btnDark.classList.toggle('active', t==='dark');
    btnLight.classList.toggle('active', t==='light');
    try{ localStorage.setItem('spirit-tag-theme', t); }catch(e){}
  }
  let saved = 'dark';
  try{ saved = localStorage.getItem('spirit-tag-theme') || 'dark'; }catch(e){}
  setTheme(saved);
  btnDark.addEventListener('click', ()=>setTheme('dark'));
  btnLight.addEventListener('click', ()=>setTheme('light'));

  // MODALS
  function openModal(id){ document.getElementById(id).classList.add('open'); document.body.style.overflow='hidden'; }
  function closeModal(id){ document.getElementById(id).classList.remove('open'); document.body.style.overflow=''; }
  document.querySelectorAll('.modal-overlay').forEach(ov=>{
    ov.addEventListener('click', e=>{ if(e.target===ov) closeModal(ov.id); });
  });
  document.addEventListener('keydown', e=>{
    if(e.key==='Escape'){ document.querySelectorAll('.modal-overlay.open').forEach(ov=>closeModal(ov.id)); }
  });

  // HERO RINGS (signature element: tag-radius rings following pointer)
  const canvas = document.getElementById('rings');
  const ctx = canvas.getContext('2d');
  let w,h, mx=0, my=0, hasPointer=false;
  const hero = document.querySelector('.hero');
  function resize(){ w = canvas.width = hero.clientWidth; h = canvas.height = hero.clientHeight; }
  resize();
  window.addEventListener('resize', resize);
  hero.addEventListener('mousemove', e=>{
    const r = hero.getBoundingClientRect();
    mx = e.clientX - r.left; my = e.clientY - r.top; hasPointer = true;
  });
  hero.addEventListener('mouseleave', ()=>{ hasPointer = false; });

  let t = 0;
  const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  function getAccent(){
    return getComputedStyle(root).getPropertyValue('--wisp').trim();
  }
  function draw(){
    ctx.clearRect(0,0,w,h);
    const cx = hasPointer ? mx : w/2;
    const cy = hasPointer ? my : h*0.42;
    const accent = getAccent();
    for(let i=0;i<3;i++){
      const phase = prefersReduced ? 0 : (t*0.012 + i*0.85);
      const radius = 60 + i*70 + Math.sin(phase)*14;
      ctx.beginPath();
      ctx.arc(cx, cy, radius, 0, Math.PI*2);
      ctx.strokeStyle = accent;
      ctx.globalAlpha = 0.16 - i*0.04;
      ctx.lineWidth = 1.5;
      ctx.stroke();
    }
    ctx.globalAlpha = 1;
    if(!prefersReduced){ t++; requestAnimationFrame(draw); }
  }
  draw();
</script>

</body>
</html>
