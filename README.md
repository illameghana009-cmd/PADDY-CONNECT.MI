# PADDY-CONNECT.MI
Rice Mill Connect is a digital platform that connects rice mill owners directly with customers. It helps customers find nearby rice mills, compare rice prices, check rice varieties and stock availability, and place orders easily. It also helps mill owners promote their businesses and reach more customers through digital technology.
<!doctype html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Paddy Connect</title>

<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Raleway:wght@300;500;700&family=Roboto:wght@400;500;700&family=Noto+Sans+Telugu:wght@400;600&family=Noto+Sans+Devanagari:wght@400;600&family=Noto+Sans+Tamil:wght@400;600&family=Noto+Sans+Kannada:wght@400;600&display=swap">

<style>
:root{
  --font-d:'Raleway','Noto Sans Telugu','Noto Sans Devanagari','Noto Sans Tamil','Noto Sans Kannada',system-ui,sans-serif;
  --font-b:'Roboto','Noto Sans Telugu','Noto Sans Devanagari','Noto Sans Tamil','Noto Sans Kannada',system-ui,sans-serif;
  --bg:#e8ecdc;
  --surface:#fafbf4;
  --card:#ffffff;
  --sunk:#eff2e3;
  --ink:#1b2515;
  --muted:#566349;
  --line:#dce2cd;
  --paddy:#3a5a20;
  --paddy-ink:#ffffff;
  --paddy-soft:#e1ebcf;
  --grain:#b98512;
  --grain-soft:#f7ecc8;
  --sun:#d9621f;
  --ok:#2c7430;
  --ok-bg:#dbeed5;
  --warn:#8f6200;
  --warn-bg:#fbebc2;
  --bad:#a8321d;
  --bad-bg:#f8dcd5;
  --bezel:#10170b;
  --shadow:0 40px 70px -30px rgba(20,35,10,.45);
}

*{box-sizing:border-box}

body{
  background:var(--bg);
  color:var(--ink);
  font-family:var(--font-b);
  padding:24px 16px 48px;
  line-height:1.45;
}

button{
  font:inherit;
  color:inherit;
  background:none;
  border:0;
  padding:0;
  cursor:pointer;
}

input,textarea,select{font:inherit}

:focus-visible{
  outline:2px solid var(--paddy);
  outline-offset:2px;
}

.stage{
  max-width:1240px;
  margin:0 auto;
  display:grid;
  gap:32px;
}

.device{
  order:-1;
  display:flex;
  justify-content:center;
  min-width:0;
}

@media (min-width:900px){
  .stage{
    grid-template-columns:300px minmax(0,1fr);
    gap:48px;
  }
  .device{order:0}
  .panel{
    position:sticky;
    top:24px;
    align-self:start;
  }
}

/* Review panel */

.panel h1{
  font-family:var(--font-d);
  font-weight:300;
  font-size:34px;
  letter-spacing:.04em;
  margin:0 0 4px;
  line-height:1.1;
}

.panel .tag{
  color:var(--muted);
  font-style:italic;
  margin:0 0 20px;
}

.panel h2{
  font-size:11px;
  letter-spacing:.14em;
  text-transform:uppercase;
  color:var(--muted);
  margin:22px 0 8px;
  font-weight:700;
}

.panel .grp{
  display:flex;
  flex-wrap:wrap;
  gap:6px;
}

.pb{
  padding:7px 11px;
  border:1px solid var(--line);
  border-radius:8px;
  font-size:13px;
  background:var(--card);
}

.pb.on{
  background:var(--paddy);
  color:var(--paddy-ink);
  border-color:var(--paddy);
}

.panel .hint{
  font-size:13px;
  color:var(--muted);
  margin:18px 0 0;
  max-width:34ch;
}

/* Phone */

.zw{
  width:min(100%,400px);
  min-width:0;
}

.phone{
  width:100%;
  height:840px;
  background:var(--bezel);
  border-radius:48px;
  padding:10px;
  box-shadow:var(--shadow);
}

@media (max-width:899px){
  .phone{
    height:min(840px,calc(100svh - 48px));
    min-height:620px;
  }
}

.screen{
  height:100%;
  background:var(--surface);
  border-radius:38px;
  overflow:hidden;
  display:flex;
  flex-direction:column;
  position:relative;
  isolation:isolate;
}

.status{
  height:44px;
  flex:none;
  display:flex;
  align-items:center;
  justify-content:space-between;
  padding:0 26px;
  font-size:13px;
  font-weight:700;
  background:var(--surface);
  position:relative;
  z-index:3;
}

