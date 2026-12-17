<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NEXAI | هوش مصنوعی نسل جدید</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; font-family:'Segoe UI', Tahoma, sans-serif; }
  
  body {
    background: linear-gradient(135deg, #0a0a1a 0%, #1a0a2e 50%, #0a0a1a 100%);
    color:#fff;
    min-height:100vh;
    overflow-x:hidden;
  }
  
  /* ذرات پس‌زمینه */
  canvas#bg { position:fixed; top:0; left:0; z-index:-1; }
  
  /* هدر */
  header {
    display:flex; justify-content:space-between; align-items:center;
    padding:20px 60px;
    backdrop-filter:blur(15px);
    background:rgba(255,255,255,0.03);
    border-bottom:1px solid rgba(255,255,255,0.08);
    position:sticky; top:0; z-index:100;
  }
  
  .logo {
    font-size:28px; font-weight:800;
    background:linear-gradient(90deg,#00f0ff,#a855f7,#ff00aa);
    -webkit-background-clip:text;
    background-clip:text; color:transparent;
    letter-spacing:2px;
  }
  
  nav ul { display:flex; gap:35px; list-style:none; }
  nav a { color:#cbd5e1; text-decoration:none; font-size:15px; transition:.3s; position:relative; }
  nav a:hover { color:#00f0ff; }
  nav a::after {
    content:''; position:absolute; bottom:-6px; right:0;
    width:0; height:2px; background:#00f0ff; transition:.3s;
  }
  nav a:hover::after { width:100%; }
  
  /* بخش اصلی */
  .hero {
    text-align:center; padding:120px 20px 80px;
    position:relative;
  }
  
  .hero h1 {
    font-size:64px; font-weight:900; line-height:1.2;
    background:linear-gradient(90deg,#00f0ff,#a855f7,#ff00aa);
    -webkit-background-clip:text; background-clip:text; color:transparent;
    animation:glow 3s ease-in-out infinite alternate;
  }
  
  @keyframes glow {
    from { filter:drop-shadow(0 0 10px rgba(0,240,255,.4)); }
    to   { filter:drop-shadow(0 0 25px rgba(168,85,247,.7)); }
  }
  
  .hero p {
    max-width:650px; margin:25px auto; font-size:19px;
    color:#94a3b8; line-height:1.9;
  }
  
  .btn-group { display:flex; gap:20px; justify-content:center; margin-top:40px; }
  
  .btn {
    padding:15px 40px; border-radius:50px; font-size:16px;
    font-weight:700; cursor:pointer; border:none; transition:.3s;
    text-decoration:none; display:inline-block;
  }
  
  .btn-primary {
    background:linear-gradient(90deg,#00f0ff,#a855f7);
    color:#000;
    box-shadow:0 0 25px rgba(0,240,255,.4);
  }
  .btn-primary:hover { transform:translateY(-3px); box-shadow:0 0 40px rgba(168,85,247,.7); }
  
  .btn-outline {
    background:transparent; color:#fff;
    border:2px solid rgba(255,255,255,.2);
  }
  .btn-outline:hover { border-color:#00f0ff; color:#00f0ff; }
  
  /* بخش چت */
  .chat-section {
    max-width:800px; margin:60px auto;
    padding:0 20px;
  }
  
  .chat-box {
    background:rgba(255,255,255,.04);
    border:1px solid rgba(255,255,255,.1);
    border-radius:24px;
    padding:30px;
    backdrop-filter:blur(20px);
    box-shadow:0 20px 60px rgba(0,0,0,.5);
  }
  
  .chat-box h2 {
    text-align:center; margin-bottom:25px;
    font-size:24px; color:#00f0ff;
  }
  
  .messages {
    height:300px; overflow-y:auto; padding:15px;
    background:rgba(0,0,0,.3); border-radius:16px;
    margin-bottom:20px; direction:rtl;
  }
  
  .messages::-webkit-scrollbar { width:6px; }
  .messages::-webkit-scrollbar-thumb {
    background:linear-gradient(#00f0ff,#a855f7); border-radius:10px;
  }
  
  .msg {
    padding:12px 18px; margin:10px 0;
    border-radius:16px; max-width:80%;
    animation:fadeIn .4s ease;
    font-size:15px; line-height:1.7;
  }
  
  @keyframes fadeIn {
    from { opacity:0; transform:translateY(10px); }
    to   { opacity:1; transform:translateY(0); }
  }
  
  .msg.user {
    background:linear-gradient(135deg,#00f0ff22,#a855f722);
    border:1px solid #00f0ff44;
    margin-right:auto; margin-left:0;
  }
  
  .msg.ai {
    background:linear-gradient(135deg,#a855f722,#ff00aa22);
    border:1px solid #a855f744;
    margin-left:auto; margin-right:0;
  }
  
  .input-row {
    display:flex; gap:10px;
  }
  
  .input-row input {
    flex:1; padding:15px 20px;
    background:rgba(255,255,255,.05);
    border:1px solid rgba(255,255,255,.15);
    border-radius:50px;
    color:#fff; font-size:15px; outline:none;
    transition:.3s;
  }
  .input-row input:focus { border-color:#00f0ff; box-shadow:0 0 15px rgba(0,240,255,.3); }
  
  .input-row button {
    padding:15px 35px;
    background:linear-gradient(90deg,#00f0ff,#a855f7);
    border:none; border-radius:50px;
    font-weight:700; color:#000; cursor:pointer;
    transition:.3s;
  }
  .input-row button:hover { transform:scale(1.05); }
  
  /* ویژگی‌ها */
  .features {
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:25px;
    max-width:1100px;
    margin:80px auto;
    padding:0 20px;
  }
  
  .feature-card {
    background:rgba(255,255,255,.03);
    border:1px solid rgba(255,255,255,.08);
    border-radius:20px;
    padding:35px 25px;
    text-align:center;
    transition:.4s;
    cursor:pointer;
  }
  
  .feature-card:hover {
    transform:translateY(-8px);
    border-color:#00f0ff;
    box-shadow:0 15px 40px rgba(0,240,255,.2);
  }
  
  .feature-card .icon {
    font-size:44px; margin-bottom:18px;
  }
  
  .feature-card h3 {
    font-size:19px; margin-bottom:12px; color:#00f0ff;
  }
  
  .feature-card p {
    color:#94a3b8; font-size:14px; line-height:1.8;
  }
  
  footer {
    text-align:center; padding:40px 20px;
    border-top:1px solid rgba(255,255,255,.08);
    color:#64748b; font-size:14px;
  }
  footer span { color:#00f0ff; }
  
  @media(max-width:768px) {
    header { padding:15px 20px; flex-direction:column; gap:15px; }
    nav ul { gap:20px; flex-wrap:wrap; justify-content:center; }
    .hero h1 { font-size:38px; }
    .btn-group { flex-direction:column; align-items:center; }
  }
</style>
</head>
<body>

<canvas id="bg"></canvas>

<header>
  <div class="logo">NEXAI</div>
  <nav>
    <ul>
      <li><a href="#home">خانه</a></li>
      <li><a href="#chat">گفتگو</a></li>
      <li><a href="#features">ویژگی‌ها</a></li>
      <li><a href="#about">درباره ما</a></li>
    </ul>
  </nav>
</header>

<section class="hero" id="home">
  <h1>NEXAI<br>هوش مصنوعی نسل جدید</h1>
  <p>
    با قدرت هوش مصنوعی پیشرفته، سوالاتت را بپرس، ایده‌هایت را بساز و
    دنیای جدیدی از خلاقیت را کشف کن. سریع، هوشمند و همیشه در دسترس.
  </p>
  <div class="btn-group">
    <a href="#chat" class="btn btn-primary">شروع گفتگو ✨</a>
    <a href="#features" class="btn btn-outline">مشاهده ویژگی‌ها</a>
  </div>
</section>

<section class="chat-section" id="chat">
  <div class="chat-box">
    <h2>💬 گفتگو با NEXAI</h2>
    <div class="messages" id="messages">
      <div class="msg ai">سلام! من NEXAI هستم 🤖 چطور می‌توانم کمکت کنم؟</div>
    </div>
    <div class="input-row">
      <input type="text" id="userInput" placeholder="پیام خود را بنویسید...">
      <button onclick="sendMessage()">ارسال</button>
    </div>
  </div>
</section>

<section class="features" id="features">
  <div class="feature-card">
    <div class="icon">⚡</div>
    <h3>پاسخ‌دهی سریع</h3>
    <p>پاسخ‌ها در کسری از ثانیه با دقت بالا و پردازش پیشرفته.</p>
  </div>
  <div class="feature-card">
    <div class="icon">🧠</div>
    <h3>هوش پیشرفته</h3>
    <p>مدل‌های زبانی قدرتمند برای درک عمیق و پاسخ‌های هوشمندانه.</p>
  </div>
  <div class="feature-card">
    <div class="icon">🔒</div>
    <h3>امنیت کامل</h3>
    <p>حریم خصوصی شما اولویت ماست. همه داده‌ها رمزنگاری می‌شوند.</p>
  </div>
  <div class="feature-card">
    <div class="icon">🌍</div>
    <h3>پشتیبانی چندزبانه</h3>
    <p>به فارسی، انگلیسی و ده‌ها زبان دیگر با شما گفتگو می‌کنم.</p>
  </div>
  <div class="feature-card">
    <div class="icon">🎨</div>
    <h3>خلاقیت بی‌پایان</h3>
    <p>تولید متن، ایده‌پردازی، کدنویسی و خلق محتوای خلاقانه.</p>
  </div>
  <div class="feature-card">
    <div class="icon">📱</div>
    <h3>همه دستگاه‌ها</h3>
    <p>روی موبایل، تبلت و دسکتاپ به‌راحتی در دسترس هستم.</p>
  </div>
</section>

<footer id="about">
  <p>© 2025 <span>NEXAI</span> - تمامی حقوق محفوظ است | ساخته‌شده با ❤️ و هوش مصنوعی</p>
</footer>

<script>
// === پس‌زمینه ذرات متحرک ===
const canvas = document.getElementById('bg');
const ctx = canvas.getContext('2d');
let particles = [];

function resize() {
  canvas.width = window.innerWidth;
  canvas.height = window.innerHeight;
}
resize();
window.addEventListener('resize', resize);

for (let i = 0; i < 80; i++) {
  particles.push({
    x: Math.random() * canvas.width,
    y: Math.random() * canvas.height,
    r: Math.random() * 2 + 0.5,
    dx: (Math.random() - 0.5) * 0.6,
    dy: (Math.random() - 0.5) * 0.6
  });
}

function animate() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  particles.forEach(p => {
    ctx.beginPath();
    ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
    ctx.fillStyle = 'rgba(0,240,255,0.6)';
    ctx.fill();
    p.x += p.dx;
    p.y += p.dy;
    if (p.x < 0 || p.x > canvas.width) p.dx *= -1;
    if (p.y < 0 || p.y > canvas.height) p.dy *= -1;
  });
  requestAnimationFrame(animate);
}
animate();

// === چت ===
const messagesEl = document.getElementById('messages');
const inputEl = document.getElementById('userInput');

function addMessage(text, type) {
  const div = document.createElement('div');
  div.className = 'msg ' + type;
  div.textContent = text;
  messagesEl.appendChild(div);
  messagesEl.scrollTop = messagesEl.scrollHeight;
}

// پاسخ‌های ساده (دمو)
const replies = {
  'سلام': 'سلام! خوش آمدی 👋 چطور می‌تونم کمکت کنم؟',
  'اسمت چیه': 'من NEXAI هستم، هوش مصنوعی نسل جدید 🤖',
  'چیکار میتونی': 'می‌تونم به سوالات پاسخ بدم، ایده بدم، متن بنویسم و کمکت کنم خلاق‌تر باشی ✨',
  'خداحافظ': 'خداحافظ! مراقب خودت باش 👋'
};

function getReply(msg) {
  msg = msg.trim().toLowerCase();
  for (let key in replies) {
    if (msg.includes(key)) return replies[key];
  }
  return 'سوال جالبیه! در نسخه کامل، با هوش مصنوعی واقعی به تو پاسخ می‌دم 🌟 (این یک دموی نمایشی است)';
}

function sendMessage() {
  const text = inputEl.value.trim();
  if (!text) return;
  addMessage(text, 'user');
  inputEl.value = '';
  
  setTimeout(() => {
    addMessage(getReply(text), 'ai');
  }, 500);
}

inputEl.addEventListener('keypress', e => {
  if (e.key === 'Enter') sendMessage();
});
</script>

</body>
</html>
