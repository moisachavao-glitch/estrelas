<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Galáxia Inteligente 🌌</title>
<style>
  html, body {
    margin: 0;
    height: 100%;
    background: radial-gradient(circle at center, #0a0f2c, #000);
    overflow: hidden;
    cursor: crosshair;
  }

  canvas {
    display: block;
  }

  #msg {
    position: absolute;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    font-family: 'Courier New', monospace;
    color: #7dd3fc;
    font-size: 1.1em;
    text-shadow: 0 0 8px #38bdf8;
    transition: opacity 0.6s ease;
    opacity: 0;
  }
</style>
</head>
<body>
<canvas id="galaxy"></canvas>
<div id="msg"></div>

<script>
  const canvas = document.getElementById('galaxy');
  const ctx = canvas.getContext('2d');
  const msg = document.getElementById('msg');

  let width, height;
  function resize() {
    width = canvas.width = window.innerWidth;
    height = canvas.height = window.innerHeight;
  }
  window.addEventListener('resize', resize);
  resize();

  // --- Criar estrelas inteligentes ---
  class Star {
    constructor() {
      this.reset();
    }
    reset() {
      this.x = Math.random() * width;
      this.y = Math.random() * height;
      this.size = Math.random() * 2 + 1;
      this.twinkle = Math.random() * 0.05 + 0.01;
      this.brightness = Math.random();
      this.message = Star.messages[Math.floor(Math.random() * Star.messages.length)];
    }
    draw() {
      this.brightness += this.twinkle;
      if (this.brightness > 1 || this.brightness < 0) this.twinkle *= -1;
      const glow = Math.floor(200 + 55 * this.brightness);
      ctx.fillStyle = `rgb(${glow}, ${glow}, 255)`;
      ctx.beginPath();
      ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
      ctx.fill();
    }
  }

  Star.messages = [
    "Eu sou uma estrela que lembra de você...",
    "O universo observa quem brilha de verdade.",
    "Cada linha de código é uma constelação nova.",
    "Você está viajando entre dimensões de criatividade.",
    "O silêncio das galáxias carrega segredos antigos.",
    "Nada é impossível para quem cria o próprio cosmos.",
    "O tempo é relativo, mas sua arte é eterna."
  ];

  const stars = Array.from({ length: 150 }, () => new Star());

  function animate() {
    ctx.fillStyle = "rgba(0, 0, 20, 0.3)";
    ctx.fillRect(0, 0, width, height);
    stars.forEach(s => s.draw());
    requestAnimationFrame(animate);
  }

  // Interação com o usuário
  canvas.addEventListener('click', e => {
    const mx = e.clientX, my = e.clientY;
    const nearStar = stars.find(s => Math.hypot(s.x - mx, s.y - my) < 20);
    if (nearStar) showMessage(nearStar.message);
  });

  function showMessage(text) {
    msg.textContent = text;
    msg.style.opacity = 1;
    setTimeout(() => (msg.style.opacity = 0), 4000);
  }

  animate();
</script>
</body>
</html>
