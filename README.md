<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Budgie World 3D</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  overflow: hidden;
  font-family: Tahoma, Arial;
  background: #b9d8e8;
}

#game {
  width: 100%;
  height: 100vh;
}

canvas {
  display: block;
  width: 100%;
  height: 100%;
  touch-action: none;
}

#top {
  position: fixed;
  top: 10px;
  right: 10px;
  left: 10px;
  display: flex;
  justify-content: space-between;
}

.badge {
  background: #ffffffdf;
  color: #183346;
  border-radius: 12px;
  padding: 10px;
  font-size: 13px;
}

#joy {
  position: fixed;
  left: 20px;
  bottom: 25px;
  width: 115px;
  height: 115px;
  border-radius: 50%;
  background: #ffffff55;
  border: 2px solid white;
}

#knob {
  position: absolute;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: white;
  left: 32px;
  top: 32px;
}

#actions {
  position: fixed;
  right: 12px;
  bottom: 15px;
}

button {
  border: 0;
  border-radius: 12px;
  padding: 12px;
  background: white;
  font-weight: bold;
}
</style>
</head>

<body>

<div id="game"></div>

<div id="top">
  <div class="badge">🦜 Budgie World 3D</div>
  <div class="badge">دنیای مرغ عشق‌ها</div>
</div>

<div id="joy">
  <div id="knob"></div>
</div>

<div id="actions">
  <button id="resetBtn">بازگشت</button>
</div>

<script type="module">

import * as THREE from
'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';

const root = document.getElementById("game");

const scene = new THREE.Scene();
scene.background = new THREE.Color(0xb9d8e8);

const camera = new THREE.PerspectiveCamera(
  58,
  innerWidth / innerHeight,
  0.1,
  100
);

const renderer = new THREE.WebGLRenderer({
  antialias: true
});

renderer.setPixelRatio(
  Math.min(devicePixelRatio, 1.5)
);

renderer.setSize(innerWidth, innerHeight);
root.appendChild(renderer.domElement);

scene.add(
  new THREE.HemisphereLight(
    0xeaf7ff,
    0x75805c,
    2
  )
);

const sun = new THREE.DirectionalLight(
  0xfff2d5,
  2.4
);

sun.position.set(-5, 10, 7);
scene.add(sun);

const material = color =>
  new THREE.MeshStandardMaterial({
    color: color,
    roughness: 0.8
  });

const green = material(0x35a85b);
const greenLight = material(0x7acb64);
const blue = material(0x1767c5);
const blueLight = material(0x4b91e8);
const wood = material(0x9a6639);
const metal = material(0x87969b);
const white = material(0xf4f3e8);

const floor = new THREE.Mesh(
  new THREE.PlaneGeometry(60, 60),
  material(0x8dbb75)
);

floor.rotation.x = -Math.PI / 2;
scene.add(floor);

const grid = new THREE.GridHelper(
  40,
  40,
  0x719b65,
  0x9bc18b
);

grid.position.y = 0.01;
scene.add(grid);

function box(parent, w, h, d, mat, x, y, z) {
  const mesh = new THREE.Mesh(
    new THREE.BoxGeometry(w, h, d),
    mat
  );

  mesh.position.set(x, y, z);
  parent.add(mesh);

  return mesh;
}

function sphere(
  parent,
  r,
  mat,
  x,
  y,
  z,
  sx = 1,
  sy = 1,
  sz = 1
) {
  const mesh = new THREE.Mesh(
    new THREE.SphereGeometry(r, 20, 16),
    mat
  );

  mesh.position.set(x, y, z);
  mesh.scale.set(sx, sy, sz);
  parent.add(mesh);

  return mesh;
}
function makeCage(x, z, label) {
  const cage = new THREE.Group();
  cage.position.set(x, 0, z);
  scene.add(cage);

  box(cage, 3.8, .14, 2.5, wood, 0, .4, 0);
  box(cage, 3.8, .1, 2.5, wood, 0, 2.75, 0);

  for (const xx of [-1.8, 1.8]) {
    for (const zz of [-1.15, 1.15]) {
      box(cage, .09, 2.35, .09, metal, xx, 1.55, zz);
    }
  }

  for (let i = 0; i < 13; i++) {
    const xx = -1.65 + i * .275;
    box(cage, .035, 2.25, .035, metal, xx, 1.55, -1.15);
    box(cage, .035, 2.25, .035, metal, xx, 1.55, 1.15);
  }

  for (let i = 0; i < 9; i++) {
    const zz = -1.05 + i * .2625;
    box(cage, .035, 2.25, .035, metal, -1.8, 1.55, zz);
    box(cage, .035, 2.25, .035, metal, 1.8, 1.55, zz);
  }

  const perch = new THREE.Mesh(
    new THREE.CylinderGeometry(.055, .055, 2.7, 12),
    wood
  );

  perch.rotation.z = Math.PI / 2;
  perch.position.set(0, 1.05, 0);
  cage.add(perch);

  return cage;
}

