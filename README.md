
<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#260711">
  <meta name="description" content="Контакты Саида Маруфова">
  <title>Саид Маруфов — ASM</title>
  <style>
    :root {
      color-scheme: dark;
      --bg:#100309;
      --panel:#210711;
      --ink:#fff5f7;
      --muted:#c49aa7;
      --wine:#a80f3d;
      --wine2:#d01850;
      --wine3:#f04475;
    }

    * { box-sizing:border-box; }

    body {
      margin:0;
      min-height:100svh;
      display:grid;
      place-items:center;
      padding:26px 16px;
      color:var(--ink);
      font-family:-apple-system,BlinkMacSystemFont,"SF Pro Display","Segoe UI",Arial,sans-serif;
      background:
        radial-gradient(ellipse at 50% 12%,rgba(208,24,80,.34),transparent 42%),
        radial-gradient(ellipse at 90% 85%,rgba(116,8,43,.24),transparent 42%),
        linear-gradient(145deg,#100309 0%,#1d0610 50%,#0c0206 100%);
    }

    .page {
      width:min(100%,420px);
      padding:35px 25px 25px;
      text-align:center;
      border:1px solid rgba(255,171,196,.19);
      border-radius:34px;
      background:linear-gradient(155deg,rgba(57,10,27,.92),rgba(23,5,12,.96));
      box-shadow:0 28px 90px rgba(0,0,0,.55),
        0 0 60px rgba(190,12,65,.16),
        inset 0 1px rgba(255,255,255,.07);
      backdrop-filter:blur(24px);
      -webkit-backdrop-filter:blur(24px);
      position:relative;
      overflow:hidden;
    }

    .page:before {
      content:"";
      position:absolute;
      top:0;
      left:15%;
      right:15%;
      height:1px;
      background:linear-gradient(90deg,transparent,rgba(255,160,190,.75),transparent);
    }

    .monogram-wrap {
      width:104px;
      height:104px;
      margin:0 auto 30px;
      border-radius:50%;
      display:grid;
      place-items:center;
      position:relative;
      background:radial-gradient(circle at 35% 25%,
        rgba(255,255,255,.12),
        rgba(178,13,62,.18) 48%,
        rgba(16,3,9,.7) 100%);
      border:1px solid rgba(255,155,185,.62);
      box-shadow:0 0 0 7px rgba(208,24,80,.07),
        0 0 38px rgba(208,24,80,.28),
        inset 0 0 22px rgba(255,255,255,.055);
    }

    .monogram {
      color:#fff4f7;
      font-family:Georgia,"Times New Roman",serif;
      font-size:64px;
      font-weight:400;
      line-height:1;
      text-shadow:0 0 28px rgba(255,70,125,.28);
      transform:translateY(-2px);
    }

    .eyebrow {
      color:#d6a7b6;
      font-size:9px;
      letter-spacing:3.6px;
      text-transform:uppercase;
      margin:0 0 14px;
    }

    h1 {
      margin:0;
      color:#fff4f7;
      font-family:Georgia,"Times New Roman",serif;
      font-size:clamp(36px,9vw,46px);
      font-weight:400;
      line-height:1.05;
      letter-spacing:-1.8px;
      text-shadow:0 2px 22px rgba(255,70,125,.12);
    }

    .role {
      margin:16px 0 28px;
      color:#ff7da1;
      font-size:10px;
      letter-spacing:6px;
      text-transform:uppercase;
      padding-left:6px;
    }

    .rule {
      width:38px;
      height:1px;
      margin:0 auto 24px;
      background:linear-gradient(90deg,transparent,#f04475,transparent);
    }

    .intro {
      color:#c6a5b0;
      font-size:12px;
      line-height:1.7;
      margin:0 auto 25px;
      max-width:270px;
    }

    .links {
      display:grid;
      gap:10px;
    }

    .link {
      min-height:58px;
      padding:0 19px;
      display:flex;
      align-items:center;
      justify-content:space-between;
      color:#fff0f4;
      text-decoration:none;
      font-size:13px;
      letter-spacing:.15px;
      border:1px solid rgba(255,190,210,.16);
      border-radius:19px;
      background:linear-gradient(115deg,rgba(255,255,255,.075),rgba(255,255,255,.025));
      box-shadow:inset 0 1px rgba(255,255,255,.055),
        0 5px 16px rgba(0,0,0,.12);
      transition:transform .2s,border-color .2s,background .2s;
    }

    .link:hover {
      transform:translateY(-2px);
      border-color:rgba(255,130,170,.52);
      background:linear-gradient(115deg,rgba(208,24,80,.27),rgba(255,255,255,.045));
    }

    .link span:last-child {
      color:#ff82a5;
      font-size:18px;
    }

    .contact {
      min-height:56px;
      margin-top:19px;
      width:100%;
      display:flex;
      align-items:center;
      justify-content:center;
      color:white;
      text-decoration:none;
      font-size:10px;
      font-weight:650;
      letter-spacing:2.5px;
      border-radius:19px;
      border:1px solid rgba(255,198,215,.3);
      background:linear-gradient(115deg,#9f0d3b 0%,#d01850 55%,#ef376d 100%);
      box-shadow:0 10px 28px rgba(190,12,65,.28),
        inset 0 1px rgba(255,255,255,.2);
      transition:transform .2s,filter .2s;
    }

    .contact:hover {
      transform:translateY(-2px);
      filter:brightness(1.08);
    }

    footer {
      margin-top:34px;
      color:#a47b89;
      font-size:8px;
      letter-spacing:2.4px;
      text-transform:uppercase;
    }

    @media (prefers-reduced-motion:reduce) {
      * { transition:none!important; }
    }
  </style>
</head>

<body>
  <main class="page">

    <div class="monogram-wrap" aria-label="Монограмма C">
      <span class="monogram">C</span>
    </div>

    <p class="eyebrow">Personal contact</p>

    <h1>Саид<br>Маруфов</h1>

    <p class="role">ASM</p>

    <div class="rule"></div>

    <p class="intro">
      Выберите удобный способ связаться со мной.
    </p>

    <nav class="links" aria-label="Контакты">

      <a class="link" href="tel:+998775294242">
        <span>Телефон</span>
        <span>↗</span>
      </a>

      <a class="link"
         href="https://instagram.com/saidkhanvv"
         target="_blank"
         rel="noopener noreferrer">
        <span>Instagram</span>
        <span>↗</span>
      </a>

      <a class="link"
         href="https://t.me/saidkhanvv"
         target="_blank"
         rel="noopener noreferrer">
        <span>Telegram</span>
        <span>↗</span>
      </a>

    </nav>

    <a class="contact"
       href="https://t.me/saidkhanvv"
       target="_blank"
       rel="noopener noreferrer">
      СВЯЗАТЬСЯ
    </a>

    <footer>SAID MARUFOV · DIGITAL CARD</footer>

  </main>
</body>
</html>
