<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="color-scheme" content="light dark">
<title>Fronteira Assimétrica — Simulador ilustrativo PQC OT/IT</title>
<meta name="description" content="Maquete ilustrativa do estudo Fronteira Assimétrica: criptografia pós-quântica e cripto-agilidade na fronteira OT/IT (Purdue L3.5/L4). Não executa criptografia real nem representa uma planta.">
<style>
:root{
  color-scheme:light;
  --bg:#eef2f7;
  --card:#ffffff;
  --card-alt:#f4f7fc;
  --ink:#132033;
  --mut:#506077;
  --line:#cbd5e3;
  --ac:#1f53d1;
  --on-ac:#ffffff;
  --ac-soft:rgba(31,83,209,0.13);
  --ac-ring:rgba(31,83,209,0.28);
  --ok:#127a48;
  --ok-soft:rgba(18,122,72,0.13);
  --ok-ring:rgba(18,122,72,0.28);
  --no:#be2820;
  --no-soft:rgba(190,40,32,0.12);
  --no-ring:rgba(190,40,32,0.28);
  --warn:#945600;
  --warn-soft:rgba(148,86,0,0.14);
  --warn-ring:rgba(148,86,0,0.30);
  --mono:ui-monospace,SFMono-Regular,Menlo,Monaco,Consolas,"Liberation Mono",monospace;
}
@media(prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    color-scheme:dark;
    --bg:#0b1220;
    --card:#141d2e;
    --card-alt:#1a263b;
    --ink:#eaf0fa;
    --mut:#9db0c9;
    --line:#2a3852;
    --ac:#6f9bff;
    --on-ac:#0b1220;
    --ac-soft:rgba(111,155,255,0.16);
    --ac-ring:rgba(111,155,255,0.34);
    --ok:#4fd694;
    --ok-soft:rgba(79,214,148,0.15);
    --ok-ring:rgba(79,214,148,0.32);
    --no:#ff7b72;
    --no-soft:rgba(255,123,114,0.15);
    --no-ring:rgba(255,123,114,0.32);
    --warn:#f0b04a;
    --warn-soft:rgba(240,176,74,0.16);
    --warn-ring:rgba(240,176,74,0.34);
  }
}
:root[data-theme="dark"]{
  color-scheme:dark;
  --bg:#0b1220;
  --card:#141d2e;
  --card-alt:#1a263b;
  --ink:#eaf0fa;
  --mut:#9db0c9;
  --line:#2a3852;
  --ac:#6f9bff;
  --on-ac:#0b1220;
  --ac-soft:rgba(111,155,255,0.16);
  --ac-ring:rgba(111,155,255,0.34);
  --ok:#4fd694;
  --ok-soft:rgba(79,214,148,0.15);
  --ok-ring:rgba(79,214,148,0.32);
  --no:#ff7b72;
  --no-soft:rgba(255,123,114,0.15);
  --no-ring:rgba(255,123,114,0.32);
  --warn:#f0b04a;
  --warn-soft:rgba(240,176,74,0.16);
  --warn-ring:rgba(240,176,74,0.34);
}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{
  margin:0;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
  background:var(--bg);
  color:var(--ink);
  font:16px/1.55 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
}
main{max-width:1020px;margin:auto;padding:20px 14px 36px}
h1{margin:6px 0 0;font-size:clamp(1.45rem,4.5vw,2.2rem);line-height:1.15;letter-spacing:-.02em}
h2{font-size:1.08rem;margin:14px 0 8px}
h2:first-child{margin-top:0}
h3{font-size:.95rem;margin:0 0 8px}
p{margin:6px 0}
.mut{color:var(--mut)}
.small{font-size:.88rem}
.topbar{display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:space-between;margin-bottom:8px}
.top-actions{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.badge{
  display:inline-flex;align-items:center;gap:6px;
  font-size:.78rem;font-weight:600;
  padding:4px 10px;border-radius:999px;
  background:var(--warn-soft);color:var(--warn);
  border:1px solid var(--warn-ring);
}
section,details.panel{
  background:var(--card);
  border:1px solid var(--line);
  border-radius:16px;
  padding:16px;
  margin-top:14px;
}
details.panel{padding:0;overflow:hidden}
details.panel>summary{
  list-style:none;cursor:pointer;padding:14px 16px;
  font-weight:700;font-size:.98rem;
  display:flex;align-items:center;justify-content:space-between;gap:12px;
  user-select:none;
}
details.panel>summary::-webkit-details-marker{display:none}
details.panel>summary::after{
  content:"+";font-size:1.2rem;line-height:1;color:var(--mut);
  transition:transform .2s;
}
details.panel[open]>summary::after{content:"\2212"}
details.panel[open]>summary{border-bottom:1px solid var(--line);background:var(--card-alt)}
.panel-body{padding:16px}
button{
  font:inherit;font-size:.93rem;
  background:var(--card);color:var(--ink);
  border:1px solid var(--line);
  border-radius:999px;
  padding:8px 14px;
  cursor:pointer;
  transition:background .15s,border-color .15s,transform .12s,box-shadow .15s;
}
button:hover{border-color:var(--ac);background:var(--ac-soft)}
button:active{transform:scale(.97)}
button:focus-visible,summary:focus-visible{outline:3px solid var(--ac-ring);outline-offset:2px}
button[aria-pressed="true"]{
  background:var(--ac);border-color:var(--ac);
  color:var(--on-ac);font-weight:700;
}
button.ghost{padding:6px 12px;font-size:.82rem}
button.ghost[aria-pressed="true"]{
  background:var(--ac-soft);color:var(--ac);
  border-color:var(--ac);font-weight:600;
}
.row{display:flex;flex-wrap:wrap;gap:8px;margin:8px 0}
#stage{
  position:relative;
  display:grid;grid-template-columns:repeat(4,1fr);
  gap:28px;
  padding:64px 0 18px;
  margin-top:8px;
}
.node{
  border:2px solid var(--line);
  background:var(--card-alt);
  border-radius:14px;
  padding:12px 8px;
  text-align:center;
  transition:border-color .35s ease,transform .35s ease,box-shadow .35s ease,background .35s ease;
  font-size:.84rem;
  position:relative;
}
.node b{display:block;font-size:.95rem;margin-bottom:2px}
.node i{font-style:normal;font-size:2rem;display:block;line-height:1.2;margin-bottom:4px}
.node.on{
  border-color:var(--ac);
  background:var(--card);
  transform:scale(1.04);
  box-shadow:0 0 0 5px var(--ac-soft);
  animation:nodePulse 2s ease-in-out infinite;
}
.node.bad{
  border-color:var(--no);
  box-shadow:0 0 0 5px var(--no-soft);
  animation:shake .45s ease-in-out 3;
}
.node.good{
  border-color:var(--ok);
  box-shadow:0 0 0 5px var(--ok-soft);
  animation:nodeGoodPulse 2.2s ease-in-out infinite;
}
.node.warn{
  border-color:var(--warn);
  box-shadow:0 0 0 5px var(--warn-soft);
  animation:nodeWarnPulse 1.8s ease-in-out infinite;
}
.node:not(:nth-child(4))::after{
  content:"";
  position:absolute;
  left:100%;top:50%;
  width:28px;height:4px;
  margin-top:-2px;
  border-radius:2px;
  background-image:repeating-linear-gradient(90deg,var(--mut) 0 6px,transparent 6px 12px);
  background-size:24px 4px;
  animation:flowX .9s linear infinite;
  opacity:.75;
}
.node.on:not(:nth-child(4))::after{
  background-image:repeating-linear-gradient(90deg,var(--ac) 0 6px,transparent 6px 12px);
  opacity:1;
}
#pk{
  position:absolute;z-index:2;
  left:12.5%;top:28px;
  font-size:2.15rem;line-height:1;
  transform:translate(-50%,-50%);
  transition:left .85s cubic-bezier(.22,.85,.32,1),top .85s cubic-bezier(.22,.85,.32,1);
  pointer-events:none;
  filter:drop-shadow(0 4px 8px rgba(0,0,0,.18));
}
#pkIcon{
  display:inline-block;
  animation:bob 1.8s ease-in-out infinite;
}
#pk.pop{animation:pkPop .5s ease}
#prog{height:8px;background:var(--line);border-radius:999px;overflow:hidden;margin-top:4px;position:relative}
#progBar{height:100%;width:25%;background:var(--ac);border-radius:999px;transition:width .45s ease}
#autoWrap{height:3px;background:transparent;border-radius:999px;overflow:hidden;margin-top:3px}
#autoBar{height:100%;width:0%;background:var(--ok);border-radius:999px}
#autoBar.running{animation:autoFill 4.2s linear infinite}
#say{
  min-height:7.2em;
  border-left:5px solid var(--ac);
  background:var(--card-alt);
  border-radius:0 12px 12px 0;
  padding:12px 14px;
  margin-top:10px;
  transition:background .3s ease,border-color .3s ease;
}
#say.enter{animation:sayIn .35s ease}
#say.bad{border-color:var(--no);background:var(--no-soft)}
#say.good{border-color:var(--ok);background:var(--ok-soft)}
#say.warn{border-color:var(--warn);background:var(--warn-soft)}
#say strong{display:block;font-size:1.08rem;margin-bottom:4px}
#say .say-meta{margin-top:8px;font-size:.84rem;color:var(--mut)}
.status-grid{
  display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));
  gap:10px;margin:12px 0;
}
.status-box{
  border:1px solid var(--line);
  border-radius:12px;
  padding:10px 12px;
  background:var(--card-alt);
  transition:border-color .25s ease,background .25s ease;
}
.status-box.pulse{animation:boxFlash .45s ease}
.status-box .label{font-size:.78rem;font-weight:700;text-transform:uppercase;letter-spacing:.04em;color:var(--mut)}
.status-box .val{font-size:.98rem;font-weight:600;margin-top:3px;min-height:1.5em}
.lane{
  height:36px;border:1px solid var(--line);border-radius:10px;
  background:var(--card-alt);position:relative;overflow:hidden;margin:6px 0 12px;
}
.lane::before{
  content:"";position:absolute;left:0;right:0;top:50%;height:2px;
  margin-top:-1px;background:repeating-linear-gradient(90deg,var(--line) 0 10px,transparent 10px 18px);
}
.lane .gear{
  position:absolute;left:4px;top:50%;width:24px;height:24px;margin-top:-12px;
  display:flex;align-items:center;justify-content:center;
  animation:run 2.2s linear infinite;
}
.lane .gear b{
  display:inline-block;font-size:20px;line-height:1;font-weight:400;
  animation:spin 1.1s linear infinite;
}
.lane.slow{border-color:var(--warn-ring)}
.lane.slow::after{
  content:"";position:absolute;left:24%;width:16%;top:0;bottom:0;
  background:var(--no-soft);
  animation:stallZone 4.4s ease-in-out infinite;
  pointer-events:none;
}
.lane.slow .gear{animation:stall 4.4s linear infinite}
.lane.slow .gear b{animation:spinSlow 4.4s linear infinite}
.insp-grid{display:grid;grid-template-columns:1.25fr 1fr;gap:16px;align-items:start}
.code-head{display:flex;justify-content:space-between;align-items:center;gap:8px;margin-bottom:8px;flex-wrap:wrap}
pre.json{
  margin:0;padding:12px;border-radius:12px;
  border:1px solid var(--line);background:var(--card-alt);
  font:13px/1.45 var(--mono);overflow-x:auto;
}
.j-line{display:block;padding:0 4px;border-radius:4px;transition:background .25s ease,color .25s ease}
.j-sig{border-left:3px solid var(--ac-ring);padding-left:6px}
.j-kb{border-left:3px solid var(--ok-ring);padding-left:6px}
.j-bad{background:var(--no-soft);color:var(--no);font-weight:700}
.j-warn{background:var(--warn-soft);color:var(--warn);font-weight:700}
.j-ok{background:var(--ok-soft);color:var(--ok);font-weight:700}
.legend{display:flex;flex-wrap:wrap;gap:12px;font-size:.8rem;color:var(--mut);margin-top:8px}
.legend span{display:inline-flex;align-items:center;gap:5px}
.swatch{display:inline-block;width:10px;height:10px;border-radius:2px}
.pipe{margin:0;padding:0;list-style:none;display:grid;gap:8px}
.pipe li{
  border:1px solid var(--line);border-radius:10px;
  padding:8px 10px;font-size:.86rem;background:var(--card-alt);
  display:flex;gap:8px;align-items:flex-start;
  transition:border-color .25s ease,background .25s ease;
}
.pipe .p-num{
  flex:0 0 22px;height:22px;border-radius:999px;
  display:grid;place-items:center;font-weight:700;font-size:.78rem;
  background:var(--line);color:var(--ink);margin-top:1px;
  transition:background .25s ease,color .25s ease;
}
.pipe li.done{border-color:var(--ok-ring);background:var(--ok-soft)}
.pipe li.done .p-num{background:var(--ok);color:var(--on-ac)}
.pipe li.fail{border-color:var(--no);background:var(--no-soft)}
.pipe li.fail .p-num{background:var(--no);color:var(--on-ac)}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:10px}
.cards div{border:1px solid var(--line);border-radius:12px;padding:11px 12px;background:var(--card-alt)}
.cards p{font-size:.9rem;margin:4px 0 0;color:var(--mut)}
.tbl-wrap{overflow-x:auto}
table.sizes{width:100%;border-collapse:collapse;font-size:.88rem}
table.sizes th,table.sizes td{padding:8px 10px;border-bottom:1px solid var(--line);text-align:left;vertical-align:middle}
table.sizes th{font-size:.8rem;text-transform:uppercase;letter-spacing:.03em;color:var(--mut)}
.bar-cell{min-width:160px;position:relative}
.bar-track{position:relative;height:12px;background:var(--line);border-radius:999px;overflow:visible}
.bar-fill{height:100%;border-radius:999px;background:var(--ac);min-width:4px;transition:width .5s ease}
.bar-fill.over{background:var(--warn)}
.mtu-line{position:absolute;top:-5px;bottom:-5px;left:19.1%;border-left:2px dashed var(--no)}
footer{margin-top:16px;padding:12px 4px 0;font-size:.84rem;color:var(--mut);border-top:1px solid var(--line)}
footer p{margin:4px 0}
.motion-note{display:none;color:var(--warn)}
body.os-reduced .motion-note{display:block}
body.no-anim *,body.no-anim *::before,body.no-anim *::after{
  animation:none !important;
  transition:none !important;
}
@keyframes flowX{
  from{background-position:0 0}
  to{background-position:24px 0}
}
@keyframes flowY{
  from{background-position:0 0}
  to{background-position:0 24px}
}
@keyframes bob{
  0%,100%{transform:translateY(0)}
  50%{transform:translateY(-4px)}
}
@keyframes pkPop{
  0%{transform:translate(-50%,-50%) scale(1)}
  45%{transform:translate(-50%,-50%) scale(1.5)}
  100%{transform:translate(-50%,-50%) scale(1)}
}
@keyframes nodePulse{
  0%,100%{box-shadow:0 0 0 4px var(--ac-soft)}
  50%{box-shadow:0 0 0 8px var(--ac-ring)}
}
@keyframes nodeGoodPulse{
  0%,100%{box-shadow:0 0 0 4px var(--ok-soft)}
  50%{box-shadow:0 0 0 8px var(--ok-ring)}
}
@keyframes nodeWarnPulse{
  0%,100%{box-shadow:0 0 0 4px var(--warn-soft)}
  50%{box-shadow:0 0 0 8px var(--warn-ring)}
}
@keyframes shake{
  0%,100%{transform:translateX(0) scale(1.04)}
  25%{transform:translateX(-6px) scale(1.04)}
  75%{transform:translateX(6px) scale(1.04)}
}
@keyframes sayIn{
  from{opacity:.45;transform:translateY(4px)}
  to{opacity:1;transform:translateY(0)}
}
@keyframes boxFlash{
  0%{border-color:var(--ac);background:var(--ac-soft)}
  100%{border-color:var(--line);background:var(--card-alt)}
}
@keyframes autoFill{
  from{width:0%}
  to{width:100%}
}
@keyframes run{
  from{left:4px}
  to{left:calc(100% - 28px)}
}
@keyframes spin{
  from{transform:rotate(0deg)}
  to{transform:rotate(360deg)}
}
@keyframes stall{
  0%{left:4px}
  22%{left:27%}
  68%{left:29%}
  100%{left:calc(100% - 28px)}
}
@keyframes spinSlow{
  0%{transform:rotate(0deg)}
  22%{transform:rotate(240deg)}
  68%{transform:rotate(255deg)}
  100%{transform:rotate(720deg)}
}
@keyframes stallZone{
  0%,18%{opacity:0}
  28%,66%{opacity:1}
  78%,100%{opacity:0}
}
@media(max-width:780px){
  .insp-grid{grid-template-columns:1fr}
}
@media(max-width:768px),(hover:none) and (pointer:coarse){
  .kbd-hint{display:none}
  button{min-height:42px;padding:9px 14px}
}
@media(max-width:640px){
  #stage{grid-template-columns:1fr;gap:24px;padding:10px 0 10px 54px}
  .node{display:flex;gap:10px;align-items:center;text-align:left;padding:10px 12px}
  .node i{font-size:1.6rem;margin:0;flex:0 0 32px;text-align:center}
  .node:not(:nth-child(4))::after{
    left:28px;top:100%;
    width:4px;height:24px;
    margin-top:0;
    background-image:repeating-linear-gradient(180deg,var(--mut) 0 6px,transparent 6px 12px);
    background-size:4px 24px;
    animation:flowY .9s linear infinite;
  }
  .node.on:not(:nth-child(4))::after{
    background-image:repeating-linear-gradient(180deg,var(--ac) 0 6px,transparent 6px 12px);
  }
  #say{min-height:10em}
}
</style>
</head>
<body>
<main>
  <header>
    <div class="topbar">
      <span class="badge">⚠️ Proposta em desenvolvimento · Não use em produção</span>
      <div class="top-actions">
        <button type="button" id="animBtn" class="ghost" aria-pressed="true" aria-label="Ligar ou desligar animações">✨ Animações: ON</button>
        <button type="button" id="themeBtn" class="ghost" aria-label="Alternar tema claro ou escuro">🌙 Modo escuro</button>
      </div>
    </div>
    <h1>Como proteger os dados da fábrica contra o computador do futuro?</h1>
    <p class="mut">Escolha uma proteção, selecione uma história, aperte ▶ e acompanhe o pacote 📦. Simulação ilustrativa: não executa criptografia real, não traz medições publicadas e não representa uma planta.</p>
  </header>

  <section aria-label="Simulação interativa na fronteira OT/IT">
    <h2>1. Escolha a proteção</h2>
    <div class="row" role="group" aria-label="Modo de proteção">
      <button type="button" id="mC">🔒 Clássica (referência atual)</button>
      <button type="button" id="mH">🛡️ Híbrida pós-quântica (Envelope 2.0)</button>
    </div>

    <h2>2. Escolha a história</h2>
    <div class="row" id="menu" role="group" aria-label="Histórias"></div>

    <div id="stage">
      <div class="node"><i>🏭</i><div><b>Fábrica</b>CLP, sensores e supervisão (níveis 0–2)</div></div>
      <div class="node"><i>🚪</i><div><b>Portaria digital</b>Gateway na IDMZ (nível 3.5)</div></div>
      <div class="node"><i id="net">🌐</i><div><b>Caminho externo</b>Enlace L3.5 → L4 (exposto a cópia)</div></div>
      <div class="node"><i>☁️</i><div><b>Central</b>Servidor, banco e KMS/HSM (nível 4)</div></div>
      <div id="pk" aria-hidden="true"><span id="pkIcon">📦</span></div>
    </div>

    <div id="prog" role="progressbar" aria-label="Progresso da história" aria-valuemin="1" aria-valuemax="4" aria-valuenow="1">
      <div id="progBar"></div>
    </div>
    <div id="autoWrap" aria-hidden="true"><div id="autoBar"></div></div>

    <div id="say" aria-live="polite"></div>

    <div class="status-grid">
      <div class="status-box" id="lootBox">
        <div class="label">Cofre do atacante</div>
        <div class="val" id="loot">vazio</div>
      </div>
      <div class="status-box" id="procBox">
        <div class="label">Estado do processo físico</div>
        <div class="val" id="proc">Operando normalmente (isolado da fronteira)</div>
      </div>
    </div>

    <div class="row" role="group" aria-label="Controles da apresentação">
      <button type="button" id="back">◀ Voltar</button>
      <button type="button" id="play">▶ Reproduzir</button>
      <button type="button" id="next">Avançar ▶</button>
      <button type="button" id="restart" class="ghost">↺ Reiniciar</button>
    </div>
    <p class="mut small kbd-hint">Para apresentar: use as setas ← / → do teclado e a barra de espaço para reproduzir ou pausar.</p>
    <p class="small motion-note">Seu sistema está com “reduzir movimento” ativado; as animações continuam ligadas aqui para a demonstração — use o botão “Animações” no topo se quiser pausá-las.</p>
  </section>

  <details class="panel" id="envDetails">
    <summary>Envelope 2.0 (mensagem m-1042) e ordem de verificação em 6 passos</summary>
    <div class="panel-body insp-grid">
      <div>
        <div class="code-head">
          <h3 style="margin:0">Estrutura ilustrativa do envelope</h3>
          <button type="button" id="copyJson" class="ghost">Copiar JSON</button>
        </div>
        <pre class="json" id="envJson" aria-label="JSON do Envelope 2.0"></pre>
        <div class="legend">
          <span><i class="swatch" style="background:var(--ac)"></i> Coberto pela assinatura (JCS / RFC 8785)</span>
          <span><i class="swatch" style="background:var(--ok)"></i> <code>key_block</code> (trocado na rotação)</span>
        </div>
        <p class="mut small" id="envNote" style="margin-top:8px"></p>
        <p class="mut small">Formato proposto, ainda sem revisão criptográfica independente. Como AES-256-GCM isolado não oferece <em>key commitment</em>, prefira HPKE (RFC 9180) quando atender aos requisitos da pilha. O algoritmo esperado vem do cadastro de <code>sig_key_id</code> no consumidor, nunca do emissor.</p>
      </div>
      <div>
        <h3>Ordem de verificação (nível 4)</h3>
        <ol class="pipe" id="pipeline">
          <li><span class="p-num">1</span><span><strong>Tamanho e esquema:</strong> limite rígido antes do parsing e rejeição de campos desconhecidos.</span></li>
          <li><span class="p-num">2</span><span><strong>Triagem pré-assinatura:</strong> allowlist preliminar de suítes e vínculo ativo <code>producer_id</code> ↔ <code>sig_key_id</code>.</span></li>
          <li><span class="p-num">3</span><span><strong>Assinatura:</strong> validação dupla (Ed25519 + ML-DSA-65) com as chaves do cadastro.</span></li>
          <li><span class="p-num">4</span><span><strong>Anti-replay:</strong> rejeita <code>msg_id</code>/<code>seq</code> repetido só <em>depois</em> da assinatura; usa sequência monotônica por <code>producer_id</code>.</span></li>
          <li><span class="p-num">5</span><span><strong>Política por ativo:</strong> consulta retenção pelo <code>asset_id</code> no cadastro e exige suíte mínima.</span></li>
          <li><span class="p-num">6</span><span><strong>Decifragem e registro:</strong> recupera a DEK, decifra e grava. Falha = <em>fail-closed</em> uniforme + auditoria.</span></li>
        </ol>
      </div>
    </div>
  </details>

  <section aria-label="Ciclo do CLP e comparação de tamanhos">
    <h2>Por que não colocar isso dentro do CLP?</h2>
    <p>O CLP repete um ciclo de controle sem poder atrasar, como um coração. A verificação de assinatura de firmware no boot ou em parada programada é outra operação — distinta da criptografia pacote a pacote durante a operação contínua.</p>
    <b>Conta pesada no gateway (IDMZ): o ciclo segue regular</b>
    <div class="lane" aria-hidden="true"><span class="gear"><b>⚙️</b></span></div>
    <b>Conta pesada dentro do ciclo: risco de engasgar</b>
    <div class="lane slow" aria-hidden="true"><span class="gear"><b>⚙️</b></span></div>
    <p class="mut small">Hipótese ilustrada, ainda sem medição. O estudo precisa confirmá-la em bancada.</p>

    <details class="panel" style="margin-top:12px">
      <summary>Comparativo de tamanhos (padrões NIST vs. MTU Ethernet de 1.500 B)</summary>
      <div class="panel-body">
        <div class="tbl-wrap">
          <table class="sizes">
            <thead>
              <tr>
                <th>Algoritmo</th>
                <th>Chave pública</th>
                <th>Texto cifrado / assinatura</th>
                <th>Proporção vs. MTU (linha tracejada: 1.500 B)</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td><strong>X25519</strong></td>
                <td>32 B</td>
                <td>32 B</td>
                <td class="bar-cell"><div class="bar-track"><div class="bar-fill" style="width:.4%"></div><span class="mtu-line" title="MTU 1.500 B"></span></div></td>
              </tr>
              <tr>
                <td><strong>Ed25519</strong></td>
                <td>32 B</td>
                <td>64 B</td>
                <td class="bar-cell"><div class="bar-track"><div class="bar-fill" style="width:.8%"></div><span class="mtu-line" title="MTU 1.500 B"></span></div></td>
              </tr>
              <tr>
                <td><strong>ML-KEM-768</strong> (FIPS 203)</td>
                <td>1.184 B</td>
                <td>1.088 B</td>
                <td class="bar-cell"><div class="bar-track"><div class="bar-fill" style="width:13.8%"></div><span class="mtu-line" title="MTU 1.500 B"></span></div></td>
              </tr>
              <tr>
                <td><strong>ML-DSA-65</strong> (FIPS 204)</td>
                <td>1.952 B</td>
                <td>3.309 B</td>
                <td class="bar-cell"><div class="bar-track"><div class="bar-fill over" style="width:42.1%"></div><span class="mtu-line" title="MTU 1.500 B"></span></div></td>
              </tr>
              <tr>
                <td><strong>SLH-DSA-128s</strong> (FIPS 205)</td>
                <td>32 B</td>
                <td>7.856 B</td>
                <td class="bar-cell"><div class="bar-track"><div class="bar-fill over" style="width:100%"></div><span class="mtu-line" title="MTU 1.500 B"></span></div></td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="mut small" style="margin-top:8px">Ultrapassar o MTU de 1.500 B gera mais segmentos TCP. O efeito em latência, buffers e enlaces restritos deve ser medido em bancada; o tamanho sozinho não prova estouro de <em>watchdog</em>.</p>
      </div>
    </details>
  </section>

  <section aria-label="Dicionário rápido">
    <h2>Dicionário rápido</h2>
    <div class="cards">
      <div><b>PQC</b><p>Cadeados matemáticos desenhados para resistir também a computadores quânticos (ex.: ML-KEM, ML-DSA e SLH-DSA).</p></div>
      <div><b>Híbrida</b><p>Dois algoritmos juntos (o clássico e o PQC), unidos por combinador padronizado. Enquanto um resistir, a troca de chaves fica protegida.</p></div>
      <div><b>Assinatura dupla</b><p>Lacre com Ed25519 + ML-DSA-65. A central só aceita a mensagem quando ambas as assinaturas conferem.</p></div>
      <div><b>HNDL (colher agora, decifrar depois)</b><p>Copiar hoje o tráfego cifrado e esperar capacidade quântica futura. A captura passiva não dispara alarme; a defesa precisa estar ativa antes.</p></div>
      <div><b>mTLS e <em>data diode</em></b><p>No enlace bidirecional (TLS 1.3 com <code>X25519MLKEM768</code>), o mTLS autentica as pontas antes de gastar CPU verificando assinaturas PQC. Em <em>data diode</em>, a proteção vai no envelope.</p></div>
      <div><b>CBOM</b><p>Inventário criptográfico (formato CycloneDX) por serviço: camada, protocolo, algoritmo, local e rotação de chave, prazo de sigilo, biblioteca e status PQC.</p></div>
    </div>
  </section>

  <footer>
    <p><strong>Limites do estudo:</strong> não cobre detecção de intrusão, proteção de comandos IT → OT, gestão de identidade, resposta a incidentes nem ataques assistidos por IA. Não substitui uma análise de risco segundo a ISA/IEC 62443.</p>
    <p>A arquitetura concentra a mitigação na fronteira OT/IT (níveis 3.5 e 4) e <strong>não afirma que os níveis 0–2 estejam protegidos</strong> contra ameaças internas, comprometimento físico ou exploração de protocolos legados de campo.</p>
    <p>Projeto Fronteira Assimétrica · dezembro de 2026 · Todos os exemplos, chaves e identificadores são fictícios.</p>
  </footer>
