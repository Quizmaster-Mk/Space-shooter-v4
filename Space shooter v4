<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Star Wars Space Shooter Mobile</title>
<style>
  body { margin:0; background:black; overflow:hidden;}
  canvas { display:block; margin:0 auto; }
</style>
</head>
<body>
<canvas id="gameCanvas"></canvas>
<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");

// Adapter canvas à l'écran
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

const ship = { x: canvas.width/2 - 20, y: canvas.height - 100, width: 40, height: 40, speed: 8 };
let bullets = [];
let enemies = [];
let stars = [];
let explosions = [];
let powerUps = [];
let frame = 0;
let score = 0;
let gameOver = false;
let shootSpeed = 10;

// Audio
const laserSound = new Audio('laser.mp3');
const explosionSound = new Audio('explosion.mp3');

// Créer étoiles pour fond spatial
for(let i=0;i<100;i++){
  stars.push({x:Math.random()*canvas.width, y:Math.random()*canvas.height, size:Math.random()*2+1, speed:Math.random()*1+0.5});
}

// Tir automatique
function shoot() {
  bullets.push({ x: ship.x + ship.width/2 - 5, y: ship.y, width: 10, height: 20 });
  laserSound.currentTime = 0;
  laserSound.play();
}

// Créer ennemis
function createEnemy() {
  const difficultyFactor = 0.01 * score; 
  const type = Math.random() < 0.7 - difficultyFactor ? "tie" : "destroyer";
  const x = Math.random() * (canvas.width - 40);
  if(type==="tie") enemies.push({ x:x, y:-40, width:40, height:40, speed:2 + score/50, hp:1, type:"tie"});
  else enemies.push({ x:x, y:-60, width:60, height:60, speed:1 + score/100, hp:2, type:"destroyer"});
}

// Créer power-up aléatoire
function createPowerUp() {
  const x = Math.random()*(canvas.width-30);
  powerUps.push({x:x, y:-30, width:30, height:30, type:"rapid"});
}

// Collision
function collision(a,b) {
  return a.x < b.x + b.width && a.x + a.width > b.x &&
         a.y < b.y + b.height && a.y + a.height > b.y;
}

// Déplacement par glissement tactile
canvas.addEventListener("touchstart", e => {
  const touch = e.touches[0];
  ship.x = touch.clientX - ship.width/2;
});
canvas.addEventListener("touchmove", e => {
  const touch = e.touches[0];
  ship.x = touch.clientX - ship.width/2;
});

// Boucle de jeu
function update() {
  if(gameOver) return;

  ctx.clearRect(0,0,canvas.width,canvas.height);

  // Étoiles
  ctx.fillStyle="white";
  for(let s of stars){
    ctx.fillRect(s.x,s.y,s.size,s.size);
    s.y += s.speed + score/100;
    if(s.y>canvas.height) s.y=0;
  }

  // Tir automatique
  if(frame % shootSpeed === 0) shoot();

  // Dessiner vaisseau
  ctx.font="30px Arial";
  ctx.fillText("🛸", ship.x, ship.y+30);

  // Balles
  for(let i=bullets.length-1;i>=0;i--){
    let b = bullets[i];
    b.y -= 12;
    ctx.fillStyle="lime";
    ctx.fillRect(b.x,b.y,b.width,b.height);
    if(b.y+b.height<0) bullets.splice(i,1);
  }

  // Ennemis
  const enemyInterval = Math.max(20, 50 - Math.floor(score/10));
  if(frame % enemyInterval ===0) createEnemy();
  if(frame%800===0) createPowerUp();

  ctx.font="30px Arial";
  for(let i=enemies.length-1;i>=0;i--){
    let e = enemies[i];
    e.y += e.speed;
    ctx.fillText(e.type==="tie"?"🔴":"⬛", e.x, e.y+e.height);

    if(collision(e,ship)) gameOver=true;

    for(let j=bullets.length-1;j>=0;j--){
      if(collision(e,bullets[j])){
        e.hp--;
        bullets.splice(j,1);
        if(e.hp<=0){
          explosions.push({x:e.x, y:e.y, life:20});
          explosionSound.currentTime = 0;
          explosionSound.play();
          enemies.splice(i,1);
          score += e.type==="tie"?1:3;
        }
        break;
      }
    }

    if(e.y>canvas.height) enemies.splice(i,1);
  }

  // Power-ups
  for(let i=powerUps.length-1;i>=0;i--){
    let p = powerUps[i];
    p.y += 2;
    ctx.font="25px Arial";
    ctx.fillText("💚",p.x,p.y+p.height);
    if(collision(p,ship)){
      shootSpeed = 5;
      setTimeout(()=>{shootSpeed=10},5000);
      powerUps.splice(i,1);
    }
    if(p.y>canvas.height) powerUps.splice(i,1);
  }

  // Explosions
  for(let i=explosions.length-1;i>=0;i--){
    let exp = explosions[i];
    ctx.font="20px Arial";
    ctx.fillText("💥", exp.x, exp.y);
    exp.life--;
    if(exp.life<=0) explosions.splice(i,1);
  }

  // Score
  ctx.fillStyle="white";
  ctx.font="20px Arial";
  ctx.fillText("Score: "+score,10,30);

  frame++;
  requestAnimationFrame(update);
}

update();
</script>
</body>
</html>
