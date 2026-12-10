
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NELS1ROCKS RADIO</title>
<style>
*{box-sizing:border-box}
body{background:#000;color:#fff;font-family:Arial,sans-serif;margin:0;padding:14px}
.wrap{max-width:420px;margin:0 auto}
.top{font-size:11px;color:#888;display:flex;justify-content:space-between}
.top b{color:#e50000}
h1{text-align:center;font-size:42px;margin:18px 0 0 0;line-height:1}
h1 span{color:#e50000}
.sub{text-align:center;font-size:11px;color:#bbb;margin:8px 0 12px 0;letter-spacing:2px}
.live{text-align:center}
.live span{background:#e50000;padding:7px 14px;border-radius:20px;font-size:11px;font-weight:bold;display:inline-block}
.box{background:#161616;border:1px solid #333;border-top:4px solid #e50000;border-radius:16px;padding:16px;margin-top:16px}
.now{display:flex;gap:12px;align-items:center}
.cover{width:80px;height:80px;background:#e50000;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:40px}
.now h2{font-size:20px;margin:0 0 4px 0}
.now p{font-size:13px;color:#aaa;margin:0}
audio{width:100%;margin-top:14px}
.btns{display:flex;gap:8px;margin-top:10px}
.btns button{flex:1;padding:12px;border-radius:10px;font-weight:bold;border:0;cursor:pointer}
.b1{background:#e50000;color:#fff}
.b2{background:#2a2a2a;color:#fff;border:1px solid #444 !important}
.link{display:block;text-align:center;color:#aaa;font-size:12px;margin-top:12px}
.titulo{font-size:18px;font-weight:bold;border-bottom:2px solid #e50000;padding-bottom:8px;margin-top:22px;display:flex;justify-content:space-between}
.item{display:flex;gap:10px;padding:12px 0;border-bottom:1px solid #222;align-items:center}
.num{color:#e50000;font-weight:bold;width:28px;text-align:center}
.info{flex:1}
.info b{font-size:14px;display:block}
.info span{font-size:12px;color:#888}
.tag{font-size:10px;background:#2a2a2a;padding:4px 7px;border-radius:20px}
.dur{font-size:12px;color:#666}
.footer{text-align:center;font-size:11px;color:#666;padding:20px 0}
</style>
</head>
<body>
<div class="wrap">
<div class="top"><span>NELS1<b>ROCKS</b></span><span>BRASIL</span></div>
<h1>NELS1<span>ROCKS</span><br>RADIO</h1>
<div class="sub">HEAVY METAL - THRASH - CLASSIC ROCK</div>
<div class="live"><span>● NO AR AGORA - METAL 24H</span></div>

<div class="box">
<div class="now">
<div class="cover">🤘</div>
<div><h2>Metal Ao Vivo</h2><p id="status">KRAC Radio - Aperta o PLAY 1</p></div>
</div>

<audio id="radio" controls preload="none" src="https://stream.kracradio.com/listen/metal/radio.mp3"></audio>

<div class="btns">
<button class="b1" onclick="document.getElementById('radio').src='https://stream.kracradio.com/listen/metal/radio.mp3';document.getElementById('radio').play();document.getElementById('status').innerText='KRAC Radio - Tocando'">