</main>

<script>
const $=id=>document.getElementById(id);
const nodes=[...document.querySelectorAll("#stage .node")];
const pipeItems=[...document.querySelectorAll("#pipeline li")];

function setChildren(el,list){
  el.innerHTML="";
  for(let k=0;k<list.length;k++)el.appendChild(list[k]);
}

function pulseBox(id){
  const el=$(id);
  if(!el)return;
  el.classList.remove("pulse");
  void el.offsetWidth;
  el.classList.add("pulse");
}

// Aviso discreto se o SO estiver com reduzir movimento, sem bloquear as animações
if(window.matchMedia&&matchMedia("(prefers-reduced-motion: reduce)").matches){
  document.body.classList.add("os-reduced");
}

// Controle explícito de animações (inicia sempre ligado)
const animBtn=$("animBtn");
let animOn=true;
try{
  if(localStorage.getItem("fa-anim")==="off")animOn=false;
}catch(e){}
function applyAnim(){
  document.body.classList.toggle("no-anim",!animOn);
  animBtn.setAttribute("aria-pressed",String(animOn));
  animBtn.textContent=animOn?"✨ Animações: ON":"⏸ Animações: OFF";
}
applyAnim();
animBtn.onclick=()=>{
  animOn=!animOn;
  try{localStorage.setItem("fa-anim",animOn?"on":"off")}catch(e){}
  applyAnim();
};

