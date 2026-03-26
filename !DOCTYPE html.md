<!DOCTYPE html>  
<html lang="id">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>For Piyyooo 💖</title>  
  
<style>  
body {  
    margin: 0;  
    font-family: 'Comic Sans MS', cursive;  
    background: linear-gradient(135deg, #ff9a9e, #ff4d88);  
    text-align: center;  
    overflow: hidden;  
}  
  
.slide {  
    display: none;  
    height: 100vh;  
    justify-content: center;  
    align-items: center;  
    flex-direction: column;  
}  
.active { display: flex; }  
  
h1 {  
    color: white;  
    text-shadow: 2px 2px 15px deeppink;  
}  
  
button {  
    padding: 12px 25px;  
    font-size: 18px;  
    border-radius: 25px;  
    border: none;  
    cursor: pointer;  
    margin: 10px;  
}  
  
.yes {  
    background: red;  
    color: white;  
    animation: pulse 1s infinite;  
}  
  
@keyframes pulse {  
    0% { transform: scale(1); }  
    50% { transform: scale(1.1); }  
    100% { transform: scale(1); }  
}  
  
.no {  
    background: gray;  
    color: white;  
    position: absolute;  
}  
  
.decor {  
    position: absolute;  
    width: 90px;  
}  
.left { left: 10px; top: 50%; }  
.right { right: 10px; top: 50%; }  
  
.small-gallery img {  
    width: 80px;  
    margin: 5px;  
}  
  
.flower {  
    position: absolute;  
    top: -50px;  
    font-size: 24px;  
    animation: fall linear infinite;  
}  
  
@keyframes fall {  
    to { transform: translateY(110vh); }  
}  
</style>  
</head>  
  
<body>  
  
<!-- MUSIC -->  
<iframe id="musicFrame" width="0" height="0" frameborder="0" allow="autoplay"></iframe>  
  
<!-- DECOR -->  
<img src="https://i.pinimg.com/originals/5f/2f/90/5f2f908e7c8c2f5f6e63bb0e2df5f9a3.png" class="decor left">  
<img src="https://i.pinimg.com/originals/1c/f1/89/1cf189b2f1f2cde5a7b7f4dc3f58c2d3.png" class="decor right">  
  
<!-- SLIDE 1 -->  
<div class="slide active" id="slide1">  
    <h1 id="typing1"></h1>  
    <img src="https://i.ibb.co/7xPqnLpM/image.jpg" width="220">  
    <br><br>  
    <button onclick="nextSlide()">Next 👉</button>  
</div>  
  
<!-- SLIDE 2 -->  
<div class="slide" id="slide2">  
    <h1 id="typing2"></h1>  
    <button class="yes" onclick="accept()">YES 💖</button>  
    <button class="no" id="noBtn">NO 😜</button>  
</div>  
  
<!-- SLIDE 3 -->  
<div class="slide" id="slide3">  
    <h1 id="typing3"></h1>  
    <h2 style="color:white;">From Evan 💖</h2>  
  
    <div class="small-gallery">  
        <img src="https://i.ibb.co/V0dFt3QD/image.jpg">  
        <img src="https://i.ibb.co/6cnVtjZC/image.jpg">  
        <img src="https://i.ibb.co/35fkXhs1/image.jpg">  
        <img src="https://i.ibb.co/GfX59j0j/image.jpg">  
        <img src="https://i.ibb.co/xSX9s402/image.jpg">  
    </div>  
</div>  
  
<script>  
// TYPING EFFECT  
function typeText(element, text, speed=50) {  
    let i = 0;  
    element.innerHTML = "";  
    function typing() {  
        if (i < text.length) {  
            element.innerHTML += text.charAt(i);  
            i++;  
            setTimeout(typing, speed);  
        }  
    }  
    typing();  
}  
  
// START  
typeText(document.getElementById("typing1"), "Hai Piyyooo 💖");  
  
// MUSIC  
function playMusic() {  
    document.getElementById("musicFrame").src =  
    "https://www.youtube.com/embed/0jW9r4n7y9k?autoplay=1&loop=1&playlist=0jW9r4n7y9k";  
}  
  
// SLIDE  
function nextSlide() {  
    document.getElementById("slide1").classList.remove("active");  
    document.getElementById("slide2").classList.add("active");  
    playMusic();  
    typeText(document.getElementById("typing2"), "May I Be Your Boyfriend? 💐🌸");  
}  
  
// ACCEPT  
function accept() {  
    document.getElementById("slide2").classList.remove("active");  
    document.getElementById("slide3").classList.add("active");  
    typeText(document.getElementById("typing3"), "Makasii Sayangkuu 💖 I Love You 😘");  
    confettiEffect();  
}  
  
// NO BUTTON KABUR  
const noBtn = document.getElementById("noBtn");  
noBtn.addEventListener("mouseover", function() {  
    noBtn.style.top = Math.random() * 80 + "%";  
    noBtn.style.left = Math.random() * 80 + "%";  
});  
  
// FLOWER  
for (let i = 0; i < 30; i++) {  
    let flower = document.createElement("div");  
    flower.className = "flower";  
    flower.innerHTML = "🌸";  
    flower.style.left = Math.random() * 100 + "vw";  
    flower.style.animationDuration = (3 + Math.random() * 5) + "s";  
    document.body.appendChild(flower);  
}  
  
// CONFETTI  
function confettiEffect() {  
    for (let i = 0; i < 120; i++) {  
        let c = document.createElement("div");  
        c.innerHTML = "💖";  
        c.style.position = "absolute";  
        c.style.left = Math.random() * 100 + "vw";  
        c.style.top = "0";  
        c.style.fontSize = "20px";  
        c.style.animation = "fall 3s linear";  
        document.body.appendChild(c);  
    }  
}  
</script>  
  
</body>  
</html>  
- [ ]   
