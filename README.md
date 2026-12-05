
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Nels1Rocks.Radio</title>
</head>
<body style="background:#111;color:#fff;font-family:Arial;text-align:center;padding:20px">

<!-- SEU NOME EM CIMA - SUA RADIO -->
<h1 style="color:#ff7b00;font-size:32px;margin-bottom:4px">Nels1Rocks.Radio</h1>
<p style="color:#ff7597;font-size:11px;font-weight:bold">● HEAVY METAL - RADIO AO VIVO</p>
<p style="color:#ccc;font-size:13px;margin-top:8px">A sua radio, aqui dentro da sua pagina<br>Aperte o PLAY abaixo</p>
<p style="font-size:54px;margin:10px 0">🤘</p>

<!-- PLAYER DENTRO DA SUA PAGINA - COM O LINK QUE FUNCIONOU -->
<div style="background:#ff2a5f;padding:12px;border-radius:18px;max-width:420px;margin:0 auto">
  <p style="font-weight:bold;font-size:13px;margin-bottom:8px">Nels1Rocks.Radio - NO AR</p>
  <audio controls preload="none" style="width:100%;height:44px;display:block;border-radius:10px">
    <source src="https://ice1.somafm.com/metal-128-mp3" type="audio/mpeg">
    Seu navegador nao suporta audio.
  </audio>
  <p style="font-size:12px;margin-top:8px;font-weight:bold">HEAVY METAL 24 HORAS NO AR</p>
</div>

<br>

<!-- SE QUISER TROCAR DE RADIO, MAS SEM SAIR DA PAGINA -->
<div style="max-width:420px;margin:0 auto">
  <p style="font-size:11px;color:#999;margin-bottom:6px">Se travar, tenta outra - sem sair da pagina:</p>
  <button onclick="trocar('https://ice1.somafm.com/metal-128-mp3')" style="background:#2a2a2a;color:#facc15;border:1px solid #ff7b00;padding:9px 14px;border-radius:12px;font-weight:bold;margin:4px;cursor:pointer">SomaFM - Principal</button>
  <button onclick="trocar('https://stream.laut.fm/metal')" style="background:#2a2a2a;color:#facc15;border:1px solid #ff7b00;padding:9px 14px;border-radius:12px;font-weight:bold;margin:4px;cursor:pointer">Laut</button>
  <button onclick="trocar('https://stream.zeno.fm/0r0xa792kwzuv')" style="background:#2a2a2a;color:#facc15;border:1px solid #ff7b00;padding:9px 14px;border-radius:12px;font-weight:bold;margin:4px;cursor:pointer">Zeno</button>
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
  <button onclick="museFalar(1)" style="background:#ff2a5f;color:#fff;border:0;padding:9px 12px;border-radius:10
