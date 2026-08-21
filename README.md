# Assistance-atomic-pour-t-l-phone-
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>NEXUS — Assistant</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;700&family=Rajdhani:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --void:#07070b;
    --steel:#1c1c26;
    --blood:#8b1e2b;
    --ember:#e8433a;
    --ash:#8d8a96;
    --bone:#e9e6e0;
    --glow: 0 0 24px rgba(232,67,58,.45);
  }
  *{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
  html,body{height:100%;}
  body{
    background:
      radial-gradient(ellipse at 50% 20%, rgba(139,30,43,.16), transparent 55%),
      radial-gradient(ellipse at 50% 100%, rgba(30,10,14,.5), transparent 60%),
      var(--void);
    color:var(--bone);
    font-family:'Rajdhani',sans-serif;
    min-height:100dvh;
    display:flex;
    flex-direction:column;
    overflow:hidden;
    position:relative;
  }
  /* texture bruit */
  body::before{
    content:'';
    position:fixed;inset:0;
    background-image:radial-gradient(circle at 1px 1px, rgba(255,255,255,.035) 1px, transparent 0);
    background-size:3px 3px;
    pointer-events:none;
    z-index:1;
  }

  header{
    padding:22px 20px 10px;
    text-align:center;
    letter-spacing:.35em;
    z-index:2;
  }
  header .brand{
    font-family:'Cinzel',serif;
    font-weight:700;
    font-size:15px;
    color:var(--bone);
  }
  header .brand span{color:var(--ember);}
  header .sub{
    margin-top:4px;
    font-size:10px;
    letter-spacing:.3em;
    color:var(--ash);
    text-transform:uppercase;
  }

  main{
    flex:1;
    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    gap:26px;
    padding:10px 24px 24px;
    z-index:2;
  }

  /* SIGIL / bouton micro central */
  .sigil-wrap{
    position:relative;
    width:200px;height:200px;
    display:flex;align-items:center;justify-content:center;
  }
  .ring{
    position:absolute;border-radius:50%;
    border:1px solid rgba(232,67,58,.25);
  }
  .ring.r1{width:100%;height:100%;animation:spin 18s linear infinite;}
  .ring.r2{width:78%;height:78%;border-style:dashed;border-color:rgba(232,67,58,.18);animation:spin 24s linear infinite reverse;}
  .ring.r3{width:58%;height:58%;border-color:rgba(232,67,58,.35);}
  @keyframes spin{from{transform:rotate(0)}to{transform:rotate(360deg)}}

  .sigil{
    position:relative;
    width:118px;height:118px;
    border-radius:50%;
    background:radial-gradient(circle at 35% 30%, #2a1216, var(--void) 70%);
    border:1px solid var(--blood);
    display:flex;align-items:center;justify-content:center;
    cursor:pointer;
    box-shadow:var(--glow), inset 0 0 30px rgba(139,30,43,.4);
    transition:transform .15s ease, box-shadow .3s ease;
    z-index:3;
  }
  .sigil:active{transform:scale(.94);}
  .sigil.listening{
    box-shadow:0 0 0 0 rgba(232,67,58,.5), 0 0 40px rgba(232,67,58,.65), inset 0 0 30px rgba(232,67,58,.5);
    animation:pulse 1.4s ease-out infinite;
    border-color:var(--ember);
  }
  @keyframes pulse{
    0%{box-shadow:0 0 0 0 rgba(232,67,58,.55), inset 0 0 30px rgba(232,67,58,.5);}
    70%{box-shadow:0 0 0 22px rgba(232,67,58,0), inset 0 0 30px rgba(232,67,58,.5);}
    100%{box-shadow:0 0 0 0 rgba(232,67,58,0), inset 0 0 30px rgba(232,67,58,.5);}
  }
  .sigil svg{width:40px;height:40px;stroke:var(--bone);transition:stroke .3s;}
  .sigil.listening svg{stroke:var(--ember);}

  .status{
    font-size:11px;
    letter-spacing:.3em;
    text-transform:uppercase;
    color:var(--ash);
    height:16px;
    text-align:center;
  }
  .status.active{color:var(--ember);}

  /* transcript / réponse */
  .console{
    width:100%;
    max-width:480px;
    min-height:120px;
    display:flex;
    flex-direction:column;
    gap:10px;
  }
  .line{
    font-size:15px;
    line-height:1.5;
    padding:10px 14px;
    border-radius:2px;
    border-left:2px solid var(--blood);
    background:rgba(28,28,38,.5);
    animation:fadeIn .35s ease;
    word-wrap:break-word;
  }
  .line.user{border-left-color:var(--ash); color:var(--ash); font-style:italic;}
  .line.nexus{border-left-color:var(--ember); color:var(--bone);}
  @keyframes fadeIn{from{opacity:0; transform:translateY(6px);}to{opacity:1;transform:translateY(0);}}

  .hint{
    font-size:11px;
    color:var(--ash);
    letter-spacing:.05em;
    text-align:center;
    max-width:300px;
    line-height:1.6;
  }

  footer{
    padding:14px 20px 20px;
    text-align:center;
    font-size:9px;
    letter-spacing:.25em;
    color:#4a4852;
    text-transform:uppercase;
    z-index:2;
  }

  /* timer overlay */
  .timer-badge{
    position:fixed;
    top:14px;right:14px;
    font-size:12px;
    background:rgba(139,30,43,.25);
    border:1px solid var(--blood);
    padding:6px 10px;
    border-radius:2px;
    letter-spacing:.1em;
    z-index:5;
    display:none;
  }
  .timer-badge.show{display:block;}
</style>
</head>
<body>

<div class="timer-badge" id="timerBadge">00:00</div>

<header>
  <div class="brand">NEXUS <span>//</span> ASSISTANT</div>
  <div class="sub">Interface Vocale</div>
</header>

<main>
  <div class="sigil-wrap">
    <div class="ring r1"></div>
    <div class="ring r2"></div>
    <div class="ring r3"></div>
    <div class="sigil" id="sigil">
      <svg viewBox="0 0 24 24" fill="none" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round">
        <path d="M12 1a4 4 0 0 0-4 4v6a4 4 0 0 0 8 0V5a4 4 0 0 0-4-4Z"/>
        <path d="M19 10v1a7 7 0 0 1-14 0v-1"/>
        <line x1="12" y1="18" x2="12" y2="22"/>
        <line x1="8" y1="22" x2="16" y2="22"/>
      </svg>
    </div>
  </div>

  <div class="status" id="status">Touche le sigil pour parler</div>

  <div class="console" id="console"></div>

  <div class="hint" id="hint">Essaie : « quelle heure il est », « mets un minuteur de 2 minutes », ou pose-moi n'importe quelle question.</div>
</main>

<footer>Nexus OS · Module Vocal</footer>

<script>
const sigil = document.getElementById('sigil');
const statusEl = document.getElementById('status');
const consoleEl = document.getElementById('console');
const hintEl = document.getElementById('hint');
const timerBadge = document.getElementById('timerBadge');

let listening = false;
let timerInterval = null;
let conversation = []; // {role, content}

function addLine(text, who){
  hintEl.style.display = 'none';
  const div = document.createElement('div');
  div.className = 'line ' + who;
  div.textContent = text;
  consoleEl.appendChild(div);
  div.scrollIntoView({behavior:'smooth', block:'end'});
  // garder les 8 dernières lignes affichées
  while(consoleEl.children.length > 8){
    consoleEl.removeChild(consoleEl.firstChild);
  }
}

function speak(text){
  window.speechSynthesis.cancel();
  const utter = new SpeechSynthesisUtterance(text);
  utter.lang = 'fr-FR';
  utter.rate = 1.02;
  utter.pitch = 0.95;
  const voices = window.speechSynthesis.getVoices();
  const fr = voices.find(v => v.lang && v.lang.startsWith('fr'));
  if(fr) utter.voice = fr;
  window.speechSynthesis.speak(utter);
}

// ---- Reconnaissance vocale ----
const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
let recognition = null;
let supported = !!SpeechRecognition;

if(supported){
  recognition = new SpeechRecognition();
  recognition.lang = 'fr-FR';
  recognition.continuous = false;
  recognition.interimResults = false;
  recognition.maxAlternatives = 1;

  recognition.onstart = () => {
    listening = true;
    sigil.classList.add('listening');
    statusEl.textContent = "J'écoute…";
    statusEl.classList.add('active');
  };

  recognition.onend = () => {
    listening = false;
    sigil.classList.remove('listening');
    statusEl.textContent = 'Touche le sigil pour parler';
    statusEl.classList.remove('active');
  };

  recognition.onerror = (e) => {
    listening = false;
    sigil.classList.remove('listening');
    if(e.error === 'not-allowed' || e.error === 'service-not-allowed'){
      statusEl.textContent = 'Accès micro refusé';
      addLine("Autorise le micro dans les paramètres du navigateur pour que je puisse t'écouter.", 'nexus');
    } else if(e.error === 'no-speech'){
      statusEl.textContent = "Rien entendu";
    } else {
      statusEl.textContent = 'Erreur micro';
    }
  };

  recognition.onresult = (e) => {
    const transcript = e.results[0][0].transcript;
    addLine(transcript, 'user');
    handleInput(transcript);
  };
} else {
  statusEl.textContent = "Micro non supporté sur ce navigateur";
}

sigil.addEventListener('click', () => {
  if(!supported){
    statusEl.textContent = 'Utilise Chrome pour la voix';
    return;
  }
  if(listening){
    recognition.stop();
  } else {
    window.speechSynthesis.cancel();
    try{ recognition.start(); }catch(err){}
  }
});

// ---- Minuteur local ----
function startTimer(totalSeconds, label){
  if(timerInterval) clearInterval(timerInterval);
  let remaining = totalSeconds;
  timerBadge.classList.add('show');
  const update = () => {
    const m = Math.floor(remaining/60).toString().padStart(2,'0');
    const s = (remaining%60).toString().padStart(2,'0');
    timerBadge.textContent = m+':'+s;
    if(remaining <= 0){
      clearInterval(timerInterval);
      timerBadge.classList.remove('show');
      const msg = (label ? label + " est terminé." : "Le minuteur est terminé.");
      addLine(msg, 'nexus');
      speak(msg);
      return;
    }
    remaining--;
  };
  update();
  timerInterval = setInterval(update, 1000);
}

// parse "2 minutes", "30 secondes", "1 minute 30" etc.
function parseDuration(text){
  text = text.toLowerCase();
  let totalSeconds = 0;
  const h = text.match(/(\d+)\s*heure/);
  const m = text.match(/(\d+)\s*min/);
  const s = text.match(/(\d+)\s*sec/);
  if(h) totalSeconds += parseInt(h[1]) * 3600;
  if(m) totalSeconds += parseInt(m[1]) * 60;
  if(s) totalSeconds += parseInt(s[1]);
  if(!h && !m && !s){
    const num = text.match(/(\d+)/);
    if(num) totalSeconds = parseInt(num[1]) * 60; // par défaut: minutes
  }
  return totalSeconds;
}

// ---- Intentions locales ----
function tryLocalIntent(text){
  const t = text.toLowerCase();

  if(/quelle heure|l'heure( est)?|il est quelle heure/.test(t)){
    const now = new Date();
    const h = now.getHours().toString().padStart(2,'0');
    const mi = now.getMinutes().toString().padStart(2,'0');
    return `Il est ${h} heure ${mi}.`;
  }

  if(/date d'aujourd|quel jour|on est quel jour/.test(t)){
    const now = new Date();
    return "Nous sommes le " + now.toLocaleDateString('fr-FR', {weekday:'long', day:'numeric', month:'long', year:'numeric'}) + ".";
  }

  if(/minuteur|chronomètre|compte à rebours|rappelle[- ]moi dans/.test(t)){
    const secs = parseDuration(t);
    if(secs > 0){
      startTimer(secs, "Ton minuteur");
      return "Minuteur lancé pour " + Math.round(secs/60 >= 1 ? Math.round(secs/60)+" minute(s)" : secs+" seconde(s)") + ".";
    }
    return "Dis-moi une durée, par exemple : mets un minuteur de 5 minutes.";
  }

  if(/^(stop|arrête|silence|tais[- ]toi)/.test(t)){
    window.speechSynthesis.cancel();
    return null; // pas de réponse parlée
  }

  return null; // aucune intention locale -> passer à l'IA
}

// ---- Appel à l'API Claude pour la conversation ----
async function askNexus(userText){
  conversation.push({role:'user', content:userText});
  if(conversation.length > 12) conversation = conversation.slice(-12);

  try{
    const response = await fetch("https://api.anthropic.com/v1/messages", {
      method:"POST",
      headers:{"Content-Type":"application/json"},
      body: JSON.stringify({
        model:"claude-sonnet-4-6",
        max_tokens:300,
        system:"Tu es NEXUS, un assistant vocal intégré à un téléphone Android. Tu réponds TOUJOURS en français, de façon brève et naturelle (1 à 3 phrases maximum, adapté à être lu à voix haute). Pas de listes à puces, pas de markdown, pas de formules de politesse excessives. Ton légèrement martial/mystique mais reste clair et utile avant tout. Tu ne peux pas contrôler le téléphone (musique, apps, alarmes natives) — si on te le demande, dis-le simplement et propose une alternative si pertinent.",
        messages: conversation
      })
    });
    const data = await response.json();
    const textBlock = data.content?.find(b => b.type === 'text');
    const reply = textBlock ? textBlock.text : "Je n'ai pas pu générer de réponse.";
    conversation.push({role:'assistant', content: reply});
    return reply;
  }catch(err){
    console.error(err);
    return "Connexion impossible pour l'instant.";
  }
}

async function handleInput(text){
  const localReply = tryLocalIntent(text);
  if(localReply !== null){
    if(localReply){
      addLine(localReply, 'nexus');
      speak(localReply);
    }
    return;
  }
  if(/^(stop|arrête|silence|tais[- ]toi)/i.test(text)) return;

  statusEl.textContent = 'Réflexion…';
  const reply = await askNexus(text);
  statusEl.textContent = listening ? "J'écoute…" : 'Touche le sigil pour parler';
  addLine(reply, 'nexus');
  speak(reply);
}

// charger les voix (Chrome les charge de façon async)
window.speechSynthesis.onvoiceschanged = () => { window.speechSynthesis.getVoices(); };
</script>
</body>
</html>
