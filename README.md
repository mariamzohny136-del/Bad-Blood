BAD BLOOD.html](https://github.com/user-attachments/files/36567621/light-wars-online.html)

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Light Wars Web: Laser Tag</title>
<meta name="claude:search" content="A mobile browser laser tag game inspired by AR shooter apps. It uses your phone camera as the background and your phone's motion sensors to aim. Turn around to find hostile drones, tap Fire to shoot them before their red lock ring closes. Looks like a bright cyan sunburst with a navy blaster. Works in Safari without an app install.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no">
<style>
:root{--ink:#0e1a2b;--cy:#3ec6d6;--am:#ffb020;--red:#ff3d5a;--white:#f4fbff;box-sizing:border-box}
*{box-sizing:inherit;-webkit-tap-highlight-color:transparent;-webkit-user-select:none;user-select:none}
html,body{height:100%;margin:0;overflow:hidden;background:var(--ink);color:var(--white);font-family:"Avenir Next Rounded","Arial Rounded MT Bold",system-ui,sans-serif;font-weight:800;touch-action:none}
#bg{position:fixed;top:0;left:0;right:0;bottom:0;background:repeating-conic-gradient(from 0deg at 50% 40%,#4fd3e0 0 8deg,#2aa9ba 8deg 16deg)}
#v{position:fixed;top:0;left:0;right:0;bottom:0;width:100%;height:100%;object-fit:cover;display:none}
#c{position:fixed;top:0;left:0;right:0;bottom:0;width:100%;height:100%}
.hud{position:fixed;left:0;right:0;display:flex;justify-content:space-between;align-items:center;padding:0 14px;pointer-events:none}
#top{top:0;padding-top:calc(env(safe-area-inset-top,0px) + 10px);gap:10px}
#bot{bottom:0;padding-bottom:calc(env(safe-area-inset-bottom,0px) + 18px);align-items:flex-end}
.pill{background:rgba(14,26,43,.72);border-radius:14px;padding:8px 12px;font-size:18px;min-width:76px;text-align:center}
#hpw{flex:1;height:16px;background:rgba(14,26,43,.72);border-radius:9px;overflow:hidden}
#hp{height:100%;width:100%;background:var(--cy);transition:width .15s}
.btn{pointer-events:auto;border:0;color:var(--ink);font:inherit;border-radius:50%;touch-action:none}
#fire{width:104px;height:104px;background:var(--am);font-size:22px;box-shadow:0 0 0 6px rgba(255,176,32,.3)}
#fire:active{transform:scale(.94)}
#rel{width:72px;height:72px;background:var(--cy);font-size:14px}
#ammo{font-size:26px;text-align:center;line-height:1.1}
#ammo small{display:block;font-size:12px;opacity:.8}
.ov{position:fixed;top:0;left:0;right:0;bottom:0;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;padding:24px;background:rgba(14,26,43,.86)}
.ov.off{display:none}
h1{font-size:44px;margin:0 0 6px;letter-spacing:-.5px;line-height:1}
p{margin:6px 0;max-width:320px;font-size:16px;line-height:1.35;font-weight:700}
#go,#again{pointer-events:auto;margin-top:18px;border:0;border-radius:18px;background:var(--am);color:var(--ink);font:inherit;font-size:22px;padding:14px 34px}
#note{font-size:13px;opacity:.8;min-height:34px}
#flash{position:fixed;top:0;left:0;right:0;bottom:0;background:var(--red);opacity:0;pointer-events:none}
#nick{pointer-events:auto;margin-top:14px;border:0;border-radius:14px;padding:12px 14px;font:inherit;font-size:18px;text-align:center;width:220px;background:var(--white);color:var(--ink);-webkit-user-select:text;user-select:text}
#board{position:fixed;left:14px;top:calc(env(safe-area-inset-top,0px) + 56px);display:flex;flex-direction:column;gap:3px;font-size:13px;pointer-events:none}
#board div{background:rgba(14,26,43,.72);border-radius:9px;padding:3px 9px;display:flex;gap:10px;justify-content:space-between;min-width:120px}
#chips{position:fixed;left:0;right:0;bottom:calc(env(safe-area-inset-bottom,0px) + 140px);display:flex;gap:8px;justify-content:center;flex-wrap:wrap;padding:0 14px;pointer-events:none}
#chips button{pointer-events:auto;border:0;border-radius:14px;padding:8px 12px;font:inherit;font-size:14px;color:var(--ink)}
#room{font-size:13px;opacity:.85}
#inv{margin-top:10px;border:0;border-radius:14px;background:var(--cy);color:var(--ink);font:inherit;font-size:16px;padding:10px 20px}
#link{font-size:12px;opacity:.8;word-break:break-all;-webkit-user-select:text;user-select:text}
</style>
</head>
<body>
<div id="bg"></div>
<video id="v" playsinline muted autoplay></video>
<canvas id="c"></canvas>
<div id="flash"></div>
<div id="board"></div>
<div id="chips"></div>
<div class="hud" id="top"><div class="pill" id="sc">0</div><div id="hpw"><div id="hp"></div></div><div class="pill" id="tm">60</div></div>
<div class="hud" id="bot">
  <button class="btn" id="rel">RELOAD</button>
  <div id="ammo"><span id="am">12</span><small>shots</small></div>
  <button class="btn" id="fire">FIRE</button>
</div>
<div class="ov" id="intro">
  <h1>Light Wars</h1>
  <p>Laser tag against drones and your friends, in the room you are standing in.</p>
  <p>Allow camera and motion. Turn your body to find a drone, put the crosshair on it, and tap Fire. Shoot before its red ring closes or it hits you.</p>
  <p>With friends: stand where you can see each other. Aim at a friend, tap their Pin chip, then shoot the ring that appears on them.</p>
  <input id="nick" maxlength="12" placeholder="Your name" autocomplete="off">
  <button id="go">Start game</button>
  <p id="room"></p>
  <button id="inv">Invite friends</button>
  <p id="link"></p>
  <p id="note"></p>
</div>
<div class="ov off" id="end">
  <h1 id="et">Time!</h1>
  <p id="es"></p>
  <button id="again">Play again</button>
</div>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
/* Private rooms by link. The code in the link (#r=xxxxxx) is the room: only people who get the link join. */
(function(){
var code=(location.hash.match(/r=([a-z0-9]{4,12})/)||[])[1]||Math.random().toString(36).slice(2,8);
try{history.replaceState(null,'','#r='+code)}catch(e){location.hash='r='+code}
var HID='lightwars-'+code,peer=null,isHost=false,myId=null,hostConn=null,conns={},states={},handlers=[],ready=null,tmo=0,bt=0;
var lk=document.getElementById('link'),inv=document.getElementById('inv');
lk.textContent=location.href;
inv.onclick=async function(){var u=location.href;try{if(navigator.share){await navigator.share({title:'Light Wars',text:'Join my laser tag match',url:u});return}}catch(e){}try{await navigator.clipboard.writeText(u);inv.textContent='Link copied'}catch(e){inv.textContent='Copy the link below'}};
function list(){return Object.keys(states).map(function(id){return{peer:id,by:null,isMe:id===myId,sameTab:id===myId,kind:'viewer',guest:false,presence:states[id],updatedAt:Date.now()}})}
function notify(){if(tmo)return;tmo=setTimeout(function(){tmo=0;var p=list();handlers.forEach(function(h){try{h({peers:p,joined:[],left:[],updated:[]})}catch(e){}})},40)}
function bcast(){if(bt)return;bt=setTimeout(function(){bt=0;var m={t:'s',s:states};Object.keys(conns).forEach(function(k){try{if(conns[k].open)conns[k].send(m)}catch(e){}})},80)}
function merge(id,patch){var o=Object.assign({},states[id]||{});for(var k in patch){if(patch[k]===null)delete o[k];else o[k]=patch[k]}states[id]=o}
var api={
  presence:function(patch){merge(myId,patch);if(isHost)bcast();else if(hostConn&&hostConn.open){try{hostConn.send({t:'p',d:patch})}catch(e){}}notify();return Promise.resolve()},
  onPeers:function(h){handlers.push(h);notify();return function(){handlers=handlers.filter(function(x){return x!==h})}},
  on:function(){return function(){}},emit:function(){return Promise.resolve()},peers:list,connected:function(){return true}
};
function hostSetup(){
  isHost=true;myId=HID;states[myId]={};
  peer.on('connection',function(c){
    c.on('open',function(){conns[c.peer]=c;states[c.peer]={}});
    c.on('data',function(m){if(m&&m.t==='p'&&m.d&&typeof m.d==='object'){merge(c.peer,m.d);bcast();notify()}});
    c.on('close',function(){delete conns[c.peer];delete states[c.peer];bcast();notify()});
    c.on('error',function(){});
  });
  ready(api);
}
function clientSetup(){
  hostConn=peer.connect(HID);
  hostConn.on('open',function(){ready(api)});
  hostConn.on('data',function(m){if(m&&m.t==='s'&&m.s){var own=states[myId];states=m.s;if(own)states[myId]=own;notify()}});
  hostConn.on('close',function(){var own=states[myId];states={};states[myId]=own;notify()});
  hostConn.on('error',function(){});
}
function start(){
  if(typeof Peer==='undefined'){ready(null);return}
  peer=new Peer(HID);
  peer.on('open',hostSetup);
  peer.on('error',function(e){
    if(e&&e.type==='unavailable-id'){
      try{peer.destroy()}catch(x){}
      peer=new Peer();
      peer.on('open',function(id){myId=id;states[myId]={};clientSetup()});
      peer.on('error',function(){});
    }
  });
}
window.claude={use:function(n){return n!=='room'?Promise.resolve(null):new Promise(function(res){ready=res;setTimeout(function(){res(null)},9000);start()})}};
})();
</script>
<script>
const $=id=>document.getElementById(id);
const cv=$('c'),g=cv.getContext('2d'),vid=$('v');
let W,H;
function rs(){const d=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;cv.width=W*d;cv.height=H*d;g.setTransform(d,0,0,d,0,0)}
addEventListener('resize',rs);rs();
const nd=a=>((a%360)+540)%360-180, rnd=(a,b)=>a+Math.random()*(b-a);
const CY=()=>H*.42, PPD=()=>W/55;
let yaw=0,pitch=0,a0=null,offY=0,offP=0,run=false,oriOn=false,stream=null,ac=null;
let bots=[],fx=[],beam=0,score=0,hp=100,ammo=12,reloading=0,left=60,spawnT=0,recoil=0,hurt=0,T=0,last=0,best=0;
try{best=+localStorage.getItem('lw_best')||0}catch(e){}
const vy=()=>nd(yaw+offY), vp=()=>Math.max(-60,Math.min(60,pitch+offP));
function onOri(e){if(e.alpha==null)return;if(a0===null)a0=e.alpha;yaw=-(e.alpha-a0);pitch=e.beta-90}
function proj(b){return{x:W/2+nd(b.y-vy())*PPD(),y:CY()-(b.p+(b.ph===undefined?0:Math.sin(T*1.6+b.ph)*3)-vp())*PPD()}}
function snd(f,d,type,v){if(!ac)return;try{const o=ac.createOscillator(),gn=ac.createGain();o.type=type;o.frequency.setValueAtTime(f,ac.currentTime);o.frequency.exponentialRampToValueAtTime(Math.max(40,f/3),ac.currentTime+d);gn.gain.setValueAtTime(v||.12,ac.currentTime);gn.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(gn);gn.connect(ac.destination);o.start();o.stop(ac.currentTime+d)}catch(e){}}
function spawn(){const lk=rnd(4,7);bots.push({y:vy()+rnd(-110,110),p:rnd(-8,22),hp:2,s:rnd(.85,1.3),lock:lk,lk,ph:rnd(0,6),v:rnd(-7,7),hit:0})}
function reload(){if(reloading||ammo===12)return;reloading=1.1;snd(300,.2,'sawtooth',.08)}
function fire(){
  if(!run||reloading)return;
  if(ammo<=0){reload();return}
  ammo--;recoil=1;beam=.12;snd(900,.12,'square',.1);
  let hit=null,bd=1e9;
  bots.forEach(b=>{const p=proj(b),d=Math.hypot(p.x-W/2,p.y-CY());if(d<b.s*34&&d<bd){bd=d;hit=b}});
  const pk=pinHit();if(pk&&(!hit||pk.d<bd)){tagFriend(pk.id);hit=null}
  if(hit){hit.hp--;hit.hit=.15;const p=proj(hit);
    if(hit.hp<=0){score+=100;bots.splice(bots.indexOf(hit),1);snd(180,.4,'sawtooth',.15);for(let i=0;i<16;i++)fx.push({x:p.x,y:p.y,vx:rnd(-220,220),vy:rnd(-220,220),t:.5})}
    else{score+=25;snd(500,.15,'triangle',.12)}}
  if(ammo===0)reload();
}
function update(dt){
  T+=dt;left-=dt;spawnT-=dt;pubT-=dt;if(pubT<=0){pubT=.25;pub()}
  const maxB=2+Math.floor((60-left)/20);
  if(bots.length<maxB&&spawnT<=0){spawn();spawnT=1.2}
  bots.forEach(b=>{b.y+=b.v*dt;b.hit=Math.max(0,b.hit-dt);b.lock-=dt;
    if(b.lock<=0){hp-=12;hurt=1;snd(120,.3,'sawtooth',.18);b.lock=b.lk=rnd(4,6.5)}});
  if(reloading>0){reloading-=dt;if(reloading<=0){reloading=0;ammo=12}}
  recoil=Math.max(0,recoil-dt*8);beam=Math.max(0,beam-dt);hurt=Math.max(0,hurt-dt*2.5);
  fx.forEach(f=>{f.x+=f.vx*dt;f.y+=f.vy*dt;f.t-=dt});fx=fx.filter(f=>f.t>0);
  if(hp<=0||left<=0)finish(hp<=0?'Eliminated':'Time!');
}
function finish(t){
  run=false;pub();const nb=score>best;if(nb){best=score;try{localStorage.setItem('lw_best',best)}catch(e){}}
  $('et').textContent=t;$('es').textContent='Score '+score+(nb?'. New best!':'. Best '+best)+rankText();$('end').classList.remove('off');
}
function drone(b,p){
  const r=b.s*30,f=b.hit>0;
  g.save();g.translate(p.x,p.y);
  g.fillStyle=f?'#fff':'#2a3f66';g.strokeStyle='#3ec6d6';g.lineWidth=3;
  g.beginPath();g.ellipse(-r*1.15,0,r*.55,r*.2,-.3,0,7);g.ellipse(r*1.15,0,r*.55,r*.2,.3,0,7);g.fill();g.stroke();
  g.fillStyle=f?'#fff':'#1b2a47';g.beginPath();g.arc(0,0,r,0,7);g.fill();g.stroke();
  g.fillStyle='#ff3d5a';g.shadowColor='#ff3d5a';g.shadowBlur=14;g.beginPath();g.arc(0,0,r*.38,0,7);g.fill();g.shadowBlur=0;
  const k=1-Math.max(0,b.lock)/b.lk;
  g.strokeStyle=k>.7?'#ff3d5a':'#ffb020';g.lineWidth=5;g.beginPath();g.arc(0,0,r+11,-Math.PI/2,-Math.PI/2+k*6.283);g.stroke();
  g.fillStyle='rgba(14,26,43,.8)';g.fillRect(-r,-r-26,r*2,7);g.fillStyle='#3ec6d6';g.fillRect(-r,-r-26,r*2*b.hp/2,7);
  g.restore();
}
function arrow(p){
  const m=34,x=Math.max(m,Math.min(W-m,p.x)),y=Math.max(90,Math.min(H-150,p.y));
  if(x===p.x&&y===p.y)return;
  const a=Math.atan2(p.y-CY(),p.x-W/2);
  g.save();g.translate(x,y);g.rotate(a);g.globalAlpha=.6+.4*Math.sin(T*8);g.fillStyle='#ff3d5a';
  g.beginPath();g.moveTo(16,0);g.lineTo(-10,-12);g.lineTo(-10,12);g.closePath();g.fill();g.restore();
}
function drawRadar(){
  const R=Math.min(56,W*.15),cx=W-R-14,cy=R+74,r2=Math.PI/180;
  g.save();g.translate(cx,cy);
  g.fillStyle='rgba(14,26,43,.72)';g.beginPath();g.arc(0,0,R,0,7);g.fill();
  g.fillStyle='rgba(255,255,255,.16)';g.beginPath();g.moveTo(0,0);g.arc(0,0,R,-Math.PI/2-.48,-Math.PI/2+.48);g.closePath();g.fill();
  g.strokeStyle='rgba(62,198,214,.6)';g.lineWidth=1.5;g.beginPath();g.arc(0,0,R,0,7);g.moveTo(R/2,0);g.arc(0,0,R/2,0,7);g.moveTo(0,-R);g.lineTo(0,R);g.moveTo(-R,0);g.lineTo(R,0);g.stroke();
  const blip=(yw,rr,c,sz)=>{const a=nd(yw-vy())*r2;g.fillStyle=c;g.beginPath();g.arc(Math.sin(a)*rr,-Math.cos(a)*rr,sz,0,7);g.fill()};
  bots.forEach(b=>{const rr=R*Math.max(.3,Math.min(.9,1.25-b.s*.75)),urgent=b.lock<1.5&&Math.sin(T*14)>0;blip(b.y,rr,urgent?'#fff':'#ff3d5a',urgent?6:4.5)});
  for(const id in pins){const q=pins[id];blip(q.y,R*.6,q.c,5)}
  g.fillStyle='#fff';g.beginPath();g.arc(0,0,3.5,0,7);g.fill();
  g.restore();
}
function gun(){
  const x=W*.52,y=H-70+recoil*16;
  g.save();g.translate(x,y);g.rotate(-.06);
  g.fillStyle='#1d2c4a';g.strokeStyle='#3ec6d6';g.lineWidth=3;
  g.beginPath();g.moveTo(-46,70);g.lineTo(-30,-20);g.lineTo(-14,-95);g.lineTo(14,-95);g.lineTo(30,-20);g.lineTo(46,70);g.closePath();g.fill();g.stroke();
  g.fillStyle='#ffb020';g.fillRect(-14,-110,28,18);
  g.fillStyle='#3ec6d6';g.fillRect(-4,-80,8,70);
  g.restore();
}
function draw(){
  g.clearRect(0,0,W,H);
  bots.forEach(b=>{const p=proj(b);arrow(p);if(p.x>-60&&p.x<W+60&&p.y>-60&&p.y<H+60)drone(b,p)});
  fx.forEach(f=>{g.globalAlpha=f.t*2;g.fillStyle='#ffb020';g.beginPath();g.arc(f.x,f.y,5,0,7);g.fill()});g.globalAlpha=1;
  if(beam>0){g.strokeStyle='#3ec6d6';g.globalAlpha=beam*8;g.lineWidth=6;g.lineCap='round';g.beginPath();g.moveTo(W*.52,H-175);g.lineTo(W/2,CY());g.stroke();g.globalAlpha=1}
  const cx=W/2,cy=CY();g.strokeStyle='#fff';g.lineWidth=3;g.beginPath();g.arc(cx,cy,22,0,7);
  g.moveTo(cx-34,cy);g.lineTo(cx-12,cy);g.moveTo(cx+12,cy);g.lineTo(cx+34,cy);g.moveTo(cx,cy-34);g.lineTo(cx,cy-12);g.moveTo(cx,cy+12);g.lineTo(cx,cy+34);g.stroke();
  if(reloading>0){g.fillStyle='#fff';g.font='800 20px system-ui';g.textAlign='center';g.fillText('Reloading...',cx,cy+62)}
  gun();
  drawPins();drawRadar();$('flash').style.opacity=hurt*.45;$('sc').textContent=score;$('tm').textContent=Math.max(0,Math.ceil(left));
  $('hp').style.width=Math.max(0,hp)+'%';$('am').textContent=ammo;
}
function loop(ts){requestAnimationFrame(loop);const dt=Math.min(.05,(ts-last)/1000||0);last=ts;if(run)update(dt);draw()}
requestAnimationFrame(loop);
/* multiplayer: everyone who opens the link shares one room; state travels in presence */
let room=null,peers=[],pins={},seen={},myHits={},nick='Player',pubT=0;
const COLS=['#ff3d5a','#ffb020','#9b7bff','#5be37d','#ff7ad9'],col=COLS[Math.random()*5|0];
try{nick=localStorage.getItem('lw_nick')||'Player'}catch(e){}
$('nick').value=nick==='Player'?'':nick;
const mePeer=()=>{const m=peers.find(p=>p.isMe&&p.sameTab);return m&&m.peer};
const others=()=>peers.filter(p=>!p.isMe&&p.kind==='viewer');
const pn=p=>String(p.presence.name||'Player').slice(0,12);
const pc=p=>/^#[0-9a-f]{6}$/i.test(p.presence.col)?p.presence.col:'#ffffff';
function pub(full){if(!room)return;const d={score,hp:Math.max(0,Math.round(hp)),run};if(full){d.name=nick;d.col=col}room.presence(d).catch(()=>{})}
function ranking(){const r=others().map(p=>({n:pn(p),s:+p.presence.score||0}));r.push({n:nick+' (you)',s:score});return r.sort((a,b)=>b.s-a.s)}
function rankText(){return room&&others().length?'. Ranking: '+ranking().slice(0,4).map((r,i)=>(i+1)+') '+r.n+' '+r.s).join(', '):''}
function renderRoom(){
  const o=others();
  $('room').textContent=room?(o.length?(o.length+1)+' players in the room':'Connected. Waiting for friends to open this link.'):'Playing solo.';
  const b=$('board');b.textContent='';
  if(o.length)ranking().slice(0,5).forEach(r=>{const d=document.createElement('div'),a=document.createElement('span'),c=document.createElement('span');a.textContent=r.n;c.textContent=r.s;d.append(a,c);b.append(d)});
  Object.keys(pins).forEach(k=>{if(!o.some(p=>p.peer===k))delete pins[k]});
  const ch=$('chips');ch.textContent='';
  o.forEach(p=>{const k=document.createElement('button');k.textContent='Pin '+pn(p);k.style.background=pc(p);k.onclick=()=>{pins[p.peer]={y:vy(),p:vp(),n:pn(p),c:pc(p)}};ch.append(k)});
}
function checkHits(){const mp=mePeer();if(!mp)return;others().forEach(p=>{const h=+((p.presence.hits||{})['p'+mp])||0,s=seen[p.peer];if(s===undefined){seen[p.peer]=h;return}if(h>s){seen[p.peer]=h;if(run){hp-=15*(h-s);hurt=1;snd(120,.3,'sawtooth',.18)}}else seen[p.peer]=h})}
function pinHit(){let r=null;for(const id in pins){const p=proj(pins[id]),d=Math.hypot(p.x-W/2,p.y-CY());if(d<40&&(!r||d<r.d))r={id,d}}return r}
function tagFriend(id){score+=50;myHits['p'+id]=(myHits['p'+id]||0)+1;if(room)room.presence({hits:myHits,score}).catch(()=>{});snd(500,.15,'triangle',.12)}
function drawPins(){for(const id in pins){const q=pins[id],p=proj(q);g.strokeStyle=q.c;g.lineWidth=4;g.beginPath();g.arc(p.x,p.y,34,0,7);g.stroke();g.fillStyle=q.c;g.font='800 15px system-ui';g.textAlign='center';g.fillText(q.n,p.x,p.y-42)}}
async function joinRoom(){try{if(!window.claude||!claude.use)return;const r=await claude.use('room');if(!r)return;room=r;r.onPeers(c=>{peers=c.peers;checkHits();renderRoom()},()=>{});pub(true);renderRoom()}catch(e){}}
renderRoom();joinRoom();
async function begin(){
  ac=ac||new(window.AudioContext||window.webkitAudioContext)();if(ac.resume)ac.resume();
  try{if(window.DeviceOrientationEvent&&DeviceOrientationEvent.requestPermission)await DeviceOrientationEvent.requestPermission()}catch(e){}
  if(!oriOn){addEventListener('deviceorientation',onOri);oriOn=true}
  if(!stream){
    try{stream=await navigator.mediaDevices.getUserMedia({video:{facingMode:'environment'},audio:false});vid.srcObject=stream;await vid.play();vid.style.display='block'}
    catch(e){$('note').textContent='Camera blocked, so you get a simulated backdrop. Open this page directly in Safari for the AR view.'}
  }
  nick=($('nick').value||'Player').trim().slice(0,12)||'Player';try{localStorage.setItem('lw_nick',nick)}catch(e){}pins={};a0=null;offY=0;offP=0;bots=[];fx=[];score=0;hp=100;ammo=12;reloading=0;left=60;spawnT=.5;
  $('intro').classList.add('off');$('end').classList.add('off');run=true;pub(true);
}
$('go').onclick=begin;$('again').onclick=begin;
let rep=null;
$('fire').addEventListener('pointerdown',e=>{e.preventDefault();fire();rep=setInterval(fire,260)});
['pointerup','pointercancel','pointerleave'].forEach(n=>$('fire').addEventListener(n,()=>{clearInterval(rep)}));
$('rel').addEventListener('pointerdown',e=>{e.preventDefault();reload()});
let lx=0,ly=0;
cv.addEventListener('pointerdown',e=>{lx=e.clientX;ly=e.clientY});
cv.addEventListener('pointermove',e=>{if(!e.buttons&&e.pointerType==='mouse')return;offY-=(e.clientX-lx)*.2;offP+=(e.clientY-ly)*.2;lx=e.clientX;ly=e.clientY});
document.addEventListener('gesturestart',e=>e.preventDefault());
</script>
</body>
</html>
