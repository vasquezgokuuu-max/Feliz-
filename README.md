<!doctype html>

<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>¡Feliz Cumple, Leticia Sánchez!</title>
  <style>
    :root{--bg:#fff8f0;--card:#ffffff;--accent:#ff6b6b}
    body{font-family:Inter,system-ui,Segoe UI,Roboto,"Helvetica Neue",Arial;margin:0;background:linear-gradient(180deg,#fff8f0 0%, #fff 100%);color:#222}
    header{padding:28px 20px;text-align:center}
    h1{margin:0;font-size:28px}
    .card{max-width:860px;margin:18px auto;padding:18px;border-radius:14px;background:var(--card);box-shadow:0 8px 30px rgba(0,0,0,0.06)}
    .row{display:flex;gap:12px;align-items:center}
    .controls{display:flex;gap:8px;flex-wrap:wrap;margin-top:12px}
    button{background:var(--accent);color:#fff;border:none;padding:10px 14px;border-radius:10px;cursor:pointer;font-weight:600}
    input,textarea{border:1px solid #eee;padding:10px;border-radius:8px;width:100%;box-sizing:border-box}
    .guestbook-list{max-height:260px;overflow:auto;padding:8px;gap:8px;display:flex;flex-direction:column}
    .msg{background:#fbfbfd;padding:10px;border-radius:8px;border:1px solid #f0f0f0}
    .small{font-size:13px;color:#666}
    footer{max-width:860px;margin:14px auto;text-align:center;color:#666}
    .top-row{display:flex;justify-content:space-between;align-items:center}
    .share-link{word-break:break-all;color:#0077cc}
    .confetti-canvas{position:fixed;left:0;top:0;pointer-events:none;width:100%;height:100%;z-index:9999}
  </style>
</head>
<body>
  <canvas id="confetti" class="confetti-canvas"></canvas>
  <header>
    <h1>🎉 ¡Feliz cumpleaños, <span id="nameDisplay">Leticia Sánchez</span>! 🎂</h1>
    <p class="small">Una página interactiva para que tus amigos te dejen mensajes, música y sorpresas.</p>
  </header>  <section class="card">
    <div class="top-row">
      <div>
        <strong>Cuenta regresiva hasta las 8:00 PM</strong>
        <div id="countdown" class="small">--:--:--</div>
      </div>
      <div class="controls">
        <button id="partyBtn">¡Sorpresa! Confetti</button>
        <button id="musicToggle">Reproducir música</button>
        <button id="generateLink">Generar enlace para compartir</button>
        <button id="downloadBtn">Descargar HTML</button>
      </div>
    </div><hr style="margin:12px 0;border:none;border-top:1px solid #f2f2f2" />

<div>
  <h3>Libro de visitas</h3>
  <p class="small">Escribe un mensaje para Leticia. Los mensajes se guardan en este navegador (localmente).</p>
  <div style="display:grid;grid-template-columns:1fr 180px;gap:10px;margin-top:10px;">
    <textarea id="messageText" rows="3" placeholder="Escribe tu mensaje..."></textarea>
    <div style="display:flex;flex-direction:column;gap:8px">
      <input id="author" placeholder="Tu nombre" />
      <button id="sendMsg">Enviar</button>
      <button id="clearMsgs" style="background:#aaa">Borrar mensajes</button>
    </div>
  </div>
  <div class="guestbook-list" id="guestbook" style="margin-top:12px"></div>
</div>

  </section>  <section class="card">
    <h3>Mini-juegos y sorpresas</h3>
    <p class="small">Haz clic en los botones para animar la página y generar un link.</p>
    <div style="display:flex;gap:10px;flex-wrap:wrap;margin-top:10px">
      <button id="emojiRain">Lluvia de emojis</button>
      <button id="surpriseText">Mostrar mensaje sorpresa</button>
    </div>
    <div id="surprise" style="margin-top:12px"></div>
  </section>  <footer>
    <div class="small">Página creada especialmente para <strong>Leticia Sánchez</strong>. Comparte este enlace con quienes quieras.</div>
    <div id="linkArea" style="margin-top:8px"></div>
  </footer><audio id="bgMusic" loop src=""></audio>

  <script>
    // Nombre (personalizable rápido)
    const name = 'Leticia Sánchez';
    document.getElementById('nameDisplay').textContent = name;

    // Countdown simple: count to today's 20:00 local time
    function updateCountdown(){
      const now = new Date();
      const target = new Date(now.getFullYear(), now.getMonth(), now.getDate(), 20,0,0);
      if(now>target) target.setDate(target.getDate()+1);
      const diff = target - now;
      const h = String(Math.floor(diff/3600000)).padStart(2,'0');
      const m = String(Math.floor(diff%3600000/60000)).padStart(2,'0');
      const s = String(Math.floor(diff%60000/1000)).padStart(2,'0');
      document.getElementById('countdown').textContent = `${h}:${m}:${s}`;
    }
    setInterval(updateCountdown,1000); updateCountdown();

    // Guestbook (localStorage)
    const gbKey = 'gb_leticia_messages_v1';
    function loadMessages(){
      const raw = localStorage.getItem(gbKey);
      const arr = raw?JSON.parse(raw):[];
      const box = document.getElementById('guestbook'); box.innerHTML='';
      arr.slice().reverse().forEach(m=>{
        const d = document.createElement('div'); d.className='msg';
        d.innerHTML = `<strong>${escapeHtml(m.author||'Anónimo')}</strong> <span class="small">· ${new Date(m.time).toLocaleString()}</span><div style="margin-top:6px">${escapeHtml(m.text)}</div>`;
        box.appendChild(d);
      });
    }
    function saveMessage(author,text){
      const arr = JSON.parse(localStorage.getItem(gbKey)||'[]');
      arr.push({author, text, time: new Date()});
      localStorage.setItem(gbKey, JSON.stringify(arr));
      loadMessages();
    }
    document.getElementById('sendMsg').addEventListener('click', ()=>{
      const text = document.getElementById('messageText').value.trim();
      const author = document.getElementById('author').value.trim()||'Amigo/a';
      if(!text) return alert('Escribe un mensaje antes.');
      saveMessage(author, text);
      document.getElementById('messageText').value='';
    });
    document.getElementById('clearMsgs').addEventListener('click', ()=>{
      if(confirm('¿Borrar todos los mensajes (sólo en este navegador)?')){ localStorage.removeItem(gbKey); loadMessages(); }
    });
    loadMessages();

    function escapeHtml(s){ return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;'); }

    // Confetti (simple particles)
    const canvas = document.getElementById('confetti'); const ctx = canvas.getContext('2d');
    function resize(){canvas.width=innerWidth;canvas.height=innerHeight;} window.addEventListener('resize',resize); resize();
    let particles=[];
    function spawnConfetti(){ for(let i=0;i<120;i++){ particles.push({x:Math.random()*canvas.width,y:-10+Math.random()*50, vx:(Math.random()-0.5)*6, vy:2+Math.random()*6,size:6+Math.random()*8,color: `hsl(${Math.random()*360} 90% 60%)`,rot:Math.random()*360,vr:(Math.random()-0.5)*6}) }
      if(!anim) animate(); }
    function draw(){ ctx.clearRect(0,0,canvas.width,canvas.height); for(const p of particles){ ctx.save(); ctx.translate(p.x,p.y); ctx.rotate(p.rot*Math.PI/180); ctx.fillStyle=p.color; ctx.fillRect(-p.size/2, -p.size/2, p.size, p.size); ctx.restore(); } }
    let anim=false;
    function animate(){ anim=true; for(let i=particles.length-1;i>=0;i--){ const p=particles[i]; p.x+=p.vx; p.y+=p.vy; p.vy+=0.08; p.rot+=p.vr; if(p.y>canvas.height+50){ particles.splice(i,1); } }
      draw(); if(particles.length) requestAnimationFrame(animate); else anim=false; }
    document.getElementById('partyBtn').addEventListener('click', ()=>{ spawnConfetti(); });

    // Emoji rain
    document.getElementById('emojiRain').addEventListener('click', ()=>{
      const emojis=['🎉','🎂','💐','🎁','🥳','🌟'];
      for(let i=0;i<40;i++){ const el=document.createElement('div'); el.style.position='fixed'; el.style.left=(Math.random()*90+5)+'vw'; el.style.top='-10vh'; el.style.fontSize=(14+Math.random()*36)+'px'; el.style.zIndex=2000; el.textContent=emojis[Math.floor(Math.random()*emojis.length)]; document.body.appendChild(el); const dur=3000+Math.random()*2500; el.animate([{transform:'translateY(0)'},{transform:`translateY(${100+Math.random()*120}vh)`}],{duration:dur,easing:'linear'}).onfinish=()=>el.remove(); }
    });

    // Surprise text
    document.getElementById('surpriseText').addEventListener('click', ()=>{
      const el = document.getElementById('surprise'); el.innerHTML = `<div style="padding:12px;border-radius:10px;background:linear-gradient(90deg,#ffefd5,#ffe4e1);font-weight:700">Leticia, que este año te traiga más risas, abrazos y sueños cumplidos. 🥰</div>`;
    });

    // Music (use a royalty-free placeholder via data URI short tune or silence by default). We'll embed a short base64 silent mp3 so it doesn't auto-play.
    const music = document.getElementById('bgMusic');
    // empty src by default; allow user to drop a link by prompt
    document.getElementById('musicToggle').addEventListener('click', ()=>{
      if(!music.src){ const url = prompt('Pega aquí un enlace de audio (mp3) para reproducir en la página. Si no quieres, presiona cancelar.'); if(!url) return; music.src = url; music.play().catch(()=>{}); document.getElementById('musicToggle').textContent='Pausar música'; }
      else if(music.paused){ music.play(); document.getElementById('musicToggle').textContent='Pausar música'; }
      else{ music.pause(); document.getElementById('musicToggle').textContent='Reproducir música'; }
    });

    // Generate shareable link (creates a blob URL of the full HTML so you can abrir en otra pestaña o compartir)
    document.getElementById('generateLink').addEventListener('click', async ()=>{
      const html = `<!doctype html>\n` + document.documentElement.outerHTML; // include full current DOM
      const blob = new Blob([html], {type:'text/html'});
      const url = URL.createObjectURL(blob);
      const area = document.getElementById('linkArea');
      area.innerHTML = `<div class='small'>Enlace temporal (funciona en este navegador mientras la pestaña esté abierta): <a class='share-link' href='${url}' target='_blank'>Abrir página</a></div>`;
      // also create a tiny copy button
      const copy = document.createElement('button'); copy.textContent='Copiar enlace'; copy.style.marginLeft='8px'; copy.onclick=()=>{ navigator.clipboard.writeText(url); copy.textContent='Copiado!'; setTimeout(()=>copy.textContent='Copiar enlace',1200); };
      area.appendChild(copy);
    });

    // Download HTML file
    document.getElementById('downloadBtn').addEventListener('click', ()=>{
      const doctype = '<!doctype html>\n';
      const full = doctype + document.documentElement.outerHTML;
      const a = document.createElement('a'); a.href = URL.createObjectURL(new Blob([full],{type:'text/html'})); a.download = `FelizCumple_LeticiaSanchez.html`; a.click();
    });

    // Simple quick-save of guestbook when user leaves (already saved on send)
    window.addEventListener('beforeunload', ()=>{ /* nothing extra */ });

  </script></body>
</html>
