# Owfy-widget
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Owfy Ultimate Super Widget</title>

<style>
:root{
  --accent:#00eaff;
  --accent2:#ff4dd2;
  --bg:#0d0d0d;
  --card:rgba(255,255,255,0.05);
  --glass:rgba(255,255,255,0.06);
  --text:#fff;
}

*{box-sizing:border-box;margin:0;padding:0;}
body{
  font-family:Arial,sans-serif;
  background:var(--bg);
  color:var(--text);
  overflow-x:hidden;
}

/* SPLASH SCREEN */
#splash{
  position:fixed;inset:0;background:linear-gradient(135deg,#071022,#0b1630);
  display:flex;align-items:center;justify-content:center;flex-direction:column;z-index:9999;
}
.logoCircle{
  width:110px;height:110px;border-radius:26px;background:linear-gradient(135deg,var(--accent),var(--accent2));
  display:flex;align-items:center;justify-content:center;box-shadow:0 10px 30px rgba(0,0,0,0.6);
}
.logoCircle img{width:72px;height:72px;}
.splashText{margin-top:12px;color:rgba(255,255,255,0.9);font-weight:600;}
body.ready #splash{opacity:0;pointer-events:none;transition:opacity .6s}

/* MAIN CONTAINER */
.container{max-width:980px;margin:18px auto;padding:16px;}
.header{display:flex;align-items:center;gap:12px;justify-content:space-between;}
.brand{display:flex;align-items:center;gap:10px;}
.brand .miniLogo{width:44px;height:44px;border-radius:10px;background:linear-gradient(90deg,var(--accent),#00b3ff);display:flex;align-items:center;justify-content:center;box-shadow:0 6px 18px rgba(0,0,0,0.4);}
.brand h1{font-size:18px;}
.controls{display:flex;gap:8px;align-items:center;}

/* Tabs */
.tabs{display:flex;gap:8px;margin-top:16px;}
.tab{flex:1;padding:10px;border-radius:12px;background:var(--card);text-align:center;cursor:pointer;font-weight:600;}
.tab.active{box-shadow:0 8px 30px rgba(0,0,0,0.5);background:linear-gradient(90deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));}

/* Main Card */
.mainCard{margin-top:14px;padding:16px;border-radius:14px;background:linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));box-shadow:0 10px 30px rgba(0,0,0,0.5);}

