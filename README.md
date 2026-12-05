<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>Budgie World</title>

<style>
* {
  box-sizing: border-box;
  touch-action: none;
}

body {
  margin: 0;
  overflow: hidden;
  font-family: Tahoma, sans-serif;
  background: #b9d8c8;
}

canvas {
  display: block;
  width: 100vw;
  height: 100vh;
}

#top {
  position: absolute;
  top: 10px;
  left: 10px;
  right: 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  pointer-events: none;
}

.panel {
  background: #ffffffdf;
  padding: 10px 14px;
  border-radius: 14px;
  color: #174d38;
  font-size: 13px;
  box-shadow: 0 3px 10px #0002;
}

#info {
  position: absolute;
  top: 65px;
  left: 10px;
  background: #ffffffed;
  color: #174d38;
  padding: 12px;
  border-radius: 12px;
  display: none;
  max-width: 220px;
  font-size: 13px;
}

#controls {
  position: absolute;
  bottom: 25px;
  left: 20px;
  display: flex;
  align-items: center;
  gap: 15px;
}

#joystick {
  width: 115px;
  height: 115px;
  border-radius: 50%;
  background: #ffffff66;
  border: 3px solid #ffffffcc;
  position: relative;
}

#stick {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: #247eae;
  border: 3px solid white;
  position: absolute;
  left: 30px;
  top: 30px;
}

.btn {
  background: #176b48;
  color: white;
  border: 0;
  padding: 13px;
  border-radius: 12px;
  font-size: 14px;
}

#help {
  position: absolute;
  bottom: 12px;
  right: 12px;
  background: #ffffffdf;
  color: #174d38;
  border-radius: 12px;
  padding: 10px;
  font-size: 11px;
}
</style>
</head>

<body>

<canvas id="game"></canvas>

<div id="top">
  <div class="panel">🐦 Budgie World</div>
  <div class="panel">خانه مرغ‌عشق‌ها</div>
</div>

<div id="info"></div>

<div id="controls">
  <div id="joystick">
    <div id="stick"></div>
  </div>
  <button class="btn" onclick="resetPlayer()">بازگشت</button>
</div>

<div id="help">
  حرکت: دسته آبی<br>
  چرخش دوربین: کشیدن انگشت<br>
  دیدن پرنده: لمس پرنده
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let W, H;

function resize() {
  W = canvas.width = window.innerWidth * devicePixelRatio;
  H = canvas.height = window.innerHeight * devicePixelRatio;
  ctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);
  W = window.innerWidth;
  H = window.innerHeight;
}

window.addEventListener("resize", resize);
resize();

let player = {
  x: 0,
  z: 3,
  direction: 0
};

let cameraAngle = 0;
let moveX = 0;
let moveY = 0;
let frame = 0;

const birds = [
  {x:-2,z:-2,name:"آبی آسمانی",sex:"نر",age:"۶ ماه",type:"آبی با سر سفید"},
  {x: 2,z:-2,name:"آبی روشن",sex:"ماده",age:"۵ ماه",type:"آبی با سر سفید"},
  {x:-1,z:-5,name:"آبی برفی",sex:"نر",age:"۴ ماه",type:"آبی با سر سفید"},
  {x: 1,z:-5,name:"آبی صدفی",sex:"ماده",age:"۴ ماه",type:"آبی با سر سفید"}
];

function project(x,z,y=0) {
  let dx = x-player.x;
  let dz = z-player.z;

  let a = cameraAngle;
  let rx = dx*Math.cos(a)-dz*Math.sin(a);
  let rz = dx*Math.sin(a)+dz*Math.cos(a);

  let depth = rz+8;
  let scale = 300/(depth+4);

  return {
    x: W/2 + rx*scale,
    y: H/2 + 70 - y*scale - rz*8,
    scale: scale,
    depth: depth
  };
}

function drawFloor() {
  let p = project(0,0);

  let gradient = ctx.createLinearGradient(0,0,0,H);
  gradient.addColorStop(0,"#c9e8d3");
  gradient.addColorStop(1,"#86b78d");

  ctx.fillStyle = gradient;
  ctx.fillRect(0,0,W,H);

  for(let z=-12;z<=12;z++) {
    for(let x=-10;x<=10;x++) {
      let q = project(x,z);
      if(q.depth<0) continue;

      ctx.fillStyle = (x+z)%2===0 ? "#a4c99c" : "#b5d2a7";
      ctx.beginPath();
      ctx.ellipse(q.x,q.y+15*q.scale/50,
        30*q.scale/50,15*q.scale/50,0,0,Math.PI*2);
      ctx.fill();
    }
  }
}

