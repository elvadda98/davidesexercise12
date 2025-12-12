<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Past Continuous vs Past Perfect</title>
<meta name="viewport" content="width=device-width, initial-scale=1">

<style>
:root{
  --brand:#64d404;
  --bg:#f4fbf2;
  --card:#ffffff;
  --text:#1c2b1c;
  --muted:#5f6f5f;
  --border:#dbead6;
}

*{box-sizing:border-box}

body{
  margin:0;
  font-family:system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
  background:linear-gradient(135deg,#eafff2,#f2fbff);
  color:var(--text);
  padding:20px;
}

.app{
  max-width:900px;
  margin:auto;
  background:var(--card);
  border-radius:18px;
  border:1px solid var(--border);
  overflow:hidden;
}

header{
  padding:18px;
  background:linear-gradient(90deg,var(--brand),#9ae86f);
  color:#123000;
}

h1{margin:0;font-size:22px}
.sub{font-size:14px;opacity:.9}

.slide{
  display:none;
  padding:22px;
}
.slide.active{display:block}

.card{
  background:#fff;
  border-radius:14px;
  padding:18px;
  border:1px solid var(--border);
}

h2{margin-top:0}

.box{
  border:1px solid var(--border);
  border-radius:12px;
  padding:14px;
  margin-bottom:14px;
}

.example{
  background:#f1fbee;
  border-left:4px solid var(--brand);
  padding:10px;
  border-radius:8px;
  margin-top:8px;
}

button{
  border-radius:10px;
  border:1px solid var(--border);
  background:#f6fff2;
  padding:8px 12px;
  cursor:pointer;
  font-weight:600;
}

button.primary{
  background:var(--brand);
  color:#143000;
  border:none;
}

.nav{
  display:flex;
  justify-content:space-between;
  padding:14px;
  border-top:1px solid var(--border);
}

input[type=text]{
  width:120px;
  padding:6px;
  border-radius:8px;
  border:1px solid var(--border);
  margin:0 6px;
}

.opt{
  display:block;
  margin:6px 0;
  padding:8px;
  border:1px solid var(--border);
  border-radius:10px;
  cursor:pointer;
  background:#f8fff6;
}

.opt.correct{background:#c9f2c9}
.opt.wrong{background:#ffd4d4}

</style>
</head>

<body>
<div class="app">

<header>
  <h1>Past Continuous vs Past Perfect</h1>
  <div class="sub">Spiegazione + esercizi progressivi</div>
</header>

<!-- SLIDE 1 -->
<section class="slide active">
  <div class="card">
    <h2>1) Spiegazione (in italiano)</h2>

    <div class="box">
      <h3>PAST CONTINUOUS</h3>
      <p>
        Usiamo il <b>Past Continuous</b> per parlare di un’azione
        <b>in corso</b> in un momento preciso del passato.
      </p>
      <p><b>Forma:</b> was / were + verbo + ING</p>
      <p>
        👉 In italiano spesso equivale a:
        <i>stavo facendo qualcosa</i>
      </p>
      <div class="example">
        <b>At 8 pm</b>, I <b>was studying</b>.<br>
        (Alle 8 stavo studiando)
      </div>
    </div>

    <div class="box">
      <h3>PAST PERFECT</h3>
      <p>
        Usiamo il <b>Past Perfect</b> per parlare di un’azione
        <b>successa prima di un’altra azione nel passato</b>.
      </p>
      <p><b>Forma:</b> had + past participle</p>
      <p>
        👉 In italiano spesso equivale a:
        <i>avevo fatto qualcosa</i>
      </p>
      <div class="example">
        When I arrived, they <b>had already left</b>.<br>
        (Quando sono arrivato, erano già andati via)
      </div>
    </div>
  </div>
</section>

<!-- SLIDE 6 -->
<section class="slide">
  <div class="card">
    <h2>6) Completa le frasi</h2>

    <p>
      1) I 
      <input type="text" data-a="was working"> 
      when you called.
    </p>

    <p>
      2) By the time we arrived, the film 
      <input type="text" data-a="had started">.
    </p>

    <p>
      3) She was tired because she 
      <input type="text" data-a="had studied"> 
      all day.
    </p>

    <button class="primary" onclick="checkGaps()">Check</button>
    <div id="gapResult"></div>
  </div>
</section>

<!-- SLIDE 7 -->
<section class="slide">
  <div class="card">
    <h2>7) Listening – scegli la frase corretta</h2>

    <button class="primary" onclick="play()">🔊 Play</button>

    <div id="opts"></div>
    <div id="listenResult"></div>
  </div>
</section>

<div class="nav">
  <button onclick="prev()">⬅ Prev</button>
  <button onclick="next()">Next ➡</button>
</div>

</div>

<script>
let slide=0;
const slides=document.querySelectorAll('.slide');

function show(){
  slides.forEach((s,i)=>s.classList.toggle('active',i===slide));
}
function next(){if(slide<slides.length-1){slide++;show();}}
function prev(){if(slide>0){slide--;show();}}

function checkGaps(){
  let ok=0;
  document.querySelectorAll('input[data-a]').forEach(i=>{
    if(i.value.trim().toLowerCase()===i.dataset.a){
      i.style.background='#c9f2c9'; ok++;
    }else{
      i.style.background='#ffd4d4';
    }
  });
  document.getElementById('gapResult').innerText=
    `Corrette: ${ok}`;
}

const sentences=[
 "I was working when you called.",
 "I had worked when you called.",
 "I worked when you called.",
 "I had been working when you called."
];
let correct=0;

function play(){
  correct=Math.floor(Math.random()*sentences.length);
  speechSynthesis.speak(new SpeechSynthesisUtterance(sentences[correct]));
  const o=document.getElementById('opts');
  o.innerHTML='';
  sentences.forEach((s,i)=>{
    const d=document.createElement('div');
    d.className='opt';
    d.innerText=s;
    d.onclick=()=>check(i,d);
    o.appendChild(d);
  });
}

function check(i,d){
  if(i===correct){
    d.classList.add('correct');
    document.getElementById('listenResult').innerText='Corretto!';
  }else{
    d.classList.add('wrong');
  }
}
</script>

</body>
</html>