.status .sg{
  display:flex;
  gap:5px;
  align-items:center;
}

.status .sg i{
  display:block;
  width:4px;
  background:currentColor;
  border-radius:1px;
}

.screen.splash .status{
  background:#e8742a;
  color:#fff;
}

#scr{
  flex:1;
  min-height:0;
  overflow-y:auto;
  overflow-x:hidden;
  display:flex;
  flex-direction:column;
  scrollbar-width:thin;
}

.view-pad{
  padding:8px 20px 20px;
  display:flex;
  flex-direction:column;
  gap:14px;
}

.foot{
  margin-top:auto;
  position:sticky;
  bottom:0;
  padding:12px 20px 16px;
  background:var(--surface);
  border-top:1px solid var(--line);
}

nav#nav{
  flex:none;
  display:flex;
  border-top:1px solid var(--line);
  background:var(--surface);
  padding:6px 6px 14px;
}

nav#nav button{
  flex:1;
  display:flex;
  flex-direction:column;
  align-items:center;
  gap:2px;
  padding:6px 2px;
  font-size:10.5px;
  color:var(--muted);
  border-radius:10px;
  min-width:0;
  text-align:center;
  line-height:1.2;
}

nav#nav button.on{
  color:var(--paddy);
  font-weight:700;
}

.ic{
  width:20px;
  height:20px;
  fill:none;
  stroke:currentColor;
  stroke-width:2;
  stroke-linecap:round;
  stroke-linejoin:round;
  flex:none;
}

h1,h2,h3{
  font-family:var(--font-d);
  font-weight:500;
  margin:0;
  line-height:1.2;
}

.screen h1{font-size:26px}
.screen h2{font-size:17px}

.sub{
  color:var(--muted);
  margin:0;
  font-size:14px;
}

.note{
  color:var(--muted);
  font-size:11.5px;
  text-align:center;
  margin:4px 20px 18px;
}

.btn{
  display:flex;
  align-items:center;
  justify-content:center;
  gap:8px;
  background:var(--paddy);
  color:var(--paddy-ink);
  border-radius:12px;
  padding:11px 16px;
  font-weight:700;
  font-size:14px;
  width:100%;
  text-align:center;
}

.btn.lg{
  padding:14px 18px;
  font-size:15px;
}

.btn.ghost{
  background:var(--card);
  color:var(--paddy);
  border:1.5px solid var(--paddy);
}

.card{
  background:var(--card);
  border:1px solid var(--line);
  border-radius:14px;
  padding:14px;
}

.pill{
  display:inline-flex;
  align-items:center;
  gap:5px;
  font-size:11.5px;
  font-weight:700;
  padding:3px 9px;
  border-radius:99px;
}

.chips{
  display:flex;
  gap:8px;
  overflow-x:auto;
  padding-bottom:2px;
}

.chip{
  flex:none;
  padding:7px 13px;
  border-radius:99px;
  border:1px solid var(--line);
  background:var(--card);
  font-size:13px;
}

.seg{
  display:flex;
  background:var(--sunk);
  border-radius:11px;
  padding:3px;
  gap:3px;
}

.stepper{
  display:flex;
  align-items:center;
  gap:6px;
}

.field{
  display:flex;
  flex-direction:column;
  gap:5px;
  font-size:12px;
  color:var(--muted);
  font-weight:700;
}

/* Splash screen */

.splash{
  display:flex;
  flex-direction:column;
  min-height:100%;
}

.sp-copy{
  padding:18px 24px 24px;
  display:flex;
  flex-direction:column;
  gap:10px;
  margin-top:auto;
}

.sp-brand{
  font-family:var(--font-d);
  font-weight:300;
  font-size:38px;
  letter-spacing:.05em;
  line-height:1.05;
}

/* Language and role */

.hd-ic{
  width:48px;
  height:48px;
  border-radius:14px;
  background:var(--paddy-soft);
  color:var(--paddy);
  display:grid;
  place-items:center;
}

.lang{
  display:flex;
  align-items:center;
  gap:12px;
  width:100%;
  padding:13px 14px;
  border:1.5px solid var(--line);
  border-radius:13px;
  background:var(--card);
}

.stack{
  display:flex;
  flex-direction:column;
  gap:9px;
}

.role{
  display:flex;
  gap:14px;
  align-items:center;
  width:100%;
  padding:16px;
  border:1.5px solid var(--line);
  border-radius:16px;
  background:var(--card);
}

/* Customer section */

.top{
  padding:6px 20px 12px;
  display:flex;
  flex-direction:column;
  gap:12px;
}

