# Mwehhe
Anjay
#!/usr/bin/env node
/**
 * WhatsApp Web Bot — browser-controlled bot using Baileys.
 *
 * Run:   npm i @whiskeysockets/baileys pino qrcode
 *        node wa-web.js
 *        open http://localhost:3000
 * Deps:  @whiskeysockets/baileys, pino, qrcode
 */
'use strict';

// ① imports
const http = require('http');
const {
  default: makeWASocket,
  useMultiFileAuthState,
  DisconnectReason,
  fetchLatestBaileysVersion,
} = require('@whiskeysockets/baileys');
const pino = require('pino');
const QRCode = require('qrcode');

// ② constants / config
const PORT = Number(process.env.PORT) || 3000;
const AUTH_DIR = process.env.AUTH_DIR || './auth_state';
const MAX_MSGS = 100;

let sock = null;
let status = 'starting';
let qrDataUrl = null;
const messageLog = [];

// ③ core functions
function pushMsg(m) {
  messageLog.push(m);
  if (messageLog.length > MAX_MSGS) messageLog.shift();
}

function autoReply(text) {
  if (typeof text !== 'string') return null;
  const t = text.trim().toLowerCase();
  if (t === '!ping') return 'pong 🏓';
  if (t === '!uptime') return `up ${Math.floor(process.uptime())}s`;
  if (t === '!help') return 'commands: !ping !uptime !help';
  return null;
}

function toJid(raw) {
  const digits = String(raw || '').replace(/\D/g, '');
  if (!digits) return null;
  return digits + '@s.whatsapp.net';
}

async function startBot() {
  const { state, saveCreds } = await useMultiFileAuthState(AUTH_DIR);
  const { version } = await fetchLatestBaileysVersion();

  sock = makeWASocket({
    version,
    auth: state,
    logger: pino({ level: 'silent' }),
    printQRInTerminal: false,
    browser: ['WABotWeb', 'Chrome', '1.0'],
  });

  sock.ev.on('creds.update', saveCreds);

  sock.ev.on('connection.update', (u) => {
    const { connection, lastDisconnect, qr } = u;
    if (qr) {
      QRCode.toDataURL(qr, { width: 280 })
        .then((url) => { qrDataUrl = url; status = 'waiting scan'; })
        .catch(() => {});
    }
    if (connection === 'open') {
      status = 'connected';
      qrDataUrl = null;
      console.log('[wa] connected');
    } else if (connection === 'close') {
      const code = lastDisconnect?.error?.output?.statusCode;
      if (code === DisconnectReason.loggedOut) {
        status = 'logged out — wipe auth dir';
        console.error('[wa] logged out');
        return;
      }
      status = 'reconnecting';
      console.warn(`[wa] close code=${code}, reconnect in 3s`);
      setTimeout(() => startBot().catch((e) => console.error('[wa]', e?.message || e)), 3000);
    }
  });

  sock.ev.on('messages.upsert', async ({ messages, type }) => {
    if (type !== 'notify') return;
    for (const m of messages) {
      try {
        if (!m.message || m.key.fromMe) continue;
        const text =
          m.message.conversation ||
          m.message.extendedTextMessage?.text ||
          '';
        const jid = m.key.remoteJid || '';
        const from = jid.split('@')[0];
        pushMsg({ dir: 'in', from, text, time: new Date().toLocaleTimeString() });
        const out = autoReply(text);
        if (out) {
          await sock.sendMessage(jid, { text: out });
          pushMsg({ dir: 'out', from, text: out, time: new Date().toLocaleTimeString() });
        }
      } catch (e) {
        console.error('[msg]', e?.message || e);
      }
    }
  });
}