// Tema claro/escuro com fallback seguro
const themeBtn=$("themeBtn");
function isDarkActive(){
  const t=document.documentElement.getAttribute("data-theme");
  if(t)return t==="dark";
  return window.matchMedia&&matchMedia("(prefers-color-scheme: dark)").matches;
}
function updateThemeBtn(){
  themeBtn.textContent=isDarkActive()?"☀️ Modo claro":"🌙 Modo escuro";
}
try{
  const saved=localStorage.getItem("fa-theme");
  if(saved==="light"||saved==="dark")document.documentElement.setAttribute("data-theme",saved);
}catch(e){}
updateThemeBtn();
themeBtn.onclick=()=>{
  const next=isDarkActive()?"light":"dark";
  document.documentElement.setAttribute("data-theme",next);
  try{localStorage.setItem("fa-theme",next)}catch(e){}
  updateThemeBtn();
};

const baseStart=h=>[
  {
    n:0,icon:"📄",
    title:"A fábrica gera uma leitura",
    text:"Temperatura, produção, receita. O CLP apenas envia o dado e continua o ciclo de controle.",
    meta:"Níveis 0–2 não executam PQC neste modelo.",
    proc:"Ciclo de controle segue sem carga extra de PQC",
    env:{note:"Dados de processo ainda fora da fronteira OT/IT."}
  },
  {
    n:1,icon:h?"🛡️":"🔒",
    title:"A portaria tranca e lacra a caixa",
    text:h
      ?"Envelope 2.0 com DEK única: troca híbrida X25519 + ML-KEM-768, AES-256-GCM e lacre duplo (Ed25519 + ML-DSA-65)."
      :"Modo clássico ilustrativo: X25519, AES-256-GCM e lacre Ed25519. Adequado hoje, porém vulnerável ao computador quântico.",
    meta:h
      ?"Transporte L3.5 → L4 usa TLS 1.3 com X25519MLKEM768 e mTLS (em data diode, só o envelope viaja)."
      :"Chaves privadas permanecem em TPM/HSM com fila local persistente.",
    env:{note:h?"Envelope 2.0 montado com suíte híbrida e assinatura dupla.":"Referência clássica para comparação didática."}
  }
];