.loc{
  display:flex;
  align-items:center;
  gap:6px;
  color:var(--paddy);
  font-weight:700;
  font-size:13px;
}

.search{
  display:flex;
  align-items:center;
  gap:9px;
  border:1.5px solid var(--line);
  border-radius:12px;
  padding:0 12px;
  background:var(--card);
  color:var(--muted);
}

.search input{
  border:0;
  outline:0;
  background:none;
  padding:12px 0;
  width:100%;
  color:var(--ink);
  font-size:14px;
}

.list{
  padding:0 20px;
  display:flex;
  flex-direction:column;
  gap:12px;
}
.list{padding:0 20px;display:flex;flex-direction:column;gap:12px}
.mill{display:flex;gap:12px;width:100%;padding:10px;border:1px solid var(--line);border-radius:16px;background:var(--card)}
.thumb{width:92px;border-radius:11px;overflow:hidden;flex:none;align-self:stretch;min-height:92px}
.thumb svg{width:100%;height:100%;display:block}
.mi{flex:1;min-width:0;display:flex;flex-direction:column;gap:5px}
.mn{font-weight:700;font-size:15px;display:flex;gap:6px;align-items:flex-start;line-height:1.25}
.vf{color:var(--paddy);flex:none;margin-top:1px}
.meta{display:flex;align-items:center;gap:6px;font-size:12.5px;color:var(--muted);flex-wrap:wrap}
.meta .rt{display:inline-flex;align-items:center;gap:3px;color:var(--grain);font-weight:700}
.dot{width:3px;height:3px;border-radius:50%;background:var(--muted)}
.vrow{display:flex;gap:6px;align-items:center}
.vrow .vb{position:relative;line-height:0}
.vrow .vb i{position:absolute;right:-1px;top:-1px;width:9px;height:9px;border-radius:50%;border:2px solid var(--card)}
.vb i.ok{background:var(--ok)}.vb i.warn{background:var(--warn)}.vb i.bad{background:var(--bad)}
.from{font-size:13px;color:var(--muted)}
.from b{color:var(--ink);font-size:15px}
.cover{position:relative;height:178px;flex:none}
.cover svg{width:100%;height:100%;display:block}
.cbtn{position:absolute;top:10px;left:14px;width:36px;height:36px;border-radius:50%;background:var(--surface);display:grid;place-items:center;box-shadow:0 2px 8px rgba(0,0,0,.25)}
.sheetbody{padding:14px 20px 20px;display:flex;flex-direction:column;gap:14px}
.vrow-sel{display:flex;align-items:center;gap:12px;width:100%;padding:10px 12px;border:1.5px solid var(--line);border-radius:13px;background:var(--card)}
.vrow-sel.sel{border-color:var(--paddy);background:var(--paddy-soft)}
.vrow-sel .vn{flex:1;min-width:0}
.vrow-sel .vn b{display:block;font-size:14.5px}
.vrow-sel .pr{font-weight:700;font-variant-numeric:tabular-nums;font-size:15px;text-align:right}
.vrow-sel .pr small{display:block;font-weight:400;color:var(--muted);font-size:11px}
.vrow-sel.out{opacity:.7}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.rev{display:flex;gap:10px}
.av{width:34px;height:34px;border-radius:50%;background:var(--paddy-soft);color:var(--paddy);display:grid;place-items:center;font-weight:700;flex:none}
.rev p{margin:2px 0 0;font-size:13px}
.stars{display:inline-flex;color:var(--grain)}
.row{display:flex;align-items:center;justify-content:space-between;gap:10px}
.sum{display:flex;flex-direction:column;gap:8px;font-size:14px}
.sum .row.t{font-size:17px;font-weight:700;border-top:1px dashed var(--line);padding-top:10px}
.big{font-variant-numeric:tabular-nums}
.rank{width:26px;height:26px;border-radius:8px;background:var(--sunk);display:grid;place-items:center;font-weight:700;font-size:13px;flex:none}
.rank.first{background:var(--paddy);color:var(--paddy-ink)}
.crow{display:flex;gap:11px;align-items:center;width:100%;padding:12px;border:1px solid var(--line);border-radius:14px;background:var(--card)}
.crow .cn{flex:1;min-width:0;display:flex;flex-direction:column;gap:4px}
.crow .cn b{font-size:14px;line-height:1.25}
.crow .cp{text-align:right;display:flex;flex-direction:column;gap:4px;align-items:flex-end}
.crow .cp b{font-size:19px;font-variant-numeric:tabular-nums}
.best{background:var(--paddy-soft);border-radius:14px;padding:14px;display:flex;gap:12px;align-items:center}
.best .ic{width:26px;height:26px;color:var(--paddy)}
.track{display:grid;grid-template-columns:repeat(4,1fr);gap:4px;margin-top:10px}
.track div{display:flex;flex-direction:column;align-items:center;gap:5px;font-size:10px;color:var(--muted);text-align:center;position:relative;line-height:1.2}
.track div::before{content:"";width:100%;height:3px;background:var(--line);position:absolute;top:8px;left:-50%;z-index:0}
.track div:first-child::before{display:none}
.track i{width:19px;height:19px;border-radius:50%;background:var(--line);display:grid;place-items:center;position:relative;z-index:1;color:var(--paddy-ink)}
.track i .ic{width:11px;height:11px;stroke-width:3}
.track div.done i,.track div.done::before{background:var(--paddy)}
.track div.done{color:var(--ink)}
.success{width:84px;height:84px;border-radius:50%;background:var(--paddy);color:var(--paddy-ink);display:grid;place-items:center;margin:10px auto 0}
.success .ic{width:44px;height:44px;stroke-width:3}

