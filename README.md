<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>🎉 Café grátis | Kiosko Luz Sana</title>
  <meta name="description" content="Parabéns! Você ganhou um café grátis do Kiosko Luz Sana. Mostre este código ou o print para retirar na cafeteria." />
  <meta property="og:title" content="Café grátis | Kiosko Luz Sana" />
  <meta property="og:description" content="Clique e resgate: apresente o código ou um print na cafeteria." />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="https://images.unsplash.com/photo-1498804103079-a6351b050096?q=80&w=1200&auto=format&fit=crop" />
  <meta name="theme-color" content="#0e3b2e" />
  <style>
    :root {
      --bg: #0e3b2e;      /* verde escuro elegante */
      --bg-2: #133f34;    /* variação */
      --accent: #9be7c4;  /* verde claro suave */
      --accent-2: #d2f2e5;
      --text: #f7faf7;
      --muted: #cfe3d9;
      --wood: #6e4c2e;    /* referência madeira */
      --shadow: 0 10px 30px rgba(0,0,0,.25);
      --radius: 20px;
    }

    * { box-sizing: border-box; }
    html, body { height: 100%; }
    body {
      margin: 0;
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji", "Segoe UI Emoji";
      background: linear-gradient(180deg, var(--bg) 0%, #0b2f25 100%);
      color: var(--text);
      display: grid;
      place-items: center;
      padding: 24px;
    }
    .wrap {
      width: 100%;
      max-width: 560px;
    }
    .card {
      background: linear-gradient(160deg, rgba(255,255,255,.06), rgba(255,255,255,.03));
      border: 1px solid rgba(255,255,255,.08);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      overflow: hidden;
      position: relative;
      backdrop-filter: blur(6px);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 18px 20px;
      background: repeating-linear-gradient(45deg, rgba(110,76,46,.25), rgba(110,76,46,.25) 8px, rgba(110,76,46,.15) 8px, rgba(110,76,46,.15) 16px); /* textura madeira sutil */
      border-bottom: 1px solid rgba(255,255,255,.08);
    }
    .logo {
      width: 44px; height: 44px; border-radius: 14px;
      background: radial-gradient(circle at 30% 30%, #1a5c49, #08251d);
      display: grid; place-items: center;
      color: var(--accent);
      font-weight: 800; letter-spacing: .5px;
      box-shadow: inset 0 0 0 2px rgba(155,231,196,.25), 0 6px 14px rgba(0,0,0,.2);
    }
    .brand h1 { font-size: 18px; margin: 0; line-height: 1.15; }
    .brand p { margin: 0; font-size: 12px; color: var(--muted); }

    .hero {
      padding: 20px 20px 10px;
      text-align: center;
    }
    .badge {
      display: inline-flex; align-items: center; gap: 8px;
      background: rgba(155,231,196,.12);
      color: var(--accent-2);
      padding: 8px 12px; border-radius: 999px; font-size: 12px;
      border: 1px solid rgba(155,231,196,.25);
    }
    .title { font-size: 28px; margin: 14px 0 8px; letter-spacing: .3px; }
    .subtitle { margin: 0; color: var(--muted); font-size: 15px; }

    .coupon {
      margin: 18px 20px 0; padding: 18px; border-radius: 16px;
      background: linear-gradient(160deg, rgba(155,231,196,.14), rgba(255,255,255,.04));
      border: 1px dashed rgba(155,231,196,.45);
      position: relative;
      isolation: isolate;
    }
    .coupon h2 { margin: 0 0 10px; font-size: 16px; color: var(--accent-2); font-weight: 700; }
    .code {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
      font-size: 22px; letter-spacing: 2px; font-weight: 800;
      background: rgba(0,0,0,.25);
      border: 1px solid rgba(255,255,255,.08);
      padding: 14px 16px; border-radius: 12px; text-align: center;
      user-select: all;
    }
    .meta { display: grid; gap: 6px; margin-top: 10px; font-size: 12px; color: var(--muted); }

    .actions { display: grid; gap: 10px; margin: 18px 20px 22px; }
    button {
      appearance: none; border: 0; cursor: pointer;
      padding: 14px 16px; border-radius: 14px;
      font-weight: 700; font-size: 15px;
      box-shadow: var(--shadow);
      transition: transform .08s ease, box-shadow .2s ease, filter .2s ease;
    }
    .btn-primary { background: #23a379; color: #05241b; }
    .btn-secondary { background: rgba(255,255,255,.08); color: var(--text); border: 1px solid rgba(255,255,255,.12); }
    button:active { transform: translateY(1px) scale(.995); }

    .fineprint { text-align: center; font-size: 11px; color: var(--muted); padding: 0 18px 20px; }

    /* Confetes simples */
    .confetti { position: absolute; inset: 0; pointer-events: none; overflow: hidden; }
    .confetti i {
      position: absolute; width: 8px; height: 12px; opacity: .9;
      top: -12px; border-radius: 2px;
      animation: fall linear forwards;
    }
    @keyframes fall {
      to { transform: translateY(120vh) rotate(360deg); opacity: 1; }
    }

    /* Acessibilidade e ajustes responsivos */
    @media (prefers-reduced-motion: reduce) {
      * { animation: none !important; transition: none !important; }
    }
    @media (max-width: 380px) {
      .title { font-size: 24px; }
      .code { font-size: 20px; }
    }
  </style>
</head>
<body>
  <main class="wrap">
    <section class="card" role="region" aria-labelledby="promo-title">
      <div class="brand" aria-label="Kiosko Luz Sana">
        <div class="logo" aria-hidden="true">KLS</div>
        <div>
          <h1 id="promo-title">Kiosko Luz Sana</h1>
          <p>Experiência saudável, sabor memorável.</p>
        </div>
      </div>

      <div class="hero">
        <span class="badge" id="badge">🎉 Oferta especial</span>
        <h2 class="title">Parabéns! Você ganhou um café grátis</h2>
        <p class="subtitle">Apresente o <strong>código</strong> ou um <strong>print desta tela</strong> na cafeteria.</p>
      </div>

      <div class="coupon">
        <h2>Seu código exclusivo</h2>
        <div class="code" id="code" aria-live="polite" aria-atomic="true">—</div>
        <div class="meta">
          <span id="validity">Válido para: 1 café espresso.</span>
          <span id="stamp">Gerado em —</span>
          <span id="rules">Uso pessoal e intransferível. Sujeito a validação de estoque na unidade.</span>
        </div>
        <div class="confetti" id="confetti" aria-hidden="true"></div>
      </div>

      <div class="actions">
        <button class="btn-primary" id="copyBtn">Copiar código</button>
        <button class="btn-secondary" id="screenshotTip">Como salvar o print</button>
      </div>

      <p class="fineprint">
        Mostre este código ou o print no balcão do <strong>Kiosko Luz Sana</strong> para retirar seu café. 
        <span id="campaign-note"></span>
      </p>
    </section>
  </main>

  <script>
    // ====== Configurações simples que você pode editar ======
    const CAMPAIGN_NAME = "Café Grátis de Boas-Vindas"; // aparece no rodapé
    const PRODUCT_TEXT = "1 café espresso";             // texto de validade
    const EXPIRES_IN_DAYS = 14;                          // validade sugerida (visual)
    // =======================================================

    const elCode = document.getElementById('code');
    const elStamp = document.getElementById('stamp');
    const elValidity = document.getElementById('validity');
    const elCampaign = document.getElementById('campaign-note');
    const elBadge = document.getElementById('badge');

    // Mantém o mesmo código para o mesmo dispositivo/browser
    const STORAGE_KEY = 'kls_gift_code_v1';

    function uid(len = 8) {
      const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789';
      let out = '';
      const arr = new Uint32Array(len);
      crypto.getRandomValues(arr);
      for (let i = 0; i < len; i++) out += chars[arr[i] % chars.length];
      return out;
    }

    function shortHash(s) {
      let h = 2166136261 >>> 0; // FNV-1a
      for (let i = 0; i < s.length; i++) { h ^= s.charCodeAt(i); h = Math.imul(h, 16777619); }
      return (h >>> 0).toString(36).toUpperCase();
    }

    function formatDate(d) {
      return new Intl.DateTimeFormat('pt-BR', { dateStyle: 'medium', timeStyle: 'short' }).format(d);
    }

    function addDays(d, days) { const nd = new Date(d); nd.setDate(nd.getDate() + days); return nd; }

    function fromQueryOrStorage() {
      const params = new URLSearchParams(location.search);
      const pre = params.get('code');
      if (pre) { localStorage.setItem(STORAGE_KEY, pre); return pre; }
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) return saved;
      const base = `LUZ-${uid(4)}-${uid(4)}`;
      const tag = shortHash(base).slice(0, 4);
      const code = `${base}-${tag}`;
      localStorage.setItem(STORAGE_KEY, code);
      return code;
    }

    function confetti() {
      const box = document.getElementById('confetti');
      const colors = ['#9be7c4', '#d2f2e5', '#23a379', '#6e4c2e', '#ffffff'];
      const pieces = 28;
      for (let i = 0; i < pieces; i++) {
        const p = document.createElement('i');
        const size = 6 + Math.random()*10;
        p.style.left = Math.random()*100 + '%';
        p.style.background = colors[i % colors.length];
        p.style.width = size + 'px';
        p.style.height = size*1.2 + 'px';
        p.style.opacity = .9;
        p.style.animationDuration = (2.2 + Math.random()*1.6) + 's';
        p.style.transform = `translateY(-20px) rotate(${Math.random()*180}deg)`;
        box.appendChild(p);
        setTimeout(() => p.remove(), 4000);
      }
    }

    function init() {
      const code = fromQueryOrStorage();
      elCode.textContent = code;

      const now = new Date();
      const expiry = addDays(now, EXPIRES_IN_DAYS);
      elStamp.textContent = `Gerado em ${formatDate(now)} · Sugestão de validade: até ${formatDate(expiry)}`;
      elValidity.textContent = `Válido para: ${PRODUCT_TEXT}.`;

      if (CAMPAIGN_NAME) {
        elCampaign.textContent = `Campanha: ${CAMPAIGN_NAME}.`;
        elBadge.textContent = `🎉 ${CAMPAIGN_NAME}`;
      }

      confetti();

      document.getElementById('copyBtn').addEventListener('click', async () => {
        try {
          await navigator.clipboard.writeText(code);
          const old = elBadge.textContent;
          elBadge.textContent = '✅ Código copiado!';
          setTimeout(() => elBadge.textContent = old, 1400);
        } catch (e) {
          alert('Não foi possível copiar automaticamente. Selecione o código e copie manualmente.');
        }
      });

      document.getElementById('screenshotTip').addEventListener('click', () => {
        alert('Dica: no celular, faça um print desta tela e mostre no balcão para resgatar seu café.');
      });
    }

    init();
  </script>
</body>
</html>
