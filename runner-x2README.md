[index (1).html](https://github.com/user-attachments/files/35568924/index.1.html)
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>RUNNER X2</title>
<style>
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#8bd8ed;font-family:Inter,Arial,sans-serif;color:white}
#game{position:fixed;inset:0}canvas{display:block}
#hud{position:absolute;inset:0;pointer-events:none;display:none}
.pill{background:#071b2bcc;border:1px solid #ffffff35;border-radius:16px;padding:10px 15px;backdrop-filter:blur(8px);font-weight:800;text-shadow:0 2px 4px #0005}
#stats{position:absolute;top:18px;left:18px;display:flex;gap:10px;flex-wrap:wrap}
#pause{position:absolute;right:18px;top:18px;pointer-events:auto;border:0;color:white;font-size:19px;cursor:pointer}
#hint{position:absolute;bottom:20px;left:50%;transform:translateX(-50%);white-space:nowrap;font-size:13px;background:#071b2b99;padding:9px 14px;border-radius:20px}
.screen{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;background:linear-gradient(180deg,#07283a30,#061b2dcc);padding:20px}
.panel{width:min(480px,94vw);text-align:center;background:#071c2be8;border:1px solid #ffffff30;border-radius:28px;padding:30px 26px;box-shadow:0 25px 90px #00121c80}
.logo{font-size:clamp(42px,10vw,68px);font-weight:1000;letter-spacing:3px;line-height:1;margin:0 0 8px;text-shadow:0 5px 0 #06415a}
.logo span{color:#ffcf4a}.sub{color:#b9e5ed;margin:8px 0 24px}
button.main{border:0;border-radius:15px;padding:15px 25px;background:linear-gradient(135deg,#ffcf4a,#ff8c39);color:#142b38;font-weight:1000;font-size:18px;cursor:pointer;box-shadow:0 6px 0 #b85c25;width:100%;margin-top:8px}
button.secondary{border:1px solid #ffffff45;border-radius:13px;padding:12px 18px;background:#ffffff12;color:white;font-weight:800;cursor:pointer;margin-top:12px}
.help{font-size:13px;line-height:1.7;color:#c1dce3;margin-top:18px}
#toast{position:absolute;top:82px;left:50%;transform:translateX(-50%);font-weight:900;background:#092b3bdd;border-radius:20px;padding:10px 18px;display:none}
@media(max-width:600px){#stats{top:10px;left:10px;gap:6px}.pill{padding:8px 10px;font-size:13px}#pause{top:10px;right:10px}.panel{padding:26px 20px}}
.row{display:flex;justify-content:space-between;align-items:center;gap:10px;background:#ffffff12;border-radius:14px;padding:8px 8px 8px 14px;margin-top:8px;font-weight:800;text-align:left}.row button:disabled{opacity:.6}.tabs{display:flex;gap:8px;justify-content:center;flex-wrap:wrap}#shopList{max-height:42vh;overflow:auto}
#pw .pill{font-size:17px}input#code{width:100%;padding:14px;border-radius:13px;border:1px solid #ffffff45;background:#ffffff14;color:white;font-size:18px;text-align:center;margin-top:10px}#prev{display:none;margin:0 auto 8px;border-radius:16px;background:#ffffff14}
html,body{touch-action:none;overscroll-behavior:none;-webkit-user-select:none;user-select:none}.panel{max-height:94vh;overflow:auto;touch-action:pan-y}input,textarea{-webkit-user-select:text;user-select:text}
.in{width:100%;padding:13px;border-radius:13px;border:1px solid #ffffff45;background:#ffffff14;color:white;font-size:17px;text-align:center;margin-top:10px}
textarea#acode{width:100%;height:64px;border-radius:12px;border:1px solid #ffffff45;background:#ffffff14;color:white;font-size:11px;margin-top:10px}
#trickBtn,#cpBtn{pointer-events:auto;position:absolute;color:white;font-weight:900;cursor:pointer}#trickBtn{display:none;right:18px;bottom:72px;width:86px;height:86px;border-radius:50%;font-size:14px;background:#ff8c39cc}#cpBtn{display:none;right:70px;top:18px;border:0;font-size:19px}
.credits{height:150px;overflow:hidden;margin:16px 0;position:relative;color:#c1dce3;line-height:1.9}.credits div{position:absolute;width:100%;animation:roll 14s linear infinite}@keyframes roll{from{top:100%}to{top:-240%}}
#cp .row input[type=checkbox]{transform:scale(1.6);margin-right:6px}#cp .row input[type=range]{width:46%}#cp select{background:#ffffff18;color:white;border:1px solid #ffffff45;border-radius:10px;padding:8px}#cp select option{color:#000}
@media(max-width:600px){#cpBtn{top:10px;right:58px}}
.logo{background:linear-gradient(90deg,#ff5a5f,#ffbd2e,#3ddc84,#2ec5ff,#b36bff,#ff5a5f);background-size:200% 100%;-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent;animation:rb 6s linear infinite;text-shadow:none;filter:drop-shadow(0 4px 0 #06415a)}@keyframes rb{to{background-position:200% 0}}
.screen{background:radial-gradient(circle at 18% 15%,#ff5a9a60,transparent 45%),radial-gradient(circle at 85% 82%,#2ec5ff60,transparent 45%),radial-gradient(circle at 80% 12%,#ffcf4a40,transparent 40%),linear-gradient(180deg,#07283a30,#061b2dcc)}
.panel{box-shadow:0 25px 90px #00121c80,0 0 0 2px #ff8c3944,0 0 44px #b36bff44}
button.main{background:linear-gradient(135deg,#ffcf4a,#ff5a9a);box-shadow:0 6px 0 #b0306a;color:#2a0f24}
button.secondary{background:linear-gradient(135deg,#7a5cff55,#2ec5ff55);border-color:#ffffff55}
#stats .pill{border:0}#stats .pill:nth-child(1){background:linear-gradient(135deg,#ff8c39e6,#ff3d9ae6)}#stats .pill:nth-child(2){background:linear-gradient(135deg,#ffb300e6,#ff8c39e6)}#stats .pill:nth-child(3){background:linear-gradient(135deg,#7a5cffe6,#b36bffe6)}#stats .pill:nth-child(4){background:linear-gradient(135deg,#1e90ffe6,#22c5dde6)}#stats .pill:nth-child(5){background:linear-gradient(135deg,#22c55ee6,#1e90ffe6)}
</style>
</head>
<body>
<div id="game"></div>
<div id="hud">
 <div id="stats"><div class="pill">⭐ <span id="score">0</span></div><div class="pill">🪙 <span id="coins">0</span></div><div class="pill">🏆 <span id="best">0</span></div><div class="pill">⚡ <span id="spd">61</span></div></div>
 <button id="pause" class="pill">Ⅱ</button><button id="cpBtn" class="pill">🎛</button><button id="trickBtn" class="pill" data-i="trickBtn"></button><div id="hint" data-i="hint"></div><div id="toast"></div><div id="flash" style="position:absolute;inset:0;background:#fff;opacity:0;pointer-events:none"></div><div id="pw" style="position:absolute;top:72px;left:18px;display:flex;gap:8px;flex-wrap:wrap"><div class="pill" id="pwM" style="display:none"></div><div class="pill" id="pwX" style="display:none"></div><div class="pill" id="pwB" style="display:none"></div></div>
</div>
<div id="menu" class="screen"><div class="panel">
 <h1 class="logo">RUNNER <span>X2</span></h1><div class="sub" data-i="sub"></div>
 <button class="main" id="start" data-i="play"></button><button class="secondary" id="shopBtn" data-i="shop"></button><button class="secondary" id="langBtn"></button><button class="secondary" id="accBtn" data-i="account"></button><button class="secondary" id="setBtn" data-i="settings"></button>
 <div class="help" style="margin-top:12px"><span data-i="total"></span> <b id="menuW">0</b></div>
 <div class="help"><span data-i="help"></span></div>
 <div class="help"><span data-i="bestl"></span> <b id="menuBest">0</b></div><div class="help" data-i="dev" style="margin-top:6px"></div>
</div></div>
<div id="shop" class="screen" style="display:none"><div class="panel"><h1 class="logo" style="font-size:36px" data-i="shopT"></h1><div class="sub">💰 <b id="wallet">0</b> <span data-i="gold"></span></div><div class="tabs"><button class="secondary" id="tabC" data-i="chars"></button><button class="secondary" id="tabT" data-i="cities"></button><button class="secondary" id="tabB" data-i="boards"></button><button class="secondary" id="tabV" data-i="bikes"></button><button class="secondary" id="tabE" data-i="events"></button><button class="secondary" id="tabK" data-i="coll"></button><button class="secondary" id="tabQ" data-i="quests"></button></div><canvas id="prev"></canvas><div id="shopList"></div><button class="main" id="shopBack" data-i="back"></button></div></div>
<div id="set" class="screen" style="display:none"><div class="panel"><h1 class="logo" style="font-size:36px" data-i="setT"></h1><input id="code" autocomplete="off" spellcheck="false"><div id="setMsg" class="help" style="min-height:22px;font-weight:800"></div><button class="main" id="setOk" data-i="apply"></button><button class="secondary" id="setBack" data-i="back"></button></div></div>
<div id="acc" class="screen" style="display:none"><div class="panel"><h1 class="logo" style="font-size:34px" data-i="account"></h1>
<div id="accIn"><input id="un" class="in" autocomplete="off"><input id="pw1" class="in" type="password" autocomplete="off"><div style="display:flex;gap:8px"><button class="main" id="accLogin" data-i="login"></button><button class="main" id="accReg" data-i="register"></button></div></div>
<div id="accOut" style="display:none"><div class="sub" id="accName"></div><button class="secondary" id="accLogout" data-i="logout"></button></div>
<div class="help" data-i="accHelp"></div><textarea id="acode" spellcheck="false"></textarea>
<div style="display:flex;gap:8px;justify-content:center"><button class="secondary" id="accExp" data-i="accExp"></button><button class="secondary" id="accImp" data-i="accImp"></button></div>
<div id="accMsg" class="help" style="min-height:22px;font-weight:800"></div><button class="main" id="accBack" data-i="back"></button></div></div>
<div id="fin" class="screen" style="display:none;background:#000d"><div class="panel"><h1 class="logo" data-i="endT"></h1><div class="sub" data-i="endS"></div><div class="credits"><div data-i="endC"></div></div><button class="main" id="finBack" data-i="back"></button></div></div>
<div id="cp" class="screen" style="display:none"><div class="panel"><h1 class="logo" style="font-size:30px" data-i="cpT"></h1>
<div class="row"><span data-i="cpFreeze"></span><input type="checkbox" id="cpF"></div>
<div class="row"><span><span data-i="cpSpeed"></span> <b id="cpSv">17</b></span><input type="range" id="cpS" min="8" max="70" value="17"></div>
<div class="row"><span><span data-i="cpJump"></span> <b id="cpJv">x1.0</b></span><input type="range" id="cpJ" min="7" max="20" value="10"></div>
<div class="row"><span data-i="cpGod"></span><input type="checkbox" id="cpG"></div>
<div class="row"><span data-i="cpMag"></span><input type="checkbox" id="cpM"></div>
<div class="row"><span data-i="cpX2"></span><input type="checkbox" id="cpX"></div>
<div class="row"><span data-i="cpTime"></span><select id="cpD"><option value="-1" data-i="t0"></option><option value="0.1" data-i="t1"></option><option value="0.5" data-i="t2"></option><option value="0.7" data-i="t3"></option></select></div>
<div class="tabs" style="margin-top:6px"><button class="secondary" id="cpPortal" data-i="cpPortal"></button><button class="secondary" id="cpBoard" data-i="cpBoard"></button><button class="secondary" id="cpBike" data-i="cpBike"></button><button class="secondary" id="cpScore" data-i="cpScore"></button></div>
<button class="main" id="cpClose" data-i="back"></button></div></div>
<div id="pz" class="screen" style="display:none"><div class="panel"><h1 class="logo" style="font-size:36px" data-i="paused"></h1><button class="main" id="pzGo" data-i="resume"></button><button class="secondary" id="pzHome" data-i="home"></button></div></div>
<div id="over" class="screen" style="display:none"><div class="panel">
 <h1 class="logo" data-i="over"></h1><div class="sub" data-i="sub2"></div>
 <div style="display:flex;justify-content:space-around;margin:22px 0"><div><span data-i="score"></span><br><b id="finalScore" style="font-size:30px">0</b></div><div><span data-i="goldU"></span><br><b id="finalCoins" style="font-size:30px">0</b></div></div>
 <button class="main" id="again" data-i="again"></button><button class="secondary" id="home" data-i="home"></button>
</div></div>
<script type="importmap">{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"}}</script>
<script type="module">
import * as THREE from 'three';
const $=id=>document.getElementById(id),rnd=Math.random,R=a=>a[rnd()*a.length|0],rl=()=>(rnd()*3|0)-1,cl=v=>Math.max(-1,Math.min(1,v));
const scene=new THREE.Scene();scene.background=new THREE.Color(0x8bd8ed);scene.fog=new THREE.Fog(0x8bd8ed,40,150);
const camera=new THREE.PerspectiveCamera(62,innerWidth/innerHeight,.1,220);camera.position.set(0,5.3,10.5);
const renderer=new THREE.WebGLRenderer({antialias:true});renderer.setPixelRatio(Math.min(devicePixelRatio,1.8));renderer.setSize(innerWidth,innerHeight);renderer.shadowMap.enabled=true;renderer.shadowMap.type=THREE.PCFSoftShadowMap;renderer.outputColorSpace=THREE.SRGBColorSpace;$('game').appendChild(renderer.domElement);
const hemi=new THREE.HemisphereLight(0xdaf8ff,0x54734b,2),sun=new THREE.DirectionalLight(0xfff2cf,2.2);scene.add(hemi,sun,sun.target);
sun.position.set(-8,16,11);sun.target.position.set(0,0,3);sun.castShadow=true;sun.shadow.mapSize.set(1024,1024);Object.assign(sun.shadow.camera,{left:-14,right:14,top:14,bottom:-14,far:50});
const mat=(c,r=.8,o={})=>new THREE.MeshStandardMaterial({color:c,roughness:r,...o});
const asph=mat(0x3a444d,.95),walk=mat(0xb4b7ba),curb=mat(0xd9dbdc),white=mat(0xf4f4ee),yel=mat(0xf0c84a),sand=mat(0xe8c77d),sea=mat(0x1f9fbd,.3),foam=mat(0xffffff),gnd=mat(0x2c3238),roofM=mat(0x4a545c),metal=mat(0x2d3640,.5),tire=mat(0x111111),glass=mat(0x1b2a38,.2),concrete=mat(0xb9b6ae,.9),orange=mat(0xf27a22),red=mat(0xd8392f),palmM=mat(0x258b55),trunkM=mat(0x956039),
lampG=mat(0xfff0c0,.4,{emissive:0xffe9a8,emissiveIntensity:0}),shopM=mat(0x1d2b36,.3,{emissive:0xffc470,emissiveIntensity:0}),
gold=mat(0xffc928,.3,{metalness:.4,emissive:0x8a5a00,emissiveIntensity:.6}),goldL=mat(0xffe27a,.3,{emissive:0xb07800,emissiveIntensity:.6}),gem=mat(0x38b6ff,.2,{emissive:0x1070ff,emissiveIntensity:.8}),goldP=new THREE.MeshBasicMaterial({color:0xffd84a}),
awn=[0xd8392f,0x2c8fd0,0xf2a600,0x39a96b].map(c=>mat(c,.7)),carM=[0xff3b3b,0x1e90ff,0xffffff,0x9b5cff,0xffb800,0x22c55e,0xff3d9a,0x22d3ee].map(c=>mat(c,.4)),leafM=[0x3b8f4f,0x2f7a45,0x58a85c].map(c=>mat(c,.9));
const UB=new THREE.BoxGeometry(1,1,1),UC=new THREE.CylinderGeometry(1,1,1,14),US=new THREE.SphereGeometry(1,10,8),UK=new THREE.ConeGeometry(1,1,6),UO=new THREE.OctahedronGeometry(.4);
function M(g,geo,m,x,y,z,sx,sy,sz,s){const o=new THREE.Mesh(geo,m);o.position.set(x,y,z);o.scale.set(sx,sy,sz);o.castShadow=!!s;o.receiveShadow=m===asph||m===walk||m===gnd;g.add(o);return o}
const bx=(g,m,x,y,z,w,h,d,s)=>M(g,UB,m,x,y,z,w,h,d,s);
// ---- gerçekçi cepheler (pencere dokusu, geceleri ışık yanar)
const CH=[{n:'Kaan',p:0,sk:0xf0bd91,sh:0x1687b4,pa:0x263f67,ha:0x38251e,s:0xe8e8e8},{n:'Ninja',p:250,sk:0xe0b58c,sh:0x1c1c24,pa:0x23232d,ha:0x111111,s:0x444444,acc:'ninja'},{n:'Robot',p:600,sk:0x9aa7b3,sh:0x6d7b88,pa:0x4a5560,ha:0x9aa7b3,s:0x222222,acc:'robot'},{n:'Şampiyon',p:1200,sk:0xf0bd91,sh:0xe6b422,pa:0xb02a2a,ha:0xffd34a,s:0xffffff,acc:'king'},
{n:'Korsan',p:500,sk:0xe8b48a,sh:0xb02a2a,pa:0x2b2b3a,ha:0x222222,s:0x3a2a1a,acc:'pirate'},{n:'Astronot',p:800,sk:0xf0bd91,sh:0xf2f2f2,pa:0xdcdcdc,ha:0x38251e,s:0xb0b0b0,acc:'astro'},{n:'Büyücü',p:900,sk:0xf0bd91,sh:0x5b2d9e,pa:0x3d1f6e,ha:0xf2f2f2,s:0x2a1a40,acc:'wizard'},{n:'Şövalye',p:1000,sk:0xf0bd91,sh:0x9aa4ad,pa:0x7b858e,ha:0x38251e,s:0x4a4f55,acc:'knight'},{n:'Kovboy',p:700,sk:0xe0a878,sh:0x8a5a35,pa:0x2c4a7a,ha:0x4a2f1a,s:0x3a2412,acc:'cowboy'},
{n:'Uzaylı',p:1100,sk:0x6be26b,sh:0xc0c8d8,pa:0x3a4a8a,ha:0x6be26b,s:0x222222,acc:'alien'},{n:'Zombi',p:650,sk:0x8fb070,sh:0x5a4a3a,pa:0x3a4a3a,ha:0x2a2a1a,s:0x2a2a2a,acc:'zombie'},{n:'Süper Kahraman',p:1300,sk:0xf0bd91,sh:0x1a4fd0,pa:0xd02020,ha:0x111111,s:0xd02020,acc:'hero'},{n:'Vampir',p:950,sk:0xe8e0e0,sh:0x1a1a1a,pa:0x2a2230,ha:0x111111,s:0x111111,acc:'vampire'},{n:'Samuray',p:1200,sk:0xe0b58c,sh:0xb02a2a,pa:0x2a2a3a,ha:0x111111,s:0x333333,acc:'samurai'}];
const CT=[{n:'Sahil Şehri',p:0,sky:0x8bd8ed,W:['#ff8a65','#4fc3f7','#ffd54f','#ba68c8','#4dd0a1'],g:0x2c3238,side:0xe8c77d,sea:0x1f9fbd,deco:'palm'},
{n:'Neon Tokyo',p:400,sky:0x0b1630,fix:.7,W:['#7c4dff','#18a0fb','#ff3d9a','#00d9c5','#b45cff'],g:0x15181f,side:0x2a2f3a,sea:0x142a4a,deco:'none',neon:1},
{n:'Kar Şehri',p:700,sky:0xcfdde6,W:['#9ad8ff','#ffb3d9','#b8f5d0','#fff0a0','#cbbcff'],g:0x9aa4ab,side:0xf2f6f8,sea:0xaee0ee,deco:'pine'},
{n:'Çöl Şehri',p:1000,sky:0xf4c58a,W:['#ff8f4a','#ffcb47','#ff6f91','#ffb36b','#d98cff'],g:0x8a6f48,side:0xe3b866,sea:0xe3b866,deco:'palm'}];
const sv=(k,d)=>{try{return JSON.parse(localStorage[k])}catch(e){return d}},ld={w:sv('rxW',0),o:sv('rxO',{c:[0],t:[0]}),s:sv('rxS',{c:0,t:0}),e:sv('rxE',{st:Date.now(),p:[0,0,0,0,0,0,0],d:[0,0,0,0,0,0,0],b:0}),k:sv('rxK',{h:[],d:0}),q:sv('rxQ',{v:{},d:{}})};
const AC=sv('rxAcc',{}),cur={n:sv('rxCur','')};
if(cur.n&&AC[cur.n]){const d=AC[cur.n].d||{};ld.w=d.w||0;ld.o=d.o||ld.o;ld.s=d.s||ld.s;ld.e=d.e||ld.e;ld.k=d.k||ld.k;ld.q=d.q||ld.q}else cur.n='';
ld.o.b=ld.o.b||[0];ld.s.b=ld.s.b||0;ld.o.v=ld.o.v||[0];ld.s.v=ld.s.v||0;
const snap=()=>({w:ld.w,o:ld.o,s:ld.s,e:ld.e,k:ld.k,q:ld.q,b:best});
const save=()=>{try{if(cur.n&&AC[cur.n]){AC[cur.n].d=snap();localStorage.rxAcc=JSON.stringify(AC)}else{localStorage.rxW=ld.w;localStorage.rxO=JSON.stringify(ld.o);localStorage.rxS=JSON.stringify(ld.s);localStorage.rxE=JSON.stringify(ld.e);localStorage.rxK=JSON.stringify(ld.k);localStorage.rxQ=JSON.stringify(ld.q)}}catch(e){}};
let lang=sv('rxL','en');
const TX={en:{sub:'Endless run through the coastal city!',play:'PLAY',shop:'🛒 SHOP',total:'💰 Total gold:',help:'A / D or ← / → : Change lane<br>W / ↑ / SPACE : Jump (again in air: double jump)<br>S / ↓ : Slide (in air: fast drop)<br>On mobile, swipe the screen.',bestl:'Best score:',hint:'← → Lane · ↑ Jump (2x) · ↓ Slide',shopT:'SHOP',gold:'gold',chars:'Characters',cities:'Cities',back:'BACK',over:'RUN <span>OVER</span>',sub2:"Nice try! Let's run once more.",score:'SCORE',goldU:'GOLD',again:'PLAY AGAIN',home:'MAIN MENU',tip:'↑ jump · ↑↑ double jump · ↓ slide',paused:'PAUSED',magnet:'🧲 MAGNET!',poor:'Not enough!',sel:'✔ SELECTED',pick:'SELECT',cop:"🚓 POLICE! One more mistake and you're caught!",x2:'2× COINS!',evDone:'🎁 Weekly goal complete!',evAll:'🏆 All 7 weeks done! +2000',relicNew:'New relic:',collDone:'🏆 Collection complete! +1500',events:'Events',coll:'Collection',evT:'Weekly event: collect 5 gifts each week',week:'Week',evB:'All 7 weeks bonus',collT:'Relics found'},
tr:{sub:'Sahil şehrinde sonsuz koşu başlıyor!',play:'OYNA',shop:'🛒 MAĞAZA',total:'💰 Toplam altın:',help:'A / D veya ← / → : Şerit değiştir<br>W / ↑ / SPACE : Zıpla (havada tekrar: çift zıpla)<br>S / ↓ : Kay (havadayken hızlı iniş)<br>Mobilde ekranı kaydırarak oyna.',bestl:'En iyi skor:',hint:'← → Şerit · ↑ Zıpla (2x) · ↓ Kay',shopT:'MAĞAZA',gold:'altın',chars:'Karakterler',cities:'Şehirler',back:'GERİ',over:'KOŞU <span>BİTTİ</span>',sub2:'Güzel denemeydi! Bir tur daha koşalım.',score:'SKOR',goldU:'ALTIN',again:'TEKRAR OYNA',home:'ANA MENÜ',tip:'↑ zıpla · ↑↑ çift zıpla · ↓ kay',paused:'DURAKLATILDI',magnet:'🧲 MIKNATIS!',poor:'Yetersiz!',sel:'✔ SEÇİLİ',pick:'SEÇ',cop:'🚓 POLİS! Bir hata daha yaparsan yakalanırsın!',x2:'2× ALTIN!',evDone:'🎁 Haftalık hedef tamam!',evAll:'🏆 7 hafta tamam! +2000',relicNew:'Yeni eser:',collDone:'🏆 Koleksiyon tamam! +1500',events:'Etkinlik',coll:'Koleksiyon',evT:'Haftalık etkinlik: her hafta 5 hediye topla',week:'Hafta',evB:'7 hafta bonusu',collT:'Bulunan eserler'}};
const EN={'Uzaylı':'Alien','Zombi':'Zombie','Süper Kahraman':'Superhero','Vampir':'Vampire','Samuray':'Samurai','Şeker Diyarı':'Candy Realm','Lav Diyarı':'Lava Realm','Uzay Diyarı':'Space Realm','Orman Diyarı':'Jungle Realm','Şampiyon':'Champion','Sahil Şehri':'Coastal City','Kar Şehri':'Snow City','Çöl Şehri':'Desert City','Korsan':'Pirate','Astronot':'Astronaut','Büyücü':'Wizard','Şövalye':'Knight','Kovboy':'Cowboy'},I=k=>TX[lang][k],nm=o=>lang==='tr'?o.n:(EN[o.n]||o.n);
Object.assign(TX.en,{settings:'⚙ SETTINGS',setT:'SETTINGS',codeP:'Enter code',apply:'APPLY',hackOk:'✔ Code accepted! +10,000,000 🪙',hackBad:'✖ Invalid code',quests:'Quests',qDone:'Quest complete!',bdGet:'🛹 SKATEBOARD! Saves you from 1 crash',bdSave:'🛹 The skateboard saved you!',bdL:'SKATEBOARD',magL:'MAGNET',door:'🚪 A portal is coming! Run through it!'});
Object.assign(TX.tr,{settings:'⚙ AYARLAR',setT:'AYARLAR',codeP:'Kodu yaz',apply:'UYGULA',hackOk:'✔ Kod kabul edildi! +10.000.000 🪙',hackBad:'✖ Geçersiz kod',quests:'Görevler',qDone:'Görev tamam!',bdGet:'🛹 KAYKAY! 1 çarpmadan korur',bdSave:'🛹 Kaykay seni kurtardı!',bdL:'KAYKAY',magL:'MIKNATIS',door:'🚪 Bir kapı geliyor! İçinden geç!'});
Object.assign(EN,{'Klasik':'Classic','Ateş':'Fire','Altın':'Gold','Galaksi':'Galaxy','Kırmızı Bisiklet':'Red Bike','Mavi Bisiklet':'Blue Bike','Yeşil Bisiklet':'Green Bike','Sarı Bisiklet':'Yellow Bike','Mor Bisiklet':'Purple Bike','Pembe Bisiklet':'Pink Bike','Siyah Bisiklet':'Black Bike','Altın Bisiklet':'Gold Bike'});
Object.assign(TX.en,{account:'👤 ACCOUNT',login:'LOG IN',register:'REGISTER',logout:'LOG OUT',unP:'Username',pwP:'Password',accP:'Account code (paste here)',accExp:'Show my code',accImp:'Import code',accHelp:'Accounts are saved in this browser. Your current progress moves into a new account. To use an account on another device, copy its code and import it there.',aBad:'Enter a username and password (min 3 characters)',aExists:'This username already exists',aNo:'Wrong username or password',aOk:'✔ Logged in!',aReg:'✔ Account created, progress saved!',aOut:'Logged out (guest progress)',aImpOk:'✔ Code imported!',aImpBad:'✖ Invalid code',boards:'Skateboards',bikes:'Bikes',trickBtn:'TRICK',kick:'KICKFLIP',spin:'360 SPIN',bkGet:'🚲 BIKE! 15s, 1.5× score, saves you from 1 crash',bkL:'BIKE',endT:'THE <span>END</span>',endS:'You reached the end of RUNNER X2!',endC:'Thank you for playing<br><br>RUNNER X2<br><br>Developer: Abdulhakim Duman<br>Coded with Claude<br><br>Keep running! 🏃',cpT:'CONTROL PANEL',cpFreeze:'Stop auto-acceleration',cpSpeed:'Game speed',cpJump:'Jump power',cpGod:'God mode',cpMag:'Always magnet',cpX2:'Always 2× coins',cpTime:'Time of day',t0:'Auto',t1:'Day',t2:'Sunset',t3:'Night',cpPortal:'🚪 Portal now',cpBoard:'🛹 Skateboard',cpBike:'🚲 Bike',cpScore:'+1000 score'});
Object.assign(TX.tr,{account:'👤 HESAP',login:'GİRİŞ YAP',register:'KAYIT OL',logout:'ÇIKIŞ',unP:'Kullanıcı adı',pwP:'Şifre',accP:'Hesap kodu (buraya yapıştır)',accExp:'Kodumu göster',accImp:'Kodu içe aktar',accHelp:'Hesaplar bu tarayıcıda saklanır. Mevcut ilerlemen yeni hesaba taşınır. Hesabı başka cihazda kullanmak için kodunu kopyalayıp orada içe aktar.',aBad:'Kullanıcı adı ve şifre yaz (en az 3 karakter)',aExists:'Bu kullanıcı adı zaten var',aNo:'Kullanıcı adı veya şifre yanlış',aOk:'✔ Giriş yapıldı!',aReg:'✔ Hesap oluşturuldu, ilerleme kaydedildi!',aOut:'Çıkış yapıldı (misafir ilerlemesi)',aImpOk:'✔ Kod içe aktarıldı!',aImpBad:'✖ Geçersiz kod',boards:'Kaykaylar',bikes:'Bisikletler',trickBtn:'HİLE',kick:'KICKFLIP',spin:'360 DÖNÜŞ',bkGet:'🚲 BİSİKLET! 15sn, 1.5× skor, 1 çarpmadan korur',bkL:'BİSİKLET',endT:'<span>SON</span>',endS:'RUNNER X2 oyununun sonuna geldin!',endC:'Oynadığın için teşekkürler<br><br>RUNNER X2<br><br>Geliştirici: Abdulhakim Duman<br>Kod: Claude<br><br>Koşmaya devam! 🏃',cpT:'KONTROL PANELİ',cpFreeze:'Sürekli hızlanmayı durdur',cpSpeed:'Oyun hızı',cpJump:'Zıplama gücü',cpGod:'Ölümsüzlük',cpMag:'Hep mıknatıs',cpX2:'Hep 2× altın',cpTime:'Günün saati',t0:'Otomatik',t1:'Gündüz',t2:'Gün batımı',t3:'Gece',cpPortal:'🚪 Kapı çıkar',cpBoard:'🛹 Kaykay ver',cpBike:'🚲 Bisiklet ver',cpScore:'+1000 skor'});
Object.assign(TX.en,{resume:'RESUME',devBy:'Developed by',dev:'Developer: Abdulhakim Duman'});Object.assign(TX.tr,{resume:'DEVAM ET',devBy:'Geliştirici',dev:'Geliştirici: Abdulhakim Duman'});
function applyLang(){document.documentElement.lang=lang;document.querySelectorAll('[data-i]').forEach(e=>e.innerHTML=I(e.dataset.i));$('langBtn').textContent='🌐 '+(lang==='tr'?'Türkçe':'English');$('code').placeholder=I('codeP');$('un').placeholder=I('unP');$('pw1').placeholder=I('pwP');$('acode').placeholder=I('accP')}
let T=CT[ld.s.t];const facs={},winMats=[],pineM=mat(0x2f6b4a,.9),woodM=mat(0xb98a4e),bottleM=mat(0x3be07a,.2,{emissive:0x18a050,emissiveIntensity:.8}),giftM=mat(0xb04ad8,.4,{emissive:0x7020a0,emissiveIntensity:.5}),relicM=mat(0x2de2c0,.2,{emissive:0x10a090,emissiveIntensity:.9}),woodD=mat(0x7a5530),neonM=[0xff2d95,0x2de2ff,0xb36bff].map(c=>mat(c,.4,{emissive:c,emissiveIntensity:1.6}));
function fac(ci,fl){const k=T.n+ci*99+fl;if(facs[k])return facs[k];const H=fl*32,mk=()=>{const c=document.createElement('canvas');c.width=128;c.height=H;return c},c=mk(),e=mk(),a=c.getContext('2d'),b=e.getContext('2d');
a.fillStyle=T.W[ci];a.fillRect(0,0,128,H);b.fillStyle='#000';b.fillRect(0,0,128,H);
for(let f=0;f<fl;f++)for(let i=0;i<4;i++){const x=9+i*30,y=f*32+7;a.fillStyle='#35546a';a.fillRect(x,y,20,20);a.fillStyle='#ffffff35';a.fillRect(x,y,20,6);a.fillStyle='#00000025';a.fillRect(x-2,y+21,24,3);if(rnd()<.5){b.fillStyle='#ffd88a';b.fillRect(x,y,20,20)}}
const t=x=>{const q=new THREE.CanvasTexture(x);q.colorSpace=THREE.SRGBColorSpace;q.anisotropy=4;return q};
const m=new THREE.MeshStandardMaterial({map:t(c),roughness:.85,emissive:0xffffff,emissiveMap:t(e),emissiveIntensity:0});winMats.push(m);const pl=mat(T.W[ci],.85);return facs[k]=[m,pl,pl,pl,pl,pl]}
// ---- sonsuz şehir: parçalar (chunk) geride kalınca öne taşınıp yeniden üretilir
const L=40,chunks=[];
function lamp(g,x,z,d){bx(g,metal,x,3,z,.18,6,.18);bx(g,metal,x+d*.9,5.95,z,1.8,.1,.12);bx(g,lampG,x+d*1.7,5.85,z,.7,.1,.3)}
function palm(g,x,z){const t=M(g,UC,trunkM,x,1.6,z,.2,3.2,.2);t.rotation.z=.1;for(let i=0;i<6;i++){const p=new THREE.Group();p.position.set(x-.3,3.2,z);p.rotation.y=i*1.047;p.rotateZ(1.15);M(p,UK,palmM,0,1.3,0,.35,2.6,.09);g.add(p)}}
function tree(g,x,z,big){if(T.deco==='pine'){M(g,UC,trunkM,x,.7,z,.15,1.4,.15);M(g,UK,pineM,x,2,z,1.2,2.2,1.2);M(g,UK,pineM,x,3.2,z,.9,1.8,.9)}else if(T.deco==='palm'){if(big)palm(g,x,z);else{M(g,UC,trunkM,x,.8,z,.12,1.6,.12);M(g,US,R(leafM),x,2.6,z,1.1,1.2,1.1)}}}
function car(g,x,z){const m=R(carM);bx(g,m,x,.6,z,1.8,.7,4.1,1);bx(g,glass,x,1.2,z+.1,1.6,.5,2.2);for(const a of[-1,1])for(const b of[-1,1])bx(g,tire,x+a*.92,.32,z+b*1.35,.26,.64,.64)}
const PSm=[0xf0bd91,0xe0b58c,0xc68a5a,0x8a5a3a].map(c=>mat(c)),PCm=[0xd8392f,0x2c8fd0,0xf2a600,0x39a96b,0xe8e8e8,0x7a4acb,0xff7fa8].map(c=>mat(c)),PNm=[0x263f67,0x2b2b3a,0x6a5a4a,0x3a4a5a].map(c=>mat(c)),PHm=[0x111111,0x38251e,0x7a4a20,0xd9b45a].map(c=>mat(c));
function crowd(g){for(const z of[-14,-34])if(rnd()<.8){const x=8.9;bx(g,woodM,x,.5,z,.7,.1,1.8);bx(g,woodM,x-.35,.9,z,.08,.7,1.8);for(const q of[-.7,.7])bx(g,metal,x,.25,z+q,.5,.5,.08);
  for(let k=0;k<(rnd()<.5?2:1);k++){const zz=z+(k?.5:-.35),sh=R(PCm);bx(g,sh,x-.05,1.05,zz,.35,.6,.5);M(g,US,R(PSm),x-.05,1.55,zz,.2,.2,.2);bx(g,sh,x+.25,.68,zz,.6,.2,.4);bx(g,R(PNm),x+.55,.35,zz,.2,.55,.35)}}
 for(let i=0;i<2;i++)if(rnd()<.7){const x=12+rnd()*3.5,z=-4-rnd()*32;bx(g,R(PCm),x,.02,z,1.3,.03,2.5);bx(g,R(PCm),x,.14,z+.1,.5,.18,.8);M(g,US,R(PSm),x,.16,z-.62,.2,.17,.2);bx(g,R(PNm),x,.1,z+.85,.42,.14,.7)}
 for(let i=0;i<2;i++)if(rnd()<.7){const x=11.5+rnd()*6,z=-rnd()*38,h=3+rnd()*2.5;bx(g,white,x,h/2,z,.02,h,.02);M(g,US,R(PCm),x,h+.4,z,.5,.6,.5)}
}
const walkers=[];
function human(g,sc){const s=R(PSm),sh=R(PCm),pa=R(PNm),r=new THREE.Group();g.add(r);r.scale.setScalar(sc);M(r,UB,sh,0,1.4,0,.8,.85,.4,1);M(r,UB,pa,0,.95,0,.72,.3,.38,1);M(r,US,s,0,2.15,0,.34,.36,.34,1);M(r,US,R(PHm),0,2.25,.04,.36,.3,.36);
 return{r,l:[limb(r,-.2,.9,.45,.45,.2,pa,pa),limb(r,.2,.9,.45,.45,.2,pa,pa)],a:[limb(r,-.52,1.7,.4,.4,.16,sh,s),limb(r,.52,1.7,.4,.4,.16,sh,s)]}}
for(let i=0;i<9;i++){const g=new THREE.Group(),dir=i%2?1:-1;g.rotation.y=dir>0?Math.PI:0;scene.add(g);walkers.push({g,h:human(g,.82),dir,sp:2+rnd()*1.6,ph:rnd()*6});g.position.set(i<4?-7.9:5.9+rnd()*.6,0,-20-i*18-rnd()*10)}
function bikeMesh(col){const g=new THREE.Group(),cm=mat(col,.35);for(const z of[-.7,.7]){const w=new THREE.Mesh(new THREE.TorusGeometry(.4,.06,6,18),tire);w.rotation.y=Math.PI/2;w.position.set(0,.45,z);g.add(w);M(g,UC,metal,0,.45,z,.04,.04,.04)}
 bx(g,cm,0,1.02,-.12,.07,.07,.85);bx(g,cm,0,.72,-.27,.07,.07,.78).rotation.x=.785;bx(g,cm,0,.72,.15,.07,.07,.6).rotation.x=-1.07;bx(g,cm,0,.45,.35,.05,.05,.7);bx(g,metal,0,.72,-.62,.05,.6,.05);bx(g,metal,0,1.12,-.55,.6,.05,.05);bx(g,tire,0,1.0,.28,.2,.07,.35);for(const x of[-.2,.2])bx(g,metal,x,.45,0,.1,.04,.18);return g}
const cyc=[];for(let i=0;i<4;i++){const g=new THREE.Group(),dir=i%2?1:-1;g.rotation.y=dir>0?Math.PI:0;scene.add(g);const h=human(g,.82);h.r.position.y=.08;const b=bikeMesh(R([0xd8392f,0x2c8fd0,0x39a96b,0xf2c400,0x7a4acb,0xff7fa8,0xff8c39,0x222222]));b.scale.setScalar(.85);g.add(b);cyc.push({g,h,dir,sp:5+rnd()*2,ph:rnd()*6});g.position.set(i<2?-8.2:6.2+rnd()*.4,0,-40-i*35)}
function build(g){while(g.children.length)g.remove(g.children[0]);
 bx(g,asph,-1.1,-.06,-20,11.8,.12,L);bx(g,gnd,-42,-.12,-20,66,.1,L);
 for(const x of[-4.5,4.5])bx(g,white,x,.01,-20,.14,.02,L);
 for(let k=0;k<5;k++)for(const x of[-1.5,1.5])bx(g,white,x,.012,-4-k*8,.12,.02,3);
 bx(g,walk,-8,.08,-20,2,.2,L);bx(g,curb,-7.05,.1,-20,.14,.22,L);bx(g,walk,7.6,.08,-20,5.6,.2,L);bx(g,curb,4.9,.1,-20,.14,.22,L);
 bx(g,sand,15,-.1,-20,9.2,.1,L);bx(g,sea,60,-.3,-20,80,.1,L);
 for(let i=0;i<4;i++)bx(g,foam,21+rnd()*8,-.24,-rnd()*L,.5+rnd(),.02,2+rnd()*5);
 bx(g,metal,10.3,.95,-20,.08,.08,L);for(let k=0;k<10;k++)bx(g,metal,10.3,.5,-2-k*4,.08,1,.08);
 if(rnd()<.3)for(let i=0;i<9;i++)bx(g,white,-4+i,.016,-38,.55,.02,3);
 for(let i=0;i<3;i++){const fl=R([5,8,12,16]),h=fl*3.2,w=9+rnd()*3,zc=-6.7-i*13.3;
  bx(g,fac(rnd()*5|0,fl),-9-w/2,h/2,zc,w,h,12.6);bx(g,roofM,-9-w/2,h+.15,zc,w+.4,.3,13);
  bx(g,shopM,-9.04,1.5,zc,.1,2.4,10.4);bx(g,R(awn),-9.55,3.05,zc,1.1,.16,10.4)}
 for(let i=0;i<2;i++){const fl=R([12,16,16]),h=fl*3.2;bx(g,fac(rnd()*5|0,fl),-30,h/2,-10-i*20,14,h,16)}
 lamp(g,-7.3,-12,1);lamp(g,5.4,-30,-1);tree(g,7.2,-8,1);tree(g,7.2,-26,1);tree(g,-7.7,-3);tree(g,-7.7,-23);if(T.neon)for(let i=0;i<3;i++)bx(g,R(neonM),-9.1,5+rnd()*9,-6.7-i*13.3,.12,.5,8);
 for(const z of[-9,-27])if(rnd()<.7)car(g,-5.8,z+rnd()*3-1.5);
 for(let i=0;i<2;i++){const x=12+rnd()*5,z=-rnd()*L;M(g,UC,white,x,1.1,z,.04,2.2,.04);M(g,UK,R(awn),x,2.3,z,1.2,.5,1.2)}crowd(g)}
for(let i=0;i<6;i++){const g=new THREE.Group();g.position.z=30-i*L;scene.add(g);chunks.push(g);build(g)}
// ---- gün batımı / gece döngüsü
const K=[[0,'D',2,2.2,0xfff2cf],[.3,'D',2,2.2,0xfff2cf],[.45,0xf08a5d,1.2,1.5,0xffb27a],[.6,0x0b1630,.7,.4,0x8fa8ff],[.8,0x0b1630,.7,.4,0x8fa8ff],[.92,0xf08a5d,1.2,1.5,0xffb27a],[1,'D',2,2.2,0xfff2cf]],cA=new THREE.Color(),cB=new THREE.Color();
const sk=v=>v==='D'?T.sky:v;
function dayNight(t){let i=0;while(K[i+1][0]<t)i++;const a=K[i],b=K[i+1],u=(t-a[0])/(b[0]-a[0]);
 scene.background.copy(cA.set(sk(a[1])).lerp(cB.set(sk(b[1])),u));scene.fog.color.copy(scene.background);hemi.intensity=a[2]+(b[2]-a[2])*u;sun.intensity=a[3]+(b[3]-a[3])*u;sun.color.copy(cA.set(a[4]).lerp(cB.set(b[4]),u));
 const n=Math.max(0,Math.min(1,(2-hemi.intensity)/1.3));for(const m of winMats)m.emissiveIntensity=n*1.1;lampG.emissiveIntensity=shopM.emissiveIntensity=n*2}
// ---- oyuncu (eklemli uzuvlar: diz + dirsek)
const player=new THREE.Group();scene.add(player);player.position.z=3;
const pv=new THREE.Group();pv.position.y=1.2;player.add(pv);let rig,Q={};
function limb(g,x,y,l1,l2,w,m1,m2){const a=new THREE.Group();a.position.set(x,y,0);g.add(a);M(a,UC,m1,0,-l1/2,0,w*.55,l1,w*.55,1);const b=new THREE.Group();b.position.y=-l1;a.add(b);M(b,US,m1,0,0,0,w*.56,w*.56,w*.56,1);M(b,UC,m2,0,-l2/2,0,w*.48,l2,w*.48,1);return[a,b]}
function mkChar(ci,Q){const c=CH[ci],sk=mat(c.sk),sh=mat(c.sh),pa=mat(c.pa),sz=mat(c.s);const rig=new THREE.Group();rig.position.y=-1.2;
 M(rig,UC,sh,0,1.4,0,.42,.85,.2,1);M(rig,UC,pa,0,.95,0,.38,.3,.2,1);M(rig,UC,tire,0,1.1,0,.39,.05,.205);M(rig,UC,sk,0,1.86,0,.11,.12,.11,1);for(const x of[-.46,.46])M(rig,US,sh,x,1.76,0,.13,.13,.13,1);
 const h=new THREE.Group();h.position.y=2.15;rig.add(h);M(h,US,sk,0,0,0,.34,.36,.34,1);{const hm=mat(c.ha);M(h,US,hm,0,.1,.05,.37,.31,.37);M(h,US,hm,0,.03,.16,.36,.34,.28);bx(h,hm,0,.21,-.2,.4,.09,.14)}
 const A=c.acc,mk=(col,e)=>mat(col,.5,e?{emissive:col,emissiveIntensity:1.2}:{});Q.cape=null;
 if(A!=='robot'&&A!=='alien'){for(const x of[-.12,.12]){M(h,US,white,x,.04,-.3,.075,.08,.04);M(h,US,tire,x,.04,-.33,.04,.045,.03);bx(h,mat(c.ha),x,.15,-.3,.12,.025,.03)}M(h,US,sk,0,-.04,-.34,.05,.06,.05);bx(h,mat(0x8a3a3a),0,-.15,-.31,.12,.025,.02);for(const x of[-.34,.34])M(h,US,sk,x,0,0,.06,.09,.06)}
 if(A==='ninja'){bx(h,tire,0,-.12,-.3,.6,.2,.12);M(h,UC,red,0,.12,0,.37,.07,.37);bx(rig,red,.1,2.05,.4,.1,.1,.5)}
 else if(A==='robot'){bx(h,mk(0x9aa7b3),0,0,0,.72,.62,.62,1);bx(h,mk(0x66e0ff,1),0,.03,-.32,.5,.14,.05);bx(h,metal,0,.45,0,.04,.3,.04);M(h,US,mk(0xff3b3b,1),0,.62,0,.07,.07,.07);bx(rig,mk(0x66e0ff,1),0,1.45,-.21,.25,.25,.03)}
 else if(A==='king'){M(h,UC,gold,0,.42,0,.3,.14,.3);for(let i=0;i<4;i++)M(h,UK,gold,Math.cos(i*1.57)*.25,.58,Math.sin(i*1.57)*.25,.08,.18,.08);Q.cape=bx(rig,mat(0xb02a2a),0,1.3,.24,.7,1.1,.05,1)}
 else if(A==='pirate'){bx(h,tire,0,.42,0,.8,.12,.5);M(h,UK,tire,0,.6,0,.38,.3,.38);bx(h,tire,.12,.05,-.32,.12,.12,.03);bx(h,white,0,.45,-.26,.14,.1,.02);bx(h,tire,0,-.28,-.2,.3,.2,.12)}
 else if(A==='astro'){M(h,US,mat(0x9fd8ff,.1,{transparent:true,opacity:.35}),0,0,0,.52,.54,.52);bx(rig,mat(0xdddddd),0,1.45,.35,.6,.8,.3,1);bx(rig,red,0,1.45,-.21,.2,.2,.03)}
 else if(A==='wizard'){const pm=mk(0x5b2d9e);M(h,UK,pm,0,.7,0,.42,.9,.42);M(h,UC,pm,0,.38,0,.6,.06,.6);M(h,UK,white,0,-.45,-.22,.2,.6,.1).rotation.z=Math.PI;M(rig,UK,mk(0x3d1f6e),0,.55,0,.5,1.1,.5)}
 else if(A==='knight'){const km=mk(0x9aa4ad);M(h,UC,km,0,.05,0,.38,.5,.38);bx(h,tire,0,.02,-.38,.3,.07,.03);bx(h,red,0,.38,0,.08,.25,.4);for(const x of[-1,1])M(rig,US,km,x*.5,1.8,0,.2,.15,.2)}
 else if(A==='alien'){h.scale.set(1.3,1.2,1.3);for(const x of[-.14,.14])M(h,US,tire,x,0,-.28,.12,.16,.06);for(const x of[-.15,.15]){bx(h,mk(0x6be26b),x,.55,0,.04,.35,.04);M(h,US,mk(0xff4aff,1),x,.75,0,.07,.07,.07)}bx(rig,mk(0x66e0ff,1),0,1.45,-.21,.2,.2,.03)}
 else if(A==='zombie'){bx(h,white,0,.18,0,.4,.07,.4);bx(h,red,.14,.12,-.29,.1,.1,.04);bx(rig,mat(0x4a5a3a),0,1.55,-.2,.3,.2,.03);bx(rig,red,-.12,1.2,-.2,.18,.14,.03)}
 else if(A==='hero'){bx(h,red,0,.02,-.3,.4,.12,.06);bx(rig,yel,0,1.45,-.21,.28,.28,.03);bx(rig,yel,0,1.1,0,.74,.08,.4);Q.cape=bx(rig,red,0,1.3,.24,.7,1.1,.05,1)}
 else if(A==='vampire'){Q.cape=bx(rig,mk(0x151515),0,1.3,.24,.8,1.15,.05,1);M(rig,UC,mk(0x7a0a1a),0,1.8,0,.5,.1,.26);for(const x of[-.06,.06])bx(h,white,x,-.14,-.3,.04,.08,.03)}
 else if(A==='samurai'){M(h,UC,mk(0x8a1a1a),0,.22,0,.4,.2,.4);bx(h,gold,0,.45,-.3,.6,.06,.04);bx(rig,gold,0,1.1,0,.74,.08,.4);for(const x of[-1,1])bx(rig,mk(0x2a2a3a),x*.5,1.85,0,.35,.12,.5);{const sw=new THREE.Group();sw.position.set(0,1.45,.23);sw.rotation.z=.35;bx(sw,mk(0xcccccc),0,0,0,.05,1.3,.05);bx(sw,gold,0,.64,0,.2,.04,.1);bx(sw,tire,0,.8,0,.08,.3,.08);rig.add(sw)}}
 else if(A==='cowboy'){const hm=mat(0x4a2f1a);M(h,UC,hm,0,.34,0,.58,.05,.58);M(h,UC,hm,0,.45,0,.3,.14,.3);bx(rig,red,0,1.65,-.2,.3,.12,.05);bx(rig,mat(0x5a3a1f),0,1.4,0,.84,.6,.44,1)}
 
 Q.lL=limb(rig,-.2,.9,.45,.45,.2,pa,pa);Q.lR=limb(rig,.2,.9,.45,.45,.2,pa,pa);for(const l of[Q.lL,Q.lR]){M(l[1],US,sz,0,-.45,-.08,.13,.1,.24,1);M(l[1],UB,white,0,-.52,-.08,.2,.03,.4)}
 Q.aL=limb(rig,-.52,1.7,.4,.4,.16,sh,sk);Q.aR=limb(rig,.52,1.7,.4,.4,.16,sh,sk);for(const l of[Q.aL,Q.aR])M(l[1],US,sk,0,-.42,0,.1,.1,.1,1);if(A==='knight')bx(Q.aL[1],mk(0x2c6fb0),-.1,-.2,-.05,.08,.5,.42);return rig}
function buildPlayer(){if(rig)pv.remove(rig);Q={};rig=mkChar(ld.s.c,Q);pv.add(rig)}
// ---- mağaza önizleme
const pr=new THREE.WebGLRenderer({canvas:$('prev'),antialias:true,alpha:true});pr.setPixelRatio(Math.min(devicePixelRatio,2));pr.setSize(220,250);pr.outputColorSpace=THREE.SRGBColorSpace;
const ps=new THREE.Scene(),pc=new THREE.PerspectiveCamera(35,220/250,.1,50);pc.position.set(0,2,8);pc.lookAt(0,1.3,0);ps.add(new THREE.HemisphereLight(0xffffff,0x888899,2.4));const pdl=new THREE.DirectionalLight(0xffffff,2);pdl.position.set(3,5,6);ps.add(pdl);
let pg=new THREE.Group();ps.add(pg);{const pl=new THREE.Mesh(new THREE.CylinderGeometry(1.8,1.9,.14,36),new THREE.MeshStandardMaterial({color:0x2a4a5a,roughness:.5}));pl.position.y=-.07;ps.add(pl)}
function preview(i){ps.remove(pg);pg=new THREE.Group();let o;if(tab==='c'){o=mkChar(i,{});o.position.y=0}else if(tab==='b'){o=boardMesh(i);o.scale.setScalar(1.7)}else if(tab==='v'){o=bikeMesh(BK[i].col);o.scale.setScalar(1.3)}if(o)pg.add(o);ps.add(pg)}
const blob=new THREE.Mesh(new THREE.CircleGeometry(.6,16),new THREE.MeshBasicMaterial({color:0,transparent:true,opacity:.3}));blob.rotation.x=-Math.PI/2;blob.position.set(0,.03,3);scene.add(blob);
const BD=[{n:'Klasik',p:0,deck:0x22c8e8,str:0xffffff,dur:12},{n:'Ateş',p:300,deck:0xe8541a,str:0xffd34a,dur:14},{n:'Neon',p:500,deck:0xff2d95,str:0x2de2ff,em:1,dur:16},{n:'Altın',p:900,deck:0xffc928,str:0xfff0a0,gl:1,dur:18},{n:'Galaksi',p:1200,deck:0x2a1a6a,str:0xb36bff,em:1,dur:20}];
const BK=[['Kırmızı',0xd8392f,0],['Mavi',0x2c8fd0,300],['Yeşil',0x39a96b,300],['Sarı',0xf2c400,400],['Mor',0x7a4acb,500],['Pembe',0xff7fa8,500],['Siyah',0x222222,700],['Altın',0xffc928,1500]].map(a=>({n:a[0]+' Bisiklet',p:a[2],col:a[1],dur:15}));
function boardMesh(i){const d=BD[i]||BD[0],g=new THREE.Group(),dm=d.gl?mat(d.deck,.25,{metalness:.5,emissive:0x8a5a00,emissiveIntensity:.5}):d.em?mat(d.deck,.4,{emissive:d.deck,emissiveIntensity:.9}):mat(d.deck,.45),sm=d.em?mat(d.str,.4,{emissive:d.str,emissiveIntensity:1}):mat(d.str,.5);
 bx(g,dm,0,.12,0,.55,.07,1.3);bx(g,sm,0,.165,0,.12,.02,1.1);bx(g,dm,0,.17,.66,.55,.07,.14).rotation.x=-.35;bx(g,dm,0,.17,-.66,.55,.07,.14).rotation.x=.35;
 for(const z of[-.45,.45]){bx(g,metal,0,.07,z,.4,.04,.06);for(const x of[-.22,.22])bx(g,sm,x,.05,z,.1,.1,.1)}return g}
const bd=new THREE.Group();bd.visible=false;player.add(bd);
function setRide(k){while(bd.children.length)bd.remove(bd.children[0]);bd.add(k==='b'?boardMesh(ld.s.b||0):bikeMesh(BK[ld.s.v||0].col))}
function giveRide(k){rideK=k;rideMax=k==='b'?BD[ld.s.b||0].dur:15;bdT=rideMax;trk=0;setRide(k);bd.visible=true;say(I(k==='b'?'bdGet':'bkGet'),1600);sfx(800,.2)}
function trick(ty){if(!active||paused||bdT<=0||rideK!=='b'||trk)return;const p=player.position;if(p.y<=gAt(p.x,p.y)+.15)return;trk=1;tkT=.6;tkTy=ty||R([1,2]);score+=150;coins+=2;qa('trick');sfx(1000,.15)}
const cop_=new THREE.Group(),CQ={};scene.add(cop_);cop_.visible=false;
{const g=new THREE.Group(),sk=mat(0xe8b48a),un=mat(0x1f3a7a),pn=mat(0x15243f);cop_.add(g);
 M(g,UB,un,0,1.4,0,.8,.85,.4,1);M(g,UB,pn,0,.95,0,.72,.3,.38,1);M(g,US,sk,0,2.15,0,.34,.36,.34,1);M(g,UC,un,0,2.45,0,.38,.16,.38,1);bx(g,un,0,2.4,-.3,.4,.05,.25);bx(g,yel,0,1.55,-.21,.14,.14,.03);
 CQ.l=[limb(g,-.2,.9,.45,.45,.2,pn,pn),limb(g,.2,.9,.45,.45,.2,pn,pn)];CQ.a=[limb(g,-.52,1.7,.4,.4,.16,un,sk),limb(g,.52,1.7,.4,.4,.16,un,sk)];CQ.g=g}
// ---- engeller (parkur)
const obs=[],picks=[];
const gAt=(x,py)=>{let h=0;for(const o of obs)if(o.t==='trn'&&Math.abs(o.g.position.x-x)<1.2){const zz=3-o.g.position.z;if(Math.abs(zz)<o.d/2){if(py>=2.7)h=3.2}else if(o.ramp&&zz>=o.d/2&&zz<o.d/2+6)h=Math.max(h,3.2*(1-(zz-o.d/2)/6))}return h};
function ob(l,z,t,n,ramp){const g=new THREE.Group();let d;
 if(t==='low'){bx(g,concrete,0,.42,0,1.9,.84,.7,1);bx(g,yel,0,.7,.36,1.9,.16,.02);bx(g,red,0,.3,.36,1.9,.16,.02);for(const x of[-1.15,1.15])M(g,UK,orange,x,.35,0,.35,.7,.35,1);d=.8}
 else if(t==='over'){for(const x of[-1.1,1.1])bx(g,metal,x,1.2,0,.22,2.4,.4,1);bx(g,yel,0,2.1,0,2.5,.5,.5,1);for(let i=-2;i<=2;i+=2)bx(g,red,i*.5,2.1,.26,.45,.5,.02);d=1.2}
 else if(t==='crate'){bx(g,woodM,0,.7,0,1.6,1.4,1.2,1);for(const y of[.25,.95])bx(g,woodD,0,y,.61,1.65,.1,.02);bx(g,woodD,0,.7,.61,.1,1.4,.02);d=1.2}
 else if(t==='trn'){d=n;bx(g,mat(R([0x1e90ff,0xff3b3b,0x22c55e,0xffb800,0x9b5cff,0xff3d9a]),.5),0,1.6,0,2.2,3.2,n,1);bx(g,white,0,1.2,0,2.24,.3,n);for(const x of[-1.11,1.11])bx(g,glass,x,2.4,0,.04,.8,n-1.5);bx(g,roofM,0,3.25,0,2,.1,n);
  if(ramp){M(g,UB,metal,0,1.6,n/2+3,2,.15,6.8,1).rotation.x=.49;for(const x of[-1,1])bx(g,yel,x,.1,n/2+5.8,.12,.1,.4)}}
 else{bx(g,R(carM),0,1.7,.6,2.1,2.5,4.2,1);bx(g,R(carM),0,1.1,-2.1,2,1.8,1.5,1);bx(g,glass,0,1.5,-2.86,1.7,.7,.05);for(const x of[-.7,.7])bx(g,red,x,.7,2.72,.3,.2,.04);for(const a of[-1,1])for(const b of[-1.9,1.6])bx(g,tire,a*1.05,.45,b,.25,.9,.9,1);d=5.6}
 g.position.set(l*3,0,z);scene.add(g);obs.push({g,t,d,ramp:!!ramp})}
// ---- paralar: altın, mavi elmas, mıknatıs
function pk(l,z,y=1.25,k='c'){const m=new THREE.Group();
 if(k==='c'){const f=new THREE.Group();f.rotation.x=Math.PI/2;M(f,UC,gold,0,0,0,.36,.09,.36);M(f,UC,goldL,0,0,0,.26,.11,.26);m.add(f)}
 else if(k==='g')M(m,UO,gem,0,0,0,1,1.3,1);
 else if(k==='m'){const u=new THREE.Mesh(new THREE.TorusGeometry(.3,.1,8,14,Math.PI),red);u.rotation.z=Math.PI;m.add(u);for(const x of[-.3,.3])bx(m,white,x,.0,0,.2,.16,.2)}
 else if(k==='x'){M(m,UC,bottleM,0,-.05,0,.2,.4,.2);M(m,UC,bottleM,0,.28,0,.09,.2,.09);M(m,UC,woodD,0,.42,0,.1,.08,.1);bx(m,yel,0,-.05,.21,.2,.18,.02)}
 else if(k==='e'){bx(m,giftM,0,0,0,.5,.5,.5);bx(m,yel,0,0,0,.52,.1,.52);bx(m,yel,0,0,0,.1,.52,.52)}
 else if(k==='b'){const b=boardMesh(ld.s.b||0);b.scale.setScalar(.6);b.position.y=-.1;m.add(b)}
 else if(k==='j'){M(m,UC,mat(0xff3d9a),0,-.1,0,.55,.12,.55);for(let i=0;i<3;i++)M(m,UC,mat(i%2?0x22e0ff:0xffe14a),0,.05+i*.1,0,.42,.07,.42);M(m,UC,mat(0xff3d9a),0,.38,0,.5,.1,.5)}
 else if(k==='v'){const b=bikeMesh(BK[ld.s.v||0].col);b.scale.setScalar(.5);b.position.y=-.3;m.add(b)}
 else M(m,UO,relicM,0,0,0,1.2,1.5,1.2)
 m.position.set(l*3,y,z);scene.add(m);picks.push({m,k})}
const line=(l,z,n,y=1.25,g=2.4)=>{for(let i=0;i<n;i++)pk(l,z-i*g,y)};
const arc=(l,z)=>{const s=speed*.7;for(let k=0;k<7;k++)pk(l,z+s/2-s*k/6,1.2+1.55*Math.sin(Math.PI*k/6))};
const PAT=[
 z=>{const l=rl();ob(l,z,'low');arc(l,z);return speed*.4+4},
 z=>{const l=rl();ob(l,z,'over');line(l,z+3,5,1,2.2);return 8},
 z=>{const l=rl();ob(l,z,'blk');for(let o=-1;o<=1;o++)if(o!==l)line(o,z+2,5);return 8},
 z=>{let l=rl();for(let i=0;i<3;i++){ob(l,z-i*11,'low');line(l===0?(i%2?1:-1):0,z-i*11+2,3,1.25,2);l=cl(l+R([-1,1]))}return 33},
 z=>{const g=rl();for(let o=-1;o<=1;o++)if(o!==g)ob(o,z,rnd()<.5?'blk':'low');line(g,z+3,6,1.25,2.2);return 9},
 z=>{const l=rl(),s=speed*.85+4;ob(l,z,'low');arc(l,z);ob(l,z-s,'over');line(l,z-s+2,4,1,2);return s+7},
 z=>{for(let k=0;k<12;k++)pk(cl(Math.round(Math.sin(k*.55)*1.3)),z-k*2.6);return 32},
 z=>{const l=rl(),o=cl(l+R([-1,1]));ob(o,z,'blk');line(l,z+3,5);pk(l,z-9.4,1.25,'g');return 12},
 z=>{for(let i=0;i<3;i++)for(let o=-1;o<=1;o++)pk(o,z-i*2.4);return 8}];
PAT.push(
 z=>{const l=rl();ob(l,z,'crate');arc(l,z);return speed*.35+4},
 z=>{const l=rl();ob(l,z,'over');ob(l,z-12,'low');ob(l,z-24,'over');line(l,z+1.5,3,1,1.5);line(l,z-22.5,3,1,1.5);return 30},
 z=>{for(let o=-1;o<=1;o++){ob(o,z,'over');line(o,z+3,3,1,2)}return 8},
 z=>{const l=rl(),n=R([14,20]),zc=z-n/2-6;ob(l,zc,'trn',n,1);line(l,zc+n/2-2,Math.floor(n/2.4)-1,4.45,2.4);return n+8},
 z=>{const l=rl(),a=l===0?R([-1,1]):0,f=[-1,0,1].find(o=>o!==l&&o!==a),n=R([16,22]),zc=z-n/2-6;ob(l,zc,'trn',n,1);ob(a,zc,'trn',n);line(f,z+2,Math.floor((n+8)/2.4),1.25,2.4);line(l,zc+n/2-2,Math.floor(n/2.4)-2,4.45,2.4);return n+8});
const RLM=[{n:'Şeker Diyarı',sky:0xffc2e6,fix:0,W:['#ff9ecb','#ffd1e8','#b8f0ff','#fff0a8','#c7a8ff'],g:0xf7a8d0,side:0xffe0f0,sea:0xff7fbf,deco:'none'},
{n:'Lav Diyarı',sky:0x4a1208,fix:0,W:['#3a2a2a','#5a2a1a','#2a2022','#4a3028','#602a1a'],g:0x1c0f0c,side:0x3a1a10,sea:0xff4a10,deco:'none'},
{n:'Uzay Diyarı',sky:0x05030f,fix:.7,W:['#2c2a5a','#3a2f7a','#22406a','#5a2f7a','#2a2a4a'],g:0x120a22,side:0x2a1f4a,sea:0x6a2fff,deco:'none',neon:1},
{n:'Orman Diyarı',sky:0xa6e8a0,fix:0,W:['#7aa86a','#8fbf7a','#6a9a5a','#a0c880','#5f8f55'],g:0x2a5a30,side:0x7a5a30,sea:0x2fbf7a,deco:'palm'}];
let door=null,portN=0,portT=0,realmOn=0,bdT=0,rideK='b',rideMax=12,trk=0,tkT=0,tkTy=1,bf=62,ms=500;const cp={on:0,ps:0,fr:0,sp:17,jump:1,god:0,mag:0,x2:0,t:-1};
function mkDoor(z){const g=new THREE.Group(),dm=mat(0xffffff,.3,{emissive:0x7a4aff,emissiveIntensity:.9}),pm=new THREE.MeshBasicMaterial({color:0xb48aff,transparent:true,opacity:.6,side:THREE.DoubleSide});
 for(const x of[-5.2,5.2])bx(g,dm,x,3.5,0,.9,7,.9,1);bx(g,dm,0,7.2,0,11.3,.9,.9,1);M(g,UB,pm,0,3.4,0,9.6,6.7,.12);g.position.set(0,0,z);scene.add(g);return g}
function flash(){const f=$('flash');f.style.transition='none';f.style.opacity=1;setTimeout(()=>{f.style.transition='opacity .7s';f.style.opacity=0},60)}
function enterDoor(){scene.remove(door);door=null;portN++;qa('portal');const r=RLM[(portN-1)%(RLM.length+1)];flash();sfx(300,.4,'sine');sfx(900,.5,'sine');score+=100;portT=0;
 if(r){realmOn=1;setT(r);say('🌀 '+nm(r)+'!',2500)}else{realmOn=0;setT(CT[ld.s.t]);say('🏠 '+nm(CT[ld.s.t]),2000)}}
let lane=0,score=0,coins=0,best=cur.n&&AC[cur.n]?+(AC[cur.n].d.b||0):+(localStorage.runnerXBest||0),speed=17,active=false,paused=false,dead=false,front=-35,elapsed=0,vy=0,dbl=false,fl=0,land=0,slide=0,slideQ=false,magT=0,combo=0,lastPick=0,ph=0,cop=0,copZ=18,x2T=0,stun=0;
$('best').textContent=best;$('menuBest').textContent=best;
const hud=$('hud'),menu=$('menu'),over=$('over');
let ac;function sfx(f,d=.08,ty='triangle'){try{ac=ac||new AudioContext();const o=ac.createOscillator(),g=ac.createGain();o.type=ty;o.frequency.value=f;g.gain.setValueAtTime(.07,ac.currentTime);g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(g);g.connect(ac.destination);o.start();o.stop(ac.currentTime+d)}catch(e){}}
let tt;const say=(t,ms)=>{const e=$('toast');e.textContent=t;e.style.display='block';clearTimeout(tt);if(ms)tt=setTimeout(()=>e.style.display='none',ms)};
const parts=[];for(let i=0;i<70;i++){const m=new THREE.Mesh(UB,new THREE.MeshBasicMaterial({color:0xffd34a}));m.scale.setScalar(.12);m.visible=false;scene.add(m);parts.push({m,v:new THREE.Vector3(),l:0})}
const tr=[];for(let i=0;i<90;i++){const m=new THREE.Mesh(UB,new THREE.MeshBasicMaterial({color:0xffffff,transparent:true,depthWrite:false}));m.visible=false;scene.add(m);tr.push({m,l:0,d:1,s:.2,vy:0})}let trI=0;
function trail(c,p){for(let k=0;k<2;k++){const q=tr[trI++%tr.length];q.l=q.d=.45;q.m.visible=true;q.m.material.color.set(k?c[0]:c[1]);q.m.position.set(p.x+(rnd()-.5)*.5,p.y+.1+rnd()*.15,3.7+rnd()*.3);q.s=.14+rnd()*.14;q.vy=(rnd()-.3)*1.2}}
function burst(p,n=7,f=1){let c=0;for(const q of parts)if(q.l<=0){q.l=.5*f;q.m.visible=true;q.m.material.color.setHSL(rnd(),1,.6);q.m.position.copy(p);q.v.set((rnd()-.5)*5*f,rnd()*4*f+1,(rnd()-.5)*5*f);if(++c>=n)break}}
function updateHud(){$('spd').textContent=Math.round(speed*3.6);$('score').textContent=Math.floor(score);$('coins').textContent=coins;$('best').textContent=best}
function clearObjects(){if(door){scene.remove(door);door=null}for(const a of obs)scene.remove(a.g);for(const c of picks)scene.remove(c.m);obs.length=0;picks.length=0}
function start(){clearObjects();lane=0;score=0;coins=0;speed=17;front=-35;elapsed=0;vy=0;dbl=false;fl=0;slide=0;slideQ=false;magT=0;combo=0;ms=500;dead=false;cop=0;copZ=18;x2T=0;stun=0;portN=0;portT=0;bdT=0;trk=0;tkT=0;bd.visible=false;if(realmOn){realmOn=0;applyTheme()}player.position.set(0,0,3);pv.rotation.set(0,0,0);active=true;paused=false;dayNight(T.fix??0);sfx(600,.05);menu.style.display='none';over.style.display='none';hud.style.display='block';say(I('tip'),2500);updateHud()}
function end(){active=false;dead=true;slide=0;slideQ=false;vy=0;player.position.y=0;sfx(130,.5,'sawtooth');hud.style.display='none';ld.w+=coins;qa('score',Math.floor(score),1);save();$('finalScore').textContent=Math.floor(score);$('finalCoins').textContent=coins;if(score>best){best=Math.floor(score);if(!cur.n)localStorage.runnerXBest=best;save()}$('menuBest').textContent=best;$('menuW').textContent=ld.w;setTimeout(()=>{dead=false;over.style.display='flex'},750)}
function pause(){if(!active||dead)return;if(paused){if($('cp').style.display==='flex')return;paused=false;$('pz').style.display='none'}else{paused=true;$('pz').style.display='flex'}}
function toMenu(){if(!active)return;$('pz').style.display='none';paused=false;cp.ps=0;active=false;ld.w+=coins;qa('score',Math.floor(score),1);if(score>best){best=Math.floor(score);if(!cur.n)localStorage.runnerXBest=best}save();hud.style.display='none';clearObjects();bdT=0;bd.visible=false;if(realmOn){realmOn=0;applyTheme()}$('toast').style.display='none';$('menuBest').textContent=best;$('menuW').textContent=ld.w;menu.style.display='flex'}
$('pzGo').onclick=pause;$('pzHome').onclick=toMenu;
function move(d){if(!active||paused)return;lane=cl(lane+d)}
function jumpUp(){if(!active||paused)return;const p=player.position;if(p.y<=gAt(p.x,p.y)+.05){vy=10*cp.jump;sfx(400,.08);qa('jump')}else if(!dbl){vy=8.5*cp.jump;dbl=true;fl=.01;sfx(560,.1)}}
function slideDown(){if(!active||paused)return;const p=player.position;if(p.y>gAt(p.x,p.y)+.05){vy=-18;slideQ=true}else{slide=.8;qa('slide')}}
function action(k){if(k==='arrowleft'||k==='a')move(-1);if(k==='arrowright'||k==='d')move(1);if(k==='arrowup'||k==='w'||k===' ')jumpUp();if(k==='arrowdown'||k==='s')slideDown();if(k==='e'||k==='shift')trick(1);if(k==='q')trick(2)}
addEventListener('keydown',e=>{if(['ArrowLeft','ArrowRight','ArrowUp','ArrowDown',' '].includes(e.key))e.preventDefault();if(e.key==='Escape')pause();else action(e.key.toLowerCase())});
let tx=0,ty=0;renderer.domElement.addEventListener('touchstart',e=>{tx=e.changedTouches[0].clientX;ty=e.changedTouches[0].clientY},{passive:true});
renderer.domElement.addEventListener('touchend',e=>{let dx=e.changedTouches[0].clientX-tx,dy=e.changedTouches[0].clientY-ty;if(Math.max(Math.abs(dx),Math.abs(dy))>25){if(Math.abs(dx)>Math.abs(dy))move(dx>0?1:-1);else if(dy<0)jumpUp();else slideDown()}},{passive:true});
$('start').onclick=start;$('again').onclick=start;$('home').onclick=()=>{if(realmOn){realmOn=0;applyTheme()}over.style.display='none';menu.style.display='flex';$('menuBest').textContent=best};$('pause').onclick=pause;$('langBtn').onclick=()=>{lang=lang==='tr'?'en':'tr';try{localStorage.rxL=JSON.stringify(lang)}catch(e){}applyLang();if($('shop').style.display==='flex')shop()};
let tab='c';
$('setBtn').onclick=()=>{menu.style.display='none';$('set').style.display='flex';$('setMsg').textContent='';$('code').value=''};
$('setBack').onclick=()=>{$('set').style.display='none';menu.style.display='flex';$('menuW').textContent=ld.w};
$('setOk').onclick=()=>{const v=$('code').value.trim().toLowerCase(),m=$('setMsg');m.style.fontSize='';
 if(v==='hack1'){ld.w+=10000000;save();$('menuW').textContent=ld.w;m.textContent=I('hackOk')}
 else if(v==='hack2'){$('set').style.display='none';$('fin').style.display='flex'}
 else if(v==='hack3'){cp.on=1;$('cpBtn').style.display='block';$('set').style.display='none';openCp()}
 else if(v==='hack4'){m.textContent='Hello Mohamed 👋';m.style.fontSize='24px'}
 else m.textContent=I('hackBad');$('code').value=''};
$('finBack').onclick=()=>{$('fin').style.display='none';menu.style.display='flex'};
function openCp(){if(active&&!paused){paused=true;cp.ps=1}$('cp').style.display='flex'}
function closeCp(){$('cp').style.display='none';if(cp.ps){paused=false;cp.ps=0}if(!active)menu.style.display='flex'}
$('cpBtn').onclick=openCp;$('cpClose').onclick=closeCp;$('trickBtn').onclick=()=>trick();
$('cpF').onchange=e=>cp.fr=e.target.checked?1:0;$('cpG').onchange=e=>cp.god=e.target.checked?1:0;$('cpM').onchange=e=>cp.mag=e.target.checked?1:0;$('cpX').onchange=e=>cp.x2=e.target.checked?1:0;
$('cpS').oninput=e=>{cp.sp=+e.target.value;$('cpSv').textContent=cp.sp};$('cpJ').oninput=e=>{cp.jump=e.target.value/10;$('cpJv').textContent='x'+cp.jump.toFixed(1)};$('cpD').onchange=e=>cp.t=+e.target.value;
$('cpPortal').onclick=()=>{if(active&&!door){door=mkDoor(front-6);front-=22;portT=-99;say(I('door'),2000)}};$('cpBoard').onclick=()=>{if(active)giveRide('b')};$('cpBike').onclick=()=>{if(active)giveRide('v')};$('cpScore').onclick=()=>{if(active){score+=1000;updateHud()}};
const hs=t=>{let a=3735928559,b=1103547991;for(let i=0;i<t.length;i++){const c=t.charCodeAt(i);a=Math.imul(a^c,2654435761);b=Math.imul(b^c,1597334677)}a=Math.imul(a^a>>>16,2246822507)^Math.imul(b^b>>>13,3266489909);b=Math.imul(b^b>>>16,2246822507)^Math.imul(a^a>>>13,3266489909);return(4294967296*(2097151&b)+(a>>>0)).toString(36)};
function applyData(d){ld.w=d.w||0;ld.o=d.o||{c:[0],t:[0]};ld.s=d.s||{c:0,t:0};ld.e=d.e||ld.e;ld.k=d.k||{h:[],d:0};ld.q=d.q||{v:{},d:{}};ld.o.b=ld.o.b||[0];ld.s.b=ld.s.b||0;ld.o.v=ld.o.v||[0];ld.s.v=ld.s.v||0;best=+(d.b||0);$('best').textContent=best;$('menuBest').textContent=best;$('menuW').textContent=ld.w;applyTheme();buildPlayer()}
const accUI=()=>{const on=!!cur.n;$('accIn').style.display=on?'none':'block';$('accOut').style.display=on?'block':'none';$('accName').textContent=on?'👤 '+cur.n:''},accSet=n=>{cur.n=n;try{localStorage.rxCur=JSON.stringify(n)}catch(e){}},am=k=>$('accMsg').textContent=I(k);
const enc=o=>btoa(unescape(encodeURIComponent(JSON.stringify(o)))),dec=t=>JSON.parse(decodeURIComponent(escape(atob(t.trim()))));
$('accBtn').onclick=()=>{menu.style.display='none';$('acc').style.display='flex';$('accMsg').textContent='';$('acode').value='';accUI()};
$('accBack').onclick=()=>{$('acc').style.display='none';menu.style.display='flex'};
$('accReg').onclick=()=>{const n=$('un').value.trim().toLowerCase().slice(0,20),p=$('pw1').value;if(n.length<3||p.length<3)return am('aBad');if(AC[n])return am('aExists');AC[n]={h:hs(p),d:snap()};accSet(n);save();accUI();am('aReg')};
$('accLogin').onclick=()=>{const n=$('un').value.trim().toLowerCase(),p=$('pw1').value;if(!AC[n]||AC[n].h!==hs(p))return am('aNo');accSet(n);applyData(AC[n].d||{});accUI();am('aOk')};
$('accLogout').onclick=()=>{accSet('');applyData({w:sv('rxW',0),o:sv('rxO',{c:[0],t:[0]}),s:sv('rxS',{c:0,t:0}),e:sv('rxE',ld.e),k:sv('rxK',{h:[],d:0}),q:sv('rxQ',{v:{},d:{}}),b:+(localStorage.runnerXBest||0)});accUI();am('aOut')};
$('accExp').onclick=()=>{try{$('acode').value=enc(cur.n?{u:cur.n,h:AC[cur.n].h,d:snap()}:{u:'',d:snap()});$('acode').select()}catch(e){}};
$('accImp').onclick=()=>{try{const o=dec($('acode').value);if(!o.d)throw 0;if(o.u){AC[o.u]={h:o.h,d:o.d};accSet(o.u)}else accSet('');applyData(o.d);save();accUI();am('aImpOk')}catch(e){am('aImpBad')}};
const RL=['🏺','🗿','👑','🧭','🔮','📜','⚓','💎'],wk=()=>Math.floor((Date.now()-ld.e.st)/6048e5);
const QS=[{id:'coin',g:200,r:300,tr:'Toplam 200 altın topla',en:'Collect 200 coins in total'},{id:'jump',g:50,r:200,tr:'Toplam 50 kez zıpla',en:'Jump 50 times'},{id:'slide',g:30,r:200,tr:'Toplam 30 kez kay',en:'Slide 30 times'},{id:'mag',g:5,r:300,tr:'5 mıknatıs topla',en:'Pick up 5 magnets'},{id:'board',g:3,r:400,tr:'3 kaykay topla',en:'Pick up 3 skateboards'},{id:'portal',g:5,r:600,tr:'5 kapıdan geç',en:'Go through 5 portals'},{id:'close',g:20,r:400,tr:'Engelleri zıplayarak/kayarak 20 kez geç',en:'Clear 20 obstacles by jumping or sliding'},{id:'bike',g:3,r:400,tr:'3 bisiklet topla',en:'Pick up 3 bikes'},{id:'trick',g:10,r:500,tr:'Kaykayla 10 hile yap',en:'Do 10 skateboard tricks'},{id:'score',g:3000,r:800,tr:'Tek koşuda 3000 skora ulaş',en:'Reach 3000 score in one run'}];
function qa(id,n=1,mx){const q=QS.find(x=>x.id===id);if(!q||ld.q.d[id])return;ld.q.v[id]=mx?Math.max(ld.q.v[id]||0,n):(ld.q.v[id]||0)+n;if(ld.q.v[id]>=q.g){ld.q.d[id]=1;ld.w+=q.r;say('📋 '+I('qDone')+' +'+q.r+' 🪙',2500);sfx(900,.3);save()}}
function evGet(){const w=wk();sfx(900,.2);if(w>6||ld.e.d[w])return;ld.e.p[w]++;say('🎁 '+ld.e.p[w]+'/5',1200);if(ld.e.p[w]>=5){ld.e.d[w]=1;ld.w+=300+w*100;say(I('evDone')+' +'+(300+w*100)+' 🪙',2500);if(ld.e.d.every(x=>x)&&!ld.e.b){ld.e.b=1;ld.w+=2000;say(I('evAll'),3000)}}save()}
function relic(){const L2=RL.filter(r=>!ld.k.h.includes(r));sfx(1000,.3);if(L2.length){const r=R(L2);ld.k.h.push(r);say(I('relicNew')+' '+r+' ('+ld.k.h.length+'/8)',2200);if(ld.k.h.length===8&&!ld.k.d){ld.k.d=1;ld.w+=1500;say(I('collDone'),3000)}}else ld.w+=100;save()}
function info(Lst){const row=(a,b)=>{const r=document.createElement('div');r.className='row';r.innerHTML='<span>'+a+'</span><span>'+b+'</span>';Lst.appendChild(r)};
 if(tab==='e'){const w=wk();row('🎁 '+I('evT'),'');for(let i=0;i<7;i++)row((i===w?'▶ ':'')+I('week')+' '+(i+1)+' · 🪙 '+(300+i*100),ld.e.d[i]?'✔':i<w?'✖':i===w?ld.e.p[i]+'/5':'🔒');row(I('evB'),ld.e.b?'✔':'🪙 2000')}
 else if(tab==='q'){for(const q of QS){const v=ld.q.v[q.id]||0;row('📋 '+(lang==='tr'?q.tr:q.en)+' ('+Math.min(v,q.g)+'/'+q.g+')',ld.q.d[q.id]?'✔':'🪙 '+q.r)}}
 else{row(I('collT'),ld.k.h.length+'/8');row(RL.map(e=>ld.k.h.includes(e)?e:'❔').join(' '),ld.k.d?'✔':'🪙 1500')}}
function shop(){const Lst=$('shopList');$('wallet').textContent=ld.w;Lst.innerHTML='';$('prev').style.display=tab==='c'||tab==='b'||tab==='v'?'block':'none';if(tab==='e'||tab==='k'||tab==='q')return info(Lst);const A=tab==='c'?CH:tab==='t'?CT:tab==='b'?BD:BK;A.forEach((it,i)=>{const own=ld.o[tab].includes(i),sel=ld.s[tab]===i,r=document.createElement('div'),b=document.createElement('button');r.className='row';r.innerHTML='<span>'+nm(it)+(it.dur?' · '+it.dur+'s':'')+'</span>';if(tab==='c'||tab==='b'||tab==='v'){r.style.cursor='pointer';r.onclick=()=>preview(i)}b.className='secondary';b.style.margin=0;b.textContent=sel?I('sel'):own?I('pick'):'🪙 '+it.p;b.disabled=sel;b.onclick=()=>{if(!own){if(ld.w<it.p){b.textContent=I('poor');return}ld.w-=it.p;ld.o[tab].push(i)}ld.s[tab]=i;save();tab==='c'?buildPlayer():tab==='t'?applyTheme():0;shop()};r.appendChild(b);Lst.appendChild(r)})}
$('shopBtn').onclick=()=>{menu.style.display='none';$('shop').style.display='flex';shop();preview(ld.s[tab]||0)};$('shopBack').onclick=()=>{$('shop').style.display='none';menu.style.display='flex';$('menuW').textContent=ld.w};$('tabC').onclick=()=>{tab='c';shop();preview(ld.s.c)};$('tabB').onclick=()=>{tab='b';shop();preview(ld.s.b||0)};$('tabV').onclick=()=>{tab='v';shop();preview(ld.s.v||0)};$('tabT').onclick=()=>{tab='t';shop()};$('tabE').onclick=()=>{tab='e';shop()};$('tabK').onclick=()=>{tab='k';shop()};$('tabQ').onclick=()=>{tab='q';shop()};$('menuW').textContent=ld.w;
let last=performance.now();
const set=(l,a,b)=>{l[0].rotation.x=a;l[1].rotation.x=b};
function setT(t){T=t;gnd.color.set(T.g);sand.color.set(T.side);sea.color.set(T.sea);for(const c of chunks)build(c)}
function applyTheme(){setT(CT[ld.s.t]);dayNight(T.fix??(active?(elapsed/80)%1:0))}
function pw(id,t,max,ic){const e=$(id);if(t>0){const pc=t/max*100;e.style.display='block';e.textContent=ic+' '+t.toFixed(1)+'s';e.style.background='linear-gradient(90deg,#ffcf4a99 '+pc+'%,#071b2bcc '+pc+'%)'}else e.style.display='none'}
function loop(now){requestAnimationFrame(loop);const dt=Math.min((now-last)/1000,.04);last=now;
 const run=active&&!paused,vv=dead?0:run?speed*(stun>0?.55:1):(active?0:6),p=player.position,Lp=THREE.MathUtils.lerp;
 if(!paused)for(const c of chunks){c.position.z+=vv*dt;if(c.position.z>L+14){c.position.z=Math.min(...chunks.map(k=>k.position.z))-L;build(c)}}
 if(!paused)for(const w of walkers){const sp=dead?0:w.sp;w.g.position.z+=(vv+w.dir*sp)*dt;w.ph+=dt*sp*3.2;const q=Math.sin(w.ph);set(w.h.l[0],q*.8,0);set(w.h.l[1],-q*.8,0);set(w.h.a[0],-q*.7,.5);set(w.h.a[1],q*.7,.5);w.g.position.y=Math.abs(q)*.04;if(w.g.position.z>24||w.g.position.z<-210)w.g.position.z=-150-rnd()*50}
 if(!paused)for(const w of cyc){const sp=dead?0:w.sp;w.g.position.z+=(vv+w.dir*sp)*dt;w.ph+=dt*sp*2;const q=Math.sin(w.ph);set(w.h.l[0],.9+q*.5,-1.2+q*.4);set(w.h.l[1],.9-q*.5,-1.2-q*.4);set(w.h.a[0],1.1,.3);set(w.h.a[1],1.1,.3);if(w.g.position.z>24||w.g.position.z<-210)w.g.position.z=-150-rnd()*50}
 if($('shop').style.display==='flex'&&(tab==='c'||tab==='b'||tab==='v')){pg.rotation.y+=dt*.9;pr.render(ps,pc)}
 if(run){
  elapsed+=dt;speed=cp.fr?cp.sp:Math.min(Math.max(46,cp.sp),cp.sp+score/100);score+=dt*speed*.8*(bdT>0&&rideK==='v'?1.5:1);magT=Math.max(0,magT-dt);x2T=Math.max(0,x2T-dt);if(cp.mag)magT=8;if(cp.x2)x2T=10;cop=Math.max(0,cop-dt);stun=Math.max(0,stun-dt);
  p.x=Lp(p.x,lane*3,.22);const gy=gAt(p.x,p.y);
  if(p.y>gy+.001||vy>0){vy-=28*dt;p.y+=vy*dt;if(p.y<=gy&&vy<=0){p.y=gy;vy=0;dbl=false;fl=0;trk=0;land=.2;pv.rotation.x=0;burst(p,4);if(slideQ){slide=.8;slideQ=false}}}else p.y=gy;
  if(slide>0)slide=Math.max(0,slide-dt);
  blob.position.x=p.x;blob.position.y=gy+.03;blob.scale.setScalar(Math.max(.3,1-(p.y-gy)*.2));
  front+=vv*dt;portT+=dt;bdT=Math.max(0,bdT-dt);if(!door&&portT>=23-150/speed){door=mkDoor(front-6);front-=22;portT=-99;say(I('door'),2500)}if(door){door.position.z+=vv*dt;if(door.position.z>=3)enterDoor()}const pool=elapsed<12?[0,1,2,6,8]:PAT.map((_,i)=>i);
  while(front>-150){const z=front-R([14,18,22])-speed*.3,r=rnd();if(r<.05)pk(rl(),z+9.5,1.25,'m');else if(r<.09)pk(rl(),z+9.5,1.25,'x');else if(r<.14)pk(rl(),z+9.5,1.25,'e');else if(r<.165)pk(rl(),z+9.5,1.25,'r');else if(r<.2)pk(rl(),z+9.5,1.25,'b');else if(r<.225)pk(rl(),z+9.5,1.25,'v');else if(r<.27)pk(rl(),z+9.5,.3,'j');front=z-PAT[R(pool)](z)}
  for(let i=obs.length-1;i>=0;i--){const o=obs[i],g=o.g;g.position.z+=vv*dt;if(g.position.z>16+o.d/2+6){scene.remove(g);obs.splice(i,1);continue}
   if(Math.abs(g.position.x-p.x)<1.15&&Math.abs(g.position.z-3)<o.d/2+.35){const y=p.y,t=o.t,safe=t==='low'?y>.75:t==='crate'?y>1.35:t==='over'?slide>0:t==='trn'?y>=2.7:false;
    if(!safe){if(cp.god)continue;if(bdT>0){bdT=0;bd.visible=false;stun=.5;scene.remove(g);obs.splice(i,1);say(I('bdSave'),1500);sfx(250,.3,'square');burst(p,12);continue}if(t==='blk'||t==='trn'||cop>0){end();break}cop=12;stun=.6;say(I('cop'),1800);sfx(200,.3,'square');scene.remove(g);obs.splice(i,1)}else if(!o.cm){o.cm=1;score+=25;qa('close');burst(p,10);sfx(900,.1)}}}
  for(let i=picks.length-1;i>=0;i--){const c=picks[i],q=c.m.position;q.z+=vv*dt;c.m.rotation.y+=dt*4;
   if(c.k==='c'&&magT>0&&Math.abs(3-q.z)<9&&Math.abs(p.x-q.x)<6){q.x+=(p.x-q.x)*Math.min(1,dt*7);q.y+=(p.y+1.3-q.y)*Math.min(1,dt*5)}
   if(q.z>12){scene.remove(c.m);picks.splice(i,1);continue}
   if(Math.abs(q.z-3)<.9&&Math.abs(q.x-p.x)<1.1&&Math.abs(q.y-(p.y+(slide>0?.5:1.25)))<1.1){
    if(c.k==='c'){const n=x2T>0?2:1;coins+=n;qa('coin',n);score+=10*n;combo=now-lastPick<900?Math.min(combo+1,8):0;lastPick=now;sfx(660+combo*70);if(combo>=2)score+=combo*5}
    else if(c.k==='g'){coins+=x2T>0?10:5;score+=50;sfx(1200,.2)}
    else if(c.k==='m'){magT=8;qa('mag');say(I('magnet'),1500);sfx(500,.25)}
    else if(c.k==='x'){x2T=10;say(I('x2'),1500);sfx(700,.25)}
    else if(c.k==='j'){vy=19;dbl=false;fl=0;score+=30;sfx(500,.1);sfx(900,.25);for(let k=1;k<=8;k++){const t=k*1.36/9;pk(lane,3-speed*t-1,1.25+19*t-14*t*t)}}
    else if(c.k==='b'||c.k==='v'){giveRide(c.k);qa(c.k==='b'?'board':'bike')}else if(c.k==='e')evGet();else relic();
    burst(q,c.k==='c'?5:12);scene.remove(c.m);picks.splice(i,1)}}
  copZ=Lp(copZ,cop>0?6.3:18,.06);if(score>=ms){ms+=500;burst(p,45,1.7);coins+=5;sfx(1000,.3)}bd.visible=bdT>0;if(bdT>0&&rideK==='b'){const d=BD[ld.s.b||0];trail([d.deck,d.str],p)}else if(combo>=3&&now-lastPick<1100){const h=(now/4)%360;trail(['hsl('+h+',100%,60%)','hsl('+((h+120)%360)+',100%,60%)'],p)}pw('pwM',magT,8,'🧲 '+I('magL'));pw('pwB',bdT,rideMax,rideK==='b'?'🛹 '+I('bdL'):'🚲 '+I('bkL'));$('trickBtn').style.display=bdT>0&&rideK==='b'?'block':'none';pw('pwX',x2T,10,'2×🪙');
  dayNight(cp.t>=0&&T.fix===undefined?cp.t:T.fix??(elapsed/80)%1);camera.fov=bf+(speed-17)*.5;camera.updateProjectionMatrix();updateHud()}
 for(const q of parts)if(q.l>0){q.l-=dt;q.v.y-=12*dt;q.m.position.addScaledVector(q.v,dt);q.m.position.z+=vv*dt;if(q.l<=0)q.m.visible=false}
 if(!paused)for(const q of tr)if(q.l>0){q.l-=dt;q.m.position.z+=vv*dt;q.m.position.y+=q.vy*dt;const u=Math.max(0,q.l/q.d);q.m.scale.setScalar(q.s*(.4+u));q.m.material.opacity=u;q.m.rotation.y+=dt*4;if(q.l<=0)q.m.visible=false}
 // ---- animasyon
 if(!paused&&rig){ph+=dt*(run?speed:6)*.55;land=Math.max(0,land-dt);const s=Math.sin(ph),c=Math.cos(ph),gy=gAt(p.x,p.y);
  rig.rotation.y=0;pv.rotation.z=0;
  if(dead){pv.rotation.x=Math.min(1.4,pv.rotation.x+dt*6);pv.position.y=Lp(pv.position.y,.4,.2);set(Q.lL,.5,-.4);set(Q.lR,-.3,-.8);set(Q.aL,2.4,.2);set(Q.aR,-.6,.4)}
  else if(slide>0){pv.rotation.x=Lp(pv.rotation.x,1.25,.35);pv.position.y=Lp(pv.position.y,.45,.35);set(Q.lL,.15,0);set(Q.lR,.05,0);set(Q.aL,1.1,.3);set(Q.aR,1.3,.3)}
  else if(p.y>gy+.05){if(fl>0&&fl<6.28)fl+=dt*10;pv.rotation.x=fl>0?-fl:-.1;pv.position.y=1.2;set(Q.lL,.9,-1.2);set(Q.lR,-.3,-.6);set(Q.aL,2.3,.3);set(Q.aR,2.1,.3)}
  else if(bdT>0&&rideK==='v'){pv.rotation.x=Lp(pv.rotation.x,-.12,.3);pv.position.y=1.3;pv.rotation.z=-(lane*3-p.x)*.12;set(Q.lL,.9+s*.5,-1.3+s*.4);set(Q.lR,.9-s*.5,-1.3-s*.4);set(Q.aL,1.1,.3);set(Q.aR,1.1,.3)}
  else if(bdT>0){pv.rotation.x=Lp(pv.rotation.x,-.08,.3);pv.position.y=1.32;pv.rotation.z=-(lane*3-p.x)*.15;set(Q.lL,.25,-.2);set(Q.lR,-.25,-.2);set(Q.aL,.5,.6);set(Q.aR,-.5,.6)}
  else{pv.rotation.x=Lp(pv.rotation.x,stun>0?-.5:-.14,.3);pv.position.y=1.2+Math.abs(s)*.07-land*.5;pv.rotation.z=-(lane*3-p.x)*.1;rig.rotation.y=s*.12;set(Q.lL,s*.85,-Math.max(0,c)*1.3);set(Q.lR,-s*.85,-Math.max(0,-c)*1.3);set(Q.aL,-s*.8,1.1);set(Q.aR,s*.8,1.1)}
  if(tkT>0){tkT=Math.max(0,tkT-dt);const u=1-tkT/.6;if(tkTy===1)bd.rotation.z=u*6.283;else{bd.rotation.y=u*6.283;pv.rotation.y=u*6.283}}else{bd.rotation.set(0,0,0);pv.rotation.y=0}
  if(Q.cape)Q.cape.rotation.x=.35+Math.sin(ph*1.7)*.2+(p.y>gy+.05?.3:0);
  cop_.visible=copZ<15;if(cop_.visible){cop_.position.set(Lp(cop_.position.x,p.x,.1),0,copZ);const cs=Math.sin(ph*1.05),cc=Math.cos(ph*1.05);CQ.g.rotation.x=-.2;CQ.g.position.y=Math.abs(cs)*.06;set(CQ.l[0],cs*.9,-Math.max(0,cc)*1.3);set(CQ.l[1],-cs*.9,-Math.max(0,-cc)*1.3);set(CQ.a[0],-cs*.8,1.1);set(CQ.a[1],cs*.8,1.1)}}
 camera.position.x=Lp(camera.position.x,p.x*.35,.05);camera.position.y=Lp(camera.position.y,5.3+p.y*.6,.08);camera.lookAt(p.x*.25,1.3+p.y*.5,-7);
 renderer.render(scene,camera)}
save();applyLang();applyTheme();buildPlayer();
requestAnimationFrame(loop);
function fit(){const a=innerWidth/innerHeight;camera.aspect=a;bf=a<1?Math.min(88,62+(1-a)*48):62;camera.fov=bf;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)}
addEventListener('resize',fit);addEventListener('orientationchange',()=>setTimeout(fit,200));document.addEventListener('gesturestart',e=>e.preventDefault());fit();
</script>
</body></html>
