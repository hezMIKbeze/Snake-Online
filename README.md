<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>SLITHER DUEL 3D</title>
<style>
*{box-sizing:border-box}body{margin:0;overflow:hidden;background:#070b16;color:#fff;font-family:system-ui,Arial,sans-serif}
#game{position:fixed;inset:0}canvas{display:block}
.panel{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:linear-gradient(135deg,rgba(5,10,25,.88),rgba(12,20,45,.72));backdrop-filter:blur(8px);z-index:5;transition:opacity .45s,transform .45s}
.panel.hidden{opacity:0;pointer-events:none;transform:scale(1.04)}
.card{width:min(92vw,510px);padding:28px;border:1px solid #3a5788;border-radius:24px;background:linear-gradient(145deg,rgba(17,31,59,.96),rgba(8,15,32,.96));box-shadow:0 20px 80px #0009,0 0 35px #3184ff22;text-align:center;animation:float 3.5s ease-in-out infinite}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-8px)}}
h1{font-size:clamp(2rem,8vw,3.5rem);line-height:1;margin:8px 0 10px;letter-spacing:2px;text-shadow:0 0 22px #35a5ff}
.sub{color:#a9bfdf;margin:0 0 22px}.row{display:flex;gap:10px;justify-content:center;flex-wrap:wrap;margin:12px 0}
button,input{font:inherit;border-radius:12px;border:1px solid #5274a8;padding:12px 16px}
button{cursor:pointer;color:white;background:linear-gradient(135deg,#267bff,#6547df);font-weight:750;box-shadow:0 5px 18px #246eff33;transition:transform .18s,filter .18s}
button:hover{transform:translateY(-3px) scale(1.03);filter:brightness(1.2)}
button:active{transform:scale(.96)}button.secondary{background:#182943}button.selected{outline:2px solid #76e6ff;background:linear-gradient(135deg,#087d91,#2759bf)}
input{background:#081326;color:white;width:190px;max-width:100%;text-align:center;text-transform:uppercase}
.small{font-size:.86rem;color:#9bb0d0;line-height:1.5}.mapgrid{display:grid;grid-template-columns:repeat(2,1fr);gap:9px}.mapgrid button{padding:10px}
#hud{position:fixed;top:12px;left:0;right:0;z-index:2;display:flex;justify-content:space-between;align-items:flex-start;padding:0 12px;pointer-events:none;gap:8px}
.stat{background:#071326c9;border:1px solid #46658b;padding:8px 13px;border-radius:12px;backdrop-filter:blur(8px);font-weight:750;text-shadow:0 1px 4px #000}
#status{position:fixed;z-index:3;top:62px;left:50%;transform:translateX(-50%);background:#071326cc;border:1px solid #45648b;border-radius:10px;padding:6px 12px;font-size:12px;color:#c4d8f5;white-space:nowrap}
#mobile{position:fixed;bottom:18px;left:0;right:0;z-index:3;display:none;justify-content:space-between;padding:0 24px;pointer-events:none}
.pad{display:grid;grid-template-columns:48px 48px 48px;grid-template-rows:48px 48px;gap:4px;pointer-events:auto}
.pad button{padding:0;font-size:20px;background:#102747cc;border:1px solid #7ca8d5}
.pad button:nth-child(1){grid-column:2}.pad button:nth-child(2){grid-column:1;grid-row:2}.pad button:nth-child(3){grid-column:2;grid-row:2}.pad button:nth-child(4){grid-column:3;grid-row:2}
#toast{position:fixed;z-index:8;bottom:18px;left:50%;transform:translateX(-50%);background:#071326ee;border:1px solid #5d80ae;border-radius:10px;padding:9px 15px;display:none}
@media(min-width:701px){#mobile{display:none!important}}
@media(max-width:700px){#mobile{display:flex}.card{padding:22px 17px}.stat{font-size:13px;padding:7px 9px}}
</style>
</head>
<body>
<div id="game"></div>
<div id="hud" style="display:none">
 <div class="stat">🔵 YOU <span id="p1len">3</span></div><div class="stat">⏱ <span id="timer">30</span>s</div><div class="stat">🔴 RIVAL <span id="p2len">3</span></div>
</div>
<div id="status" style="display:none">Connecting…</div>
<div id="mobile">
 <div class="pad"><button data-dir="up">▲</button><button data-dir="left">◀</button><button data-dir="down">▼</button><button data-dir="right">▶</button></div>
 <button id="boost" class="secondary" style="pointer-events:auto;height:52px">↻ TURN</button>
</div>
<div id="toast"></div>

<section class="panel" id="menu"><div class="card">
 <div style="font-size:42px;animation:float 2s infinite">🐍🍎</div>
 <h1>SLITHER<br>DUEL 3D</h1><p class="sub">THE 30-SECOND SNAKE SHOWDOWN</p>
 <div class="row"><button id="hostBtn">CREATE ONLINE MATCH</button></div>
 <div class="row"><input id="roomInput" maxlength="6" placeholder="ROOM CODE"><button id="joinBtn">JOIN</button></div>
 <div class="row"><button id="practiceBtn" class="secondary">PRACTICE VS BOT</button></div>
 <p class="small">Create a room, share its code, and wait for your opponent.<br>Both players need this page open.</p>
</div></section>

<section class="panel hidden" id="mapPanel"><div class="card">
 <h1 style="font-size:2rem">CHOOSE YOUR ARENA</h1><p class="sub">Pick the battlefield for your duel</p>
 <div class="mapgrid">
 <button data-map="grass" class="selected">🌿 GRASSLAND</button><button data-map="lava">🌋 LAVA</button>
 <button data-map="ice">❄️ ICE</button><button data-map="neon">🌌 NEON</button>
 </div>
 <p class="small" id="roomLabel">Room: —</p><div class="row"><button id="startBtn">START MATCH</button><button id="backBtn" class="secondary">BACK</button></div>
</div></section>

<section class="panel hidden" id="result"><div class="card">
 <div style="font-size:44px">🏆</div><h1 id="resultTitle">YOU WIN!</h1><p id="resultText" class="sub"></p>
 <div class="row"><button id="againBtn">PLAY AGAIN</button><button id="menuBtn" class="secondary">MAIN MENU</button></div>
</div></section>

<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.4/dist/peerjs.min.js"></script>
<script>
(()=>{
const $=id=>document.getElementById(id);
let scene,camera,renderer,clock,arenaGroup,snakes=[],appleMesh,decor=[],mapName='grass';
let peer=null,conn=null,isHost=false,mode='',roomCode='',connected=false,playing=false,roundOver=false;
let gameState=null,lastSent=0,lastTick=0,chosenMap='grass',myDir='right',pendingDir='right',localBot=false;
const SIZE=18,STEP=1,ROUND=30;
const themes={
 grass:{bg:0x8bd5ff,floor:0x267b43,line:0x9fe56a,wall:0x15572e,apple:0xff384d,accent:0x64e78b},
 lava:{bg:0x241018,floor:0x44202a,line:0xff7845,wall:0x8b3025,apple:0xffdc3b,accent:0xff633e},
 ice:{bg:0x9ddcff,floor:0x83c9e8,line:0xe8fbff,wall:0x3983b4,apple:0xff4f83,accent:0x7ceaff},
 neon:{bg:0x090c28,floor:0x171747,line:0x3c43a8,wall:0x29206e,apple:0xffed38,accent:0x00f5ff}
};
function init3D(){
 scene=new THREE.Scene();scene.background=new THREE.Color(0x8bd5ff);scene.fog=new THREE.Fog(0x8bd5ff,25,55);
 camera=new THREE.PerspectiveCamera(48,innerWidth/innerHeight,.1,100);camera.position.set(0,20,23);camera.lookAt(0,0,0);
 renderer=new THREE.WebGLRenderer({antialias:true});renderer.setPixelRatio(Math.min(devicePixelRatio,2));renderer.setSize(innerWidth,innerHeight);renderer.shadowMap.enabled=true;renderer.shadowMap.type=THREE.PCFSoftShadowMap;$('game').appendChild(renderer.domElement);
 scene.add(new THREE.HemisphereLight(0xffffff,0x34506b,2));
 const light=new THREE.DirectionalLight(0xffffff,2.5);light.position.set(-7,15,8);light.castShadow=true;scene.add(light);
 clock=new THREE.Clock();buildArena('grass');animate();
}
function clearGroup(g){while(g.children.length){const o=g.children[0];g.remove(o);if(o.geometry)o.geometry.dispose();if(o.material&&!Array.isArray(o.material))o.material.dispose();}}
function mat(color,rough=.75,metal=0){return new THREE.MeshStandardMaterial({color,roughness:rough,metalness:metal});}
function buildArena(name){
 mapName=name;const t=themes[name];scene.background.setHex(t.bg);scene.fog.color.setHex(t.bg);
 if(arenaGroup){scene.remove(arenaGroup);clearGroup(arenaGroup)}arenaGroup=new THREE.Group();scene.add(arenaGroup);
 const floor=new THREE.Mesh(new THREE.BoxGeometry(SIZE,.5,SIZE),mat(t.floor));floor.position.y=-.4;floor.receiveShadow=true;arenaGroup.add(floor);
 const grid=new THREE.GridHelper(SIZE,SIZE,t.line,t.line);grid.position.y=-.13;arenaGroup.add(grid);
 const wallMat=mat(t.wall,.55,.15);
 for(let i=-SIZE/2;i<=SIZE/2;i+=2){
  for(const [x,z,rot] of [[i,-SIZE/2,0],[i,SIZE/2,0],[-SIZE/2,i,Math.PI/2],[SIZE/2,i,Math.PI/2]]){
   const w=new THREE.Mesh(new THREE.BoxGeometry(1.8,.75,.28),wallMat);w.position.set(x,0,z);w.rotation.y=rot;w.castShadow=true;arenaGroup.add(w);
  }
 }
 const accent=mat(t.accent,.4,.2);
 if(name==='grass'){
  for(let i=0;i<24;i++){let a=new THREE.Mesh(new THREE.ConeGeometry(.18,.7,5),mat(i%2?0x287a39:0x469c4d));a.position.set((Math.random()-.5)*27,.1,(Math.random()-.5)*27);if(Math.abs(a.position.x)<9&&Math.abs(a.position.z)<9)continue;arenaGroup.add(a)}
 }else if(name==='lava'){
  for(let i=0;i<16;i++){let rock=new THREE.Mesh(new THREE.DodecahedronGeometry(.45+Math.random()*.5),mat(0x251923));rock.position.set((Math.random()-.5)*25,-.02,(Math.random()-.5)*25);arenaGroup.add(rock)}
 }else if(name==='ice'){
  for(let i=0;i<18;i++){let c=new THREE.Mesh(new THREE.ConeGeometry(.35,.9,5),mat(0xd7f7ff,.25));c.position.set((Math.random()-.5)*25,.15,(Math.random()-.5)*25);arenaGroup.add(c)}
 }else{
  for(let x=-8;x<=8;x+=2){let b=new THREE.Mesh(new THREE.BoxGeometry(.035,.02,16),accent);b.position.set(x,-.1,0);arenaGroup.add(b)}
 }
}
function makeSnake(color){
 const group=new THREE.Group(),segments=[];
 const bodyMat=mat(color,.35,.15),headMat=mat(color,.25,.2),eyeMat=mat(0xffffff,.2);
 for(let i=0;i<3;i++){
  let m=new THREE.Mesh(new THREE.SphereGeometry(i===0?.48:.4,18,14),i===0?headMat:bodyMat);m.castShadow=true;group.add(m);segments.push(m);
 }
 const eyes=[];
 for(let side of [-1,1]){let e=new THREE.Mesh(new THREE.SphereGeometry(.095,10,8),eyeMat);e.position.set(.27,.22,side*.25);group.add(e);eyes.push(e)}
 scene.add(group);return {group,segments,eyes,color};
}
function makeApple(){if(appleMesh){scene.remove(appleMesh)}const g=new THREE.Group(),m=new THREE.Mesh(new THREE.SphereGeometry(.36,18,14),mat(themes[mapName].apple,.3));m.scale.y=.85;g.add(m);const stem=new THREE.Mesh(new THREE.CylinderGeometry(.035,.045,.22,7),mat(0x654321));stem.position.y=.34;g.add(stem);scene.add(g);appleMesh=g}
function drawSnake(obj,body,offset=0){
 while(obj.segments.length<body.length){let m=new THREE.Mesh(new THREE.SphereGeometry(.4,16,12),mat(obj.color,.35,.1));m.castShadow=true;obj.group.add(m);obj.segments.push(m)}
 while(obj.segments.length>body.length){let m=obj.segments.pop();obj.group.remove(m)}
 body.forEach((p,i)=>{let m=obj.segments[i];m.position.set(p.x,Math.sin(clock.elapsedTime*7-i*.7)*.035,p.z);let s=i===0?.98:Math.max(.65,.92-i*.008);m.scale.setScalar(s);});
 const h=body[0];obj.eyes.forEach((e,i)=>{e.position.set(h.x+.22,h.y+.22,h.z+(i?-.22:.22))});
}
function renderState(s){
 if(!snakes.length)snakes=[makeSnake(0x35b9ff),makeSnake(0xff526b)];
 drawSnake(snakes[0],s.snakes[0]);drawSnake(snakes[1],s.snakes[1]);
 if(appleMesh)appleMesh.position.set(s.apple.x,.15,s.apple.z);
 $('p1len').textContent=s.snakes[0].length;$('p2len').textContent=s.snakes[1].length;$('timer').textContent=Math.max(0,Math.ceil(s.time));
}
function randCell(){return {x:Math.floor(Math.random()*15)-7,z:Math.floor(Math.random()*15)-7}}
function initialState(){return {snakes:[[{x:-3,z:0},{x:-4,z:0},{x:-5,z:0}],[{x:3,z:0},{x:4,z:0},{x:5,z:0}]],dirs:['right','left'],apple:randCell(),time:30,started:Date.now()}}
const delta={up:[0,-1],down:[0,1],left:[-1,0],right:[1,0]};
function turn(dir,index){
 if(!delta[dir]||!gameState)return;
 const old=gameState.dirs[index],a=delta[old],b=delta[dir];
 if(a[0]+b[0]===0&&a[1]+b[1]===0)return;
 if(isHost){gameState.dirs[index]=dir;renderState(gameState);broadcast({type:'turn',index,dir})}
 else if(index===1){pendingDir=dir;if(conn&&conn.open)conn.send({type:'turn',dir})}
 else pendingDir=dir;
}
function moveOne(s,i){
 const body=s.snakes[i],d=delta[s.dirs[i]],head={x:body[0].x+d[0],z:body[0].z+d[1]};
 if(Math.abs(head.x)>8||Math.abs(head.z)>8)return false;
 if(body.some((p,j)=>j<body.length-1&&p.x===head.x&&p.z===head.z))return false;
 const other=s.snakes[1-i];if(other.some(p=>p.x===head.x&&p.z===head.z))return false;
 body.unshift(head);
 if(head.x===s.apple.x&&head.z===s.apple.z){s.apple=randCell();while(s.snakes.some(b=>b.some(p=>p.x===s.apple.x&&p.z===s.apple.z)))s.apple=randCell()}
 else body.pop();
 return true;
}
function broadcast(msg){if(conn&&conn.open)conn.send(msg)}
function hostTick(){
 if(!playing||!isHost||!gameState)return;
 const now=Date.now();if(now-lastTick<145)return;lastTick=now;
 if(localBot)botThink();
 if(!moveOne(gameState,0)||!moveOne(gameState,1)){finishRound();return}
 gameState.time=Math.max(0,30-(now-gameState.started)/1000);
 renderState(gameState);broadcast({type:'state',state:gameState});
 if(gameState.time<=0)finishRound();
}
function botThink(){
 const b=gameState.snakes[1],h=b[0],a=gameState.apple;let choices=['up','down','left','right'];
 choices.sort((x,y)=>Math.abs(h.x+delta[x][0]-a.x)+Math.abs(h.z+delta[x][1]-a.z)-(Math.abs(h.x+delta[y][0]-a.x)+Math.abs(h.z+delta[y][1]-a.z)));
 for(const d of choices){const p={x:h.x+delta[d][0],z:h.z+delta[d][1]};if(Math.abs(p.x)<=8&&Math.abs(p.z)<=8&&!b.slice(0,-1).some(q=>q.x===p.x&&q.z===p.z)&&!gameState.snakes[0].some(q=>q.x===p.x&&q.z===p.z)){gameState.dirs[1]=d;break}}
}
function finishRound(){
 if(roundOver)return;roundOver=true;playing=false;
 const a=gameState.snakes[0].length,b=gameState.snakes[1].length;
 let title=a===b?'DRAW!':a>b?'YOU WIN!':'YOU LOSE!';
 $('resultTitle').textContent=title;$('resultText').textContent=`Your snake: ${a} segments · Rival: ${b} segments`;
 $('hud').style.display='none';$('mobile').style.display='none';show('result');
 if(isHost)broadcast({type:'result',title,text:$('resultText').textContent});
}
function startRound(){
 if(!isHost)return;
 roundOver=false;playing=true;gameState=initialState();myDir='right';pendingDir='right';
 buildArena(chosenMap);makeApple();renderState(gameState);
 $('hud').style.display='flex';$('mobile').style.display='flex';$('status').style.display='block';$('status').textContent=localBot?'Practice match':'Online match connected';
 show(null);lastTick=0;
 broadcast({type:'start',state:gameState,map:chosenMap});
}
function show(id){['menu','mapPanel','result'].forEach(x=>$(x).classList.toggle('hidden',x!==id));}
function toast(s){$('toast').textContent=s;$('toast').style.display='block';setTimeout(()=>$('toast').style.display='none',2400)}
function makeCode(){return Math.random().toString(36).slice(2,7).toUpperCase()}
function hostMatch(){
 if(typeof Peer==='undefined'){toast('Online library failed to load. Check your connection.');return}
 cleanupPeer();mode='host';isHost=true;localBot=false;roomCode=makeCode();$('roomLabel').textContent='ROOM CODE: '+roomCode+' — share this with your friend';show('mapPanel');
 peer=new Peer('slitherduel-'+roomCode.toLowerCase());
 peer.on('open',()=>{$('roomLabel').textContent='ROOM CODE: '+roomCode+' — waiting for opponent…';$('startBtn').disabled=true});
 peer.on('connection',c=>{conn=c;wireConnection();$('roomLabel').textContent='ROOM CODE: '+roomCode+' — opponent connected!';$('startBtn').disabled=false;toast('Opponent joined!')});
 peer.on('error',e=>toast('Connection error: '+e.type));
}
function joinMatch(){
 if(typeof Peer==='undefined'){toast('Online library failed to load. Check your connection.');return}
 let code=$('roomInput').value.trim().toUpperCase();if(code.length<4){toast('Enter the room code first');return}
 cleanupPeer();mode='client';isHost=false;roomCode=code;localBot=false;show('mapPanel');$('roomLabel').textContent='Joining room '+code+'…';$('startBtn').disabled=true;
 peer=new Peer();peer.on('open',()=>{conn=peer.connect('slitherduel-'+code.toLowerCase(),{reliable:true});wireConnection()});
 peer.on('error',e=>toast('Could not join: '+e.type));
}
function wireConnection(){
 conn.on('open',()=>{connected=true;$('startBtn').disabled=!isHost;$('roomLabel').textContent=isHost?'ROOM CODE: '+roomCode+' — opponent connected!':'Connected to room '+roomCode;toast('Connected!')});
 conn.on('data',msg=>{
  if(msg.type==='turn'&&isHost){turn(msg.dir,1)}
  if(msg.type==='state'&&!isHost&&playing){gameState=msg.state;renderState(gameState)}
  if(msg.type==='start'&&!isHost){gameState=msg.state;chosenMap=msg.map;roundOver=false;playing=true;buildArena(chosenMap);makeApple();renderState(gameState);$('hud').style.display='flex';$('mobile').style.display='flex';$('status').style.display='block';$('status').textContent='Online match';show(null)}
  if(msg.type==='result'&&!isHost){roundOver=true;playing=false;$('resultTitle').textContent=msg.title;$('resultText').textContent=msg.text;$('hud').style.display='none';$('mobile').style.display='none';show('result')}
 });
 conn.on('close',()=>{connected=false;if(playing){playing=false;toast('Opponent disconnected')}})
}
function cleanupPeer(){if(conn){conn.close();conn=null}if(peer){peer.destroy();peer=null}connected=false}
function beginPractice(){cleanupPeer();mode='practice';isHost=true;localBot=true;chosenMap='grass';show('mapPanel');$('roomLabel').textContent='Practice mode — you vs computer';$('startBtn').disabled=false}
$('hostBtn').onclick=hostMatch;$('joinBtn').onclick=joinMatch;$('practiceBtn').onclick=beginPractice;
document.querySelectorAll('[data-map]').forEach(b=>b.onclick=()=>{chosenMap=b.dataset.map;document.querySelectorAll('[data-map]').forEach(x=>x.classList.toggle('selected',x===b))});
$('backBtn').onclick=()=>{cleanupPeer();show('menu')};
$('startBtn').onclick=()=>{if(mode==='host'&&!localBot&&!connected){toast('Wait for an opponent to join');return}startRound()};
$('againBtn').onclick=()=>{if(isHost)startRound();else toast('Ask the host to start another round')};
$('menuBtn').onclick=()=>{playing=false;cleanupPeer();$('hud').style.display='none';$('mobile').style.display='none';$('status').style.display='none';show('menu')};
function keyDir(k){return ({ArrowUp:'up',KeyW:'up',ArrowDown:'down',KeyS:'down',ArrowLeft:'left',KeyA:'left',ArrowRight:'right',KeyD:'right'})[k]}
addEventListener('keydown',e=>{let d=keyDir(e.code);if(d){e.preventDefault();if(playing)turn(d,0)}});
document.querySelectorAll('[data-dir]').forEach(b=>{b.addEventListener('pointerdown',e=>{e.preventDefault();if(playing)turn(b.dataset.dir,isHost?0:1)})});
$('boost').onclick=()=>{if(playing)turn(pendingDir==='right'?'down':'right',isHost?0:1)};
function animate(){
 requestAnimationFrame(animate);let dt=Math.min(clock.getDelta(),.05);
 if(playing&&isHost)hostTick();
 if(appleMesh){appleMesh.rotation.y+=dt*1.8;appleMesh.position.y=.2+Math.sin(clock.elapsedTime*3)*.12}
 snakes.forEach((s,i)=>{if(s&&s.group){s.group.position.y=Math.sin(clock.elapsedTime*2+i)*.025}});
 if(camera){camera.position.x=Math.sin(clock.elapsedTime*.12)*.6;camera.lookAt(0,0,0)}
 renderer.render(scene,camera);
}
addEventListener('resize',()=>{if(!camera)return;camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)});
init3D();
})();
</script>
</body></html>
