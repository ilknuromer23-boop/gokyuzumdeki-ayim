
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Sevgimin Papatyası 🌼</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;min-height:100vh;
 background:#171b39;
 color:#fff0fa;
 font-family:monospace;
 display:flex;flex-direction:column;
 align-items:center;justify-content:center;
 overflow:hidden;
}
h1{
 color:#ffb8d7;
 font-size:22px;
 text-shadow:3px 3px #8e477c;
 text-align:center;
}
.sub{color:#c9c4ff;font-size:11px;margin:5px 0 15px}
.score{font-size:13px;color:#ffe1a8;margin:8px}
.globe{
 width:300px;height:300px;
 border:8px solid #e8eaff;
 border-radius:50%;
 overflow:hidden;
 background:#101a42;
 box-shadow:0 0 0 5px #b78dbf,0 0 35px #8e9de9;
 position:relative;
}
canvas{
 width:100%;height:100%;
 image-rendering:pixelated;
 display:block;
}
.glass{
 position:absolute;
 width:48px;height:100px;
 background:#ffffff22;
 top:22px;left:35px;
 transform:rotate(25deg);
 border-radius:50%;
 pointer-events:none;
}
.base{
 width:195px;height:42px;
 background:#c78ab9;
 border:4px solid #f9d9ed;
 border-radius:5px 5px 20px 20px;
 margin-top:-2px;
 box-shadow:0 7px #80537f;
}
button{
 background:#d982b4;color:white;
 border:3px solid #ffe2f2;
 padding:12px 15px;
 margin:6px;
 font-family:monospace;
 font-size:12px;
 box-shadow:0 4px #925a91;
 border-radius:5px;
}
button:active{transform:translateY(3px);box-shadow:none}
.message{
 font-size:12px;text-align:center;
 line-height:1.8;color:#f8d9ed;
}
</style>
</head>
<body>

<h1>🌼 Sevgimin Papatyası 🌼</h1>
<div class="sub">♡ OUR LITTLE PIXEL WORLD ♡</div>

<div class="score" id="score">♥ SEVGİ PUANI: 000</div>

<div class="globe">
 <canvas id="game" width="144" height="144"></canvas>
 <div class="glass"></div>
</div>

<div class="base"></div>

<p class="message">
 SEN BENİM EN GÜZEL MASALIMSIN 💗<br>
 Telefonunu salla ve karları uyandır!
</p>

<button onclick="enableShake()">📱 SALLAMA İZNİNİ AÇ</button>
<button onclick="snowStorm()">❄ KAR YAĞDIR</button>
<button onclick="love()">♥ SİHİR</button>

<div id="status" style="font-size:10px;color:#d9c9ff">
 PIXEL WORLD • READY
</div>

<script>
const canvas=document.getElementById("game");
const c=canvas.getContext("2d");

const W=144,H=144;
let snow=[];
let points=0;
let lastShake=0;
let previous=null;
let shakeEnabled=false;

function pixel(x,y,w,h,color){
 c.fillStyle=color;
 c.fillRect(x,y,w,h);
}

// Piksel kedi çizimi
const grayCat=[
"....GGGGGG....",
"...GLLLLLG...",
"..GLLLLLLLG..",
"..GPPPPPPG...",
".GGGGGGGGGGG.",
".GWWGWWGGGWWG",
".GWWGWWGGGWWG",
".GGGGGGGGGGG.",
"..GGGGGGGGG..",
"..GDDGGGGDG..",
"..GDDGGGGDG..",
"...GGGGGGG...",
"..G.G...G.G..",
".GG.G...G.GG.",
];

const whiteCat=[
"....WWWWWW....",
"...WLLLLLLW...",
"..WLLLLLLLLW..",
"..WPPPPPPPPW..",
".WWWWWWWWWWWW.",
".WBBWBWWBWBW.W",
".WBBWBWWBWBW.W",
".WWWWWWWWWWWW.",
"..WWWWWWWWWW..",
"..WDDWWWWWDW..",
"..WDDWWWWWDW..",
"...WWWWWWWW...",
"..W.W....W.W..",
".WW.W....W.WW.",
];

const palettes={
 G:"#777f9e",L:"#aab6d0",P:"#ed9dbb",
 W:"#e9edf8",D:"#4a526e",B:"#252b48"
};

function drawCat(sprite,x,y){
 const scale=3;
 for(let row=0;row<sprite.length;row++){
  for(let col=0;col<sprite[row].length;col++){
   let ch=sprite[row][col];
   if(palettes[ch]){
    pixel(x+col*scale,y+row*scale,
      scale,scale,palettes[ch]);
   }
  }
 }
}

// Arka plan
function background(){
 c.fillStyle="#101b42";
 c.fillRect(0,0,W,H);

 // Ay
 pixel(106,13,15,15,"#f7e9bc");
 pixel(109,10,12,15,"#101b42");

 // Yıldızlar
 [
 [13,13],[30,25],[62,12],[82,32],
 [122,38],[18,57],[95,52],[72,42],
 [130,17],[48,44]
 ].forEach(([x,y])=>{
  pixel(x,y,2,2,"#fff4d2");
 });

 // Çam ağaçları
 function tree(x,y){
  pixel(x+8,y,5,35,"#795b51");
  pixel(x+5,y+5,11,4,"#348a78");
  pixel(x+2,y+12,17,5,"#267c6b");
  pixel(x-2,y+21,25,5,"#267c6b");
  pixel(x+3,y+5,5,3,"#b6eee0");
  pixel(x+1,y+14,6,3,"#b6eee0");
  pixel(x-2,y+23,8,3,"#b6eee0");
 }
 tree(5,45);
 tree(118,48);
 tree(22,65);
 tree(105,67);

 // Kar zemini
 pixel(0,105,144,39,"#e8efff");
 pixel(0,111,144,33,"#ffffff");
 pixel(0,108,144,3,"#c4d6ef");

 // Minik gölgeler
 pixel(0,137,144,7,"#b7c8e9");
}

// Kar taneleri
function snowStorm(){
 for(let i=0;i<100;i++){
  snow.push({
   x:Math.random()*W,
   y:-Math.random()*150,
   speed:0.6+Math.random()*1.8,
   size:Math.random()>.7?2:1,
   drift:Math.random()*0.8-0.4
  });
 }
 document.getElementById("status").textContent=
 "❄ PIXEL KAR FIRTINASI!";
}

function drawSnow(){
 for(let s of snow){
  pixel(s.x,s.y,s.size,s.size,"#ffffff");
  s.y+=s.speed;
  s.x+=s.drift;
 }
 snow=snow.filter(s=>s.y<H+3);
}

// Ana oyun
function game(){
 background();

 // Kediler
 drawCat(grayCat,25,87);
 drawCat(whiteCat,78,87);

 // Küçük kalp
 pixel(69,91,3,3,"#ff9fc9");
 pixel(72,94,3,3,"#ff9fc9");

 drawSnow();

 requestAnimationFrame(game);
}
game();

// Sevgi puanı
function love(){
 points+=10;
 document.getElementById("score").textContent=
 "♥ SEVGİ PUANI: "+String(points).padStart(3,"0");
 snowStorm();
}

// Telefon sallama
function motionHandler(e){
 const a=e.accelerationIncludingGravity;
 if(!a)return;

 let current=[a.x||0,a.y||0,a.z||0];

 if(previous){
  let change=Math.sqrt(
   (current[0]-previous[0])**2+
   (current[1]-previous[1])**2+
   (current[2]-previous[2])**2
  );

  if(change>12 && Date.now()-lastShake>1000){
   lastShake=Date.now();
   snowStorm();
   points+=5;
   document.getElementById("score").textContent=
   "♥ SEVGİ PUANI: "+String(points).padStart(3,"0");
  }
 }
 previous=current;
}

async function enableShake(){
 try{
  if(!("DeviceMotionEvent" in window)){
   document.getElementById("status").textContent=
   "Bu cihaz hareket sensörünü desteklemiyor.";
   return;
  }

  if(typeof DeviceMotionEvent.requestPermission==="function"){
   let result=await DeviceMotionEvent.requestPermission();
   if(result!=="granted"){
    document.getElementById("status").textContent=
    "Hareket izni verilmedi.";
    return;
   }
  }

  if(!shakeEnabled){
   window.addEventListener("devicemotion",motionHandler);
   shakeEnabled=true;
  }

  document.getElementById("status").textContent=
  "♥ SALLAMA AKTİF! TELEFONUNU SALLA!";
 }catch(error){
  document.getElementById("status").textContent=
  "HTTPS üzerinden açıp tekrar izin ver.";
 }
}
</script>
</body>
</html>
