<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Arrow Storm - Archery Game</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #071321;
  color: white;
  font-family: Arial, sans-serif;
  overflow: hidden;
}

#game {
  width: 100vw;
  height: 100vh;
  display: block;
  background: linear-gradient(#102d50, #071321);
}

.hud {
  position: absolute;
  top: 15px;
  left: 0;
  width: 100%;
  display: flex;
  justify-content: space-around;
  pointer-events: none;
  z-index: 2;
}

.stat {
  background: rgba(0,0,0,0.55);
  border: 1px solid #36d9ff;
  border-radius: 12px;
  padding: 12px 20px;
  box-shadow: 0 0 15px #008cff66;
  font-size: 17px;
}

#message {
  position: absolute;
  top: 40%;
  width: 100%;
  text-align: center;
  font-size: 30px;
  font-weight: bold;
  color: #fff;
  text-shadow: 0 0 15px #00c8ff;
  pointer-events: none;
}

#controls {
  position: absolute;
  bottom: 25px;
  left: 0;
  width: 100%;
  text-align: center;
}

button {
  background: linear-gradient(45deg,#0077ff,#00e5ff);
  border: none;
  border-radius: 30px;
  padding: 14px 35px;
  color: white;
  font-size: 18px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 0 20px #00aaff88;
}

button:active {
  transform: scale(.94);
}

#hint {
  color: #a8dfff;
  margin-top: 10px;
  font-size: 13px;
}

</style>
</head>

<body>

<canvas id="game"></canvas>

<div class="hud">
  <div class="stat">🏆 Score: <span id="score">0</span></div>
  <div class="stat">❤️ Lives: <span id="lives">3</span></div>
  <div class="stat">🔥 Level: <span id="level">1</span></div>
</div>

<div id="message">🏹 ARROW STORM</div>

<div id="controls">
  <button id="startBtn">START GAME</button>
  <div id="hint">Aim with your mouse or finger • Release to shoot</div>
</div>

<script>

// =================================
// ARROW STORM - PART 1
// GAME SETUP AND GRAPHICS
// =================================

const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let W, H;

function resize() {
  W = canvas.width = window.innerWidth;
  H = canvas.height = window.innerHeight;
}

window.addEventListener("resize", resize);
resize();

// GAME VARIABLES

let score = 0;
let lives = 3;
let level = 1;

let running = false;
let gameOver = false;

let arrows = [];
let targets = [];
let particles = [];

let aimX = W * 0.7;
let aimY = H * 0.5;

let shooting = false;
let lastShot = 0;

const bow = {
  x: 100,
  y: 0,
  angle: 0
};

// BACKGROUND STARS

let stars = [];

for (let i = 0; i < 100; i++) {
  stars.push({
    x: Math.random() * W,
    y: Math.random() * H,
    size: Math.random() * 2 + 0.5,
    speed: Math.random() * 0.5
  });
}

// DRAW BACKGROUND

function drawBackground() {
  let gradient = ctx.createLinearGradient(0,0,0,H);

  gradient.addColorStop(0,"#102d50");
  gradient.addColorStop(1,"#050b18");

  ctx.fillStyle = gradient;
  ctx.fillRect(0,0,W,H);

  stars.forEach(s => {
    s.x -= s.speed;

    if (s.x < 0) s.x = W;

    ctx.fillStyle = "#b9eaff";
    ctx.globalAlpha = 0.7;
    ctx.beginPath();
    ctx.arc(s.x,s.y,s.size,0,Math.PI*2);
    ctx.fill();
  });

  ctx.globalAlpha = 1;

  // Ground
  ctx.fillStyle = "#102c29";
  ctx.fillRect(0,H-45,W,45);

  ctx.fillStyle = "#1c6547";
  ctx.fillRect(0,H-45,W,5);
}

// DRAW BOW