const stories=[
  [
    "✅ Caminho normal",
    h=>[
      ...baseStart(h),
      {
        n:2,icon:h?"🛡️":"🔒",
        title:"A caixa viaja fechada",
        text:"Quem observa o enlace L3.5 → L4 não consegue ler o conteúdo da mensagem.",
        meta:h?"Canal autenticado (mTLS) com troca de chaves híbrida.":"Canal clássico sem componente pós-quântico.",
        env:{note:"header, ciphertext e auth_tag seguem íntegros sob a assinatura."}
      },
      {
        n:3,icon:"📄",
        title:"A central confere e grava",
        text:"Tamanho, esquema, allowlist, assinatura, anti-replay e política mínima conferidos. Mensagem m-1042 registrada.",
        meta:"Em produção, RLS no banco controla acesso — a integridade depende de trilha imutável externa.",
        tone:"good",
        pipe:{done:6},
        env:{hl:{msg_id:"ok",seq:"ok"},note:"Todas as 6 etapas concluídas sem falha."}
      }
    ]
  ],
  [
    "🕵️ Espião paciente (HNDL)",
    h=>[
      ...baseStart(h),
      {
        n:2,icon:h?"🛡️":"🔒",
        title:"Um espião copia a caixa",
        text:"A captura passiva em regra não é detectável e não dispara alarme. Ele não abre hoje, então guarda a cópia.",
        meta:"Por isso não dá para esperar um alerta para reagir: a defesa precisa estar ativa antes.",
        tone:"warn",fx:"copy",
        pipe:{done:0},
        env:{note:"Cópia passiva realizada no enlace externo."}
      },
      {
        n:3,icon:"📄",
        title:"A entrega parece perfeita",
        text:"A central verifica e grava normalmente. Nenhum erro aparece na operação do dia.",
        tone:"good",fx:"copy",
        pipe:{done:6},
        env:{note:"Entrega concluída enquanto a cópia permanece arquivada pelo atacante."}
      },
      h
        ?{
            n:2,icon:"🛡️",
            title:"Anos depois: computador quântico",
            text:"A parte clássica (X25519) cai, mas o ML-KEM-768 segue fechado. O sigilo se mantém enquanto ao menos um dos dois resistir.",
            meta:"Depende de combinador padronizado e chaves sem reuso.",
            tone:"good",fx:"copy-safe",
            env:{hl:{kem_suite:"ok"},note:"Troca híbrida preserva a confidencialidade da cópia antiga."}
          }
        :{
            n:2,icon:"🔓",
            title:"Anos depois: computador quântico",
            text:"A troca de chaves clássica é quebrada e a cópia guardada lá atrás é decifrada. Trocar o algoritmo depois não protege o que já vazou.",
            meta:"Regra de priorização: prazo de sigilo + migração > tempo estimado até a ameaça.",
            tone:"bad",fx:"open",
            env:{hl:{kem_suite:"bad"},note:"Suíte clássica quebrada retrospectivamente."}
          }
    ]
  ],
  [
    "✏️ Adulteração",
    h=>[
      ...baseStart(h),
      {
        n:2,icon:"✏️",
        title:"O atacante altera a caixa",
        text:"No trajeto, ele troca o campo asset_id (asset-001 → asset-999) tentando mudar a origem ou a regra de retenção.",
        tone:"bad",
        env:{assetId:"asset-999",hl:{asset_id:"bad"},note:"Campo asset_id adulterado em trânsito (fora do que foi assinado)."}
      },
      {
        n:3,icon:"⛔",
        title:"O lacre não confere: rejeitada",
        text:h
          ?"O cabeçalho está na assinatura e vinculado como AAD. A verificação dupla (Ed25519 + ML-DSA-65) barra a alteração no passo 3, antes do cache anti-replay."
          :"Hoje o lacre clássico detecta a troca. Porém, um computador quântico futuro poderia falsificar assinaturas clássicas.",
        meta:"Falha tratada de forma uniforme (fail-closed) e registrada na auditoria.",
        tone:"good",
        pipe:{done:2,fail:3},
        env:{assetId:"asset-999",hl:{asset_id:"bad"},note:"Rejeitada no passo 3: não chega a consultar retenção nem tocar no anti-replay."}
      },
      {
        n:1,icon:"📄",
        title:"A original segue pela fila local",
        text:"O gateway mantém fila local persistente. O erro fica isolado na fronteira e a fábrica não para.",
        tone:"good",
        proc:"Sem impacto na malha de controle; reenvio tratado na borda",
        env:{assetId:"asset-001",hl:{asset_id:"ok"},note:"Mensagem original preservada na fila local do gateway."}
      }
    ]
  ],
  [
    "🔁 Repetição",
    h=>[
      ...baseStart(h),
      {
        n:2,icon:"📋",
        title:"O atacante grava a mensagem m-1042",
        text:"Ela é legítima, está lacrada e dentro da política mínima.",
        tone:"warn",fx:"copy",
        env:{hl:{msg_id:"warn",seq:"warn"},note:"Mensagem válida copiada no enlace."}
      },
      {
        n:3,icon:"📄",
        title:"Primeira entrega aceita",
        text:"A mensagem m-1042 (seq: 1042) passa pelos 6 passos e é registrada.",
        tone:"good",fx:"copy",
        pipe:{done:6},
        env:{hl:{msg_id:"ok",seq:"ok"},note:"seq 1042 registrada para producer_id gw-a."}
      },
      {
        n:2,icon:"🔁",
        title:"Ele envia a mesma mensagem outra vez",
        text:"A intenção é duplicar o registro na central usando um pacote já assinado.",
        tone:"bad",fx:"copy",
        env:{hl:{msg_id:"bad",seq:"bad"},note:"Tentativa de reenvio com o mesmo msg_id e seq."}
      },
      {
        n:3,icon:"⛔",
        title:"A m-1042 já chegou: descartada",
        text:"O controle anti-replay (executado só depois da assinatura) rejeita seq/msg_id repetido. Isso funciona com ou sem PQC.",
        meta:"Sequência monotônica por producer_id evita perder telemetria legítima após quedas longas de WAN.",
        tone:"good",fx:"copy",
        pipe:{done:3,fail:4},
        env:{hl:{msg_id:"bad",seq:"bad"},note:"Descartada no passo 4. Como o passo 3 vem antes, invasores sem chave não envenenam o cache."}
      }
    ]
  ],
  [
    "⬇️ Rebaixamento",
    h=>[
      {
        n:2,icon:"📜",
        title:"O atacante envia uma falsa regra",
        text:"“Usem só o cadeado antigo.” Ele tenta forçar o retorno a algoritmos clássicos que poderá quebrar no futuro.",
        tone:"bad",
        env:{note:"Tentativa de downgrade remoto de suíte."}
      },
      h
        ?{
            n:1,icon:"⛔",
            title:"A portaria recusa (fail-closed)",
            text:"A política é assinada, versionada, anti-rollback e exige aprovação de duas pessoas. O piso mínimo não é reduzido remotamente.",
            meta:"O evento é auditado na fronteira.",
            tone:"good",
            env:{hl:{kem_suite:"ok"},note:"Piso mínimo preservado no gateway e no consumidor."}
          }
        :{
            n:1,icon:"⚠️",
            title:"Sem piso mínimo, a regra é aceita",
            text:"Neste cenário sem defesa anti-rollback, o gateway obedece e desativa a proteção pós-quântica.",
            tone:"bad",
            env:{hl:{kem_suite:"bad"},note:"Configuração reduzida silenciosamente para modo clássico."}
          },
      {
        n:3,icon:h?"🛡️":"🔒",
        title:h?"Tudo continua híbrido":"Dados seguem só com proteção antiga",
        text:h
          ?"O ataque não alterou nada. Mensagens abaixo do piso seriam rejeitadas na triagem e na política por ativo."
          :"A central segue recebendo os pacotes, mas quem estiver copiando o enlace ganha vantagem futura.",
        tone:h?"good":"warn",
        fx:h?"none":"exposed",
        pipe:h?{done:2}:undefined,
        env:{hl:{kem_suite:h?"ok":"bad"},note:h?"Política mínima mantida em ponta a ponta.":"Exposição futura ampliada pelo downgrade."}
      }
    ]
  ],
  [
    "🔄 Rotação de chave",
    h=>[
      {
        n:3,icon:"📄",
        title:"Registro salvo no nível 4",
        text:"A mensagem m-1042 já está armazenada sob recipient_key_id = kem-consumer-01.",
        meta:"header, ciphertext e auth_tag estão protegidos pela assinatura do gateway.",
        env:{recipient:"kem-consumer-01",note:"Estado antes da rotação de chave de encapsulamento."}
      },
      {
        n:3,icon:"🔑",
        title:"Rotação troca só o key_block",
        text:"Sob autenticação do KMS/HSM, apenas o key_block é reencapsulado para kem-consumer-02. Conteúdo e assinatura permanecem intactos.",
        meta:"Sem necessidade de re-assinar na origem; a troca é registrada na trilha imutável externa.",
        tone:"good",
        env:{recipient:"kem-consumer-02",hl:{key_block:"ok"},note:"Apenas o key_block mudou. A assinatura original do gateway continua válida."}
      },
      {
        n:3,icon:"📦",
        title:"Rotação em lote para dados frios",
        text:"O processo também alcança registros antigos nunca acessados. Atenção: cópias já capturadas no passado não ganham proteção retroativa.",
        tone:"warn",
        fx:"retro",
        env:{recipient:"kem-consumer-02",hl:{key_block:"ok"},note:"Rotação cobre apenas cópias armazenadas sob controle no nível 4."}
      }
    ]
  ]
];

