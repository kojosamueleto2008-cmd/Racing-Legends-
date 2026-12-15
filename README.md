<!DOCTYPE html>
<html>
<head>
<title>Racing Legends</title>
<style>
body{background:#111;color:white;text-align:center;font-family:Arial}
#road{width:300px;height:500px;background:#222;margin:auto;position:relative;overflow:hidden;border:3px solid white}
#player{width:50px;height:80px;background:red;position:absolute;bottom:20px;left:125px;border-radius:10px}
.enemy{width:50px;height:80px;background:yellow;position:absolute;top:0;border-radius:10px}
button{padding:10px 20px;font-size:18px;margin:5px}
</style>
</head>
<body>
<h1>RACING LEGENDS</h1>
<p>Score: <span id="score">0</span></p>
<div id="road"><div id="player"></div></div>
<br>
<button onclick="move(-1)">◀ LEFT</button>
<button onclick="move(1)">RIGHT ▶</button>
<p>Use LEFT / RIGHT to dodge yellow cars!</p>
<script>
let x=125, score=0;
let road=document.getElementById('road');
let player=document.getElementById('player');
function move(d){ x+=d*30; if(x<0)x=0; if(x>250)x=250; player.style.left=x+'px'; }
document.addEventListener('keydown',e=>{ if(e.key=='ArrowLeft')move(-1); if(e.key=='ArrowRight')move(1); });
function spawn(){
 let e=document.createElement('div'); e.className='enemy';
 let ex=Math.floor(Math.random()*5)*55; e.style.left=ex+'px'; road.appendChild(e);
 let y=0; let fall=setInterval(()=>{
  y+=5; e.style.top=y+'px';
  if(y>500){ clearInterval(fall); e.remove(); score+=10; document.getElementById('score').innerText=score; }
  if(y>380 && y<460 && Math.abs(ex-x)<45){ alert('GAME OVER! Score: '+score); location.reload(); }
 },20);
}
setInterval(spawn,1000);
</script>
</body>
</html>
