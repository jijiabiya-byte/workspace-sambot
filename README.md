<!DOCTYPE html>
<html lang="en"><head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Dospace - Multiplayer Safe Space</title>
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
<style>body{font-family:system-ui;background:#0f172a;color:white}.msg{max-width:80%;padding:10px 14px;border-radius:18px;margin:6px 0}textarea{font-family:monospace}</style>
<script async crossorigin="anonymous" data-clerk-publishable-key="pk_test_PASTE_YOUR_KEY_HERE" src="https://cdn.jsdelivr.net/npm/@clerk/clerk-js@5/dist/clerk.browser.js"></script>
</head><body>
<header class="p-4 flex justify-between bg-slate-900 sticky top-0 z-10"><h1 class="text-2xl font-bold">🌌 Dospace</h1><div class="flex gap-2 items-center"><span id="players" class="text-xs bg-green-600 px-2 py-1 rounded-full">👤 1 Player</span><div id="user-button"></div></div></header>

<div id="login-screen" class="flex flex-col items-center p-6"><h2 class="text-2xl font-bold">Your Safe Space, Together</h2><p class="text-slate-400 mb-6">2 Player • 4 Player • Infinite Player</p><div id="sign-in"></div><p id="loading" class="text-violet-400 mt-4">Loading Clerk...</p></div>

<div id="app" class="hidden">
<nav class="flex gap-2 p-3 overflow-x-auto">
<button onclick="tab('multi')" class="bg-green-600 px-4 py-2 rounded-full whitespace-nowrap">👥 Multiplayer</button>
<button onclick="tab('chat')" class="bg-violet-600 px-4 py-2 rounded-full whitespace-nowrap">💬 Talk</button>
<button onclick="tab('games')" class="bg-slate-700 px-4 py-2 rounded-full whitespace-nowrap">🎮 Games</button>
<button onclick="tab('music')" class="bg-slate-700 px-4 py-2 rounded-full whitespace-nowrap">🎵 Music</button>
<button onclick="tab('create')" class="bg-slate-700 px-4 py-2 rounded-full whitespace-nowrap">🎨 Draw</button>
<button onclick="tab('code')" class="bg-slate-700 px-4 py-2 rounded-full whitespace-nowrap">💻 Code</button>
<button onclick="tab('breathe')" class="bg-slate-700 px-4 py-2 rounded-full whitespace-nowrap">🌬️ Breathe</button>
</nav>

<section id="multi" class="max-w-2xl mx-auto p-4">
<div class="bg-slate-800 p-5 rounded-3xl text-center">
<h2 class="text-xl font-bold">👥 Infinite Player Room</h2>
<p class="text-slate-400 text-sm">Create room and invite unlimited friends</p>
<button onclick="createRoom()" class="bg-green-600 w-full py-3 rounded-full font-bold mt-4">➕ Create Room (Host)</button>
<p id="roomCode" class="text-2xl font-bold text-green-400 my-3"></p>
<button onclick="copyCode()" class="bg-slate-700 px-4 py-2 rounded-full">📋 Copy Code</button>
<hr class="my-5 border-slate-700">
<input id="joinCode" placeholder="Paste friend's room code" class="w-full p-3 rounded-full text-black text-center">
<button onclick="joinRoom()" class="bg-violet-600 w-full py-3 rounded-full font-bold mt-2">🚪 Join Room</button>
<p id="status" class="text-yellow-400 mt-3 text-sm">Not connected - you are solo</p>
</div>
<div class="bg-slate-800 p-4 rounded-3xl mt-3"><b>Live Room Chat</b><div id="roomBox" class="h-40 overflow-y-auto my-2"></div>
<div class="flex gap-2"><input id="roomInp" placeholder="Message everyone..." class="flex-1 p-3 rounded-full text-black" onkeydown="if(event.key=='Enter')sendRoom()"><button onclick="sendRoom()" class="bg-green-600 px-4 rounded-full">Send</button></div></div>
</section>

<section id="chat" class="hidden max-w-2xl mx-auto p-4"><div id="box" class="h-[50vh] overflow-y-auto"></div><div class="flex gap-2 mt-3"><input id="inp" placeholder="Talk to chatbot privately..." class="flex-1 p-3 rounded-full text-black" onkeydown="if(event.key=='Enter')send()"><button onclick="send()" class="bg-violet-600 px-5 rounded-full font-bold">Send</button></div></section>

<section id="games" class="hidden max-w-2xl mx-auto p-4">
<h2 class="font-bold text-xl">🎮 Multiplayer Tic-Tac-Toe</h2><p class="text-slate-400 text-sm">First 2 players play, rest can watch infinite</p>
<div id="ttt" class="grid grid-cols-3 gap-2 mt-3"></div><button onclick="resetTTT(true)" class="bg-violet-600 w-full py-2 rounded-full mt-2">Restart Game for All</button>
<div class="bg-slate-800 p-4 rounded-2xl mt-4 text-center"><b>🫧 Bubble Pop Race</b><br><button onclick="pop(true)" class="text-7xl my-2">🫧</button><p>Your pops: <span id="pops">0</span></p></div>
</section>

<section id="music" class="hidden max-w-2xl mx-auto p-4"><h2 class="font-bold text-xl">🎵 Music Together</h2><div class="grid grid-cols-2 gap-3 mt-3"><button onclick="playTone('piano',true)" class="bg-slate-800 p-5 rounded-2xl">🎹 Piano for All</button><button onclick="playTone('lofi',true)" class="bg-slate-800 p-5 rounded-2xl">🎧 Lo-fi for All</button></div><button onclick="stopMusic(true)" class="bg-red-600 w-full py-3 rounded-full mt-3">Stop for All</button></section>

<section id="create" class="hidden max-w-2xl mx-auto p-4"><p class="text-slate-400">Draw together live 👥</p><input type="color" id="color" value="#a78bfa" class="w-12 h-10"><button onclick="clearDraw(true)" class="bg-red-600 px-3 py-2 rounded-full ml-2">Clear for All</button><canvas id="c" width="600" height="300" class="bg-white rounded-2xl w-full mt-3 touch-none"></canvas></section>

<section id="code" class="hidden max-w-4xl mx-auto p-4"><p class="text-slate-400">Code together live 💻 Everyone sees typing</p><div class="grid md:grid-cols-2 gap-3 mt-2"><textarea id="codeInput" oninput="broadcast({type:'code',data:this.value})" class="h-64 bg-black text-green-400 p-3 rounded-2xl" placeholder="<h1>Hello Team</h1>"></textarea><iframe id="preview" class="h-64 bg-white rounded-2xl w-full"></iframe></div><button onclick="runCode(true)" class="bg-violet-600 w-full py-3 rounded-full mt-2 font-bold">▶️ Run for All</button></section>

<section id="breathe" class="hidden text-center p-8"><div id="circle" class="w-40 h-40 bg-violet-500 rounded-full mx-auto flex items-center justify-center font-bold transition-all duration-[4000ms]">Ready?</div><button onclick="breathe()" class="bg-violet-600 px-6 py-3 rounded-full mt-8 font-bold">Breathe Together</button></section>
</div>

<script>
let peer,conns=[],myName='Player',isHost=false;
window.addEventListener('load',async()=>{await Clerk.load();loading.style.display='none';if(Clerk.user){myName=Clerk.user.firstName||'Player';document.getElementById('login-screen').style.display='none';app.classList.remove('hidden');Clerk.mountUserButton(document.getElementById('user-button'));add("Hi "+myName+" 🌌 Create a room to invite infinite friends!")}else Clerk.mountSignIn(document.getElementById('sign-in'))});
function tab(id){['multi','chat','games','music','create','code','breathe'].forEach(x=>document.getElementById(x).classList.add('hidden'));document.getElementById(id).classList.remove('hidden')}
function updatePlayers(){players.innerText='👥 '+(conns.length+1)+' Players';status.innerText=conns.length?'Connected with '+conns.length+' friend(s) ✓':'Solo - share code to invite'}
function broadcast(data){conns.forEach(c=>{if(c.open)c.send(data)})}
function handleData(d,fromConn){
 if(isHost) conns.forEach(c=>{if(c!==fromConn&&c.open)c.send(d)}); // host forwards to infinite players
 if(d.type=='chat') roomBox.innerHTML+=`<div><b class="text-green-400">${d.name}:</b> ${d.data}</div>`;
 if(d.type=='draw') drawLine(d.data);
 if(d.type=='clear') ctx.clearRect(0,0,c.width,c.height);
 if(d.type=='code') codeInput.value=d.data;
 if(d.type=='run') preview.srcdoc=codeInput.value;
 if(d.type=='ttt'){board=d.data;renderTTT()}
 if(d.type=='music') playTone(d.data,false);
 if(d.type=='stopMusic') stopMusic(false);
 roomBox.scrollTop=roomBox.scrollHeight;
}
function setupConn(conn){conns.push(conn);conn.on('open',updatePlayers);conn.on('data',d=>handleData(d,conn));conn.on('close',()=>{conns=conns.filter(c=>c!==conn);updatePlayers()})}
function createRoom(){isHost=true;let code='dospace-'+Math.floor(1000+Math.random()*9000);peer=new Peer(code);peer.on('open',id=>{roomCode.innerText=id;status.innerText='Room created! Share this code 👆'});peer.on('connection',setupConn)}
function joinRoom(){let code=joinCode.value.trim();if(!code)return alert('Paste code');peer=new Peer();peer.on('open',()=>{let conn=peer.connect(code);setupConn(conn);roomCode.innerText=code;status.innerText='Joining...'})}
function copyCode(){navigator.clipboard.writeText(roomCode.innerText);alert('Code copied! Send to friends')}
function sendRoom(){let v=roomInp.value.trim();if(!v)return;roomBox.innerHTML+=`<div><b class="text-violet-400">You:</b> ${v}</div>`;broadcast({type:'chat',name:myName,data:v});roomInp.value=''}
// Chatbot private
const box=document.getElementById('box');function add(t,me){box.innerHTML+=`<div class="flex ${me?'justify-end':''}"><div class="msg ${me?'bg-violet-600':'bg-slate-800'}">${t}</div></div>`}
function send(){let v=inp.value;if(!v)return;add(v,true);inp.value='';setTimeout(()=>add("I'm here with you. Invite friends in Multiplayer if you don't want to be alone 💜"),700)}
// Games
let board=Array(9).fill('❌'.length?'':'');board=Array(9).fill('');
function renderTTT(){ttt.innerHTML=board.map((v,i)=>`<button onclick="move(${i})" class="bg-slate-700 h-16 text-2xl rounded-xl">${v}</button>`).join('')}
function move(i){if(board[i])return;board[i]=board.filter(x=>x).length%2==0?'❌':'⭕';renderTTT();broadcast({type:'ttt',data:board})}
function resetTTT(sendAll){board=Array(9).fill('');renderTTT();if(sendAll)broadcast({type:'ttt',data:board})}renderTTT();
let popsN=0;function pop(){pops.innerText=++popsN}
// Music
let osc;function playTone(type,sendAll){stopMusic(false);if(sendAll)broadcast({type:'music',data:type});let ctxA=new AudioContext(),notes=[261,329,392,523],i=0;osc=setInterval(()=>{let o=ctxA.createOscillator(),g=ctxA.createGain();o.frequency.value=notes[i++%4];g.gain.value=.12;o.connect(g);g.connect(ctxA.destination);o.start();o.stop(ctxA.currentTime+1.2)},800)}
function stopMusic(sendAll){if(osc)clearInterval(osc);if(sendAll)broadcast({type:'stopMusic'})}
// Draw together
const c=document.getElementById('c'),ctx=c.getContext('2d');let drawing=false,last=null;
function drawLine(d){ctx.strokeStyle=d.color;ctx.lineWidth=4;ctx.lineCap='round';ctx.beginPath();ctx.moveTo(d.x1,d.y1);ctx.lineTo(d.x2,d.y2);ctx.stroke()}
function pos(e){let r=c.getBoundingClientRect();return[((e.touches?e.touches[0].clientX:e.clientX)-r.left)*c.width/r.width,((e.touches?e.touches[0].clientY:e.clientY)-r.top)*c.height/r.height]}
c.onmousedown=c.ontouchstart=e=>{drawing=true;last=pos(e)};
c.onmousemove=c.ontouchmove=e=>{if(!drawing)return;e.preventDefault();let p=pos(e);let d={x1:last[0],y1:last[1],x2:p[0],y2:p[1],color:color.value};drawLine(d);broadcast({type:'draw',data:d});last=p};
c.onmouseup=c.ontouchend=()=>drawing=false;
function clearDraw(sendAll){ctx.clearRect(0,0,c.width,c.height);if(sendAll)broadcast({type:'clear'})}
function runCode(sendAll){preview.srcdoc=codeInput.value;if(sendAll)broadcast({type:'run'})}
async function breathe(){let el=circle;for(let i=0;i<4;i++){el.innerText='In';el.style.transform='scale(1.4)';await new Promise(r=>setTimeout(r,4000));el.innerText='Out';el.style.transform='scale(1)';await new Promise(r=>setTimeout(r,4000))}}
</script></body></html>
