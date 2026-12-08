<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>HAMARA CALL CENTRE — Full 3 Days (Landscape)</title>
<style>
*{box-sizing:border-box}
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#070b12;color:#fff;font-family:Arial,sans-serif;touch-action:none}
#view{position:fixed;inset:0}
canvas{display:block;width:100%;height:100%}
#top{position:fixed;top:8px;left:12px;right:12px;display:flex;justify-content:space-between;gap:8px;pointer-events:none;z-index:3}
.pill{background:#08111edb;border:1px solid #f2c46f66;border-radius:10px;padding:7px 11px;font-size:11px;line-height:1.3;text-shadow:0 1px 2px #000}
#dayBadge{color:#f2c46f;font-weight:900}
#prompt{position:fixed;left:50%;top:58px;transform:translateX(-50%);padding:8px 15px;border-radius:20px;background:#111d2bef;border:1px solid #f2c46f;color:#f2c46f;font-weight:800;font-size:12px;display:none;white-space:nowrap;z-index:3}
#controls{position:fixed;bottom:10px;left:14px;right:14px;display:flex;justify-content:space-between;align-items:flex-end;pointer-events:none;z-index:6}
#pad{width:118px;height:118px;border-radius:50%;position:relative;pointer-events:auto;touch-action:none;
 background:radial-gradient(circle at 50% 45%,#414852 0 34%,#202832 36% 62%,#111923 64% 100%);
 border:3px solid #e7bd36;box-shadow:0 0 16px #f4d43b88,inset 0 0 12px #000b;user-select:none}
#pad:before{content:"";position:absolute;inset:8px;border:1px solid #ffffff33;border-radius:50%;pointer-events:none}
#stickKnob{position:absolute;left:50%;top:50%;width:46px;height:46px;border-radius:50%;transform:translate(-50%,-50%);
 background:linear-gradient(145deg,#8a929c,#343b45 65%);border:3px solid #c3c8cf;box-shadow:0 4px 10px #000b,inset 0 2px 5px #ffffff55;pointer-events:none}
#stickHint{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;color:#ffffff55;font-size:18px;font-weight:bold;pointer-events:none}
button{border:1px solid #ffffff66;background:#142337ef;color:#fff;border-radius:12px;font-weight:900;touch-action:none;user-select:none;cursor:pointer}
.action:active{background:#d6a64e;color:#16120a}
#actions{display:flex;gap:7px;pointer-events:auto;align-items:flex-end}
.action{min-width:78px;height:48px;padding:4px 6px;font-size:10px;background:#81551f}
.action#jump{background:#1f6f3f;min-width:66px}
#interact{background:#1c354f}
#overlay{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:linear-gradient(#050910c9,#050910ed);padding:14px;z-index:5}
.panel{width:min(92vw,580px);background:#101c2bf2;border:1px solid #f2c46f66;border-radius:16px;padding:18px 22px;text-align:center;box-shadow:0 15px 55px #000c}
h1{font-size:clamp(22px,4.5vw,36px);margin:0 0 6px;color:#f2c46f}
p{color:#d1d9e4;line-height:1.4;font-size:13px;margin:6px 0 12px}
.main{background:#e6b55d;color:#17120a;border:0;padding:11px 22px;border-radius:10px;font-weight:900;margin:4px;font-size:13px}
#dialog{position:fixed;left:50%;bottom:74px;transform:translateX(-50%);width:min(86vw,580px);background:#081321f5;border:2px solid #f2c46f;border-radius:14px;padding:13px 16px;display:none;z-index:7;box-shadow:0 8px 30px #000a}
#who{font-weight:900;color:#f2c46f;margin-bottom:4px;letter-spacing:1px;font-size:13px}
#words{font-size:14px;line-height:1.4}
#dialog button{float:right;padding:7px 14px;margin-top:8px;background:#e6b55d;color:#111;border:0;font-size:12px}
#lookZone{position:fixed;top:0;right:0;width:58%;height:100%;z-index:2;touch-action:none;pointer-events:auto}
#lookHint{position:fixed;right:16px;bottom:70px;color:#ffffff55;font-size:11px;font-weight:bold;pointer-events:none;text-shadow:0 1px 2px #000;z-index:3}
#rotateBanner{position:fixed;inset:0;background:#05080ff5;z-index:20;display:none;align-items:center;justify-content:center;text-align:center;padding:20px}
.rot-box{max-width:360px;background:#101c2b;border:2px solid #f2c46f;border-radius:16px;padding:20px}
</style>
</head>
<body>

<div id="rotateBanner">
  <div class="rot-box">
    <div style="font-size:38px;margin-bottom:8px">📱↻</div>
    <div style="font-size:18px;font-weight:900;color:#f2c46f;margin-bottom:6px">PHONE ROTATE KAREIN (LANDSCAPE)</div>
    <div style="font-size:13px;color:#d1d9e4;line-height:1.4">Phone ko side mein ghumayein taaki poori screen par khel sakein.</div>
    <button class="main" id="dismissRotate" style="margin-top:12px">PHIR BHI YAHAAN KHELEIN</button>
  </div>
</div>

<div id="view"></div>

<div id="top">
  <div class="pill"><span id="dayBadge">DAY 1</span> • <span id="objective">Gate kholo → Ramu guard se milo</span></div>
  <div class="pill">WASD / Joystick = Chalo • Right Drag = Ghumao • E = Interact</div>
</div>

<div id="prompt">E — INTERACT</div>

<div id="controls">
  <div id="pad"><div id="stickHint">✥</div><div id="stickKnob"></div></div>
  <div id="actions">
    <button class="action" id="interact">INTERACT<br>(E)</button>
    <button class="action" id="jump">JUMP</button>
    <button class="action" id="gateBtn">OPEN GATE</button>
  </div>
</div>

<div id="lookZone"></div>
<div id="lookHint">👉 Right side drag = camera ghumao</div>

<div id="dialog">
  <div id="who">RAMU GUARD</div>
  <div id="words">...</div>
  <button id="closeDialog">AAGE BADHO</button>
</div>

<div id="overlay">
  <div class="panel">
    <h1>HAMARA CALL CENTRE</h1>
    <h3 style="color:#eac16e;margin:0 0 8px;font-size:14px">Full 3-Night Desi Psychological Horror</h3>
    <p>3 Raatein. Ek purana BPO. Kachre bhari gali, chai ki tapri aur anjaan calls ka raaz...</p>
    <button class="main" id="start">START DAY 1 (LANDSCAPE)</button>
  </div>
</div>

<div id="dayCard" style="position:fixed;inset:0;z-index:10;display:none;align-items:center;justify-content:center;text-align:center;background:#030407">
  <div>
    <div id="dayTitle" style="font-size:clamp(54px,13vw,98px);font-weight:900;color:#b6242d;text-shadow:0 0 24px #7e1118">DAY 1</div>
    <div id="daySub" style="letter-spacing:5px;color:#ddd;margin-top:8px">PEHLI RAAT — 11:30 PM</div>
  </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
// --- LANDSCAPE ORIENTATION HANDLER ---
let forcePortraitOk = false;
function checkOrientation() {
  const isPortrait = window.innerHeight > window.innerWidth * 1.05;
  document.getElementById('rotateBanner').style.display = (!forcePortraitOk && isPortrait) ? 'flex' : 'none';
}
async function lockLandscape() {
  try {
    if (screen.orientation && screen.orientation.lock) await screen.orientation.lock('landscape');
  } catch (e) {}
  checkOrientation();
}
document.getElementById('dismissRotate').onclick = () => { forcePortraitOk = true; checkOrientation(); };
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
  checkOrientation();
});
window.addEventListener('orientationchange', () => setTimeout(checkOrientation, 180));
checkOrientation();

// --- THREE.JS SCENE SETUP ---
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x090d16);
const fog = new THREE.FogExp2(0x090d16, 0.022);
scene.fog = fog;

const camera = new THREE.PerspectiveCamera(65, window.innerWidth / window.innerHeight, 0.1, 200);
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
document.getElementById('view').appendChild(renderer.domElement);

// --- LIGHTING ---
const hemiLight = new THREE.HemisphereLight(0x334466, 0x111118, 0.75);
scene.add(hemiLight);

let officeLight;
function addStreetLight(x, z, color = 0xffaa44, isOffice = false) {
  if (!isOffice) {
    const pole = new THREE.Mesh(
      new THREE.CylinderGeometry(0.12, 0.18, 7),
      new THREE.MeshStandardMaterial({ color: 0x333333, metalness: 0.7 })
    );
    pole.position.set(x, 3.5, z);
    scene.add(pole);

    const bulb = new THREE.Mesh(new THREE.SphereGeometry(0.25), new THREE.MeshBasicMaterial({ color }));
    bulb.position.set(x, 7, z);
    scene.add(bulb);
  }
  const light = new THREE.PointLight(color, 1.8, 22);
  light.position.set(x, 6.8, z);
  scene.add(light);
  if (isOffice) officeLight = light;
}

addStreetLight(-10, 14, 0xffaa44);
addStreetLight(10, 14, 0xffaa44);
addStreetLight(0, -4, 0xddeeff, true);

function makeSignTexture(bg, fg, line1, line2) {
  const c = document.createElement('canvas');
  c.width = 512; c.height = 160;
  const ctx = c.getContext('2d');
  ctx.fillStyle = bg; ctx.fillRect(0, 0, 512, 160);
  ctx.strokeStyle = fg; ctx.lineWidth = 8; ctx.strokeRect(8, 8, 496, 144);
  ctx.fillStyle = fg; ctx.font = 'bold 38px Arial'; ctx.textAlign = 'center';
  ctx.fillText(line1, 256, 68);
  ctx.font = 'bold 24px Arial';
  ctx.fillText(line2, 256, 118);
  return new THREE.CanvasTexture(c);
}

// --- GROUND & INDIAN ROAD ---
const ground = new THREE.Mesh(new THREE.PlaneGeometry(140, 140), new THREE.MeshStandardMaterial({ color: 0x2b2620, roughness: 0.95 }));
ground.rotation.x = -Math.PI / 2;
scene.add(ground);

const road = new THREE.Mesh(new THREE.PlaneGeometry(12, 140), new THREE.MeshStandardMaterial({ color: 0x1e2024, roughness: 0.9 }));
road.rotation.x = -Math.PI / 2; road.position.set(0, 0.02, 22); road.rotation.z = Math.PI / 2;
scene.add(road);

for (let x = -50; x <= 50; x += 6) {
  const stripe = new THREE.Mesh(new THREE.PlaneGeometry(3, 0.25), new THREE.MeshBasicMaterial({ color: 0xf2c438 }));
  stripe.rotation.x = -Math.PI / 2; stripe.position.set(x, 0.03, 22);
  scene.add(stripe);
}

// --- CALL CENTRE BUILDING ---
const buildingGroup = new THREE.Group();
scene.add(buildingGroup);
const wallMat = new THREE.MeshStandardMaterial({ color: 0xd8c690, roughness: 0.85 });
const trimMat = new THREE.MeshStandardMaterial({ color: 0x224b7a, roughness: 0.7 });

const backWall = new THREE.Mesh(new THREE.BoxGeometry(18, 7, 0.5), wallMat); backWall.position.set(0, 3.5, -12); buildingGroup.add(backWall);
const leftWall = new THREE.Mesh(new THREE.BoxGeometry(0.5, 7, 14), wallMat); leftWall.position.set(-9, 3.5, -5); buildingGroup.add(leftWall);
const rightWall = new THREE.Mesh(new THREE.BoxGeometry(0.5, 7, 14), wallMat); rightWall.position.set(9, 3.5, -5); buildingGroup.add(rightWall);
const frontLeft = new THREE.Mesh(new THREE.BoxGeometry(7, 7, 0.5), wallMat); frontLeft.position.set(-5.5, 3.5, 2); buildingGroup.add(frontLeft);
const frontRight = new THREE.Mesh(new THREE.BoxGeometry(7, 7, 0.5), wallMat); frontRight.position.set(5.5, 3.5, 2); buildingGroup.add(frontRight);
const frontTop = new THREE.Mesh(new THREE.BoxGeometry(4, 3, 0.5), wallMat); frontTop.position.set(0, 5.5, 2); buildingGroup.add(frontTop);
const roof = new THREE.Mesh(new THREE.BoxGeometry(19, 0.5, 15), trimMat); roof.position.set(0, 7.2, -5); buildingGroup.add(roof);

const tank = new THREE.Mesh(new THREE.CylinderGeometry(1.1, 1.1, 2.2, 16), new THREE.MeshStandardMaterial({ color: 0x111111 }));
tank.position.set(-5, 8.5, -7); buildingGroup.add(tank);

const dish = new THREE.Mesh(new THREE.SphereGeometry(0.9, 16, 8, 0, Math.PI * 2, 0, Math.PI / 2), new THREE.MeshStandardMaterial({ color: 0xeeeeee, side: THREE.DoubleSide }));
dish.rotation.x = Math.PI / 1.4; dish.position.set(5, 8.2, -3); buildingGroup.add(dish);

const signBoard = new THREE.Mesh(new THREE.BoxGeometry(10, 2.4, 0.3), new THREE.MeshStandardMaterial({ map: makeSignTexture('#102a4c', '#f2c438', 'HAMARA CALL CENTRE', '24x7 DOMESTIC & INTERNATIONAL BPO') }));
signBoard.position.set(0, 5.6, 2.4); buildingGroup.add(signBoard);

// Paan Stains
const stainMat = new THREE.MeshBasicMaterial({ color: 0x6e140e });
[[-6.5, 1.1, 2.27], [6.8, 0.9, 2.27], [-8.7, 1.2, 5]].forEach(p => {
  const stain = new THREE.Mesh(new THREE.CircleGeometry(0.45, 8), stainMat);
  stain.position.set(...p); if (p[0] === -8.7) stain.rotation.y = Math.PI / 2;
  buildingGroup.add(stain);
});

// --- GATE ---
const compoundWallL = new THREE.Mesh(new THREE.BoxGeometry(8, 2.6, 0.4), wallMat); compoundWallL.position.set(-6.5, 1.3, 10); scene.add(compoundWallL);
const compoundWallR = new THREE.Mesh(new THREE.BoxGeometry(8, 2.6, 0.4), wallMat); compoundWallR.position.set(6.5, 1.3, 10); scene.add(compoundWallR);

const gatePivot = new THREE.Group(); gatePivot.position.set(-2.4, 0, 10); scene.add(gatePivot);
const gateMesh = new THREE.Mesh(new THREE.BoxGeometry(4.8, 2.5, 0.15), new THREE.MeshStandardMaterial({ color: 0x1d4e89, metalness: 0.6 }));
gateMesh.position.set(2.4, 1.25, 0); gatePivot.add(gateMesh);
let gateOpen = false;

// --- KACHRA & CHAI TAPRI ---
function createGarbagePile(x, z) {
  const g = new THREE.Group(); g.position.set(x, 0, z);
  const mound = new THREE.Mesh(new THREE.ConeGeometry(1.8, 0.9, 9), new THREE.MeshStandardMaterial({ color: 0x4a4235, roughness: 1 }));
  mound.position.y = 0.4; g.add(mound);
  const bagColors = [0x141414, 0x1e4d7a, 0x5c5346, 0x8c3b2b];
  for (let i = 0; i < 12; i++) {
    const bag = new THREE.Mesh(new THREE.DodecahedronGeometry(0.25 + Math.random() * 0.25, 1), new THREE.MeshStandardMaterial({ color: bagColors[i % bagColors.length] }));
    bag.position.set((Math.random() - 0.5) * 2.6, 0.25 + Math.random() * 0.4, (Math.random() - 0.5) * 2.6);
    g.add(bag);
  }
  scene.add(g);
}
createGarbagePile(-8.5, 13); createGarbagePile(9.2, 12.5);

const dustbin = new THREE.Mesh(new THREE.CylinderGeometry(0.65, 0.55, 1.4, 12), new THREE.MeshStandardMaterial({ color: 0x1f7a3e }));
dustbin.position.set(-6.2, 0.7, 12.2); scene.add(dustbin);

const tapri = new THREE.Group(); tapri.position.set(8.5, 0, 15.5); scene.add(tapri);
const counter = new THREE.Mesh(new THREE.BoxGeometry(2.6, 1.1, 1.2), new THREE.MeshStandardMaterial({ color: 0x6e472b }));
counter.position.y = 0.55; tapri.add(counter);
const tapriBoard = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.7, 0.1), new THREE.MeshStandardMaterial({ map: makeSignTexture('#f2c438', '#8a1c14', 'RAJU CHAI TAPRI', 'GARAM CHAI • BUN MASKA') }));
tapriBoard.position.set(0, 2.3, 0); tapri.add(tapriBoard);

// --- OFFICE DESKS ---
function createWorkstation(x, z) {
  const desk = new THREE.Mesh(new THREE.BoxGeometry(2.4, 0.9, 1.2), new THREE.MeshStandardMaterial({ color: 0x5c4028 }));
  desk.position.set(x, 0.45, z); scene.add(desk);
  const monitor = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.65, 0.12), new THREE.MeshStandardMaterial({ color: 0x111111, emissive: 0x113355 }));
  monitor.position.set(x, 1.25, z - 0.2); scene.add(monitor);
}
createWorkstation(-4.5, -3); createWorkstation(4.5, -3);
createWorkstation(-4.5, -7); createWorkstation(4.5, -7);

// --- CHARACTERS ---
function createPerson(x, z, shirtColor, pantColor, hasCap = false) {
  const p = new THREE.Group(); p.position.set(x, 0, z);
  const legs = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.95, 0.35), new THREE.MeshStandardMaterial({ color: pantColor })); legs.position.y = 0.47; p.add(legs);
  const torso = new THREE.Mesh(new THREE.BoxGeometry(0.65, 0.95, 0.4), new THREE.MeshStandardMaterial({ color: shirtColor })); torso.position.y = 1.42; p.add(torso);
  const head = new THREE.Mesh(new THREE.SphereGeometry(0.28, 12, 12), new THREE.MeshStandardMaterial({ color: 0xc68652 })); head.position.y = 2.18; p.add(head);
  if (hasCap) {
    const cap = new THREE.Mesh(new THREE.CylinderGeometry(0.3, 0.3, 0.15, 12), new THREE.MeshStandardMaterial({ color: 0x2b3a2e }));
    cap.position.y = 2.42; p.add(cap);
  }
  scene.add(p);
  return p;
}

const ramuNPC = createPerson(-3.6, 8.5, 0x8b7d5b, 0x5c523a, true);
const dilipNPC = createPerson(0, -9.5, 0xffffff, 0x1a2233, false);

// --- GAME STATE (DAYS 1, 2, 3) ---
const player = { x: 0, y: 1.75, z: 19, yaw: 0, vy: 0, onGround: true };
let currentDay = 1;
let stage = 0; // Progress within each day
let dialogOpen = false;
let pendingNextDay = null;
let gameEnded = false;

function showDayBanner(dayNum, subText, callback) {
  const dc = document.getElementById('dayCard');
  document.getElementById('dayTitle').textContent = `DAY ${dayNum}`;
  document.getElementById('daySub').textContent = subText;
  dc.style.display = 'flex';
  setTimeout(() => {
    dc.style.display = 'none';
    if (callback) callback();
  }, 2200);
}

function setupDay(day) {
  currentDay = day;
  stage = 0;
  player.x = 0; player.z = 19; player.yaw = 0;
  gateOpen = false;
  document.getElementById('gateBtn').textContent = 'OPEN GATE';
  document.getElementById('dayBadge').textContent = `DAY ${day}`;

  if (day === 1) {
    fog.color.setHex(0x090d16); scene.background.setHex(0x090d16);
    officeLight.color.setHex(0xddeeff); officeLight.intensity = 1.8;
    ramuNPC.visible = true; dilipNPC.visible = true;
    document.getElementById('objective').textContent = 'Gate kholo → Ramu guard se milo';
  } else if (day === 2) {
    // Day 2: Power cut, red emergency light, Ramu missing
    fog.color.setHex(0x14080a); scene.background.setHex(0x14080a);
    officeLight.color.setHex(0xff2222); officeLight.intensity = 1.3;
    ramuNPC.visible = false; // Ramu disappeared!
    dilipNPC.visible = true;
    document.getElementById('objective').textContent = 'Ramu gayab hai! Andar Dilip Sir ke paas jao';
  } else if (day === 3) {
    // Day 3: Blood red fog, Dilip Sir gone, ghost voicemail & escape
    fog.color.setHex(0x240406); scene.background.setHex(0x240406);
    fog.density = 0.038;
    officeLight.color.setHex(0xff0000); officeLight.intensity = 2.2;
    ramuNPC.visible = false;
    dilipNPC.visible = false;
    document.getElementById('objective').textContent = 'Koi nahi hai... Apni Desk (-4.5, -3) par call suno!';
  }
}

// --- CONTROLS ---
const keys = {};
window.addEventListener('keydown', e => {
  keys[e.code] = true;
  if (e.code === 'KeyE') triggerInteract();
  if (e.code === 'Space' && player.onGround) { player.vy = 0.16; player.onGround = false; }
});
window.addEventListener('keyup', e => keys[e.code] = false);

let joyX = 0, joyY = 0;
const pad = document.getElementById('pad');
const knob = document.getElementById('stickKnob');

pad.addEventListener('touchmove', e => {
  e.preventDefault();
  const rect = pad.getBoundingClientRect();
  const t = e.touches[0];
  const dx = t.clientX - (rect.left + rect.width / 2);
  const dy = t.clientY - (rect.top + rect.height / 2);
  const dist = Math.min(40, Math.hypot(dx, dy));
  const ang = Math.atan2(dy, dx);
  joyX = (Math.cos(ang) * dist) / 40;
  joyY = (Math.sin(ang) * dist) / 40;
  knob.style.transform = `translate(calc(-50% + ${joyX * 34}px), calc(-50% + ${joyY * 34}px))`;
}, { passive: false });

pad.addEventListener('touchend', () => { joyX = 0; joyY = 0; knob.style.transform = 'translate(-50%, -50%)'; });

let lastLookX = null;
const lookZone = document.getElementById('lookZone');
lookZone.addEventListener('touchstart', e => { lastLookX = e.touches[0].clientX; });
lookZone.addEventListener('touchmove', e => {
  if (lastLookX !== null) {
    player.yaw -= (e.touches[0].clientX - lastLookX) * 0.006;
    lastLookX = e.touches[0].clientX;
  }
});
lookZone.addEventListener('touchend', () => { lastLookX = null; });

let mouseDown = false;
window.addEventListener('mousedown', () => mouseDown = true);
window.addEventListener('mouseup', () => mouseDown = false);
window.addEventListener('mousemove', e => { if (mouseDown && !dialogOpen) player.yaw -= e.movementX * 0.004; });

function showDialog(who, text, nextDay = null) {
  dialogOpen = true;
  pendingNextDay = nextDay;
  document.getElementById('who').textContent = who;
  document.getElementById('words').textContent = text;
  document.getElementById('dialog').style.display = 'block';
}

document.getElementById('closeDialog').onclick = () => {
  document.getElementById('dialog').style.display = 'none';
  dialogOpen = false;
  if (pendingNextDay) {
    const next = pendingNextDay;
    pendingNextDay = null;
    if (next === 'END') {
      gameEnded = true;
      document.getElementById('overlay').style.display = 'flex';
      document.querySelector('#overlay h1').textContent = 'SURVIVED ALL 3 NIGHTS!';
      document.querySelector('#overlay p').textContent = 'Tumne Hamara Call Centre ka raaz jaan liya aur zinda bach nikle!';
      document.getElementById('start').textContent = 'PLAY AGAIN (DAY 1)';
    } else {
      const subs = { 2: 'DOOSRI RAAT — BIJLI GUL (01:15 AM)', 3: 'TEESRI RAAT — AAKHRI SHIFT (03:00 AM)' };
      showDayBanner(next, subs[next], () => setupDay(next));
    }
  }
};

document.getElementById('gateBtn').onclick = () => {
  gateOpen = !gateOpen;
  document.getElementById('gateBtn').textContent = gateOpen ? 'CLOSE GATE' : 'OPEN GATE';
};
document.getElementById('jump').onclick = () => { if (player.onGround) { player.vy = 0.16; player.onGround = false; } };
document.getElementById('interact').onclick = triggerInteract;

// --- INTERACTION LOGIC FOR ALL 3 DAYS ---
function triggerInteract() {
  if (dialogOpen) return;

  const nearGate = Math.hypot(player.x - 0, player.z - 10) < 4.5;
  const nearRamu = ramuNPC.visible && Math.hypot(player.x - ramuNPC.position.x, player.z - ramuNPC.position.z) < 3.5;
  const nearDilip = dilipNPC.visible && Math.hypot(player.x - dilipNPC.position.x, player.z - dilipNPC.position.z) < 3.8;
  const nearDesk = Math.hypot(player.x - (-4.5), player.z - (-3)) < 3.0;

  // DAY 3 ESCAPE CHECK AT GATE
  if (currentDay === 3 && stage === 1 && nearGate) {
    showDialog('SHAURYA (ESCAPE)', 'Gate khula! Tum bhaag kar sadak par aa gaye... Peeche dekha toh Call Centre ki building poori andhere mein doob chuki thi!', 'END');
    return;
  }

  if (nearGate) {
    gateOpen = !gateOpen;
    document.getElementById('gateBtn').textContent = gateOpen ? 'CLOSE GATE' : 'OPEN GATE';
    return;
  }

  // --- DAY 1 ---
  if (currentDay === 1) {
    if (nearRamu) {
      showDialog('RAMU GUARD', 'Arre Shaurya bhai, aa gaye? Bahar kachra zyada faila hai, jaldi andar jao. Dilip Sir cabin mein hain—par raat 2 baje ke baad anjaan call mat uthana!');
      document.getElementById('objective').textContent = 'Andar jao → Dilip Sir se milo';
      stage = 1;
    } else if (nearDilip) {
      showDialog('DILIP SIR (MANAGER)', 'Welcome Shaurya! Samne wali desk par baitho aur shift shuru karo. Yahan sirf customer ki sunni hai.');
      document.getElementById('objective').textContent = 'Apni Computer Desk (-4.5, -3) par E dabao';
      stage = 2;
    } else if (nearDesk && stage >= 2) {
      showDialog('UNKNOWN CALLER (02:14 AM)', '"Hello Shaurya... Tum jis chair par baithe ho, kal wahan koi aur baitha tha..." [LINE DISCONNECTED]', 2);
    }
  }

  // --- DAY 2 ---
  else if (currentDay === 2) {
    if (nearDilip) {
      showDialog('DILIP SIR (NERVOUS)', 'Ramu chhutti par gaya hai... aaj main generator chalu nahi kar paaya. Tum bas desk par jaakar pending calls nipatao!');
      document.getElementById('objective').textContent = 'Red light mein apni Desk (-4.5, -3) par jao';
      stage = 1;
    } else if (nearDesk && stage >= 1) {
      showDialog('VOICEMAIL #09', '"Dilip Sir jhooth bol rahe hain! Yeh call centre 2018 mein band ho chuka hai... Kal raat mat aana!"', 3);
    }
  }

  // --- DAY 3 ---
  else if (currentDay === 3) {
    if (nearDesk && stage === 0) {
      stage = 1;
      gateOpen = false;
      document.getElementById('gateBtn').textContent = 'OPEN GATE';
      showDialog('SYSTEM ALERT [03:00 AM]', 'SCREEN PAR LIKHA HAI: "AB TUM BHI YAHIN KAAM KAROGE..." Darwaze band ho rahe hain—JALDI MAIN GATE SE BHAAGO!');
      document.getElementById('objective').textContent = 'BHAAGO! Main Gate (z = 10) par jaakar E dabao!';
    }
  }
}

document.getElementById('start').onclick = async () => {
  await lockLandscape();
  document.getElementById('overlay').style.display = 'none';
  gameEnded = false;
  showDayBanner(1, 'PEHLI RAAT — 11:30 PM', () => setupDay(1));
};

// --- MAIN LOOP ---
function animate() {
  requestAnimationFrame(animate);

  const targetRot = gateOpen ? -Math.PI / 2 : 0;
  gatePivot.rotation.y += (targetRot - gatePivot.rotation.y) * 0.1;

  if (!dialogOpen && !gameEnded) {
    let forward = 0, strafe = 0;
    if (keys['KeyW'] || keys['ArrowUp']) forward += 1;
    if (keys['KeyS'] || keys['ArrowDown']) forward -= 1;
    if (keys['KeyA'] || keys['ArrowLeft']) strafe -= 1;
    if (keys['KeyD'] || keys['ArrowRight']) strafe += 1;

    forward -= joyY; strafe += joyX;

    const speed = (currentDay === 3 && stage === 1) ? 0.14 : 0.11; // Faster run during Day 3 escape
    const sin = Math.sin(player.yaw), cos = Math.cos(player.yaw);

    player.x += (-sin * forward + cos * strafe) * speed;
    player.z += (-cos * forward - sin * strafe) * speed;

    player.y += player.vy;
    if (player.y > 1.75) player.vy -= 0.008;
    else { player.y = 1.75; player.vy = 0; player.onGround = true; }
  }

  camera.position.set(player.x, player.y, player.z);
  camera.rotation.order = 'YXZ';
  camera.rotation.y = player.yaw;

  const prompt = document.getElementById('prompt');
  const nearRamu = ramuNPC.visible && Math.hypot(player.x - ramuNPC.position.x, player.z - ramuNPC.position.z) < 3.5;
  const nearDilip = dilipNPC.visible && Math.hypot(player.x - dilipNPC.position.x, player.z - dilipNPC.position.z) < 3.8;
  const nearGate = Math.hypot(player.x - 0, player.z - 10) < 4.5;
  const nearDesk = Math.hypot(player.x - (-4.5), player.z - (-3)) < 3.0;

  if (currentDay === 3 && stage === 1 && nearGate) { prompt.style.display = 'block'; prompt.textContent = 'E — GATE SE BHAAG NIKLO!'; }
  else if (nearRamu) { prompt.style.display = 'block'; prompt.textContent = 'E — RAMU GUARD SE BAAT KAREIN'; }
  else if (nearDilip) { prompt.style.display = 'block'; prompt.textContent = 'E — DILIP SIR SE BAAT KAREIN'; }
  else if (nearGate) { prompt.style.display = 'block'; prompt.textContent = gateOpen ? 'E — GATE BAND KAREIN' : 'E — GATE KHOLEIN'; }
  else if (nearDesk) { prompt.style.display = 'block'; prompt.textContent = 'E — COMPUTER CHECK KAREIN'; }
  else { prompt.style.display = 'none'; }

  renderer.render(scene, camera);
}

animate();
</script>
</body>
</html>
