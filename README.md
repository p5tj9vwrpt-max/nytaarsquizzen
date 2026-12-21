# nytaarsquizzen
Nu bliver det festligt
<!DOCTYPE html>
<html lang="da">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Nytårstale-quizzen</title>
<style>
  :root { --bg: linear-gradient(160deg, #0b1030 0%, #1a1450 55%, #2a1846 100%); --card: rgba(20,22,60,.82); --ink:#fbf7e9; --muted:#b9b5d6; --accent:#f5c542; --line:#3b3c7a; --ok:#5fd39a; --bad:#ff7a7a; --on:#1b1640; color-scheme: dark; }
  * { box-sizing: border-box; }
  body { margin:0; font-family: system-ui, -apple-system, "Segoe UI", sans-serif; background:var(--bg); color:var(--ink); padding: env(safe-area-inset-top,0px) 16px env(safe-area-inset-bottom,0px); }
  main { max-width: 860px; margin: 0 auto; padding: 24px 0 48px; }
  h1 { margin:0 0 4px; font-size: 2rem; background: linear-gradient(90deg, #f5c542, #ff8fb1, #8fd3ff, #f5c542); -webkit-background-clip: text; background-clip: text; color: transparent; }
  body { min-height: 100vh; }
  body::before { content:""; position:fixed; inset:0; pointer-events:none; z-index:-1;
    background-image: radial-gradient(circle, rgba(245,197,66,.55) 1.5px, transparent 2px), radial-gradient(circle, rgba(255,255,255,.6) 1px, transparent 1.5px), radial-gradient(circle, rgba(255,143,177,.45) 1.5px, transparent 2px);
    background-size: 120px 120px, 70px 70px, 170px 170px; }
  .card { box-shadow: 0 8px 30px rgba(0,0,0,.35), inset 0 0 0 1px rgba(245,197,66,.12); }
  h2 { font-size:1rem; margin:0 0 12px; }
  .sub { color:var(--muted); margin:0 0 16px; font-size:.9rem; }
  .card { background:var(--card); border:1px solid var(--line); border-radius:12px; padding:16px; margin-bottom:20px; }
  .top { display:flex; gap:12px; flex-wrap:wrap; align-items:center; justify-content:space-between; margin-bottom:16px; }
  .balance { background:var(--card); border:1px solid var(--line); border-radius:12px; padding:12px 16px; display:flex; gap:16px; align-items:center; }
  .balance strong { font-size:1.2rem; }
  .nav { display:flex; gap:8px; margin-bottom:20px; }
  .nav a { flex:1; text-align:center; padding:10px; border-radius:8px; border:1px solid var(--line); color:var(--ink); text-decoration:none; }
  .nav a.on { background:var(--accent); color:var(--on); border-color:var(--accent); font-weight:600; }
  input.name, input.stake, .stake-single { padding:8px; border-radius:8px; border:1px solid var(--line); background:var(--bg); color:var(--ink); font:inherit; }
  input.stake { width:90px; }
  .grid { display:grid; grid-template-columns: 1fr; gap:20px; }
  @media (min-width: 720px) { .grid { grid-template-columns: 1.4fr 1fr; } }
  .bet { display:flex; justify-content:space-between; align-items:center; gap:12px; width:100%; text-align:left; background:transparent; color:var(--ink); border:1px solid var(--line); border-radius:8px; padding:9px 12px; margin-bottom:6px; cursor:pointer; font: inherit; font-size:.92rem; }
  .bet:hover { border-color:var(--accent); }
  .bet.on { border-color:var(--accent); background: color-mix(in srgb, var(--accent) 12%, transparent); }
  .odds { font-weight:600; color:var(--accent); white-space:nowrap; }
  details.cat { margin-bottom:8px; }
  details.cat > summary { cursor:pointer; list-style:none; font-size:.85rem; text-transform:uppercase; letter-spacing:.05em; color:var(--muted); margin:12px 0 8px; padding:6px 0; user-select:none; }
  details.cat > summary::-webkit-details-marker { display:none; }
  details.cat > summary::before { content:"\25B8"; display:inline-block; margin-right:8px; transition: transform .15s; }
  details.cat[open] > summary::before { transform: rotate(90deg); }
  .count { font-weight:400; }
  .mode { display:flex; gap:8px; margin-bottom:12px; }
  .mode button { flex:1; padding:8px; border-radius:8px; border:1px solid var(--line); background:transparent; color:var(--ink); cursor:pointer; font:inherit; }
  .mode button.on { background:var(--accent); color:var(--on); border-color:var(--accent); font-weight:600; }
  .slip-row { display:flex; justify-content:space-between; align-items:center; gap:8px; padding:8px 0; border-bottom:1px solid var(--line); font-size:.9rem; }
  .stake-single { width:100%; margin-top:8px; }
  .summary div { display:flex; justify-content:space-between; margin:4px 0; font-size:.95rem; }
  button.primary { width:100%; margin-top:14px; padding:12px; border:0; border-radius:8px; background:var(--accent); color:var(--on); font:inherit; font-weight:600; cursor:pointer; }
  button.primary:disabled { opacity:.4; cursor:not-allowed; }
  button.ghost { background:transparent; border:1px solid var(--line); color:var(--ink); padding:7px 12px; border-radius:6px; cursor:pointer; font:inherit; }
  button.mark { padding:6px 12px; border-radius:6px; border:1px solid var(--line); background:transparent; color:var(--ink); cursor:pointer; font:inherit; min-width:70px; }
  button.mark.yes { background:var(--ok); border-color:var(--ok); color:#fff; }
  button.mark.no { background:var(--bad); border-color:var(--bad); color:#fff; }
  .msg { margin-top:10px; font-size:.9rem; min-height:1.2em; color:var(--muted); }
  .list .row { display:flex; justify-content:space-between; gap:8px; padding:6px 0; border-bottom:1px solid var(--line); font-size:.9rem; }
  .won { color:var(--ok); font-weight:600; } .lost { color:var(--bad); } .open { color:var(--muted); }
  .ctr { display:flex; justify-content:space-between; align-items:center; padding:6px 0; border-bottom:1px solid var(--line); font-size:.92rem; }
  .ctr .n { min-width:36px; text-align:center; font-weight:600; font-size:1.05rem; }
  .row-res { display:flex; justify-content:space-between; align-items:center; gap:8px; padding:7px 0; border-bottom:1px solid var(--line); font-size:.92rem; }
  .row-res .btns { display:flex; gap:6px; }
  [hidden] { display:none !important; }
</style>
</head>
<body>
<main>
  <h1>✨ Nytårstale-quizzen 🎆</h1>
  <p class="sub">Legepenge. Alle starter med 100 kr. Gem dine væddemål her, og markér under talen, hvad der bliver sagt.</p>

  <div class="top">
    <div class="balance"><span>Din saldo</span><strong id="balance">–</strong></div>
    <div><button class="ghost" id="resetTop">Nulstil</button></div>
  </div>

  <nav class="nav">
    <a href="#bet" id="tabBet" class="on">1. Væddemål</a>
    <a href="#svar" id="tabSvar">2. Svar under talen</a>
  </nav>

  <!-- ===== VIEW: VÆDDEMÅL ===== -->
  <section id="viewBet">
    <div class="grid">
      <section class="card">
        <h2>Vælg bets</h2>
        <div id="bets"></div>
      </section>
      <section class="card">
        <h2>Din kupon</h2>
        <div class="mode">
          <button id="modeSingle" class="on">Enkelt</button>
          <button id="modeCombo">Kombination</button>
        </div>
        <div id="slip"></div>
        <div class="summary" id="summary"></div>
        <button class="primary" id="place" disabled>Placer væddemål</button>
        <div class="msg" id="msg"></div>
        <h2 style="margin-top:20px">Dine væddemål</h2>
        <div class="list" id="history">Ingen væddemål endnu.</div>
      </section>
    </div>
  </section>

  <!-- ===== VIEW: SVAR ===== -->
  <section id="viewSvar" hidden>
    <section class="card">
      <h2>Tæl med under talen</h2>
      <p class="sub">Tryk + hver gang ordet bliver sagt. Over/under afgøres, når talen er slut.</p>
      <div id="counters"></div>
    </section>
    <section class="card">
      <h2>Ord og påklædning</h2>
      <p class="sub">Tryk "Sagt" på et ord, når det bliver sagt. Påklædning markerer du med Ja eller Nej.</p>
      <div id="answers"><p class="sub">Du har ingen væddemål endnu. Placér nogle på fanen "Væddemål".</p></div>
    </section>
    <section class="card">
      <h2>Talen er slut</h2>
      <p class="sub">Når talen er slut, bliver ord der ikke er sagt sat til nej, og over/under afgøres ud fra tællerne.</p>
      <button class="primary" id="endBtn">Talen er slut</button>
      <button class="ghost" id="reopenBtn" style="margin-top:10px" hidden>Genåbn</button>
      <button class="ghost" id="resetBtn" style="margin-top:10px">Nulstil alt</button>
      <div class="msg" id="svarMsg"></div>
    </section>
  </section>
</main>

<script>
const START = 100;
const KEY = "nytaar-quiz-selv-v1";

const SPEECH = [
["Dronning Mary",1.03],["Færøerne",1.03],["Grønland",1.03],
["Folk/-et",1.05],["Krig/-en",1.05],["Verden",1.05],
["Europa",1.10],["Forsvaret",1.10],["Glæde/-r",1.10],["Kronprinsen",1.10],["Udsendte",1.10],
["Børn",1.25],["Beredskabet",1.25],["Fred/-en",1.25],["Isabella",1.25],["Politi/-et",1.25],["Stolt/-e",1.25],["Taknemmelig/-hed",1.25],["Ukraine",1.25],["Unge",1.25],
["2026",1.40],["Nytårsaften",1.40],["Soldater",1.40],
["Royal Run",1.50],["Australien",1.50],["Nytårshilsen",1.50],["2027",1.50],["Arbejde/-t",1.50],["Frihed/-en",1.50],["Håb/-et",1.50],["Nærmeste",1.50],["Sikkerhed",1.50],["Sydslesvig",1.50],["Særlig/-t",1.50],["Uro/-en",1.50],["Kongeriget Danmark",1.50],
["Christian",1.75],["Zelenskyj",1.75],["Dronning Margrethe",1.75],["Forpligtet",1.75],["Fællesskab/-et",1.75],["Generationer",1.75],["Mindretal",1.75],
["NATO",1.85],["Rigsfællesskab/-et",1.85],["Ansvar",1.85],["Forskellige",1.85],["Klima/-et",1.85],["Sommer/-en",1.85],["Traditioner",1.85],["Arktis/-ke",1.85],
["Prins Joachim",2.00],["Ungdommen",2.00],["Forbundne",2.00],["Kærlighed",2.00],["Mellemøsten",2.00],["Mor",2.00],["Prinsesse Marie",2.00],["Tillid/-en",2.00],["Kunstig intelligens",2.00],["Håndværk",2.00],
["Baltikum/De baltiske lande",2.50],["Norden",2.50],["Norge",2.50],["Allierede",2.50],["Befolkning/-en",2.50],["Dagligdag/-en",2.50],["Forventning/-er",2.50],["Frankrig",2.50],["Frivillig/-e",2.50],["Fødselsdag/-e",2.50],["Jord/-en",2.50],["Muligheder",2.50],["Naturen/-s",2.50],["Omsorg",2.50],["Opgaver",2.50],["Respekt",2.50],["Student/-er",2.50],["Hybridkrig",2.50],["Letland",2.50],["Josephine",2.50],["Vincent",2.50],["Medmenneskelighed/-en",2.50],
["Skole/-r",3.00],["Far",3.00],["Løjtnantsuddannelse",3.00],["Dannebrog",3.00],["Gensyn/-et",3.00],["Gæstfrihed",3.00],["Samarbejde",3.00],["EU",3.00],["Israel",3.00],["Konflikt/-en",3.00],["Medmennesker",3.00],["Nordatlanten",3.00],["Nytårsønsker",3.00],["Opmærksomhed/-en",3.00],["Samhørighed/-en",3.00],["Værnepligt",3.00],["Ældre",3.00],["Drone/-r",3.00],["Stolthed",3.00],["Trusler/Truslen",3.00],["Harald",3.00],["Estland",3.00],["Litauen",3.00],["Urolig/-e",3.00],["Teknologi/-en",3.00],["Demokrati/-et",3.00],
["AI",4.00],["Kultur/-en",4.00],["Cyberangreb",4.00],["Forsvarssystem",4.00],["Konfirmation",4.00],["Fredsaftale",4.00],["Trivsel",4.00],["Historie/-r",4.00],["Højtiden",4.00],["Venner",4.00],["Sygdom",4.00],["Danske værdier",4.00],["Hjemmeberedskab",4.00],["Hjerte/-t",4.00],["Afstand",4.00],["Nabo/-er",4.00],["Siriuspatruljen",4.00],["Minder",4.00],["Pårørende",4.00],["Tryghed/-en",4.00],["Alvor/-en",4.00],["Atleter",4.00],["Civil/-e",4.00],["Ensom/-hed",4.00],["Global/-e",4.00],["Grænse/-n",4.00],["Jul/-en",4.00],["Klimaforandringer/-ne",4.00],["Kongeskibet",4.00],["Livgarde/-n",4.00],["Medfølelse",4.00],["Skærm/-en",4.00],["Støtte",4.00],["Sundhedspersonale/-t",4.00],["Terror/-en",4.00],["Udsatte",4.00],["Odense",4.00],["Finland",4.00],["Vietnam",4.00],["Valdemar",4.00],["Ufred",4.00],
["Statsministeren",5.00],["Dronningen",5.00],["Rigshospitalet/Riget",5.00],["Antisemitisme/-n",5.00],["Cybersikkerhed",5.00],["Foreningsliv/-et",5.00],["Optimisme/-n",5.00],["Uddannelse",5.00],["Udvikle/-t",5.00],["Forskelligheder",5.00],["Jøder/jødisk",5.00],["Kongehuset",5.00],["Krise/-n",5.00],["Mangfoldig/-hed",5.00],["Miljø/-et",5.00],["Mistrives",5.00],["Mistrivsel",5.00],["Tilbageblik",5.00],["USA",5.00],["Økonomi/-en",5.00],["Flygtninge",5.00],["Nærvær",5.00],["Kriminel/-le",5.00],["Udlændinge",5.00],
["Sociale Medier",6.00],["Teenager/-e",7.50],["Online",9.00]
];

// Over/under: subj = tæller-nøgle, dir = over/under, thr = grænse (fx 5.5)
const OU = [
{ text:"DANMARK/-S nævnes over 5,5 gange", subj:"DANMARK", dir:"over", thr:5.5, odds:1.72 },
{ text:"DANMARK/-S nævnes under 5,5 gange", subj:"DANMARK", dir:"under", thr:5.5, odds:2.00 },
{ text:"DANMARK/-S nævnes over 6,5 gange", subj:"DANMARK", dir:"over", thr:6.5, odds:2.10 },
{ text:"DANMARK/-S nævnes under 6,5 gange", subj:"DANMARK", dir:"under", thr:6.5, odds:1.65 },
{ text:"MARY nævnes over 4,5 gange", subj:"MARY", dir:"over", thr:4.5, odds:1.65 },
{ text:"MARY nævnes under 4,5 gange", subj:"MARY", dir:"under", thr:4.5, odds:2.10 },
{ text:"MARY nævnes over 5,5 gange", subj:"MARY", dir:"over", thr:5.5, odds:2.05 },
{ text:"MARY nævnes under 5,5 gange", subj:"MARY", dir:"under", thr:5.5, odds:1.67 },
{ text:"TAK/-KE nævnes over 4,5 gange", subj:"TAK/-KE", dir:"over", thr:4.5, odds:1.90 },
{ text:"TAK/-KE nævnes under 4,5 gange", subj:"TAK/-KE", dir:"under", thr:4.5, odds:1.80 },
{ text:"GRØNLAND/-S nævnes over 3,5 gange", subj:"GRØNLAND/-S", dir:"over", thr:3.5, odds:1.65 },
{ text:"GRØNLAND/-S nævnes under 3,5 gange", subj:"GRØNLAND/-S", dir:"under", thr:3.5, odds:2.10 },
{ text:"VERDEN nævnes over 2,5 gange", subj:"VERDEN", dir:"over", thr:2.5, odds:1.85 },
{ text:"VERDEN nævnes under 2,5 gange", subj:"VERDEN", dir:"under", thr:2.5, odds:1.85 },
{ text:"EUROPA nævnes over 2,5 gange", subj:"EUROPA", dir:"over", thr:2.5, odds:2.40 },
{ text:"EUROPA nævnes under 2,5 gange", subj:"EUROPA", dir:"under", thr:2.5, odds:1.50 },
{ text:"FAMILIE/-R nævnes over 2,5 gange", subj:"FAMILIE/-R", dir:"over", thr:2.5, odds:1.95 },
{ text:"FAMILIE/-R nævnes under 2,5 gange", subj:"FAMILIE/-R", dir:"under", thr:2.5, odds:1.75 },
{ text:"FÆRØERNE nævnes over 1,5 gange", subj:"FÆRØERNE", dir:"over", thr:1.5, odds:1.72 },
{ text:"FÆRØERNE nævnes under 1,5 gange", subj:"FÆRØERNE", dir:"under", thr:1.5, odds:2.00 },
{ text:"KRONPRINSEN nævnes over 1,5 gange", subj:"KRONPRINSEN", dir:"over", thr:1.5, odds:2.10 },
{ text:"KRONPRINSEN nævnes under 1,5 gange", subj:"KRONPRINSEN", dir:"under", thr:1.5, odds:1.65 },
{ text:"NYTÅRSHILSEN nævnes over 0,5 gange", subj:"NYTÅRSHILSEN", dir:"over", thr:0.5, odds:1.45 },
{ text:"NYTÅRSHILSEN nævnes under 0,5 gange", subj:"NYTÅRSHILSEN", dir:"under", thr:0.5, odds:2.55 }
];
const COUNTERS = [...new Set(OU.map(o => o.subj))];

const CLOTH = [
["Bærer uniform eller militær-lignende jakke",2.6],["Bærer ordensbånd eller medaljer",2.2],["Bærer mørkt jakkesæt med slips",1.7],
["Bærer briller",1.50],["Bærer lyst jakkesæt",5.0],["Bærer smoking med butterfly",4.5]
];

const BETS = [
  ...SPEECH.map(([w,o],i) => ({ id:"t"+i, cat:"Tale", text:'Siger "'+w+'"', odds:o, kind:"word" })),
  ...OU.map((o,i) => ({ id:"o"+i, cat:"Over/Under", text:o.text, odds:o.odds, kind:"ou", ou:o })),
  ...CLOTH.map(([t,o],i) => ({ id:"p"+i, cat:"Påklædning", text:t, odds:o, kind:"cloth" }))
];
const BY_ID = Object.fromEntries(BETS.map(b => [b.id, b]));

// ---------- Storage ----------
function load() {
  try { const d = JSON.parse(localStorage.getItem(KEY)); if (d) return d; } catch (e) {}
  return { name:"", slips:[], res:{}, counts:{}, ended:false };
}
let S = load();
function save() { try { localStorage.setItem(KEY, JSON.stringify(S)); } catch (e) {} }

// ---------- Logik ----------
function getRes(id) {
  const b = BY_ID[id];
  if (b.kind === "ou") {
    if (!S.ended) return undefined;
    const c = S.counts[b.ou.subj] || 0;
    return b.ou.dir === "over" ? c > b.ou.thr : c < b.ou.thr;
  }
  if (S.res[id] !== undefined) return S.res[id];
  if (S.ended) return false;
  return undefined;
}
function slipStatus(s) {
  const vals = s.bets.map(getRes);
  if (vals.some(v => v === false)) return "tabt";
  if (vals.some(v => v === undefined)) return "åben";
  return "vundet";
}
function balance() {
  let b = START;
  for (const s of S.slips) {
    b -= s.stake;
    if (slipStatus(s) === "vundet") b += s.stake * s.odds;
  }
  return b;
}
const fmt = n => n.toLocaleString("da-DK", { maximumFractionDigits: 2 }) + " kr";
const esc = s => String(s).replace(/[&<>"']/g, c => ({ "&":"&amp;", "<":"&lt;", ">":"&gt;", '"':"&quot;", "'":"&#39;" }[c]));
const $ = id => document.getElementById(id);

// ---------- Væddemål-visning ----------
let mode = "single";
let slip = {};
let comboStake = 50;
const openCats = {};

function renderBets() {
  const cats = [...new Set(BETS.map(b => b.cat))];
  $("bets").innerHTML = cats.map(c => {
    const items = BETS.filter(b => b.cat === c).map(b => `
      <button class="bet ${slip[b.id] !== undefined ? "on" : ""}" data-id="${b.id}">
        <span>${esc(b.text)}</span><span class="odds">${b.odds.toFixed(2)}</span>
      </button>`).join("");
    return `<details class="cat" data-cat="${esc(c)}" ${openCats[c] ? "open" : ""}><summary>${esc(c)} <span class="count">(${BETS.filter(b => b.cat === c).length})</span></summary>${items}</details>`;
  }).join("");
  document.querySelectorAll(".bet").forEach(el => el.onclick = () => toggle(el.dataset.id));
  document.querySelectorAll("details.cat").forEach(d => d.addEventListener("toggle", () => { openCats[d.dataset.cat] = d.open; }));
}
function toggle(id) {
  if (slip[id] !== undefined) delete slip[id];
  else slip[id] = mode === "single" ? 10 : 1;
  renderBets(); renderSlip();
}
function renderSlip() {
  const ids = Object.keys(slip);
  if (!ids.length) { $("slip").innerHTML = `<p class="sub">Vælg mindst ét bet.</p>`; renderSummary(); return; }
  if (mode === "single") {
    $("slip").innerHTML = ids.map(id => {
      const b = BY_ID[id];
      return `<div class="slip-row"><span>${esc(b.text)} <em style="color:var(--muted)">@${b.odds.toFixed(2)}</em></span>
        <input class="stake" type="number" min="1" step="1" value="${slip[id]}" data-id="${id}"></div>`;
    }).join("");
    document.querySelectorAll("input.stake").forEach(inp => {
      inp.oninput = () => { slip[inp.dataset.id] = Math.max(0, Number(inp.value) || 0); renderSummary(); };
    });
  } else {
    $("slip").innerHTML = ids.map(id => {
      const b = BY_ID[id];
      return `<div class="slip-row"><span>${esc(b.text)} <em style="color:var(--muted)">@${b.odds.toFixed(2)}</em></span></div>`;
    }).join("") + `<input class="stake-single" type="number" min="1" step="1" id="comboStake" value="${comboStake}" placeholder="Indsats">`;
    $("comboStake").oninput = e => { comboStake = Math.max(0, Number(e.target.value) || 0); renderSummary(); };
  }
  renderSummary();
}
function renderSummary() {
  const ids = Object.keys(slip);
  const bal = balance();
  let html = "", ok = false;
  if (ids.length) {
    if (mode === "single") {
      const total = ids.reduce((s, id) => s + (slip[id] || 0), 0);
      const payout = ids.reduce((s, id) => s + (slip[id] || 0) * BY_ID[id].odds, 0);
      html = `<div><span>Samlet indsats</span><strong>${fmt(total)}</strong></div><div><span>Mulig gevinst</span><strong>${fmt(payout)}</strong></div>`;
      ok = total > 0 && total <= bal;
    } else {
      const odds = ids.reduce((p, id) => p * BY_ID[id].odds, 1);
      html = `<div><span>Kombinationsodds</span><strong>${odds.toFixed(2)}</strong></div><div><span>Mulig gevinst</span><strong>${fmt(comboStake * odds)}</strong></div>`;
      ok = ids.length >= 2 && comboStake > 0 && comboStake <= bal;
      if (ids.length < 2) html += `<p class="sub">En kombination kræver mindst 2 bets.</p>`;
    }
  }
  $("summary").innerHTML = html;
  $("place").disabled = !ok;
  $("balance").textContent = fmt(bal);
}
function renderHistory() {
  if (!S.slips.length) { $("history").textContent = "Ingen væddemål endnu."; return; }
  $("history").innerHTML = S.slips.map((s, i) => ({ s, i })).reverse().map(({ s, i }) => {
    const st = slipStatus(s);
    const cls = st === "vundet" ? "won" : st === "tabt" ? "lost" : "open";
    const names = s.bets.map(id => BY_ID[id].text).join(" + ");
    const label = s.combo ? `Kombi @${s.odds.toFixed(2)}` : `Enkelt @${s.odds.toFixed(2)}`;
    const del = st === "åben" ? ` <button class="ghost" data-del="${i}">Slet</button>` : "";
    return `<div class="row"><span>${esc(label)}: ${esc(names)} · ${fmt(s.stake)}</span><span><span class="${cls}">${st}</span>${del}</span></div>`;
  }).join("");
  document.querySelectorAll("[data-del]").forEach(b => b.onclick = () => deleteSlip(Number(b.dataset.del)));
}
function buildSlips() {
  const ids = Object.keys(slip);
  if (mode === "single") return ids.filter(id => slip[id] > 0).map(id => ({ bets:[id], stake:slip[id], odds:BY_ID[id].odds }));
  if (ids.length < 2 || comboStake <= 0) return [];
  const odds = ids.reduce((p, id) => p * BY_ID[id].odds, 1);
  return [{ bets:ids, stake:comboStake, odds:Math.round(odds * 100) / 100, combo:true }];
}
function place() {
  const news = buildSlips();
  if (!news.length) return;
  const total = news.reduce((s, x) => s + x.stake, 0);
  if (total > balance()) { $("msg").textContent = "For lidt saldo."; return; }
  S.slips.push(...news);
  save();
  slip = {};
  $("msg").textContent = "Væddemål gemt. Gå til fanen 'Svar under talen' når talen starter.";
  renderBets(); renderSlip(); renderHistory();
}
function deleteSlip(i) {
  S.slips.splice(i, 1);
  save();
  renderHistory(); renderBalanceAll();
  $("msg").textContent = "Væddemål slettet, indsatsen er refunderet.";
}
function setMode(m) {
  const ids = Object.keys(slip);
  mode = m;
  slip = Object.fromEntries(ids.map(id => [id, m === "single" ? 10 : 1]));
  $("modeSingle").classList.toggle("on", m === "single");
  $("modeCombo").classList.toggle("on", m === "combo");
  renderBets(); renderSlip();
}

// ---------- Svar-visning ----------
function placedIds() {
  const set = new Set();
  S.slips.forEach(s => s.bets.forEach(id => set.add(id)));
  return set;
}
function renderCounters() {
  const ids = placedIds();
  const subs = COUNTERS.filter(k => OU.some((o, i) => o.subj === k && ids.has("o" + i)));
  if (!subs.length) { $("counters").innerHTML = `<p class="sub">Ingen over/under-væddemål endnu.</p>`; return; }
  $("counters").innerHTML = subs.map(k => {
    const n = S.counts[k] || 0;
    return `<div class="ctr"><span>${esc(k)}</span><span><button class="ghost" data-k="${esc(k)}" data-d="-1">−</button> <span class="n">${n}</span> <button class="ghost" data-k="${esc(k)}" data-d="1">+</button></span></div>`;
  }).join("");
  document.querySelectorAll("#counters button").forEach(b => b.onclick = () => {
    const k = b.dataset.k;
    S.counts[k] = Math.max(0, (S.counts[k] || 0) + Number(b.dataset.d));
    save(); renderCounters(); renderAnswers(); renderBalanceAll();
  });
}
function renderAnswers() {
  const ids = placedIds();
  if (!ids.size) return;
  const cats = ["Tale", "Over/Under", "Påklædning"];
  $("answers").innerHTML = cats.map(c => {
    const list = BETS.filter(b => b.cat === c && ids.has(b.id) && b.kind !== "ou");
    if (!list.length) return "";
    return `<h3 style="font-size:.85rem;text-transform:uppercase;color:var(--muted);margin:14px 0 6px">${c}</h3>` + list.map(b => {
      const v = S.res[b.id];
      if (b.kind === "word") {
        return `<div class="row-res"><span>${esc(b.text)} <em style="color:var(--muted)">@${b.odds.toFixed(2)}</em></span>
          <div class="btns"><button class="mark ${v === true ? "yes" : ""}" data-id="${b.id}" data-v="yes">Sagt</button></div></div>`;
      }
      return `<div class="row-res"><span>${esc(b.text)} <em style="color:var(--muted)">@${b.odds.toFixed(2)}</em></span>
        <div class="btns"><button class="mark ${v === true ? "yes" : ""}" data-id="${b.id}" data-v="yes">Ja</button>
        <button class="mark ${v === false ? "no" : ""}" data-id="${b.id}" data-v="no">Nej</button></div></div>`;
    }).join("");
  }).join("");
  // over/under-bets vises med tæller-status
  const ouBets = BETS.filter(b => b.kind === "ou" && ids.has(b.id));
  if (ouBets.length) {
    $("answers").innerHTML += `<h3 style="font-size:.85rem;text-transform:uppercase;color:var(--muted);margin:14px 0 6px">Over/Under (afgøres ved slut)</h3>` +
      ouBets.map(b => {
        const c = S.counts[b.ou.subj] || 0;
        const st = S.ended ? (getRes(b.id) ? "vundet" : "tabt") : "åben";
        const cls = st === "vundet" ? "won" : st === "tabt" ? "lost" : "open";
        return `<div class="row-res"><span>${esc(b.text)}</span><span>${c} · <span class="${cls}">${st}</span></span></div>`;
      }).join("");
  }
  document.querySelectorAll("#answers button.mark").forEach(btn => btn.onclick = () => {
    const id = btn.dataset.id, v = btn.dataset.v;
    const b = BY_ID[id];
    if (b.kind === "word") {
      if (S.res[id] === true) delete S.res[id]; else S.res[id] = true;
    } else {
      const want = v === "yes";
      if (S.res[id] === want) delete S.res[id]; else S.res[id] = want;
    }
    save(); renderAnswers(); renderBalanceAll();
  });
}
function renderEnd() {
  $("endBtn").hidden = S.ended;
  $("reopenBtn").hidden = !S.ended;
  $("svarMsg").textContent = S.ended ? "Talen er slut. Ord uden markering er nu sat til nej." : "";
}
function renderBalanceAll() { renderSummary(); renderHistory(); }

// ---------- Navigation og handlinger ----------
function route() {
  const svar = location.hash === "#svar";
  $("viewBet").hidden = svar;
  $("viewSvar").hidden = !svar;
  $("tabBet").classList.toggle("on", !svar);
  $("tabSvar").classList.toggle("on", svar);
  if (svar) { renderCounters(); renderAnswers(); renderEnd(); }
}
window.addEventListener("hashchange", route);

$("place").onclick = place;
$("modeSingle").onclick = () => setMode("single");
$("modeCombo").onclick = () => setMode("combo");
$("endBtn").onclick = () => { S.ended = true; save(); renderEnd(); renderAnswers(); renderBalanceAll(); };
$("reopenBtn").onclick = () => { S.ended = false; save(); renderEnd(); renderAnswers(); renderBalanceAll(); };
function resetAll() {
  S = { slips:[], res:{}, counts:{}, ended:false };
  save(); slip = {};
  renderBets(); renderSlip(); renderHistory(); route(); renderBalanceAll();
  $("msg").textContent = "Spillet er nulstillet.";
}
let resetArmed = false, resetTimer = null;
function handleReset() {
  const btn = $("resetTop");
  if (!resetArmed) {
    resetArmed = true;
    btn.textContent = "Tryk igen for at nulstille";
    clearTimeout(resetTimer);
    resetTimer = setTimeout(() => { resetArmed = false; btn.textContent = "Nulstil"; }, 4000);
    return;
  }
  resetArmed = false; clearTimeout(resetTimer);
  btn.textContent = "Nulstil";
  resetAll();
}
$("resetBtn").onclick = handleReset;

$("resetTop").onclick = handleReset;
renderBets(); renderSlip(); renderHistory(); renderBalanceAll(); route();
</script>
</body>
</html>
