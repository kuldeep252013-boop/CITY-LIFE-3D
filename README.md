# CITY-LIFE-3D     
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Open World: City Life 3D</title>
<style>
  html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#101820;font-family:Arial,sans-serif}
  #hud{position:fixed;top:12px;left:12px;color:white;background:#0009;padding:10px 13px;border-radius:10px;z-index:5;font-size:14px;line-height:1.5}
  #help{position:fixed;top:12px;right:12px;color:white;background:#0009;padding:10px;border-radius:10px;z-index:5;font-size:12px;max-width:220px}
  #message{position:fixed;top:48%;left:50%;transform:translate(-50%,-50%);color:white;background:#000b;padding:12px 18px;border-radius:10px;z-index:6;display:none;text-align:center}
  #touch{position:fixed;inset:auto 0 18px 0;z-index:7;display:flex;justify-content:space-between;align-items:end;padding:0 18px;pointer-events:none}
  .cluster{display:grid;grid-template-columns:repeat(3,54px);grid-template-rows:repeat(2,54px);gap:6px;pointer-events:auto}
  button{border:1px solid #ffffff88;background:#172536cc;color:white;border-radius:13px;font-size:17px;font-weight:bold;touch-action:none}
  button:active{background:#3985c9}
  #actions{display:flex;gap:8px;align-items:end;pointer-events:auto}
  #actions button{width:58px;height:58px;font-size:12px}
  #up{grid-column:2;grid-row:1} #left{grid-column:1;grid-row:2} #down{grid-column:2;grid-row:2} #right{grid-column:3;grid-row:2}
  @media (hover:hover) and (pointer:fine){#touch{opacity:.55}}
</style>
<script type="importmap">
{"imports":{"three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js"}}
</script>
</head>
<body>
<div id="hud"> <b>OPEN WORLD: CITY LIFE 3D</b><br>Health: <span id="health">100</span> | Cash: $<span id="cash">500</span><br>Mode: <span id="mode">On foot</span><br>Mission: Explore the city</div>
<div id="help">WASD / Arrow keys: move or drive<br>Shift: run · Space: jump<br>E: enter / exit nearby car<br>Click or drag: look around<br>Mobile: use buttons below</div>
<div id="message"></div>
<div id="touch">
  <div class="cluster">
    <button id="up">▲</button><button id="left">◀</button><button id="down">▼</button><button id="right">▶</button>
  </div>
  <div id="actions">
    <button id="run">RUN</button><button id="jump">JUMP</button><button id="enter">ENTER</button>
  </div>
</div>
<script type="module">
import * as THREE from 'three';

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87b9dc);
scene.fog = new THREE.Fog(0x87b9dc, 90, 430);
const camera = new THREE.PerspectiveCamera(70, innerWidth/innerHeight, 0.1, 700);
const renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(innerWidth,innerHeight); renderer.setPixelRatio(Math.min(devicePixelRatio,1.7));
renderer.shadowMap.enabled = true; renderer.shadowMap.type = THREE.PCFSoftShadowMap;
document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xddeeff,0x526044,2.0));
const sun = new THREE.DirectionalLight(0xffffff,2.1); sun.position.set(-80,140,60); sun.castShadow=true; sun.shadow.mapSize.set(2048,2048); scene.add(sun);

const mat=(color,roughness=.85)=>new THREE.MeshStandardMaterial({color,roughness});
const groundMat=mat(0x567b45), roadMat=mat(0x30343a), lineMat=mat(0xe8d98a), white=mat(0xffffff);
const ground=new THREE.Mesh(new THREE.PlaneGeometry(520,520),groundMat); ground.rotation.x=-Math.PI/2; ground.receiveShadow=true; scene.add(ground);

