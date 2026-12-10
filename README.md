<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#090d18">
<meta name="description" content="Play free online games at GAME ZONE. Enjoy Snake, Tic Tac Toe, Memory Match, Reaction Test and Math Challenge.">
<meta name="robots" content="index, follow">
<title>GAME ZONE - Free Online Games</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;background:#090d18;color:white;
 font-family:Arial,sans-serif
}
header{
 padding:20px 5%;display:flex;justify-content:space-between;
 align-items:center;background:#10182a;
 border-bottom:1px solid #26334c;
 position:sticky;top:0;z-index:5
}
.logo{font-size:25px;font-weight:900;color:#42f5a7}
.logo span{color:white}
nav a{color:#ddd;text-decoration:none;margin-left:16px}
.hero{text-align:center;padding:65px 15px 35px}
.hero h1{font-size:42px;margin:5px}
.hero h1 span{color:#42f5a7}
.hero p{color:#aab6cc}
.search{
 width:min(500px,90%);padding:15px;border-radius:12px;
 border:1px solid #34445e;background:#141f32;
 color:white;font-size:16px;margin-top:18px
}
.section{padding:25px 5%}
.section h2{font-size:25px}
.filters{display:flex;gap:9px;flex-wrap:wrap;margin:15px 0}
.filter{
 background:#18243a;color:white;border:1px solid #34445e;
 padding:10px 17px;border-radius:20px;cursor:pointer
}
.filter.active,.filter:hover{background:#42f5a7;color:#07130e}
.games{
 display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
 gap:18px
}
.card{
 background:#131e31;border:1px solid #293a54;
 border-radius:15px;padding:20px;text-align:center
}
.card .emoji{font-size:52px}
.card h3{margin:12px 0 6px}
.card p{color:#aab6cc;font-size:14px}
.play,.action{
 border:0;background:#42f5a7;color:#07130e;
 padding:12px 20px;border-radius:9px;
 font-weight:bold;cursor:pointer;margin-top:10px
}
.play:hover,.action:hover{background:#70ffc0}
.game-area{
 display:none;margin:20px auto;padding:20px;
 width:min(650px,94%);background:#131e31;
 border:1px solid #34445e;border-radius:16px;text-align:center
}
.game-area h2{color:#42f5a7}
.back{background:#34445e;color:white}
#snakeCanvas{
 background:#050a12;border:2px solid #42f5a7;
 max-width:100%;touch-action:none
}
.board{
 display:grid;grid-template-columns:repeat(3,90px);
 justify-content:center;gap:7px;margin:20px
}
.cell{
 width:90px;height:90px;font-size:35px;
 background:#24344c;color:white;border:0;border-radius:10px;
 cursor:pointer
}
.memory{
 display:grid;grid-template-columns:repeat(4,65px);
 justify-content:center;gap:8px;margin:20px
}
.memory button{
 height:65px;font-size:27px;border:0;border-radius:9px;
 background:#293c59;color:white;cursor:pointer
}
#reactionBox{
 background:#273b58;padding:50px 10px;border-radius:12px;
 cursor:pointer;font-size:20px;margin:20px 0
}
#reactionBox.ready{background:#42f5a7;color:#07130e}
#reactionBox.wait{background:#d45b62}
footer{
 text-align:center;padding:28px;color:#9aabc2;
 border-top:1px solid #26334c;margin-top:35px
}
button:focus-visible,input:focus-visible,a:focus-visible{
 outline:3px solid white;outline-offset:3px
}
@media(max-width:600px){
 header{padding:15px;flex-wrap:wrap;gap:10px}
 nav a{margin-left:7px;font-size:13px}
 .hero h1{font-size:32px}
 .board{grid-template-columns:repeat(3,75px)}
 .cell{width:75px;height:75px}
}
</style>
</head>

<body>
<header>
 <div class="logo">🎮 GAME <span>ZONE</span></div>
 <nav>
  <a href="#home">Home</a>
  <a href="#games">Games</a>
 </nav>
</header>

<section class="hero" id="home">
 <h1>WELCOME TO <span>GAME ZONE</span></h1>
 <p>Play. Explore. Challenge Yourself!</p>
 <input class="search" id="search" placeholder="🔍 Search games..." aria-label="Search games">
</section>

<section class="section" id="games">
 <h2>🔥 Explore Games</h2>
 <div class="filters">
  <button class="filter active" data-cat="all">All</button>
  <button class="filter" data-cat="arcade">Arcade</button>
  <button class="filter" data-cat="puzzle">Puzzle</button>
  <button class="filter" data-cat="brain">Brain</button>
 </div>

 <div class="games" id="gameList">
  <article class="card" data-cat="arcade" data-name="snake">
   <div class="emoji">🐍</div><h3>Snake Game</h3>
   <p>Eat food and grow your snake!</p>
   <button class="play" onclick="openGame('snake')">PLAY NOW</button>
  </article>
  <article class="card" data-cat="puzzle" data-name="tic tac toe">
   <div class="emoji">⭕</div><h3>Tic-Tac-Toe</h3>
   <p>Challenge yourself in this classic game.</p>
   <button class="play" onclick="openGame('tic')">PLAY NOW</button>
  </article>
  <article class="card" data-cat="brain" data-name="memory match">
   <div class="emoji">🧠</div><h3>Memory Match</h3>
   <p>Find matching emoji pairs.</p>
   <button class="play" onclick="openGame('memory')">PLAY NOW</button>
  </article>
  <article class="card" data-cat="arcade" data-name="reaction test">
   <div class="emoji">⚡</div><h3>Reaction Test</h3>
   <p>Test how quickly you react.</p>
   <button class="play" onclick="openGame('reaction')">PLAY NOW</button>
  </article>
  <article class="card" data-cat="brain" data-name="math challenge">
   <div class="emoji">🔢</div><h3>Math Challenge</h3>
   <p>Solve quick maths questions.</p>
   <button class="play" onclick="openGame('math')">PLAY NOW</button>
  </article>
 </div>
</section>

<section class="game-area" id="gameArea">
 <button class="play back" onclick="closeGame()">← Back to Games</button>
 <h2 id="gameTitle">Game</h2>
 <div id="gameContent"></div>
</section>

<footer>
 <h3>🎮 GAME ZONE</h3>
 <p>Free games. Fun challenges. Play anytime.</p>
 <p>© <span id="year"></span> GAME ZONE. All rights reserved.</p>
</footer>

<script>
const area=document.getElementById("gameArea");
const content=document.getElementById("gameContent");
const title=document.getElementById("gameTitle");
let snakeTimer=null;
let reactionTimer=null;

document.getElementById("year").textContent=new Date().getFullYear();

document.querySelectorAll(".filter").forEach(btn=>{
 btn.onclick=()=>{
  document.querySelectorAll(".filter").forEach(b=>b.classList.remove("active"));
  btn.classList.add("active");
  filterGames();
 };
});

document.getElementById("search").addEventListener("input",filterGames);

function filterGames(){
 const q=document.getElementById("search").value.toLowerCase();
 const cat=document.querySelector(".filter.active").dataset.cat;
 document.querySelectorAll(".card").forEach(card=>{
  card.style.display=
   (cat==="all"||card.dataset.cat===cat)&&
   card.dataset.name.includes(q)?"block":"none";
 });
}

function openGame(name){
 stopGames();
 area.style.display="block";
 area.scrollIntoView({behavior:"smooth"});
 content.innerHTML="";
 const names={snake:"🐍 Snake Game",tic:"⭕ Tic-Tac-Toe",
 memory:"🧠 Memory Match",reaction:"⚡ Reaction Test",
 math:"🔢 Math Challenge"};
 title.textContent=names[name];
 if(name==="snake") snakeGame();
 if(name==="tic") ticGame();
 if(name==="memory") memoryGame();
 if(name==="reaction") reactionGame();
 if(name==="math") mathGame();
}

function closeGame(){
 stopGames();
 area.style.display="none";
 document.getElementById("games").scrollIntoView({behavior:"smooth"});
}
function stopGames(){
 clearInterval(snakeTimer);
 clearTimeout(reactionTimer);
 snakeTimer=null;reactionTimer=null;
}

/* TIC TAC TOE */
function ticGame(){
 content.innerHTML=`
 <p id="ticStatus">Your turn: X</p>
 <div class="board" id="board"></div>
 <button class="action" onclick="ticGame()">Restart</button>`;
 let cells=Array(9).fill("");
 let turn="X",done=false;
 const wins=[[0,1,2],[3,4,5],[6,7,8],[0,3,6],
 [1,4,7],[2,5,8],[0,4,8],[2,4,6]];
 const board=document.getElementById("board");
 cells.forEach((_,i)=>{
  const b=document.createElement("button");
  b.className="cell";b.onclick=()=>{
   if(done||cells[i])return;
   cells[i]=turn;b.textContent=turn;
   if(wins.some(w=>w.every(k=>cells[k]===turn))){
    done=true;document.getElementById("ticStatus").textContent=turn+" wins!";
   }else if(cells.every(Boolean)){
    done=true;document.getElementById("ticStatus").textContent="It's a draw!";
   }else{
    turn=turn==="X"?"O":"X";
    document.getElementById("ticStatus").textContent="Your turn: "+turn;
   }
  };
  board.appendChild(b);
 });
}

/* MEMORY MATCH */
function memoryGame(){
 content.innerHTML=`<p id="memStatus">Find all matching pairs!</p>
 <div class="memory" id="memoryBoard"></div>
 <button class="action" onclick="memoryGame()">Restart</button>`;
 const emojis=["🍎","🚀","🎮","⭐","🍎","🚀","🎮","⭐"];
 const shuffled=emojis.sort(()=>Math.random()-.5);
 let first=null,lock=false,moves=0,matched=0;
 const board=document.getElementById("memoryBoard");
 shuffled.forEach((emoji,i)=>{
  const b=document.createElement("button");
  b.textContent="?";
  b.onclick=()=>{
   if(lock||b.dataset.done||b===first)return;
   b.textContent=emoji;
   if(!first){first=b;return}
   moves++;
   if(first.textContent===b.textContent){
    first.dataset.done="1";b.dataset.done="1";
    matched+=2;first=null;
    document.getElementById("memStatus").textContent=
     matched===8?"You won in "+moves+" moves!":"Moves: "+moves;
   }else{
    lock=true;const old=first;first=null;
    setTimeout(()=>{old.textContent="?";b.textContent="?";lock=false},650);
   }
  };
  board.appendChild(b);
 });
}

/* REACTION TEST */
function reactionGame(){
 content.innerHTML=`
 <p>Tap the box when it turns green.</p>
 <div id="reactionBox">TAP TO START</div>
 <p id="reactionResult" aria-live="polite"></p>`;
 const box=document.getElementById("reactionBox");
 const result=document.getElementById("reactionResult");
 let start=0,ready=false,waiting=false;
 box.onclick=()=>{
  if(!waiting&&!ready){
   waiting=true;box.textContent="Wait for green...";
   box.className="wait";
   reactionTimer=setTimeout(()=>{
    ready=true;waiting=false;start=Date.now();
    box.textContent="TAP NOW!";box.className="ready";
   },1200+Math.random()*2500);
  }else if(waiting){
   clearTimeout(reactionTimer);waiting=false;
   box.className="";box.textContent="Too early! Try again";
  }else if(ready){
   result.textContent="Your reaction time: "+(Date.now()-start)+" ms";
   ready=false;box.className="";box.textContent="Tap to try again";
  }
 };
}

/* MATH CHALLENGE */
function mathGame(){
 let score=0,answer=0;
 content.innerHTML=`
 <h3 id="mathQuestion"></h3>
 <input id="mathAnswer" type="number" placeholder="Your answer">
 <br><button class="action" id="mathSubmit">Submit</button>
 <p id="mathStatus">Score: 0</p>`;
 function next(){
  const a=Math.floor(Math.random()*20)+1;
  const b=Math.floor(Math.random()*20)+1;
  answer=a+b;
  document.getElementById("mathQuestion").textContent=a+" + "+b+" = ?";
  document.getElementById("mathAnswer").value="";
 }
 document.getElementById("mathSubmit").onclick=()=>{
  const field=document.getElementById("mathAnswer");
  if(field.value==="")return;
  if(Number(field.value)===answer)score++;
  else score=Math.max(0,score-1);
  document.getElementById("mathStatus").textContent="Score: "+score;
  next();
 };
 next();
}

/* SNAKE GAME */
function snakeGame(){
 content.innerHTML=`
 <p>Use arrow keys or the buttons to move.</p>
 <canvas id="snakeCanvas" width="300" height="300"></canvas>
 <p id="snakeScore">Score: 0</p>
 <div>
 <button class="action" onclick="snakeTurn(0,-1)">↑</button><br>
 <button class="action" onclick="snakeTurn(-1,0)">←</button>
 <button class="action" onclick="snakeTurn(0,1)">↓</button>
 <button class="action" onclick="snakeTurn(1,0)">→</button>
 </div>
 <button class="action" onclick="snakeGame()">Restart</button>`;
 const canvas=document.getElementById("snakeCanvas");
 const ctx=canvas.getContext("2d");
 const size=15;
 let snake=[{x:10,y:10}],dir={x:1,y:0};
 let food={x:5,y:5},score=0,over=false;
 function draw(){
  ctx.fillStyle="#050a12";ctx.fillRect(0,0,300,300);
  ctx.fillStyle="#ffca55";
  ctx.fillRect(food.x*size,food.y*size,size-2,size-2);
  ctx.fillStyle="#42f5a7";
  snake.forEach(p=>ctx.fillRect(p.x*size,p.y*size,size-2,size-2));
 }
 function turn(x,y){
  if(x!==-dir.x||y!==-dir.y)dir={x,y};
 }
 window.snakeTurn=turn;
 window.onkeydown=e=>{
  const map={ArrowUp:[0,-1],ArrowDown:[0,1],
  ArrowLeft:[-1,0],ArrowRight:[1,0]};
  if(map[e.key]){e.preventDefault();turn(...map[e.key]);}
 };
 function tick(){
  if(over)return;
  const head={x:snake[0].x+dir.x,y:snake[0].y+dir.y};
  const eating=head.x===food.x&&head.y===food.y;
  const body=eating?snake:snake.slice(0,-1);
  if(head.x<0||head.y<0||head.x>=20||head.y>=20||
   body.some(p=>p.x===head.x&&p.y===head.y)){
   over=true;clearInterval(snakeTimer);
   document.getElementById("snakeScore").textContent=
    "Game over! Final score: "+score;
   return;
  }
  snake.unshift(head);
  if(eating){
   score+=10;
   document.getElementById("snakeScore").textContent="Score: "+score;
   do{food={x:Math.floor(Math.random()*20),y:Math.floor(Math.random()*20)}}
   while(snake.some(p=>p.x===food.x&&p.y===food.y));
  }else snake.pop();
  draw();
 }
 draw();
 snakeTimer=setInterval(tick,140);
}
</script>
</body>
</html>