function drawBow() {
  bow.y = H / 2;
  bow.angle = Math.atan2(aimY-bow.y,aimX-bow.x);

  ctx.save();
  ctx.translate(bow.x,bow.y);
  ctx.rotate(bow.angle);

  // Bow body
  ctx.strokeStyle = "#d58a39";
  ctx.lineWidth = 8;
  ctx.lineCap = "round";

  ctx.beginPath();
  ctx.arc(0,0,48,-Math.PI/2,Math.PI/2);
  ctx.stroke();

  // Bow string
  ctx.strokeStyle = "#e8f4ff";
  ctx.lineWidth = 2;

  ctx.beginPath();
  ctx.moveTo(0,-48);
  ctx.lineTo(0,48);
  ctx.stroke();

  // Handle
  ctx.fillStyle = "#ffcc66";
  ctx.fillRect(-7,-10,14,20);

  ctx.restore();
}

// DRAW ARROW

function drawArrow(x,y,angle) {
  ctx.save();
  ctx.translate(x,y);
  ctx.rotate(angle);

  // Arrow shaft
  ctx.strokeStyle = "#e6e6e6";
  ctx.lineWidth = 4;

  ctx.beginPath();
  ctx.moveTo(-35,0);
  ctx.lineTo(12,0);
  ctx.stroke();

  // Arrow head
  ctx.fillStyle = "#00e5ff";
  ctx.beginPath();
  ctx.moveTo(24,0);
  ctx.lineTo(9,-8);
  ctx.lineTo(9,8);
  ctx.closePath();
  ctx.fill();

  // Feathers
  ctx.fillStyle = "#ff3d72";
  ctx.beginPath();
  ctx.moveTo(-35,0);
  ctx.lineTo(-45,-8);
  ctx.lineTo(-25,0);
  ctx.lineTo(-45,8);
  ctx.closePath();
  ctx.fill();

  ctx.restore();
}

// DRAW TARGET

function drawTarget(t) {
  ctx.save();

  ctx.shadowBlur = 15;
  ctx.shadowColor = "#ff3355";

  const colors = ["#ff334d","#ffffff","#ffcc22","#ffffff"];

  for(let i=0;i<4;i++) {
    ctx.beginPath();
    ctx.arc(t.x,t.y,t.r-i*7,0,Math.PI*2);
    ctx.fillStyle = colors[i];
    ctx.fill();
  }

  ctx.shadowBlur = 0;
  ctx.fillStyle = "#222";
  ctx.beginPath();
  ctx.arc(t.x,t.y,4,0,Math.PI*2);
  ctx.fill();

  ctx.restore();
}

// PARTICLE EFFECT

function createParticles(x,y,color) {
  for(let i=0;i<18;i++) {
    particles.push({
      x:x,
      y:y,
      vx:(Math.random()-.5)*8,
      vy:(Math.random()-.5)*8,
      life:30,
      color:color
    });
  }
}

function drawParticles() {
  particles.forEach(p => {
    ctx.globalAlpha = p.life/30;
    ctx.fillStyle = p.color;
    ctx.beginPath();
    ctx.arc(p.x,p.y,3,0,Math.PI*2);
    ctx.fill();
  });

  ctx.globalAlpha = 1;
}

// =================================
// PART 2 CONTINUES HERE
// =================================
// =================================
// PART 2 - COMPLETE GAMEPLAY
// =================================

// CREATE TARGETS

function spawnTarget() {
  const r = 25 + Math.random() * 15;

  targets.push({
    x: W + 50,
    y: 90 + Math.random() * (H - 180),
    r: r,
    speed: 2 + level * 0.5,
    wave: Math.random() * 10
  });
}

// SHOOT ARROW

function shootArrow() {
  if (!running || gameOver) return;

  const now = Date.now();

  if (now - lastShot < 250) return;

  lastShot = now;

  const angle = Math.atan2(
    aimY - bow.y,
    aimX - bow.x
  );

  arrows.push({
    x: bow.x + Math.cos(angle) * 45,
    y: bow.y + Math.sin(angle) * 45,
    vx: Math.cos(angle) * 13,
    vy: Math.sin(angle) * 13,
    angle: angle
  });

  createParticles(bow.x, bow.y, "#00e5ff");
}