const city=[];
function box(w,h,d,m,x,y,z){const o=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),m);o.position.set(x,y,z);o.castShadow=true;o.receiveShadow=true;scene.add(o);return o;}
// City blocks: broad road grid with procedural buildings, trees and road markings.
for(let i=-5;i<=5;i++){
  const p=i*42;
  const road1=box(12,.08,520,roadMat,p,.04,0);
  const road2=box(520,.08,12,roadMat,0,.045,p);
  for(let n=-12;n<=12;n++){
    box(.22,.012,3.5,lineMat,p,.09,n*20+10);
    box(3.5,.012,.22,lineMat,n*20+10,.095,p);
  }
}
const buildingMats=[0x9babb8,0xb9a58e,0x777f8b,0xd1c5ad,0x657b89,0xaaaeb3].map(c=>mat(c));
for(let x=-220;x<=220;x+=21){
 for(let z=-220;z<=220;z+=21){
  if(Math.abs(x%42)<13 || Math.abs(z%42)<13) continue;
  const w=9+Math.random()*6,d=9+Math.random()*6,h=8+Math.random()*45;
  const b=box(w,h,d,buildingMats[Math.floor(Math.random()*buildingMats.length)],x,h/2,z);
  city.push({x,z,r:Math.max(w,d)*.55});
  // dark window bands
  const winMat=mat(0x263d50,.45);
  for(let y=3;y<h-2;y+=4){
    for(let xx=-w/2+1;xx<w/2-1;xx+=2.4){
      const win=new THREE.Mesh(new THREE.BoxGeometry(.9,1.5,.08),winMat);
      win.position.set(x+xx,y,z+d/2+.045);scene.add(win);
    }
  }
 }
}
// Parks / simple trees
for(let i=0;i<65;i++){
 const x=(Math.random()-.5)*450,z=(Math.random()-.5)*450;
 if(Math.abs(x%42)<10||Math.abs(z%42)<10)continue;
 const trunk= new THREE.Mesh(new THREE.CylinderGeometry(.35,.5,3,7),mat(0x6b4327));trunk.position.set(x,1.5,z);trunk.castShadow=true;scene.add(trunk);
 const crown=new THREE.Mesh(new THREE.SphereGeometry(2.1,8,7),mat(0x2d6b38));crown.position.set(x,4,z);crown.castShadow=true;scene.add(crown);
}

const player=new THREE.Group();
const body=new THREE.Mesh(new THREE.CapsuleGeometry(.65,1.1,4,8),mat(0x2466bd));body.position.y=1.45;body.castShadow=true;player.add(body);
const head=new THREE.Mesh(new THREE.SphereGeometry(.38,12,10),mat(0xd9a47d));head.position.y=2.55;player.add(head);
scene.add(player); player.position.set(0,0,8);

