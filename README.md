# SGTB-Khalsa-Speak-Up.github.io

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>SGTB Khalsa College Speak Up</title>
<meta name="claude:search" content="A student speak-up page for SGTB Khalsa College, an initiative by Vanshika Singh, where people send suggestions about campus issues such as the canteen, library timings, WiFi, washrooms and drinking water, parking and hostels. Written suggestions go privately to the organiser, while everyone sees a live pie or bar chart of which issues come up most. White page with a deep dark pink header, like an online suggestion box with a public tally board.">
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Baloo+Paaji+2:wght@600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
/* VOICE: warm, civic, encouraging; a student-union suggestion box with a public tally
   IDEA: the college suggestion box turned into a live tally board, signed by its organiser
   PICTURE: the suggestion slip beside a live donut of what people raise most
   COLOUR+TYPE: white ground, very dark pink band, headings and actions, blush panels (both themes); Baloo Paaji 2 (Gurmukhi-ready) + Inter
   LAYOUT: band header with live count and credit; form | live results; private suggestions; signed footer */
:root{color-scheme:light;--bg:#fff;--ink:#22131a;--mute:#6e5862;--line:#e9c3d5;--card:#fff;--soft:#f8e3ed;--pink:#6b0a3e;--pinkdeep:#4c062b;--onpink:#fff;--ok:#0a7d32;--err:#b3261e;
--c-canteen:#f47230;--c-library:#6a4ce2;--c-wifi:#00b894;--c-washroom:#257de0;--c-parking:#f2a600;--c-hostel:#ad1457;--c-other:#8c877c}
:root[data-theme]{color-scheme:light}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 Inter,system-ui,sans-serif;overflow-x:clip}
h1,h2{font-family:"Baloo Paaji 2",Inter,sans-serif;font-weight:700;line-height:1.05;text-wrap:balance;margin:0}
h2{font-size:30px;color:var(--pink)}
.wrap{max-width:1240px;margin:0 auto}
.band{padding:clamp(28px,4vw,56px) max(5vw,16px)}
.fig{position:relative;min-height:290px}.fig>svg{position:absolute;inset:0;width:100%;height:100%}
button,input,select,textarea{font:inherit;color:inherit}
:focus-visible{outline:3px solid var(--pink);outline-offset:2px}
.mute{color:var(--mute)}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<header class="band top">
<style>
.top{background:linear-gradient(135deg,#470527,var(--pink) 55%,#7c0c48);color:var(--onpink);padding-bottom:clamp(24px,3vw,40px)}
.top .wrap{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:20px 40px;align-items:end}
.kicker{font-weight:600;font-size:15px;margin:0 0 10px;opacity:.92}
.top h1{font-size:clamp(34px,5.2vw,52px)}
.gur{font:600 21px/1.3 "Baloo Paaji 2",sans-serif;margin:10px 0 0;color:#ffd6e6}
.lead{max-width:62ch;margin:10px 0 0;font-size:17px}
.tally{text-align:right}
.tally b{display:block;font:700 clamp(48px,7vw,80px)/1 "Baloo Paaji 2",sans-serif;font-variant-numeric:tabular-nums}
.pill{display:inline-flex;align-items:center;gap:8px;font-size:14px;font-weight:500;padding:6px 12px;border-radius:99px;background:rgba(255,255,255,.16);margin-top:10px}
.dot{width:9px;height:9px;border-radius:50%;background:currentColor;flex:none;opacity:.7}
.pill[data-s=live] .dot,.pill[data-s=sheet] .dot{opacity:1;animation:pulse 1.6s infinite}
.pill[data-s=error] .dot{background:#ffb4c2;opacity:1}
@keyframes pulse{50%{opacity:.25}}
.credit{display:flex;align-items:center;gap:12px;margin-top:18px;padding:10px 16px 10px 10px;border-radius:14px;background:rgba(255,255,255,.12);width:fit-content;max-width:100%}
.mono{width:44px;height:44px;border-radius:50%;background:#fff;color:var(--pink);display:grid;place-items:center;font:700 17px/1 "Baloo Paaji 2",sans-serif;flex:none}
.credit p{margin:0;font-size:14px;line-height:1.4}.credit b{font-size:16px}.credit .h{color:#ffd6e6;font-weight:600;white-space:nowrap}
@media(max-width:600px){.top .wrap{grid-template-columns:1fr}.tally{text-align:left}}
</style>
<div class="wrap">
  <div>
    <p class="kicker">SGTB Khalsa College · Student Speak Up</p>
    <h1>What should change on our campus?</h1>
    <p class="gur" lang="pa">ਆਪਣੀ ਆਵਾਜ਼ ਉਠਾਓ</p>
    <p class="lead">Tell us what needs fixing, from the canteen to the hostel. Your words go privately to the organiser; the totals are live for everyone, so the issues raised most rise to the top.</p>
    <div class="credit"><span class="mono" aria-hidden="true">VS</span><p>An initiative by <b>Vanshika Singh</b><br>Joint Secretary, SGTBKCSU '26–27 · <span class="h">@vanshika4khalsa</span></p></div>
  </div>
  <div class="tally" aria-live="polite"><b id="total">0</b><span>suggestions so far</span><br>
    <span class="pill" id="status" data-s="wait"><span class="dot"></span><span id="statusTxt">Connecting…</span></span></div>
</div>
</header>

<main class="band">
<style>
.main{display:grid;grid-template-columns:minmax(0,1.15fr) minmax(0,1fr);gap:clamp(20px,3vw,40px);align-items:start}
.card{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:clamp(18px,2.6vw,30px);box-shadow:0 1px 2px rgba(107,10,62,.06),0 8px 24px -12px rgba(107,10,62,.16)}
fieldset{border:0;padding:0;margin:22px 0 0}
.gap{margin-top:22px!important}
.step{font-weight:600;margin:0 0 10px;padding:0;display:flex;gap:10px;align-items:center}
.step i{font-style:normal;width:26px;height:26px;border-radius:50%;background:var(--pink);color:var(--onpink);display:inline-grid;place-items:center;font-size:13px;flex:none}
.cats{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:10px}
.cat,.tag{position:relative}
.cat input,.tag input{position:absolute;opacity:0;width:1px;height:1px;margin:0}
.cat label{display:flex;gap:10px;align-items:center;min-height:58px;height:100%;padding:10px 12px;border:1.5px solid var(--line);border-radius:12px;cursor:pointer;font-weight:500;line-height:1.2;transition:background .15s,border-color .15s}
.cat svg{width:26px;height:26px;flex:none;fill:none;stroke:var(--k);stroke-width:1.9;stroke-linecap:round;stroke-linejoin:round}
.cat label:hover{border-color:var(--k)}
.cat input:checked+label{border-color:var(--k);background:color-mix(in srgb,var(--k) 12%,#fff)}
.cat input:focus-visible+label,.tag input:focus-visible+label{outline:3px solid var(--pink);outline-offset:2px}
.tags{display:flex;flex-wrap:wrap;gap:8px}
.tag label{display:inline-flex;align-items:center;min-height:44px;padding:8px 14px;border-radius:99px;border:1.5px solid var(--line);cursor:pointer;font-size:15px;line-height:1.25}
.tag label:hover{border-color:var(--pink)}
.tag input:checked+label{background:var(--pink);color:var(--onpink);border-color:var(--pink)}
textarea,select{width:100%;font-size:16px;padding:12px 14px;border:1.5px solid var(--line);border-radius:12px;background:var(--bg)}
textarea{min-height:116px;resize:vertical;display:block}
select{min-height:44px;width:auto}
.row{display:flex;flex-wrap:wrap;gap:10px 14px;align-items:center;justify-content:space-between;margin-top:12px;font-size:14px}
.row label{font-weight:500}
.btn{min-height:48px;padding:12px 24px;border-radius:12px;border:0;background:var(--pink);color:var(--onpink);font-weight:600;cursor:pointer;font-size:16px}
.btn:hover{background:var(--pinkdeep)}
.btn:disabled{opacity:.5;cursor:not-allowed}
.ghost{min-height:44px;padding:8px 16px;border-radius:10px;border:1.5px solid var(--line);background:var(--card);font-weight:600;cursor:pointer;font-size:15px;color:var(--pinkdeep)}
.ghost:hover{border-color:var(--pink)}
.msg{margin:12px 0 0;font-weight:500;min-height:1.5em}
.msg.ok{color:var(--ok)}.msg.err{color:var(--err)}
@media(max-width:860px){.main{grid-template-columns:1fr}}
</style>
<div class="wrap main">
<form class="card" id="form" novalidate>
  <h2>Your suggestion</h2>
  <p class="mute" style="margin:6px 0 0">Takes under a minute. We don't ask for your name, and only the organiser reads what you write.</p>
  <fieldset><legend class="step"><i>1</i>What is it about?</legend>
    <div class="cats" id="cats"></div></fieldset>
  <fieldset><legend class="step"><i>2</i><span>Common points <span class="mute">(tap any that apply)</span></span></legend>
    <div class="tags" id="tags"><p class="mute" style="margin:0">Pick a topic first.</p></div></fieldset>
  <div class="step gap"><i>3</i><label for="text">What should change?</label></div>
  <textarea id="text" maxlength="400" placeholder="e.g. Keep the library open till 8 pm during exam weeks"></textarea>
  <div class="row" style="justify-content:flex-end;margin-top:6px"><span class="mute" id="count">0 / 400</span></div>
  <fieldset><legend class="step"><i>4</i>You are a</legend>
    <div class="tags" id="roles"><span class="tag"><input type="radio" name="role" id="r-day" value="Day scholar"><label for="r-day">Day scholar</label></span><span class="tag"><input type="radio" name="role" id="r-hos" value="Hosteller"><label for="r-hos">Hosteller</label></span></div></fieldset>
  <div class="row"><span class="mute" style="max-width:34ch">Keep it respectful, and please don't name individual staff or students.</span><button class="btn" id="send">Submit suggestion</button></div>
  <p class="msg" id="msg" role="status"></p>
</form>

<section class="card" aria-labelledby="resH">
<style>
.head{display:flex;flex-wrap:wrap;gap:12px;justify-content:space-between;align-items:center}
.seg{display:inline-flex;border:1.5px solid var(--line);border-radius:12px;padding:3px}
.seg button{min-height:40px;min-width:68px;border:0;background:none;border-radius:9px;font-weight:600;cursor:pointer;color:var(--mute)}
.seg button[aria-pressed=true]{background:var(--pink);color:var(--onpink)}
.find{font-size:17px;margin:12px 0 14px;min-height:3.1em}
.find b{color:var(--pinkdeep)}
#pieWrap{max-width:330px;margin:0 auto}
.mid{position:absolute;inset:0;display:grid;place-content:center;text-align:center;pointer-events:none;font-size:14px}
.mid b{font:700 46px/1 "Baloo Paaji 2",sans-serif;font-variant-numeric:tabular-nums}
.tip{position:absolute;left:0;top:0;pointer-events:none;background:var(--ink);color:#fff;font-size:13px;padding:6px 10px;border-radius:8px;white-space:nowrap;transform:translate(-50%,-130%);opacity:0;transition:opacity .12s}
.bars{display:grid;gap:12px;padding:6px 0}
.bar{display:grid;grid-template-columns:minmax(0,8.5em) minmax(0,1fr) 2.5em;gap:10px;align-items:center;font-size:15px}
.bar .n{text-align:right;font-variant-numeric:tabular-nums}
.track{height:16px;background:var(--soft);border-radius:0 4px 4px 0}
.fill{height:100%;border-radius:0 4px 4px 0;background:var(--k);transition:width .6s ease}
.legend{list-style:none;padding:0;margin:16px 0 0;display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:2px 14px}
.legend button{display:flex;width:100%;gap:10px;align-items:center;min-height:44px;border:0;background:none;padding:4px 8px;border-radius:8px;cursor:pointer;text-align:left;font-size:15px}
.legend button:hover,.legend button[aria-pressed=true]{background:var(--soft)}
.legend button[aria-pressed=true]{box-shadow:inset 0 0 0 1.5px var(--line)}
.sw{width:12px;height:12px;border-radius:3px;background:var(--k);flex:none}
.legend .n{margin-left:auto;font-variant-numeric:tabular-nums;white-space:nowrap;color:var(--mute)}
</style>
  <div class="head"><h2 id="resH">Live results</h2>
    <div class="seg" role="group" aria-label="Chart type"><button type="button" data-m="pie" aria-pressed="true">Pie</button><button type="button" data-m="bar" aria-pressed="false">Bar</button></div></div>
  <p class="find" id="find" aria-live="polite"></p>
  <div class="fig" id="pieWrap"><svg id="pie" role="img" aria-label="Share of suggestions by topic"></svg>
    <div class="mid"><b id="midN">0</b><span class="mute">suggestions</span></div><div class="tip" id="tip"></div></div>
  <div class="bars" id="bars" hidden></div>
  <ul class="legend" id="legend" aria-label="Suggestions by topic"></ul>
  <div class="row"><span class="mute" id="upd">Waiting for results…</span><button type="button" class="ghost" id="copy">Copy summary</button></div>
</section>
</div>
</main>

<section class="band low">
<style>
.low{background:var(--soft);border-top:1px solid var(--line)}
.fhead{display:flex;flex-wrap:wrap;gap:12px;justify-content:space-between;align-items:end;margin-bottom:12px}
.lock{display:flex;gap:8px;align-items:center;margin:0 0 16px;font-size:14px;font-weight:500;color:var(--pinkdeep)}
.lock svg{width:18px;height:18px;flex:none;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.feed{list-style:none;margin:0;padding:0;display:grid;grid-template-columns:repeat(auto-fill,minmax(min(100%,340px),1fr));gap:12px;align-items:start}
.feed li{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px 16px}
.meta{display:flex;flex-wrap:wrap;gap:4px 12px;align-items:center;font-size:14px;color:var(--mute)}
.topic{display:inline-flex;gap:7px;align-items:center;font-weight:600;color:var(--ink)}
.feed p{margin:6px 0 0;overflow-wrap:anywhere;white-space:pre-line}
.chips{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px}
.chips span{font-size:13px;padding:3px 10px;border-radius:99px;background:var(--soft);border:1px solid var(--line)}
.del{margin-left:auto;min-height:44px;padding:4px 12px;border-radius:8px;border:1px solid transparent;background:none;color:var(--mute);font-size:13px;cursor:pointer}
.del:hover,.del.armed{border-color:var(--err);color:var(--err)}
.empty{padding:22px;border:1.5px dashed #e2b6cb;border-radius:12px;color:var(--mute);text-align:center;margin:0;background:#fff}
#more{margin-top:14px}
</style>
<div class="wrap">
  <div>
    <div class="fhead"><div><h2 id="feedH">Your suggestions</h2><p class="mute" style="margin:6px 0 0" id="fcount"></p></div>
      <span id="filterWrap"><label for="filter" class="mute" style="font-size:14px">Show</label>&nbsp; <select id="filter"><option value="all">All topics</option></select></span></div>
    <p class="lock"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="5" y="11" width="14" height="10" rx="2"/><path d="M8 11V8a4 4 0 0 1 8 0v3"/></svg><span id="lockTxt">Connecting…</span></p>
    <ul class="feed" id="feed"></ul>
    <button type="button" class="ghost" id="more" hidden>Show more</button>
  </div>
</div>
</section>

<footer class="band">
<style>.foot{font-size:14px;color:var(--mute)}.foot p{margin:0 0 8px;max-width:78ch}</style>
<div class="wrap foot">
  <p><b style="color:var(--pink)">An initiative by Vanshika Singh</b>, Joint Secretary, SGTBKCSU '26–27 · @vanshika4khalsa</p>
  <p><b style="color:var(--ink)">How it works.</b> Pick a topic, tap the common points that match, add your own words and submit. The chart updates live for everyone.</p>
  <p>Only the organiser can read written suggestions; everyone else sees just the totals. We don't ask for your name. The organiser can remove off-topic or abusive posts, and you can remove your own.</p>
</div>
</footer>

<script>
{
// To host this page anywhere else with shared live totals, paste your Google Apps Script web-app URL here.
const SHEET_URL = "";

const CATS = [
  {id:"canteen", name:"Canteen", short:"Canteen", tags:["Food quality","Prices too high","Hygiene & cleanliness","More variety / healthy options","Long queues","More seating"]},
  {id:"library", name:"Library timings", short:"Library", tags:["Open later in the evening","Open on Sundays/holidays","Longer hours in exam weeks","Faster book issue & return","More seats & charging points","Better fans / AC"]},
  {id:"wifi", name:"WiFi", short:"WiFi", tags:["Slow speed","No signal in classrooms","Keeps disconnecting","Login problems","Weak signal in library","Device limit too low"]},
  {id:"washroom", name:"Washroom & drinking water", short:"Washroom & water", tags:["Washroom cleanliness","Water coolers not working","Need RO / purified water","Soap & supplies missing","More washrooms needed","Broken taps or doors"]},
  {id:"parking", name:"Parking", short:"Parking", tags:["Not enough space","More two-wheeler parking","Shade / cover needed","Vehicle security","Entry & exit jams","Parking fee"]},
  {id:"hostel", name:"Hostel issues", short:"Hostel", tags:["Mess food","Room maintenance","Water / power cuts","Curfew timings","Laundry","Hostel WiFi"]},
  {id:"other", name:"Something else", short:"Other", tags:["Sports facilities","Classrooms & fans","College transport","Events & clubs"]}
];
const ROLES = ["Day scholar","Hosteller"];
const ICON = {
  canteen:'<path d="M4.5 9h11v4.5a5 5 0 0 1-5 5h-1a5 5 0 0 1-5-5z"/><path d="M15.5 10h1.8a2.5 2.5 0 0 1 0 5h-1.8"/><path d="M8 3.5c-.8 1 .8 2-.1 3M11.5 3.5c-.8 1 .8 2-.1 3"/><path d="M3.5 21h14"/>',
  library:'<path d="M3 5.5C6 4 9 4 12 6c3-2 6-2 9-.5V19c-3-1.5-6-1.5-9 .5-3-2-6-2-9-.5z"/><path d="M12 6v13.5"/>',
  wifi:'<path d="M2.5 9a14 14 0 0 1 19 0M5.5 12.5a9.5 9.5 0 0 1 13 0M8.6 16a5 5 0 0 1 6.8 0"/><circle cx="12" cy="19.3" r="1"/>',
  washroom:'<path d="M12 3s6 6.4 6 11a6 6 0 0 1-12 0c0-4.6 6-11 6-11z"/><path d="M9.3 14.5A2.7 2.7 0 0 0 12 17.2"/>',
  parking:'<rect x="4" y="3" width="16" height="18" rx="3.5"/><path d="M10 17V7h3a3 3 0 0 1 0 6h-3"/>',
  hostel:'<path d="M3 20V9l9-5.5L21 9v11"/><path d="M2 20h20"/><path d="M8 20v-4.5h8V20"/><path d="M8 11h2M14 11h2"/>',
  other:'<circle cx="6" cy="12" r="1.3"/><circle cx="12" cy="12" r="1.3"/><circle cx="18" cy="12" r="1.3"/>'
};
const byId = Object.fromEntries(CATS.map(c => [c.id, c]));
const $ = s => document.querySelector(s);
const esc = s => String(s).replace(/[&<>"']/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
const pct = (a, b) => b ? Math.round(a / b * 100) : 0;
// entries = written suggestions this viewer may read; tot = public totals (counts only)
const S = {entries:[], tot:null, mode:"pie", filter:"all", shown:20, backend:null, uid:null, mine:[], owner:false, readOnly:false, busy:false, feed:"mine", lock:"wait"};

// ---------- form ----------
$("#cats").innerHTML = CATS.map(c => `<div class="cat" style="--k:var(--c-${c.id})"><input type="radio" name="cat" id="cat-${c.id}" value="${c.id}"><label for="cat-${c.id}"><svg viewBox="0 0 24 24" aria-hidden="true">${ICON[c.id]}</svg><span>${esc(c.name)}</span></label></div>`).join("");
$("#filter").insertAdjacentHTML("beforeend", CATS.map(c => `<option value="${c.id}">${esc(c.name)}</option>`).join(""));

function drawTags() {
  const id = document.querySelector('input[name=cat]:checked')?.value;
  $("#tags").innerHTML = id ? byId[id].tags.map((t, i) => `<span class="tag"><input type="checkbox" id="tg${i}" value="${esc(t)}"><label for="tg${i}">${esc(t)}</label></span>`).join("") : '<p class="mute" style="margin:0">Pick a topic first.</p>';
}
$("#cats").addEventListener("change", drawTags);

const DK = "kc-speakup-draft";
const countTxt = () => { $("#count").textContent = $("#text").value.length + " / 400"; };
try { $("#text").value = localStorage.getItem(DK) || ""; } catch (e) {}
countTxt();
$("#text").addEventListener("input", () => { countTxt(); try { localStorage.setItem(DK, $("#text").value); } catch (e) {} });
const RK = "kc-speakup-role";
try { const r = document.querySelector(`input[name=role][value="${localStorage.getItem(RK)}"]`); if (r) r.checked = true; } catch (e) {}
$("#roles").addEventListener("change", ev => { try { localStorage.setItem(RK, ev.target.value); } catch (e) {} });

function say(t, cls) { const m = $("#msg"); m.textContent = t; m.className = "msg " + (cls || ""); }
function resetForm() {
  const r = document.querySelector('input[name=cat]:checked'); if (r) r.checked = false;
  $("#text").value = ""; countTxt(); drawTags();
  try { localStorage.removeItem(DK); } catch (e) {}
}
function setReadOnly() {
  S.readOnly = true; $("#send").disabled = true;
  say("You can watch the live totals, but this link is view-only for you. Ask the page owner for Contributor access to submit.", "err");
}

$("#form").addEventListener("submit", async ev => {
  ev.preventDefault();
  if (S.busy) return;
  const cat = document.querySelector('input[name=cat]:checked')?.value;
  const tags = [...document.querySelectorAll("#tags input:checked")].map(i => i.value);
  const text = $("#text").value.trim();
  if (!cat) return say("Pick a topic first.", "err");
  if (!tags.length && text.length < 5) return say("Tap a common point or write a few words.", "err");
  const role = document.querySelector("input[name=role]:checked")?.value;
  if (!role) return say("Choose Day scholar or Hosteller.", "err");
  if (!S.backend) return say("Still connecting. Try again in a moment.", "err");
  if (S.readOnly) return setReadOnly();
  const e = {id: Date.now().toString(36) + Math.random().toString(36).slice(2, 7), cat, tags, text, role, at: Date.now()};
  S.busy = true; $("#send").disabled = true; say("Sending…");
  try {
    await S.backend.add(e);
    resetForm(); say("Thank you! Your suggestion has been sent to the organiser and counted.", "ok");
  } catch (err) {
    const code = err && err.code;
    if (code === "invalid_argument" && S.backend.kind === "claude") setReadOnly();
    else if (code === "limit") say("You've reached 100 suggestions from this account.", "err");
    else if (code === "quota_exceeded") say("The suggestion box is full right now. Please tell the organiser.", "err");
    else say("Couldn't send. Check your connection and try again.", "err");
  } finally { S.busy = false; $("#send").disabled = S.readOnly; }
});

// ---------- totals ----------
// One person's counts per topic, from their own suggestions: {c:{cat:n}}
function tallyOf(items) {
  const c = {};
  items.forEach(e => { c[e.cat] = (c[e.cat] || 0) + 1; });
  return {c};
}
// Add up everyone's counts, ignoring anything malformed
function sumTallies(list) {
  const c = Object.fromEntries(CATS.map(x => [x.id, 0]));
  const num = v => Math.min(100, Math.max(0, Math.floor(Number(v) || 0)));
  list.forEach(d => {
    if (!d || typeof d !== "object") return;
    const dc = d.c && typeof d.c === "object" ? d.c : {};
    CATS.forEach(x => { c[x.id] += num(dc[x.id]); });
  });
  return {c};
}
const counts = () => S.tot ? S.tot.c : sumTallies([]).c;
const grand = () => Object.values(counts()).reduce((a, b) => a + b, 0);

function drawPie() {
  const s = $("#pie"), W = s.clientWidth, H = s.clientHeight;
  if (!W || !H) return;
  const n = counts(), total = grand(), cx = W / 2, cy = H / 2, R = Math.min(W, H) / 2 - 4, r = R * 0.64, mr = (R + r) / 2;
  if (!total) { s.innerHTML = `<circle cx="${cx}" cy="${cy}" r="${mr}" style="fill:none;stroke:var(--line);stroke-width:${R - r}"/>`; return; }
  const live = CATS.filter(c => n[c.id]);
  if (live.length === 1) { const c = live[0]; s.innerHTML = `<circle data-c="${c.id}" cx="${cx}" cy="${cy}" r="${mr}" style="fill:none;stroke:var(--c-${c.id});stroke-width:${R - r}"/>`; return; }
  const P = (a, d) => (cx + d * Math.cos(a)).toFixed(2) + " " + (cy + d * Math.sin(a)).toFixed(2);
  let a0 = -Math.PI / 2;
  s.innerHTML = live.map(c => {
    const a1 = a0 + n[c.id] / total * Math.PI * 2, L = a1 - a0 > Math.PI ? 1 : 0;
    const d = `M${P(a0, R)}A${R} ${R} 0 ${L} 1 ${P(a1, R)}L${P(a1, r)}A${r} ${r} 0 ${L} 0 ${P(a0, r)}Z`;
    a0 = a1;
    return `<path data-c="${c.id}" d="${d}" style="fill:var(--c-${c.id});stroke:var(--card);stroke-width:2;stroke-linejoin:round"/>`;
  }).join("");
}
function hl(id) { document.querySelectorAll("#pie [data-c]").forEach(p => { p.style.opacity = !id || p.dataset.c === id ? 1 : .3; }); }

function render() {
  const n = counts(), total = grand();
  $("#total").textContent = total; $("#midN").textContent = total;
  const f = $("#find");
  if (!total) f.textContent = "No suggestions yet. Yours will be the first slice of the chart.";
  else {
    const max = Math.max(...Object.values(n)), lead = CATS.filter(c => n[c.id] === max);
    f.innerHTML = lead.length === 1
      ? `Top concern right now: <b>${esc(lead[0].name)}</b>, with ${max} of ${total} suggestions (${pct(max, total)}%).`
      : `Tied at the top: <b>${lead.map(c => esc(c.name)).join("</b> and <b>")}</b>, with ${max} suggestion${max === 1 ? "" : "s"} each.`;
  }
  const canFilter = S.feed !== "none";
  $("#legend").innerHTML = CATS.map(c => `<li><button type="button" data-f="${c.id}" aria-pressed="${canFilter && S.filter === c.id}" style="--k:var(--c-${c.id})"><span class="sw"></span><span>${esc(c.name)}</span><span class="n">${n[c.id]} · ${pct(n[c.id], total)}%</span></button></li>`).join("");
  if (S.mode === "pie") drawPie();
  else {
    const max = Math.max(1, ...Object.values(n));
    $("#bars").innerHTML = [...CATS].sort((a, b) => n[b.id] - n[a.id]).map(c => `<div class="bar" style="--k:var(--c-${c.id})" title="${esc(c.name)}: ${n[c.id]} (${pct(n[c.id], total)}%)"><span>${esc(c.short)}</span><div class="track"><div class="fill" style="width:${n[c.id] / max * 100}%"></div></div><span class="n">${n[c.id]}</span></div>`).join("");
  }
  renderFeed();
  $("#upd").textContent = "Updated " + new Date().toLocaleTimeString([], {hour: "2-digit", minute: "2-digit"});
}

// ---------- private suggestions list ----------
const LOCK = {
  wait: "Connecting…",
  all: "Only you can see this list. Everyone else sees just the totals.",
  mine: "Only you and the organiser can see these. Everyone else sees just the totals.",
  sheet: "Written suggestions go privately to the organiser. Everyone sees just the totals.",
  local: "Preview: suggestions are saved on this device only."
};
function ago(t) {
  if (!t) return "";
  const s = Math.max(0, (Date.now() - t) / 1000);
  if (s < 60) return "just now";
  if (s < 3600) return Math.floor(s / 60) + " min ago";
  if (s < 86400) return Math.floor(s / 3600) + " h ago";
  if (s < 604800) return Math.floor(s / 86400) + " d ago";
  return new Date(t).toLocaleDateString();
}
const canRemove = e => !!(S.backend && S.backend.remove && (S.owner || (e.owner && e.owner === S.uid && !S.readOnly)));

function renderFeed() {
  $("#feedH").textContent = S.feed === "all" ? "All suggestions" : S.feed === "none" ? "Suggestions are private" : "Your suggestions";
  $("#lockTxt").textContent = LOCK[S.lock] || "";
  const none = S.feed === "none";
  $("#filterWrap").hidden = none;
  if (none) { $("#feed").innerHTML = ""; $("#fcount").textContent = ""; $("#more").hidden = true; return; }
  const list = S.entries.filter(e => S.filter === "all" || e.cat === S.filter).sort((a, b) => b.at - a.at);
  $("#fcount").textContent = list.length ? `${list.length} ${S.filter === "all" ? "in total" : "about " + byId[S.filter].name.toLowerCase()} · newest first` : "";
  $("#feed").innerHTML = list.length ? list.slice(0, S.shown).map(e => `<li>
    <div class="meta"><span class="topic"><span class="sw" style="--k:var(--c-${e.cat})"></span>${esc(byId[e.cat].name)}</span>${e.role ? `<span>${esc(e.role)}</span>` : ""}<span>${esc(ago(e.at))}</span>${canRemove(e) ? `<button type="button" class="del" data-id="${esc(e.id)}">Remove</button>` : ""}</div>
    ${e.tags.length ? `<div class="chips">${e.tags.map(t => `<span>${esc(t)}</span>`).join("")}</div>` : ""}
    ${e.text ? `<p>${esc(e.text)}</p>` : ""}</li>`).join("")
    : `<li style="padding:0;border:0;background:none"><p class="empty">${S.filter !== "all" ? "Nothing about this topic yet." : S.feed === "all" ? "No suggestions yet. They'll appear here as people submit." : "Suggestions you send will appear here."}</p></li>`;
  $("#more").hidden = list.length <= S.shown;
}

// ---------- interactions ----------
document.querySelectorAll(".seg button").forEach(b => b.addEventListener("click", () => {
  S.mode = b.dataset.m;
  document.querySelectorAll(".seg button").forEach(x => x.setAttribute("aria-pressed", x === b));
  $("#pieWrap").hidden = S.mode !== "pie"; $("#bars").hidden = S.mode !== "bar";
  render();
}));
$("#legend").addEventListener("click", ev => {
  const b = ev.target.closest("button[data-f]"); if (!b || S.feed === "none") return;
  S.filter = S.filter === b.dataset.f ? "all" : b.dataset.f; S.shown = 20;
  $("#filter").value = S.filter; render();
});
$("#legend").addEventListener("mouseover", ev => { const b = ev.target.closest("button[data-f]"); hl(b ? b.dataset.f : null); });
$("#legend").addEventListener("mouseleave", () => hl(null));
$("#filter").addEventListener("change", () => { S.filter = $("#filter").value; S.shown = 20; render(); });
$("#more").addEventListener("click", () => { S.shown += 20; renderFeed(); });

const tip = $("#tip");
$("#pie").addEventListener("pointermove", ev => {
  const t = ev.target.closest("[data-c]");
  if (!t) { tip.style.opacity = 0; hl(null); return; }
  const n = counts(), c = byId[t.dataset.c], box = $("#pieWrap").getBoundingClientRect();
  tip.textContent = `${c.name}: ${n[c.id]} (${pct(n[c.id], grand())}%)`;
  tip.style.left = (ev.clientX - box.left) + "px"; tip.style.top = (ev.clientY - box.top) + "px"; tip.style.opacity = 1;
  hl(c.id);
});
$("#pie").addEventListener("pointerleave", () => { tip.style.opacity = 0; hl(null); });
const pieObserver = new ResizeObserver(() => { if (S.mode === "pie") drawPie(); });
pieObserver.observe($("#pie"));

$("#feed").addEventListener("click", async ev => {
  const b = ev.target.closest(".del"); if (!b) return;
  if (!b.classList.contains("armed")) {
    b.classList.add("armed"); b.textContent = "Tap again to remove";
    setTimeout(() => { if (b.isConnected) { b.classList.remove("armed"); b.textContent = "Remove"; } }, 4000);
    return;
  }
  const e = S.entries.find(x => x.id === b.dataset.id); if (!e) return;
  b.disabled = true; b.textContent = "Removing…";
  try { await S.backend.remove(e); } catch (err) { b.disabled = false; b.textContent = "Couldn't remove"; }
});

$("#copy").addEventListener("click", async () => {
  const n = counts(), total = grand(), b = $("#copy");
  const lines = [`SGTB Khalsa College Speak Up: ${total} suggestions (${new Date().toLocaleDateString()})`, "",
    ...[...CATS].sort((a, c) => n[c.id] - n[a.id]).map(c => `${c.name}: ${n[c.id]} (${pct(n[c.id], total)}%)`)];
  if (S.feed === "all" && S.entries.length) {
    lines.push("", "All suggestions:");
    [...S.entries].sort((a, c) => c.at - a.at).forEach(e => lines.push(`- [${byId[e.cat].name}]${e.tags.length ? " " + e.tags.join(", ") + "." : ""}${e.text ? " " + e.text.replace(/\s+/g, " ") : ""}${e.role ? " (" + e.role + ")" : ""}`));
  }
  try { await navigator.clipboard.writeText(lines.join("\n")); b.textContent = "Copied"; }
  catch (e) { b.textContent = "Copy not allowed here"; }
  setTimeout(() => { b.textContent = "Copy summary"; }, 2200);
});
setInterval(renderFeed, 60000);

// ---------- data ----------
const ST = {wait:"Connecting…", live:"Live · totals update for everyone", slow:"Still connecting, totals may be out of date", error:"Can't reach the live totals right now", local:"Preview · saved on this device only", sheet:"Live · totals update for everyone"};
function setStatus(s) { $("#status").dataset.s = s; $("#statusTxt").textContent = ST[s]; }

function clean(x, owner) {
  if (!x || typeof x !== "object") return null;
  const cat = byId[x.cat] ? x.cat : "other";
  const tags = Array.isArray(x.tags) ? [...new Set(x.tags.filter(t => typeof t === "string" && byId[cat].tags.includes(t)))].slice(0, 6) : [];
  const text = typeof x.text === "string" ? x.text.slice(0, 400) : "";
  if (!tags.length && !text.trim()) return null;
  return {id: String(x.id || Math.random()).slice(0, 40), cat, tags, text, role: ROLES.includes(x.role) ? x.role : "", at: Number(x.at) || 0, owner};
}

async function initClaude() {
  const slow = setTimeout(() => setStatus("slow"), 10000);
  let db = null, user = null;
  try { db = await claude.use("db"); } catch (e) {}
  if (!db) { clearTimeout(slow); return false; }
  try { user = await claude.use("user"); } catch (e) {}
  if (user) {
    try { S.uid = await user.id(); } catch (e) {}
    try { S.owner = !!(await user.isOwner()); } catch (e) {}
    let cw = null; try { cw = await user.can("data.write"); } catch (e) {}
    if (cw === false) S.readOnly = true;
  }
  if (!S.uid) S.readOnly = true;
  if (S.readOnly) setReadOnly();
  S.feed = S.owner ? "all" : S.readOnly ? "none" : "mine";
  S.lock = S.owner ? "all" : "mine";
  render();
  // Public totals: one counts-only document per person, readable by everyone
  db.collection("tally").onSnapshot(snap => {
    if (!snap.metadata.fromCache) { clearTimeout(slow); setStatus("live"); }
    S.tot = sumTallies(snap.docs.map(d => d.data())); render();
  }, () => { clearTimeout(slow); setStatus("error"); });
  // Written suggestions: the owner receives everyone's, each other person only their own
  if (S.feed !== "none") db.collection("suggestions").onSnapshot(snap => {
    const all = []; let mine = [];
    snap.docs.forEach(d => {
      const items = (d.data() || {}).items;
      if (!Array.isArray(items)) return;
      if (d.id === S.uid) mine = items.slice();
      items.forEach(x => { const e = clean(x, d.id); if (e) all.push(e); });
    });
    S.mine = mine; S.entries = all; renderFeed();
  }, () => {});
  const retry = async fn => { try { await fn(); } catch (er) { if (er && er.code === "unavailable") { await new Promise(r => setTimeout(r, 700 + Math.random() * 900)); await fn(); } else throw er; } };
  const save = async (uid, items) => {
    await retry(() => db.doc("suggestions/" + uid).set({items}));
    await retry(() => db.doc("tally/" + uid).set(tallyOf(items.map(x => clean(x, uid)).filter(Boolean))));
  };
  S.backend = {
    kind: "claude",
    add: async e => {
      if (S.mine.length >= 100) throw {code: "limit"};
      const next = [...S.mine, e];
      await save(S.uid, next);
      S.mine = next;
    },
    remove: async e => {
      const snap = await db.doc("suggestions/" + e.owner).get();
      const items = ((snap.data() || {}).items || []).filter(x => x && x.id !== e.id);
      await save(e.owner, items);
    }
  };
  return true;
}

async function initSheet() {
  // The sheet only ever sends back topics, never the written text.
  let rows = [];
  const recount = () => { S.tot = sumTallies([tallyOf(rows)]); render(); };
  const load = async () => {
    try {
      const r = await fetch(SHEET_URL, {cache: "no-store"}), j = await r.json();
      rows = (Array.isArray(j.rows) ? j.rows : []).map(w => ({cat: byId[w[0]] ? w[0] : "other", tags: []}));
      setStatus("sheet"); recount();
    } catch (e) { setStatus("error"); }
  };
  S.feed = "none"; S.lock = "sheet";
  await load(); setInterval(load, 15000);
  S.backend = {kind: "sheet", add: async e => {
    await fetch(SHEET_URL, {method: "POST", mode: "no-cors", headers: {"Content-Type": "text/plain;charset=utf-8"}, body: JSON.stringify(e)});
    rows.push({cat: e.cat, tags: []}); recount(); setTimeout(load, 2500);
  }};
  return true;
}

function initLocal() {
  const K = "kc-speakup-local"; let arr = [];
  try { arr = JSON.parse(localStorage.getItem(K) || "[]"); } catch (e) {}
  S.uid = "me"; S.feed = "mine"; S.lock = "local";
  S.entries = (Array.isArray(arr) ? arr : []).map(x => clean(x, "me")).filter(Boolean);
  const save = () => { S.tot = sumTallies([tallyOf(S.entries)]); try { localStorage.setItem(K, JSON.stringify(S.entries)); } catch (e) {} render(); };
  S.backend = {kind: "local",
    add: async e => { S.entries.push({...e, owner: "me"}); save(); },
    remove: async e => { S.entries = S.entries.filter(x => x.id !== e.id); save(); }};
  setStatus("local"); save();
}

render();
(async () => {
  for (let i = 0; i < 20 && !(window.claude && typeof window.claude.use === "function"); i++) await new Promise(r => setTimeout(r, 100));
  if (window.claude && typeof window.claude.use === "function" && await initClaude()) return;
  if (SHEET_URL && await initSheet()) return;
  initLocal();
})();
}
</script>
</body>
</html>