let h=true,s=0,i=0,timer=null,lastJson="",lastLoot="",lastProc="";
const STEP_MS=4200;

function steps(){return stories[s][1](h)}

function buildEnvelopeData(env){
  const e=env||{};
  return {
    header:{
      schema_version:"2.0",
      content_alg:"AES-256-GCM",
      producer_id:"gw-a",
      sig_key_id:"sig-gw-a-01",
      asset_id:e.assetId||"asset-001",
      msg_id:"m-1042",
      seq:1042,
      ts_utc:"2027-01-15T14:22:00Z",
      nonce:"<base64>"
    },
    ciphertext:"<base64>",
    auth_tag:"<base64>",
    signature:"<base64>",
    key_block:{
      kem_suite:h?"HYBRID-X25519-MLKEM768":"CLASSICAL-X25519",
      recipient_key_id:e.recipient||"kem-consumer-01",
      kem_ciphertext:"<base64>",
      wrap_nonce:"<base64>",
      wrapped_dek:"<base64>"
    }
  };
}

function renderEnvelope(env){
  const e=env||{};
  const data=buildEnvelopeData(e);
  lastJson=JSON.stringify(data,null,2);
  const hl=e.hl||{};
  const pre=$("envJson");
  const lines=[];
  const push=(txt,cls)=>{
    const sp=document.createElement("span");
    sp.className="j-line"+(cls?" "+cls:"");
    sp.textContent=txt;
    lines.push(sp);
  };
  const hlClass=key=>hl[key]?("j-"+hl[key]):"";
  const kbHl=hl.key_block?(" j-"+hl.key_block):"";

  push("{","");
  push('  "header": {',"j-sig");
  push('    "schema_version": "2.0",',"j-sig");
  push('    "content_alg": "AES-256-GCM",',"j-sig");
  push('    "producer_id": "gw-a",',"j-sig");
  push('    "sig_key_id": "sig-gw-a-01",',"j-sig");
  push('    "asset_id": "'+data.header.asset_id+'",',"j-sig "+hlClass("asset_id"));
  push('    "msg_id": "'+data.header.msg_id+'",',"j-sig "+hlClass("msg_id"));
  push('    "seq": '+data.header.seq+',',"j-sig "+hlClass("seq"));
  push('    "ts_utc": "'+data.header.ts_utc+'",',"j-sig");
  push('    "nonce": "<base64>"',"j-sig");
  push('  },',"j-sig");
  push('  "ciphertext": "<base64>",',"j-sig");
  push('  "auth_tag": "<base64>",',"j-sig");
  push('  "signature": "<base64>",',"");
  push('  "key_block": {',"j-kb"+kbHl);
  push('    "kem_suite": "'+data.key_block.kem_suite+'",',"j-kb"+(hl.key_block?kbHl:(" "+hlClass("kem_suite"))));
  push('    "recipient_key_id": "'+data.key_block.recipient_key_id+'",',"j-kb"+kbHl);
  push('    "kem_ciphertext": "<base64>",',"j-kb"+kbHl);
  push('    "wrap_nonce": "<base64>",',"j-kb"+kbHl);
  push('    "wrapped_dek": "<base64>"',"j-kb"+kbHl);
  push('  }',"j-kb"+kbHl);
  push("}","");

  setChildren(pre,lines);
  $("envNote").textContent=e.note||"";
}

