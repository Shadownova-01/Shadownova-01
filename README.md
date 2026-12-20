<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Bishal Chakrabarty – CSE Student &amp; Competitive Programmer</title>
<meta name="description" content="Bishal Chakrabarty is a CSE student learning C++, data structures and algorithms, and competitive programming.">
<style>
:root{
  --bg:#0b1020; --panel:#121a33; --line:#25305a; --ink:#e8ecf8; --muted:#97a2c4;
  --amber:#ffb454; --sky:#6ea8ff; --mint:#7ee0b5;
  --sans:"Avenir Next","Segoe UI",system-ui,-apple-system,Roboto,sans-serif;
  --mono:ui-monospace,"SF Mono",Menlo,Consolas,"Liberation Mono",monospace;
  color-scheme:dark;
}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--ink);font-family:var(--sans);line-height:1.65;font-size:17px}
a{color:inherit}
:focus-visible{outline:2px solid var(--amber);outline-offset:3px;border-radius:4px}
.wrap{max-width:880px;margin:0 auto;padding:0 24px}

/* hero */
.hero{position:relative;min-height:92vh;display:flex;align-items:center;overflow:hidden;border-bottom:1px solid var(--line)}
#sky{position:absolute;inset:0;width:100%;height:100%}
.hero .wrap{position:relative;z-index:1;padding-top:72px;padding-bottom:72px}
.hello{color:var(--muted);font-size:1.05rem;margin-bottom:12px}
h1{font-size:clamp(2.6rem,8vw,5.2rem);line-height:1.02;letter-spacing:-.03em;font-weight:800}
.typing{margin-top:22px;font-family:var(--mono);font-size:clamp(1rem,2.6vw,1.3rem);color:var(--amber);min-height:1.8em}
.typing::after{content:"";display:inline-block;width:.6ch;height:1.1em;background:var(--amber);margin-left:3px;vertical-align:-.18em;animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
.lede{margin-top:20px;max-width:56ch;color:var(--muted)}
.cta{margin-top:30px;display:flex;flex-wrap:wrap;gap:12px}
.btn{display:inline-block;padding:11px 20px;border-radius:999px;border:1px solid var(--line);text-decoration:none;font-weight:600;background:rgba(18,26,51,.7);transition:border-color .2s,transform .2s}
.btn:hover{border-color:var(--amber);transform:translateY(-2px)}
.btn.main{background:var(--amber);color:#1a1200;border-color:var(--amber)}

/* sections */
section{padding:84px 0;border-bottom:1px solid var(--line)}
section:last-of-type{border-bottom:0}
h2{font-size:clamp(1.6rem,4vw,2.2rem);letter-spacing:-.02em;margin-bottom:28px}

/* about: code window */
.about{display:grid;gap:32px;grid-template-columns:1fr 1.1fr;align-items:start}
.about p{color:var(--muted)}
.win{background:var(--panel);border:1px solid var(--line);border-radius:10px;overflow:hidden}
.win .bar{display:flex;gap:7px;padding:11px 14px;border-bottom:1px solid var(--line)}
.win .bar i{width:11px;height:11px;border-radius:50%;background:var(--line)}
.win .bar i:nth-child(1){background:#ff6b6b}.win .bar i:nth-child(2){background:var(--amber)}.win .bar i:nth-child(3){background:var(--mint)}
pre{padding:18px 20px;overflow-x:auto;font-family:var(--mono);font-size:.84rem;line-height:1.7}
.k{color:var(--sky)}.s{color:var(--mint)}.c{color:#6f7aa3}.f{color:var(--amber)}

/* learning */
.learn{list-style:none;display:grid;gap:0}
.learn li{display:grid;grid-template-columns:1fr auto;gap:6px 24px;padding:18px 0;border-top:1px solid var(--line)}
.learn li:last-child{border-bottom:1px solid var(--line)}
.learn b{font-size:1.1rem}
.learn span{color:var(--muted)}
.learn em{grid-row:1/3;grid-column:2;align-self:center;font-style:normal;font-family:var(--mono);font-size:.8rem;color:var(--mint);border:1px solid var(--line);border-radius:999px;padding:3px 12px}

/* tools */
.tools{display:grid;gap:22px}
.tools h3{font-size:.95rem;color:var(--muted);font-weight:600;margin-bottom:10px}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chips span{font-family:var(--mono);font-size:.85rem;padding:6px 14px;border-radius:6px;background:var(--panel);border:1px solid var(--line)}
.chips span.hot{border-color:var(--amber);color:var(--amber)}

/* beyond */
.beyond{display:grid;grid-template-columns:repeat(4,1fr);gap:0;border:1px solid var(--line);border-radius:10px;overflow:hidden}
.beyond div{padding:26px 18px;text-align:center;border-right:1px solid var(--line)}
.beyond div:last-child{border-right:0}
.beyond .e{font-size:2rem;display:block;margin-bottom:8px}
.beyond b{display:block}
.beyond small{color:var(--muted);font-size:.85rem}

/* links */
.links{display:flex;flex-wrap:wrap;gap:12px}
footer{padding:48px 0 64px;text-align:center;color:var(--muted)}
footer q{display:block;font-family:var(--mono);color:var(--ink);margin-bottom:6px}

@media (max-width:720px){
  .about{grid-template-columns:1fr}
  .beyond{grid-template-columns:1fr 1fr}
  .beyond div:nth-child(2){border-right:0}
  .beyond div:nth-child(-n+2){border-bottom:1px solid var(--line)}
  .learn li{grid-template-columns:1fr}
  .learn em{grid-row:auto;grid-column:auto;justify-self:start;margin-top:6px}
}
@media (prefers-reduced-motion:reduce){
  html{scroll-behavior:auto}
  .typing::after{animation:none}
  .btn{transition:none}
}
</style>
</head>
<body>

<header class="hero">
  <canvas id="sky" aria-hidden="true"></canvas>
  <div class="wrap">
    <p class="hello">Hi, I’m</p>
    <h1>Bishal<br>Chakrabarty</h1>
    <p class="typing" id="typing" aria-live="off"></p>
    <p class="lede">Computer Science and Engineering student who likes figuring out how technology works, one problem at a time.</p>
    <div class="cta">
      <a class="btn main" href="#links">Find me online</a>
      <a class="btn" href="#learning">What I’m learning</a>
    </div>
  </div>
</header>

<main>
  <section id="about">
    <div class="wrap about">
      <div>
        <h2>About me</h2>
        <p>I’m a CSE student interested in programming, problem-solving, and exploring how technology works. I enjoy learning new things, experimenting with tools, and improving my skills one step at a time.</p>
      </div>
      <div class="win" role="img" aria-label="A small C++ program that prints a greeting">
        <div class="bar"><i></i><i></i><i></i></div>
<pre><span class="k">#include</span> <span class="s">&lt;iostream&gt;</span>
<span class="k">using namespace</span> std;

<span class="k">int</span> <span class="f">main</span>() {
    <span class="c">// curious by nature, learning by doing</span>
    string name = <span class="s">"Bishal Chakrabarty"</span>;
    string focus = <span class="s">"C++, DSA and CP"</span>;
    cout &lt;&lt; <span class="s">"Hello, World! I’m "</span> &lt;&lt; name;
    <span class="k">return</span> 0;
}</pre>
      </div>
    </div>
  </section>

  <section id="learning">
    <div class="wrap">
      <h2>Currently learning</h2>
      <ul class="learn">
        <li><b>C++ and Data Structures &amp; Algorithms</b><span>Building a strong problem-solving foundation.</span><em>in progress</em></li>
        <li><b>Competitive Programming</b><span>Steady practice, one problem at a time.</span><em>in progress</em></li>
        <li><b>Git and GitHub</b><span>Version control and working with other people’s code.</span><em>in progress</em></li>
        <li><b>Linux and development workflows</b><span>Getting comfortable in the terminal and with better tooling.</span><em>exploring</em></li>
      </ul>
    </div>
  </section>

  <section id="tools">
    <div class="wrap">
      <h2>Languages and tools</h2>
      <div class="tools">
        <div><h3>Languages</h3><div class="chips"><span class="hot">C++</span><span>C</span><span>HTML</span><span>CSS</span></div></div>
        <div><h3>Tools</h3><div class="chips"><span>VS Code</span><span>Git</span><span>GitHub</span></div></div>
        <div><h3>Environment</h3><div class="chips"><span>Windows</span><span class="hot">Linux (exploring)</span></div></div>
      </div>
    </div>
  </section>

  <section id="beyond">
    <div class="wrap">
      <h2>Beyond the code</h2>
      <div class="beyond">
        <div><span class="e">🎌</span><b>Anime</b><small>Good stories, big worlds</small></div>
        <div><span class="e">📚</span><b>Books</b><small>Always one in progress</small></div>
        <div><span class="e">🔬</span><b>Science and tech</b><small>How things work</small></div>
        <div><span class="e">🚀</span><b>Space</b><small>Looking up at the stars</small></div>
      </div>
    </div>
  </section>

  <section id="links">
    <div class="wrap">
      <h2>Find me around the web</h2>
      <div class="links">
        <a class="btn" data-site="github" href="#">GitHub</a>
        <a class="btn" data-site="linkedin" href="#">LinkedIn</a>
        <a class="btn" data-site="codeforces" href="#">Codeforces</a>
        <a class="btn" data-site="codechef" href="#">CodeChef</a>
      </div>
    </div>
  </section>
</main>

<footer>
  <q>Curious by nature, learning by doing.</q>
  <span>© <span id="yr"></span> Bishal Chakrabarty</span>
</footer>

<script>
/* ---- 1. Put your handles here ---- */
var ME = {
  github: "YOUR_GITHUB_USERNAME",
  linkedin: "YOUR_LINKEDIN_ID",
  codeforces: "YOUR_CODEFORCES_HANDLE",
  codechef: "YOUR_CODECHEF_HANDLE"
};
var URLS = {
  github: "https://github.com/",
  linkedin: "https://www.linkedin.com/in/",
  codeforces: "https://codeforces.com/profile/",
  codechef: "https://www.codechef.com/users/"
};
var links = document.querySelectorAll("[data-site]");
for (var i = 0; i < links.length; i++) {
  var site = links[i].getAttribute("data-site");
  links[i].href = URLS[site] + ME[site];
  links[i].target = "_blank";
  links[i].rel = "noopener";
}
document.getElementById("yr").textContent = new Date().getFullYear();

var reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

/* ---- 2. Typing line ---- */
var phrases = [
  "CSE student",
  "competitive programming enthusiast",
  "tech explorer",
  "learning by doing, one commit at a time"
];
var tEl = document.getElementById("typing");
if (reduce) {
  tEl.textContent = phrases[0] + " · " + phrases[1];
} else {
  var p = 0, ch = 0, del = false;
  (function tick() {
    var word = phrases[p];
    tEl.textContent = word.slice(0, ch);
    var wait = del ? 35 : 75;
    if (!del && ch === word.length) { del = true; wait = 1400; }
    else if (del && ch === 0) { del = false; p = (p + 1) % phrases.length; wait = 350; }
    else { ch += del ? -1 : 1; }
    setTimeout(tick, wait);
  })();
}

/* ---- 3. Constellation sky (stars link up near your cursor) ---- */
var cv = document.getElementById("sky"), cx = cv.getContext("2d");
var stars = [], W = 0, H = 0, mouse = { x: -999, y: -999 };
function size() {
  var r = cv.getBoundingClientRect(), d = window.devicePixelRatio || 1;
  W = r.width; H = r.height;
  cv.width = W * d; cv.height = H * d;
  cx.setTransform(d, 0, 0, d, 0, 0);
  var n = Math.round(Math.min(110, W * H / 11000));
  stars = [];
  for (var i = 0; i < n; i++) {
    stars.push({
      x: Math.random() * W, y: Math.random() * H,
      vx: (Math.random() - .5) * .25, vy: (Math.random() - .5) * .25,
      r: Math.random() * 1.4 + .4, a: Math.random() * .5 + .4
    });
  }
}
function draw() {
  cx.clearRect(0, 0, W, H);
  for (var i = 0; i < stars.length; i++) {
    var s = stars[i];
    if (!reduce) {
      s.x += s.vx; s.y += s.vy;
      if (s.x < 0) s.x = W; if (s.x > W) s.x = 0;
      if (s.y < 0) s.y = H; if (s.y > H) s.y = 0;
    }
    cx.fillStyle = "rgba(232,236,248," + s.a + ")";
    cx.beginPath(); cx.arc(s.x, s.y, s.r, 0, 6.2832); cx.fill();
    var dx = s.x - mouse.x, dy = s.y - mouse.y;
    if (dx * dx + dy * dy < 25000) {
      for (var j = i + 1; j < stars.length; j++) {
        var t = stars[j], ex = s.x - t.x, ey = s.y - t.y, dist = ex * ex + ey * ey;
        if (dist < 14000) {
          cx.strokeStyle = "rgba(255,180,84," + (1 - dist / 14000) * .55 + ")";
          cx.lineWidth = .8;
          cx.beginPath(); cx.moveTo(s.x, s.y); cx.lineTo(t.x, t.y); cx.stroke();
        }
      }
    }
  }
  if (!reduce) requestAnimationFrame(draw);
}
function move(e) {
  var r = cv.getBoundingClientRect(), pt = e.touches ? e.touches[0] : e;
  mouse.x = pt.clientX - r.left; mouse.y = pt.clientY - r.top;
  if (reduce) draw();
}
window.addEventListener("mousemove", move);
window.addEventListener("touchmove", move, { passive: true });
window.addEventListener("resize", function () { size(); if (reduce) draw(); });
size(); draw();
</script>
</body>
</html>
