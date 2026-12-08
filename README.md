<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>골든타임 탈출</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700;900&family=JetBrains+Mono:wght@500;700&display=swap">
<style>
:root{
  color-scheme:light;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
  --bg:#eef1f3; --surface:#ffffff; --ink:#101c26; --muted:#566674; --line:#cfd7dd;
  --red:#d4232f; --red-ink:#ffffff; --teal:#0b7a80; --ok:#1c7a3f; --warn:#9a5b00; --bad:#b3202a;
  --soft:#e3e9ed;
  --f-body:'Noto Sans KR','Apple SD Gothic Neo','Malgun Gothic',system-ui,sans-serif;
  --f-mono:'JetBrains Mono',ui-monospace,Menlo,Consolas,monospace;
}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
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
body{
  margin:0;
  background:var(--bg);color:var(--ink);font-family:var(--f-body);font-size:16px;line-height:1.6;
  padding-block:20px 48px;
  padding-left:max(16px,env(safe-area-inset-left,0px));
  padding-right:max(16px,env(safe-area-inset-right,0px));
}
img{max-width:100%}
[hidden]:not([hidden=until-found i]){display:none!important}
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
.tbl
