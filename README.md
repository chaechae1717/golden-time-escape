# golden-time-escape
This is an educational game designed to help you learn CPR accurately.
[golden-time-escape.html](https://github.com/user-attachments/files/36012103/golden-time-escape.html)
<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>골든타임 탈출</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700;900&family=JetBrains+Mono:wght@500;700&display=swap">
<style>
/* Layout: one column, a lock strip on top shows the 8 locks; each lock is one screen. */
:root{
  --bg:#eef1f3; --surface:#ffffff; --ink:#101c26; --muted:#566674; --line:#cfd7dd;
  --red:#d4232f; --red-ink:#ffffff; --teal:#0b7a80; --ok:#1c7a3f; --warn:#9a5b00; --bad:#b3202a;
  --soft:#e3e9ed;
  --f-body:'Noto Sans KR','Apple SD Gothic Neo','Malgun Gothic',system-ui,sans-serif;
  --f-mono:'JetBrains Mono',ui-monospace,Menlo,Consolas,monospace;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#0e161d; --surface:#16212a; --ink:#e8eef2; --muted:#9db0bd; --line:#2b3b47;
    --red:#ff5a63; --red-ink:#1a0507; --teal:#4cc3c9; --ok:#5fd08a; --warn:#f0b04a; --bad:#ff7a82;
    --soft:#1d2b36; color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#0e161d; --surface:#16212a; --ink:#e8eef2; --muted:#9db0bd; --line:#2b3b47;
  --red:#ff5a63; --red-ink:#1a0507; --teal:#4cc3c9; --ok:#5fd08a; --warn:#f0b04a; --bad:#ff7a82;
  --soft:#1d2b36; color-scheme:dark;
}
*{box-sizing:border-box}
body{background:var(--bg);color:var(--ink);font-family:var(--f-body);font-size:16px;line-height:1.6;
  padding-block:20px 48px;padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));}
.wrap{max-width:720px;margin:0 auto;display:flex;flex-direction:column;gap:20px;min-width:0}
h1,h2,h3{margin:0;line-height:1.25;text-wrap:balance}
p{margin:0}
button{font:inherit;color:inherit;cursor:pointer}
:focus-visible{outline:3px solid var(--teal);outline-offset:2px}
.mono{font-family:var(--f-mono);font-variant-numeric:tabular-nums}
.eyebrow{font-size:.8rem;letter-spacing:.08em;color:var(--muted);font-weight:700}
.muted{color:var(--muted)}

/* start */
.title{font-size:clamp(2.4rem,9vw,3.8rem);font-weight:900;letter-spacing:-.03em}
.title span{color:var(--red)}
.lead{font-size:1.05rem;max-width:36em}
.panel{background:var(--surface);border:1px solid var(--line);border-radius:10px;padding:18px}
.rules{display:grid;gap:10px;margin:0;padding:0;list-style:none}
.rules li{display:flex;gap:12px;align-items:baseline}
.rules b{min-width:4.6em;color:var(--teal)}
.law{border-left:4px solid var(--teal);padding:2px 0 2px 14px;font-size:.95rem}
label.f{display:block;font-weight:700;margin-bottom:6px}
input.txt{width:100%;font:inherit;font-size:1.1rem;padding:12px 14px;border-radius:8px;border:2px solid var(--line);background:var(--bg);color:var(--ink)}
input.txt:focus{border-color:var(--teal);outline:none}
.err{color:var(--bad);font-weight:700;min-height:1.6em;font-size:.92rem}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:13px 22px;border-radius:8px;border:2px solid var(--ink);background:var(--surface);font-weight:700;min-height:48px}
.btn.primary{background:var(--red);border-color:var(--red);color:var(--red-ink)}
.btn:disabled{opacity:.45;cursor:not-allowed}
.row{display:flex;flex-wrap:wrap;gap:10px;align-items:center}

/* HUD */
.hud{display:flex;flex-direction:column;gap:10px}
.hud-top{display:flex;justify-content:space-between;gap:12px;align-items:baseline;flex-wrap:wrap}
.nick{font-weight:700;overflow-wrap:anywhere}
.stats{display:flex;gap:16px;align-items:baseline}
.stats .mono{font-size:1.15rem;font-weight:700}
.gt{height:8px;border-radius:99px;background:var(--soft);overflow:hidden}
.gt>i{display:block;height:100%;width:0;background:var(--teal);transition:width .25s linear}
.gt.late>i{background:var(--red)}
.gt-note{display:flex;justify-content:space-between;font-size:.75rem;color:var(--muted)}
.locks{display:grid;grid-template-columns:repeat(8,1fr);gap:6px}
.lk{display:flex;flex-direction:column;align-items:center;gap:2px;padding:6px 0;border-radius:8px;border:1px solid var(--line);background:var(--surface);color:var(--muted);font-size:.72rem}
.lk svg{width:22px;height:22px}
.lk.now{border:2px solid var(--red);color:var(--ink);padding:5px 0}
.lk.open{color:var(--ok);border-color:var(--ok)}

/* stage */
.stage{display:flex;flex-direction:column;gap:16px;min-width:0}
.stage h2{font-size:1.5rem}
.scene{font-size:1.02rem;padding:14px 16px;background:var(--soft);border-radius:8px}
.q{font-weight:700;font-size:1.1rem}
.opts{display:grid;gap:10px;margin:0;padding:0;list-style:none}
.opt{width:100%;text-align:left;display:flex;gap:12px;align-items:flex-start;padding:14px;border-radius:8px;border:2px solid var(--line);background:var(--surface);min-height:52px}
.opt:hover:not(:disabled){border-color:var(--teal)}
.opt .k{flex:none;width:1.9em;height:1.9em;border-radius:50%;background:var(--soft);display:grid;place-items:center;font-weight:700;font-size:.85rem}
.opt.wrong{border-color:var(--bad);text-decoration:line-through;color:var(--muted)}
.opt.right{border-color:var(--ok);background:var(--soft)}
.opt:disabled{cursor:default}
.fb{min-height:1.6em;font-weight:700}
.fb.bad{color:var(--bad)}
.fb.good{color:var(--ok)}
.explain{border:2px solid var(--ok);border-radius:8px;padding:14px 16px;display:grid;gap:8px}
.explain .clue{font-weight:700}
.clue::before{content:"단서 ";color:var(--teal);font-size:.8rem;letter-spacing:.06em}
.hintbox{border:2px dashed var(--warn);border-radius:8px;padding:10px 14px;color:var(--ink)}
.notes{border:1px solid var(--line);border-radius:8px;padding:10px 14px;background:var(--surface)}
.notes summary{cursor:pointer;font-weight:700}
.notes ol{margin:10px 0 0;padding-left:1.3em;display:grid;gap:4px}
.shake{animation:shake .3s}
@keyframes shake{25%{transform:translateX(-6px)}75%{transform:translateX(6px)}}

/* hotspot */
.body-fig{width:100%;max-width:340px;margin:0 auto;display:block}
.body-fig .skin{fill:var(--soft);stroke:var(--ink);stroke-width:2}
.body-fig .bone{fill:none;stroke:var(--muted);stroke-width:3;stroke-linecap:round}
.body-fig .sternum{fill:var(--surface);stroke:var(--muted);stroke-width:2}
.hs{cursor:pointer}
.hs circle{fill:var(--surface);stroke:var(--red);stroke-width:3}
.hs text{fill:var(--ink);font:700 18px var(--f-mono);text-anchor:middle;dominant-baseline:central}
.hs:hover circle,.hs:focus-visible circle{fill:var(--red)}
.hs:hover text,.hs:focus-visible text{fill:var(--red-ink)}
.hs.wrong circle{stroke:var(--muted);fill:var(--soft);opacity:.6}
.hs.right circle{stroke:var(--ok);fill:var(--ok)}
.hs.right text{fill:var(--surface)}
.hs:focus{outline:none}

