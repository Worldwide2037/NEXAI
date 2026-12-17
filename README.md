<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
<title>NEXAI</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  * { margin:0; padding:0; box-sizing:border-box; font-family:'Vazirmatn', sans-serif; -webkit-tap-highlight-color:transparent; }
  
  :root {
    --bg-app: #0d1117;
    --bg-sidebar: #161b22;
    --bg-surface: #1c2331;
    --bg-hover: #262f40;
    --bg-user-bubble: #1e3264;
    --bg-chip: #242c3d;
    --border: rgba(255,255,255,0.08);
    --border-focus: rgba(74,158,255,0.55);
    --text-main: #eceff4;
    --text-sub: #9aa7bd;
    --text-muted: #647086;
    --accent: #3b82f6;
    --accent-disabled: #2a3242;
    --trans: all 0.22s cubic-bezier(0.22,1,0.36,1);
  }
  
  html, body { height:100%; overflow:hidden; background:var(--bg-app); }
  body { color:var(--text-main); display:flex; font-size:14.5px; }
  
  .sidebar-backdrop {
    position:fixed; inset:0; background:rgba(0,0,0,0.65);
    z-index:90; opacity:0; pointer-events:none; transition:opacity 0.25s;
  }
  .sidebar-backdrop.active { opacity:1; pointer-events:auto; }
  
  .sidebar {
    width:276px; background:var(--bg-sidebar);
    border-left:1px solid var(--border);
    display:flex; flex-direction:column;
    position:relative; z-index:100; flex-shrink:0;
    transition:transform 0.3s cubic-bezier(0.22,1,0.36,1);
  }
  
  .sidebar-top {
    padding:16px 16px 10px;
    display:flex; align-items:center; justify-content:space-between;
  }
  .brand { display:flex; align-items:center; gap:10px; font-weight:700; font-size:19px; color:#fff; }
  .brand-badge {
    width:30px; height:30px; border-radius:8px;
    background:linear-gradient(135deg,#2563eb,#1d4ed8);
    display:flex; align-items:center; justify-content:center;
    box-shadow:0 2px 10px rgba(37,99,235,0.4);
  }
  .brand-badge svg { width:17px; height:17px; }
  
  .icon-circle-btn {
    width:36px; height:36px; border-radius:50%;
    background:var(--bg-surface); border:1px solid var(--border);
    color:var(--text-main); cursor:pointer;
    display:flex; align-items:center; justify-content:center;
    transition:var(--trans);
  }
  .icon-circle-btn svg { width:17px; height:17px; }
  .close-sidebar-btn { display:none; }
  
  .sidebar-section-label {
    padding:12px 18px 6px; font-size:11px; color:var(--text-muted); font-weight:600;
  }
  .chat-list { flex:1; overflow-y:auto; padding:0 8px 8px; }
  .chat-item {
    padding:9px 11px; margin:2px 0; border-radius:9px; cursor:pointer;
    font-size:13px; color:var(--text-sub);
    display:flex; align-items:center; justify-content:space-between;
    gap:8px; transition:var(--trans);
  }
  .chat-item:hover { background:var(--bg-hover); color:var(--text-main); }
  .chat-item.active { background:#2b3446; color:#fff; font-weight:500; }
  .chat-item span.chat-title { flex:1; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
  .chat-delete {
    background:transparent; border:none; color:var(--text-muted);
    cursor:pointer; padding:3px; display:flex; border-radius:5px; opacity:0;
  }
  .chat-delete svg { width:14px; height:14px; }
  .chat-item:hover .chat-delete { opacity:1; }
  
  .sidebar-bottom {
    padding:12px 14px;
    padding-bottom:calc(12px + env(safe-area-inset-bottom, 0px));
    border-top:1px solid var(--border);
    display:flex; align-items:center; justify-content:space-between; gap:10px;
  }
  .pill-new-chat {
    display:flex; align-items:center; gap:8px;
    padding:9px 18px; border-radius:999px;
    background:linear-gradient(135deg,#2563eb,#1e40af);
    color:#fff; border:none; font-family:inherit;
    font-size:13px; font-weight:600; cursor:pointer;
  }
  .pill-new-chat svg { width:16px; height:16px; }
  .avatar-circle {
    width:36px; height:36px; border-radius:50%;
    background:linear-gradient(135deg,#2563eb,#1d4ed8);
    display:flex; align-items:center; justify-content:center;
    font-weight:700; font-size:13px; color:#fff;
    border:2px solid rgba(255,255,255,0.12);
  }
  
  .main {
    flex:1; display:flex; flex-direction:column;
    min-width:0; height:100vh; height:100dvh;
    background:var(--bg-app); position:relative;
  }
  
  .topbar {
    padding:10px 14px;
    padding-top:calc(10px + env(safe-area-inset-top, 0px));
    display:flex; align-items:center; justify-content:space-between;
    background:rgba(13,17,23,0.88); backdrop-filter:blur(12px);
    border-bottom:1px solid var(--border);
    flex-shrink:0; z-index:10;
  }
  .topbar-right, .topbar-left { display:flex; align-items:center; gap:8px; }
  .menu-btn {
    width:38px; height:38px; border-radius:50%;
    background:var(--bg-surface); border:1px solid var(--border);
    color:var(--text-main); cursor:pointer;
    display:flex; align-items:center; justify-content:center;
  }
  .menu-btn svg { width:19px; height:19px; }
  
  .model-pill {
    display:flex; align-items:center; gap:7px;
    padding:6px 13px; border-radius:999px;
    background:var(--bg-surface); border:1px solid var(--border);
    font-size:12.5px; font-weight:600;
  }
  .model-pill .dot { width:7px; height:7px; border-radius:50%; background:#3b82f6; box-shadow:0 0 8px #3b82f6; }
  
  .api-pill {
    display:flex; align-items:center; gap:6px;
    padding:6px 12px; border-radius:999px;
    background:var(--bg-surface); border:1px solid var(--border);
    font-size:11.5px; color:var(--text-sub); cursor:pointer;
  }
  .api-pill svg { width:14px; height:14px; }
  .api-pill.ok { color:#34d399; border-color:rgba(52,211,153,0.3); }
  .api-pill.warn { color:#fbbf24; border-color:rgba(251,191,36,0.3); }
  
  .chat-area {
    flex:1; overflow-y:auto;
    padding:20px 16px 10px;
    display:flex; flex-direction:column; align-items:center;
  }
  .messages-container {
    width:100%; max-width:740px;
    display:flex; flex-direction:column; gap:22px;
  }
  
  .welcome {
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    text-align:center; padding:36px 12px; min-height:48vh;
  }
  .welcome-logo {
    width:58px; height:58px; border-radius:16px;
    background:linear-gradient(135deg,#2563eb,#1d4ed8);
    display:flex; align-items:center; justify-content:center;
    margin-bottom:18px; box-shadow:0 4px 24px rgba(37,99,235,0.4);
  }
  .welcome-logo svg { width:29px; height:29px; }
  .welcome h1 { font-size:22px; font-weight:700; margin-bottom:8px; }
  .welcome p { color:var(--text-sub); font-size:13.5px; max-width:400px; line-height:1.7; margin-bottom:24px; }
  
  .suggestions {
    display:grid; grid-template-columns:repeat(2,1fr);
    gap:10px; width:100%; max-width:540px;
  }
  .suggestion {
    padding:12px 14px; border-radius:14px;
    background:var(--bg-surface); border:1px solid var(--border);
    text-align:right; cursor:pointer; color:var(--text-sub);
    font-size:12.5px; line-height:1.6; transition:var(--trans);
  }
  .suggestion:hover { background:var(--bg-hover); color:#fff; border-color:rgba(59,130,246,0.4); }
  .suggestion strong { display:block; color:#fff; font-size:13px; margin-bottom:3px; font-weight:600; }
  
  /* پیام‌ها */
  .message { display:flex; gap:12px; align-items:flex-start; animation:msgIn 0.25s ease; }
  @keyframes msgIn { from { opacity:0; transform:translateY(6px); } to { opacity:1; transform:translateY(0); } }
  
  .message.user { justify-content:flex-start; }
  .message.user .message-content {
    background:var(--bg-user-bubble);
    padding:11px 16px;
    border-radius:20px 20px 20px 6px;
    max-width:82%; flex:0 1 auto;
  }
  .message.user .message-text {
    color:#f2f6ff; font-size:14.5px; line-height:1.75;
    white-space:pre-wrap; word-wrap:break-word;
  }
  
  .message.ai .message-avatar {
    width:30px; height:30px; border-radius:50%;
    background:linear-gradient(135deg,#2563eb,#1e40af);
    display:flex; align-items:center; justify-content:center;
    flex-shrink:0; margin-top:2px;
  }
  .message.ai .message-avatar svg { width:15px; height:15px; }
  .message.ai .message-content { flex:1; min-width:0; padding-top:1px; }
  .message.ai .message-text {
    font-size:14.5px; line-height:1.9; color:var(--text-main);
    white-space:pre-wrap; word-wrap:break-word;
  }
  
  /* تگ سیستمی NEXAI زیر پیام‌های ربات */
  .system-tag {
    display:inline-flex;
    align-items:center;
    gap:6px;
    margin-top:10px;
    padding:4px 10px;
    border-radius:8px;
    background:rgba(59,130,246,0.12);
    border:1px solid rgba(59,130,246,0.28);
    color:#7cb2ff;
    font-size:11px;
    font-weight:600;
    letter-spacing:0.4px;
    direction:ltr;
  }
  .system-tag .sys-dot {
    width:6px; height:6px; border-radius:50%;
    background:#3b82f6;
    box-shadow:0 0 6px #3b82f6;
  }
  
  .message-text code {
    background:rgba(255,255,255,0.08); padding:2px 6px; border-radius:5px;
    font-family:monospace; font-size:13px; color:#93c5fd; direction:ltr; display:inline-block;
  }
  .message-text pre {
    background:#111827; padding:13px 15px; border-radius:12px;
    border:1px solid var(--border); overflow-x:auto;
    direction:ltr; margin:10px 0; font-size:12.5px;
  }
  .message-text pre code { background:transparent; padding:0; color:#a5d6ff; }
  
  .message-actions {
    display:flex; align-items:center; gap:4px; margin-top:8px; opacity:0.7;
  }
  .msg-icon-btn {
    width:30px; height:30px; border-radius:8px;
    background:transparent; border:none; color:var(--text-sub);
    cursor:pointer; display:flex; align-items:center; justify-content:center;
  }
  .msg-icon-btn svg { width:16px; height:16px; }
  .msg-icon-btn:hover { background:var(--bg-hover); color:#fff; }
  
  .message-attachments { display:flex; flex-wrap:wrap; gap:8px; margin-bottom:8px; }
  .chip-file {
    display:inline-flex; align-items:center; gap:7px;
    padding:6px 12px; border-radius:999px;
    background:var(--bg-chip); border:1px solid var(--border);
    color:var(--text-main); font-size:12px; max-width:220px;
  }
  .chip-file svg { width:15px; height:15px; color:var(--text-sub); flex-shrink:0; }
  .chip-file span { overflow:hidden; text-overflow:ellipsis; white-space:nowrap; direction:ltr; }
  .chip-image {
    width:74px; height:74px; border-radius:12px; overflow:hidden;
    border:1px solid var(--border); background:#111827;
  }
  .chip-image img { width:100%; height:100%; object-fit:cover; display:block; }
  
  .typing-indicator { display:flex; gap:4px; padding:8px 0; }
  .typing-indicator span {
    width:6px; height:6px; border-radius:50%; background:var(--text-sub);
    animation:typeDot 1.3s infinite ease-in-out;
  }
  .typing-indicator span:nth-child(2) { animation-delay:0.16s; }
  .typing-indicator span:nth-child(3) { animation-delay:0.32s; }
  @keyframes typeDot {
    0%,60%,100% { transform:translateY(0); opacity:0.35; }
    30% { transform:translateY(-5px); opacity:1; }
  }
  
  /* ورودی و دکمه ارسال */
  .input-area {
    padding:8px 14px 10px;
    padding-bottom:calc(10px + env(safe-area-inset-bottom, 0px));
    background:var(--bg-app);
    flex-shrink:0;
  }
  .input-wrapper { width:100%; max-width:740px; margin:0 auto; }
  
  .attachments-preview { display:flex; flex-wrap:wrap; gap:8px; margin-bottom:8px; padding:0 4px; }
  .attachments-preview:empty { display:none; }
  
  .preview-chip {
    display:flex; align-items:center; gap:8px;
    padding:6px 12px 6px 8px; border-radius:999px;
    background:var(--bg-surface); border:1px solid rgba(59,130,246,0.35);
    max-width:220px;
  }
  .preview-chip img { width:28px; height:28px; border-radius:50%; object-fit:cover; }
  .preview-chip .name {
    font-size:12px; color:var(--text-main);
    overflow:hidden; text-overflow:ellipsis; white-space:nowrap; max-width:130px; direction:ltr;
  }
  .preview-remove {
    width:20px; height:20px; border-radius:50%;
    background:rgba(255,255,255,0.1); border:none; color:#fff;
    display:flex; align-items:center; justify-content:center; cursor:pointer;
  }
  .preview-remove svg { width:11px; height:11px; }
  
  .input-box {
    display:flex; align-items:flex-end; gap:6px;
    background:#1e2430;
    border:1px solid rgba(255,255,255,0.09);
    border-radius:26px;
    padding:6px 8px;
    transition:var(--trans);
    box-shadow:0 4px 20px rgba(0,0,0,0.35);
  }
  .input-box:focus-within {
    border-color:var(--border-focus);
    box-shadow:0 4px 24px rgba(0,0,0,0.45), 0 0 0 3px rgba(59,130,246,0.15);
  }
  
  .tool-btn {
    width:38px; height:38px; border-radius:50%;
    background:transparent; border:none; color:var(--text-sub);
    cursor:pointer; display:flex; align-items:center; justify-content:center;
    flex-shrink:0;
  }
  .tool-btn svg { width:20px; height:20px; }
  
  .input-box textarea {
    flex:1; background:transparent; border:none;
    color:var(--text-main); font-family:inherit; font-size:14.5px;
    resize:none; outline:none; padding:8px 6px;
    max-height:130px; line-height:1.65; min-width:0;
  }
  .input-box textarea::placeholder { color:var(--text-muted); }
  
  /* دکمه ارسال: حالت غیرفعال تیره، حالت فعال آبی درخشان */
  .send-btn {
    width:38px; height:38px; border-radius:50%;
    background:var(--accent);
    border:none;
    color:#fff;
    cursor:pointer;
    display:flex; align-items:center; justify-content:center;
    flex-shrink:0;
    transition:background 0.2s ease, transform 0.15s ease, box-shadow 0.2s ease;
    box-shadow:0 0 14px rgba(59,130,246,0.55);
    pointer-events:auto;
  }
  .send-btn svg { width:18px; height:18px; display:block; }
  .send-btn:hover:not(:disabled) {
    background:#2563eb;
    transform:scale(1.06);
    box-shadow:0 0 20px rgba(59,130,246,0.8);
  }
  .send-btn:active:not(:disabled) { transform:scale(0.95); }
  .send-btn:disabled {
    background:var(--accent-disabled);
    color:#5e6b82;
    box-shadow:none;
    cursor:not-allowed;
  }
  .send-btn.stop {
    background:#ef4444;
    box-shadow:0 0 14px rgba(239,68,68,0.55);
  }
  
  .input-footer {
    text-align:center; font-size:10.5px; color:var(--text-muted);
    margin-top:6px;
  }
  
  @media (max-width:768px) {
    .sidebar {
      position:fixed; right:0; top:0; bottom:0;
      width:280px; transform:translateX(100%);
      box-shadow:-8px 0 30px rgba(0,0,0,0.6);
    }
    .sidebar.open { transform:translateX(0); }
    .close-sidebar-btn { display:flex; }
    .suggestions { grid-template-columns:1fr; }
    .welcome h1 { font-size:20px; }
    .message.user .message-content { max-width:88%; }
    .chat-area { padding:14px 12px 8px; }
  }
</style>
</head>
<body>

<div class="sidebar-backdrop" id="sidebarBackdrop"></div>

<aside class="sidebar" id="sidebar">
  <div class="sidebar-top">
    <div class="brand">
      <div class="brand-badge">
        <svg viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon>
        </svg>
      </div>
      <span>NEXAI</span>
    </div>
    <div style="display:flex; gap:6px;">
      <button class="icon-circle-btn close-sidebar-btn" id="closeSidebarBtn" title="بستن">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
      </button>
    </div>
  </div>
  
  <div class="sidebar-section-label">گفتگوهای اخیر</div>
  <div class="chat-list" id="chatList"></div>
  
  <div class="sidebar-bottom">
    <button class="pill-new-chat" id="newChatBtn">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"></path><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"></path></svg>
      <span>گفتگو</span>
    </button>
    <div class="avatar-circle" title="کاربر">N</div>
  </div>
</aside>

<main class="main">
  <div class="topbar">
    <div class="topbar-right">
      <button class="menu-btn" id="menuBtn" title="منو">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round">
          <line x1="3" y1="7" x2="21" y2="7"></line>
          <line x1="3" y1="12" x2="21" y2="12"></line>
          <line x1="3" y1="17" x2="21" y2="17"></line>
        </svg>
      </button>
      <div class="model-pill">
        <span class="dot"></span>
        <span>NEXAI 2.0</span>
      </div>
    </div>
    <div class="topbar-left">
      <button class="api-pill" id="apiStatus">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 2l-2 2m-7.61 7.61a5.5 5.5 0 1 1-7.778 7.778 5.5 5.5 0 0 1 7.777-7.777zm0 0L15.5 7.5m0 0l3 3L22 7l-3-3m-3.5 3.5L19 4"></path></svg>
        <span id="apiStatusText">بررسی...</span>
      </button>
    </div>
  </div>
  
  <div class="chat-area" id="chatArea">
    <div class="messages-container" id="messagesContainer">
      <div class="welcome" id="welcome">
        <div class="welcome-logo">
          <svg viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon>
          </svg>
        </div>
        <h1>چطور می‌توانم کمکتان کنم؟</h1>
        <p>سوال بپرسید، تصویر یا فایل پیوست کنید.</p>
        <div class="suggestions">
          <div class="suggestion" data-text="یک متن کوتاه درباره دریا بنویس">
            <strong>نگارش خلاقانه</strong>
            یک متن کوتاه درباره دریا بنویس
          </div>
          <div class="suggestion" data-text="تفاوت Python و JavaScript را توضیح بده">
            <strong>برنامه‌نویسی</strong>
            تفاوت Python و JavaScript را توضیح بده
          </div>
          <div class="suggestion" data-text="سه ایده استارتاپ هوش مصنوعی بده">
            <strong>ایده‌پردازی</strong>
            سه ایده استارتاپ هوش مصنوعی بده
          </div>
          <div class="suggestion" data-text="معادله ۲x + ۵ = ۱۷ را حل کن">
            <strong>ریاضیات</strong>
            معادله ۲x + ۵ = ۱۷ را حل کن
          </div>
        </div>
      </div>
    </div>
  </div>
  
  <div class="input-area">
    <div class="input-wrapper">
      <div class="attachments-preview" id="attachmentsPreview"></div>
      <div class="input-box" id="inputBox">
        <button class="tool-btn" id="attachBtn" title="افزودن فایل یا تصویر">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <line x1="12" y1="5" x2="12" y2="19"></line>
            <line x1="5" y1="12" x2="19" y2="12"></line>
          </svg>
        </button>
        <textarea id="userInput" placeholder="پیام به NEXAI..." rows="1"></textarea>
        <button class="send-btn" id="sendBtn" disabled title="ارسال">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
            <line x1="12" y1="19" x2="12" y2="5"></line>
            <polyline points="5 12 12 5 19 12"></polyline>
          </svg>
        </button>
      </div>
      <div class="input-footer">NEXAI ممکن است اشتباه کند. اطلاعات مهم را بررسی کنید.</div>
    </div>
  </div>
</main>

<input type="file" id="fileInput" multiple hidden accept="image/*,text/*,.pdf,.json,.md,.js,.py,.html,.css,.csv">

<script>
// ================================================================
// توکن Gemini را اینجا قرار دهید:
// ================================================================
const GEMINI_API_KEY = "AIzaSy...توکن_خودت_اینجا...";

const MODEL = "gemini-2.0-flash";
const MAX_TOKENS = 2048;
const TEMPERATURE = 0.85;
const MAX_FILES = 5;
const MAX_FILE_SIZE = 15 * 1024 * 1024;
const SYSTEM_PROMPT = "تو NEXAI هستی، دستیار هوش مصنوعی فارسی‌زبان، دقیق و حرفه‌ای. پاسخ‌ها را روان، ساختارمند و بدون ایموجی بنویس. برای کد از ``` استفاده کن.";

let conversationHistory = [];
let isGenerating = false;
let currentAbortController = null;
let chats = JSON.parse(localStorage.getItem('nexai_gpt_style') || '[]');
let currentChatId = null;
let pendingAttachments = [];

const ICONS = {
  ai: `<svg viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon></svg>`,
  copy: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path></svg>`,
  regen: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 4 23 10 17 10"></polyline><polyline points="1 20 1 14 7 14"></polyline><path d="M3.51 9a9 9 0 0 1 14.85-3.36L23 10M1 14l4.64 4.36A9 9 0 0 0 20.49 15"></path></svg>`,
  trash: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>`,
  send: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="19" x2="12" y2="5"></line><polyline points="5 12 12 5 19 12"></polyline></svg>`,
  stop: `<svg viewBox="0 0 24 24" fill="currentColor"><rect x="6" y="6" width="12" height="12" rx="2.5"/></svg>`,
  file: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M13 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9z"></path><polyline points="13 2 13 9 20 9"></polyline></svg>`,
  x: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>`
};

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
const apiStatusText = document.getElementById('apiStatusText');
const attachBtn = document.getElementById('attachBtn');
const fileInput = document.getElementById('fileInput');
const attachmentsPreview = document.getElementById('attachmentsPreview');

renderChatList();
updateApiStatus();

// تضمین بررسی اولیه وضعیت دکمه
updateSendState();

function updateApiStatus() {
  const valid = GEMINI_API_KEY && GEMINI_API_KEY.length > 20 && !GEMINI_API_KEY.includes("توکن_خودت");
  apiStatusText.textContent = valid ? 'API فعال' : 'توکن تنظیم نشده';
  apiStatus.classList.toggle('ok', valid);
  apiStatus.classList.toggle('warn', !valid);
}

function openSidebar() { sidebar.classList.add('open'); sidebarBackdrop.classList.add('active'); }
function closeSidebar() { sidebar.classList.remove('open'); sidebarBackdrop.classList.remove('active'); }
menuBtn.addEventListener('click', openSidebar);
closeSidebarBtn.addEventListener('click', closeSidebar);
sidebarBackdrop.addEventListener('click', closeSidebar);

// بررسی دقیق وضعیت دکمه ارسال (آبی شدن هنگام تایپ یا پیوست)
function updateSendState() {
  const hasText = userInput.value.trim().length > 0;
  const hasAtt = pendingAttachments.length > 0;
  const shouldBeActive = (hasText || hasAtt) && !isGenerating;
  sendBtn.disabled = !shouldBeActive;
}

function autoResize(el) {
  el.style.height = 'auto';
  el.style.height = Math.min(el.scrollHeight, 130) + 'px';
  updateSendState();
}

userInput.addEventListener('input', (e) => {
  autoResize(e.target);
  updateSendState();
});

userInput.addEventListener('keydown', (e) => {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault();
    if (!sendBtn.disabled) sendMessage();
  }
});

sendBtn.addEventListener('click', (e) => {
  e.preventDefault();
  sendMessage();
});

document.querySelectorAll('.suggestion').forEach(el => {
  el.addEventListener('click', () => {
    userInput.value = el.dataset.text;
    autoResize(userInput);
    updateSendState();
    sendMessage();
  });
});

attachBtn.addEventListener('click', () => fileInput.click());
fileInput.addEventListener('change', (e) => handleFiles(e.target.files));

async function handleFiles(fileList) {
  const files = Array.from(fileList);
  for (const file of files) {
    if (pendingAttachments.length >= MAX_FILES) break;
    if (file.size > MAX_FILE_SIZE) {
      addMessage(`فایل "${file.name}" بیش از ۱۵ مگابایت است.`, 'ai');
      continue;
    }
    await processFile(file);
  }
  fileInput.value = '';
  renderAttachmentsPreview();
  updateSendState();
}

function processFile(file) {
  return new Promise((resolve) => {
    const id = Date.now() + Math.random();
    const isImage = file.type.startsWith('image/');
    if (isImage) {
      const reader = new FileReader();
      reader.onload = (e) => {
        pendingAttachments.push({ id, type:'image', name:file.name, size:file.size, mime:file.type, dataUrl:e.target.result });
        resolve();
      };
      reader.readAsDataURL(file);
    } else {
      const reader = new FileReader();
      reader.onload = (e) => {
        pendingAttachments.push({ id, type:'file', name:file.name, size:file.size, mime:file.type || 'text/plain', text:String(e.target.result).slice(0, 30000) });
        resolve();
      };
      reader.onerror = () => {
        pendingAttachments.push({ id, type:'file', name:file.name, size:file.size, mime:'text/plain', text:'[خطا در خواندن فایل]' });
        resolve();
      };
      reader.readAsText(file);
    }
  });
}

function renderAttachmentsPreview() {
  attachmentsPreview.innerHTML = '';
  pendingAttachments.forEach(att => {
    const chip = document.createElement('div');
    chip.className = 'preview-chip';
    if (att.type === 'image') {
      chip.innerHTML = `
        <img src="${att.dataUrl}" alt="">
        <span class="name">${escapeHtml(att.name)}</span>
        <button class="preview-remove" data-id="${att.id}">${ICONS.x}</button>
      `;
    } else {
      chip.innerHTML = `
        <span>${ICONS.file}</span>
        <span class="name">${escapeHtml(att.name)}</span>
        <button class="preview-remove" data-id="${att.id}">${ICONS.x}</button>
      `;
    }
    attachmentsPreview.appendChild(chip);
  });
  attachmentsPreview.querySelectorAll('.preview-remove').forEach(btn => {
    btn.addEventListener('click', () => {
      const id = Number(btn.dataset.id);
      pendingAttachments = pendingAttachments.filter(a => a.id !== id);
      renderAttachmentsPreview();
      updateSendState();
    });
  });
}

function escapeHtml(text) {
  const div = document.createElement('div');
  div.textContent = text;
  return div.innerHTML;
}

function formatText(text) {
  text = text.replace(/```(\w+)?\n?([\s\S]*?)```/g, (_, lang, code) => `<pre><code>${escapeHtml(code.trim())}</code></pre>`);
  text = text.replace(/`([^`]+)`/g, (_, code) => `<code>${escapeHtml(code)}</code>`);
  text = text.replace(/\*\*([^*]+)\*\*/g, '<strong>$1</strong>');
  return text;
}

function addMessage(text, role, attachments = []) {
  if (welcome) welcome.style.display = 'none';
  const msgEl = document.createElement('div');
  msgEl.className = `message ${role}`;
  
  let attachmentsHTML = '';
  if (attachments && attachments.length > 0) {
    attachmentsHTML = '<div class="message-attachments">';
    attachments.forEach(att => {
      if (att.type === 'image') {
        attachmentsHTML += `<div class="chip-image"><img src="${att.dataUrl}" alt=""></div>`;
      } else {
        attachmentsHTML += `<div class="chip-file">${ICONS.file}<span>${escapeHtml(att.name)}</span></div>`;
      }
    });
    attachmentsHTML += '</div>';
  }
  
  if (role === 'user') {
    msgEl.innerHTML = `
      <div class="message-content">
        ${attachmentsHTML}
        <div class="message-text">${formatText(escapeHtml(text))}</div>
      </div>
    `;
  } else {
    // افزودن تگ سیستمی NEXAI زیر هر پیام ربات
    msgEl.innerHTML = `
      <div class="message-avatar">${ICONS.ai}</div>
      <div class="message-content">
        ${attachmentsHTML}
        <div class="message-text">${formatText(escapeHtml(text))}</div>
        <div class="message-actions">
          <button class="msg-icon-btn" data-action="copy" title="کپی">${ICONS.copy}</button>
          <button class="msg-icon-btn" data-action="regen" title="بازسازی">${ICONS.regen}</button>
        </div>
        <div class="system-tag">
          <span class="sys-dot"></span>
          <span>NEXAI</span>
        </div>
      </div>
    `;
    msgEl.querySelectorAll('.msg-icon-btn').forEach(btn => {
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
    <div class="message-avatar">${ICONS.ai}</div>
    <div class="message-content">
      <div class="typing-indicator"><span></span><span></span><span></span></div>
      <div class="system-tag">
        <span class="sys-dot"></span>
        <span>NEXAI</span>
      </div>
    </div>
  `;
  messagesContainer.appendChild(msgEl);
  scrollToBottom();
}

function removeTypingIndicator() {
  const t = document.getElementById('typing');
  if (t) t.remove();
}

function scrollToBottom() {
  requestAnimationFrame(() => { chatArea.scrollTop = chatArea.scrollHeight; });
}

async function copyMessage(btn) {
  const text = btn.closest('.message-content').querySelector('.message-text').textContent;
  try {
    await navigator.clipboard.writeText(text);
    btn.style.color = '#34d399';
    setTimeout(() => btn.style.color = '', 1400);
  } catch (e) {}
}

async function regenerate() {
  if (isGenerating || !GEMINI_API_KEY || GEMINI_API_KEY.includes("توکن_خودت")) return;
  const msgs = messagesContainer.querySelectorAll('.message');
  if (msgs.length < 2) return;
  const lastAI = msgs[msgs.length - 1];
  if (!lastAI.classList.contains('ai')) return;
  lastAI.remove();
  if (conversationHistory.length >= 2 && conversationHistory[conversationHistory.length - 1].role === 'model') conversationHistory.pop();
  const lastUser = conversationHistory[conversationHistory.length - 1];
  if (!lastUser || lastUser.role !== 'user') return;
  const parts = lastUser.parts;
  conversationHistory.pop();
  
  isGenerating = true;
  setStopButton(true);
  addTypingIndicator();
  currentAbortController = new AbortController();
  try {
    const reply = await callGemini(parts, currentAbortController.signal);
    removeTypingIndicator();
    addMessage(reply, 'ai');
    saveCurrentChat();
  } catch (err) {
    removeTypingIndicator();
    addMessage(err.name === 'AbortError' ? 'تولید متوقف شد.' : 'خطا: ' + err.message, 'ai');
  } finally {
    isGenerating = false;
    currentAbortController = null;
    setStopButton(false);
    updateSendState();
  }
}

function setStopButton(isStop) {
  if (isStop) {
    sendBtn.classList.add('stop');
    sendBtn.disabled = false;
    sendBtn.innerHTML = ICONS.stop;
  } else {
    sendBtn.classList.remove('stop');
    sendBtn.innerHTML = ICONS.send;
  }
}

async function sendMessage() {
  if (isGenerating) { stopGeneration(); return; }
  const text = userInput.value.trim();
  const atts = [...pendingAttachments];
  if (!text && atts.length === 0) return;
  
  if (!GEMINI_API_KEY || GEMINI_API_KEY.includes("توکن_خودت")) {
    addMessage('لطفاً ابتدا توکن Gemini را در متغیر GEMINI_API_KEY قرار دهید.', 'ai');
    userInput.value = '';
    autoResize(userInput);
    updateSendState();
    return;
  }
  
  isGenerating = true;
  setStopButton(true);
  addMessage(text || 'فایل پیوست شد.', 'user', atts);
  
  userInput.value = '';
  userInput.style.height = 'auto';
  pendingAttachments = [];
  renderAttachmentsPreview();
  
  addTypingIndicator();
  currentAbortController = new AbortController();
  try {
    const parts = buildParts(text, atts);
    const reply = await callGemini(parts, currentAbortController.signal);
    removeTypingIndicator();
    addMessage(reply, 'ai');
    saveCurrentChat();
  } catch (err) {
    removeTypingIndicator();
    addMessage(err.name === 'AbortError' ? 'تولید متوقف شد.' : 'خطا: ' + err.message, 'ai');
  } finally {
    isGenerating = false;
    currentAbortController = null;
    setStopButton(false);
    updateSendState();
    userInput.focus();
  }
}

function buildParts(text, attachments) {
  const parts = [];
  if (text) parts.push({ text });
  attachments.forEach(att => {
    if (att.type === 'image') {
      const m = att.dataUrl.match(/^data:(.*?);base64,(.*)$/);
      if (m) parts.push({ inline_data: { mime_type: m[1], data: m[2] } });
    } else if (att.type === 'file') {
      parts.push({ text: `\n--- محتوای فایل "${att.name}" ---\n${att.text}\n--- پایان فایل ---\n` });
    }
  });
  if (parts.length === 0) parts.push({ text: '' });
  return parts;
}

function stopGeneration() {
  if (currentAbortController) { currentAbortController.abort(); currentAbortController = null; }
}

async function callGemini(userParts, signal) {
  conversationHistory.push({ role:'user', parts:userParts });
  const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${MODEL}:generateContent?key=${GEMINI_API_KEY}`;
  const res = await fetch(endpoint, {
    method:'POST',
    headers:{ 'Content-Type':'application/json' },
    signal,
    body: JSON.stringify({
      contents: conversationHistory,
      systemInstruction: { parts: [{ text: SYSTEM_PROMPT }] },
      generationConfig: { temperature: TEMPERATURE, maxOutputTokens: MAX_TOKENS }
    })
  });
  if (!res.ok) {
    const err = await res.text();
    throw new Error(`HTTP ${res.status} - ${err.substring(0, 150)}`);
  }
  const data = await res.json();
  const reply = data.candidates?.[0]?.content?.parts?.[0]?.text || 'پاسخی دریافت نشد.';
  conversationHistory.push({ role:'model', parts:[{ text:reply }] });
  return reply;
}

newChatBtn.addEventListener('click', newChat);

function newChat() {
  if (conversationHistory.length > 0) saveCurrentChat();
  conversationHistory = [];
  pendingAttachments = [];
  renderAttachmentsPreview();
  messagesContainer.innerHTML = '';
  messagesContainer.appendChild(welcome);
  welcome.style.display = 'flex';
  currentChatId = null;
  renderChatList();
  closeSidebar();
  updateSendState();
  userInput.focus();
}

function saveCurrentChat() {
  if (conversationHistory.length === 0) return;
  const firstText = conversationHistory[0].parts.find(p => p.text)?.text || 'گفتگو با فایل';
  const title = firstText.substring(0, 34) + (firstText.length > 34 ? '...' : '');
  let chat = chats.find(c => c.id === currentChatId);
  if (!chat) { chat = { id:Date.now(), title, messages:[], history:[] }; chats.unshift(chat); currentChatId = chat.id; }
  chat.messages = Array.from(messagesContainer.querySelectorAll('.message')).map(el => ({
    role: el.classList.contains('user') ? 'user' : 'ai',
    text: el.querySelector('.message-text')?.textContent || ''
  }));
  chat.history = conversationHistory.map(m => ({
    role: m.role,
    parts: m.parts.filter(p => p.text).map(p => ({ text:p.text }))
  }));
  try { localStorage.setItem('nexai_gpt_style', JSON.stringify(chats.slice(0, 20))); } catch(e){}
  renderChatList();
}

function renderChatList() {
  chatList.innerHTML = '';
  if (chats.length === 0) {
    chatList.innerHTML = '<div style="padding:14px 12px;font-size:12px;color:var(--text-muted);text-align:center;">هنوز گفتگویی ثبت نشده</div>';
    return;
  }
  chats.forEach(chat => {
    const item = document.createElement('div');
    item.className = 'chat-item' + (chat.id === currentChatId ? ' active' : '');
    item.innerHTML = `
      <span class="chat-title">${escapeHtml(chat.title)}</span>
      <button class="chat-delete" title="حذف">${ICONS.trash}</button>
    `;
    item.addEventListener('click', (e) => {
      if (e.target.closest('.chat-delete')) deleteChat(chat.id, e);
      else loadChat(chat.id);
    });
    chatList.appendChild(item);
  });
}

function deleteChat(id, e) {
  e.stopPropagation();
  chats = chats.filter(c => c.id !== id);
  localStorage.setItem('nexai_gpt_style', JSON.stringify(chats));
  if (currentChatId === id) newChat();
  else renderChatList();
}

function loadChat(id) {
  const chat = chats.find(c => c.id === id);
  if (!chat) return;
  currentChatId = id;
  conversationHistory = [...chat.history];
  messagesContainer.innerHTML = '';
  chat.messages.forEach(m => addMessage(m.text, m.role));
  renderChatList();
  scrollToBottom();
  closeSidebar();
}
</script>
</body>
</html>
