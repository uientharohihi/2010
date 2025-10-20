<!doctype html>
<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Thiệp Chúc Mừng 20/10</title>
  <link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@400;600;800&family=Poppins:wght@300;500&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg-sky: #e8f7ff; /* nhẹ tông xanh da trời */
      --pastel-pink: #ffd7e6; /* hồng pastel */
      --accent: #7cc8ff; /* xanh nhạt */
      --card-bg: linear-gradient(135deg, rgba(255,255,255,0.9), rgba(255,244,250,0.9));
      --shadow: 0 14px 30px rgba(16,24,40,0.08), inset 0 1px 0 rgba(255,255,255,0.6);
      --radius: 22px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family:'Poppins', system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
      background: radial-gradient(circle at 10% 20%, rgba(124,200,255,0.12), transparent 10%),
                  radial-gradient(circle at 90% 80%, rgba(255,215,230,0.08), transparent 10%),
                  var(--bg-sky);
      display:flex;align-items:center;justify-content:center;padding:32px;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
    }

    /* Card */
    .card-wrap{width:100%;max-width:920px;display:flex;justify-content:center}
    .card{
      background: var(--card-bg);
      border-radius: calc(var(--radius) + 8px);
      padding: 40px;
      width:100%;
      max-width:820px;
      box-shadow: var(--shadow);
      border: 1px solid rgba(255,255,255,0.6);
      position:relative;
      overflow:visible;
      display:flex;
      align-items:center;
      justify-content:center;
    }

    /* Inner content */
    .content{
      text-align:center; padding:32px; border-radius:16px; width:100%;
      background: linear-gradient(180deg, rgba(255,255,255,0.35), rgba(255,255,255,0.12));
      box-shadow: 0 8px 20px rgba(16,24,40,0.04);
      backdrop-filter: blur(6px);
    }

    h1{
      font-family:'Baloo 2', 'Poppins', sans-serif;
      font-weight:800; margin:0; font-size:2.2rem; color:#0f4b6e; letter-spacing:0.6px;
      text-shadow: 0 6px 14px rgba(124,200,255,0.12);
    }
    .message{margin-top:18px; font-size:1.05rem; color:#234a57; line-height:1.6; padding:0 12px;}
    .quote{margin-top:18px; font-family:'Baloo 2'; font-weight:600; color:#1b3650; font-size:1.05rem}

    /* Decorative corners / floating elements */
    .corner-deco{position:absolute; width:120px; height:120px; opacity:0.95}
    .top-left{left:-20px; top:-20px; transform:rotate(-12deg);}
    .bottom-right{right:-28px; bottom:-28px; transform:rotate(8deg);}

    /* small floating animation */
    @keyframes floaty{0%{transform:translateY(0) rotate(-4deg)}50%{transform:translateY(-8px) rotate(4deg)}100%{transform:translateY(0) rotate(-4deg)}}
    .float{animation:floaty 6s ease-in-out infinite}

    /* ribbon */
    .ribbon{display:inline-block;margin-top:18px}

    /* hearts row */
    .hearts{display:flex;gap:8px;justify-content:center;margin-top:18px}

    /* button */
    .btn-row{display:flex;justify-content:center;margin-top:22px}
    .btn{
      padding:10px 18px;border-radius:12px;border:0;font-weight:600;background:linear-gradient(90deg,var(--accent), #ffbbd3);cursor:pointer;box-shadow:0 8px 18px rgba(124,200,255,0.14);color:white;font-family:'Poppins';
    }
    .btn:active{transform:translateY(1px)}

    /* responsive */
    @media (max-width:560px){
      .card{padding:18px}
      h1{font-size:1.6rem}
      .content{padding:18px}
    }
  </style>
</head>
<body>
  <div class="card-wrap">
    <div class="card">
      <!-- top-left flower -->
      <svg class="corner-deco top-left float" viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <radialGradient id="g1" cx="30%" cy="30%">
            <stop offset="0%" stop-color="#fff" stop-opacity="0.9"/>
            <stop offset="100%" stop-color="#ffd7e6" stop-opacity="1"/>
          </radialGradient>
        </defs>
        <rect x="0" y="0" width="120" height="120" rx="20" fill="url(#g1)" />
        <g transform="translate(18,18)">
          <circle cx="36" cy="36" r="14" fill="#ff9fc6" opacity="0.95"/>
          <g fill="#ff6fa8" opacity="0.9">
            <path d="M36 36c6-10 18-8 18-8s-2 12-8 18-18 6-18 6 2-12 8-16z"/>
            <path d="M36 36c-6-10-18-8-18-8s2 12 8 18 18 6 18 6-2-12-8-16z"/>
          </g>
        </g>
      </svg>

      <!-- bottom-right bow -->
      <svg class="corner-deco bottom-right float" viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg">
        <rect x="0" y="0" width="120" height="120" rx="20" fill="rgba(124,200,255,0.06)" />
        <g transform="translate(18,20)">
          <path d="M40 12c-8-8-22-6-28 4s-2 28 6 36 22 2 30-6 8-28-8-34z" fill="#ffbed8"/>
          <path d="M40 12c8-8 22-6 28 4s2 28-6 36-22 2-30-6-8-28 8-34z" fill="#ffd7e6"/>
          <rect x="26" y="36" width="18" height="8" rx="4" fill="#ffc2dd" transform="rotate(-16 35 40)"/>
        </g>
      </svg>

      <div class="content">
        <h1>Chúc mừng 20/10!</h1>
        <p class="message">Chúc các chị em luôn <strong>xinh đẹp</strong>, <strong>rạng rỡ</strong>, <strong>thành công</strong> trong công việc và cuộc sống.</p>
        <p class="quote">Chúc chị em ‘tay ôm nhiều hoa, giỏ đựng nhiều quà, tiền không phải trả’ nhé!</p>

        <div class="ribbon" aria-hidden>
          <!-- small decorative ribbon -->
          <svg width="160" height="36" viewBox="0 0 160 36" xmlns="http://www.w3.org/2000/svg">
            <rect x="0" y="6" width="160" height="24" rx="12" fill="#ffe7f2" />
            <g transform="translate(8,4)">
              <circle cx="10" cy="14" r="8" fill="#ff9fc6" />
              <path d="M18 12c6-6 18-6 24 0 6 6 6 16 0 22-6 6-18 6-24 0-6-6-6-16 0-22z" fill="#ffd7e6" opacity="0.95" />
            </g>
          </svg>
        </div>

        <div class="hearts" aria-hidden>
          <svg width="28" height="24" viewBox="0 0 24 20"><path d="M12 18s-6.5-4.35-9-6.75C-1 7 3 2.5 6 3.5 8 4.2 9 7 12 9c3-2 4-4.8 6-5.5 3-1 7 3.5 3 7.75C18.5 13.65 12 18 12 18z" fill="#ff95c2"/></svg>
          <svg width="28" height="24" viewBox="0 0 24 20"><path d="M12 18s-6.5-4.35-9-6.75C-1 7 3 2.5 6 3.5 8 4.2 9 7 12 9c3-2 4-4.8 6-5.5 3-1 7 3.5 3 7.75C18.5 13.65 12 18 12 18z" fill="#ffd1e6"/></svg>
          <svg width="28" height="24" viewBox="0 0 24 20"><path d="M12 18s-6.5-4.35-9-6.75C-1 7 3 2.5 6 3.5 8 4.2 9 7 12 9c3-2 4-4.8 6-5.5 3-1 7 3.5 3 7.75C18.5 13.65 12 18 12 18z" fill="#ff7fb5"/></svg>
        </div>

        <div class="btn-row">
          <button class="btn" onclick="shareCard()">Chia sẻ thiệp</button>
        </div>
      </div>
    </div>
  </div>

  <script>
    function shareCard(){
      try{
        const text = `Chúc mừng 20/10! Chúc các chị em luôn xinh đẹp, rạng rỡ, thành công trong công việc và cuộc sống.`;
        if(navigator.share){
          navigator.share({title:'Thiệp 20/10', text});
        }else{
          // fallback: copy to clipboard
          navigator.clipboard.writeText(text).then(()=>{
            alert('Nội dung đã được sao chép — bạn có thể dán vào tin nhắn để chia sẻ!');
          });
        }
      }catch(e){
        alert('Không thể chia sẻ — vui lòng sao chép thủ công nội dung.');
      }
    }
  </script>
</body>
</html>