/* rhythm */
.rhy{display:grid;gap:14px;justify-items:center}
.push{width:min(62vw,230px);aspect-ratio:1;border-radius:50%;border:0;background:var(--red);color:var(--red-ink);font-weight:900;font-size:1.5rem;letter-spacing:.04em;touch-action:manipulation;user-select:none;-webkit-user-select:none;box-shadow:0 8px 0 rgba(0,0,0,.25)}
.push:active,.push.hit{transform:translateY(6px);box-shadow:0 2px 0 rgba(0,0,0,.25)}
.push:disabled{opacity:.4;box-shadow:none}
.meters{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;width:100%}
.meter{text-align:center;padding:10px 4px;border:1px solid var(--line);border-radius:8px;background:var(--surface)}
.meter b{display:block;font-size:1.5rem;font-family:var(--f-mono)}
.meter span{font-size:.78rem;color:var(--muted)}
.report{display:grid;gap:12px;width:100%}
.chart{width:100%;height:auto;display:block}
.chart .band{fill:var(--teal);opacity:.22}
.chart .bar{fill:var(--ink);opacity:.75}
.chart .bar.out{fill:var(--red);opacity:.9}
.chart text{fill:var(--muted);font:500 10px var(--f-mono)}
.chart line{stroke:var(--line);stroke-width:1}