/* Video */
video{width:100%;max-width:520px;border-radius:12px;background:#000;box-shadow:0 8px 20px rgba(0,0,0,0.6);}

/* Buttons */
button{padding:10px 14px;border-radius:12px;border:none;cursor:pointer;font-weight:700;color:white;background:linear-gradient(90deg,var(--accent),#00b3ff);box-shadow:0 8px 20px rgba(0,0,0,0.4);transition:.2s;}
button.red{background:linear-gradient(90deg,#ff416c,#ff4b2b);}
button:hover{transform:scale(1.08);}

/* Fun Zone */
.funGrid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:14px;}
.funCard{padding:12px;border-radius:12px;background:var(--glass);min-height:90px;display:flex;flex-direction:column;justify-content:center;}

/* Reactions */
.reactions{display:flex;gap:10px;margin-top:10px;font-size:26px;justify-content:center;}

/* Settings */
.settings{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:12px;}
.input,select{width:100%;padding:10px;border-radius:10px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:inherit;}

/* Neon Background Animation */
#neonBG{
  position:fixed;inset:0;z-index:-1;background:#0d0d0d;overflow:hidden;
}
.neonDot{
  position:absolute;width:6px;height:6px;border-radius:50%;background:var(--accent);opacity:0.7;
  animation:float 10s linear infinite;
}
@keyframes float{
  0%{transform:translateY(0px);}
  50%{transform:translateY(-80px);}
  100%{transform:translateY(0px);}
}

/* Typing simulation */
#typingSim{margin-top:10px;font-size:16px;min-height:40px;color:#ffb347;}

/* Music Visualizer */
#musicVis{display:flex;gap:3px;margin-top:10px;justify-content:center;}
.visBar{width:6px;height:20px;background:var(--accent2);animation:visAnim 1s linear infinite alternate;}
.visBar:nth-child(2){animation-delay:0.1s;}
.visBar:nth-child(3){animation-delay:0.2s;}
.visBar:nth-child(4){animation-delay:0.3s;}
.visBar:nth-child(5){animation-delay:0.4s;}
@keyframes visAnim{0%{height:10px}50%{height:40px}100%{height:10px}}

/* Responsive */
@media (max-width:720px){.funGrid{grid-template-columns:1fr;}video{max-width:100%;}}
</style>
</head>
<body>

<!-- Neon Background -->
<div id="neonBG"></div>

<!-- Splash -->
<div id="splash">
  <div class="logoCircle">
    <img src="data:image/svg+xml;utf8,
    <svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 120 120'>
      <rect rx='20' width='120' height='120' fill='%2300eaff'/>
      <text x='50%' y='55%' font-size='52' text-anchor='middle' font-family='Arial' fill='%23ffffff' dy='.35em'>Ow</text>
    </svg>" alt="Owfy">
  </div>
  <div class="splashText">Owfy — preparing your super widget...</div>
</div>

<div class="container">
  <div class="header">
    <div class="brand">
      <div class="miniLogo">
        <svg width="28" height="28" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10" fill="white" opacity="0.12"/></svg>
      </div>
      <div>
        <h1>Owfy Super Widget</h1>
        <div class="small">Real Calls • Fun • Neon Effects</div>
      </div>
    </div>

    <div class="controls">
      <label class="small" style="margin-right:6px">Theme</label>
      <select id="themeSel" class="input" onchange="applyTheme()" style="padding:8px;border-radius:8px">
        <option value="neon">Neon</option>
        <option value="glass">Glass (iOS)</option>
        <option value="entertain">Entertainment</option>
        <option value="romantic">Romantic</option>
        <option value="minimal">Minimal</option>
      </select>
      <button class="btn" onclick="toggleDarkLight()" style="margin-left:8px">Auto Dark/Light</button>
    </div>
  </div>

  <!-- Tabs -->
  <div class="tabs" role="tablist" aria-label="Widget Tabs">
    <div class="tab active" data-tab="call" onclick="openTab('call')">Call</div>
    <div class="tab" data-tab="fun" onclick="openTab('fun')">Fun</div>
    <div class="tab" data-tab="settings" onclick="openTab('settings')">Settings</div>
  </div>

  <div class="mainCard" id="tab-call">
    <div class="streams">
      <video id="local" autoplay playsinline muted></video>
      <video id="remote" autoplay playsinline></video>
    </div>
    <div class="callControls">
      <button class="btn" onclick="startCall()">Start Call</button>
      <button class="btn red" onclick="endCall()">End Call</button>
      <label style="display:flex;align-items:center;gap:8px" class="small">
        <input type="checkbox" id="voiceOnly" onchange="toggleVoiceOnly()" /> Voice Only Mode
      </label>
      <button class="btn" onclick="toggleMic()" id="micBtn">Mute Mic</button>
      <button class="btn" onclick="toggleCam()" id="camBtn">Camera Off</button>
    </div>
    <div style="margin-top:12px">
      <input id="roomId" class="input" placeholder="Room ID (e.g. user123)" />
      <div class="small" style="margin-top:8px">Embed via iframe with unique room id.</div>
    </div>
    <div id="reactionsArea" class="reactions"></div>
    <div id="typingSim"></div>
    <div id="musicVis">
      <div class="visBar"></div><div class="visBar"></div><div class="visBar"></div><div class="visBar"></div><div class="visBar"></div>
    </div>
  </div>

  <div class="mainCard" id="tab-fun" style="display:none">
    <div class="funGrid">
      <div class="funCard">
        <div style="font-weight:800">Jokes</div>
        <div class="small" style="margin-top:8px">Tap below for random jokes</div>
        <button class="btn funBtn" style="margin-top:10px" onclick="showJoke()">Tell Joke</button>
      </div>
      <div class="funCard">
        <div style="font-weight:800">Quotes</div>
        <div class="small" style="margin-top:8px">Motivation & lines</div>
        <button class="btn funBtn" style="margin-top:10px" onclick="showQuote()">Show Quote</button>
      </div>
      <div class="funCard">
        <div style="font-weight:800">Masti Lines</div>
        <div class="small" style="margin-top:8px">Fun phrases for chat</div>
        <button class="btn funBtn" style="margin-top:10px" onclick="showMasti()">Masti Line</button>
      </div>
      <div class="funCard">
        <div style="font-weight:800">Music Player</div>
        <div class="small" style="margin-top:8px">Play background music</div>
        <button class="btn funBtn" style="margin-top:10px" onclick="toggleMusic()">Play / Pause</button>
      </div>
    </div>
    <div style="margin-top:14px;padding:12px;border-radius:10px;background:rgba(255,255,255,0.02)">
      <div id="funOutput" style="font-size:18px;min-height:40px">Click any fun button to see content here.</div>
      <div style="margin-top:10px" class="reactions">
        <button class="btn emojiBtn" onclick="sendReaction('❤️')">❤️</button>
        <button class="btn emojiBtn" onclick="sendReaction('😂')">😂</button>
        <button class="btn emojiBtn" onclick="sendReaction('🔥')">🔥</button>
        <button class="btn emojiBtn" onclick="sendReaction('👍')">👍</button>
      </div>
    </div>
  </div>

  <div class="mainCard" id="tab-settings" style="display:none">
    <div class="settings">
      <div>
        <label class="small">Custom Owfy Logo Text</label>
        <input id="logoText" class="input" placeholder="Owfy" />
      </div>
      <div>
        <label class="small">Auto theme on load</label>
        <select id="autoTheme" class="input">
          <option value="neon">Neon</option>
          <option value="glass">Glass</option>
          <option value="entertain">Entertainment</option>
          <option value="romantic">Romantic</option>
          <option value="minimal">Minimal</option>
        </select>
      </div>
      <div style="grid-column:1 / -1;margin-top:10px">
        <label class="small">Advanced: TURN URL</label>
        <input id="turnUrl" class="input" placeholder="turn:your-turn-server:3478" />
      </div>
      <div style="grid-column:1 / -1;margin-top:10px">
        <button class="btn" onclick="applySettings()">Save Settings</button>
      </div>
    </div>
  </div>
</div>

<!-- Background Music -->
<audio id="bgMusic" loop preload="none">
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>

<script>
// SPLASH
setTimeout(()=> document.body.classList.add('ready'),900);
window.addEventListener('load',()=>{setTimeout(()=>{const s=document.getElementById('splash');if(s)s.style.display='none';},800);});

// NEON DOTS
for(let i=0;i<30;i++){
  const dot=document.createElement('div');
  dot.classList.add('neonDot');
  dot.style.left=Math.random()*window.innerWidth+'px';
  dot.style.top=Math.random()*window.innerHeight+'px';
  dot.style.animationDuration=(5+Math.random()*5)+'s';
  document.getElementById('neonBG').appendChild(dot);
}

// Tabs
function openTab(name){
  document.querySelectorAll('.tab').forEach(t=>t.classList.toggle('active', t.dataset.tab===name));
  document.getElementById('tab-call').style.display=name==='call'?'block':'none';
  document.getElementById('tab-fun').style.display=name==='fun'?'block':'none';
  document.getElementById('tab-settings').style.display=name==='settings'?'block':'none';
}

// Theme
function applyTheme(){const v=document.getElementById('themeSel').value;document.body.className=v;}

// Dark/light auto
function toggleDarkLight(){if(window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches){alert('OS dark mode');}else{let c=document.body.className;document.body.className=c==='minimal'?'neon':'minimal';}}

// Reactions
function sendReaction(e){const a=document.getElementById('reactionsArea');a.innerHTML='<span style="font-size:34px">'+e+'</span>';setTimeout(()=>a.innerHTML='',1400);}

// Typing simulation in fun tab
const typingMessages=["Owfy rocks!","Have fun with your friends!","Music is life!","Emoji time!"];
let typingIndex=0;
function typeSim(){const el=document.getElementById('typingSim');if(!el)return;el.innerText='';let msg=typingMessages[typingIndex];let i=0;const interval=setInterval(()=>{el.innerText=msg.slice(0,i);i++;if(i>msg.length){clearInterval(interval);typingIndex=(typingIndex+1)%typingMessages.length;setTimeout(typeSim,2000);}},80);}typeSim();

// Call
let pc=null,localStream=null,remoteStream=null,isVoiceOnly=false;
const configBase={iceServers:[{urls:'stun:stun.l.google.com:19302'}]};
async function startCall(){
try{
const room=(document.getElementById('roomId').value||'owfy_room').trim();
const constraints=isVoiceOnly?{audio:true,video:false}:{audio:true,video:{width:640,height:480}};
localStream=await navigator.mediaDevices.getUserMedia(constraints);
document.getElementById('local').srcObject=localStream;
pc=new RTCPeerConnection(configBase);
localStream.getTracks().forEach(t=>pc.addTrack(t,localStream));
pc.ontrack=e=>{remoteStream=e.streams[0];document.getElementById('remote').srcObject=remoteStream;}
const offer=await pc.createOffer();await pc.setLocalDescription(offer);alert('Call started (demo loopback)');}
catch(e){alert('Media error:'+e.message);}
}
function endCall(){if(pc){pc.close();pc=null;}if(localStream){localStream.getTracks().forEach(t=>t.stop());localStream=null;}document.getElementById('local').srcObject=null;document.getElementById('remote').srcObject=null;alert('Call ended');}
function toggleVoiceOnly(){isVoiceOnly=document.getElementById('voiceOnly').checked;}
function toggleMic(){if(!localStream)return;const t=localStream.getAudioTracks()[0];if(!t)return;t.enabled=!t.enabled;document.getElementById('micBtn').innerText=t.enabled?'Mute Mic':'Unmute Mic';}
function toggleCam(){if(!localStream)return;const v=localStream.getVideoTracks()[0];if(!v)return;v.enabled=!v.enabled;document.getElementById('camBtn').innerText=v.enabled?'Camera Off':'Camera On';}

// Fun content
const jokes=["Signal: Thoda space do 😂","Mobile: Charger chahiye ⚡","Internet slow 😅"];
const quotes=["Ch<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Owfy Ultimate Super Widget</title>

<style>
:root{
  --accent:#00eaff;
  --accent2:#ff4dd2;
  --bg:#0d0d0d;
  --card:rgba(255,255,255,0.05);
  --glass:rgba(255,255,255,0.06);
  --text:#fff;
}

*{box-sizing:border-box;margin:0;padding:0;}
body{
  font-family:Arial,sans-serif;
  background:var(--bg);
  color:var(--text);
  overflow-x:hidden;
}

/* SPLASH SCREEN */
#splash{
  position:fixed;inset:0;background:linear-gradient(135deg,#071022,#0b1630);
  display:flex;align-items:center;justify-content:center;flex-direction:column;z-index:9999;
}
.logoCircle{
  width:110px;height:110px;border-radius:26px;background:linear-gradient(135deg,var(--accent),var(--accent2));
  display:flex;align-items:center;justify-content:center;box-shadow:0 10px 30px rgba(0,0,0,0.6);
}
.logoCircle img{width:72px;height:72px;}
.splashText{margin-top:12px;color:rgba(255,255,255,0.9);font-weight:600;}
body.ready #splash{opacity:0;pointer-events:none;transition:opacity .6s}

/* MAIN CONTAINER */
.container{max-width:980px;margin:18px auto;padding:16px;}
.header{display:flex;align-items:center;gap:12px;justify-content:space-between;}
.brand{display:flex;align-items:center;gap:10px;}
.brand .miniLogo{width:44px;height:44px;border-radius:10px;background:linear-gradient(90deg,var(--accent),#00b3ff);display:flex;align-items:center;justify-content:center;box-shadow:0 6px 18px rgba(0,0,0,0.4);}
.brand h1{font-size:18px;}
.controls{display:flex;gap:8px;align-items:center;}

/* Tabs */
.tabs{display:flex;gap:8px;margin-top:16px;}
.tab{flex:1;padding:10px;border-radius:12px;background:var(--card);text-align:center;cursor:pointer;font-weight:600;}
.tab.active{box-shadow:0 8px 30px rgba(0,0,0,0.5);background:linear-gradient(90deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));}

/* Main Card */
.mainCard{margin-top:14px;padding:16px;border-radius:14px;background:linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));box-shadow:0 10px 30px rgba(0,0,0,0.5);}

/* Video */
video{width:100%;max-width:520px;border-radius:12px;background:#000;box-shadow:0 8px 20px rgba(0,0,0,0.6);}

/* Buttons */
button{padding:10px 14px;border-radius:12px;border:none;cursor:pointer;font-weight:700;color:white;background:linear-gradient(90deg,var(--accent),#00b3ff);box-shadow:0 8px 20px rgba(0,0,0,0.4);transition:.2s;}
button.red{background:linear-gradient(90deg,#ff416c,#ff4b2b);}
button:hover{transform:scale(1.08);}

/* Fun Zone */
.funGrid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:14px;}
.funCard{padding:12px;border-radius:12px;background:var(--glass);min-height:90px;display:flex;flex-direction:column;justify-content:center;}

/* Reactions */
.reactions{display:flex;gap:10px;margin-top:10px;font-size:26px;justify-content:center;}

/* Settings */
.settings{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:12px;}
.input,select{width:100%;padding:10px;border-radius:10px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:inherit;}

/* Neon Background Animation */
#neonBG{
  position:fixed;inset:0;z-index:-1;background:#0d0d0d;overflow:hidden;
}
.neonDot{
  position:absolute;width:6px;height:6px;border-radius:50%;background:var(--accent);opacity:0.7;
  animation:float 10s linear infinite;
}
@keyframes float{
  0%{transform:translateY(0px);}
  50%{transform:translateY(-80px);}
  100%{transform:translateY(0px);}
}

/* Typing simulation */
#typingSim{margin-top:10px;font-size:16px;min-height:40px;color:#ffb347;}

/* Music Visualizer */
#musicVis{display:flex;gap:3px;margin-top:10px;justify-content:center;}
.visBar{width:6px;height:20px;background:var(--accent2);animation:visAnim 1s linear infinite alternate;}
.visBar:nth-child(2){animation-delay:0.1s;}
.visBar:nth-child(3){animation-delay:0.2s;}
.visBar:nth-child(4){animation-delay:0.3s;}
.visBar:nth-child(5){animation-delay:0.4s;}
@keyframes visAnim{0%{height:10px}50%{height:40px}100%{height:10px}}

/* Responsive */
@media (max-width:720px){.funGrid{grid-template-columns:1fr;}video{max-width:100%;}}
</style>
</head>
<body>

<!-- Neon Background -->
<div id="neonBG"></div>

<!-- Splash -->
<div id="splash">
  <div class="logoCircle">
    <img src="data:image/svg+xml;utf8,
    <svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 120 120'>
      <rect rx='20' width='120' height='120' fill='%2300eaff'/>
      <text x='50%' y='55%' font-size='52' text-anchor='middle' font-family='Arial' fill='%23ffffff' dy='.35em'>Ow</text>
    </svg>" alt="Owfy">
  </div>
  <div class="splashText">Owfy — preparing your super widget...</div>
</div>

<div class="container">
  <div class="header">
    <div class="brand">
      <div class="miniLogo">
        <svg width="28" height="28" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10" fill="white" opacity="0.12"/></svg>
      </div>
      <div>
        <h1>Owfy Super Widget</h1>
        <div class="small">Real Calls • Fun • Neon Effects</div>
      </div>
    </div>

    <div class="controls">
      <label class="small" style="margin-right:6px">Theme</label>
      <select id="themeSel" class="input" onchange="applyTheme()" style="padding:8px;border-radius:8px">
        <option value="neon">Neon</option>
        <option value="glass">Glass (iOS)</option>
        <option value="entertain">Entertainment</option>
        <option value="romantic">Romantic</option>
        <option value="minimal">Minimal</option>
      </select>
      <button class="btn" onclick="toggleDarkLight()" style="margin-left:8px">Auto Dark/Light</button>
    </div>
  </div>

  <!-- Tabs -->
  <div class="tabs" role="tablist" aria-label="Widget Tabs">
    <div class="tab active" data-tab="call" onclick="openTab('call')">Call</div>
    <div class="tab" data-tab="fun" onclick="openTab('fun')">Fun</div>
    <div class="tab" data-tab="settings" onclick="openTab('settings')">Settings</div>
  </div>

  <div class="mainCard" id="tab-call">
    <div class="streams">
      <video id="local" autoplay playsinline muted></video>
      <video id="remote" autoplay playsinline></video>
    </div>
    <div class="callControls">
      <button class="btn" onclick="startCall()">Start Call</button>
      <button class="btn red" onclick="endCall()">End Call</button>
      <label style="display:flex;align-items:center;gap:8px" class="small">
        <input type="checkbox" id="voiceOnly" onchange="toggleVoiceOnly()" /> Voice Only Mode
      </label>
      <button class="btn" onclick="toggleMic()" id="micBtn">Mute Mic</button>
      <button class="btn" onclick="toggleCam()" id="camBtn">Camera Off</button>
    </div>
    <div style="margin-top:12px">
      <input id="roomId" class="input" placeholder="Room ID (e.g. user123)" />
      <div class="small" style="margin-top:8px">Embed via iframe with unique room id.</div>
    </div>
    <div id="reactionsArea" class="reactions"></div>
    <div id="typingSim"></div>
    <div id="musicVis">
      <div class="visBar"></div><div class="visBar"></div><div class="visBar"></div><div class="visBar"></div><div class="visBar"></div>
    </div>
  </div>

  <div class="mainCard" id="tab-fun" style="display:none">
    <div class="funGrid">
      <div class="funCard">
        <div style="font-weight:800">Jokes</div>
        <div class="small" style="margin-top:8px">Tap below for random jokes</div>
        <button class="btn funBtn" style="margin-top:10px" onclick="showJoke()">Tell Joke</button>
      </div>
      <div class="funCard">
        <div style="font-weight:800">Quotes</div>
        <div class="small" style="margin-top:8px">Motivation & lines</div>
        <button class="btn funBtn" style="margin-top:10px" onclick="showQuote()">Show Quote</button>
      </div>
      <div class="funCard">
        <div style="font-weight:800">Masti Lines</div>
        <div class="small" style="margin-top:8px">Fun phrases for chat</div>
        <button class="btn funBtn" style="margin-top:10px" onclick="showMasti()">Masti Line</button>
      </div>
      <div class="funCard">
        <div style="font-weight:800">Music Player</div>
        <div class="small" style="margin-top:8px">Play background music</div>
        <button class="btn funBtn" style="margin-top:10px" onclick="toggleMusic()">Play / Pause</button>
      </div>
    </div>
    <div style="margin-top:14px;padding:12px;border-radius:10px;background:rgba(255,255,255,0.02)">
      <div id="funOutput" style="font-size:18px;min-height:40px">Click any fun button to see content here.</div>
      <div style="margin-top:10px" class="reactions">
        <button class="btn emojiBtn" onclick="sendReaction('❤️')">❤️</button>
        <button class="btn emojiBtn" onclick="sendReaction('😂')">😂</button>
        <button class="btn emojiBtn" onclick="sendReaction('🔥')">🔥</button>
        <button class="btn emojiBtn" onclick="sendReaction('👍')">👍</button>
      </div>
    </div>
  </div>

  <div class="mainCard" id="tab-settings" style="display:none">
    <div class="settings">
      <div>
        <label class="small">Custom Owfy Logo Text</label>
        <input id="logoText" class="input" placeholder="Owfy" />
      </div>
      <div>
        <label class="small">Auto theme on load</label>
        <select id="autoTheme" class="input">
          <option value="neon">Neon</option>
          <option value="glass">Glass</option>
          <option value="entertain">Entertainment</option>
          <option value="romantic">Romantic</option>
          <option value="minimal">Minimal</option>
        </select>
      </div>
      <div style="grid-column:1 / -1;margin-top:10px">
        <label class="small">Advanced: TURN URL</label>
        <input id="turnUrl" class="input" placeholder="turn:your-turn-server:3478" />
      </div>
      <div style="grid-column:1 / -1;margin-top:10px">
        <button class="btn" onclick="applySettings()">Save Settings</button>
      </div>
    </div>
  </div>
</div>

<!-- Background Music -->
<audio id="bgMusic" loop preload="none">
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>

<script>
// SPLASH
setTimeout(()=> document.body.classList.add('ready'),900);
window.addEventListener('load',()=>{setTimeout(()=>{const s=document.getElementById('splash');if(s)s.style.display='none';},800);});

// NEON DOTS
for(let i=0;i<30;i++){
  const dot=document.createElement('div');
  dot.classList.add('neonDot');
  dot.style.left=Math.random()*window.innerWidth+'px';
  dot.style.top=Math.random()*window.innerHeight+'px';
  dot.style.animationDuration=(5+Math.random()*5)+'s';
  document.getElementById('neonBG').appendChild(dot);
}

// Tabs
function openTab(name){
  document.querySelectorAll('.tab').forEach(t=>t.classList.toggle('active', t.dataset.tab===name));
  document.getElementById('tab-call').style.display=name==='call'?'block':'none';
  document.getElementById('tab-fun').style.display=name==='fun'?'block':'none';
  document.getElementById('tab-settings').style.display=name==='settings'?'block':'none';
}

// Theme
function applyTheme(){const v=document.getElementById('themeSel').value;document.body.className=v;}

// Dark/light auto
function toggleDarkLight(){if(window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches){alert('OS dark mode');}else{let c=document.body.className;document.body.className=c==='minimal'?'neon':'minimal';}}

// Reactions
function sendReaction(e){const a=document.getElementById('reactionsArea');a.innerHTML='<span style="font-size:34px">'+e+'</span>';setTimeout(()=>a.innerHTML='',1400);}

// Typing simulation in fun tab
const typingMessages=["Owfy rocks!","Have fun with your friends!","Music is life!","Emoji time!"];
let typingIndex=0;
function typeSim(){const el=document.getElementById('typingSim');if(!el)return;el.innerText='';let msg=typingMessages[typingIndex];let i=0;const interval=setInterval(()=>{el.innerText=msg.slice(0,i);i++;if(i>msg.length){clearInterval(interval);typingIndex=(typingIndex+1)%typingMessages.length;setTimeout(typeSim,2000);}},80);}typeSim();

// Call
let pc=null,localStream=null,remoteStream=null,isVoiceOnly=false;
const configBase={iceServers:[{urls:'stun:stun.l.google.com:19302'}]};
async function startCall(){
try{
const room=(document.getElementById('roomId').value||'owfy_room').trim();
const constraints=isVoiceOnly?{audio:true,video:false}:{audio:true,video:{width:640,height:480}};
localStream=await navigator.mediaDevices.getUserMedia(constraints);
document.getElementById('local').srcObject=localStream;
pc=new RTCPeerConnection(configBase);
localStream.getTracks().forEach(t=>pc.addTrack(t,localStream));
pc.ontrack=e=>{remoteStream=e.streams[0];document.getElementById('remote').srcObject=remoteStream;}
const offer=await pc.createOffer();await pc.setLocalDescription(offer);alert('Call started (demo loopback)');}
catch(e){alert('Media error:'+e.message);}
}
function endCall(){if(pc){pc.close();pc=null;}if(localStream){localStream.getTracks().forEach(t=>t.stop());localStream=null;}document.getElementById('local').srcObject=null;document.getElementById('remote').srcObject=null;alert('Call ended');}
function toggleVoiceOnly(){isVoiceOnly=document.getElementById('voiceOnly').checked;}
function toggleMic(){if(!localStream)return;const t=localStream.getAudioTracks()[0];if(!t)return;t.enabled=!t.enabled;document.getElementById('micBtn').innerText=t.enabled?'Mute Mic':'Unmute Mic';}
function toggleCam(){if(!localStream)return;const v=localStream.getVideoTracks()[0];if(!v)return;v.enabled=!v.enabled;document.getElementById('camBtn').innerText=v.enabled?'Camera Off':'Camera On';}

// Fun content
const jokes=["Signal: Thoda space do 😂","Mobile: Charger chahiye ⚡","Internet slow 😅"];
const quotes=["Ch
