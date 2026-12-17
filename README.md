<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>NEXAI | هوش مصنوعی پیشرفته</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  * { margin:0; padding:0; box-sizing:border-box; font-family:'Vazirmatn', 'Segoe UI', sans-serif; -webkit-tap-highlight-color:transparent; }
  
  :root {
    --bg-main: #0a1428;
    --bg-sidebar: #060d1f;
    --bg-chat: #0f1b33;
    --bg-input: #1a2a47;
    --bg-hover: #16243d;
    --bg-message-ai: #132238;
    --border: #1e2f4d;
    --border-light: #2a3f63;
    --text-primary: #e8eef7;
    --text-secondary: #8b9bb8;
    --text-muted: #5a6b87;
    --accent: #4a9eff;
    --accent-hover: #3b8ae8;
    --accent-glow: rgba(74, 158, 255, 0.15);
    --gradient-2: linear-gradient(135deg, #2563eb 0%, #1e40af 100%);
  }
  
  html, body { height: 100%; overflow: hidden; }
  body { background: var(--bg-main); color: var(--text-primary); display: flex; }
  
  /* بک‌دراپ موبایل */
  .sidebar-backdrop {
    display: none; position: fixed; inset: 0;
    background: rgba(0,0,0,0.6); backdrop-filter: blur(3px);
    z-index: 998; animation: fadeIn 0.2s ease;
  }
  .sidebar-backdrop.active { display: block; }
  @keyframes fadeIn { from { opacity:0; } to { opacity:1; } }
  
  /* سایدبار */
  .sidebar {
    width: 280px; background: var(--bg-sidebar);
    border-left: 1px solid var(--border);
    display: flex; flex-direction: column;
    position: relative; z-index: 999;
    transition: transform 0.3s ease, width 0.3s ease;
    flex-shrink: 0;
  }
  .sidebar-header {
    padding: 16px; display: flex; align-items: center;
    justify-content: space-between; border-bottom: 1px solid var(--border);
  }
  .brand { display: flex; align-items: center; gap: 10px; font-weight: 800; font-size: 20px; }
  .brand-logo {
    width: 34px; height: 34px; border-radius: 10px;
    background: var(--gradient-2); display: flex; align-items: center; justify-content: center;
    font-size: 18px; box-shadow: 0 0 20px rgba(37,99,235,0.5);
  }
  .brand-text {
    background: linear-gradient(135deg, #60a5fa, #3b82f6);
    -webkit-background-clip: text; background-clip: text; color: transparent;
  }
  .close-sidebar-btn {
    background: transparent; border: none; color: var(--text-secondary);
    font-size: 20px; cursor: pointer; padding: 6px; border-radius: 6px;
    display: none;
  }
  .new-chat-btn {
    margin: 16px; padding: 12px 16px; background: transparent;
    border: 1px solid var(--border-light); border-radius: 10px;
    color: var(--text-primary); font-family: inherit; font-size: 14px;
    font-weight: 500; cursor: pointer;
    display: flex; align-items: center; justify-content: center; gap: 8px;
    transition: all 0.2s;
  }
  .new-chat-btn:hover { background: var(--bg-hover); border-color: var(--accent); }
  .sidebar-section-title {
    padding: 12px 20px 8px; font-size: 11px;
    font-weight: 600; color: var(--text-muted); letter-spacing: 1px;
  }
  .chat-list { flex: 1; overflow-y: auto; padding: 0 8px; }
  .chat-list::-webkit-scrollbar { width: 6px; }
  .chat-list::-webkit-scrollbar-thumb { background: var(--border-light); border-radius: 3px; }
  .chat-item {
    padding: 10px 12px; margin: 2px 0; border-radius: 8px; cursor: pointer;
    font-size: 13px; color: var(--text-secondary); display: flex;
    align-items: center; gap: 10px; transition: all 0.2s;
    position: relative;
  }
  .chat-item:hover { background: var(--bg-hover); color: var(--text-primary); }
  .chat-item.active { background: var(--bg-hover); color: var(--text-primary); border-right: 3px solid var(--accent); }
  .chat-item span:last-child { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; flex: 1; }
  .chat-delete {
    position: absolute; left: 6px; top: 50%; transform: translateY(-50%);
    background: transparent; border: none; color: var(--text-muted);
    cursor: pointer; font-size: 14px; padding: 4px; border-radius: 4px;
    opacity: 0; transition: all 0.2s;
  }
  .chat-item:hover .chat-delete { opacity: 1; }
  .chat-delete:hover { color: #ef4444; background: rgba(239,68,68,0.1); }
  .sidebar-footer { padding: 16px; border-top: 1px solid var(--border); }
  .user-info { display: flex; align-items: center; gap: 10px; padding: 8px; border-radius: 8px; }
  .user-avatar {
    width: 34px; height: 34px; border-radius: 50%;
    background: var(--gradient-2); display: flex; align-items: center;
    justify-content: center; font-weight: 700; font-size: 14px; flex-shrink: 0;
  }
  .user-name { font-size: 13px; font-weight: 500; }
  .user-plan { font-size: 11px; color: var(--text-muted); }
  
  /* بخش اصلی */
  .main {
    flex: 1; display: flex; flex-direction: column;
    background: var(--bg-main); min-width: 0;
    height: 100vh; height: 100dvh;
  }
  .topbar {
    padding: 12px 16px; display: flex; align-items: center;
    justify-content: space-between; border-bottom: 1px solid var(--border);
    background: rgba(10, 20, 40, 0.9); backdrop-filter: blur(10px);
    flex-shrink: 0;
  }
  .menu-btn {
    background: transparent; border: none; color: var(--text-secondary);
    font-size: 22px; cursor: pointer; padding: 6px 10px; border-radius: 6px;
    transition: all 0.2s; line-height: 1;
  }
  .menu-btn:hover { background: var(--bg-hover); color: var(--text-primary); }
  .model-badge {
    display: flex; align-items: center; gap: 8px;
    padding: 6px 14px; background: var(--bg-hover);
    border: 1px solid var(--border-light); border-radius: 20px;
    font-size: 12px; color: var(--text-secondary);
  }
  .model-dot {
    width: 8px; height: 8px; border-radius: 50%;
    background: #10b981; box-shadow: 0 0 8px #10b981;
    animation: pulse 2s infinite;
  }
  @keyframes pulse { 0%,100% { opacity:1; } 50% { opacity:0.5; } }
  .api-status {
    font-size: 12px; padding: 6px 12px;
    border-radius: 8px; border: 1px solid var(--border-light);
    color: var(--text-secondary); background: transparent;
    white-space: nowrap; cursor: pointer;
  }
  .api-status.ok { color: #10b981; border-color: rgba(16,185,129,0.4); background: rgba(16,185,129,0.1); }
  
  /* ناحیه پیام‌ها */
  .chat-area {
    flex: 1; overflow-y: auto; padding: 24px 16px;
    display: flex; flex-direction: column; align-items: center;
    scroll-behavior: smooth; position: relative;
  }
  .chat-area::-webkit-scrollbar { width: 6px; }
  .chat-area::-webkit-scrollbar-thumb { background: var(--border-light); border-radius: 4px; }
  .messages-container {
    width: 100%; max-width: 800px;
    display: flex; flex-direction: column; gap: 20px;
  }
  
  .welcome {
    display: flex; flex-direction: column; align-items: center;
    justify-content: center; text-align: center;
    padding: 40px 16px; min-height: 50vh;
    animation: fadeInUp 0.6s ease;
  }
  @keyframes fadeInUp { from { opacity:0; transform:translateY(20px); } to { opacity:1; transform:translateY(0); } }
  .welcome-logo {
    width: 64px; height: 64px; border-radius: 18px;
    background: var(--gradient-2); display: flex; align-items: center;
    justify-content: center; font-size: 32px; margin-bottom: 20px;
    box-shadow: 0 0 40px rgba(37,99,235,0.4);
  }
  .welcome h1 {
    font-size: 26px; font-weight: 700; margin-bottom: 10px;
    background: linear-gradient(135deg, #ffffff, #93c5fd);
    -webkit-background-clip: text; background-clip: text; color: transparent;
  }
  .welcome p { color: var(--text-secondary); font-size: 14px; margin-bottom: 28px; line-height: 1.7; }
  .suggestions {
    display: grid; grid-template-columns: repeat(2, 1fr);
    gap: 10px; width: 100%; max-width: 600px;
  }
  .suggestion {
    padding: 12px 14px; background: var(--bg-message-ai);
    border: 1px solid var(--border); border-radius: 12px;
    text-align: right; cursor: pointer; transition: all 0.2s;
    color: var(--text-secondary); font-size: 12px; line-height: 1.6;
  }
  .suggestion:hover {
    background: var(--bg-hover); border-color: var(--accent);
    color: var(--text-primary); transform: translateY(-2px);
  }
  .suggestion-title { font-weight: 600; color: var(--text-primary); margin-bottom: 4px; font-size: 13px; }
  
  /* پیام‌ها */
  .message {
    display: flex; gap: 12px; animation: messageIn 0.4s ease;
    align-items: flex-start;
  }
  @keyframes messageIn { from { opacity:0; transform:translateY(10px); } to { opacity:1; transform:translateY(0); } }
  .message-avatar {
    width: 32px; height: 32px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 15px; flex-shrink: 0; font-weight: 700;
  }
  .message.user .message-avatar { background: var(--bg-hover); border: 1px solid var(--border-light); color: var(--text-secondary); }
  .message.ai .message-avatar { background: var(--gradient-2); box-shadow: 0 0 15px rgba(37,99,235,0.4); }
  .message-content { flex: 1; padding-top: 2px; min-width: 0; }
  .message-name { font-size: 12px; font-weight: 600; color: var(--text-secondary); margin-bottom: 4px; }
  .message-text {
    font-size: 14px; line-height: 1.9; color: var(--text-primary);
    white-space: pre-wrap; word-wrap: break-word; overflow-wrap: break-word;
  }
  .message.user .message-text { color: var(--text-secondary); }
  .message-text code {
    background: var(--bg-sidebar); padding: 2px 6px; border-radius: 4px;
    font-family: 'Courier New', monospace; font-size: 12px;
    color: #93c5fd; direction: ltr; display: inline-block;
  }
  .message-text pre {
    background: var(--bg-sidebar); padding: 12px 14px; border-radius: 10px;
    border: 1px solid var(--border); overflow-x: auto;
    direction: ltr; margin: 10px 0; font-size: 12px;
  }
  .message-text pre code { background: transparent; padding: 0; color: #a5d6ff; }
  
  .message-actions {
    display: flex; gap: 6px; margin-top: 10px; opacity: 0; transition: opacity 0.2s;
  }
  .message:hover .message-actions { opacity: 1; }
  @media (hover: none) { .message-actions { opacity: 1; } }
  .msg-action {
    background: transparent; border: 1px solid var(--border);
    color: var(--text-muted); padding: 4px 10px; border-radius: 6px;
    font-family: inherit; font-size: 11px; cursor: pointer; transition: all 0.2s;
  }
  .msg-action:hover { background: var(--bg-hover); border-color: var(--accent); color: var(--accent); }
  
  /* تایپینگ */
  .typing-indicator { display: flex; gap: 4px; padding: 8px 0; }
  .typing-indicator span {
    width: 7px; height: 7px; border-radius: 50%;
    background: var(--accent); animation: typing 1.4s infinite;
  }
  .typing-indicator span:nth-child(2) { animation-delay: 0.2s; }
  .typing-indicator span:nth-child(3) { animation-delay: 0.4s; }
  @keyframes typing { 0%,60%,100% { transform:translateY(0); opacity:0.5; } 30% { transform:translateY(-6px); opacity:1; } }
  
  /* ناحیه ورودی */
  .input-area {
    padding: 12px 16px 16px; background: var(--bg-main);
    flex-shrink: 0; border-top: 1px solid var(--border);
  }
  .input-container {
    width: 100%; max-width: 800px; margin: 0 auto;
    background: var(--bg-input); border: 1px solid var(--border-light);
    border-radius: 14px; padding: 6px; display: flex;
    align-items: flex-end; gap: 6px; transition: all 0.2s;
    box-shadow: 0 4px 20px rgba(0,0,0,0.3);
  }
  .input-container:focus-within {
    border-color: var(--accent);
    box-shadow: 0 0 0 3px var(--accent-glow), 0 4px 20px rgba(0,0,0,0.3);
  }
  .input-container textarea {
    flex: 1; background: transparent; border: none;
    color: var(--text-primary); font-family: inherit;
    font-size: 14px; resize: none; outline: none;
    padding: 10px 8px; max-height: 140px; line-height: 1.7; min-width: 0;
  }
  .input-container textarea::placeholder { color: var(--text-muted); }
  .send-btn {
    width: 40px; height: 40px; border-radius: 10px;
    background: var(--accent); border: none; color: #fff;
    cursor: pointer; display: flex; align-items: center; justify-content: center;
    transition: all 0.2s; flex-shrink: 0;
  }
  .send-btn svg { width: 20px; height: 20px; }
  .send-btn:hover:not(:disabled) { background: var(--accent-hover); box-shadow: 0 0 20px rgba(74,158,255,0.5); }
  .send-btn:disabled { background: var(--bg-hover); color: var(--text-muted); cursor: not-allowed; }
  .send-btn.stop { background: #ef4444; }
  .send-btn.stop:hover { background: #dc2626; }
  .input-footer { text-align: center; font-size: 10px; color: var(--text-muted); margin-top: 8px; }
  
  /* موبایل */
  @media (max-width: 768px) {
    .sidebar {
      position: fixed; right: 0; top: 0; bottom: 0;
      width: 280px; transform: translateX(100%);
      box-shadow: -10px 0 40px rgba(0,0,0,0.7);
    }
    .sidebar.open { transform: translateX(0); }
    .close-sidebar-btn { display: flex; align-items: center; justify-content: center; }
    .suggestions { grid-template-columns: 1fr; }
    .welcome h1 { font-size: 22px; }
    .message-avatar { width: 28px; height: 28px; font-size: 13px; }
    .message-text { font-size: 13px; }
  }
  @media (max-width: 400px) {
    .model-badge span:last-child { display: none; }
    .welcome h1 { font-size: 20px; }
  }
</style>
</head>
<body>

<div class="sidebar-backdrop" id="sidebarBackdrop"></div>

<aside class="sidebar" id="sidebar">
  <div class="sidebar-header">
    <div class="brand">
      <div class="brand-logo">⚡</div>
      <span class="brand-text">NEXAI</span>
    </div>
    <button class="close-sidebar-btn" id="closeSidebarBtn">✕</button>
  </div>
  <button class="new-chat-btn" id="newChatBtn"><span>＋</span> گفتگوی جدید</button>
  <div class="sidebar-section-title">گفتگوهای اخیر</div>
  <div class="chat-list" id="chatList"></div>
  <div class="sidebar-footer">
    <div class="user-info">
      <div class="user-avatar">U</div>
      <div>
        <div class="user-name">کاربر عزیز</div>
        <div class="user-plan">NEXAI Pro</div>
      </div>
    </div>
  </div>
</aside>

<main class="main">
  <div class="topbar">
    <button class="menu-btn" id="menuBtn" title="منو">☰</button>
    <div class="model-badge">
      <div class="model-dot"></div>
      <span>Gemini 2.0 Flash</span>
    </div>
    <button class="api-status" id="apiStatus">🔑 توکن در کد</button>
  </div>
  
  <div class="chat-area" id="chatArea">
    <div class="messages-container" id="messagesContainer">
      <div class="welcome" id="welcome">
        <div class="welcome-logo">⚡</div>
        <h1>چطور می‌تونم کمکت کنم؟</h1>
        <p>من NEXAI هستم، دستیار هوشمند تو. هر سوالی داری بپرس.</p>
        <div class="suggestions">
          <div class="suggestion" data-text="یک شعر زیبا درباره دریا بنویس">
            <div class="suggestion-title">✍️ نوشتن</div>
            یک شعر زیبا درباره دریا بنویس
          </div>
          <div class="suggestion" data-text="تفاوت بین Python و JavaScript را توضیح بده">
            <div class="suggestion-title">💻 کدنویسی</div>
            تفاوت Python و JavaScript را توضیح بده
          </div>
          <div class="suggestion" data-text="ایده برای استارتاپ هوش مصنوعی پیشنهاد بده">
            <div class="suggestion-title">💡 ایده‌پردازی</div>
            ایده برای استارتاپ هوش مصنوعی پیشنهاد بده
          </div>
          <div class="suggestion" data-text="معمای ریاضی ۲x + ۵ = ۱۷ را حل کن">
            <div class="suggestion-title">🧮 ریاضی</div>
            معمای ریاضی ۲x + ۵ = ۱۷ را حل کن
          </div>
        </div>
      </div>
    </div>
  </div>
  
  <div class="input-area">
    <div class="input-container">
      <textarea id="userInput" placeholder="پیام خود را بنویسید..." rows="1"></textarea>
      <button class="send-btn" id="sendBtn" disabled>
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <line x1="22" y1="2" x2="11" y2="13"></line>
          <polygon points="22 2 15 22 11 13 2 9 22 2"></polygon>
        </svg>
      </button>
    </div>
    <div class="input-footer">NEXAI ممکن است اشتباه کند. لطفاً اطلاعات مهم را بررسی کنید.</div>
  </div>
</main>

<script>
// ========================================================
// 🔑 توکن خود را اینجا بگذارید:
// ========================================================
const GEMINI_API_KEY = "AIzaSy...توکن_خودت_اینجا...";

// مدل و تنظیمات
const MODEL = "gemini-2.0-flash";
const MAX_TOKENS = 2048;
const TEMPERATURE = 0.9;
const SYSTEM_PROMPT = "تو NEXAI هستی، یک دستیار هوش مصنوعی فارسی‌زبان، دقیق، دوستانه و خلاق. پاسخ‌ها را به فارسی روان و با ساختار مناسب بده. برای کد از ``` استفاده کن.";

// ========================================================
// State
// ========================================================
let conversationHistory = [];
let isGenerating = false;
let currentAbortController = null;
let chats = JSON.parse(localStorage.getItem('nexai_chats') || '[]');
let currentChatId = null;
const THEME_STORAGE_KEY = 'nexai_theme';

// ========================================================
// DOM
// ========================================================
const chatArea = document.getElementById('chatArea');
const messagesContainer = document.getElementById('messagesContainer');
const userInput = document.getElementById('userInput');
const sendBtn = document.getElementById('sendBtn');
const welcome = document.getElementById('welcome');
const sidebar = document.getElementById('sidebar');
const sidebarBackdrop = document.getElementById('sidebarBackdrop');
const chatList = document.getElementById('chatList');
const menuBtn = document.getElementById('menuBtn');
const closeSidebarBtn = document.getElementById('closeSidebarBtn');
const newChatBtn = document.getElementById('newChatBtn');
const apiStatus = document.getElementById('apiStatus');

// ========================================================
// Init
// ========================================================
renderChatList();
updateApiStatus();
setTimeout(() => userInput.focus(), 300);

function updateApiStatus() {
  const hasKey = GEMINI_API_KEY && GEMINI_API_KEY.length > 20 && !GEMINI_API_KEY.includes("توکن_خودت");
  if (hasKey) {
    apiStatus.textContent = '✅ API فعال';
    apiStatus.classList.add('ok');
  } else {
    apiStatus.textContent = '⚠️ توکن وارد کن';
    apiStatus.classList.remove('ok');
  }
}

// ========================================================
// Sidebar (کار می‌کنه!)
// ========================================================
function openSidebar() {
  sidebar.classList.add('open');
  sidebarBackdrop.classList.add('active');
}
function closeSidebar() {
  sidebar.classList.remove('open');
  sidebarBackdrop.classList.remove('active');
}
menuBtn.addEventListener('click', openSidebar);
closeSidebarBtn.addEventListener('click', closeSidebar);
sidebarBackdrop.addEventListener('click', closeSidebar);

// ========================================================
// Auto Resize & Keys
// ========================================================
function autoResize(el) {
  el.style.height = 'auto';
  el.style.height = Math.min(el.scrollHeight, 140) + 'px';
  sendBtn.disabled = !el.value.trim() || isGenerating;
}

userInput.addEventListener('input', (e) => autoResize(e.target));

userInput.addEventListener('keydown', (e) => {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault();
    if (!sendBtn.disabled) sendMessage();
  }
});

sendBtn.addEventListener('click', sendMessage);

// ========================================================
// Suggestions
// ========================================================
document.querySelectorAll('.suggestion').forEach(el => {
  el.addEventListener('click', () => {
    userInput.value = el.dataset.text;
    autoResize(userInput);
    sendMessage();
  });
});

// ========================================================
// Messages Helpers
// ========================================================
function escapeHtml(text) {
  const div = document.createElement('div');
  div.textContent = text;
  return div.innerHTML;
}

function formatText(text) {
  text = text.replace(/```(\w+)?\n?([\s\S]*?)```/g, (_, lang, code) => {
    return `<pre><code>${escapeHtml(code.trim())}</code></pre>`;
  });
  text = text.replace(/`([^`]+)`/g, (_, code) => `<code>${escapeHtml(code)}</code>`);
  text = text.replace(/\*\*([^*]+)\*\*/g, '<strong>$1</strong>');
  return text;
}

function addMessage(text, role) {
  if (welcome) welcome.style.display = 'none';
  
  const msgEl = document.createElement('div');
  msgEl.className = `message ${role}`;
  
  const avatar = role === 'user' ? '👤' : '⚡';
  const name = role === 'user' ? 'شما' : 'NEXAI';
  
  let actionsHTML = '';
  if (role === 'ai') {
    actionsHTML = `
      <div class="message-actions">
        <button class="msg-action" data-action="copy">📋 کپی</button>
        <button class="msg-action" data-action="regen">🔄 بازسازی</button>
      </div>
    `;
  }
  
  msgEl.innerHTML = `
    <div class="message-avatar">${avatar}</div>
    <div class="message-content">
      <div class="message-name">${name}</div>
      <div class="message-text">${formatText(escapeHtml(text))}</div>
      ${actionsHTML}
    </div>
  `;
  
  // Event delegation برای دکمه‌های اکشن
  if (role === 'ai') {
    msgEl.querySelectorAll('.msg-action').forEach(btn => {
      btn.addEventListener('click', () => {
        if (btn.dataset.action === 'copy') copyMessage(btn);
        if (btn.dataset.action === 'regen') regenerate();
      });
    });
  }
  
  messagesContainer.appendChild(msgEl);
  scrollToBottom();
  return msgEl;
}

function addTypingIndicator() {
  const msgEl = document.createElement('div');
  msgEl.className = 'message ai';
  msgEl.id = 'typing';
  msgEl.innerHTML = `
    <div class="message-avatar">⚡</div>
    <div class="message-content">
      <div class="message-name">NEXAI</div>
      <div class="typing-indicator">
        <span></span><span></span><span></span>
      </div>
    </div>
  `;
  messagesContainer.appendChild(msgEl);
  scrollToBottom();
}

function removeTypingIndicator() {
  const typing = document.getElementById('typing');
  if (typing) typing.remove();
}

function scrollToBottom() {
  setTimeout(() => {
    chatArea.scrollTop = chatArea.scrollHeight;
  }, 50);
}

// ========================================================
// Copy & Regenerate
// ========================================================
async function copyMessage(btn) {
  const text = btn.closest('.message-content').querySelector('.message-text').textContent;
  try {
    await navigator.clipboard.writeText(text);
    const old = btn.textContent;
    btn.textContent = '✅ کپی شد';
    setTimeout(() => btn.textContent = old, 1500);
  } catch (e) {
    btn.textContent = '❌ خطا';
    setTimeout(() => btn.textContent = '📋 کپی', 1500);
  }
}

async function regenerate() {
  if (isGenerating || !GEMINI_API_KEY) return;
  
  const messages = messagesContainer.querySelectorAll('.message');
  if (messages.length < 2) return;
  
  const lastAI = messages[messages.length - 1];
  if (!lastAI.classList.contains('ai')) return;
  
  lastAI.remove();
  
  if (conversationHistory.length >= 2 && conversationHistory[conversationHistory.length - 1].role === 'model') {
    conversationHistory.pop();
  }
  
  const lastUserMsg = conversationHistory[conversationHistory.length - 1];
  if (!lastUserMsg || lastUserMsg.role !== 'user') return;
  
  const userText = lastUserMsg.parts[0].text;
  conversationHistory.pop();
  
  isGenerating = true;
  sendBtn.disabled = true;
  sendBtn.classList.add('stop');
  sendBtn.innerHTML = '<svg viewBox="0 0 24 24" fill="currentColor"><rect x="6" y="6" width="12" height="12" rx="2"/></svg>';
  
  addTypingIndicator();
  currentAbortController = new AbortController();
  
  try {
    const reply = await callGemini(userText, currentAbortController.signal);
    removeTypingIndicator();
    addMessage(reply, 'ai');
    saveCurrentChat();
  } catch (err) {
    removeTypingIndicator();
    if (err.name === 'AbortError') {
      addMessage('⏹️ تولید متوقف شد.', 'ai');
    } else {
      addMessage('❌ خطا: ' + err.message, 'ai');
    }
  } finally {
    isGenerating = false;
    currentAbortController = null;
    sendBtn.classList.remove('stop');
    sendBtn.disabled = !userInput.value.trim();
    sendBtn.innerHTML = `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="22" y1="2" x2="11" y2="13"></line><polygon points="22 2 15 22 11 13 2 9 22 2"></polygon></svg>`;
  }
}

// ========================================================
// Send Message
// ========================================================
async function sendMessage() {
  if (isGenerating) {
    stopGeneration();
    return;
  }
  
  const text = userInput.value.trim();
  if (!text) return;
  
  // بررسی توکن
  if (!GEMINI_API_KEY || GEMINI_API_KEY.includes("توکن_خودت")) {
    addMessage('⚠️ لطفاً توکن Gemini را در خط اول اسکریپت (GEMINI_API_KEY) قرار دهید.', 'ai');
    return;
  }
  
  isGenerating = true;
  sendBtn.disabled = false;
  sendBtn.classList.add('stop');
  sendBtn.innerHTML = '<svg viewBox="0 0 24 24" fill="currentColor"><rect x="6" y="6" width="12" height="12" rx="2"/></svg>';
  
  addMessage(text, 'user');
  userInput.value = '';
  userInput.style.height = 'auto';
  
  addTypingIndicator();
  currentAbortController = new AbortController();
  
  try {
    const reply = await callGemini(text, currentAbortController.signal);
    removeTypingIndicator();
    addMessage(reply, 'ai');
    saveCurrentChat();
  } catch (err) {
    removeTypingIndicator();
    if (err.name === 'AbortError') {
      addMessage('⏹️ تولید متوقف شد.', 'ai');
    } else {
      addMessage('❌ خطا در ارتباط: ' + err.message + '\n\nلطفاً توکن و اتصال اینترنت خود را بررسی کنید.', 'ai');
    }
  } finally {
    isGenerating = false;
    currentAbortController = null;
    sendBtn.classList.remove('stop');
    sendBtn.disabled = !userInput.value.trim();
    sendBtn.innerHTML = `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="22" y1="2" x2="11" y2="13"></line><polygon points="22 2 15 22 11 13 2 9 22 2"></polygon></svg>`;
    userInput.focus();
  }
}

function stopGeneration() {
  if (currentAbortController) {
    currentAbortController.abort();
    currentAbortController = null;
  }
}

// ========================================================
// Gemini API
// ========================================================
async function callGemini(userText, signal) {
  conversationHistory.push({ role: 'user', parts: [{ text: userText }] });
  
  const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${MODEL}:generateContent?key=${GEMINI_API_KEY}`;
  
  const res = await fetch(endpoint, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    signal: signal,
    body: JSON.stringify({
      contents: conversationHistory,
      systemInstruction: { parts: [{ text: SYSTEM_PROMPT }] },
      generationConfig: { temperature: TEMPERATURE, maxOutputTokens: MAX_TOKENS }
    })
  });
  
  if (!res.ok) {
    const err = await res.text();
    throw new Error(`HTTP ${res.status} - ${err.substring(0, 200)}`);
  }
  
  const data = await res.json();
  const reply = data.candidates?.[0]?.content?.parts?.[0]?.text || 'پاسخی دریافت نشد.';
  
  conversationHistory.push({ role: 'model', parts: [{ text: reply }] });
  return reply;
}

// ========================================================
// Chat Management
// ========================================================
newChatBtn.addEventListener('click', newChat);

function newChat() {
  if (conversationHistory.length > 0) saveCurrentChat();
  conversationHistory = [];
  messagesContainer.innerHTML = '';
  messagesContainer.appendChild(welcome);
  welcome.style.display = 'flex';
  currentChatId = null;
  renderChatList();
  closeSidebar();
  userInput.focus();
}

function saveCurrentChat() {
  if (conversationHistory.length === 0) return;
  
  const firstMsg = conversationHistory[0].parts[0].text;
  const title = firstMsg.substring(0, 35) + (firstMsg.length > 35 ? '...' : '');
  
  let chat = chats.find(c => c.id === currentChatId);
  if (!chat) {
    chat = { id: Date.now(), title: title, messages: [], history: [] };
    chats.unshift(chat);
    currentChatId = chat.id;
  }
  
  chat.messages = Array.from(messagesContainer.querySelectorAll('.message')).map(el => ({
    role: el.classList.contains('user') ? 'user' : 'ai',
    text: el.querySelector('.message-text').textContent
  }));
  chat.history = [...conversationHistory];
  
  localStorage.setItem('nexai_chats', JSON.stringify(chats.slice(0, 20)));
  renderChatList();
}

function renderChatList() {
  chatList.innerHTML = '';
  if (chats.length === 0) {
    chatList.innerHTML = '<div style="padding:16px 12px;font-size:12px;color:var(--text-muted);text-align:center;">هنوز گفتگویی ندارید</div>';
    return;
  }
  chats.forEach(chat => {
    const item = document.createElement('div');
    item.className = 'chat-item' + (chat.id === currentChatId ? ' active' : '');
    item.innerHTML = `
      <span>💬</span>
      <span>${escapeHtml(chat.title)}</span>
      <button class="chat-delete" title="حذف">🗑</button>
    `;
    item.addEventListener('click', (e) => {
      if (e.target.classList.contains('chat-delete')) {
        deleteChat(chat.id, e);
      } else {
        loadChat(chat.id);
      }
    });
    chatList.appendChild(item);
  });
}

function deleteChat(id, e) {
  e.stopPropagation();
  if (!confirm('این گفتگو حذف شود؟')) return;
  chats = chats.filter(c => c.id !== id);
  localStorage.setItem('nexai_chats', JSON.stringify(chats));
  if (currentChatId === id) newChat();
  else renderChatList();
}

function loadChat(id) {
  const chat = chats.find(c => c.id === id);
  if (!chat) return;
  
  currentChatId = id;
  conversationHistory = [...chat.history];
  messagesContainer.innerHTML = '';
  
  chat.messages.forEach(m => {
    const msgEl = document.createElement('div');
    msgEl.className = `message ${m.role}`;
    const avatar = m.role === 'user' ? '👤' : '⚡';
    const name = m.role === 'user' ? 'شما' : 'NEXAI';
    msgEl.innerHTML = `
      <div class="message-avatar">${avatar}</div>
      <div class="message-content">
        <div class="message-name">${name}</div>
        <div class="message-text">${formatText(escapeHtml(m.text))}</div>
      </div>
    `;
    messagesContainer.appendChild(msgEl);
  });
  
  renderChatList();
  scrollToBottom();
  closeSidebar();
}

// ========================================================
// Theme Toggle (ذخیره)
// ========================================================
// تم فعلی آبی سرمه‌ای است — اگر خواستی تم روشن اضافه کنم بگو
</script>
</body>
</html>
