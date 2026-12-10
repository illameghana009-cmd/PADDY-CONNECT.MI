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
        <div class="screen" id="screen">
          <div class="status"><span>9:41</span><span class="sg"><i style="height:5px"></i><i style="height:8px"></i><i style="height:11px"></i><i style="height:14px"></i></span></div>
          <div id="scr"></div>
          <nav id="nav"></nav>
          <div id="sheet"></div>
          <div id="toast" role="status" aria-live="polite"></div>
        </div>
      </div>
    </div>
  </main>
</div>

<script>
(function(){
var $=function(s){return document.querySelector(s)};
var LANGS=[['en','English','English'],['te','తెలుగు','Telugu'],['hi','हिन्दी','Hindi'],['ta','தமிழ்','Tamil'],['kn','ಕನ್ನಡ','Kannada']];
var LI={en:0,te:1,hi:2,ta:3,kn:4};
/* order of every array: en, te, hi, ta, kn */
var T={
chooseLang:['Choose your language','మీ భాషను ఎంచుకోండి','अपनी भाषा चुनें','உங்கள் மொழியைத் தேர்ந்தெடுக்கவும்','ನಿಮ್ಮ ಭಾಷೆಯನ್ನು ಆರಿಸಿ'],
langHint:['You can change this anytime in Settings','సెట్టింగ్స్‌లో ఎప్పుడైనా మార్చుకోవచ్చు','आप इसे सेटिंग्स में कभी भी बदल सकते हैं','இதை அமைப்புகளில் எப்போது வேண்டுமானாலும் மாற்றலாம்','ಇದನ್ನು ಸೆಟ್ಟಿಂಗ್ಸ್‌ನಲ್ಲಿ ಯಾವಾಗ ಬೇಕಾದರೂ ಬದಲಾಯಿಸಬಹುದು'],
cont:['Continue','కొనసాగించండి','जारी रखें','தொடரவும்','ಮುಂದುವರಿಸಿ'],
who:['Who are you?','మీరు ఎవరు?','आप कौन हैं?','நீங்கள் யார்?','ನೀವು ಯಾರು?'],
customer:['Customer','కస్టమర్','ग्राहक','வாடிக்கையாளர்','ಗ್ರಾಹಕ'],
customerSub:['Find mills, compare prices, order rice','మిల్లులను కనుగొనండి, ధరలను పోల్చండి, బియ్యం ఆర్డర్ చేయండి','मिल खोजें, दाम की तुलना करें, चावल मंगाएँ','ஆலைகளைத் தேடுங்கள், விலைகளை ஒப்பிடுங்கள், அரிசி ஆர்டர் செய்யுங்கள்','ಮಿಲ್‌ಗಳನ್ನು ಹುಡುಕಿ, ಬೆಲೆ ಹೋಲಿಸಿ, ಅಕ್ಕಿ ಆರ್ಡರ್ ಮಾಡಿ'],
owner:['Rice Mill Owner','రైస్ మిల్లు యజమాని','राइस मिल मालिक','அரிசி ஆலை உரிமையாளர்','ಅಕ್ಕಿ ಗಿರಣಿ ಮಾಲೀಕ'],
ownerSub:['List rice, update stock, manage orders','బియ్యాన్ని జాబితా చేయండి, స్టాక్ అప్డేట్ చేయండి, ఆర్డర్లు నిర్వహించండి','चावल सूचीबद्ध करें, स्टॉक अपडेट करें, ऑर्डर संभालें','அரிசியைப் பட்டியலிடுங்கள், இருப்பைப் புதுப்பியுங்கள், ஆர்டர்களை நிர்வகியுங்கள்','ಅಕ್ಕಿ ಪಟ್ಟಿ ಮಾಡಿ, ಸ್ಟಾಕ್ ನವೀಕರಿಸಿ, ಆರ್ಡರ್ ನಿರ್ವಹಿಸಿ'],
mobile:['Mobile number','మొబైల్ నంబర్','मोबाइल नंबर','மொபைல் எண்','ಮೊಬೈಲ್ ಸಂಖ್ಯೆ'],
sendOtp:['Send OTP','OTP పంపండి','OTP भेजें','OTP அனுப்பு','OTP ಕಳುಹಿಸಿ'],
enterOtp:['Enter the 4-digit OTP','4 అంకెల OTP నమోదు చేయండి','4 अंकों का OTP डालें','4 இலக்க OTP ஐ உள்ளிடவும்','4 ಅಂಕಿಯ OTP ನಮೂದಿಸಿ'],
verify:['Verify and continue','ధృవీకరించి కొనసాగండి','सत्यापित करें और आगे बढ़ें','சரிபார்த்து தொடரவும்','ಪರಿಶೀಲಿಸಿ ಮುಂದುವರಿಸಿ'],
discover:['Discover','కనుగొనండి','खोजें','கண்டறி','ಹುಡುಕಿ'],
compare:['Compare','పోల్చండి','तुलన','ஒப்பிடு','ಹೋಲಿಸಿ'],
orders:['Orders','ఆర్డర్లు','ऑर्डर','ஆர்டர்கள்','ಆರ್ಡರ್‌ಗಳು'],
profile:['Profile','ప్రొఫైల్','प्रोफ़ाइल','சுயவிவரம்','ಪ್ರೊಫೈಲ್'],
dashboard:['Dashboard','డ్యాష్‌బోర్డ్','डैशबोर्ड','டாஷ்போர்டு','ಡ್ಯಾಶ್‌ಬೋರ್ಡ್'],
products:['Products','ఉత్పత్తులు','उत्पाद','தயாரிப்புகள்','ಉತ್ಪನ್ನಗಳು'],
stock:['Stock','స్టాక్','स्टॉक','இருப்பு','ಸ್ಟಾಕ್'],
nearYou:['Near you','మీ దగ్గర','आपके पास','உங்கள் அருகில்','ನಿಮ್ಮ ಹತ್ತಿರ'],
nearby:['Rice mills near you','మీ దగ్గరి రైస్ మిల్లులు','आपके पास की राइस मिलें','உங்கள் அருகிலுள்ள அரிசி ஆலைகள்','ನಿಮ್ಮ ಹತ್ತಿರದ ಅಕ್ಕಿ ಗಿರಣಿಗಳು'],
search:['Search mills or varieties','మిల్లులు లేదా రకాలను వెతకండి','मिल या किस्म खोजें','ஆலை அல்லது ரகம் தேடு','ಮಿಲ್ ಅಥವಾ ತಳಿ ಹುಡುಕಿ'],
all:['All','అన్నీ','सभी','அனைத்தும்','ಎಲ್ಲಾ'],
inStock:['In stock','స్టాక్ ఉంది','स्टॉक में','இருப்பு உள்ளது','ಸ್ಟಾಕ್ ಇದೆ'],
limited:['Limited','పరిమితం','सीमित','குறைவு','ಸೀಮಿತ'],
outOfStock:['Out of stock','స్టాక్ లేదు','स्टॉक खत्म','இருப்பு இல்லை','ಸ್ಟಾಕ್ ಇಲ್ಲ'],
perKg:['per kg','కిలోకు','प्रति किलो','கிலோவுக்கு','ಕೆಜಿಗೆ'],
verified:['Verified','ధృవీకరించబడింది','सत्यापित','சரிபார்க்கப்பட்டது','ಪರಿಶೀಲಿತ'],
kmAway:['km away','కి.మీ. దూరం','किमी दूर','கி.மீ தொலைவு','ಕಿ.ಮೀ ದೂರ'],
varieties:['Varieties','రకాలు','किस्में','ரகங்கள்','ತಳಿಗಳು'],
reviews:['Reviews','సమీక్షలు','समीक्षाएँ','மதிப்புரைகள்','ವಿಮರ್ಶೆಗಳು'],
placeOrder:['Place order','ఆర్డర్ చేయండి','ऑर्डर करें','ஆர்டர் செய்யவும்','ಆರ್ಡರ್ ಮಾಡಿ'],
quantity:['Quantity (kg)','పరిమాణం (కిలోలు)','मात्रा (किलो)','அளவு (கிலோ)','ಪ್ರಮಾಣ (ಕೆಜಿ)'],
total:['Total','మొత్తం','कुल','மொத்தம்','ಒಟ್ಟು'],
confirmOrder:['Confirm order','ఆర్డర్ నిర్ధారించండి','ऑर्डर की पुष्टि करें','ஆர்டரை உறுதிசெய்','ಆರ್ಡರ್ ದೃಢೀಕರಿಸಿ'],
orderPlaced:['Order placed','ఆర్డర్ చేయబడింది','ऑर्डर हो गया','ஆர்டர் செய்யப்பட்டது','ಆರ್ಡರ್ ಮಾಡಲಾಗಿದೆ'],
stPlaced:['Placed','ఇచ్చారు','दिया गया','பதிவு','ಸಲ್ಲಿಸಲಾಗಿದೆ'],
stConfirmed:['Confirmed','నిర్ధారించబడింది','पुष्टि हुई','உறுதி','ದೃಢಪಟ್ಟಿದೆ'],
stReady:['Ready','సిద్ధం','तैयार','தயார்','ಸಿದ್ಧ'],
stDelivered:['Delivered','అందించబడింది','वितरित','டெலிவரி','ತಲುಪಿಸಲಾಗಿದೆ'],
track:['Track order','ఆర్డర్ ట్రాక్ చేయండి','ऑर्डर ट्रैक करें','ஆர்டரைக் கண்காணி','ಆರ್ಡರ್ ಟ್ರ್ಯಾಕ್ ಮಾಡಿ'],
history:['Order history','ఆర్డర్ చరిత్ర','ऑर्डर इतिहास','ஆர்டர் வரலாறு','ಆರ್ಡರ್ ಇತಿಹಾಸ'],
settings:['Settings','సెట్టింగ్స్','सेटिंग्स','அமைப்புகள்','ಸೆಟ್ಟಿಂಗ್ಸ್'],
language:['Language','భాష','भाषा','மொழி','ಭಾಷೆ'],
switchRole:['Switch role','పాత్ర మార్చండి','भूमिका बदलें','பங்கை மாற்று','ಪಾತ್ರ ಬದಲಿಸಿ'],
cmpTitle:['Compare prices','ధరలను పోల్చండి','दामों की तुलना','விலை ஒப்பீடு','ಬೆಲೆ ಹೋಲಿಕೆ'],
lowest:['Lowest price','తక్కువ ధర','सबसे कम दाम','குறைந்த விலை','ಕಡಿಮೆ ಬೆಲೆ'],
pickup:['Pickup','పికప్','पिकअप','பிக்அப்','ಪಿಕಪ್'],
delivery:['Delivery','డెలివరీ','डिलीवरी','டெலிவரி','ಡೆಲಿವರಿ'],
subtotal:['Subtotal','ఉప మొత్తం','उप-योग','துணை மொத்தம்','ಉಪಮೊತ್ತ'],
deliveryFee:['Delivery fee','డెలివరీ ఛార్జీ','डिलीवरी शुल्क','டெலிவரி கட்டணம்','ಡೆಲಿವರಿ ಶುಲ்க'],
newEnq:['New orders','కొత్త ఆర్డర్లు','नए ऑर्डर','புதிய ஆர்டர்கள்','ಹೊಸ ಆರ್ಡರ್‌ಗಳು'],
todayOrders:['Orders today','నేటి ఆర్డర్లు','आज के ऑर्डर','இன்றைய ஆர்டர்கள்','ಇಂದಿನ ಆರ್ಡರ್‌ಗಳು'],
stockLeft:['Stock left','మిగిలిన స్టాక్','बचा स्टॉक','மீதமுள்ள இருப்பு','ಉಳಿದ ಸ್ಟಾಕ್'],
bizProfile:['Business profile','వ్యాపార ప్రొఫైల్','व्यवसाय प्रोफ़ाइल','வணிக சுயவிவரம்','ವ್ಯಾಪಾರ ಪ್ರೊಫೈಲ್'],
listings:['Product listings','ఉత్పత్తి జాబితాలు','उत्पाद सूची','தயாரிப்பு பட்டியல்','ಉತ್ಪನ್ನ ಪಟ್ಟಿ'],
stockPricing:['Stock & pricing','స్టాక్ & ధరలు','स्टॉक और दाम','இருப்பு & விலை','ಸ್ಟಾಕ್ ಮತ್ತು ಬೆಲೆ'],
enqOrders:['Enquiries & orders','విచారణలు & ఆర్డర్లు','पूछताछ और ऑर्डर','விசாரணைகள் & ஆர்டர்கள்','ವಿಚಾರಣೆ ಮತ್ತು ಆರ್ಡರ್‌ಗಳು'],
save:['Save','సేవ్ చేయండి','सहेजें','சேமி','ಉಳಿಸಿ'],
addVariety:['Add variety','రకాన్ని జోడించండి','किस्म जोड़ें','ரகத்தைச் சேர்','ತಳಿ ಸೇರಿಸಿ'],
accept:['Accept','అంగీకరించండి','स्वीकार करें','ஏற்கவும்','ಒಪ್ಪಿಕೊಳ್ಳಿ'],
markReady:['Mark ready','సిద్ధంగా గుర్తించండి','तैयार करें','தயார் எனக் குறி','ಸಿದ್ಧ ಎಂದು ಗುರುತಿಸಿ'],
markDelivered:['Mark delivered','అందించినట్టు గుర్తించండి','वितरित करें','டெலிவரி எனக் குறி','ತಲುಪಿಸಲಾಗಿದೆ ಎಂದು ಗುರುತಿಸಿ'],
live:['Updated live','వెంటనే నవీకరించబడింది','तुरंत अपडेट','உடனே புதுப்பிக்கப்பட்டது','ತಕ್ಷಣ ನವೀಕರಿಸಲಾಗಿದೆ'],
millName:['Mill name','మిల్లు పేరు','मिल का नाम','ஆலையின் பெயர்','ಗಿರಣಿ ಹೆಸರು'],
location:['Location','ప్రదేశం','स्थान','இடம்','ಸ್ಥಳ'],
phone:['Contact number','సంప్రదింపు నంబర్','संपर्क नंबर','தொடர்பு எண்','ಸಂಪರ್ಕ ಸಂಖ್ಯೆ'],
about:['About','గురించి','परिचय','பற்றி','ಬಗ್ಗೆ'],
feedback:['Ratings & feedback','రేటింగ్‌లు & అభిప్రాయం','रेटिंग और प्रतिक्रिया','மதிப்பீடுகள் & கருத்து','ರೇಟಿಂಗ್ ಮತ್ತು ಪ್ರತಿಕ್ರಿಯೆ'],
sample:['Sample data for illustration','ఉదాహరణ డేటా మాత్రమే','केवल उदाहरण डेटा','எடுத்துக்காட்டு தரவு மட்டும்','ಉದಾಹರಣೆ ಡೇಟಾ ಮಾತ್ರ'],
price:['Price','ధర','दाम','விலை','ಬೆಲೆ'],
hours:['Opening hours','పని వేళలు','खुलने का समय','திறப்பு நேரம்','ತೆರೆಯುವ ಸಮಯ'],
enquiries:['Enquiries','విచారణలు','पूछताछ','விசாரணைகள்','ವಿಚಾರಣೆಗಳು'],
reply:['Reply','సమాధానం','जवाब दें','பதில்','ಉತ್ತರಿಸಿ'],
replied:['Replied','సమాధానం ఇచ్చారు','जवाब दिया','பதிலளிக்கப்பட்டது','ಉತ್ತರಿಸಲಾಗಿದೆ'],
sort:['Sort by','క్రమబద్ధీకరణ','क्रमबद्ध करें','வரிசைப்படுத்து','ವಿಂಗಡಿಸಿ'],
distance:['Distance','దూరం','दूरी','தூரம்','ದೂರ'],
thisWeek:['Orders this week','ఈ వారం ఆర్డర్లు','इस सप्ताह के ऑर्डर','இந்த வாரம் ஆர்டர்கள்','ಈ ವಾರದ ಆರ್ಡರ್‌ಗಳು'],
contactOwner:['Contact owner','యజమానిని సంప్రదించండి','मालिक से संपर्क करें','உரிமையாளரைத் தொடர்பு கொள்ளவும்','ಮಾಲೀಕರನ್ನು ಸಂಪರ್ಕಿಸಿ'],
chat:['Chat','చాట్','चैट','அரட்டை','ಚಾಟ್'],
call:['Call','కాల్','कॉल','அழை','ಕರೆ'],
typeMsg:['Type a message','సందేశం టైప్ చేయండి','संदेश लिखें','செய்தியை உள்ளிடவும்','ಸಂದೇಶ ಟೈಪ್ ಮಾಡಿ'],
send:['Send','పంపండి','भेजें','அனுப்பு','ಕಳುಹಿಸಿ'],
online:['Online','ఆన్‌లైన్','ऑनलाइन','ஆன்லைன்','ಆನ್‌ಲೈನ್'],
listed:['Listed','జాబితాలో ఉంది','सूचीबद्ध','பட்டியலில்','ಪಟ್ಟಿಯಲ್ಲಿದೆ'],
rating:['Rating','రేటింగ్','रेटिंग','மதிப்பீடு','ರೇಟಿಂಗ್'],
back:['Back','వెనుకకు','वापस','பின்','ಹಿಂದೆ']
};
var V={
sona:{n:['Sona Masoori','సోనా మసూరి','सोना मसूरी','சோனா மசூரி','ಸೋನಾ ಮಸೂರಿ'],c:'#efe4c0',g:'#b9a46a'},
basmati:{n:['Basmati','బాస్మతి','बासमती','பாஸ்மதி','ಬಾಸ್ಮತಿ'],c:'#f8f5ea',g:'#cbbf9a'},
brown:{n:['Brown Rice','బ్రౌన్ రైస్','ब्राउन राइस','பிரவுன் அரிசி','ಬ್ರೌನ್ ರೈಸ್'],c:'#a47445',g:'#6d4a26'},
boiled:{n:['Boiled Rice','ఉప్పుడు బియ్యం','उसना चावल','புழுங்கல் அரிசி','ಕುಚ್ಚಲಕ್ಕಿ'],c:'#e8cf8a',g:'#a98a3c'}
};
var REV=[['Ravi K.',5,'Rice was fresh and the weight was exact. Delivered the same day.'],['Sunitha M.',4,'Good price compared to the market. Stock status was accurate.'],['Imran S.',5,'Easy to message the owner and confirm the order.']];
var ST=['placed','confirmed','ready','delivered'];
var STK={placed:'stPlaced',confirmed:'stConfirmed',ready:'stReady',delivered:'stDelivered'};
var CMAIN=['c_home','c_compare','c_orders','c_profile'];
var OMAIN=['o_dash','o_products','o_stock','o_orders','o_profile'];

var S={
 lang:'en',role:null,screen:'splash',hist:[],mill:1,vid:'sona',qty:50,mode:'pickup',otp:false,q:'',flt:'all',cv:'sona',sort:'price',
 chat:null,msgs:{},addOpen:false,last:null,z:1,nc:0,
 mills:[
  {id:1,name:'Sri Lakshmi Rice Mill',km:2.4,rt:4.6,rc:128,ver:true,hrs:'6 AM to 7 PM',ph:'+91 98XXX XXX01',loc:'Main Road, Industrial Area',about:'Family-run mill since 1994. Fresh polished rice, direct from paddy.',v:{sona:{p:46,s:1800,l:1},basmati:{p:96,s:420,l:1},brown:{p:68,s:35,l:1},boiled:{p:38,s:2600,l:1}}},
  {id:2,name:'Venkateswara Modern Rice Mill',km:4.1,rt:4.3,rc:86,ver:true,hrs:'7 AM to 6 PM',ph:'+91 98XXX XXX02',loc:'Market Yard Road',about:'Modern polishing line with moisture-tested paddy.',v:{sona:{p:49,s:950,l:1},basmati:{p:104,s:0,l:1},brown:{p:64,s:220,l:1},boiled:{p:40,s:1200,l:1}}},
  {id:3,name:'Annapurna Agro Foods',km:6.8,rt:4.8,rc:212,ver:true,hrs:'6 AM to 8 PM',ph:'+91 98XXX XXX03',loc:'Highway Junction',about:'Bulk and retail packs, sorted and sealed.',v:{sona:{p:52,s:3000,l:1},basmati:{p:118,s:800,l:1},brown:{p:74,s:150,l:1},boiled:{p:42,s:1800,l:1}}},
  {id:4,name:'Godavari Paddy Traders',km:9.5,rt:4.0,rc:41,ver:false,hrs:'8 AM to 5 PM',ph:'+91 98XXX XXX04',loc:'Canal Side Road',about:'Local paddy traders with seasonal stock.',v:{sona:{p:45,s:600,l:1},basmati:{p:82,s:60,l:1},brown:{p:60,s:0,l:1},boiled:{p:35,s:900,l:1}}}
 ],
 orders:[
  {id:'PC-1052',mill:1,cust:'Ravi K.',mine:false,v:'boiled',qty:100,p:38,st:'placed',date:'Today'},