function renderPipeline(pipe){
  pipeItems.forEach((li,idx)=>{
    const step=idx+1;
    li.className="";
    if(!pipe)return;
    if(pipe.done&&step<=pipe.done)li.classList.add("done");
    if(pipe.fail===step){li.classList.remove("done");li.classList.add("fail")}
  });
}

function place(n){
  if(!nodes[n])return;
  const a=nodes[n].getBoundingClientRect();
  const b=$("stage").getBoundingClientRect();
  if(!b.width)return;
  const m=window.matchMedia&&matchMedia("(max-width:640px)").matches;
  $("pk").style.left=(m?24:(a.left-b.left+a.width/2))+"px";
  $("pk").style.top=(m?(a.top-b.top+a.height/2):28)+"px";
}

function renderLoot(fx){
  if(fx==="open")return "🔓📄 Cópia decifrada: segredo exposto";
  if(fx==="copy-safe")return "📦🛡️ Cópia guardada, mas ML-KEM segue fechado";
  if(fx==="copy")return (h?"📦🛡️":"📦🔒")+" 1 cópia guardada";
  if(fx==="exposed")return "⚠️ Tráfego exposto a quem estiver copiando";
  if(fx==="retro")return "ℹ️ Cópia antiga não ganha proteção retroativa";
  return "vazio";
}