makeCage(-3, 0, "جفت سبز");
makeCage(3, 0, "جفت آبی");

const birds = [];

function makeBird(x, z, color, belly, name, sex) {
  const bird = new THREE.Group();
  bird.position.set(x, 1.18, z);
  scene.add(bird);

  sphere(bird, .37, belly, 0, 0, 0, .78, 1.18, .72);
  sphere(bird, .245, color, 0, .39, 0, .95, 1, .9);
  sphere(bird, .18, belly, 0, .48, .12, 1, 1, .75);

  const eye = material(0x20252b);

  sphere(bird, .075, eye, -.105, .47, .205);
  sphere(bird, .075, eye, .105, .47, .205);

  const beak = material(0xf2a34a);

  const nose = new THREE.Mesh(
    new THREE.ConeGeometry(.075, .14, 12),
    beak
  );

  nose.rotation.x = Math.PI / 2;
  nose.position.set(0, .37, .27);
  bird.add(nose);

  const wing1 = sphere(
    bird, .23, color, -.27, .03, 0, .5, 1.25, .65
  );

  const wing2 = sphere(
    bird, .23, color, .27, .03, 0, .5, 1.25, .65
  );

  wing1.rotation.z = -.22;
  wing2.rotation.z = .22;

  for (let i = 0; i < 3; i++) {
    const tail = box(
      bird, .055, .65, .045,
      color, (i - 1) * .075, -.48, -.28
    );

    tail.rotation.x = -.25;
  }

  bird.userData = {
    name,
    sex,
    baseY: 1.18,
    phase: Math.random() * 6.28,
    wing1,
    wing2
  };

  birds.push(bird);
  return bird;
}

// چهار مرغ عشق اولیه

makeBird(-3.55, 0, green, greenLight, "نر سبز", "نر");
makeBird(-2.45, 0, green, greenLight, "ماده سبز", "ماده");

makeBird(2.45, 0, blue, blueLight, "نر آبی تیره", "نر");
makeBird(3.55, 0, blue, blueLight, "ماده آبی تیره", "ماده");
// ساخت شخصیت انسانی
const player = new THREE.Group();
scene.add(player);
player.position.set(0, 0, 4);

const skin = material(0xd7a47b);
const shirt = material(0x356f9e);
const pants = material(0x35445d);
const shoes = material(0x242a31);

sphere(player, .19, skin, 0, 1.62, 0, 1, 1.1, 1);

box(player, .52, .62, .3, shirt, 0, 1.12, 0);

for (const side of [-1, 1]) {
  box(player, .18, .58, .2, pants, side * .14, .52, 0);

  box(player, .2, .12, .32, shoes, side * .14, .2, .05);

  const arm = box(
    player, .14, .56, .14,
    skin, side * .34, 1.12, 0
  );

  arm.rotation.z = side * .16;
}

// تنظیم دوربین
let yaw = 0;
const camDist = 8;

function updateCamera() {
  const target = player.position.clone();
  target.y += 1.1;

  camera.position.set(
    target.x + Math.sin(yaw) * camDist,
    target.y + 4,
    target.z + Math.cos(yaw) * camDist
  );

  camera.lookAt(target);
}

updateCamera();

// کنترل حرکت با دسته لمسی
const joy = document.getElementById("joy");
const knob = document.getElementById("knob");

let moveX = 0;
let moveZ = 0;
let joyOn = false;

function joyMove(e) {
  const rect = joy.getBoundingClientRect();

  const cx = rect.left + rect.width / 2;
  const cy = rect.top + rect.height / 2;

  let dx = e.clientX - cx;
  let dy = e.clientY - cy;

  const max = 38;
  const length = Math.hypot(dx, dy);

  if (length > max) {
    dx = dx / length * max;
    dy = dy / length * max;
  }

  knob.style.transform = `translate(${dx}px, ${dy}px)`;

  moveX = dx / max;
  moveZ = dy / max;
}