// UPDATE ARROWS

function updateArrows() {
  arrows.forEach(a => {
    a.x += a.vx;
    a.y += a.vy;
  });

  arrows = arrows.filter(a =>
    a.x < W + 100 &&
    a.x > -100 &&
    a.y < H + 100 &&
    a.y > -100
  );
}

// UPDATE TARGETS

function updateTargets() {
  targets.forEach(t => {
    t.x -= t.speed;
    t.y += Math.sin(Date.now()/300 + t.wave) * 1.5;

    // Hit detection
    arrows.forEach(a => {
      const dx = a.x - t.x;
      const dy = a.y - t.y;

      if (Math.sqrt(dx*dx + dy*dy) < t.r) {
        t.hit = true;
        a.x = -1000;

        score += 10;
        createParticles(t.x,t.y,"#ffcc22");

        document.getElementById("score").textContent = score;

        level = Math.floor(score / 100) + 1;
        document.getElementById("level").textContent = level;
      }
    });

    // Target escapes
    if (t.x < -t.r && !t.hit && !gameOver) {
      t.hit = true;
      lives--;

      document.getElementById("lives").textContent = lives;

      if (lives <= 0) {
        endGame();
      }
    }
  });

  targets = targets.filter(t => !t.hit);
}

// UPDATE PARTICLES

function updateParticles() {
  particles.forEach(p => {
    p.x += p.vx;
    p.y += p.vy;
    p.life--;
  });

  particles = particles.filter(p => p.life > 0);
}

// GAME OVER

function endGame() {
  running = false;
  gameOver = true;

  document.getElementById("message").innerHTML =
    "💀 GAME OVER<br><br>🏆 Final Score: " + score;

  document.getElementById("startBtn").textContent = "PLAY AGAIN";
  document.getElementById("controls").style.display = "block";
}

// START GAME

function startGame() {
  score = 0;
  lives = 3;
  level = 1;

  arrows = [];
  targets = [];
  particles = [];

  running = true;
  gameOver = false;

  document.getElementById("score").textContent = score;
  document.getElementById("lives").textContent = lives;
  document.getElementById("level").textContent = level;

  document.getElementById("message").innerHTML = "";
  document.getElementById("controls").style.display = "none";

  lastSpawn = Date.now();

  gameLoop();
}

// TARGET SPAWN TIMER

let lastSpawn = 0;

// GAME LOOP

function gameLoop() {
  if (!running) return;

  drawBackground();

  // Spawn targets
  const spawnDelay = Math.max(450, 1500 - level * 100);

  if (Date.now() - lastSpawn > spawnDelay) {
    spawnTarget();
    lastSpawn = Date.now();
  }

  updateArrows();
  updateTargets();
  updateParticles();

  // Draw targets
  targets.forEach(drawTarget);

  // Draw arrows
  arrows.forEach(a => {
    drawArrow(a.x,a.y,a.angle);
  });

  drawParticles();
  drawBow();

  requestAnimationFrame(gameLoop);
}

// AIM CONTROLS

function updateAim(e) {
  const rect = canvas.getBoundingClientRect();

  aimX = e.clientX - rect.left;
  aimY = e.clientY - rect.top;
}

canvas.addEventListener("pointermove", updateAim);

canvas.addEventListener("pointerdown", e => {
  updateAim(e);
  shooting = true;
  shootArrow();
});

canvas.addEventListener("pointerup", () => {
  shooting = false;
});

canvas.addEventListener("pointercancel", () => {
  shooting = false;
});

// KEYBOARD CONTROLS

window.addEventListener("keydown", e => {
  if (e.code === "Space") {
    shootArrow();
  }
});

// BUTTON

document.getElementById("startBtn").addEventListener("click", () => {
  startGame();
});

// INITIAL SCREEN

drawBackground();
drawBow();

</script>
</body>
</html>