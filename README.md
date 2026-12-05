
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Nels1Rocks.Radio</title>
<style>
body{background:#111;color:#fff}
body{font-family:Arial;text-align:center}
body{padding:20px}
h1{color:#f00;font-size:32px}
.sub{color:#ff7597;font-size:11px}
.sub2{color:#ccc;font-size:13px}
.box1{background:#f00;padding:12px}
.box1{border-radius:18px}
.roxo{background:#7c3aed;padding:18px}
.roxo{border-radius:20px}
.box3{background:#1e1e1e;padding:16px}
.box3{border-radius:20px;text-align:left}
.btn{padding:10px 14px;border-radius:12px}
.btn{font-weight:bold;margin:4px;cursor:pointer}
.btn1{background:#f00;color:#fff;border:0}
.btn2{background:#222;color:#fc0}
.btn2{border:1px solid #f00}
.link{background:#fff;color:#7c3aed}
.link{display:block;padding:12px}
.link{border-radius:12px;font-weight:bold}
.link{text-decoration:none;margin-top:12px}
audio{width:100%;height:44px}
audio{display:block;border-radius:10px}
</style>
</head>
<body>

<h1>Nels1Rocks.Radio</h1>
<p class="sub">THRASH METAL - AO VIVO</p>
<p class="sub2">Slayer, Megadeth, Metallica<br>Sepultura, Testament</p>
<p style="font-size:54px">🤘💀🤘</p>

<div class="box1">
<p><b>Nels1Rocks - THRASH NO AR</b></p>
<audio id="player" controls preload="none">
<source src="https://stream.laut.fm/forbidden-radio" type="audio/mpeg">
</audio>
<p><b>THRASH 24 HORAS</b></p>
<p><b>BAY AREA THRASH</b></p>
</div>

<br>

<div>
<p>Troca de thrash aqui:</p>
<button class="btn btn1" onclick="trocar('https://stream.laut.fm/forbidden-radio')">1 - Forbidden</button>
<button class="btn btn2" onclick="trocar('https://stream.laut.fm/thrashking')">2 - Thrashking</button>
<button class="btn btn2" onclick="trocar('https://stream.laut.fm/metal-hammer')">3 - Metal Hammer</button>
<button class="btn btn2" onclick="trocar('https://ice5.somafm.com/metal-128-mp3')">4 - SomaFM Metal</button>
</div>

<br>

<div class="roxo">
<div style="font-size:28px">✨</div>
<h2>Pergunte ao Muse</h2>
<p>Setlist thrash ou indica um som</p>
<a class="link" href="https://muse.ai" target="_blank">ABRIR O MUSE IA</a>
</div>

<br>

<div class="box3">
<p style="color:#fc0"><b>MUSE NA RADIO</b></p>
<p id="muse-resposta">O que voce quer ouvir?</p>
<button class="btn btn1" onclick="museFalar(1)">Indica um thrash</button>
<button class="btn btn1" onclick="museFalar(2)">Setlist thrash?</button>
<button class="btn btn1" onclick="museFalar(3)">Voce e o Ultron?</button>
</div>

<br>

<div class="box3">
<p style="color:#f00;text-align:center"><b>SETLIST - THRASH 24H</b></p>
<p style="line-height:2.1">
01. Slayer - Raining Blood<br>
02. Metallica - Master of Puppets<br>
03. Megadeth - Symphony<br>
04. Sepultura - Roots<br>
05. Testament - Into The Pit<br>
06. Exodus - Bonded By Blood<br>
07. Anthrax - Caught In A Mosh<br>
08. Pantera - Cowboys<br>
09. Kreator - Pleasure To Kill<br>
10. Forbidden - Eyes of Glass
</p>
</div>

<p style="font-size:11px;color:#888">Nels1Rocks.Radio - Thrash 24h</p>

<script>
function trocar(link){
var a=document.getElementById('player');
a.src=link;
a.load();
a.play();
}
function museFalar(n){
var e=document.getElementById('muse-resposta');
if(n==1){e.innerText='Vai de Slayer - Raining Blood, depois Testament - Into The Pit!';}
if(n==2){e.innerText='Slayer, Metallica, Megadeth, Sepultura, Testament!';}
if(n==3){e.innerText='Sou o Muse, da Meta. Nao sou o Ultron!';}
}
</script>

</body>
</html>
