<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Divisha ❤️</title>

<style>
* { box-sizing: border-box; font-family: 'Segoe UI', sans-serif; }

body {
  margin: 0; height: 100vh;
  background: linear-gradient(135deg, #ff4d6d, #ff8fab);
  display: flex; justify-content: center; align-items: center;
  overflow: hidden;
}

.card {
  background: white; padding: 22px; border-radius: 20px;
  text-align: center; width: 90%; max-width: 360px;
  box-shadow: 0 12px 30px rgba(0,0,0,.25);
  z-index: 2;
}

.card img {
  width: 100%; border-radius: 15px; margin-bottom: 15px;
}

h1 { color: #ff4d6d; margin-bottom: 10px; }
p { font-size: 16px; color: #444; margin-bottom: 22px; }

button {
  font-size: 18px; padding: 10px 22px;
  border-radius: 12px; border: none; cursor: pointer; margin: 10px;
}

#yes { background: #ff4d6d; color: white; }
#no  { background: #ccc; color: black; position: absolute; }

/* Floating hearts */
.heart {
  position: fixed; bottom: -20px; font-size: 22px;
  animation: floatUp 6s linear infinite; opacity: .85;
}
@keyframes floatUp {
  0% { transform: translateY(0); opacity: 1; }
  100% { transform: translateY(-110vh); opacity: 0; }
}

/* Proposal ring animation */
.ring {
  font-size: 64px; margin: 12px 0;
  animation: pop 1.2s ease forwards;
}
@keyframes pop {
  0% { transform: scale(.2); opacity: 0; }
  60% { transform: scale(1.15); opacity: 1; }
  100% { transform: scale(1); }
}
</style>
</head>

<body>

<div class="card">
  <img src="divisha.jpg" alt="Divisha">
  <h1>Divisha ❤️</h1>
  <p>
    From small moments to big dreams,<br>
    my favorite place has always been with you 🥹✨<br><br>
    Will you be my Valentine? 🌹
  </p>
  <button id="yes" onclick="sayYes()">Yes 💖</button>
  <button id="no" ontouchstart="moveNo()" onmouseover="moveNo()">No 😆</button>
</div>

<!-- Soft emotional piano (plays after Yes) -->
<audio id="music" loop>
  <source src="https://cdn.pixabay.com/download/audio/2023/03/30/audio_1b7c6f6c4a.mp3" type="audio/mpeg">
</audio>

<script>
function sayYes() {
  document.getElementById("music").play();
  document.body.innerHTML = `
    <div style="
      height:100vh; display:flex; justify-content:center; align-items:center;
      flex-direction:column; background:linear-gradient(135deg,#ff4d6d,#ff8fab);
      color:white; text-align:center; padding:24px;">
      
      <div class="ring">💍</div>
      <h1>Divisha 💖</h1>
      <p style="font-size:18px; max-width:340px;">
        Some feelings grow quietly,<br>
        and then one day they become a promise 🤍<br><br>
        I don’t want just today,<br>
        I want a future where we grow together—<br>
        side by side, always.<br><br>
        <strong>Will you be my partner for life?</strong>
      </p>
    </div>
  `;
}

function moveNo() {
  const btn = document.getElementById("no");
  const maxX = window.innerWidth - btn.offsetWidth - 20;
  const maxY = window.innerHeight - btn.offsetHeight - 20;
  btn.style.left = Math.random() * maxX + "px";
  btn.style.top  = Math.random() * maxY + "px";
}

// Hearts
function createHeart() {
  const h = document.createElement("div");
  h.className = "heart"; h.innerHTML = "❤️";
  h.style.left = Math.random() * 100 + "vw";
  h.style.animationDuration = (4 + Math.random()*4) + "s";
  document.body.appendChild(h);
  setTimeout(() => h.remove(), 7000);
}
setInterval(createHeart, 500);
</script>

</body>
</html># Divisha
