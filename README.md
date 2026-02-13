<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Crime City Game - 3rd Person</title>
<style>
body { margin:0; overflow:hidden; background:#111; }
canvas { background:#222; display:block; }
#ui { position:absolute; top:10px; left:10px; color:white; font-family:sans-serif; }
</style>
</head>
<body>
<div id="ui">WASD: Move | Mouse: Look | Space: Jump | E: Equip Gun | Click: Attack/Shoot | F: Enter/Exit Car</div>
<canvas id="game"></canvas>
<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let keys = {};
let mouse = {x:0,y:0};
let equipped = false;
let inCar = false;

let player = {x:400,y:300,size:20,speed:3,jump:0,angle:0};
let car = {x:600,y:300,w:60,h:30,speed:5};
let npcs = [];

for(let i=0;i<30;i++){
  npcs.push({x:Math.random()*3000,y:Math.random()*3000,size:15,alive:true});
}

window.addEventListener("keydown",e=>keys[e.key.toLowerCase()]=true);
window.addEventListener("keyup",e=>keys[e.key.toLowerCase()]=false);
window.addEventListener("mousemove",e=>{
  mouse.x=e.clientX;
  mouse.y=e.clientY;
});
window.addEventListener("mousedown",()=>attack());

function attack(){
  npcs.forEach(npc=>{
    if(npc.alive && Math.hypot(npc.x-player.x,npc.y-player.y)<50){
      npc.alive=false;
    }
  });
}

function update(){
  let speed = inCar ? car.speed : player.speed;

  if(keys["w"]) move(0,-speed);
  if(keys["s"]) move(0,speed);
  if(keys["a"]) move(-speed,0);
  if(keys["d"]) move(speed,0);

  if(keys[" "] && player.jump===0) player.jump=20;
  if(player.jump>0) player.jump--;

  if(keys["e"]) equipped = true;

  if(keys["f"]){
    if(Math.hypot(player.x-car.x,player.y-car.y)<60){
      inCar=!inCar;
    }
    keys["f"]=false;
  }

  // Face toward mouse (3rd person aim direction)
  player.angle = Math.atan2(
    mouse.y - canvas.height/2,
    mouse.x - canvas.width/2
  );

  npcs.forEach(npc=>{
    if(npc.alive){
      npc.x += (Math.random()-0.5)*1.5;
      npc.y += (Math.random()-0.5)*1.5;
    }
  });
}

function move(dx,dy){
  if(inCar){
    car.x+=dx;
    car.y+=dy;
    player.x=car.x;
    player.y=car.y;
  } else {
    player.x+=dx;
    player.y+=dy;
  }
}

function draw(){
  ctx.clearRect(0,0,canvas.width,canvas.height);

  // 3rd person camera (camera slightly behind player)
  const camX = player.x - Math.cos(player.angle)*100;
  const camY = player.y - Math.sin(player.angle)*100;

  ctx.save();
  ctx.translate(canvas.width/2 - camX, canvas.height/2 - camY);

  // City grid
  for(let x=-3000;x<3000;x+=100){
    for(let y=-3000;y<3000;y+=100){
      ctx.strokeStyle="#333";
      ctx.strokeRect(x,y,100,100);
    }
  }

  // NPCs
  npcs.forEach(npc=>{
    if(npc.alive){
      ctx.fillStyle="lime";
      ctx.beginPath();
      ctx.arc(npc.x,npc.y,npc.size,0,Math.PI*2);
      ctx.fill();
    }
  });

  // Car
  ctx.fillStyle="red";
  ctx.fillRect(car.x-car.w/2,car.y-car.h/2,car.w,car.h);

  // Player (rotated body)
  ctx.save();
  ctx.translate(player.x, player.y-player.jump);
  ctx.rotate(player.angle);

  ctx.fillStyle="cyan";
  ctx.beginPath();
  ctx.arc(0,0,player.size,0,Math.PI*2);
  ctx.fill();

  // Gun direction
  if(equipped && !inCar){
    ctx.strokeStyle="yellow";
    ctx.beginPath();
    ctx.moveTo(0,0);
    ctx.lineTo(40,0);
    ctx.stroke();
  }

  ctx.restore();
  ctx.restore();
}

function gameLoop(){
  update();
  draw();
  requestAnimationFrame(gameLoop);
}

gameLoop();
</script>
</body>
</html>
