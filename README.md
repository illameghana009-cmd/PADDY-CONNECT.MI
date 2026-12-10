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
  {id:'PC-1052',mill:1,cust:'Ravi K.',mine:false,v:'boiled',qty:100,p:38,st:'placed',date:'Today'},  {id:'PC-1049',mill:1,cust:'Sunitha M.',mine:false,v:'basmati',qty:25,p:96,st:'confirmed',date:'Today'},
  {id:'PC-1041',mill:3,cust:'You',mine:true,v:'sona',qty:50,p:52,st:'delivered',date:'12 Nov'}
 ],
 enq:[{id:1,who:'Anita R.',msg:'Do you have Basmati for 20 kg?',time:'10 min ago',done:false},{id:2,who:'Mahesh P.',msg:'Best price for 200 kg Sona Masoori?',time:'1 hr ago',done:false}]
};
try{var sl=localStorage.getItem('pc_lang');if(sl&&LI[sl]!==undefined)S.lang=sl}catch(e){}

function t(k){var a=T[k]||[k];return a[LI[S.lang]]||a[0]}
function esc(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;')}
function mill(id){return S.mills.filter(function(m){return m.id===id})[0]}
function vname(id,m){return V[id]?V[id].n[LI[S.lang]]:((m&&m.v[id]&&m.v[id].name)||id)}
function inr(n){return '₹'+Number(n).toLocaleString('en-IN')}
function sstate(q){return q>=100?'ok':(q>0?'warn':'bad')}
function spill(q){var k=sstate(q);return '<span class="pill '+k+'"><i></i>'+t(k==='ok'?'inStock':(k==='warn'?'limited':'outOfStock'))+'</span>'}
function listedIds(m){return Object.keys(m.v).filter(function(k){return m.v[k].l})}
function minPrice(m){var a=listedIds(m).filter(function(k){return m.v[k].s>0}).map(function(k){return m.v[k].p});return a.length?Math.min.apply(null,a):null}

var P={
search:'<circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5"/>',
pin:'<path d="M12 21s7-6.2 7-11a7 7 0 10-14 0c0 4.8 7 11 7 11z"/><circle cx="12" cy="10" r="2.5"/>',
star:'<path d="M12 3l2.7 5.6 6.1.9-4.4 4.3 1 6.1L12 17l-5.4 2.9 1-6.1L3.2 9.5l6.1-.9z"/>',
check:'<path d="M5 12.5l4.5 4.5L19 7.5"/>',
back:'<path d="M15 5l-7 7 7 7"/>',
home:'<path d="M4 11l8-7 8 7v9a1 1 0 01-1 1h-4v-6H9v6H5a1 1 0 01-1-1z"/>',
compare:'<path d="M4 7h12M12 3l4 4-4 4M20 17H8M12 13l-4 4 4 4"/>',
bag:'<path d="M5 8h14l-1 12H6zM9 8a3 3 0 016 0"/>',
user:'<circle cx="12" cy="8" r="4"/><path d="M4 21a8 8 0 0116 0"/>',
phone:'<path d="M5 4h4l2 5-2.5 1.5a11 11 0 005 5L15 13l5 2v4a2 2 0 01-2 2A15 15 0 013 6a2 2 0 012-2z"/>',
chat:'<path d="M4 5h16v11H9l-5 4z"/>',
plus:'<path d="M12 5v14M5 12h14"/>',
minus:'<path d="M5 12h14"/>',
shield:'<path d="M12 3l8 3v6c0 5-3.5 8-8 9-4.5-1-8-4-8-9V6z"/><path d="M8.5 12l2.5 2.5 4.5-5"/>',
store:'<path d="M4 9l1-5h14l1 5M4 9a2.5 2.5 0 005 0 2.5 2.5 0 006 0 2.5 2.5 0 005 0M5 11v9h14v-9M10 20v-5h4v5"/>',
box:'<path d="M3 7l9-4 9 4-9 4zM3 7v10l9 4 9-4V7M12 11v10"/>',
tag:'<path d="M3 12V4h8l10 10-8 8z"/><circle cx="7.5" cy="8.5" r="1.2"/>',
globe:'<circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3c3 3 3 15 0 18M12 3c-3 3-3 15 0 18"/>',
chart:'<path d="M4 20V10M10 20V4M16 20v-7M22 20H2"/>',
arrow:'<path d="M5 12h14M13 6l6 6-6 6"/>',
send:'<path d="M4 12l16-8-6 16-3-7z"/>'
};
function ic(n,c){return '<svg class="ic '+(c||'')+'" viewBox="0 0 24 24" aria-hidden="true">'+P[n]+'</svg>'}
function stars(n){var s='';for(var i=0;i<5;i++)s+='<svg class="ic fill sm" viewBox="0 0 24 24" style="opacity:'+(i<n?1:.25)+'">'+P.star+'</svg>';return '<span class="stars">'+s+'</span>'}

function rnd(n){var x=Math.sin(n*127.1+311.7)*43758.5453;return x-Math.floor(x)}
var BG={sona:'gWood',basmati:'gSlate',brown:'gSlate',boiled:'gWood'};
function bowl(id,s){
 var v=V[id]||{c:'#e9dcb0',g:'#a8955a'};s=s||40;
 var n=s<34?24:46,gl=id==='basmati'?3.6:2.5,gt=id==='basmati'?0.8:1.1,gr='',i,x,y,m,a;
 for(i=0;i<n;i++){
  x=24+(rnd(i+3)*2-1)*14;m=1-Math.pow((x-24)/15,2);y=23-Math.pow(rnd(i+97),0.6)*11*Math.max(m,0)-1;a=Math.round(rnd(i+211)*180);
  gr+='<ellipse cx="'+x.toFixed(1)+'" cy="'+y.toFixed(1)+'" rx="'+gl+'" ry="'+gt+'" transform="rotate('+a+' '+x.toFixed(1)+' '+y.toFixed(1)+')" fill="'+(i%5===0?v.g:v.c)+'" fill-opacity="'+(i%5===0?0.75:0.95)+'"/>'}
 return '<svg class="bowl" width="'+s+'" height="'+s+'" viewBox="0 0 48 48" aria-hidden="true" style="border-radius:'+Math.round(s*0.21)+'px;flex:none"><rect width="48" height="48" fill="url(#'+(BG[id]||'gWood')+')"/><ellipse cx="24" cy="42" rx="18" ry="3.2" fill="#000" opacity=".3" filter="url(#fBlur2)"/><path d="M6 24h36c0 11-8 17-18 17S6 35 6 24z" fill="url(#gBowl)"/><ellipse cx="24" cy="24" rx="18" ry="3.4" fill="#6b7b83"/><path d="M8.5 24c1.5-10 8-14.5 15.5-14.5S38 14 39.5 24z" fill="'+v.c+'"/>'+gr+'<path d="M10 22c2-6 6-9 11-10" stroke="#fff" stroke-opacity=".35" stroke-width="2" fill="none" stroke-linecap="round"/><path d="M9 29c2 5 6 8 10 9" stroke="#fff" stroke-opacity=".3" stroke-width="1.5" fill="none" stroke-linecap="round"/></svg>'}

function millArt(id){
 var k=(id-1)%4,L=id%2===1,bx=L?96:26,sx=L?54:152,sk=L?20:140,r,o,i;
 o='<svg viewBox="0 0 200 120" preserveAspectRatio="xMidYMid slice" aria-hidden="true"><rect width="200" height="120" fill="url(#gSky'+k+')"/><circle cx="'+sx+'" cy="78" r="58" fill="url(#gSun)"/><circle cx="'+sx+'" cy="80" r="13" fill="#fffbe6" opacity=".95" filter="url(#fBlur2)"/>';
 o+='<g filter="url(#fBlur2)" fill="#5d6e2f" opacity=".85"><path d="M0 84q12-14 26-6t30-8q16-8 30 2t32-4q18-6 34 4t48-2v20H0z"/></g>';
 o+='<g filter="url(#fBlur)" fill="#e9dfd0" opacity=".5"><ellipse cx="'+(bx+50)+'" cy="9" rx="9" ry="5"/><ellipse cx="'+(bx+55)+'" cy="2" rx="12" ry="6"/></g>';
 o+='<rect x="'+bx+'" y="46" width="64" height="48" fill="url(#gBrick)"/>';
 for(r=0;r<6;r++)o+='<path d="M'+bx+' '+(52+r*8)+'h64" stroke="#3a150c" stroke-opacity=".28" stroke-width=".6"/>';
 o+='<rect x="'+(bx+46)+'" y="14" width="8" height="24" fill="#5a2a1c"/><rect x="'+(bx+45)+'" y="12" width="10" height="3" fill="#3d1a10"/>';
 o+='<path d="M'+(bx-6)+' 48l8-18h46l8 18z" fill="url(#gTin)"/>';
 for(r=1;r<6;r++)o+='<path d="M'+(bx+r*10-4)+' 31l'+(r<3?-2:2)+' 17" stroke="#4d5b61" stroke-opacity=".5" stroke-width=".7"/>';
 o+='<g fill="#ffd36b"><rect x="'+(bx+6)+'" y="56" width="11" height="11" filter="url(#fBlur2)" opacity=".8"/><rect x="'+(bx+46)+'" y="56" width="11" height="11" filter="url(#fBlur2)" opacity=".8"/><rect x="'+(bx+8)+'" y="58" width="7" height="7"/><rect x="'+(bx+48)+'" y="58" width="7" height="7"/></g><rect x="'+(bx+26)+'" y="68" width="13" height="26" fill="#2b1710"/>';
 for(i=0;i<3;i++){var sxk=sk+i*17-(i===2?9:0),syk=i===2?76:86,w=i===2?15:17,h=i===2?16:18;
  o+='<ellipse cx="'+(sxk+8)+'" cy="95" rx="11" ry="2.4" fill="#000" opacity=".3" filter="url(#fBlur2)"/><rect x="'+sxk+'" y="'+(syk>80?80:syk)+'" width="'+w+'" height="'+(i===2?15:15)+'" rx="5" fill="url(#gSack)"/><path d="M'+(sxk+2)+' '+((syk>80?80:syk)+4)+'h'+(w-4)+'" stroke="#8f7b4c" stroke-width=".8"/>'}
 o+='<rect y="94" width="200" height="26" fill="url(#gField)"/>';
 for(r=0;r<3;r++)o+='<path d="M0 '+(100+r*7)+'q50-6 100 0t100 0" stroke="#d3e46a" stroke-opacity=".45" stroke-width="1.6" fill="none"/>';
 o+='<g filter="url(#fBlur)" fill="#e6b93a" opacity=".7"><ellipse cx="14" cy="116" rx="9" ry="13"/><ellipse cx="186" cy="114" rx="10" ry="14"/><ellipse cx="'+(L?150:50)+'" cy="119" rx="14" ry="8"/></g>';
 for(i=0;i<5;i++){var fx=(L?150:8)+i*9+rnd(id*7+i)*6;o+='<path d="M'+fx+' 120q'+(i%2?6:-6)+' -14 '+(i%2?9:-9)+' -26" stroke="#2f5a1c" stroke-width="1.6" fill="none" stroke-linecap="round"/><ellipse cx="'+(fx+(i%2?9:-9))+'" cy="'+(94-0)+'" rx="1.8" ry="5" fill="#e4a928" transform="rotate('+(i%2?25:-25)+' '+(fx+(i%2?9:-9))+' 94)"/>'}
 o+='<rect width="200" height="120" fill="url(#gVig)"/><rect width="200" height="120" filter="url(#fGrain)" opacity=".32"/></svg>';
 return o}

function paddyArt(){
 var o,i,j,x,y,rows=[[268,5,26],[296,7,20],[330,10,14],[374,15,9]],lean;
 o='<svg viewBox="0 0 400 440" aria-hidden="true"><defs><linearGradient id="gSkyS" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#e8742a"/><stop offset=".55" stop-color="#f5a63e"/><stop offset="1" stop-color="#fbe08a"/></linearGradient></defs><rect width="400" height="440" fill="url(#gSkyS)"/><circle cx="170" cy="236" r="200" fill="url(#gSun)"/><circle cx="170" cy="238" r="70" fill="#fffbe6" opacity=".4" filter="url(#fBlur)"/><circle cx="170" cy="238" r="46" fill="#fffbe6" opacity=".96" filter="url(#fBlur2)"/>';
 for(i=0;i<10;i++)o+='<circle cx="'+Math.round(rnd(i+5)*400)+'" cy="'+Math.round(16+rnd(i+30)*150)+'" r="'+Math.round(4+rnd(i+60)*10)+'" fill="#fff3b0" opacity=".28" filter="url(#fBlur2)"/>';
 o+='<path d="M0 230q60-44 120-14t140-8 140 6v40H0z" fill="#c7703a" opacity=".55" filter="url(#fBlur2)"/><path d="M0 246q80-26 170-6t230-4v30H0z" fill="#8a5a2e" opacity=".5" filter="url(#fBlur2)"/>';
 o+='<g opacity=".9"><rect x="272" y="150" width="92" height="96" fill="#4a2417"/><path d="M262 152l56-36 56 36z" fill="#3a1b11"/><rect x="334" y="100" width="14" height="50" fill="#3a1b11"/><rect x="38" y="190" width="74" height="56" fill="#4a2417"/><path d="M32 192l43-22 43 22z" fill="#3a1b11"/></g><g fill="#ffd36b"><rect x="286" y="168" width="13" height="13" filter="url(#fBlur2)"/><rect x="312" y="168" width="13" height="13" filter="url(#fBlur2)"/><rect x="336" y="168" width="13" height="13" filter="url(#fBlur2)"/><rect x="288" y="170" width="9" height="9"/><rect x="314" y="170" width="9" height="9"/></g>';
 o+='<path d="M0 240c120-8 280-8 400 0v50H0z" fill="#b5c84a"/><ellipse cx="170" cy="256" rx="96" ry="7" fill="#fff3b0" opacity=".7" filter="url(#fBlur2)"/><path d="M0 268c120-12 280-12 400 0v50H0z" fill="#84a937"/><path d="M0 300c120-14 280-14 400 0v60H0z" fill="#5f8d2b"/><path d="M0 350c120-14 280-14 400 0v90H0z" fill="#3a6a1c"/>';
 for(j=0;j<rows.length;j++){var ry=rows[j][0],rh=rows[j][1]*2.4,cnt=rows[j][2];
  for(i=0;i<cnt;i++){x=(i+0.5)*400/cnt+(rnd(i*3+j)*8-4);lean=(rnd(i+j*40)*2-1)*rh*0.5;
   o+='<path d="M'+x.toFixed(1)+' '+ry+'q'+(lean/2).toFixed(1)+' '+(-rh/2)+' '+lean.toFixed(1)+' '+(-rh)+'" stroke="'+(j<2?'#6f9a2b':'#2f5a1c')+'" stroke-width="'+(rows[j][1]/3.2).toFixed(1)+'" fill="none" stroke-linecap="round"/><ellipse cx="'+(x+lean).toFixed(1)+'" cy="'+(ry-rh-1)+'" rx="'+(rows[j][1]/4).toFixed(1)+'" ry="'+(rows[j][1]/1.6).toFixed(1)+'" fill="#e4a928" transform="rotate('+(lean*3).toFixed(0)+' '+(x+lean).toFixed(1)+' '+(ry-rh-1)+')"/>'}}
 for(i=0;i<11;i++){x=10+i*37+rnd(i+9)*10;var h=84+rnd(i+70)*70,ln=(i%2?1:-1)*(10+rnd(i+120)*16),tx=x+ln,ty=440-h,bl=(i===0||i===10);
  o+='<g'+(bl?' filter="url(#fBlur)"':'')+'><path d="M'+x.toFixed(1)+' 440Q'+(x+ln/2).toFixed(1)+' '+(440-h/2).toFixed(1)+' '+tx.toFixed(1)+' '+ty.toFixed(1)+'" stroke="#2a5218" stroke-width="'+(bl?9:5)+'" fill="none" stroke-linecap="round"/><path d="M'+x.toFixed(1)+' 440q'+(ln>0?-26:26)+' -'+(h*0.55).toFixed(0)+' '+(ln>0?-34:34)+' -'+(h*0.85).toFixed(0)+'" stroke="#3f7a22" stroke-width="2.4" fill="none" stroke-linecap="round"/>';
  for(j=0;j<6;j++)o+='<ellipse cx="'+(tx+(ln>0?1:-1)*j*2.2).toFixed(1)+'" cy="'+(ty-4+j*7).toFixed(1)+'" rx="'+(bl?6:3.6)+'" ry="'+(bl?15:9.5)+'" fill="'+(j%2?'#e4a928':'#f2c94a')+'" transform="rotate('+(ln*1.6).toFixed(0)+' '+tx.toFixed(1)+' '+ty.toFixed(1)+')"/>';
  o+='</g>'}
 o+='<rect width="400" height="440" fill="url(#gVig)"/><rect width="400" height="440" filter="url(#fGrain)" opacity=".3"/></svg>';
 return o}

/* ---------- views ---------- */
var VIEW={};
VIEW.splash=function(){return '<div class="splash">'+paddyArt()+'<div class="sp-copy"><div class="sp-brand">PADDY<br>CONNECT</div><p class="sp-tag">From Paddy Fields to Your Doorstep</p><p class="sp-sub">Connecting rice mill owners and customers</p><button class="btn lg" data-act="go" data-to="lang">Get started '+ic('arrow')+'</button></div></div>'};

VIEW.lang=function(){
 return '<div class="view-pad"><div class="hd-ic">'+ic('globe')+'</div><h1>'+t('chooseLang')+'</h1><p class="sub">'+t('langHint')+'</p><div class="stack">'+LANGS.map(function(l){return '<button class="lang '+(S.lang===l[0]?'sel':'')+'" data-act="lang" data-v="'+l[0]+'"><span class="ln">'+l[1]+'</span><span class="le">'+l[2]+'</span><span class="radio"></span></button>'}).join('')+'</div><div class="prev"><span>'+t('discover')+'</span><span>'+t('compare')+'</span><span>'+t('orders')+'</span><span>'+t('placeOrder')+'</span></div></div><div class="foot"><button class="btn lg" data-act="go" data-to="role">'+t('cont')+'</button></div>'};

VIEW.role=function(){
 return '<div class="view-pad"><h1>'+t('who')+'</h1><div class="stack"><button class="role" data-act="role" data-v="customer"><span class="hd-ic">'+ic('user')+'</span><span><b>'+t('customer')+'</b><small>'+t('customerSub')+'</small></span></button><button class="role" data-act="role" data-v="owner"><span class="hd-ic">'+ic('store')+'</span><span><b>'+t('owner')+'</b><small>'+t('ownerSub')+'</small></span></button></div></div>'};

VIEW.login=function(){
 return '<div class="view-pad"><div class="hd-ic">'+ic(S.role==='owner'?'store':'user')+'</div><h1>'+t('mobile')+'</h1><p class="sub">'+t(S.role==='owner'?'owner':'customer')+'</p><div class="field">'+t('mobile')+'<div class="ccode"><span>+91</span><input id="mob" value="98765 43210" inputmode="numeric" autocomplete="off" aria-label="'+t('mobile')+'"></div></div>'+
 (S.otp?'<p class="sub">'+t('enterOtp')+'</p><div class="otp"><span>1</span><span>2</span><span>3</span><span>4</span></div><p class="note" style="margin:0;text-align:left">Demo OTP</p>':'')+'</div><div class="foot"><button class="btn lg" data-act="'+(S.otp?'verify':'sendotp')+'">'+t(S.otp?'verify':'sendOtp')+'</button></div>'};

function chipsHTML(){var ids=['all','sona','basmati','brown','boiled'];return ids.map(function(i){return '<button class="chip '+(S.flt===i?'on':'')+'" data-act="flt" data-v="'+i+'">'+(i==='all'?t('all'):vname(i))+'</button>'}).join('')}
function millCard(m){
 var ids=listedIds(m),mp=minPrice(m);
 return '<button class="mill" data-act="mill" data-id="'+m.id+'"><div class="thumb">'+millArt(m.id)+'</div><div class="mi"><div class="mn"><span>'+esc(m.name)+'</span>'+(m.ver?'<span class="vf" title="'+t('verified')+'">'+ic('shield','sm')+'</span>':'')+'</div><div class="meta"><span class="rt">'+ic('star','fill sm')+m.rt+'</span><span>('+m.rc+')</span><span class="dot"></span><span>'+m.km+' '+t('kmAway')+'</span></div><div class="vrow">'+ids.slice(0,5).map(function(k){return '<span class="vb">'+bowl(k,28)+'<i class="'+sstate(m.v[k].s)+'"></i></span>'}).join('')+'</div><div class="from"><b>'+(mp===null?'-':inr(mp)+'+')+'</b> '+t('perKg')+'</div></div></button>'}
function millList(){
 var q=S.q.trim().toLowerCase();
VIEW.o_stock=function(){
 var m=om();
 return '<div class="top"><h1>'+t('stockPricing')+'</h1><span class="live"><i></i>'+t('live')+'</span></div><div class="list" style="padding-bottom:20px">'+listedIds(m).map(function(k){var v=m.v[k];return '<div class="card srow"><div class="h">'+bowl(k,36)+'<b>'+esc(vname(k,m))+'</b>'+spill(v.s)+'</div><div class="row"><span class="lbl">'+t('price')+' / kg</span><div class="stepper"><button data-act="ostep" data-id="'+k+'" data-f="p" data-d="-1" aria-label="-1">'+ic('minus','sm')+'</button><b>'+inr(v.p)+'</b><button data-act="ostep" data-id="'+k+'" data-f="p" data-d="1" aria-label="+1">'+ic('plus','sm')+'</button></div></div><div class="row"><span class="lbl">'+t('stock')+' (kg)</span><div class="stepper"><button data-act="ostep" data-id="'+k+'" data-f="s" data-d="-50" aria-label="-50">'+ic('minus','sm')+'</button><b>'+v.s.toLocaleString('en-IN')+'</b><button data-act="ostep" data-id="'+k+'" data-f="s" data-d="50" aria-label="+50">'+ic('plus','sm')+'</button></div></div></div>'}).join('')+'</div>'};

VIEW.o_orders=function(){
 var m=om();
 var enq=S.enq.map(function(e){return '<div class="card enq"><div class="row"><b style="font-size:14px">'+esc(e.who)+'</b><span class="sub" style="font-size:12px">'+e.time+'</span></div><div style="font-size:13.5px">'+esc(e.msg)+'</div>'+(e.done?'<span class="pill ok" style="align-self:flex-start"><i></i>'+t('replied')+'</span>':'<button class="btn sm" style="align-self:flex-start" data-act="reply" data-id="'+e.id+'">'+t('reply')+'</button>')+'</div>'}).join('');
 var ords=ordersFor().map(function(o){var nx={placed:['accept','confirmed'],confirmed:['markReady','ready'],ready:['markDelivered','delivered']}[o.st];
  return '<div class="card"><div class="row"><b>'+o.id+'</b><span class="pill '+(o.st==='placed'?'warn':(o.st==='delivered'?'ok':'info'))+'"><i></i>'+t(STK[o.st])+'</span></div><div class="row" style="margin-top:8px;gap:12px">'+bowl(o.v,36)+'<div style="flex:1;min-width:0"><b style="font-size:14px">'+esc(vname(o.v,m))+' &middot; '+o.qty+' kg</b><div class="sub" style="font-size:12.5px">'+esc(o.cust)+' &middot; '+o.date+'</div></div><b class="big">'+inr(o.qty*o.p+(o.fee||0))+'</b></div>'+(nx?'<button class="btn sm" style="margin-top:12px;width:100%" data-act="oact" data-id="'+o.id+'" data-n="'+nx[1]+'">'+t(nx[0])+'</button>':'')+'</div>'}).join('');
 return '<div class="top"><h1>'+t('enqOrders')+'</h1></div><div class="list" style="padding-bottom:20px"><h2>'+t('orders')+'</h2>'+ords+'<h2 style="margin-top:6px">'+t('enquiries')+'</h2>'+enq+'</div>'};

/* chat sheet */
var CANNED=['Is Sona Masoori available?','Can you deliver today?','Best price for 100 kg?'];
function msgsFor(id){if(!S.msgs[id])S.msgs[id]=[{me:false,t:'Namaste! How can I help you today?'}];return S.msgs[id]}
function sheetHTML(){
 var m=mill(S.chat);
 return '<div class="chat" role="dialog" aria-label="'+t('chat')+'"><div class="ch"><div class="av">'+esc(m.name.charAt(0))+'</div><div style="flex:1;min-width:0"><b>'+esc(m.name)+'</b><small>'+t('online')+'</small></div><button class="pb" data-act="chatclose">'+t('back')+'</button></div><div class="msgs" id="msgs">'+msgsFor(m.id).map(function(x){return '<div class="msg '+(x.me?'me':'')+'">'+esc(x.t)+'</div>'}).join('')+'</div><div class="qr">'+CANNED.map(function(c){return '<button class="chip" data-act="quick" data-v="'+esc(c)+'">'+esc(c)+'</button>'}).join('')+'</div><div class="cin"><input id="chatIn" placeholder="'+t('typeMsg')+'" autocomplete="off"><button data-act="chatsend" aria-label="'+t('send')+'">'+ic('send')+'</button></div></div>'}
function renderSheet(){var sh=$('#sheet');if(S.chat){sh.innerHTML=sheetHTML();sh.classList.add('on');var mm=$('#msgs');mm.scrollTop=mm.scrollHeight}else{sh.classList.remove('on');sh.innerHTML=''}}
function pushMsg(txt){
 var id=S.chat;msgsFor(id).push({me:true,t:txt});renderSheet();
 var f=$('#chatIn');if(f)f.focus();
 setTimeout(function(){if(S.chat===id){msgsFor(id).push({me:false,t:'Yes, we have stock. Please place the order in the app and I will confirm it.'});renderSheet()}},800)}

/* ---------- shell ---------- */
var JUMPS=[['Start',[['splash','Splash'],['lang','Language'],['role','Role'],['login','Sign in']]],['Customer',[['c_home','Discover'],['c_mill','Mill detail'],['c_compare','Compare'],['c_order','Order'],['c_confirm','Confirmation'],['c_orders','Order history'],['c_profile','Settings']]],['Mill owner',[['o_dash','Dashboard'],['o_profile','Business profile'],['o_products','Listings'],['o_stock','Stock and pricing'],['o_orders','Enquiries and orders']]]];
function jumpHTML(){return JUMPS.map(function(g){return '<h2>'+g[0]+'</h2><div class="grp">'+g[1].map(function(x){return '<button class="pb '+(S.screen===x[0]?'on':'')+'" data-act="jump" data-to="'+x[0]+'">'+x[1]+'</button>'}).join('')+'</div>'}).join('')}
function navHTML(){
 var main=S.role==='owner'?OMAIN:CMAIN;if(main.indexOf(S.screen)<0||(S.screen.charAt(0)==='c'&&S.role==='owner')||(S.screen.charAt(0)==='o'&&S.role!=='owner'))return '';
 var items=S.role==='owner'?[['o_dash','chart','dashboard'],['o_products','box','products'],['o_stock','tag','stock'],['o_orders','bag','orders'],['o_profile','store','profile']]:[['c_home','search','discover'],['c_compare','compare','compare'],['c_orders','bag','orders'],['c_profile','user','profile']];
 return items.map(function(i){return '<button data-act="tab" data-to="'+i[0]+'" class="'+(S.screen===i[0]?'on':'')+'" aria-label="'+t(i[2])+'">'+ic(i[1])+'<span>'+t(i[2])+'</span></button>'}).join('')}
function zbarHTML(){return [1,1.25,1.5].map(function(z){return '<button class="pb '+(S.z===z?'on':'')+'" data-act="zoom" data-v="'+z+'">'+Math.round(z*100)+'%</button>'}).join('')}

function render(){
 var sc=$('#scr'),keep=sc.dataset.s===S.screen?sc.scrollTop:0;
 sc.innerHTML=(VIEW[S.screen]||VIEW.splash)();
 sc.dataset.s=S.screen;sc.scrollTop=keep;
 $('#nav').innerHTML=navHTML();
 $('#screen').className='screen'+(S.screen==='splash'?' splash':'');
 $('#screen').setAttribute('lang',S.lang);
 $('#jump').innerHTML=jumpHTML();
 $('#zbar').innerHTML=zbarHTML();
 $('#zw').style.setProperty('--z',S.z);
 renderSheet()}
function go(to){if(S.screen!==to)S.hist.push(S.screen);S.screen=to;S.chat=null;$('#scr').dataset.s='';render()}
function tab(to){S.hist=[];S.screen=to;S.chat=null;$('#scr').dataset.s='';render()}
function back(){S.screen=S.hist.pop()||(S.role==='owner'?'o_dash':'c_home');S.chat=null;$('#scr').dataset.s='';render()}
var tt;function toast(m){var e=$('#toast');e.textContent=m;e.classList.add('on');clearTimeout(tt);tt=setTimeout(function(){e.classList.remove('on')},1800)}

var A={
 go:function(d){go(d.to)},tab:function(d){tab(d.to)},back:back,
 jump:function(d){var to=d.to;if(to.charAt(0)==='c')S.role='customer';else if(to.charAt(0)==='o')S.role='owner';S.hist=[];S.chat=null;S.screen=to;$('#scr').dataset.s='';render()},
 lang:function(d){S.lang=d.v;try{localStorage.setItem('pc_lang',d.v)}catch(e){}render()},
 role:function(d){S.role=d.v;S.otp=false;go('login')},
 sendotp:function(){S.otp=true;render()},
 verify:function(){S.hist=[];S.screen=S.role==='owner'?'o_dash':'c_home';S.otp=false;$('#scr').dataset.s='';render()},
 flt:function(d){S.flt=d.v;render()},
 mill:function(d){S.mill=Number(d.id);if(d.v)S.vid=d.v;else{var m=mill(S.mill),ids=listedIds(m).filter(function(k){return m.v[k].s>0});S.vid=ids[0]||listedIds(m)[0]}go('c_mill')},
 sel:function(d){S.vid=d.v;render()},
 call:function(){toast(mill(S.mill).ph)},
 chatopen:function(){S.chat=S.mill;renderSheet();var f=$('#chatIn');if(f)f.focus()},
 chatclose:function(){S.chat=null;renderSheet()},
 chatsend:function(){var f=$('#chatIn');if(f&&f.value.trim()){var v=f.value.trim();pushMsg(v)}},
 quick:function(d){pushMsg(d.v)},
 toorder:function(){S.qty=Math.min(Math.max(S.qty,25),Math.max(25,mill(S.mill).v[S.vid].s));go('c_order')},
 qty:function(d){S.qty=Math.max(25,S.qty+Number(d.d));render()},
 setqty:function(d){S.qty=Number(d.v);render()},
 mode:function(d){S.mode=d.v;render()},
 placeorder:function(){var m=mill(S.mill),v=m.v[S.vid];S.nc++;var o={id:'PC-'+(1060+S.nc),mill:S.mill,cust:'You',mine:true,v:S.vid,qty:S.qty,p:v.p,fee:S.mode==='delivery'?150:0,st:'placed',date:'Today'};S.orders.unshift(o);S.last=o;S.hist=[];S.screen='c_confirm';$('#scr').dataset.s='';render()},
 cv:function(d){S.cv=d.v;render()},sort:function(d){S.sort=d.v;render()},
 saveprof:function(){var m=om();var g=function(i){return document.getElementById(i).value.trim()};if(g('pf_name'))m.name=g('pf_name');m.loc=g('pf_loc')||m.loc;m.ph=g('pf_ph')||m.ph;m.hrs=g('pf_hrs')||m.hrs;m.about=g('pf_about')||m.about;toast(t('save')+' ✓')},
 olisted:function(d){var v=om().v[d.id];v.l=v.l?0:1;render();toast(t('live'))},
 addtoggle:function(){S.addOpen=!S.addOpen;render()},
 addsave:function(){var n=document.getElementById('nv_name').value.trim();if(!n){toast('Enter a variety name');return}var p=parseInt(document.getElementById('nv_price').value,10)||48,s=parseInt(document.getElementById('nv_stock').value,10)||0;om().v['c'+Date.now()]={p:p,s:s,l:1,name:n,desc:document.getElementById('nv_desc').value.trim()};S.addOpen=false;render();toast(t('live'))},
 ostep:function(d){var v=om().v[d.id];v[d.f]=Math.max(0,v[d.f]+Number(d.d));render();toast(t('live'))},
 oact:function(d){var o=S.orders.filter(function(x){return x.id===d.id})[0];if(o.st==='placed'&&o.mill===1){var v=om().v[o.v];if(v)v.s=Math.max(0,v.s-o.qty)}o.st=d.n;render()},
 reply:function(d){S.enq.forEach(function(e){if(String(e.id)===d.id)e.done=true});render();toast(t('replied'))},
 zoom:function(d){S.z=Number(d.v);render()}
};
document.addEventListener('click',function(e){var el=e.target.closest('[data-act]');if(!el||el.disabled)return;var f=A[el.dataset.act];if(f)f(el.dataset)});
document.addEventListener('input',function(e){if(e.target.id==='q'){S.q=e.target.value;var l=$('#millList');if(l)l.innerHTML=millList()}});
document.addEventListener('keydown',function(e){if(e.key==='Enter'&&e.target.id==='chatIn')A.chatsend()});
render();
})();
</script>

</body></html>