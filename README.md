
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Nels1Rocks.Radio</title>
</head>
<body style="background:#111;color:#fff;font-family:Arial;text-align:center;padding:20px">

<h1 style="color:#ff7b00;font-size:32px;margin-bottom:4px">Nels1Rocks.Radio</h1>
<p style="color:#ff7597;font-size:11px;font-weight:bold">● HEAVY METAL - RADIO AO VIVO</p>
<p style="color:#ccc;font-size:13px">A sua radio, aqui dentro da sua pagina<br>Aperte o PLAY abaixo</p>
<p style="font-size:54px;margin:10px 0">🤘</p>

<div style="background:#ff2a5f;padding:12px;border-radius:18px;max-width:420px;margin:0 auto">
  <p style="font-weight:bold;font-size:13px;margin-bottom:8px">Nels1Rocks.Radio - NO AR</p>
  <audio id="player" controls preload="none" style="width:100%;height:44px;display:block;border-radius:10px">
    <source src="https://stream.zeno.fm/0r0xa792kwzuv" type="audio/mpeg">
    Seu navegador nao suporta audio.
  </audio>
  <p style="font-size:12px;margin-top:8px;font-weight:bold">HEAVY METAL 24 HORAS NO AR</p>
</div>

<br>

<div style="max-width:420px;margin:0 auto">
  <p style="font-size:11px;color:#999;margin-bottom:6px">Se travar, troca sem sair da pagina:</p>
  <button onclick="trocar('https://stream.zeno.fm/0r0xa792kwzuv')" style="background:#2a2a2a;color:#facc15;border:1px solid #ff7b00;padding:9px 14px;border-radius:12px;font-weight:bold;margin:4px;cursor:pointer">Zeno - Principal</button>
  <button onclick="trocar('https://stream.laut.fm/metal')" style="background:#2a2a2a;color:#facc15;border:1px solid #ff7b00;padding:9px 14px;border-radius:12px;font-weight:bold;margin:4px;cursor:pointer">Laut Metal</button>
  <button onclick="trocar('https://stream.zeno.fm/f9hky6qs6s8uv')" style="background:#2a2a2a;color:#facc15;border:1px solid #ff7b00;padding:9px 14px;border-radius:12px;font-weight:bold;margin:4px;cursor:pointer">BG Metal</button>
</div>

<br>

<div style="background:#7c3aed;padding:18px;border-radius:20px;max-width:420px;margin:0 auto">
  <div style="font-size:28px">✨</div>
  <h2 style="color:#fff;font-size:18px;margin:6px 0">Pergunte ao Muse</h2>
  <p style="color:#fff;font-size:13px">Peca pra ele montar um setlist ou indicar um som</p>
  <a href="https://muse.ai" target="_blank" style="display:block;background:#fff;color:#7c3aed;font-weight:bold;text-decoration:none;padding:12px;border-radius:12px;margin-top:12px">ABRIR O MUSE IA</a>
</div>

<br>

<div style="background:#1e1e1e;padding:18px;border-radius:20px;max-width:420px;margin:0 auto;text-align:left">
  <p style="color:#facc15;font-weight:bold;font-size:14px;margin-bottom:12px;text-align:center">SETLIST - HEAVY METAL 24H</p>
  <p style="font-size:13px;line-height:2.1">
  <b style="color:#ff9e44">01.</b> Metallica - Master of Puppets<br>
  <b style="color:#ff9e44">02.</b> Iron Maiden - The Trooper<br>
  <b style="color:#ff9e44">03.</b> Black Sabbath - Paranoid<br>
  <b style="color:#ff9e44">04.</b> Slayer - Raining Blood<br>
  <b style="color:#ff9e44">05.</b> Pantera - Cowboys From Hell<br>
  <b style="color:#ff9e44">06.</b> Sepultura - Roots Bloody Roots<br>
  <b style="color:#ff9e44">07.</b> Megadeth - Symphony of Destruction<br>
  <b style="color:#ff9e44">08.</b> Judas Priest - Breaking The Law<br>
  <b style="color:#ff9e44">09.</b> Motorhead - Ace of Spades<br>
  <b style="color:#ff9e44">10.</b> Ozzy Osbourne - Crazy Train
  </p>
</div>

<p style="font-size:11px;color:#888;margin-top:16px">Nels1Rocks.Radio - Heavy Metal 24h</p>

<script>
function trocar(link) {
  var a = document.getElementById('player');
  a.src = link;
  a.load();
  a.play();
}
</script>

</body>
</html>