function drawCage() {
  let points = [
    project(-4,-7),
    project(4,-7),
    project(4,1),
    project(-4,1)
  ];

  ctx.strokeStyle="#657e86";
  ctx.lineWidth=3;

  ctx.beginPath();
  points.forEach((p,i)=>{
    if(i===0) ctx.moveTo(p.x,p.y);
    else ctx.lineTo(p.x,p.y);
  });
  ctx.closePath();
  ctx.stroke();

  for(let x=-4;x<=4;x+=0.5) {
    let a=project(x,-7);
    let b=project(x,1);

    ctx.strokeStyle="#ffffff99";
    ctx.lineWidth=1;
    ctx.beginPath();
    ctx.moveTo(a.x,a.y);
    ctx.lineTo(b.x,b.y);
    ctx.stroke();
  }
}

function drawPerch(x,z) {
  let a=project(x-1,z,0.5);
  let b=project(x+1,z,0.5);

  ctx.strokeStyle="#795438";
  ctx.lineWidth=Math.max(3,5*a.scale/50);
  ctx.beginPath();
  ctx.moveTo(a.x,a.y);
  ctx.lineTo(b.x,b.y);
  ctx.stroke();
}

function drawBird(b) {
  let p=project(b.x,b.z,1);
  if(p.depth<0) return;

  let s=Math.max(0.35,p.scale/45);
  let bob=Math.sin(frame/18+b.x)*3*s;

  ctx.save();
  ctx.translate(p.x,p.y+bob);

  // سایه
  ctx.fillStyle="#0002";
  ctx.beginPath();
  ctx.ellipse(0,25*s,19*s,5*s,0,0,Math.PI*2);
  ctx.fill();

  // دم
  ctx.fillStyle="#2584c4";
  ctx.beginPath();
  ctx.moveTo(-10*s,8*s);
  ctx.lineTo(-27*s,32*s);
  ctx.lineTo(-5*s,15*s);
  ctx.fill();

  // بدن
  ctx.fillStyle="#2999dc";
  ctx.beginPath();
  ctx.ellipse(0,0,17*s,23*s,0,0,Math.PI*2);
  ctx.fill();

  // بال
  ctx.fillStyle="#1877b8";
  ctx.beginPath();
  ctx.ellipse(-7*s,3*s,9*s,16*s,-0.4,0,Math.PI*2);
  ctx.fill();

  // سر سفید
  ctx.fillStyle="#fffdf4";
  ctx.beginPath();
  ctx.arc(5*s,-19*s,13*s,0,Math.PI*2);
  ctx.fill();

  // چشم
  ctx.fillStyle="#171717";
  ctx.beginPath();
  ctx.arc(10*s,-20*s,2*s,0,Math.PI*2);
  ctx.fill();

  // نوک
  ctx.fillStyle="#e9a43c";
  ctx.beginPath();
  ctx.moveTo(17*s,-17*s);
  ctx.lineTo(23*s,-14*s);
  ctx.lineTo(17*s,-11*s);
  ctx.fill();

  // پاها
  ctx.strokeStyle="#db9b4b";
  ctx.lineWidth=2*s;
  ctx.beginPath();
  ctx.moveTo(-4*s,19*s);
  ctx.lineTo(-5*s,24*s);
  ctx.moveTo(5*s,19*s);
  ctx.lineTo(6*s,24*s);
  ctx.stroke();

  ctx.restore();

  b.screenX=p.x;
  b.screenY=p.y;
  b.screenSize=24*s;
}

