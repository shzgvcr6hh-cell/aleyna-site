<!DOCTYPE html>  
<html lang="tr">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Aleyna & Emir</title>  
  
<style>  
* {  
  margin: 0;  
  padding: 0;  
  box-sizing: border-box;  
  font-family: "Arial", sans-serif;  
}  
  
body {  
  background: radial-gradient(circle at top, #0b0b1a, #000);  
  overflow: hidden;  
  color: white;  
}  
  
/* Fade in */  
.container {  
  opacity: 0;  
  animation: fadeIn 3s ease forwards;  
}  
  
@keyframes fadeIn {  
  to { opacity: 1; }  
}  
  
/* Stars */  
.star {  
  position: absolute;  
  width: 2px;  
  height: 2px;  
  background: white;  
  border-radius: 50%;  
  animation: twinkle 2s infinite alternate;  
}  
  
@keyframes twinkle {  
  from { opacity: 0.2; }  
  to { opacity: 1; }  
}  
  
/* Center content */  
.content {  
  position: absolute;  
  top: 50%;  
  left: 50%;  
  transform: translate(-50%, -50%);  
  text-align: center;  
  width: 90%;  
}  
  
h1 {  
  font-size: 32px;  
  margin-bottom: 15px;  
  letter-spacing: 2px;  
}  
  
p {  
  margin: 10px 0;  
  font-size: 18px;  
  opacity: 0.9;  
}  
  
.small {  
  font-size: 14px;  
  opacity: 0.7;  
  margin-top: 20px;  
}  
  
/* Button */  
button {  
  margin-top: 20px;  
  padding: 12px 20px;  
  border: none;  
  border-radius: 25px;  
  background: #ffffff20;  
  color: white;  
  cursor: pointer;  
  backdrop-filter: blur(10px);  
}  
</style>  
</head>  
  
<body>  
  
<div class="container">  
  
  <!-- Stars -->  
  <div id="stars"></div>  
  
  <!-- Content -->  
  <div class="content">  
    <h1>Aleyna & Emir 💫</h1>  
  
    <p>Romantik • Yoğun • Etkileyici • Sakin</p>  
  
    <p>İlk buluşma: <b>26 Ocak</b></p>  
    <p>Sevgili olma: <b>30 Ocak</b></p>  
  
    <p class="small">  
      “Seni çok seviyorum ve seni asla bırakmayacağım.”  
    </p>  
  
    <button onclick="playMusic()">Şarkıyı Başlat 🎵</button>  
  </div>  
  
</div>  
  
<!-- MUSIC (YouTube embed hidden) -->  
<iframe id="music" width="0" height="0"  
src="https://www.youtube.com/embed/Ru3y4iv7Ysk?enablejsapi=1"  
allow="autoplay"></iframe>  
  
<script>  
// Stars generator  
const starContainer = document.getElementById("stars");  
  
for (let i = 0; i < 120; i++) {  
  let star = document.createElement("div");  
  star.className = "star";  
  star.style.top = Math.random() * 100 + "vh";  
  star.style.left = Math.random() * 100 + "vw";  
  star.style.animationDuration = (Math.random() * 3 + 1) + "s";  
  starContainer.appendChild(star);  
}  
  
// Music play (mobile safe)  
function playMusic() {  
  const iframe = document.getElementById("music");  
  iframe.src += "&autoplay=1";  
}  
</script>  
  
</body>  
</html>  