/* owner */
.stat{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}
.stat div{background:var(--card);border:1px solid var(--line);border-radius:13px;padding:11px 10px;display:flex;flex-direction:column;gap:3px;min-width:0}
.stat b{font-size:22px;font-family:var(--font-d);font-variant-numeric:tabular-nums}
.stat span{font-size:11px;color:var(--muted);line-height:1.2}
.act{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.act button{display:flex;gap:10px;align-items:center;padding:13px;border-radius:13px;border:1px solid var(--line);background:var(--card);font-weight:700;font-size:13.5px;line-height:1.25}
.act .ic{color:var(--paddy)}
.bar{fill:var(--paddy)}.bar.hi{fill:var(--grain)}.bl{fill:var(--muted);font-size:10px;font-family:var(--font-b)}.bv{fill:var(--ink);font-size:10px;font-weight:700;font-family:var(--font-b)}
.dist{display:flex;align-items:center;gap:8px;font-size:12px;color:var(--muted)}
.dist .tr{flex:1;height:7px;border-radius:5px;background:var(--sunk);overflow:hidden}
.dist .tr i{display:block;height:100%;background:var(--grain);border-radius:5px}
.sw{width:44px;height:26px;border-radius:99px;background:var(--line);position:relative;flex:none;transition:background .15s}
.sw::after{content:"";position:absolute;left:3px;top:3px;width:20px;height:20px;border-radius:50%;background:#fff;transition:transform .15s;box-shadow:0 1px 3px rgba(0,0,0,.3)}
.sw.on{background:var(--paddy)}.sw.on::after{transform:translateX(18px)}
.srow{display:flex;flex-direction:column;gap:10px}
.srow .h{display:flex;gap:10px;align-items:center}
.srow .h b{flex:1;font-size:14.5px}
.lbl{font-size:11.5px;color:var(--muted);font-weight:700;text-transform:uppercase;letter-spacing:.06em}
.upload{border:1.5px dashed var(--line);border-radius:12px;height:96px;display:grid;place-items:center;color:var(--muted);font-size:13px;gap:4px;text-align:center}
.enq{display:flex;flex-direction:column;gap:8px}
.live{font-size:11px;color:var(--ok);font-weight:700;display:inline-flex;gap:5px;align-items:center}
.live i{width:7px;height:7px;border-radius:50%;background:var(--ok)}

/* chat sheet + toast */
#sheet{position:absolute;inset:0;z-index:20;display:none;flex-direction:column;justify-content:flex-end;background:rgba(10,16,6,.5)}
#sheet.on{display:flex}
.chat{background:var(--surface);border-radius:26px 26px 0 0;height:78%;display:flex;flex-direction:column;overflow:hidden}
.chat .ch{display:flex;align-items:center;gap:10px;padding:14px 16px;border-bottom:1px solid var(--line)}
.chat .ch b{display:block;font-size:14.5px;line-height:1.2}
.chat .ch small{color:var(--ok);font-weight:700;font-size:11.5px}
.msgs{flex:1;overflow-y:auto;padding:14px 16px;display:flex;flex-direction:column;gap:8px}
.msg{max-width:80%;padding:9px 12px;border-radius:14px;font-size:13.5px;background:var(--card);border:1px solid var(--line);align-self:flex-start}
.msg.me{align-self:flex-end;background:var(--paddy);color:var(--paddy-ink);border-color:var(--paddy)}
.qr{padding:0 16px 8px;display:flex;gap:7px;overflow-x:auto;scrollbar-width:none}
.cin{display:flex;gap:8px;padding:8px 14px 18px;border-top:1px solid var(--line)}
.cin input{flex:1;border:1.5px solid var(--line);border-radius:12px;padding:10px 12px;background:var(--card);min-width:0;color:var(--ink)}
.cin button{width:44px;border-radius:12px;background:var(--paddy);color:var(--paddy-ink);display:grid;place-items:center}
#toast{position:absolute;left:50%;bottom:92px;transform:translate(-50%,16px);background:var(--ink);color:var(--surface);padding:10px 16px;border-radius:99px;font-size:13px;font-weight:700;opacity:0;pointer-events:none;transition:opacity .2s,transform .2s;z-index:30;max-width:88%;text-align:center}
#toast.on{opacity:1;transform:translate(-50%,0)}
@media (prefers-reduced-motion:reduce){#toast,.sw,.sw::after{transition:none}}
</style>

<svg width="0" height="0" style="position:absolute" aria-hidden="true" focusable="false"><defs>
<linearGradient id="gWood" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#d8b983"/><stop offset="1" stop-color="#9a7343"/></linearGradient>
<linearGradient id="gSlate" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#b3c1c4"/><stop offset="1" stop-color="#6f8389"/></linearGradient>
<linearGradient id="gBowl" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#6f8088"/><stop offset=".55" stop-color="#3d4c54"/><stop offset="1" stop-color="#27323a"/></linearGradient>
<linearGradient id="gSky0" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#e8742a"/><stop offset=".6" stop-color="#f6b445"/><stop offset="1" stop-color="#fbe08a"/></linearGradient>
<linearGradient id="gSky1" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#c9632f"/><stop offset=".6" stop-color="#efa04a"/><stop offset="1" stop-color="#f8d98f"/></linearGradient>
<linearGradient id="gSky2" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#d9553a"/><stop offset=".6" stop-color="#f2a14e"/><stop offset="1" stop-color="#fbd98a"/></linearGradient>
<linearGradient id="gSky3" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#6aa0c4"/><stop offset=".6" stop-color="#bcd8e3"/><stop offset="1" stop-color="#f6e7b8"/></linearGradient>
<linearGradient id="gBrick" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#9b4a32"/><stop offset="1" stop-color="#6e301f"/></linearGradient>
<linearGradient id="gTin" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#c9d1d4"/><stop offset="1" stop-color="#7b8a90"/></linearGradient>
<linearGradient id="gField" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#9dbb3d"/><stop offset="1" stop-color="#2f5a1c"/></linearGradient>
<linearGradient id="gSack" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#d9c9a0"/><stop offset=".5" stop-color="#f1e6c6"/><stop offset="1" stop-color="#bba878"/></linearGradient>
<radialGradient id="gSun"><stop offset="0" stop-color="#fffbe0"/><stop offset=".35" stop-color="#ffe9a0" stop-opacity=".8"/><stop offset="1" stop-color="#ffd36b" stop-opacity="0"/></radialGradient>
<radialGradient id="gVig" cx=".5" cy=".5" r=".75"><stop offset=".55" stop-color="#000" stop-opacity="0"/><stop offset="1" stop-color="#000" stop-opacity=".38"/></radialGradient>
<filter id="fBlur" x="-30%" y="-30%" width="160%" height="160%"><feGaussianBlur stdDeviation="3.5"/></filter>
<filter id="fBlur2" x="-30%" y="-60%" width="160%" height="220%"><feGaussianBlur stdDeviation="1.4"/></filter>
<filter id="fGrain" x="0" y="0" width="100%" height="100%"><feTurbulence type="fractalNoise" baseFrequency=".85" numOctaves="2" stitchTiles="stitch"/><feColorMatrix type="matrix" values="0 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 1.4 -.5"/></filter>
</defs></svg>
<div class="stage">
  <aside class="panel">
    <h1>PADDY CONNECT</h1>
    <p class="tag">From Paddy Fields to Your Doorstep</p>
    <h2>Phone size</h2>
    <div class="grp zbar" id="zbar"></div>
    <h2>Jump to a screen</h2>
    <div id="jump"></div>
    <p class="hint">Place an order from Sri Lakshmi Rice Mill as a customer, then open the mill owner side to accept it. Price and stock changes made by the owner show up in the customer app straight away. All names, prices and ratings are sample data.</p>
  </aside>
  <main class="device">
    <div class="zw" id="zw">
      <div class="phone">