function htmlPage() {
  return `<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>WA Web Bot</title>
<style>
  body{font-family:system-ui,-apple-system,sans-serif;margin:0;padding:1rem;background:#111;color:#eee}
  h1{font-size:1.2rem;margin:.2rem 0 1rem}
  .card{background:#1c1c1c;border:1px solid #333;border-radius:8px;padding:1rem;margin:.5rem 0}
  .row{display:flex;gap:.5rem;margin:.5rem 0}
  input,textarea,button{font:inherit;padding:.5rem;border-radius:6px;border:1px solid #444;background:#222;color:#eee}
  textarea{resize:vertical}
  button{cursor:pointer;background:#2563eb;border-color:#2563eb;font-weight:600}
  button:disabled{opacity:.5;cursor:not-allowed}
  #qr{max-width:280px;display:block;background:#fff;padding:8px;border-radius:8px}
  .msg{padding:.4rem .6rem;border-radius:6px;margin:.25rem 0;background:#222;font-size:.9rem;word-break:break-word}
  .msg.out{background:#0b3a1a}
  .msg .meta{font-size:.7rem;color:#888;display:block;margin-bottom:2px}
  #status{font-weight:600;color:#4ade80}
</style>
</head>
<body>
<h1>WhatsApp Web Bot</h1>

<div class="card">Status: <span id="status">loading...</span></div>

<div class="card" id="qrCard" style="display:none">
  <div style="margin-bottom:.5rem">Scan QR dengan WhatsApp (Perangkat Tertaut):</div>
  <img id="qr" alt="QR">
</div>

<div class="card">
  <div style="margin-bottom:.5rem">Kirim pesan</div>
  <div class="row"><input id="to" placeholder="62812xxxx (nomor tujuan)" style="flex:1"></div>
  <div class="row"><textarea id="text" placeholder="isi pesan" rows="2" style="flex:1"></textarea></div>
  <div class="row"><button id="send">Kirim</button></div>
</div>

<div class="card">
  <div style="margin-bottom:.5rem">Pesan terbaru</div>
  <div id="msgs"></div>
</div>

<script>
const $=id=>document.getElementById(id);
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

async function refresh(){
  try{
    const s=await fetch('/api/state').then(r=>r.json());
    $('status').textContent=s.status;
    if(s.qr){ $('qrCard').style.display='block'; $('qr').src=s.qr; }
    else { $('qrCard').style.display='none'; }
    const m=await fetch('/api/messages').then(r=>r.json());
    $('msgs').innerHTML = m.length
      ? m.slice().reverse().map(x=>'<div class="msg '+(x.dir==='out'?'out':'')+'"><span class="meta">'+esc(x.dir)+' · '+esc(x.from)+' · '+esc(x.time)+'</span>'+esc(x.text)+'</div>').join('')
      : '<div class="msg">(kosong)</div>';
  }catch(e){ $('status').textContent='err: '+e.message; }
}

$('send').onclick=async()=>{
  const to=$('to').value.trim(), text=$('text').value;
  if(!to||!text) return alert('nomor & pesan wajib diisi');
  $('send').disabled=true;
  try{
    const r=await fetch('/api/send',{method:'POST',headers:{'content-type':'application/json'},body:JSON.stringify({to,text})});
    const d=await r.json();
    if(!r.ok) throw new Error(d.error||'gagal kirim');
    $('text').value='';
    refresh();
  }catch(e){ alert(e.message); }
  $('send').disabled=false;
};

refresh();
setInterval(refresh, 2000);
</script>
</body>
</html>`;
}

function readBody(req) {
  return new Promise((resolve, reject) => {
    let data = '';
    req.on('data', (c) => { data += c; if (data.length > 1e6) req.destroy(); });
    req.on('end', () => resolve(data));
    req.on('error', reject);
  });
}

function sendJson(res, code, obj) {
  res.writeHead(code, { 'content-type': 'application/json' });
  res.end(JSON.stringify(obj));
}

const server = http.createServer(async (req, res) => {
  try {
    const url = new URL(req.url, 'http://localhost');

    if (req.method === 'GET' && url.pathname === '/') {
      res.writeHead(200, { 'content-type': 'text/html; charset=utf-8' });
      return res.end(htmlPage());
    }

    if (req.method === 'GET' && url.pathname === '/api/state') {
      return sendJson(res, 200, { status, qr: qrDataUrl });
    }

    if (req.method === 'GET' && url.pathname === '/api/messages') {
      return sendJson(res, 200, messageLog);
    }

    if (req.method === 'POST' && url.pathname === '/api/send') {
      const raw = await readBody(req);
      let body = {};
      try { body = JSON.parse(raw || '{}'); } catch { return sendJson(res, 400, { error: 'invalid json' }); }
      const jid = toJid(body.to);
      const text = String(body.text || '');
      if (!jid) return sendJson(res, 400, { error: 'nomor tidak valid' });
      if (!text) return sendJson(res, 400, { error: 'pesan kosong' });
      if (!sock || status !== 'connected') return sendJson(res, 503, { error: 'belum terhubung' });
      await sock.sendMessage(jid, { text });
      pushMsg({ dir: 'out', from: jid.split('@')[0], text, time: new Date().toLocaleTimeString() });
      return sendJson(res, 200, { ok: true });
    }

    sendJson(res, 404, { error: 'not found' });
  } catch (e) {
    sendJson(res, 500, { error: e?.message || 'server error' });
  }
});

// ④ entry point
process.on('unhandledRejection', (e) => console.error('[unhandled]', e?.message || e));
process.on('uncaughtException', (e) => console.error('[uncaught]', e?.message || e));

server.listen(PORT, () => {
  console.log(`[web] http://localhost:${PORT}`);
  startBot().catch((e) => {
    status = 'error: ' + (e?.message || e);
    console.error('[wa] fatal:', e?.message || e);
  });
});