const npcMats=[0x8c4d36,0x3b7652,0x6c4b8d,0xc28a28,0x394e65].map(c=>mat(c));
const npcs=[];
for(let i=0;i<34;i++){
 const g=new THREE.Group(), torso=new THREE.Mesh(new THREE.CapsuleGeometry(.48,.8,3,7),npcMats[i%npcMats.length]);
 torso.position.y=1.2;g.add(torso);
 const h=new THREE.Mesh(new THREE.SphereGeometry(.3,10,8),mat(0xc99470));h.position.y=2.05;g.add(h);
 g.position.set((Math.random()-.5)*390,0,(Math.random()-.5)*390);scene.add(g);
 npcs.push({g,dir:Math.random()*Math.PI*2,turn:0});
}
const cars=[];
const carColors=[0xc73d35,0x2767a8,0xd1b84a,0xeeeeee,0x252a30,0x39845c].map(c=>mat(c,.45));
for(let i=0;i<16;i++){
 const g=new THREE.Group(), color=carColors[i%carColors.length];
 const base=new THREE.Mesh(new THREE.BoxGeometry(3.2,1.05,5.5),color);base.position.y=.85;base.castShadow=true;g.add(base);
 const cabin=new THREE.Mesh(new THREE.BoxGeometry(2.45,.95,2.6),mat(0x263c4d,.35));cabin.position.set(0,1.75,-.25);g.add(cabin);
 for(const sx of [-1,1])for(const sz of [-1,1]){
  const wheel=new THREE.Mesh(new THREE.CylinderGeometry(.48,.48,.28,12),mat(0x17191c));wheel.rotation.z=Math.PI/2;wheel.position.set(sx*1.65,.48,sz*1.8);g.add(wheel);
 }
 g.position.set((Math.random()-.5)*360,0,Math.random()<.5?-42:42);
 g.rotation.y=Math.random()<.5?0:Math.PI;
 scene.add(g);cars.push({g,speed:0,occupied:false});
}
let activeCar=null,health=100,cash=500,velocityY=0,onGround=true,yaw=0,pitch=.15;
const keys={};let dragging=false,lastX=0,lastY=0;
addEventListener('keydown',e=>{keys[e.key.toLowerCase()]=true;if(e.key.toLowerCase()==='e')toggleCar();});
addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);
renderer.domElement.addEventListener('pointerdown',e=>{dragging=true;lastX=e.clientX;lastY=e.clientY;});
addEventListener('pointerup',()=>dragging=false);
addEventListener('pointermove',e=>{if(!dragging)return;const dx=e.clientX-lastX,dy=e.clientY-lastY;lastX=e.clientX;lastY=e.clientY;yaw-=dx*.005;pitch=THREE.MathUtils.clamp(pitch+dy*.003,-.15,.75);});
function bindHold(id,key){const el=document.getElementById(id);el.addEventListener('pointerdown',e=>{e.preventDefault();keys[key]=true;});['pointerup','pointerleave','pointercancel'].forEach(ev=>el.addEventListener(ev,()=>keys[key]=false));}
bindHold('up','w');bindHold('down','s');bindHold('left','a');bindHold('right','d');bindHold('run','shift');
document.getElementById('jump').addEventListener('pointerdown',()=>jump());
document.getElementById('enter').addEventListener('pointerdown',()=>toggleCar());
function jump(){if(onGround&&!activeCar){velocityY=8;onGround=false;}}
function toggleCar(){
 if(activeCar){player.position.copy(activeCar.g.position);player.position.x+=3.5;activeCar.occupied=false;activeCar=null;document.getElementById('mode').textContent='On foot';return;}
 let nearest=null,dist=7;
 for(const c of cars){const d=c.g.position.distanceTo(player.position);if(d<dist){dist=d;nearest=c;}}
 if(nearest){activeCar=nearest;nearest.occupied=true;player.position.copy(nearest.g.position);document.getElementById('mode').textContent='Driving';}
}
function say(t){const el=document.getElementById('message');el.textContent=t;el.style.display='block';clearTimeout(say.timer);say.timer=setTimeout(()=>el.style.display='none',1800);}
let last=performance.now(),day=0;
function update(dt){
 day+=dt*.015;sun.position.set(Math.cos(day)*100,140,Math.sin(day)*100);
 const forward=(keys.w||keys.arrowup?1:0)-(keys.s||keys.arrowdown?1:0);
 const side=(keys.d||keys.arrowright?1:0)-(keys.a||keys.arrowleft?1:0);
 if(activeCar){
  activeCar.speed+=(forward*22*dt);activeCar.speed*=Math.pow(.965,dt*60);
  activeCar.speed=THREE.MathUtils.clamp(activeCar.speed,-13,32);
  activeCar.g.rotation.y+=side*dt*(activeCar.speed>=0?1:-1)*1.7;
  const dir=new THREE.Vector3(Math.sin(activeCar.g.rotation.y),0,Math.cos(activeCar.g.rotation.y));
  activeCar.g.position.addScaledVector(dir,activeCar.speed*dt);
  activeCar.g.position.x=THREE.MathUtils.clamp(activeCar.g.position.x,-245,245);
  activeCar.g.position.z=THREE.MathUtils.clamp(activeCar.g.position.z,-245,245);
  player.position.copy(activeCar.g.position);
 }else{
  const speed=keys.shift?13:7;
  const move=new THREE.Vector3(side,0,-forward);
  if(move.lengthSq()>0){move.normalize().applyAxisAngle(new THREE.Vector3(0,1,0),yaw);player.position.addScaledVector(move,speed*dt);player.rotation.y=Math.atan2(move.x,move.z);}
  velocityY-=20*dt;player.position.y+=velocityY*dt;
  if(player.position.y<=0){player.position.y=0;velocityY=0;onGround=true;}
  player.position.x=THREE.MathUtils.clamp(player.position.x,-245,245);
  player.position.z=THREE.MathUtils.clamp(player.position.z,-245,245);
 }
 for(const n of npcs){
  n.turn-=dt;if(n.turn<=0){n.dir+=(Math.random()-.5)*2;n.turn=2+Math.random()*4;}
  n.g.position.x+=Math.sin(n.dir)*dt*1.5;n.g.position.z+=Math.cos(n.dir)*dt*1.5;
  if(n.g.position.distanceTo(player.position)<2.2 && !activeCar){n.dir+=Math.PI;say('A pedestrian noticed you!');}
 }
 const target=new THREE.Vector3().copy(player.position);
 const back=new THREE.Vector3(Math.sin(yaw)*12,5+pitch*5,Math.cos(yaw)*12);
 camera.position.lerp(target.clone().add(back),1-Math.pow(.001,dt));camera.lookAt(target.x,target.y+1.5,target.z);
 document.getElementById('health').textContent=health;
 document.getElementById('cash').textContent=cash;
}
function animate(now){requestAnimationFrame(animate);const dt=Math.min((now-last)/1000,.04);last=now;update(dt);renderer.render(scene,camera);}
animate(performance.now());
addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight);});
say('Welcome to the city! Find a car and press E to drive.');
</script>
</body>
</html>
