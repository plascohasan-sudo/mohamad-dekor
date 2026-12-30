<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>محمد دکور | استودیو طراحی کابینت</title>
<link href="https://cdn.jsdelivr.net/gh/rastikerdar/vazirmatn@v33.003/Vazirmatn-font-face.css" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Vazirmatn',sans-serif}
:root{--gold:#e8c355;--gold2:#b8912a;--bg:#0d0b08;--card:rgba(255,255,255,.05);--line:rgba(255,255,255,.1)}
body{background:radial-gradient(1200px 600px at 80% -10%,#2a2115 0%,var(--bg) 60%);color:#efe9dd;min-height:100vh;animation:bodyIn .8s ease}
@keyframes bodyIn{from{opacity:0}to{opacity:1}}
header{padding:16px 24px;display:flex;justify-content:space-between;align-items:center;
 background:rgba(20,16,10,.7);backdrop-filter:blur(12px);border-bottom:1px solid var(--line);position:sticky;top:0;z-index:9}
.brand{display:flex;align-items:center;gap:12px}
.logo{width:44px;height:44px;border-radius:12px;background:linear-gradient(135deg,var(--gold),var(--gold2));
 display:flex;align-items:center;justify-content:center;font-size:22px;box-shadow:0 0 22px rgba(232,195,85,.35);animation:glow 3s infinite}
@keyframes glow{0%,100%{box-shadow:0 0 18px rgba(232,195,85,.25)}50%{box-shadow:0 0 30px rgba(232,195,85,.55)}}
.brand h1{font-size:19px}
.brand small{color:var(--gold);font-size:11px;display:block}
.btn{background:linear-gradient(135deg,var(--gold),var(--gold2));color:#1c1712;border:none;border-radius:10px;
 padding:10px 20px;font-size:13px;font-weight:800;cursor:pointer;font-family:inherit;transition:.25s}
.btn:active{transformmmm:scale(.95)}
.btn.ghost{background:transparent;color:var(--gold);border:1.5px solid var(--gold)}
main{display:flex;gap:16px;padding:18px;max-width:1400px;margin:auto;flex-wrap:wrap}
.card{background:var(--card);backdrop-filter:blur(14px);border:1px solid var(--line);border-radius:18px;padding:20px;animation:up .6s ease}
@keyframes up{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
.form{flex:0 0 300px}
.cv-panel{flex:1;min-width:320px}
h3.t{font-size:14px;color:var(--gold);margin-bottom:14px;display:flex;align-items:center;gap:8px}
h3.t::after{content:'';flex:1;height:1px;background:linear-gradient(90deg,rgba(232,195,85,.4),transparent)}
label{display:block;margin:9px 0 3px;font-size:11.5px;color:#b8ab93}
input,select{width:100%;padding:9px 11px;border:1px solid var(--line);border-radius:10px;font-family:inherit;
 font-size:13.5px;background:rgba(255,255,255,.06);color:#fff;transition:.2s}
input:focus,select:focus{outline:none;border-color:var(--gold);box-shadow:0 0 0 3px rgba(232,195,85,.12)}
input[type=color]{height:40px;padding:3px;cursor:pointer;background:transparent}
select option{background:#1c1712}
.row{display:flex;gap:8px}.row>div{flex:1}
.btn-full{width:100%;margin-top:14px;padding:12px;font-size:14px}
/* سواچ رنگ‌های آماده */
.swatches{display:grid;grid-template-columns:repeat(6,1fr);gap:6px;margin-top:6px}
.sw{height:26px;border-radius:8px;cursor:pointer;border:2px solid transparent;transition:.2s}
.sw:hover,.sw.sel{border-color:var(--gold);transform:scale(1.1)}
/* صحنه */
.stage-bar{display:flex;gap:8px;margin-bottom:10px;flex-wrap:wrap}
.chip{font-size:11px;padding:5px 12px;border-radius:20px;border:1px solid var(--line);background:transparent;color:#b8ab93;cursor:pointer;font-family:inherit}
.chip.on{background:linear-gradient(135deg,var(--gold),var(--gold2));color:#1c1712;border:none;font-weight:700}
canvas{width:100%;border-radius:14px;box-shadow:0 10px 40px rgba(0,0,0,.5)}
table{width:100%;border-collapse:collapse;margin-top:12px;font-size:12px}
th{background:rgba(232,195,85,.12);color:var(--gold);padding:7px;font-weight:700}
td{border-bottom:1px solid var(--line);padding:6px;text-align:center;color:#d8cfbd}
.badge{display:inline-block;background:rgba(232,195,85,.1);border:1px solid rgba(232,195,85,.3);color:var(--gold);
 border-radius:20px;padding:3px 11px;font-size:11px;margin:3px 2px}
</style>
</head>
<body>
<header>
  <div class="brand">
    <div class="logo">🪵</div>
    <div><h1>محمد دکور</h1><small>استودیو طراحی کابینت ام‌دی‌اف</small></div>
  </div>
  <button class="btn" onclick="savePNG()">⬇ دانلود</button>
</header>

<main>
  <div class="card form">
    <h3 class="t">📐 اندازه‌ها (سانت)</h3>
    <div class="row">
      <div><label>طول دیوار</label><input id="len" type="number" value="300" min="50"></div>
      <div><label>ارتفاع سقف</label><input id="h" type="number" value="270"></div>
    </div>
    <div class="row">
      <div><label>ارتفاع زمینی</label><input id="lh" type="number" value="70"></div>
      <div><label>ارتفاع معلق</label><input id="uh" type="number" value="100"></div>
    </div>
    <div class="row">
      <div><label>فاصله (کاشی)</label><input id="gap" type="number" value="55"></div>
      <div><label>حداکثر درب</label><input id="dw" type="number" value="50"></div>
    </div>
    <div class="row">
      <div><label>سینک از راست</label><input id="sink" type="number" value="100"></div>
      <div><label>عرض سینک</label><input id="sinkW" type="number" value="80"></div>
    </div>
    <div class="row">
      <div><label>اجاق از راست</label><input id="stove" type="number" value="220"></div>
      <div><label>عرض اجاق</label><input id="stoveW" type="number" value="60"></div>
    </div>
    <h3 class="t" style="margin-top:16px">🎨 رنگ درب</h3>
    <input id="color" type="color" value="#1f2a24">
    <div class="swatches" id="swatches"></div>
    <div class="row">
      <div><label>رنگ دیوار</label><input id="wall" type="color" value="#d8cfc0"></div>
      <div><label>مدل</label><select id="style"><option>مدرن</option><option>کلاسیک</option><option>مینیمال</option></select></div>
    </div>
    <label>متریال</label>
    <select id="mat"><option>های‌گلاس</option><option>ممبران</option><option>سلف‌چوب</option><option>وکیوم</option></select>
    <button class="btn btn-full" onclick="draw(true)">🎨 طراحی با انیمیشن</button>
  </div>

  <div class="card cv-panel">
    <h3 class="t">🖼 صحنه طرح — مقیاس دقیق</h3>
    <div class="stage-bar">
      <button class="chip on" id="dayBtn" onclick="setMode('day')">☀ روز</but   <button class="chip" id="nightBtn" onclick="setMode('night')">🌙 شب</button>
    </div>
    <canvas id="cv" width="1200" height="640"></canvas>
    <div id="info" style="margin-top:14px"></div>
    <div id="cutlist"></div>
  </div>
</main>

<script>
const cv=document.getElementById('cv'),ctx=cv.getContext('2d');
const $=id=>document.getElementById(id);
let mode='day',animT=1,raf=null;

/* سواچ رنگ‌های حرفه‌ای */
const SW=[['#1f2a24','سبز جنگلی'],['#111111','مشکی مات'],['#e8e2d5','کرم بژ'],['#5b6470','طوسی دودی'],
['#7a4a2b','گردویی'],['#2c3e5d','آبی اقیانوسی'],['#8c1f28','زرشکی'],['#c9b28a','طلایی مات'],
['#f2efe9','سفید براق'],['#3d3a35','زغالی'],['#4a5d4a','زیتونی'],['#6e3b4f','بادمجانی']];
$('swatches').innerHTML=SW.map((s,i)=>`<div class="sw" style="background:${s[0]}" title="${s[1]}" onclick="pick('${s[0]}',this)"></div>`).join('');
function pick(c,el){$('color').value=c;document.querySelectorAll('.sw').forEach(x=>x.classList.remove('sel'));el.classList.add('sel');draw();}

function setMode(m){mode=m;$('dayBtn').classList.toggle('on',m==='day');$('nightBtn').classList.toggle('on',m==='night');draw();}

/* آپدیت زنده با هر تغییر */
document.querySelectorAll('input,select').forEach(el=>el.addEventListener('input',()=>draw()));

function animate(){animT=0;const step=()=>{animT=Math.min(1,animT+0.04);draw();if(animT<1)raf=requestAnimationFrame(step);};cancelAnimationFrame(raf);step();}

function draw(anim){
  const L=+$('len').value,H=+$('h').value,lh=+$('lh').value,uh=+$('uh').value,gap=+$('gap').value,dwMax=+$('dw').value;
  const sinkX=+$('sink').value,sinkW=+$('sinkW').value,stoveX=+$('stove').value,stoveW=+$('stoveW').value;
  const doorC=$('color').value,wallC=$('wall').value;
  ctx.clearRect(0,0,cv.width,cv.height);
  const scale=Math.min((cv.width-180)/L,(cv.height-140)/H);
  const ox=(cv.width-L*scale)/2,oy=cv.height-80;
  const X=v=>ox+v*scale,Y=v=>oy-v*scale,S=v=>v*scale;

  /* پس‌زمینه صحنه */
  ctx.fillStyle=mode==='day'?'#f2ead9':'#171310';
  ctx.fillRect(0,0,cv.width,cv.height);
  const skyG=ctx.createLinearGradient(0,0,0,oy);
  skyG.addColorStop(0,mode==='day'?'rgba(255,244,214,.5)':'rgba(80,60,25,.25)');
  skyG.addColorStop(1,'transparent');
  ctx.fillStyle=skyG;ctx.fillRect(0,0,cv.width,oy);

  /* دیوار */
  const g=ctx.createLinearGradient(X(0),0,X(L),0);
  g.addColorStop(0,shade(wallC,mode==='day'?-12:-45));g.addColorStop(.5,mode==='day'?wallC:shade(wallC,-25));g.addColorStop(1,shade(wallC,mode==='day'?-8:-38));
  ctx.fillStyle=g;ctx.fillRect(X(0),Y(H),S(L),S(H));

  /* کف چوبی */
  ctx.fillStyle=mode==='day'?'#a08254':'#4a3a26';ctx.fillRect(0,oy,cv.width,80);
  ctx.strokeStyle=mode==='day'?'rgba(0,0,0,.12)':'rgba(255,255,255,.05)';
  for(let i=0;i<12;i++){const yy=oy+6+i*6.5;ctx.beginPath();ctx.moveTo(0,yy);ctx.lineTo(cv.width,yy);ctx.stroke();}
  ctx.fillStyle='rgba(0,0,0,.3)';ctx.fillRect(0,oy,cv.width,8);

  /* نور آویز شب */
  if(mode==='night'){
    ctx.fillStyle='rgba(255,220,140,.06)';
    for(const cx of [sinkX+sinkW/2,stoveX+stoveW/2]){ctx.beginPath();ctx.arc(X(cx),Y(230),S(120),0,7);ctx.fill();}
  }

  const y1=lh,y2=lh+gap,y3=y2+uh;
  /* اسپلش */
  ctx.fillStyle=shade(wallC,mode==='day'?8:-15);ctx.fillRect(X(0),Y(y2),S(L),S(gap));

  /* کابینت‌ها با انیمیشن */
  ctx.save();ctx.shadowColor='rgba(0,0,0,.35)';ctx.shadowBlur=14;
  drawRun(L,y1,doorC,scale,ox,oy,animT);
  drawRun(L,y3,doorC,scale,ox,oy,animT);
  ctx.restore();

  /* سینک و اجاق */
  fixture(sinkX,sinkW,y1,'🚿 سینک',scale,ox,oy,animT);
  fixture(stoveX,stoveW,y1,'🔥 اجاق',scale,ox,oy,animT);
  /* هود */
  const hg=ctx.createLinearGradient(0,Y(y2+32),0,Y(y2+2));
  hg.addColorStop(0,'#666');hg.addColorStop(1,'#1a1a1a');
  ctx.fillStyle=hg;ctx.fillRect(X(stoveX+stoveW/2)-S(37),Y(y2+32),S(74),S(30));
  ctx.fillStyle='#e8c355';ctx.fillRect(X(stoveX+stoveW/2)-S(8),Y(y2+2),S(16),S(6));

  /* خط‌کش */
  rulerH(ox,oy+26,L,'طول کل: '+L+' سانت',scale);
  rulerV(ox-26,oy,lh,lh+'',scale);rulerV(ox-26,oy-y2,gap,gap+'',scale);rulerV(X(L)+26,oy-y2,uh,uh+'',scale);

  ctx.fillStyle=mode==='day'?'#5a4632':'#e8c355';ctx.font='bold 24px Vazirmatn';ctx.textAlign='center';
  ctx.fillText('محمد دکور  ✦  '+$('style').value+'  ✦  '+$('mat').value,cv.width/2,34);
  ctx.textAlign='start';

  /* اطلاعات */
  const n=Math.max(1,Math.ceil(L/dwMax)),dw=Math.round(L/n*10)/10;
  $('info').innerHTML='<span class="badge">🔢 '+n+' درب × '+dw+' سانت</span>'+
   '<span class="badge">📐 زمینی '+lh+' | کاشی '+gap+' | معلق '+uh+'</span>'+
   '<span class="badge">🚿 سینک '+sinkW+'cm</span><span class="badge">🔥 اجاق '+stoveW+'cm</span>';
  const dLH=lh-12,dUH=uh-12;
  const aD=n*(dw*dLH+dw*dUH)/10000,aB=n*(dw-2)*58*4/10000,tot=aD+aB,sheets=Math.ceil(tot/2.9768);
  $('cutlist').innerHTML='<table><tr><th>قطعه</th><th>تعداد</th><th>طول</th><th>عرض</th><th>ضخامت</th></tr>'+
   '<tr><td>درب زمینی</td><td>'+n+'</td><td>'+dw+'</td><td>'+dLH+'</td><td>16mm</td></tr>'+
   '<tr><td>درب معلق</td><td>'+n+'</td><td>'+dw+'</td><td>'+dUH+'</td><td>16mm</td></tr>'+
   '<tr><td>جان/کف/سقف بدنه</td><td>'+(n*4)+'</td><td>'+(dw-2)+'</td><td>58</td><td>8mm</td></tr></table>'+
   '<table><tr><th>متراژ درب</th><th>متراژ بدنه</th><th>جمع m²</th><th>ورق ۱۲۲×۲۴۴</th></tr>'+
   '<tr><td>'+aD.toFixed(2)+'</td><td>'+aB.toFixed(2)+'</td><td><b>'+tot.toFixed(2)+'</b></td><td><b>≈ '+sheets+' ورق</b></td></tr></table>';
}

function drawRun(L,yTop,doorC,scale,ox,oy,t){
  const dwMax=+$('dw').value;
  const n=Math.max(1,Math.ceil(L/dwMax)),dw=L/n,h=yTop-10;
  const X=v=>ox+v*scale,Y=v=>oy-v*scale,S=v=>v*scale;
  ctx.fillStyle='#3a3226';ctx.fillRect(X(0)-3,Y(yTop)-3,S(L)+6,S(h)+6);
  ctx.fillStyle='#5f523f';ctx.fillRect(X(0),Y(yTop),S(L),S(h));
  ctx.fillStyle='#33291d';ctx.fillRect(X(0),Y(10),S(L),S(10));
  for(let i=0;i<n;i++){
    /* انیمیشن: درب‌ها یکی‌یکی بالا میان */
    const dl=Math.max(0,Math.min(1,(t*1.4)-i*0.08));
    const off=(1-dl)*S(30);
    const x=L-(i+1)*dw;
    ctx.save();ctx.translate(0,off);ctx.globalAlpha=dl;
    const dg=ctx.createLinearGradient(X(x),Y(yTop),X(x+dw),Y(yTop-h));
    dg.addColorStop(0,shade(doorC,22));dg.addColorStop(.4,doorC);dg.addColorStop(.7,shade(doorC,10));dg.addColorStop(1,shade(doorC,-14));
    ctx.fillStyle=dg;ctx.fillRect(X(x+1),Y(yTop-1),S(dw-2),S(h-2));
    ctx.strokeStyle='rgba(0,0,0,.35)';ctx.lineWidth=1.5;ctx.strokeRect(X(x+1),Y(yTop-1),S(dw-2),S(h-2));
    /* شیار مدرن بالای درب */
    ctx.fillStyle='rgba(0,0,0,.25)';ctx.fillRect(X(x+2),Y(yTop-4),S(dw-4),S(3));
    /* دستگیره طلایی */
    ctx.fillStyle='#e8c355';ctx.fillRect(X(x+dw/2)-S(14),Y(yTop)-S(6),S(28),S(5));
    ctx.fillStyle='rgba(255,255,255,.9)';ctx.font='bold 13px Vazirmatn';ctx.textAlign='center';
    ctx.fillText(Math.round(dw)+' cm',X(x)+S(dw/2),Y(yTop/2+8));ctx.textAlign='start';
    ctx.restore();
  }
}

function fixture(x,w,yTop,label,scale,ox,oy,t){
  const X=v=>ox+v*scale,Y=v=>oy-v*scale,S=v=>v*scale;
  const dl=Math.max(0,Math.min(1,t*1.6));
  ctx.save();ctx.globalAlpha=dl;
  ctx.fillStyle='rgba(255,255,255,.25)';ctx.fillRect(X(x),Y(yTop-1),S(w),S(yTop-11));
  ctx.strokeStyle='#e8c355';ctx.lineWidth=2.5;ctx.setLineDash([6,4]);ctx.strokeRect(X(x),Y(yTop-1),S(w),S(yTop-11));ctx.setLineDash([]);
  ctx.fillStyle='#1c1712';ctx.font='bold 14px Vazirmatn';ctx.textAlign='center';
  ctx.fillText(label+' '+w+'cm',X(x)+S(w/2),Y(yTop/2+7));ctx.textAlign='start';
  ctx.restore();
}

function rulerH(px,py,len,label,scale){
  ctx.strokeStyle='#a08c66';ctx.lineWidth=1.5;
  ctx.beginPath();ctx.moveTo(px,py);ctx.lineTo(px+len*scale,py);ctx.stroke();
  ctx.fillStyle='#c9b78c';ctx.font='bold 14px Vazirmatn';ctx.textAlign='center';
  ctx.fillText(label,px+len*scale/2,py+20);ctx.textAlign='start';
}
function rulerV(px,py,h,label,scale){
  ctx.strokeStyle='#a08c66';ctx.beginPath();ctx.moveTo(px,py);ctx.lineTo(px,py-h*scale);ctx.stroke();
  ctx.save();ctx.translate(px-7,py-h*scale/2);ctx.rotate(-Math.PI/2);
  ctx.fillStyle='#c9b78c';ctx.font='12px Vazirmatn';ctx.textAlign='center';ctx.fillText(label,0,0);ctx.restore();
}
function shade(hex,p){const n=parseInt(hex.slice(1),16);const f=c=>Math.max(0,Math.min(255,c+p));
 return '#'+[(n>>16)&255,(n>>8)&255,n&255].map(c=>f(c).toString(16).padStart(2,'0')).join('');}
function savePNG(){const a=document.createElement('a');a.download='mohammad-decor.png';a.href=cv.toDataURL();a.click();}

/* شروع با انیمیشن */
animate();
</script>
</body>
</html>
