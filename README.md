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