<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Can You Be My Valentine? 💖</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      height: 100vh;
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .card {
      background: white;
      width: 90%;
      max-width: 420px;
      border-radius: 24px;
      padding: 30px;
      text-align: center;
      box-shadow: 0 20px 40px rgba(0,0,0,0.15);
      position: relative;
      animation: popIn 0.8s ease;
    }

    @keyframes popIn {
      from { transform: scale(0.8); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }

    h1 { color: #ff4d6d; }
    p { color: #555; font-size: 15px; }

    .buttons {
      display: flex;
      gap: 15px;
      justify-content: center;
      margin-top: 20px;
    }

    button {
      border: none;
      padding: 12px 22px;
      border-radius: 30px;
      font-size: 16px;
      cursor: pointer;
      transition: all 0.3s ease;
    }

    #yesBtn { background: #ff4d6d; color: white; }
    #yesBtn:hover { transform: scale(1.1); }

    #noBtn { background: #f1f1f1; color: #555; position: relative; }

    .heart {
      position: absolute;
      animation: floatUp 4s linear infinite;
    }

    @keyframes floatUp {
      from { transform: translateY(0); opacity: 1; }
      to { transform: translateY(-600px); opacity: 0; }
    }

    .music-btn {
      margin-top: 15px;
      font-size: 13px;
      background: #ffe0e6;
      color: #ff4d6d;
    }

    .countdown {
      font-size: 13px;
      margin-top: 10px;
      color: #999;
    }
  </style>
</head>
<body>

  <div class="card" id="card">
    <h1>Hi Baby! </h1>
    <p>I made this little surprise just for you…</p>

    <h2>Will you be my Valentine? 🌹</h2>

    <div class="buttons">
      <button id="yesBtn">Yes 💖</button>
      <button id="noBtn">No 🙈</button>
    </div>

    <button class="music-btn" id="musicBtn">🎵 Play music</button>
    <div class="countdown" id="countdown"></div>
  </div>

  <audio id="bgMusic" loop>
    <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_3c3d7c54d5.mp3" type="audio/mpeg">
  </audio>

  <script>
    const noBtn = document.getElementById('noBtn');
    const yesBtn = document.getElementById('yesBtn');
    const card = document.getElementById('card');
    const music = document.getElementById('bgMusic');
    const musicBtn = document.getElementById('musicBtn');
    const countdownEl = document.getElementById('countdown');

    // No button runs away
    noBtn.addEventListener('mouseover', () => {
      const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);
      const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);
      noBtn.style.position = 'fixed';
      noBtn.style.left = x + 'px';
      noBtn.style.top = y + 'px';
    });

    // Music toggle
    let playing = false;
    musicBtn.addEventListener('click', () => {
      playing ? music.pause() : music.play();
      playing = !playing;
      musicBtn.textContent = playing ? '⏸ Pause music' : '🎵 Play music';
    });

    // Yes button celebration
    yesBtn.addEventListener('click', () => {
      noBtn.disabled = true;
      card.innerHTML = `
        <h1>YAYYY! </h1>
        <p>You chose me </p>
        <p>I promise to love you, choose you, and cherish you every single day. I love you so much, mahal ko.</p>
        <h3>Happy Valentine’s Day, Mahal🌹</h3>
      `;
      createHearts();
    });

    // Floating hearts
    function createHearts() {
      setInterval(() => {
        const heart = document.createElement('div');
        heart.classList.add('heart');
        heart.innerHTML = ['💖','💕','💗','💘'][Math.floor(Math.random()*4)];
        heart.style.left = Math.random() * window.innerWidth + 'px';
        heart.style.bottom = '0px';
        heart.style.fontSize = Math.random() * 20 + 10 + 'px';
        document.body.appendChild(heart);
        setTimeout(() => heart.remove(), 4000);
      }, 250);
    }

    // Countdown to Valentine's Day
    function updateCountdown() {
      const valentine = new Date('February 14, 2026 00:00:00').getTime();
      const now = new Date().getTime();
      const diff = valentine - now;
      if (diff > 0) {
        const days = Math.floor(diff / (1000 * 60 * 60 * 24));
        countdownEl.textContent = `${days} days until Valentine’s Day 💕`;
      }
    }

    updateCountdown();
  </script>

</body>
</html>