/* order */
.ecg{width:100%;height:116px;display:block;border-radius:8px;background:#06130f;border:1px solid #1b3a30}
.ecg-cap{font-size:.82rem;color:var(--muted);text-align:center}
.pads-fig{width:100%;max-width:380px;margin:0 auto;display:block;touch-action:pan-y;user-select:none;-webkit-user-select:none}
.pads-fig .side{fill:var(--muted);font:700 12px var(--f-body)}
.pads-fig .zone{fill:rgba(255,190,0,.18);stroke:var(--warn);stroke-width:2.5;stroke-dasharray:6 5}
.pads-fig .tray{fill:var(--soft)}
.pad{cursor:grab;touch-action:none}
.pad.drag{cursor:grabbing}
.pad.placed{cursor:default;pointer-events:none}
.pad:focus{outline:none}
.pad:focus-visible .pb{stroke:var(--teal);stroke-width:4}
.steps{display:grid;gap:10px}
.seq{margin:0;padding:0;list-style:none;display:grid;gap:8px}
.seq li{display:flex;gap:10px;padding:10px 12px;border-radius:8px;border:2px solid var(--ok);background:var(--soft)}
.seq li b{font-family:var(--f-mono);color:var(--ok)}
.empty{color:var(--muted);font-size:.92rem;padding:10px 12px;border:2px dashed var(--line);border-radius:8px}

/* lock */
.code{display:grid;gap:12px}
.code .cell{display:grid;grid-template-columns:1fr 6.5em;gap:12px;align-items:center}
.code input{text-align:center;font-family:var(--f-mono);font-size:1.3rem;font-weight:700}

/* result */
.score-big{display:flex;align-items:baseline;gap:10px}
.score-big b{font-size:clamp(4rem,18vw,6.5rem);line-height:1;font-weight:900;letter-spacing:-.04em;color:var(--red)}
.grade{font-size:1.4rem;font-weight:900}
.tbl{width:100%;border-collapse:collapse;font-size:.95rem}
.tbl th,.tbl td{text-align:left;padding:8px 6px;border-bottom:1px solid var(--line)}
.tbl td.n,.tbl th.n{text-align:right;font-family:var(--f-mono);white-space:nowrap}
.tbl-wrap{overflow-x:auto}
.area{display:grid;grid-template-columns:7.5em 1fr 3em;gap:10px;align-items:center;font-size:.92rem}
.area .tr{height:10px;border-radius:99px;background:var(--soft);overflow:hidden}
.area .tr i{display:block;height:100%;background:var(--teal)}
.area .tr i.low{background:var(--red)}
.area span.v{text-align:right;font-family:var(--f-mono)}
.review{display:grid;gap:12px;margin:0;padding:0;list-style:none}
.review li{border-left:4px solid var(--red);padding-left:12px}
ol.disc{margin:0;padding-left:1.3em;display:grid;gap:6px}
section.sec{display:grid;gap:10px}
@media (max-width:420px){.lk span{display:none}.area{grid-template-columns:6em 1fr 2.6em}}
@media (prefers-reduced-motion:reduce){.shake{animation:none}.gt>i{transition:none}}
[hidden]{display:none!important}
</style>

<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <symbol id="i-lock" viewBox="0 0 24 24"><rect x="5" y="11" width="14" height="10" rx="2" fill="currentColor"/><path d="M8 11V8a4 4 0 0 1 8 0v3" fill="none" stroke="currentColor" stroke-width="2"/></symbol>
  <symbol id="i-open" viewBox="0 0 24 24"><rect x="5" y="11" width="14" height="10" rx="2" fill="currentColor"/><path d="M8 11V8a4 4 0 0 1 7.5-2" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></symbol>
</svg>

<div class="wrap" id="app">

  <!-- START -->
  <section id="s-start" class="stage">
    <div class="eyebrow">심폐소생술 방탈출 미션</div>
    <h1 class="title">골든타임<br><span>탈출</span></h1>
    <p class="lead">점심시간, 체육관에서 한 학생이 쓰러졌습니다. 비상문은 잠겼고, 문을 여는 열쇠는 당신의 올바른 응급처치뿐입니다. 8개의 잠금장치를 풀고 골든타임 안에 탈출하세요.</p>
    <div class="panel">
      <ul class="rules">
        <li><b>점수</b><span>잠금마다 배점이 있고 총 90점입니다. 오답과 힌트를 쓰면 그 잠금의 점수가 깎입니다.</span></li>
        <li><b>가슴압박</b><span>30번 누르는 실습은 속도(분당 100~120회)와 박자의 규칙성으로 채점합니다.</span></li>
        <li><b>시간</b><span>5분 안에 탈출하면 보너스 10점, 10분이 넘으면 0점입니다.</span></li>
        <li><b>단서 노트</b><span>잠금을 풀 때마다 단서가 쌓입니다. 마지막 잠금에서 숫자를 찾는 데 씁니다.</span></li>
      </ul>
    </div>
    <p class="law"><b>선한 사마리아인 법</b> 응급의료에 관한 법률 제5조의2에 따라, 위급한 환자를 선의로 도왔다면 고의나 중대한 과실이 없는 한 민사·형사 책임이 면제 또는 감면됩니다. 용기를 내 주세요.</p>
    <div class="panel">
      <label class="f" for="nick">별명</label>
      <input class="txt" id="nick" maxlength="10" autocomplete="off" placeholder="예: 번개구조대" aria-describedby="nick-err">
      <div class="err" id="nick-err" role="alert"></div>
      <div class="row"><button class="btn primary" id="go" type="button">미션 시작</button></div>
    </div>
  </section>

  <!-- GAME -->
  <section id="s-game" hidden>
    <div class="hud">
      <div class="hud-top">
        <div class="nick" id="h-nick"></div>
        <div class="stats"><span class="muted">점수 <b class="mono" id="h-score">0</b></span><span class="muted">시간 <b class="mono" id="h-clock">0:00</b></span></div>
      </div>
      <div class="gt" id="h-gt" aria-hidden="true"><i id="h-gti"></i></div>
      <div class="gt-note"><span>0:00</span><span>골든타임 5:00</span></div>
      <div class="locks" id="h-locks"></div>
    </div>
    <div class="stage" id="stage" style="margin-top:20px"></div>
    <details class="notes" id="notes" style="margin-top:16px"><summary>단서 노트 <span class="muted" id="n-count"></span></summary><ol id="n-list"></ol></details>
  </section>

  <!-- RESULT -->
  <section id="s-result" class="stage" hidden></section>

</div>

<script>
(function(){
'use strict';
var $=function(s){return document.querySelector(s)};
function esc(t){return String(t).replace(/[&<>"']/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]})}
function shuffle(a){a=a.slice();for(var i=a.length-1;i>0;i--){var j=Math.floor(Math.random()*(i+1));var t=a[i];a[i]=a[j];a[j]=t}return a}
function fmt(sec){sec=Math.max(0,Math.floor(sec));return Math.floor(sec/60)+':'+('0'+sec%60).slice(-2)}
var KEYS=['가','나','다','라'];

/* ---------- content ---------- */
var STAGES=[
 {id:'scene',tag:'현장·반응 확인',area:'상황 판단',max:10,type:'choice',pen:30,
  scene:'점심시간, 체육관. 농구를 하던 학생이 갑자기 코트 위에 쓰러졌습니다. 가장 먼저 달려간 사람은 당신입니다.',
  q:'가장 먼저 해야 할 행동은 무엇일까요?',
  options:['주변이 안전한지 살피고, 어깨를 두드리며 큰 소리로 "괜찮으세요?" 하고 반응을 확인한다','바로 입에 숨을 불어넣는다','의식을 깨우려고 어깨와 머리를 세게 흔든다','물을 마시게 해서 정신을 차리게 한다'],
  correct:0,
  hint:'먼저 나와 환자에게 위험이 없는지 보고, 의식이 있는지 확인합니다.',
  explain:'안전 확인 뒤 반응 확인이 첫 단계입니다. 머리나 목을 세게 흔들면 부상이 커질 수 있고, 반응이 없는 사람에게 물을 먹이면 기도로 넘어갈 수 있습니다.',
  clue:'반응 확인은 어깨를 두드리며 큰 소리로 묻는다.'},
 {id:'call',tag:'신고와 협력',area:'신고·협력',max:10,type:'choice',pen:30,
  scene:'환자는 부르는 소리에 반응이 없습니다. 주변에는 학생 여러 명이 웅성거리며 서 있습니다. 모두 누군가 해 주기를 기다리는 눈치입니다.',
  q:'가장 빠르게 도움을 받으려면 어떻게 요청해야 할까요?',
  options:['"누가 좀 도와주세요!"라고 크게 외친다','"거기 안경 쓴 분, 119에 신고하고 위치를 말해 주세요! 파란 옷 입은 분은 AED를 가져다 주세요!"','환자를 혼자 두고 직접 119에 신고하러 멀리 뛰어간다','구급차가 올 때까지 지켜보며 기다린다'],
  correct:1,
  hint:'"누군가"가 아니라 "당신"이라고 콕 집어 불러야 사람이 움직입니다.',
  explain:'막연한 외침은 "다른 사람이 하겠지" 하는 방관자 효과를 부릅니다. 사람을 지목해 구체적인 일을 맡기세요. 신고한 사람은 119 상황실의 안내를 따릅니다.',
  clue:'신고 전화는 119. 사람을 지목해 119 신고와 AED 요청을 맡긴다.'},
 {id:'breath',tag:'호흡 확인',area:'상황 판단',max:10,type:'choice',pen:30,
  scene:'환자의 얼굴 쪽에 귀를 대고 가슴을 살핍니다. 턱이 가끔 들썩이며, 헐떡이는 듯한 숨이 한 번씩 보일 뿐 규칙적으로 오르내리지 않습니다.',
  q:'이 상황을 어떻게 판단하고 행동해야 할까요?',
  options:['숨을 쉬고 있으니 지켜보며 상태를 관찰한다','손목에서 맥박이 뛰는지 1분 동안 찾아본다','정상 호흡이 아니다. 호흡 확인은 10초 이내로 끝내고 바로 가슴압박을 시작한다','30초 이상 자세히 지켜보며 호흡이 돌아오는지 확인한다'],
  correct:2,
  hint:'정상 호흡은 규칙적으로 가슴이 오르내립니다. 가끔 헐떡이는 숨은 정상이 아닙니다.',
  explain:'심정지 직후에는 "심정지 호흡"이라 부르는 불규칙한 헐떡임이 나타날 수 있고, 이는 정상 호흡이 아닙니다. 호흡 확인은 10초 이내로 하고, 정상 호흡이 아니면 지체 없이 압박을 시작합니다. 일반인은 맥박을 확인하지 않습니다.',
  clue:'호흡 확인은 10초 이내. 정상 호흡이 아니면 바로 압박한다.'},
 {id:'spot',tag:'압박 위치',area:'가슴압박',max:10,type:'spot',pen:25,
  scene:'환자를 단단한 바닥에 반듯이 눕히고, 가슴을 드러냈습니다. 이제 손꿈치(손바닥 아래쪽)를 올릴 위치를 정해야 합니다.',
  q:'가슴압박 때 손꿈치를 올릴 위치를 1~4번 중에서 터치하세요.',
  correct:2,
  hint:'심장을 직접 누르는 것이 아니라 가슴뼈를 눌러 짜냅니다. 가슴 한가운데, 가슴뼈의 아래쪽 절반을 찾아보세요.',
  explain:'가슴뼈(흉골) 아래쪽 절반, 즉 가슴 한가운데에 손꿈치를 올립니다. 명치는 내부 장기가 다칠 위험이 있고, 왼쪽 가슴이나 윗부분은 압박 효과가 떨어집니다.',
  clue:'압박 위치는 가슴뼈 아래쪽 절반(가슴 한가운데).'},
 {id:'rhythm',tag:'가슴압박 실습',area:'가슴압박',max:20,type:'rhythm',
  scene:'팔을 곧게 펴고 어깨가 손 바로 위에 오도록 체중을 실어 누릅니다. 성인 기준으로 깊이는 약 5cm(6cm를 넘지 않게), 누른 뒤에는 가슴이 완전히 올라오도록 힘을 풉니다.',
  q:'아래 버튼을 30번 눌러 보세요. 속도는 분당 100~120회, 간격은 0.5~0.6초가 목표입니다.',
  explain:'분당 100~120회, 즉 0.5~0.6초 간격을 일정하게 유지하세요. 속도가 너무 느리면 혈류가 부족하고, 너무 빠르면 깊이가 얕아집니다. 약 2분마다 힘이 빠지므로 다른 사람과 교대합니다.',
  clue:'성인 압박은 분당 100~120회, 깊이 약 5cm. 30회 압박 후 인공호흡 2회(교육받은 경우, 아니면 압박만 계속).'},
 {id:'pads',tag:'AED 패드 부착',area:'AED 사용',max:12,type:'pads',pen:25,
  scene:'AED가 도착했습니다. 전원을 켜자 "패드를 붙이세요"라는 음성 안내가 나옵니다. 환자의 가슴은 드러내어 마른 상태입니다.',
  q:'패드 두 장을 끌어다 알맞은 위치에 붙이세요. 환자의 오른쪽은 그림의 왼쪽입니다.',
  hint:'한 장은 환자의 오른쪽 쇄골 바로 아래, 다른 한 장은 왼쪽 옆가슴에서 5번째 갈비사이(늑간)와 중간겨드랑선이 만나는 곳에 붙여 심장을 사이에 둡니다. 점선 표시를 확인하세요.',
  explain:'한 장은 오른쪽 윗가슴(쇄골 바로 아래), 다른 한 장은 왼쪽 옆가슴, 즉 5번째 갈비사이(늑간)와 중간겨드랑선(중간액와선)이 만나는 곳에 붙여 심장을 사이에 두고 전류가 흐르게 합니다. 가슴이 젖어 있으면 먼저 닦고, 패드가 피부에 빈틈없이 닿도록 꾹 눌러 붙입니다.',
  clue:'패드 위치는 오른쪽 쇄골 아래와 왼쪽 5번째 늑간·중간겨드랑선.'},
 {id:'aed',tag:'AED 사용 순서',area:'AED 사용',max:12,type:'order',pen:20,
  scene:'파란 옷의 학생이 AED를 가져왔습니다. 그 사이에도 압박은 계속되고 있습니다.',
  q:'AED 사용 순서대로 카드를 눌러 보세요.',
  steps:['AED 전원을 켜고 음성 안내를 따른다','맨가슴에 패드 두 장을 붙인다 (오른쪽 윗가슴, 왼쪽 옆가슴)','심장 리듬을 분석하는 동안 환자에게서 손을 뗀다','아무도 환자에게 닿지 않았는지 확인하고 쇼크 버튼을 누른다','쇼크 직후 곧바로 가슴압박을 다시 시작한다'],
  hint:'AED는 켜는 것부터 시작하고, 쇼크 뒤에는 쉬지 않고 압박합니다.',
  explain:'전원 켜기, 패드 부착, 리듬 분석(접촉 금지), 쇼크(주변 확인), 즉시 압박 재개 순서입니다. 쇼크 뒤에 맥박이나 호흡을 확인하느라 지체하지 않습니다.',
  clue:'AED는 전원, 패드, 분석, 쇼크, 바로 압박 순서.'},
 {id:'lock',tag:'탈출 코드',area:'핵심 수치',max:6,type:'lock',pen:25,
  scene:'마지막 잠금장치입니다. 단서 노트에서 숫자를 찾아 세 칸에 입력하세요. 모두 맞으면 비상문이 열립니다.',
  q:'탈출 코드를 입력하세요.',
  cells:[{id:'c0',label:'응급 신고 전화번호',ans:'119'},{id:'c1',label:'정상 호흡인지 확인하는 시간 (초 이내)',ans:'10'},{id:'c2',label:'성인 가슴압박 깊이 (cm)',ans:'5'}],
  hint:'위의 단서 노트를 펼쳐 보세요. 신고 번호, 호흡 확인 시간, 압박 깊이가 적혀 있습니다.',
  explain:'신고는 119, 호흡 확인은 10초 이내, 압박 깊이는 약 5cm입니다.',
  clue:'탈출 코드는 119 · 10 · 5.'}
];
var AREAS=['상황 판단','신고·협력','가슴압박','AED 사용','핵심 수치'];

/* ---------- state ---------- */
var S=null, cur=null, timer=null;
var ac=null, metro=null, metroOn=true;

function beep(){
  try{
    ac=ac||new (window.AudioContext||window.webkitAudioContext)();
    if(ac.state==='suspended')ac.resume();
    var o=ac.createOscillator(),g=ac.createGain(),t=ac.currentTime;
    o.frequency.value=880;g.gain.setValueAtTime(0.0001,t);
    g.gain.exponentialRampToValueAtTime(0.22,t+0.005);g.gain.exponentialRampToValueAtTime(0.0001,t+0.08);
    o.connect(g);g.connect(ac.destination);o.start(t);o.stop(t+0.09);
  }catch(e){}
}
function metroStart(){metroStop();if(!metroOn)return;metro=setInterval(beep,545)}
function metroStop(){if(metro){clearInterval(metro);metro=null}}

function score(){var s=0;for(var i=0;i<S.res.length;i++){if(S.res[i])s+=S.res[i].pts}return s}
function elapsed(){return (Date.now()-S.t0)/1000}

/* ---------- HUD ---------- */
function drawLocks(){
  var h='';
  for(var i=0;i<STAGES.length;i++){
    var open=!!S.res[i],now=(i===S.idx&&!open&&!S.over);
    h+='<div class="lk'+(open?' open':'')+(now?' now':'')+'"><svg aria-hidden="true"><use href="#'+(open?'i-open':'i-lock')+'"/></svg><span>'+(i+1)+'</span></div>';
  }
  $('#h-locks').innerHTML=h;
  $('#h-score').textContent=score();
}
function tick(){
  if(!S||S.over)return;
  var e=elapsed();
  $('#h-clock').textContent=fmt(e);
  var p=Math.min(100,e/300*100);
  $('#h-gti').style.width=p+'%';
  $('#h-gt').classList.toggle('late',e>300);
}
function drawNotes(){
  var l=S.clues.map(function(c){return '<li>'+esc(c)+'</li>'}).join('');
  $('#n-list').innerHTML=l||'<li class="muted">아직 단서가 없습니다.</li>';
  $('#n-count').textContent='('+S.clues.length+'/'+(STAGES.length-1)+')';
}

/* ---------- flow ---------- */
function startGame(nick){
  S={nick:nick,idx:0,t0:Date.now(),res:[],clues:[],over:false};
  $('#s-start').hidden=true;$('#s-result').hidden=true;$('#s-game').hidden=false;
  $('#h-nick').textContent=nick;
  if(timer)clearInterval(timer);
  timer=setInterval(tick,250);tick();
  drawNotes();renderStage();
}
function pctFrom(wrong,hint,pen){return Math.max(20,100-pen*wrong-15*hint)}
function solve(pct){
  var st=STAGES[S.idx];
  var pts=Math.round(st.max*pct/100);
  S.res[S.idx]={pct:pct,pts:pts,wrong:cur.wrong,hint:cur.hint};
  if(st.id!=='lock')S.clues.push(st.clue);
  metroStop();
  drawLocks();drawNotes();
}
function explainBox(st,last){
  return '<div class="explain" id="exp"><div>'+esc(st.explain)+'</div><div class="clue">'+esc(st.clue)+'</div>'+
    '<div class="row"><button class="btn primary" id="next" type="button">'+(last?'비상문 열기':'다음 잠금으로')+'</button></div></div>';
}
function bindNext(){
  var b=$('#next');
  if(!b)return;
  b.addEventListener('click',function(){
    if(S.idx>=STAGES.length-1){finish()}else{S.idx++;renderStage()}
  });
  b.focus();
}
function head(st){
  return '<div class="eyebrow">잠금 '+(S.idx+1)+' / '+STAGES.length+' · '+esc(st.area)+'</div><h2 id="st-h" tabindex="-1">'+esc(st.tag)+'</h2>'+
  '<p class="scene">'+esc(st.scene)+'</p><p class="q">'+esc(st.q)+'</p>';
}
function hintHtml(st){
  return '<div class="row"><button class="btn" id="hint" type="button">힌트 보기 (이 잠금 -15%)</button></div><div id="hintbox" class="hintbox" hidden>'+esc(st.hint)+'</div>';
}
function bindHint(st){
  var b=$('#hint');if(!b)return;
  b.addEventListener('click',function(){
    if(cur.hintUsed)return;
    cur.hintUsed=true;cur.hint=1;
    $('#hintbox').hidden=false;b.disabled=true;b.textContent='힌트 사용됨';
  });
}
function renderStage(){
  var st=STAGES[S.idx];
  cur={wrong:0,hint:0,hintUsed:false,done:false};
  metroStop();
  drawLocks();
  var el=$('#stage');
  if(st.type==='choice')viewChoice(st,el);
  else if(st.type==='spot')viewSpot(st,el);
  else if(st.type==='rhythm')viewRhythm(st,el);
  else if(st.type==='pads')viewPads(st,el);
  else if(st.type==='order')viewOrder(st,el);
  else viewLock(st,el);
  var hd=$('#st-h');if(hd)hd.focus({preventScroll:false});
}

/* choice */
function viewChoice(st,el){
  var order=shuffle(st.options.map(function(_,i){return i}));
  var h=head(st)+'<ul class="opts">';
  order.forEach(function(oi,k){
    h+='<li><button class="opt" type="button" data-i="'+oi+'"><span class="k" aria-hidden="true">'+KEYS[k]+'</span><span>'+esc(st.options[oi])+'</span></button></li>';
  });
  h+='</ul><div class="fb" id="fb" role="status"></div><div id="after"></div>'+hintHtml(st);
  el.innerHTML=h;
  el.querySelectorAll('.opt').forEach(function(b){
    b.addEventListener('click',function(){
      if(cur.done)return;
      var i=+b.getAttribute('data-i');
      if(i===st.correct){
        cur.done=true;b.classList.add('right');
        el.querySelectorAll('.opt').forEach(function(x){x.disabled=true});
        $('#fb').className='fb good';$('#fb').textContent='정답입니다. 잠금이 풀렸어요.';
        solve(pctFrom(cur.wrong,cur.hint,st.pen));
        $('#after').innerHTML=explainBox(st,false);bindNext();
      }else{
        cur.wrong++;b.classList.add('wrong');b.disabled=true;
        $('#fb').className='fb bad';$('#fb').textContent='아니에요. 다시 골라 보세요. (-'+st.pen+'%)';
        el.classList.remove('shake');void el.offsetWidth;el.classList.add('shake');
      }
    });
  });
  bindHint(st);
}

/* hotspot */
function viewSpot(st,el){
  var spots=[{n:1,x:150,y:272,l:'명치(가슴뼈 아래 끝, 배 윗부분)'},{n:2,x:150,y:206,l:'가슴 한가운데(가슴뼈 아래쪽 절반)'},{n:3,x:204,y:196,l:'왼쪽 가슴'},{n:4,x:150,y:130,l:'가슴 윗부분(쇄골 근처)'}];
  var svg='<svg class="body-fig" viewBox="0 0 300 330" role="group" aria-label="환자의 가슴 그림">'+
   '<circle class="skin" cx="150" cy="40" r="28"/><rect class="skin" x="136" y="62" width="28" height="22" rx="6"/>'+
   '<path class="skin" d="M70 104 Q150 84 230 104 L246 296 Q150 318 54 296 Z"/>'+
   '<path class="bone" d="M150 100 L96 96 M150 100 L204 96"/>'+
   '<rect class="sternum" x="140" y="112" width="20" height="124" rx="9"/>'+
   '<path class="bone" d="M140 138 Q108 140 90 160 M140 166 Q104 170 84 196 M140 194 Q106 202 90 228 M160 138 Q192 140 210 160 M160 166 Q196 170 216 196 M160 194 Q194 202 210 228"/>';
  spots.forEach(function(s){
    svg+='<g class="hs" tabindex="0" role="button" data-n="'+s.n+'" aria-label="'+s.n+'번 '+s.l+'"><circle cx="'+s.x+'" cy="'+s.y+'" r="18"/><text x="'+s.x+'" y="'+s.y+'">'+s.n+'</text></g>';
  });
  svg+='</svg>';
  el.innerHTML=head(st)+svg+'<div class="fb" id="fb" role="status"></div><div id="after"></div>'+hintHtml(st);
  function pick(g){
    if(cur.done||g.classList.contains('wrong'))return;
    var n=+g.getAttribute('data-n');
    if(n===st.correct){
      cur.done=true;g.classList.add('right');
      el.querySelectorAll('.hs').forEach(function(x){x.removeAttribute('tabindex')});
      $('#fb').className='fb good';$('#fb').textContent='정확합니다. 그 자리가 압박 위치예요.';
      solve(pctFrom(cur.wrong,cur.hint,st.pen));
      $('#after').innerHTML=explainBox(st,false);bindNext();
    }else{
      cur.wrong++;g.classList.add('wrong');
      $('#fb').className='fb bad';$('#fb').textContent=n+'번은 압박 위치가 아닙니다. 다른 곳을 눌러 보세요. (-'+st.pen+'%)';
      el.classList.remove('shake');void el.offsetWidth;el.classList.add('shake');
    }
  }
  el.querySelectorAll('.hs').forEach(function(g){
    g.addEventListener('click',function(){pick(g)});
    g.addEventListener('keydown',function(e){if(e.key==='Enter'||e.key===' '){e.preventDefault();pick(g)}});
  });
  bindHint(st);
}

/* rhythm */
function rateScore(b){
  if(b>=100&&b<=120)return 50;
  if((b>=90&&b<100)||(b>120&&b<=130))return 35;
  if((b>=80&&b<90)||(b>130&&b<=140))return 20;
  return 8;
}
function regScore(cv){
  if(cv<=0.08)return 50;
  if(cv<=0.15)return 38;
  if(cv<=0.25)return 22;
  return 8;
}
function analyzeTaps(taps){
  var iv=[],i;
  for(i=1;i<taps.length;i++)iv.push(taps[i]-taps[i-1]);
  var mean=iv.reduce(function(a,b){return a+b},0)/iv.length;
  var sd=Math.sqrt(iv.reduce(function(a,b){return a+(b-mean)*(b-mean)},0)/iv.length);
  var bpm=60000/mean,cv=sd/mean;
  return {iv:iv,mean:mean,bpm:bpm,cv:cv,rate:rateScore(bpm),reg:regScore(cv),pct:rateScore(bpm)+regScore(cv),pauses:iv.filter(function(v){return v>1000}).length};
}
function chartSvg(iv){
  var W=340,H=130,x0=40,x1=332,y0=8,y1=118,lo=300,hi=900;
  function Y(v){v=Math.max(lo,Math.min(hi,v));return y1-(v-lo)/(hi-lo)*(y1-y0)}
  var s='<svg class="chart" viewBox="0 0 '+W+' '+H+'" role="img" aria-label="압박 간격 그래프. 파란 띠가 목표 구간 500에서 600밀리초">';
  s+='<rect class="band" x="'+x0+'" y="'+Y(600)+'" width="'+(x1-x0)+'" height="'+(Y(500)-Y(600))+'"/>';
  s+='<line x1="'+x0+'" y1="'+y1+'" x2="'+x1+'" y2="'+y1+'"/>';
  [900,600,500,300].forEach(function(v){s+='<text x="'+(x0-4)+'" y="'+(Y(v)+3)+'" text-anchor="end">'+v+'</text>'});
  var n=iv.length,bw=(x1-x0)/n;
  iv.forEach(function(v,i){
    var y=Y(v),out=(v<500||v>600);
    s+='<rect class="bar'+(out?' out':'')+'" x="'+(x0+i*bw+1)+'" y="'+y+'" width="'+Math.max(2,bw-2)+'" height="'+(y1-y)+'"/>';
  });
  return s+'</svg>';
}
/* ECG monitor: the trace flows right to left. Every compression stamps one normal P-QRS-T beat, with the R peak landing on the tap. */
var ecg={raf:0,beats:[],cv:null,reduce:false};
function gauss(x,m,s){var d=(x-m)/s;return Math.exp(-d*d/2)}
// seconds from the start of the P wave. P 0.05 / Q 0.15 / R 0.17 / S 0.19 / T 0.33, flat PR and ST segments in between
function beatShape(dt){
  if(dt<-0.02||dt>0.5)return 0;
  return 0.16*gauss(dt,0.05,0.024)
        -0.12*gauss(dt,0.150,0.007)
        +1.00*gauss(dt,0.170,0.0105)
        -0.24*gauss(dt,0.192,0.0095)
        +0.30*gauss(dt,0.330,0.042);
}
function ecgState(v){
  var e=$('#ecg-st');if(!e)return;
  var t='대기 중',c='var(--muted)';
  if(v==='done'){t='측정 완료';c='var(--teal)'}
  else if(typeof v==='number'){
    if(v<100){t='너무 느려요';c='var(--warn)'}
    else if(v>120){t='너무 빨라요';c='var(--warn)'}
    else{t='좋은 속도';c='var(--ok)'}
  }
  e.textContent=t;e.style.color=c;
}
function ecgDraw(){
  var cv=ecg.cv;
  if(!cv||!document.body.contains(cv)){ecgStop();return}
  var dpr=window.devicePixelRatio||1,w=cv.clientWidth,h=cv.clientHeight;
  if(!w||!h){if(!ecg.reduce)ecg.raf=requestAnimationFrame(ecgDraw);return}
  if(cv.width!==Math.round(w*dpr)||cv.height!==Math.round(h*dpr)){cv.width=Math.round(w*dpr);cv.height=Math.round(h*dpr)}
  var c=cv.getContext('2d');
  c.setTransform(dpr,0,0,dpr,0,0);
  c.clearRect(0,0,w,h);
  var speed=150,now=performance.now(),i,x;
  function xOf(ms){return w-(now-ms)/1000*speed}
  c.lineWidth=1;c.strokeStyle='rgba(61,255,154,0.10)';c.beginPath();
  var off=(now*speed/1000)%20;
  for(x=-off;x<w;x+=20){c.moveTo(Math.round(x)+.5,0);c.lineTo(Math.round(x)+.5,h)}
  for(var y=h%20/2;y<h;y+=20){c.moveTo(0,Math.round(y)+.5);c.lineTo(w,Math.round(y)+.5)}
  c.stroke();
  while(ecg.beats.length&&now-ecg.beats[0]>w/speed*1000+600)ecg.beats.shift();
  var base=h*0.64,amp=h*0.42;
  c.beginPath();
  for(x=0;x<=w;x+=1){
    var t=now-(w-x)/speed*1000,v=0.012*Math.sin(t/41)+0.008*Math.sin(t/13);
    for(i=0;i<ecg.beats.length;i++)v+=beatShape((t-ecg.beats[i]+170)/1000);
    var py=base-v*amp;
    if(x===0)c.moveTo(x,py);else c.lineTo(x,py);
  }
  c.strokeStyle='#3dff9a';c.lineWidth=2;c.lineJoin='round';c.shadowColor='rgba(61,255,154,0.7)';c.shadowBlur=6;
  c.stroke();
  c.shadowBlur=0;
  c.fillStyle='rgba(61,255,154,0.75)';c.font='700 11px JetBrains Mono, monospace';c.fillText('ECG  II',10,16);
  // wave names above the newest beat
  if(ecg.beats.length){
    var b=ecg.beats[ecg.beats.length-1];
    c.fillStyle='rgba(61,255,154,0.9)';c.textAlign='center';
    [['P',-120,0.16,10],['QRS',0,1.0,-8],['T',160,0.30,10]].forEach(function(L){
      if(L[1]>now-b)return;
      var lx=xOf(b+L[1]);
      if(lx<12||lx>w-12)return;
      c.fillText(L[0],lx,Math.max(26,base-amp*L[2]-(L[3]>0?L[3]+4:-L[3])));
    });
    c.textAlign='start';
  }
  if(!ecg.reduce)ecg.raf=requestAnimationFrame(ecgDraw);
}
function ecgStart(cv){
  ecgStop();
  ecg.cv=cv;ecg.beats=[];
  ecg.reduce=!!(window.matchMedia&&window.matchMedia('(prefers-reduced-motion: reduce)').matches);
  ecgDraw();
}
function ecgBeat(t){ecg.beats.push(t);if(ecg.reduce)ecgDraw()}
function ecgClear(){ecg.beats=[];if(ecg.reduce)ecgDraw()}
function ecgStop(){if(ecg.raf)cancelAnimationFrame(ecg.raf);ecg.raf=0;ecg.cv=null}

function viewRhythm(st,el){
  el.innerHTML=head(st)+
  '<div class="rhy">'+
   '<div class="meters"><div class="meter"><b id="m-n">0</b><span>횟수 / 30</span></div><div class="meter"><b id="m-b">--</b><span>현재 속도 (회/분)</span></div><div class="meter"><b id="m-s">0.0</b><span>경과 (초)</span></div></div>'+
   '<canvas class="ecg" id="ecg" role="img" aria-label="심전도 모니터. 가슴을 누를 때마다 파형이 찍히며 오른쪽에서 왼쪽으로 흘러갑니다."></canvas>'+
   '<p class="ecg-cap">누를 때마다 정상 심전도 파형(P · QRS · T)이 찍혀서 왼쪽으로 흘러갑니다. 간격이 고를수록 파형도 일정해요. <b id="ecg-st" style="font-weight:700">대기 중</b></p>'+
   '<button class="push" id="push" type="button">PUSH</button>'+
   '<div class="row"><button class="btn" id="tog" type="button" aria-pressed="'+metroOn+'">박자 소리: '+(metroOn?'켬':'끔')+'</button></div>'+
   '<div id="rep" class="report"></div></div>';
  var R={taps:[],done:false,retry:0};
  var btn=$('#push');
  ecgStart($('#ecg'));
  function setMetro(){var t=$('#tog');t.textContent='박자 소리: '+(metroOn?'켬':'끔');t.setAttribute('aria-pressed',String(metroOn))}
  $('#tog').addEventListener('click',function(){metroOn=!metroOn;setMetro();if(metroOn&&!R.done)metroStart();else metroStop()});
  if(metroOn)metroStart();
  function hit(){
    if(R.done)return;
    var t=performance.now();
    R.taps.push(t);ecgBeat(t);
    btn.classList.add('hit');setTimeout(function(){btn.classList.remove('hit')},70);
    var n=R.taps.length;$('#m-n').textContent=n;
    $('#m-s').textContent=((t-R.taps[0])/1000).toFixed(1);
    if(n>=2){var m=Math.min(6,n);var span=R.taps[n-1]-R.taps[n-m];var bp=Math.round((m-1)/span*60000);$('#m-b').textContent=bp;ecgState(bp)}
    if(n>=30)done();
  }
  btn.addEventListener('pointerdown',function(e){e.preventDefault();hit()});
  btn.addEventListener('keydown',function(e){if((e.key===' '||e.key==='Enter')&&!e.repeat){e.preventDefault();hit()}});
  btn.addEventListener('click',function(e){e.preventDefault()});
  function done(){
    R.done=true;btn.disabled=true;metroStop();ecgState('done');
    var a=analyzeTaps(R.taps);
    cur.rhythm=a;
    var pct=Math.max(16,a.pct-5*R.retry);
    var rateMsg=a.bpm<100?'조금 느려요':(a.bpm>120?'조금 빨라요':'목표 범위입니다');
    var regMsg=a.cv<=0.08?'박자가 아주 고릅니다':(a.cv<=0.15?'꽤 고른 편입니다':'간격이 들쭉날쭉합니다');
    $('#rep').innerHTML=
      '<h3>압박 결과</h3>'+
      '<div class="meters"><div class="meter"><b>'+Math.round(a.bpm)+'</b><span>평균 속도 (회/분)</span></div><div class="meter"><b>'+Math.round(a.mean)+'</b><span>평균 간격 (ms)</span></div><div class="meter"><b>'+Math.round(a.cv*100)+'%</b><span>간격 흔들림</span></div></div>'+
      chartSvg(a.iv)+
      '<p class="muted">막대는 압박 사이의 간격입니다. 파란 띠(500~600ms) 밖의 막대는 붉게 표시됩니다.'+(a.pauses?' 멈칫한 구간이 '+a.pauses+'번 있었어요.':'')+'</p>'+
      '<p><b>속도</b> '+a.rate+'/50 · '+rateMsg+'<br><b>규칙성</b> '+a.reg+'/50 · '+regMsg+(R.retry?'<br><span class="muted">다시 하기 감점 -'+(5*R.retry)+'%</span>':'')+'</p>'+
      '<div class="row"><button class="btn" id="retry" type="button">다시 하기 (-5%)</button><button class="btn primary" id="ok" type="button">이 결과로 진행</button></div>';
    $('#retry').addEventListener('click',function(){
      R.retry++;R.taps=[];R.done=false;btn.disabled=false;ecgClear();ecgState(null);
      $('#m-n').textContent='0';$('#m-b').textContent='--';$('#m-s').textContent='0.0';$('#rep').innerHTML='';
      if(metroOn)metroStart();btn.focus();
    });
    $('#ok').addEventListener('click',function(){
      cur.done=true;cur.wrong=R.retry;
      solve(pct);
      $('#rep').insertAdjacentHTML('beforeend',explainBox(st,false));
      $('#ok').disabled=true;$('#retry').disabled=true;
      bindNext();
    });
  }
}

/* pads: drag two AED pads onto the bare chest */
function viewPads(st,el){
  var ZONES=[{cx:118,cy:152,rx:44,ry:34,rot:-28,used:false},{cx:292,cy:258,rx:34,ry:28,rot:78,used:false}];
  var HOME=[{x:62,y:452},{x:298,y:452}],PORT={x:180,y:436};
  var N='http://www.w3.org/2000/svg';
  var skin='#efc5a8',line='#b9826a',edge='#a8705a';
  var svg='<svg id="pads" class="pads-fig" viewBox="0 0 360 500" role="group" aria-label="환자의 상체 그림과 AED 패드 두 장">'+
   '<g class="side"><text x="12" y="20">환자의 오른쪽</text><text x="348" y="20" text-anchor="end">환자의 왼쪽</text></g>'+
   '<path d="M148 0 C150 40 150 70 146 92 C130 104 92 106 62 120 C34 132 22 160 20 200 L20 392 L340 392 L340 200 C338 160 326 132 298 120 C268 106 230 104 214 92 C210 70 210 40 212 0 Z" fill="'+skin+'" stroke="'+edge+'" stroke-width="2.5"/>'+
   '<g fill="none" stroke="'+line+'" stroke-width="1.8" stroke-linecap="round">'+
    '<path d="M70 170 C52 230 44 300 42 392"/><path d="M290 170 C308 230 316 300 318 392"/>'+
    '<path d="M180 110 C160 104 130 104 98 116"/><path d="M180 110 C200 104 230 104 262 116"/>'+
    '<path d="M174 96 C178 102 182 102 186 96"/>'+
    '<path d="M180 114 L180 262" stroke-width="1.2" opacity=".7"/>'+
    '<path d="M96 150 C110 206 150 214 180 204"/><path d="M264 150 C250 206 210 214 180 204"/>'+
    '<path d="M182 190 C230 192 276 202 298 214" opacity=".75"/><path d="M178 190 C130 192 84 202 62 214" opacity=".75"/>'+
    '<path d="M182 216 C230 218 276 228 298 242" opacity=".75"/><path d="M178 216 C130 218 84 228 62 242" opacity=".75"/>'+
    '<path d="M182 244 C230 246 276 256 298 270" opacity=".75"/><path d="M178 244 C130 246 84 256 62 270" opacity=".75"/>'+
    '<path d="M182 270 C230 272 276 282 298 298" opacity=".75"/><path d="M178 270 C130 272 84 282 62 298" opacity=".75"/>'+
    '<path d="M180 300 L180 392" opacity=".6"/><path d="M146 326 L214 326" opacity=".5"/><path d="M146 352 L214 352" opacity=".5"/>'+
   '</g>'+
   '<circle cx="130" cy="206" r="4.5" fill="'+line+'"/><circle cx="230" cy="206" r="4.5" fill="'+line+'"/>'+
   '<ellipse cx="180" cy="372" rx="4" ry="6" fill="none" stroke="'+line+'" stroke-width="1.8"/>';
  ZONES.forEach(function(z,i){svg+='<ellipse class="zone" id="zone'+i+'" cx="'+z.cx+'" cy="'+z.cy+'" rx="'+z.rx+'" ry="'+z.ry+'" transform="rotate('+z.rot+' '+z.cx+' '+z.cy+')" hidden/>'});
  svg+='<rect class="tray" x="0" y="404" width="360" height="96"/>'+
   '<rect x="148" y="430" width="64" height="56" rx="9" fill="#2b3b47" stroke="#101c26" stroke-width="2"/><text x="180" y="462" text-anchor="middle" fill="#fff" font-weight="700" font-size="15" font-family="sans-serif">AED</text><circle cx="180" cy="442" r="3.5" fill="#3dff9a"/>'+
   '<path id="cb0" d="" fill="none" stroke="#3a4a57" stroke-width="3" stroke-linecap="round"/><path id="cb1" d="" fill="none" stroke="#3a4a57" stroke-width="3" stroke-linecap="round"/>';
  [0,1].forEach(function(i){
    svg+='<g class="pad" id="pad'+i+'" tabindex="0" role="button" aria-label="AED 패드 '+(i+1)+'. 끌어서 놓습니다. 방향키로 이동하고 엔터로 놓습니다.">'+
     '<rect class="pb" x="-28" y="-20" width="56" height="40" rx="8" fill="#ffd23f" stroke="#b88400" stroke-width="2.5"/>'+
     '<rect x="-21" y="-13" width="42" height="26" rx="5" fill="#fff8d6"/>'+
     '<polygon points="-2,-10 -10,2 -2,2 -5,11 9,-3 0,-3 4,-10" fill="#d4232f"/>'+
     '</g>';
  });
  svg+='</svg>';
  el.innerHTML=head(st)+svg+'<div class="fb" id="fb" role="status"></div><div id="after"></div>'+hintHtml(st);
  var root=$('#pads'),pads=[],cab=[],S2=[],drag=null,placed=0;
  function setup(i){
    pads[i]=$('#pad'+i);cab[i]=$('#cb'+i);
    S2[i]={x:HOME[i].x,y:HOME[i].y,rot:0,done:false};
    paint(i);
  }
  function paint(i){
    var s=S2[i];
    pads[i].setAttribute('transform','translate('+s.x+' '+s.y+') rotate('+s.rot+')');
    var sy=Math.max(s.y,PORT.y)+34;
    cab[i].setAttribute('d','M'+s.x+' '+s.y+' Q'+Math.round((s.x+PORT.x)/2)+' '+sy+' '+PORT.x+' '+PORT.y);
  }
  function toSvg(e){
    var pt=root.createSVGPoint();pt.x=e.clientX;pt.y=e.clientY;
    var m=root.getScreenCTM();
    return m?pt.matrixTransform(m.inverse()):{x:0,y:0};
  }
  function clamp(v,a,b){return Math.max(a,Math.min(b,v))}
  function drop(i){
    var s=S2[i],k,hit=-1;
    for(k=0;k<ZONES.length;k++){
      var z=ZONES[k],a=(s.x-z.cx)/z.rx,b=(s.y-z.cy)/z.ry;
      if(a*a+b*b<=1){hit=k;break}
    }
    var fb=$('#fb');
    if(hit>-1&&!ZONES[hit].used){
      var z2=ZONES[hit];
      z2.used=true;s.x=z2.cx;s.y=z2.cy;s.rot=z2.rot;s.done=true;placed++;
      pads[i].classList.add('placed');paint(i);
      if(placed===2){
        cur.done=true;
        fb.className='fb good';fb.textContent='두 장 모두 붙였습니다. AED가 심장 리듬을 분석합니다.';
        solve(pctFrom(cur.wrong,cur.hint,st.pen));
        $('#after').innerHTML=explainBox(st,false);bindNext();
      }else{
        fb.className='fb good';fb.textContent='한 장 붙였어요. 나머지 한 장도 붙이세요.';
      }
      return;
    }
    s.x=HOME[i].x;s.y=HOME[i].y;s.rot=0;paint(i);
    if(hit>-1){fb.className='fb bad';fb.textContent='그 자리에는 이미 패드가 붙어 있어요. 다른 위치에 붙여 보세요.';return}
    // outside any zone: it only counts as a wrong spot when the pad was left on the body
    if(lastY<400&&lastX>20&&lastX<340){
      cur.wrong++;
      fb.className='fb bad';fb.textContent='붙이는 위치가 맞지 않아요. 패드는 심장을 사이에 두고 붙입니다. (-'+st.pen+'%)';
      el.classList.remove('shake');void el.offsetWidth;el.classList.add('shake');
    }else{
      fb.className='fb';fb.textContent='패드를 환자의 가슴 위에 놓아야 해요.';
    }
  }
  var lastX=0,lastY=0;
  [0,1].forEach(function(i){
    setup(i);
    var g=pads[i];
    g.addEventListener('pointerdown',function(e){
      if(cur.done||S2[i].done)return;
      e.preventDefault();
      var p=toSvg(e);
      drag={i:i,dx:p.x-S2[i].x,dy:p.y-S2[i].y};
      lastX=S2[i].x;lastY=S2[i].y;
      g.classList.add('drag');
      try{g.setPointerCapture(e.pointerId)}catch(err){}
    });
    g.addEventListener('pointermove',function(e){
      if(!drag||drag.i!==i)return;
      var p=toSvg(e);
      S2[i].x=clamp(p.x-drag.dx,28,332);S2[i].y=clamp(p.y-drag.dy,24,476);
      lastX=S2[i].x;lastY=S2[i].y;paint(i);
    });
    function end(){
      if(!drag||drag.i!==i)return;
      drag=null;g.classList.remove('drag');drop(i);
    }
    g.addEventListener('pointerup',end);
    g.addEventListener('pointercancel',end);
    g.addEventListener('keydown',function(e){
      if(cur.done||S2[i].done)return;
      var d=e.shiftKey?30:10,s=S2[i];
      if(e.key==='ArrowLeft')s.x=clamp(s.x-d,28,332);
      else if(e.key==='ArrowRight')s.x=clamp(s.x+d,28,332);
      else if(e.key==='ArrowUp')s.y=clamp(s.y-d,24,476);
      else if(e.key==='ArrowDown')s.y=clamp(s.y+d,24,476);
      else if(e.key==='Enter'||e.key===' '){e.preventDefault();lastX=s.x;lastY=s.y;drop(i);return}
      else return;
      e.preventDefault();lastX=s.x;lastY=s.y;paint(i);
    });
  });
  bindHint(st);
  var hb=$('#hint');
  if(hb)hb.addEventListener('click',function(){ZONES.forEach(function(z,i){if(!z.used)$('#zone'+i).removeAttribute('hidden')})});
}

/* order */
function viewOrder(st,el){
  var order=shuffle(st.steps.map(function(_,i){return i}));
  var picked=[];
  el.innerHTML=head(st)+
   '<div><div class="eyebrow">지금까지 고른 순서</div><ol class="seq" id="seq"><li class="empty" style="display:block;border-style:dashed;border-color:var(--line);background:none">아직 고른 카드가 없습니다.</li></ol></div>'+
   '<div class="steps" id="cards"></div><div class="fb" id="fb" role="status"></div><div id="after"></div>'+hintHtml(st);
  function draw(){
    var h='';
    order.forEach(function(i){
      if(picked.indexOf(i)>-1)return;
      h+='<button class="opt" type="button" data-i="'+i+'"><span>'+esc(st.steps[i])+'</span></button>';
    });
    $('#cards').innerHTML=h;
    $('#seq').innerHTML=picked.length?picked.map(function(i,k){return '<li><b>'+(k+1)+'</b><span>'+esc(st.steps[i])+'</span></li>'}).join(''):'<li style="border-style:dashed;border-color:var(--line);background:none" class="muted">아직 고른 카드가 없습니다.</li>';
    $('#cards').querySelectorAll('.opt').forEach(function(b){
      b.addEventListener('click',function(){
        if(cur.done)return;
        var i=+b.getAttribute('data-i');
        if(i===picked.length){
          picked.push(i);
          if(picked.length===st.steps.length){
            cur.done=true;draw();
            $('#fb').className='fb good';$('#fb').textContent='순서가 맞습니다. AED 잠금이 풀렸어요.';
            solve(pctFrom(cur.wrong,cur.hint,st.pen));
            $('#after').innerHTML=explainBox(st,false);bindNext();
          }else{draw();$('#fb').className='fb';$('#fb').textContent=''}
        }else{
          cur.wrong++;
          $('#fb').className='fb bad';$('#fb').textContent='지금 할 순서가 아니에요. (-'+st.pen+'%)';
          el.classList.remove('shake');void el.offsetWidth;el.classList.add('shake');
        }
      });
    });
  }
  draw();bindHint(st);
}

/* lock */
function viewLock(st,el){
  var h=head(st)+'<div class="code panel">';
  st.cells.forEach(function(c){
    h+='<div class="cell"><label class="f" for="'+c.id+'" style="margin:0">'+esc(c.label)+'</label><input class="txt" id="'+c.id+'" inputmode="numeric" maxlength="3" autocomplete="off"></div>';
  });
  h+='<div class="row"><button class="btn primary" id="try" type="button">잠금 해제</button></div></div>'+
     '<div class="fb" id="fb" role="status"></div><div id="after"></div>'+hintHtml(st);
  el.innerHTML=h;
  $('#try').addEventListener('click',function(){
    if(cur.done)return;
    var ok=true;
    st.cells.forEach(function(c){
      var v=$('#'+c.id).value.trim();
      var good=(v===c.ans);
      $('#'+c.id).style.borderColor=good?'var(--ok)':'var(--bad)';
      if(!good)ok=false;
    });
    if(ok){
      cur.done=true;
      $('#try').disabled=true;
      $('#fb').className='fb good';$('#fb').textContent='딸깍. 마지막 잠금이 열렸습니다.';
      solve(pctFrom(cur.wrong,cur.hint,st.pen));
      $('#after').innerHTML=explainBox(st,true);bindNext();
    }else{
      cur.wrong++;
      $('#fb').className='fb bad';$('#fb').textContent='틀린 칸이 있어요. 붉은 칸을 단서 노트와 비교해 보세요. (-'+st.pen+'%)';
      el.classList.remove('shake');void el.offsetWidth;el.classList.add('shake');
    }
  });
  bindHint(st);
}

/* ---------- result ---------- */
function grade(f){
  if(f>=90)return '골든타임 히어로';
  if(f>=75)return '생명 지킴이';
  if(f>=55)return '견습 구조대원';
  return '한 번 더 연습';
}
function finish(){
  S.over=true;clearInterval(timer);metroStop();
  var t=elapsed();
  var bonus=t<=300?10:(t>=600?0:Math.round(10*(600-t)/300));
  var base=score();
  var total=Math.min(100,base+bonus);
  var best=total;
  try{
    var k='gt-escape-best',prev=+localStorage.getItem(k)||0;
    best=Math.max(prev,total);localStorage.setItem(k,String(best));
  }catch(e){}
  // areas
  var ar=AREAS.map(function(n){
    var ids=[];STAGES.forEach(function(s,i){if(s.area===n)ids.push(i)});
    var sum=0;ids.forEach(function(i){sum+=S.res[i].pct});
    return {n:n,v:Math.round(Math.min(100,sum/ids.length))};
  });
  var weakest=ar.slice().sort(function(a,b){return a.v-b.v})[0];
  var cm=total>=90?'골든타임 안에 모든 잠금을 풀었습니다. 신고, 압박, AED로 이어지는 생존의 사슬을 정확히 이해하고 있어요.':
         total>=75?'핵심 흐름은 잘 알고 있어요. 아래 오답 노트의 항목만 다시 확인하면 더 단단해집니다.':
         total>=55?'중요한 단계 일부에서 망설임이 있었어요. 오답 노트를 읽고 한 번 더 도전해 보세요.':
         '연습이 더 필요해요. 단서 노트의 숫자를 소리 내어 외우고 다시 도전해 봅시다.';
  var rows=STAGES.map(function(s,i){
    var r=S.res[i];
    return '<tr><td>'+(i+1)+'. '+esc(s.tag)+'</td><td class="n">'+r.wrong+'</td><td class="n">'+(r.hint?'사용':'-')+'</td><td class="n">'+r.pts+' / '+s.max+'</td></tr>';
  }).join('');
  var rev=[];
  STAGES.forEach(function(s,i){
    var r=S.res[i];
    if(s.id==='rhythm'){
      if(r.pct<80)rev.push('<li><b>'+esc(s.tag)+'</b><br>'+esc(s.explain)+'</li>');
    }else if(r.wrong>0){
      rev.push('<li><b>'+esc(s.tag)+'</b> (오답 '+r.wrong+'회)<br>'+esc(s.explain)+'</li>');
    }
  });
  var areaHtml=ar.map(function(a){return '<div class="area"><span>'+esc(a.n)+'</span><div class="tr"><i class="'+(a.v<60?'low':'')+'" style="width:'+a.v+'%"></i></div><span class="v">'+a.v+'%</span></div>'}).join('');
  var el=$('#s-result');
  el.innerHTML=
   '<div class="eyebrow">비상문이 열렸습니다</div>'+
   '<h2 class="title" style="font-size:clamp(2rem,8vw,3rem)">탈출 성공, <span>'+esc(S.nick)+'</span></h2>'+
   '<div class="score-big"><b class="mono">'+total+'</b><span class="muted">/ 100점</span></div>'+
   '<div class="grade">'+esc(grade(total))+'</div>'+
   '<p class="muted">소요 시간 <span class="mono">'+fmt(t)+'</span> · 시간 보너스 +'+bonus+' · 이 기기 최고 기록 '+best+'점</p>'+
   '<div class="panel"><p>'+esc(cm)+'</p><p class="muted" style="margin-top:6px">가장 보완할 영역은 <b style="color:var(--ink)">'+esc(weakest.n)+'</b>('+weakest.v+'%)입니다.</p></div>'+
   '<section class="sec"><h3>점수 내역</h3><div class="tbl-wrap"><table class="tbl"><thead><tr><th>잠금</th><th class="n">오답</th><th class="n">힌트</th><th class="n">점수</th></tr></thead><tbody>'+rows+
     '<tr><td>시간 보너스</td><td class="n">-</td><td class="n">-</td><td class="n">'+bonus+' / 10</td></tr>'+
     '<tr><td><b>합계</b></td><td class="n"></td><td class="n"></td><td class="n"><b>'+total+' / 100</b></td></tr></tbody></table></div></section>'+
   '<section class="sec"><h3>영역별 숙련도</h3>'+areaHtml+'</section>'+
   '<section class="sec"><h3>오답 복습 노트</h3>'+(rev.length?'<ul class="review">'+rev.join('')+'</ul>':'<p class="muted">틀린 문제가 없습니다.</p>')+'</section>'+
   '<section class="sec"><h3>우리 조 토의 가이드</h3><ol class="disc"><li>현장에서 "도와주세요" 대신 사람을 지목하려면 어떻게 말해야 할까요?</li><li>압박은 약 2분마다 교대하는 것이 좋습니다. 왜 그럴까요?</li><li>선뜻 나서기 어렵게 만드는 두려움은 무엇이고, 선한 사마리아인 법은 어떤 도움이 될까요?</li></ol></section>'+
   '<p class="muted">화면을 캡처해 두면 결과를 저장할 수 있어요.</p>'+
   '<div class="row"><button class="btn primary" id="again" type="button">다시 도전</button><button class="btn" id="home" type="button">처음으로</button></div>';
  $('#s-game').hidden=true;el.hidden=false;
  window.scrollTo(0,0);
  $('#again').addEventListener('click',function(){startGame(S.nick)});
  $('#home').addEventListener('click',function(){el.hidden=true;$('#s-start').hidden=false;window.scrollTo(0,0)});
}

/* ---------- start ---------- */
function begin(){
  var v=$('#nick').value.trim();
  if(!v){$('#nick-err').textContent='별명을 입력해 주세요.';$('#nick').focus();return}
  $('#nick-err').textContent='';
  try{ac=ac||new (window.AudioContext||window.webkitAudioContext)();if(ac.state==='suspended')ac.resume()}catch(e){}
  startGame(v);
}
$('#go').addEventListener('click',begin);
$('#nick').addEventListener('keydown',function(e){if(e.key==='Enter')begin()});
window.__gt={analyzeTaps:analyzeTaps,rateScore:rateScore,regScore:regScore};
})();
</script>

</body></html>