joy.addEventListener("pointerdown", e => {
  joyOn = true;
  joy.setPointerCapture(e.pointerId);
  joyMove(e);
});

joy.addEventListener("pointermove", e => {
  if (joyOn) joyMove(e);
});

function stopJoy() {
  joyOn = false;
  moveX = 0;
  moveZ = 0;
  knob.style.transform = "translate(0,0)";
}

joy.addEventListener("pointerup", stopJoy);
joy.addEventListener("pointercancel", stopJoy);

// چرخاندن دوربین با لمس صفحه
let dragging = false;
let lastX = 0;

renderer.domElement.addEventListener("pointerdown", e => {
  dragging = true;
  lastX = e.clientX;
});

renderer.domElement.addEventListener("pointermove", e => {
  if (!dragging) return;

  const dx = e.clientX - lastX;
  yaw -= dx * .006;
  lastX = e.clientX;

  updateCamera();
});

renderer.domElement.addEventListener("pointerup", () => {
  dragging = false;
});

renderer.domElement.addEventListener("pointercancel", () => {
  dragging = false;
});

// دکمه بازگشت
document.getElementById("resetBtn").onclick = () => {
  player.position.set(0, 0, 4);
  yaw = 0;
  updateCamera();
};
// کنترل حرکت با صفحه‌کلید
const keys = {};

addEventListener("keydown", e => {
  keys[e.key.toLowerCase()] = true;
});

addEventListener("keyup", e => {
  keys[e.key.toLowerCase()] = false;
});

// نمایش مشخصات پرنده با لمس
const raycaster = new THREE.Raycaster();
const pointer = new THREE.Vector2();

renderer.domElement.addEventListener("click", e => {
  pointer.x = (e.clientX / innerWidth) * 2 - 1;
  pointer.y = -(e.clientY / innerHeight) * 2 + 1;

  raycaster.setFromCamera(pointer, camera);

  const hits = raycaster.intersectObjects(birds, true);

  if (hits.length > 0) {
    let bird = hits[0].object;

    while (bird.parent && !bird.userData.name) {
      bird = bird.parent;
    }

    if (bird.userData.name) {
      alert(
        bird.userData.name +
        "\nجنسیت: " +
        bird.userData.sex
      );
    }
  }
});

// تنظیم اندازه صفحه
function resizeGame() {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
}

addEventListener("resize", resizeGame);

// اجرای انیمیشن بازی
const clock = new THREE.Clock();
let elapsed = 0;

function animate() {
  requestAnimationFrame(animate);

  const dt = Math.min(clock.getDelta(), 0.04);
  elapsed += dt;

  let mx = moveX;
  let mz = moveZ;

  if (keys["d"] || keys["arrowright"]) mx += 1;
  if (keys["a"] || keys["arrowleft"]) mx -= 1;
  if (keys["s"] || keys["arrowdown"]) mz += 1;
  if (keys["w"] || keys["arrowup"]) mz -= 1;

  const forward = new THREE.Vector3(
    -Math.sin(yaw), 0, -Math.cos(yaw)
  );

  const right = new THREE.Vector3(
    Math.cos(yaw), 0, -Math.sin(yaw)
  );

  const direction = forward
    .multiplyScalar(-mz)
    .add(right.multiplyScalar(mx));

  if (direction.length() > 1) {
    direction.normalize();
  }

  player.position.addScaledVector(
    direction,
    dt * 2.7
  );

  player.position.x = THREE.MathUtils.clamp(
    player.position.x, -7, 7
  );

  player.position.z = THREE.MathUtils.clamp(
    player.position.z, -5, 8
  );

  if (direction.lengthSq() > 0.01) {
    player.rotation.y = Math.atan2(
      direction.x,
      direction.z
    );
  }

  updateCamera();

  // حرکت پرنده‌ها
  birds.forEach(bird => {
    const phase = bird.userData.phase;

    bird.position.y =
      bird.userData.baseY +
      Math.sin(elapsed * 2 + phase) * 0.035;

    bird.rotation.y =
      Math.sin(elapsed * 0.7 + phase) * 0.12;

    bird.userData.wing1.rotation.z =
      -0.22 + Math.sin(elapsed * 5 + phase) * 0.04;

    bird.userData.wing2.rotation.z =
      0.22 - Math.sin(elapsed * 5 + phase) * 0.04;
  });

  renderer.render(scene, camera);
}

animate();

</script>
</body>
</html>