function restartAutoBar(){
  const ab=$("autoBar");
  ab.classList.remove("running");
  void ab.offsetWidth;
  if(timer)ab.classList.add("running");
}

function render(){
  const all=steps();
  const st=all[i];
  const tone=st.tone||"";

  nodes.forEach((e,k)=>{
    e.className="node";
    e.removeAttribute("aria-current");
    if(k===st.n){
      e.classList.add("on");
      e.setAttribute("aria-current","step");
      if(tone==="bad"||tone==="good"||tone==="warn"){
        void e.offsetWidth;
        e.classList.add(tone);
      }
    }
  });

  $("pkIcon").textContent=st.icon;
  const p=$("pk");
  p.classList.remove("pop");
  void p.offsetWidth;
  p.classList.add("pop");
  place(st.n);

  $("net").textContent=(s!==0&&s!==5&&st.n===2)?"🦹":"🌐";

  const t=document.createElement("strong");
  t.textContent=(i+1)+"/"+all.length+" · "+st.title;
  const d=document.createElement("p");
  d.textContent=st.text;
  const parts=[t,d];
  if(st.meta){
    const m=document.createElement("p");
    m.className="say-meta";
    m.textContent=st.meta;
    parts.push(m);
  }
  const say=$("say");
  say.className=tone;
  void say.offsetWidth;
  say.classList.add("enter");
  setChildren(say,parts);

  const lootTxt=renderLoot(st.fx);
  $("loot").textContent=lootTxt;
  if(lootTxt!==lastLoot){pulseBox("lootBox");lastLoot=lootTxt}

  const procTxt=st.proc||"Operando normalmente (isolado da fronteira)";
  $("proc").textContent=procTxt;
  if(procTxt!==lastProc){pulseBox("procBox");lastProc=procTxt}

  const prog=$("prog");
  prog.setAttribute("aria-valuemax",String(all.length));
  prog.setAttribute("aria-valuenow",String(i+1));
  $("progBar").style.width=((i+1)/all.length*100)+"%";

  renderEnvelope(st.env);
  renderPipeline(st.pipe);
  if(timer)restartAutoBar();
}