function drawPlayer() {
  let p=project(0,0,0);

  ctx.save();
  ctx.translate(W/2,H/2+80);

  // سایه
  ctx.fillStyle="#0003";
  ctx.beginPath();
  ctx.ellipse(0,30,18,7,0,0,Math.PI*2);
  ctx.fill();

  // پاها
  ctx.strokeStyle="#263b59";
  ctx.lineWidth=8;
  ctx.beginPath();
  ctx.moveTo(-7,10);
  ctx.lineTo(-10,29);
  ctx.moveTo(7,10);
  ctx.lineTo(10,29);
  ctx.stroke();

  // بدن
  ctx.fillStyle="#2879a8";
  ctx.beginPath();
  ctx.roundRect(-14,-18,28,34,8);
  ctx.fill();

  // سر
  ctx.fillStyle="#e7b98e";
  ctx.beginPath();
  ctx.arc(0,-29,12,0,Math.PI*2);
  ctx.fill();

  // مو
  ctx.fillStyle="#49372b";
  ctx.beginPath();
  ctx.arc(0,-35,12,Math.PI,Math.PI*2);
  ctx.fill();

  // بازوها
  ctx.strokeStyle="#e7b98e";
  ctx.lineWidth=6;
  ctx.beginPath();
  ctx.moveTo(-12,-12);
  ctx.lineTo(-22,5);
  ctx.moveTo(12,-12);
  ctx.lineTo(22,5);
  ctx.stroke();

  ctx.restore();
}

function drawScene() {
  frame++;
  drawFloor();
  drawCage();
  drawPerch(-1,-3);
  drawPerch(1,-6);

  let sorted=[...birds].sort((a,b)=>b.z-a.z);
  sorted.forEach(drawBird);

  drawPlayer();
}

function update() {
  player.x += moveX*0.055;
  player.z += moveY*0.055;

  player.x=Math.max(-7,Math.min(7,player.x));
  player.z=Math.max(-8,Math.min(7,player.z));

  drawScene();
  requestAnimationFrame(update);
}

update();

function resetPlayer() {
  player.x=0;
  player.z=3;
  cameraAngle=0;
}

// کنترل دسته لمسی
const joystick=document.getElementById("joystick");
const stick=document.getElementById("stick");

let joystickActive=false;

function joystickMove(e) {
  let r=joystick.getBoundingClientRect();
  let x=e.clientX-r.left-r.width/2;
  let y=e.clientY-r.top-r.height/2;

  let max=32;
  let len=Math.sqrt(x*x+y*y);

  if(len>max) {
    x=x/len*max;
    y=y/len*max;
  }

  stick.style.left=(33+x)+"px";
  stick.style.top=(33+y)+"px";

  moveX=x/max;
  moveY=y/max;
}

joystick.addEventListener("pointerdown",e=>{
  joystickActive=true;
  joystick.setPointerCapture(e.pointerId);
  joystickMove(e);
});

joystick.addEventListener("pointermove",e=>{
  if(joystickActive) joystickMove(e);
});

function stopJoystick() {
  joystickActive=false;
  moveX=0;
  moveY=0;
  stick.style.left="30px";
  stick.style.top="30px";
}

joystick.addEventListener("pointerup",stopJoystick);
joystick.addEventListener("pointercancel",stopJoystick);

// چرخاندن دوربین
let rotating=false;
let lastX=0;

canvas.addEventListener("pointerdown",e=>{
  rotating=true;
  lastX=e.clientX;
});

canvas.addEventListener("pointermove",e=>{
  if(!rotating) return;

  let dx=e.clientX-lastX;
  cameraAngle+=dx*0.008;
  lastX=e.clientX;
});

canvas.addEventListener("pointerup",()=>{
  rotating=false;
});

canvas.addEventListener("pointercancel",()=>{
  rotating=false;
});

// انتخاب پرنده
canvas.addEventListener("click",e=>{
  let found=null;

  for(let b of birds) {
    let d=Math.hypot(
      e.clientX-b.screenX,
      e.clientY-b.screenY
    );

    if(d<(b.screenSize||20)+15) {
      found=b;
      break;
    }
  }

  let box=document.getElementById("info");

  if(found) {
    box.style.display="block";
    box.innerHTML=
      "<b>🐦 "+found.name+"</b><br><br>"+
      "جنسیت: "+found.sex+"<br>"+
      "سن: "+found.age+"<br>"+
      "نژاد: مرغ‌عشق استرالیایی<br>"+
      "رنگ: "+found.type;
  } else {
    box.style.display="none";
  }
});
</script>

</body>
</html>
