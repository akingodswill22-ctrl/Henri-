# Henri-
<!DOCTYPE html>

<html lang="en">


<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Be My Valentine?</title>

<link rel="preconnect" href="https://fonts.googleapis.com">

<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;500;700&display=swap" rel="stylesheet">

<!-- EmailJS SDK -->

<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>

<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

<style>

/* Reset and Base Styles */

* {

margin: 0;

padding: 0;

box-sizing: border-box;

}


body {

font-family: 'Outfit', sans-serif;

color: #fff;

min-height: 100vh;

display: flex;

justify-content: center;

align-items: center;

overflow-x: hidden;

/* Prevent horizontal scroll */

overflow-y: auto;

/* Allow vertical scroll if text is too long */

background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 25%, #fca7a7 50%, #fc6767 75%, #ec008c 100%);

background-size: 400% 400%;

animation: gradientBG 15s ease infinite;

}


@keyframes gradientBG {

0% {

background-position: 0% 50%;

}


50% {

background-position: 100% 50%;

}


100% {

background-position: 0% 50%;

}

}


/* Floating Hearts Background */

.heart-bg {

position: fixed;

/* Fixed so it covers screen even when scrolling */

top: 0;

left: 0;

width: 100%;

height: 100%;

pointer-events: none;

z-index: 0;

overflow: hidden;

}


.heart {

position: absolute;

bottom: -100px;

font-size: 2rem;

animation: floatUp linear infinite;

opacity: 0.6;

color: #fff;

}


@keyframes floatUp {

0% {

transform: translateY(0) rotate(0deg);

opacity: 0.8;

}


100% {

transform: translateY(-110vh) rotate(360deg);

opacity: 0;

}

}


/* Glassmorphism Card */

.container {

padding: 20px;

z-index: 10;

width: 100%;

max-width: 500px;

}


.card {

background: rgba(255, 255, 255, 0.25);

backdrop-filter: blur(15px);

-webkit-backdrop-filter: blur(15px);

border: 1px solid rgba(255, 255, 255, 0.4);

border-radius: 20px;

padding: 3rem 2rem;

text-align: center;

box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);

transition: transform 0.3s ease;

}


.card:hover {

transform: translateY(-5px);

}


h1 {

font-size: 3rem;

margin-bottom: 1rem;

color: #fff;

text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);

font-weight: 800;

/* Extra Bold */

line-height: 1.2;

}


p {

font-size: 1.5rem;

margin-bottom: 2.5rem;

opacity: 1;

/* Fully opaque for readability */

font-weight: 700;

/* Bold */

text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.3);

/* better contrast */

line-height: 1.5;

font-weight: bold;

}


/* Mobile Responsiveness */

@media (max-width: 600px) {

.card {

padding: 2rem 1.5rem;

}


h1 {

font-size: 2.2rem;

}


p {

font-size: 1.2rem;

}

}


/* Buttons */

.buttons {

display: flex;

justify-content: center;

gap: 20px;

flex-wrap: wrap;

position: relative;

/* Added min-height so content doesn't jump immediately */

min-height: 60px;

}


.btn {

padding: 15px 30px;

font-size: 1.2rem;

border: none;

border-radius: 50px;

cursor: pointer;

transition: all 0.3s ease;

font-weight: 500;

box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);

font-family: 'Outfit', sans-serif;

}