function stop(){
  clearInterval(timer);
  timer=null;
  $("autoBar").classList.remove("running");
  $("play").textContent="▶ Reproduzir";
}
function go(d){
  i=Math.max(0,Math.min(steps().length-1,i+d));
  render();
}
function play(){
  if(timer)return stop();
  if(i===steps().length-1){i=0;render()}
  $("play").textContent="⏸ Pausar";
  timer=setInterval(()=>{
    if(i>=steps().length-1){stop();return}
    go(1);
    if(i===steps().length-1)stop();
  },STEP_MS);
  restartAutoBar();
}
function reset(){
  stop();
  i=0;
  [...$("menu").children].forEach((b,k)=>b.setAttribute("aria-pressed",String(k===s)));
  $("mC").setAttribute("aria-pressed",String(!h));
  $("mH").setAttribute("aria-pressed",String(h));
  render();
}

stories.forEach(([name],k)=>{
  const b=document.createElement("button");
  b.type="button";
  b.textContent=name;
  b.onclick=()=>{s=k;reset();play()};
  $("menu").appendChild(b);
});

$("mC").onclick=()=>{h=false;reset()};
$("mH").onclick=()=>{h=true;reset()};
$("play").onclick=play;
$("next").onclick=()=>{stop();go(1)};
$("back").onclick=()=>{stop();go(-1)};
$("restart").onclick=reset;

$("copyJson").onclick=async()=>{
  const btn=$("copyJson");
  const ok=()=>{btn.textContent="Copiado!";setTimeout(()=>{btn.textContent="Copiar JSON"},1800)};
  try{
    await navigator.clipboard.writeText(lastJson);
    ok();
  }catch(e){
    const ta=document.createElement("textarea");
    ta.value=lastJson;
    ta.style.position="fixed";ta.style.opacity="0";
    document.body.appendChild(ta);ta.select();
    try{document.execCommand("copy");ok()}catch(err){btn.textContent="Selecione e copie"}
    ta.remove();
  }
};

window.addEventListener("keydown",e=>{
  const tag=e.target&&e.target.tagName;
  if(e.key==="ArrowRight"&&tag!=="INPUT"&&tag!=="TEXTAREA"&&tag!=="SELECT"){stop();go(1)}
  else if(e.key==="ArrowLeft"&&tag!=="INPUT"&&tag!=="TEXTAREA"&&tag!=="SELECT"){stop();go(-1)}
  else if(e.key===" "&&!["BUTTON","SUMMARY","A","INPUT","TEXTAREA","SELECT"].includes(tag)){
    e.preventDefault();play();
  }
});

if(typeof ResizeObserver!=="undefined"){
  new ResizeObserver(()=>place(steps()[i].n)).observe($("stage"));
}
window.addEventListener("resize",()=>place(steps()[i].n));
window.addEventListener("load",()=>place(steps()[i].n));
reset();
</script>
</body>
</html>