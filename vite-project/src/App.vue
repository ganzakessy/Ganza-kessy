<template>
  <!-- START SCREEN -->
  <div v-if="state === 'start'" class="screen">
    <h1>Kessy Snake Game</h1>
    <p>Use Arrow Keys to Play</p>
    <button @click="startGame">Start Game</button>
  </div>

  <!-- GAME SCREEN -->
  <div v-else-if="state === 'play'" class="screen">
    <div class="hud">
      <p>Score: {{ score }}</p>
      <p>Time: {{ time }}</p>
    </div>

    <canvas ref="canvas"></canvas>
  </div>

  <!-- GAME OVER -->
  <div v-else class="screen">
    <h1>Game Over</h1>
    <p>Score: {{ score }}</p>
    <p>Time: {{ time }}</p>
    <button @click="restartGame">Restart</button>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";

/* ================= STATE ================= */
const canvas = ref(null);
let ctx;

const state = ref("start"); // start | play | over
const score = ref(0);
const time = ref(0);

/* ================= GAME DATA ================= */
const size = 500;

let snake;
let direction;
let food;

let loop;
let timer;

/* ================= INIT GAME ================= */
function initGame() {
  snake = [{ x: 200, y: 200 }];

  direction = { x: 1, y: 0 };

  food = spawnFood();

  score.value = 0;
  time.value = 0;
}

/* ================= START ================= */
function startGame() {
  state.value = "play";

  setTimeout(() => {
    const c = canvas.value;
    c.width = size;
    c.height = size;

    ctx = c.getContext("2d");

    initGame();

    startLoop();
    startTimer();
  }, 50);
}

/* ================= RESTART ================= */
function restartGame() {
  stopGame();
  startGame();
}

/* ================= STOP ================= */
function stopGame() {
  cancelAnimationFrame(loop);
  clearInterval(timer);
}

/* ================= TIMER ================= */
function startTimer() {
  clearInterval(timer);

  timer = setInterval(() => {
    if (state.value === "play") time.value++;
  }, 1000);
}

/* ================= LOOP ================= */
function startLoop() {
  function gameLoop() {
    update();
    draw();
    loop = requestAnimationFrame(gameLoop);
  }

  loop = requestAnimationFrame(gameLoop);
}

/* ================= UPDATE ================= */
function update() {
  const head = {
    x: snake[0].x + direction.x * 5,
    y: snake[0].y + direction.y * 5,
  };

  snake.unshift(head);

  // eat food
  const dx = head.x - food.x;
  const dy = head.y - food.y;

  if (Math.sqrt(dx * dx + dy * dy) < 10) {
    score.value++;
    food = spawnFood();
  } else {
    snake.pop();
  }

  // collision walls
  if (
    head.x < 0 ||
    head.y < 0 ||
    head.x > size ||
    head.y > size
  ) {
    gameOver();
  }
}

/* ================= GAME OVER ================= */
function gameOver() {
  state.value = "over";
  stopGame();
}

/* ================= FOOD ================= */
function spawnFood() {
  return {
    x: Math.random() * size,
    y: Math.random() * size,
  };
}

/* ================= DRAW ================= */
function draw() {
  if (!ctx) return;

  ctx.fillStyle = "black";
  ctx.fillRect(0, 0, size, size);

  // snake
  ctx.fillStyle = "lime";

  snake.forEach((s) => {
    ctx.fillRect(s.x, s.y, 10, 10);
  });

  // food
  ctx.fillStyle = "red";
  ctx.fillRect(food.x, food.y, 10, 10);
}

/* ================= CONTROLS ================= */
function handleKey(e) {
  if (state.value !== "play") return;

  if (e.key === "ArrowUp") direction = { x: 0, y: -1 };
  if (e.key === "ArrowDown") direction = { x: 0, y: 1 };
  if (e.key === "ArrowLeft") direction = { x: -1, y: 0 };
  if (e.key === "ArrowRight") direction = { x: 1, y: 0 };
}

window.addEventListener("keydown", handleKey);

/* ================= CLEANUP ================= */
onBeforeUnmount(() => {
  stopGame();
  window.removeEventListener("keydown", handleKey);
});
</script>

<style>
.screen {
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background: black;
  color: white;
}

canvas {
  border: 2px solid white;
}

button {
  padding: 10px 20px;
  cursor: pointer;
}
</style>