.yes-btn {

background: linear-gradient(45deg, #11998e, #38ef7d);

color: white;

}


.yes-btn:hover {

background: linear-gradient(45deg, #38ef7d, #11998e);

transform: scale(1.05);

box-shadow: 0 6px 20px rgba(56, 239, 125, 0.4);

}


.no-btn {

background: linear-gradient(45deg, #FF416C, #FF4B2B);

color: white;

position: relative;

/* Changed from absolute to relative initially */

z-index: 20;

}


/* Modal Styling */

.modal {

display: none;

/* Hidden by default */

position: fixed;

z-index: 100;

left: 0;

top: 0;

width: 100%;

height: 100%;

background-color: rgba(0, 0, 0, 0.6);

justify-content: center;

align-items: center;

}


.modal-content {

background: #fff;

color: #333;

padding: 2rem;

border-radius: 15px;

text-align: center;

max-width: 400px;

box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);

border-top: 5px solid #FF4B2B;

}


.modal.visible {

display: flex;

animation: fadeIn 0.3s;

}


@keyframes fadeIn {

from {

opacity: 0;

}


to {

opacity: 1;

}

}


.modal-content p {

font-size: 1.2rem;

margin-bottom: 1.5rem;

color: #333;

}


.modal-buttons {

display: flex;

justify-content: center;

gap: 15px;

}


.modal-btn {

background: #eee;

color: #333;

font-size: 1rem;

padding: 10px 20px;

}


.modal-btn.primary {

background: #38ef7d;

/* Matches yes button somewhat */

color: #fff;

}


/* Helper Class */

.hidden {

display: none !important;

}


/* Specific styling for when no button goes crazy */

.btn.running {

position: fixed;

/* Takes it out of flow */

transition: top 0.2s ease, left 0.2s ease;

/* Smooth movement */

}


/* Cute Animations */

@keyframes bounce {


0%,

20%,

50%,

80%,

100% {

transform: translateY(0);

}


40% {

transform: translateY(-30px);

}


60% {

transform: translateY(-15px);

}

}


.bounce {

animation: bounce 2s infinite;

}


@keyframes pulse-pink {

0% {

box-shadow: 0 0 0 0 rgba(255, 105, 180, 0.7);

}


70% {

box-shadow: 0 0 0 20px rgba(255, 105, 180, 0);

}


100% {

box-shadow: 0 0 0 0 rgba(255, 105, 180, 0);

}

}


.pulse-effect {

animation: pulse-pink 2s infinite;

border-color: #ff69b4;

}

</style>

</head>


<body>

<div class="heart-bg"></div>

<div class="container">

<div class="card">

<h1>To the best girl i know</h1>

<p>Thank you for your love and patient baby, might not be physically present or send the best gifts yet

but i promise to do better and come see you soon i promise and i mean it.</p>

<p>Will you be my valentine?</p>

<div class="buttons">

<button id="yesBtn" class="btn yes-btn">Yes</button>

<button id="noBtn" class="btn no-btn">No</button>

</div>

<div id="message" class="hidden">

Yay! I'm the happiest person alive! &#x1F389;

</div>

</div>

</div>


<!-- Modal for "Are you sure?" -->

<div id="modal" class="modal hidden">

<div class="modal-content">

<p>Are you really sure you want to say no? &#x1F622;</p>

<div class="modal-buttons">

<button id="confirmNo" class="btn modal-btn">Yes, I'm sure</button>

<button id="cancelNo" class="btn modal-btn primary">Wait, maybe Yes</button>

</div>

</div>

</div>


<!-- Audio Element -->

<!-- This is an online preview of 'Jogodo' by Wizkid & Asake from Apple Music. 

It will play automatically. If you want the FULL song, you'll need to upload 

your own MP3 and replace this link. -->

<audio id="loveSong"

src="https://audio-ssl.itunes.apple.com/itunes-assets/AudioPreview221/v4/82/42/7a/82427aaa-0012-28f2-a1d7-f4dc58b7aa16/mzaf_8312211163811258783.plus.aac.p.m4a"

loop></audio>


<script>

// Configuration

// !IMPORTANT: Replace these with your actual EmailJS IDs!

const PUBLIC_KEY = "YOUR_PUBLIC_KEY"; // From https://dashboard.emailjs.com/admin/account

const SERVICE_ID = "YOUR_SERVICE_ID";

const TEMPLATE_ID = "YOUR_TEMPLATE_ID";


const NO_BUTTON_ESCAPE_COUNT = 5;


// Initialize EmailJS

(function () {

emailjs.init(PUBLIC_KEY);

})();


// State

let escapeCount = 0;


// DOM Elements

const yesBtn = document.getElementById('yesBtn');

const noBtn = document.getElementById('noBtn');

const modal = document.getElementById('modal');

const confirmNoBtn = document.getElementById('confirmNo');

const cancelNoBtn = document.getElementById('cancelNo');

const card = document.querySelector('.card');

const messageDiv = document.getElementById('message');

const buttonsDiv = document.querySelector('.buttons');

const loveSong = document.getElementById('loveSong');


// Add Floating Hearts Background

function createHearts() {

const heartContainer = document.querySelector('.heart-bg');

const emojis = ['\u2764\uFE0F', '\uD83D\uDC96', '\uD83D\uDC9D', '\uD83D\uDC95', '\uD83D\uDC97', '\uD83D\uDC98'];


for (let i = 0; i < 50; i++) {

const heart = document.createElement('div');

heart.classList.add('heart');

heart.innerText = emojis[Math.floor(Math.random() * emojis.length)];

heart.style.left = Math.random() * 100 + 'vw';

heart.style.animationDuration = Math.random() * 3 + 4 + 's'; // 4-7s

heart.style.fontSize = Math.random() * 1.5 + 1 + 'rem';

heartContainer.appendChild(heart);


heart.style.animationDelay = Math.random() * 5 + 's';

}

}


createHearts();


// No Button Logic

function moveNoButton() {

if (escapeCount >= NO_BUTTON_ESCAPE_COUNT) {

// Stop moving, allow click

return;

}


const x = Math.random() * (window.innerWidth - noBtn.offsetWidth - 40); // 20px padding

const y = Math.random() * (window.innerHeight - noBtn.offsetHeight - 40);


noBtn.style.position = 'fixed'; // Make it break out of flow

noBtn.style.left = `${Math.max(20, x)}px`;

noBtn.style.top = `${Math.max(20, y)}px`;


// Add running class for smooth transition if needed

noBtn.classList.add('running');


escapeCount++;

}


// Event Listeners for No Button

noBtn.addEventListener('mouseover', moveNoButton);

noBtn.addEventListener('touchstart', (e) => {

if (escapeCount < NO_BUTTON_ESCAPE_COUNT) {

e.preventDefault(); // Stop click

moveNoButton();

}

});


noBtn.addEventListener('click', (e) => {

if (escapeCount < NO_BUTTON_ESCAPE_COUNT) {

e.preventDefault();

moveNoButton();

} else {

// Show Modal

modal.classList.add('visible');

}

});


// Modal Logic

cancelNoBtn.addEventListener('click', () => {

modal.classList.remove('visible');

});


confirmNoBtn.addEventListener('click', () => {

sendEmail('NO');

modal.classList.remove('visible');

// Update UI for rejection

card.innerHTML = '<h1>&#x1F494;</h1><p>Oh... okay. I understand.</p>';

});


// Yes Button Logic

yesBtn.addEventListener('click', () => {

sendEmail('YES');


// 1. Play Music

loveSong.play().catch(e => {

console.log("Audio play failed (user interaction usually required first): ", e);

});


// 2. Update UI

buttonsDiv.style.display = 'none';

messageDiv.classList.remove('hidden');


const h1 = document.querySelector('h1');

h1.innerHTML = "YAY! I LOVE YOU! &#x2764;&#xFE0F;";

h1.classList.add('bounce'); // Add bounce animation


document.querySelector('p').innerText = "Best Day Ever!";

card.classList.add('pulse-effect'); // Add pulse to card


// 3. Trigger Confetti

launchConfetti();

});



// Email Logic

function sendEmail(response) {

// Provide feedback that something is happening

console.log(`User said: ${response}`);


const templateParams = {

to_name: "My Valentine", // Your name or whoever receives it

from_name: "My Crush", // Or just generic

message: `She said ${response}!`,

reply_to: "no-reply@valentine.com"

};


emailjs.send(SERVICE_ID, TEMPLATE_ID, templateParams)

.then(() => {

console.log('EMAIL SENT SUCCESS!');

}, (error) => {

console.log('EMAIL FAILED...', error);

});

}


// Real Confetti Explosion using the library

function launchConfetti() {

var duration = 15 * 1000;

var animationEnd = Date.now() + duration;

var defaults = { startVelocity: 30, spread: 360, ticks: 60, zIndex: 0 };


function randomInOut(min, max) {

return Math.random() * (max - min) + min;

}


var interval = setInterval(function () {

var timeLeft = animationEnd - Date.now();


if (timeLeft <= 0) {

return clearInterval(interval);

}


var particleCount = 50 * (timeLeft / duration);

// since particles fall down, start a bit higher than random

confetti(Object.assign({}, defaults, { particleCount, origin: { x: randomInOut(0.1, 0.3), y: Math.random() - 0.2 } }));

confetti(Object.assign({}, defaults, { particleCount, origin: { x: randomInOut(0.7, 0.9), y: Math.random() - 0.2 } }));

}, 250);

}

</script>

</body>


</html>
