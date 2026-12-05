
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Nels1Rocks.Radio</title>
</head>
<body style="background:#111;color:#fff;font-family:Arial;text-align:center;padding:20px">

<h1 style="color:#ff7b00;font-size:30px;margin-bottom:6px">Nels1Rocks.Radio</h1>
<p style="color:#ccc;font-size:13px">Heavy Metal 24h - Aperte o play</p>
<p style="font-size:50px;margin:10px 0">🤘</p>

<!-- PLAYER QUE NAO TRAVA -->
<div style="background:#ff2a5f;padding:15px;border-radius:15px;max-width:420px;margin:0 auto">
  <p style="font-weight:bold;margin-bottom:10px">CLIQUE PRA TOCAR:</p>
  <button onclick="tocar('https://ice1.somafm.com/metal-128-mp3')" style="background:#fff;color:#000;border:0;padding:12px 18px;border-radius:10px;font-weight:bold;margin:4px;cursor:pointer">PLAY SomaFM</button>
  <button onclick="tocar('https://stream.laut.fm/metal')" style="background:#fff;color:#000;border:0;padding:12px 18px;border-radius:10px;font-weight:bold;margin:4px;cursor:pointer">PLAY Laut</button>
  <button onclick="tocar('https://stream.zeno.fm/0r0xa792kwzuv')" style="background:#fff;color:#000;border:0;padding:12px 18px;border-radius:10px;font-weight:bold;margin:4px;cursor:pointer">PLAY Zeno</button>
  <br><br>
  <audio id="radio" controls style="width:100%"></audio>
  <p id="status" style="font-size:12px">Parado. Clique em PLAY.</p>
</div>

<br>

<!-- MUSE -->
<div style="background:#7c3aed;padding:18px;border-radius:20px;max-width:420px;margin:0 auto">
  <div style="font-size:28px">✨</div>
  <h2 style="color:#fff;font-size:18px;margin:6px 0">Pergunte ao Muse</h2>
  <p style="color:#fff;font-size:13px">Peca pra ele montar um setlist ou indicar um som</p>
  <a href="https://muse.ai" target="_blank" style="display:block;background:#fff;color:#7c3aed;font-weight:bold;text-decoration:none;padding:12px;border-radius:12px;margin-top:12px">ABRIR O MUSE IA</a>
  <a href="https://www.meta.ai" target="_blank" style="display:block;background:#5b21b6;color:#fff;text-decoration:none;padding:10px;border-radius:12px;margin-top:8px;font-size:13px">Ou abrir no Meta AI</a>
</div>

<br>

<!-- MINI CHAT MUSE -->
<div style="background:#1e1e1e;border:1px solid #333;padding:16px;border-radius:20px;max-width:420px;margin:0 auto;text-align:left">
  <p style="color:#facc15;font-weight:bold;font-size:13px">MUSE NA RADIO - TESTE</p>
  <p id="muse-resposta" style="font-size:13px;margin:10px 0;min-height:40px">E ai, o que voce quer ouvir? Clica num botao aqui embaixo</p>
  <button onclick="museFalar(1)" style="background:#ff2a5f;color:#fff;border:0;padding:9px 12px;border-radius:10px;font-weight:bold;cursor:pointer;margin:3px">Me indica um som</button>
  <button onclick="museFalar(2)" style="background:#ff7b00;color:#fff;border:0;padding:9px 12px;border-radius:10px;font-weight:bold;cursor:pointer;margin:3px">Qual o setlist?</button>
  <button onclick="museFalar(3)" style="background:#7c3aed;color:#fff;border:0;padding:9px 12px;border-radius:10px;font-weight:bold;cursor:pointer;margin:3px">Voce e o Ultron?</button>
</div>

<br>

<!-- SETLIST COMPLETO -->
<div style="background:#1e1e1e;padding:18px;border-radius:20px;max-width:420px;margin:0 auto;text-align:left">
  <p style="color:#facc15;font-weight:bold;font-size:14px;margin-bottom:12px;text-align:center">SETLIST - HEAVY METAL 24H</p>
  <p style="font-size:13px;line-height:2.1">
  <b style="color:#ff9e44">01.</b> Metallica - Master of Puppets<br>
  <b style="color:#ff9e44">02.</b> Iron Maiden - The Trooper<br>
  <b style="color:#ff9e44">03.</b> Black Sabbath - Paranoid<br>
  <b style="color:#ff9e44">04.</b> Slayer - Raining Blood<br
