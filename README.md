<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#050905">
<title>LURD | CarX Street Panel</title>
<style>
:root{
  --bg:#030603;--panel:#0b140b;--panel2:#142017;
  --green:#caff72;--mint:#b8e3c5;--cyan:#8fd9e6;
  --muted:#9daa91;--danger:#ff8e8e;
  --line:rgba(184,227,197,.25);
  --glow:0 12px 28px #0009,0 0 18px #9bd9c622
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  margin:0;color:#f3f7f1;font-family:Tahoma,Arial,sans-serif;
  background:radial-gradient(ellipse at 50% -8%,#263b2d 0,#0d1411 35%,#020402 82%)
}
button,input,select,textarea{font:inherit}
button{cursor:pointer}
a{color:inherit}
.hidden{display:none!important}
.wrap{width:min(100% - 24px,900px);margin:auto}
.topbar{
  position:sticky;top:0;z-index:10;background:#030706ed;
  backdrop-filter:blur(14px);border-bottom:1px solid var(--line)
}
.nav{min-height:70px;display:flex;align-items:center;justify-content:space-between;gap:10px}
.brand{
  direction:ltr;font-size:31px;font-weight:1000;font-style:italic;
  color:var(--green);text-shadow:0 0 15px #a5ff0066
}
.brand span{color:#fff}
.nav-actions{display:flex;gap:8px;align-items:center}
.icon-btn,.lang-select{
  border:1px solid var(--line);border-radius:12px;background:#08110c;
  color:#eaffef;padding:10px;text-decoration:none
}
.lang-select{max-width:125px}
.hero{text-align:center;padding:34px 0 24px}
.status{
  display:inline-flex;align-items:center;gap:10px;direction:ltr;
  border:1px solid #79d1d2;border-radius:30px;padding:10px 18px;
  color:#e6f8ef;background:#0b1b18;box-shadow:var(--glow)
}
.dot{
  width:11px;height:11px;border-radius:50%;background:var(--green);
  box-shadow:0 0 12px var(--green);animation:pulse 1.7s infinite
}
@keyframes pulse{50%{transform:scale(1.25);filter:brightness(1.5)}}
.ready-copy{font-style:italic}
.vip-mark{color:var(--green);font-size:21px;font-style:italic}
h1{
  direction:ltr;font-size:clamp(44px,11vw,76px);line-height:1;
  margin:28px 0 10px;font-style:italic;letter-spacing:-3px
}
h1 span{color:var(--green)}
.subtitle{direction:ltr;font-weight:bold;font-style:italic;font-size:18px}
.description{
  max-width:680px;margin:30px auto;padding:16px 20px;
  border:1px solid #8fd9e655;border-radius:16px 30px 16px 30px;
  background:linear-gradient(105deg,#102525e8,#0b181be8);
  color:#e8fbff;font-size:clamp(16px,4vw,22px);
  font-weight:900;line-height:1.9
}
.stats{display:grid;grid-template-columns:repeat(3,1fr);max-width:560px;margin:28px auto}
.stat{padding:10px 5px;border-left:1px solid var(--line)}
.stat:first-child{border:0}
.stat b{display:block;color:var(--green);font-size:35px;direction:ltr}
.stat small{display:block;margin-top:8px;color:#d9ebe0;line-height:1.5}
.actions{display:flex;justify-content:center;gap:14px;flex-wrap:wrap;margin:28px 0}
.btn{
  border:1px solid var(--line);border-radius:14px;padding:14px 20px;
  min-width:170px;background:#0b160e;color:#f1fff4;font-weight:bold;
  box-shadow:0 5px 0 #020402;transition:.18s
}
.btn:hover{transform:translateY(-2px);border-color:var(--green)}
.btn:active{transform:translateY(2px);box-shadow:none}
.btn:disabled{opacity:.55;cursor:wait;transform:none}
.btn.primary{
  background:linear-gradient(145deg,#b9e1c4,#6fa886 58%,#426653);
  color:#07100a;border-color:#c8ecd2
}
.btn.danger{background:#2b1010;color:#ffc0c0;border-color:#ff8e8e55}
.btn.small{min-width:0;padding:8px 11px;font-size:12px}
.section{margin:42px 0}
.section-head{
  direction:ltr;color:var(--mint);font:bold 13px monospace;
  letter-spacing:3px;border-bottom:1px solid var(--line);padding-bottom:14px
}
.section h2,.auth-heading{font-size:clamp(25px,6vw,37px);margin:16px 0 22px}
.section h2 span{color:var(--green)}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
.tile,.auth-panel,.admin-card{
  border:1px solid var(--line);border-radius:20px;
  background:linear-gradient(145deg,#19261fe8,#060b07fa);
  box-shadow:var(--glow)
}
.tile{padding:23px 14px;text-align:center;min-height:155px}
.tile .ico{font-size:34px;color:#c8d8e8;margin-bottom:12px}
.tile strong{display:block;font-size:17px;margin-bottom:8px}
.tile p{margin:0;color:#aebdcb;line-height:1.7;font-size:13px}
.auth-panel{padding:clamp(18px,4vw,30px);margin:20px 0}
.auth-badge{
  display:inline-block;padding:9px 14px;border:1px solid var(--cyan);
  border-radius:9px;color:var(--cyan);font-weight:bold;margin-bottom:10px
}
.auth-subtitle{color:var(--muted);line-height:1.8;margin:0 0 20px}
.field{display:flex;flex-direction:column;gap:8px;margin:14px 0;text-align:right}
.field label{color:#d5e8da;font-size:13px;font-weight:bold}
.field input,.field select,.field textarea{
  width:100%;min-height:52px;padding:12px 14px;border-radius:11px;
  border:1px solid #9ed2c25c;background:#020602;color:#f4fff6;outline:none
}
.field input:focus,.field select:focus{border-color:var(--green);box-shadow:0 0 13px #a5ff0033}
.auth-submit{width:100%;min-height:57px;margin-top:10px}
.auth-status{
  display:none;padding:12px;border-radius:11px;margin-top:14px;
  background:#0a140d;color:#caffa0;font-size:13px;line-height:1.8;
  overflow-wrap:anywhere;white-space:pre-wrap
}
.auth-status.error{background:#231010;color:#ffb1b1}
.auth-divider{height:1px;background:var(--line);margin:25px 0 18px}
.switch-link{
  display:block;margin-right:auto;border:0;background:none;
  color:var(--cyan);text-decoration:underline;text-underline-offset:5px;
  padding:8px 0;font-weight:bold
}
.home-return{
  position:sticky;top:78px;z-index:5;display:block;margin:0 0 15px auto;
  padding:11px 16px;border:1px solid var(--line);border-radius:13px;
  background:#142117;color:#eaffef;font-weight:bold
}
.admin-card{padding:17px;margin:14px 0;border-radius:16px}
.admin-card h3{margin:0 0 14px;color:var(--green)}
.two-columns{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
.key-list,.subscriber-list,.log-list{display:grid;gap:10px;margin-top:14px}
.key-row,.subscriber-row,.log-row{
  padding:12px;border:1px solid var(--line);border-radius:12px;
  background:#050b07;overflow-wrap:anywhere
}
.key-row{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.key-value{direction:ltr;font:14px monospace;color:var(--green)}
.key-meta,.demo-note{color:var(--muted);font-size:11px;line-height:1.8}
.member-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:11px}
.member-tool{
  min-height:115px;padding:14px 9px;border:1px solid var(--line);
  border-radius:17px;background:linear-gradient(145deg,#1b2a1c,#070d08);
  color:#f3f8ed;display:flex;flex-direction:column;align-items:center;
  justify-content:center;gap:9px;text-align:center
}
.member-tool .tool-icon{font-size:27px;color:var(--green)}
.member-tool strong{font-size:13px;line-height:1.5}
.feature-modal{
  position:fixed;inset:0;z-index:30;background:#000d;
  display:flex;align-items:center;justify-content:center;padding:18px
}
.feature-dialog{
  position:relative;width:min(100%,480px);max-height:88vh;overflow:auto;
  padding:23px;border:1px solid var(--green);border-radius:20px;
  background:linear-gradient(145deg,#172515,#030703)
}
.modal-close{
  position:absolute;top:10px;left:12px;border:0;background:none;
  color:var(--green);font-size:30px
}
.footer{
  margin:45px 0 22px;padding:24px 12px;text-align:center;
  border:1px solid var(--line);border-radius:20px;background:#0b140e;
  box-shadow:var(--glow)
}
.owner{direction:ltr;font-size:22px;font-weight:bold}
.owner span{color:var(--green)}
.telegram{
  display:inline-block;margin-top:14px;padding:10px 17px;
  border:1px solid var(--line);border-radius:30px;
  color:var(--green);text-decoration:none;direction:ltr;font-weight:bold
}
.showcase{
  margin-top:22px;padding:35px 15px;border:1px solid var(--line);
  border-radius:18px;background:
    linear-gradient(135deg,#101b16dd,#030603ee),
    repeating-linear-gradient(45deg,transparent 0 12px,#b8e3c508 12px 13px);
  direction:ltr
}
.showcase strong{display:block;color:var(--green);font-size:28px;letter-spacing:4px}
.showcase span{display:block;margin-top:7px;font-weight:bold}
.note{color:var(--muted);font-size:11px;line-height:1.8;margin-top:18px}
.toast{
  position:fixed;bottom:20px;left:50%;transform:translate(-50%,20px);
  opacity:0;pointer-events:none;background:#caff72;color:#071000;
  padding:12px 18px;border-radius:12px;font-weight:bold;
  transition:.2s;z-index:50;max-width:90%;text-align:center
}
.toast.show{opacity:1;transform:translate(-50%,0)}
@media(min-width:700px){
  .grid{grid-template-columns:repeat(4,minmax(0,1fr))}
  .member-grid{grid-template-columns:repeat(4,minmax(0,1fr))}
}
@media(max-width:520px){
  .two-columns{grid-template-columns:1fr}
  .auth-panel{padding:16px}
  .btn{min-width:145px}
  .stat b{font-size:29px}
  .stat small{font-size:10px}
}
[dir="ltr"] .field{text-align:left}
[dir="ltr"] .switch-link{margin-left:auto;margin-right:0}
</style>
</head>
<body>

<header class="topbar">
  <div class="wrap nav">
    <div class="brand">LURD<span>.</span></div>
    <div class="nav-actions">
      <select id="language-select" class="lang-select" aria-label="Language">
        <option value="ar">العربية</option>
        <option value="en">English</option>
        <option value="ku">کوردی</option>
      </select>
      <a class="icon-btn" href="https://t.me/S_45C" target="_blank" rel="noopener">↗</a>
    </div>
  </div>
</header>

<main class="wrap">

<section class="hero" id="home-screen">
  <div class="status">
    <i class="dot"></i>
    <strong class="ready-copy" data-i18n="ready">جاهز للعمل</strong>
    <strong class="vip-mark">xVIP</strong>
  </div>
  <h1>CARX<span>BARON</span></h1>
  <div class="subtitle">The Ultimate CarX Street Panel</div>
  <p class="description" data-i18n="heroDescription">لوحة LURD لإدارة الاشتراكات وإعداد أدوات CarX Street.</p>

  <div class="stats">
    <div class="stat"><b>+20</b><small data-i18n="toolsCount">أدوات وإعدادات 🔥</small></div>
    <div class="stat"><b>MAX</b><small data-i18n="maxLevel">إعدادات المستوى ⚡</small></div>
    <div class="stat"><b>∞</b><small data-i18n="resources">ذهب / فضة 🚀</small></div>
  </div>

  <div class="actions">
    <a class="btn" href="https://t.me/S_45C" target="_blank" rel="noopener" data-i18n="developer">المطور ↗</a>
    <button class="btn primary" id="start-button" data-i18n="startNow">ابدأ الآن</button>
  </div>
</section>

<section class="section" id="home-features">
  <div class="section-head">✦ CORE SYSTEM</div>
  <h2 data-i18n="featuresTitle">منظومة متكاملة، <span>بإمكانات احترافية</span></h2>
  <div class="grid">
    <article class="tile"><div class="ico">▣</div><strong data-i18n="featureOne">واجهة سهلة</strong><p data-i18n="featureOneText">تصميم
            <article class="tile">
        <div class="ico">▣</div>
        <strong data-i18n="featureOne">واجهة سهلة</strong>
        <p data-i18n="featureOneText">تصميم واضح وسريع الاستخدام</p>
      </article>
      <article class="tile">
        <div class="ico">♙</div>
        <strong data-i18n="featureTwo">دخول المشتركين</strong>
        <p data-i18n="featureTwoText">حساب شخصي ومفتاح ترخيص صالح</p>
      </article>
      <article class="tile">
        <div class="ico">⬡</div>
        <strong data-i18n="featureThree">إدارة التراخيص</strong>
        <p data-i18n="featureThreeText">إنشاء المشتركين والمفاتيح من الإدارة</p>
      </article>
      <article class="tile">
        <div class="ico">◎</div>
        <strong data-i18n="featureFour">ثلاث لغات</strong>
        <p data-i18n="featureFourText">العربية والإنجليزية والكردية</p>
      </article>
    </div>
  </section>

  <section class="section hidden" id="key-system">
    <button class="home-return" id="access-home" data-i18n="homeReturn">⌂ العودة للرئيسية</button>
    <div class="section-head">SECURE ACCESS ///</div>
    <h2 data-i18n="gatewayTitle">بوابة التسجيل</h2>

    <div class="auth-panel" id="subscriber-screen">
      <div class="auth-badge" data-i18n="memberLoginBadge">♙ دخول المشترك</div>
      <h2 class="auth-heading" data-i18n="licenseTitle">تفعيل الاشتراك</h2>
      <p class="auth-subtitle" data-i18n="licenseSubtitle">سجّل الدخول بحسابك ثم أدخل مفتاحاً جديداً عند الحاجة.</p>

      <div class="field">
        <label for="subscriber-email" data-i18n="emailLabel">البريد الإلكتروني</label>
        <input id="subscriber-email" type="email" autocomplete="username" dir="ltr">
      </div>
      <div class="field">
        <label for="subscriber-password" data-i18n="passwordLabel">كلمة المرور</label>
        <input id="subscriber-password" type="password" autocomplete="current-password" dir="ltr">
      </div>
      <button class="btn primary auth-submit" id="subscriber-login" data-i18n="memberLogin">دخول المشترك</button>

      <div class="auth-divider"></div>
      <div class="field">
        <label for="subscriber-key" data-i18n="licenseLabel">مفتاح ترخيص جديد</label>
        <input id="subscriber-key" type="text" placeholder="LURD-XXXX-XXXX-XXXX" autocomplete="off" dir="ltr">
      </div>
      <button class="btn auth-submit" id="activate-key" data-i18n="activate">تفعيل المفتاح</button>
      <div class="auth-status" id="subscriber-message"></div>

      <div class="auth-divider"></div>
      <button class="switch-link" id="show-admin-login" data-i18n="adminLoginLink">تسجيل دخول الإدارة</button>
    </div>

    <div class="auth-panel hidden" id="admin-screen">
      <div class="auth-badge" data-i18n="adminBadge">⬡ دخول المسؤول</div>
      <h2 class="auth-heading" data-i18n="adminTitle">دخول الإدارة</h2>
      <p class="auth-subtitle" data-i18n="adminSubtitle">واجهة مخصصة لحساب المطور فقط.</p>
      <div class="field">
        <label for="admin-email" data-i18n="emailLabel">البريد الإلكتروني</label>
        <input id="admin-email" type="email" autocomplete="username" dir="ltr">
      </div>
      <div class="field">
        <label for="admin-password" data-i18n="passwordLabel">كلمة المرور</label>
        <input id="admin-password" type="password" autocomplete="current-password" dir="ltr">
      </div>
      <button class="btn primary auth-submit" id="admin-login" data-i18n="login">دخول</button>
      <div class="auth-status" id="admin-message"></div>
      <div class="auth-divider"></div>
      <button class="switch-link" id="back-to-member" data-i18n="backToMember">دخول المشترك</button>
    </div>

    <div class="hidden" id="admin-dashboard">
      <div class="auth-panel">
        <div class="auth-badge">⬡ LURD ADMIN</div>
        <h2 class="auth-heading" data-i18n="adminDashboard">لوحة الإدارة</h2>
        <p class="auth-subtitle" data-i18n="adminDashboardText">إدارة المشتركين والتراخيص والسجلات من Supabase.</p>
        <button class="btn danger" id="admin-logout" data-i18n="adminLogout">تسجيل خروج الإدارة</button>
      </div>

      <div class="admin-card">
        <h3 data-i18n="createSubscriber">إنشاء مشترك</h3>
        <div class="two-columns">
          <div class="field">
            <label for="new-subscriber-email" data-i18n="emailLabel">البريد الإلكتروني</label>
            <input id="new-subscriber-email" type="email" dir="ltr" autocomplete="off">
          </div>
          <div class="field">
            <label for="new-subscriber-password" data-i18n="newPassword">كلمة مرور مؤقتة</label>
            <input id="new-subscriber-password" type="password" dir="ltr" autocomplete="new-password">
          </div>
        </div>
        <p class="demo-note" data-i18n="passwordRule">كلمة المرور من 10 إلى 128 حرفاً. لا يوجد تسجيل عام.</p>
        <button class="btn primary" id="create-subscriber" data-i18n="createSubscriberButton">إنشاء الحساب</button>
        <div class="auth-status" id="create-subscriber-message"></div>
      </div>

      <div class="admin-card">
        <h3 data-i18n="licenseManagement">إنشاء ترخيص</h3>
        <div class="field">
          <label for="key-subscriber" data-i18n="selectSubscriber">اختر المشترك</label>
          <select id="key-subscriber"></select>
        </div>
        <div class="field">
          <label for="key-duration" data-i18n="subscriptionDuration">مدة الاشتراك</label>
          <select id="key-duration">
            <option value="6" data-i18n="sixHours">6 ساعات</option>
            <option value="24" data-i18n="oneDay">يوم واحد</option>
            <option value="72" data-i18n="threeDays">3 أيام</option>
            <option value="168" data-i18n="oneWeek">أسبوع</option>
            <option value="720" data-i18n="oneMonth">شهر (30 يوماً)</option>
          </select>
        </div>
        <button class="btn primary" id="create-key" data-i18n="createKey">إنشاء مفتاح مشترك</button>
        <div class="auth-status" id="created-message"></div>
      </div>

      <div class="admin-card">
        <h3 data-i18n="subscribers">المشتركون</h3>
        <button class="btn small" id="refresh-subscribers" data-i18n="refresh">تحديث</button>
        <div class="subscriber-list" id="subscriber-list"></div>
      </div>

      <div class="admin-card">
        <h3 data-i18n="keys">المفاتيح</h3>
        <button class="btn small" id="refresh-keys" data-i18n="refresh">تحديث</button>
        <div class="key-list" id="subscriber-key-list"></div>
      </div>

      <div class="admin-card">
        <h3 data-i18n="logs">السجلات</h3>
        <button class="btn small" id="refresh-logs" data-i18n="refresh">تحديث</button>
        <div class="log-list" id="audit-log-list"></div>
      </div>
    </div>
  </section>

  <section class="auth-panel hidden" id="member-dashboard">
    <button class="home-return" id="member-home" data-i18n="homeReturn">⌂ العودة للرئيسية</button>
    <div class="auth-badge">LURD xVIP</div>
    <h2 class="auth-heading" data-i18n="memberTitle">لوحة الأدوات</h2>
    <p class="auth-subtitle" id="subscription-status"></p>
    <div class="member-grid" id="member-grid"></div>
    <p class="demo-note" data-i18n="demoNote">يتم إرسال الطلب إلى lurd-carx. لا يظهر نجاح إلا بعد استجابة موثقة من الخدمة.</p>
    <div class="auth-divider"></div>
    <button class="switch-link" id="member-logout" data-i18n="memberLogout">تسجيل الخروج</button>
  </section>

  <div class="feature-modal hidden" id="feature-modal" role="dialog" aria-modal="true">
    <div class="feature-dialog">
      <button class="modal-close" id="close-feature" aria-label="Close">×</button>
      <div class="auth-badge">LURD TOOL</div>
      <h3 id="modal-title">Tool</h3>
      <div id="modal-fields"></div>
      <button class="btn primary auth-submit" id="submit-feature" data-i18n="sendRequest">إرسال الطلب</button>
      <div class="auth-status" id="feature-message"></div>
    </div>
  </div>

  <footer class="footer">
    <div class="owner">Developed by: <span>LURD</span></div>
    <a class="telegram" href="https://t.me/S_45C" target="_blank" rel="noopener">@S_45C — Telegram</a>
    <div class="note">CARXBARON xVIP · LURD<br><span data-i18n="footerNote">لوحة اشتراكات وإعدادات CarX Street بواسطة LURD.</span></div>
    <div class="showcase">
      <strong>LURD</strong>
      <span>CARX STREET PANEL</span>
      <span>@S_45C</span>
    </div>
  </footer>
</main>

<div class="toast" id="toast"></div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
'use strict';

const SUPABASE_URL = 'https://aliadyovwhbqllynbzqo.supabase.co';
const SUPABASE_KEY = 'sb_publishable_9biGoIdcfeNs-wyZMhdY-g_ppgOApJw';
const ADMIN_UID = '3bfa3aa2-31f2-437b-aa51-c9e3b1d7ee4e';
const supabaseClient = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY, {
  auth: {
    persistSession: true,
    autoRefreshToken: true,
    detectSessionInUrl: false
  }
});

const $ = id => document.getElementById(id);
let currentUser = null;
let isAdmin = false;
let activeFeature = null;
let subscribersCache = [];
let toastTimer;
let requestBusy = false;

const text = {
  ar: {
    ready: 'جاهز للعمل',
    heroDescription: 'لوحة LURD لإدارة الاشتراكات وإعداد أدوات CarX Street.',
    toolsCount: 'أدوات وإعدادات 🔥',
    maxLevel: 'إعدادات المستوى ⚡',
    resources: 'ذهب / فضة 🚀',
    developer: 'المطور ↗',
    startNow: 'ابدأ الآن',
    featuresTitle: 'منظومة متكاملة، <span>بإمكانات احترافية</span>',
    featureOne: 'واجهة سهلة',
    featureOneText: 'تصميم واضح وسريع الاستخدام',
    featureTwo: 'دخول المشتركين',
    featureTwoText: 'حساب شخصي ومفتاح ترخيص صالح',
    featureThree: 'إدارة التراخيص',
    featureThreeText: 'إنشاء المشتركين والمفاتيح من الإدارة',
    featureFour: 'ثلاث لغات',
    featureFourText: 'العربية والإنجليزية والكردية',
    homeReturn: '⌂ العودة للرئيسية',
    gatewayTitle: 'بوابة التسجيل',
    memberLoginBadge: '♙ دخول المشترك',
    licenseTitle: 'تفعيل الاشتراك',
    licenseSubtitle: 'سجّل الدخول بحسابك ثم أدخل مفتاحاً جديداً عند الحاجة.',
    emailLabel: 'البريد الإلكتروني',
    passwordLabel: 'كلمة المرور',
    memberLogin: 'دخول المشترك',
    licenseLabel: 'مفتاح ترخيص جديد',
    activate: 'تفعيل المفتاح',
    adminLoginLink: 'تسجيل دخول الإدارة',
    adminBadge: '⬡ دخول المسؤول',
    adminTitle: 'دخول الإدارة',
    adminSubtitle: 'واجهة مخصصة لحساب المطور فقط.',
    login: 'دخول',
    backToMember: 'دخول المشترك',
    adminDashboard: 'لوحة الإدارة',
    adminDashboardText: 'إدارة المشتركين والتراخيص والسجلات من Supabase.',
    adminLogout: 'تسجيل خروج الإدارة',
    createSubscriber: 'إنشاء مشترك',
    newPassword: 'كلمة مرور مؤقتة',
    passwordRule: 'كلمة المرور من 10 إلى 128 حرفاً. لا يوجد تسجيل عام.',
    createSubscriberButton: 'إنشاء الحساب',
    selectSubscriber: 'اختر المشترك',
    subscriptionDuration: 'مدة الاشتراك',
    sixHours: '6 ساعات',
    oneDay: 'يوم واحد',
    threeDays: '3 أيام',
    oneWeek: 'أسبوع',
    oneMonth: 'شهر (30 يوماً)',
    createKey: 'إنشاء مفتاح مشترك',
    subscribers: 'المشتركون',
    keys: 'المفاتيح',
    logs: 'السجلات',
    refresh: 'تحديث',
    licenseManagement: 'إنشاء ترخيص',
    memberTitle: 'لوحة الأدوات',
    demoNote: 'يتم إرسال الطلب إلى lurd-carx. لا يظهر نجاح إلا بعد استجابة موثقة من الخدمة.',
    memberLogout: 'تسجيل الخروج',
    sendRequest: 'إرسال الطلب',
    footerNote: 'لوحة اشتراكات وإعدادات CarX Street بواسطة LURD.',
    required: 'أكمل جميع الحقول المطلوبة.',
    loginFirst: 'سجّل الدخول أولاً ثم أدخل المفتاح.',
    invalidPassword: 'كلمة المرور يجب أن تكون بين 10 و128 حرفاً.',
    loading: 'جارٍ تنفيذ الطلب...',
    noSubscribers: 'لا يوجد مشتركون.',
    noKeys: 'لا توجد مفاتيح.',
    noLogs: 'لا توجد سجلات.',
    revoke: 'إلغاء المفتاح',
    disable: 'تعطيل الحساب',
    copy: 'نسخ',
    copied: 'تم نسخ المفتاح.',
    createdSubscriber: 'تم إنشاء حساب المشترك.',
    createdKey: 'تم إنشاء المفتاح:',
    activated: 'تم تفعيل الاشتراك.',
    loginSuccess: 'تم تسجيل الدخول.',
    loggedOut: 'تم تسجيل الخروج.',
    activeUntil: 'الاشتراك فعال حتى:',
    noActiveSubscription: 'لا يوجد اشتراك فعال. أدخل مفتاحاً صالحاً.',
    amount: 'الكمية',
    confirm: 'تأكيد الطلب',
    unsupported: 'هذه الأداة غير مرتبطة بعملية CarX موثقة حالياً.',
    close: 'إغلاق',
    requestSent: 'استُلمت استجابة الخدمة وسُجل الطلب.',
    disabled: 'معطّل',
    active: 'فعال',
    revoked: 'ملغى',
    used: 'مستخدم',
    unused: 'غير مستخدم',
    expires: 'الانتهاء',
    user: 'المشترك',
    action: 'العملية',
    date: 'التاريخ',
    adminOnly: 'هذا الحساب ليس حساب الإدارة.',
    sessionError: 'انتهت الجلسة. سجّل الدخول مجدداً.',
    money: 'حقن Money',
    gold: 'حقن Gold',
    xp: 'زيادة XP',
    ep: 'حقن EP',
    fuel: 'Fuel MAX',
    nitro: 'Nitro MAX',
    unlock_cars: 'فتح السيارات',
    unlock_maps: 'فتح الخرائط',
    unlock_street_pass: 'فتح Street Pass',
    clubs: 'النوادي',
    neon: 'Neon',
    garages: 'المرائب',
    speed: 'Speed Cars',
    accounts: 'إنشاء الحسابات',
    verify: 'توثيق الحساب',
    ban: 'الاعتراض على الحظر'
  },
  en: {
    ready: 'READY TO WORK',
    heroDescription: 'LURD subscription management and CarX Street request panel.',
    toolsCount: 'Tools and settings 🔥',
    maxLevel: 'Level settings ⚡',
    resources: 'Gold / Money 🚀',
    developer: 'Developer ↗',
    startNow: 'START NOW',
    featuresTitle: 'One complete system, <span>professional controls</span>',
    featureOne: 'Clear interface',
    featureOneText: 'Fast and easy to use',
    featureTwo: 'Member access',
    featureTwoText: 'Personal account and valid license',
    featureThree: 'License management',
    featureThreeText: 'Members and keys managed by the admin',
    featureFour: 'Three languages',
    featureFourText: 'Arabic, English and Kurdish',
    homeReturn: '⌂ BACK TO HOME',
    gatewayTitle: 'REGISTRATION GATEWAY',
    memberLoginBadge: '♙ MEMBER LOGIN',
    licenseTitle: 'SUBSCRIPTION ACCESS',
    licenseSubtitle: 'Sign in, then enter a new license key when required.',
    emailLabel: 'Email address',
    passwordLabel: 'Password',
    memberLogin: 'MEMBER LOGIN',
    licenseLabel: 'New license key',
    activate: 'ACTIVATE KEY',
    adminLoginLink: 'ADMIN LOGIN',
    adminBadge: '⬡ ADMIN ACCESS',
    adminTitle: 'ADMIN LOGIN',
    adminSubtitle: 'Restricted to the developer account.',
    login: 'LOGIN',
    backToMember: 'Member login',
    adminDashboard: 'ADMIN DASHBOARD',
    adminDashboardText: 'Manage subscribers, licenses and logs with Supabase.',
    adminLogout: 'ADMIN LOGOUT',
    createSubscriber: 'Create subscriber',
    newPassword: 'Temporary password',
    passwordRule: 'Password must contain 10–128 characters. No public registration.',
    createSubscriberButton: 'CREATE ACCOUNT',
    selectSubscriber: 'Select subscriber',
    subscriptionDuration: 'Subscription duration',
    sixHours: '6 hours',
    oneDay: '1 day',
    threeDays: '3 days',
    oneWeek: '1 week',
    oneMonth: '1 month (30 days)',
    createKey: 'CREATE MEMBER KEY',
    subscribers: 'Subscribers',
    keys: 'License keys',
    logs: 'Audit logs',
    refresh: 'Refresh',
    licenseManagement: 'Create license',
    memberTitle: 'TOOLS DASHBOARD',
    demoNote: 'Requests are sent to lurd-carx. Success is shown only after a verified service response.',
    memberLogout: 'LOG OUT',
    sendRequest: 'SEND REQUEST',
    footerNote: 'CarX Street subscription and request panel by LURD.',
    required: 'Complete all required fields.',
    loginFirst: 'Sign in before entering a key.',
    invalidPassword: 'Password must contain 10–128 characters.',
    loading: 'Processing request...',
    noSubscribers: 'No subscribers.',
    noKeys: 'No keys.',
    noLogs: 'No logs.',
    revoke: 'Revoke key',
    disable: 'Disable account',
    copy: 'Copy',
    copied: 'Key copied.',
    createdSubscriber: 'Subscriber account created.',
    createdKey: 'Key created:',
    activated: 'Subscription activated.',
    loginSuccess: 'Signed in successfully.',
    loggedOut: 'Signed out.',
    activeUntil: 'Subscription active until:',
    noActiveSubscription: 'No active subscription. Enter a valid key.',
    amount: 'Amount',
    confirm: 'Confirm request',
    unsupported: 'This tool is not connected to a verified CarX operation.',
    requestSent: 'The service response was received and the request was logged.',
    disabled: 'Disabled',
    active: 'Active',
    revoked: 'Revoked',
    used: 'Used',
    unused: 'Unused',
    expires: 'Expires',
    user: 'Subscriber',
    action: 'Action',
    date: 'Date',
    adminOnly: 'This account is not the administrator account.',
    sessionError: 'Your session expired. Sign in again.',
    money: 'Money injection',
    gold: 'Gold injection',
    xp: 'Increase XP',
    ep: 'EP injection',
    fuel: 'Fuel MAX',
    nitro: 'Nitro MAX',
    unlock_cars: 'Unlock cars',
    unlock_maps: 'Unlock maps',
    unlock_street_pass: 'Unlock Street Pass',
    clubs: 'Clubs',
    neon: 'Neon',
    garages: 'Garages',
    speed: 'Speed Cars',
    accounts: 'Create accounts',
    verify: 'Verify account',
    ban: 'Ban appeal support'
  },
  ku: {
    ready: 'ئامادەیە بۆ کار',
    heroDescription: 'پانێڵی LURD بۆ بەڕێوەبردنی بەشداری و داواکارییەکانی CarX Street.',
    toolsCount: 'ئامراز و ڕێکخستن 🔥',
    maxLevel: 'ڕێکخستنی ئاست ⚡',
    resources: 'زێڕ / پارە 🚀',
    developer: 'گەشەپێدەر ↗',
    startNow: 'دەست پێبکە',
    featuresTitle: 'سیستەمێکی تەواو، <span>بە کۆنترۆڵی پیشەیی</span>',
    featureOne: 'ڕووکاری ئاسان',
    featureOneText: 'ڕوون و خێرا بۆ بەکارهێنان',
    featureTwo: 'چوونەژوورەو
          featureTwo: 'چوونەژوورەوەی ئەندامان',
    featureTwoText: 'هەژماری کەسی و مۆڵەتی دروست',
    featureThree: 'بەڕێوەبردنی مۆڵەت',
    featureThreeText: 'بەڕێوەبردنی ئەندام و کلیل لەلایەن ئەدمینەوە',
    featureFour: 'سێ زمان',
    featureFourText: 'عەرەبی، ئینگلیزی و کوردی',
    homeReturn: '⌂ گەڕانەوە بۆ سەرەتا',
    gatewayTitle: 'دەروازەی تۆمارکردن',
    memberLoginBadge: '♙ چوونەژوورەوەی ئەندام',
    licenseTitle: 'چالاککردنی بەشداری',
    licenseSubtitle: 'بچۆ ژوورەوە، پاشان کلیلی نوێ بنووسە.',
    emailLabel: 'ئیمەیڵ',
    passwordLabel: 'وشەی نهێنی',
    memberLogin: 'چوونەژوورەوە',
    licenseLabel: 'کلیلی مۆڵەتی نوێ',
    activate: 'چالاککردنی کلیل',
    adminLoginLink: 'چوونەژوورەوەی ئەدمین',
    adminBadge: '⬡ دەسەڵاتی ئەدمین',
    adminTitle: 'چوونەژوورەوەی ئەدمین',
    adminSubtitle: 'تەنها بۆ هەژماری گەشەپێدەر.',
    login: 'چوونەژوورەوە',
    backToMember: 'چوونەژوورەوەی ئەندام',
    adminDashboard: 'پانێڵی ئەدمین',
    adminDashboardText: 'بەڕێوەبردنی ئەندام و کلیل و تۆمارەکان.',
    adminLogout: 'چوونەدەرەوە',
    createSubscriber: 'دروستکردنی ئەندام',
    newPassword: 'وشەی نهێنی کاتی',
    passwordRule: 'وشەی نهێنی دەبێت لە ١٠ تا ١٢٨ پیت بێت.',
    createSubscriberButton: 'دروستکردنی هەژمار',
    selectSubscriber: 'ئەندام هەڵبژێرە',
    subscriptionDuration: 'ماوەی بەشداری',
    sixHours: '٦ کاتژمێر',
    oneDay: 'یەک ڕۆژ',
    threeDays: '٣ ڕۆژ',
    oneWeek: 'یەک هەفتە',
    oneMonth: 'یەک مانگ',
    createKey: 'دروستکردنی کلیل',
    subscribers: 'ئەندامان',
    keys: 'کلیلەکان',
    logs: 'تۆمارەکان',
    refresh: 'نوێکردنەوە',
    licenseManagement: 'دروستکردنی مۆڵەت',
    memberTitle: 'پانێڵی ئامرازەکان',
    demoNote: 'داواکاری دەنێردرێت بۆ lurd-carx و سەرکەوتن تەنها بە وەڵامی پشتڕاستکراوە پیشان دەدرێت.',
    memberLogout: 'چوونەدەرەوە',
    sendRequest: 'ناردنی داواکاری',
    footerNote: 'پانێڵی بەشداری و داواکاری CarX Street لەلایەن LURD.',
    required: 'هەموو خانە پێویستەکان پڕبکەرەوە.',
    loginFirst: 'سەرەتا بچۆ ژوورەوە.',
    invalidPassword: 'وشەی نهێنی دەبێت ١٠ تا ١٢٨ پیت بێت.',
    loading: 'چاوەڕوان بە...',
    noSubscribers: 'هیچ ئەندامێک نییە.',
    noKeys: 'هیچ کلیلێک نییە.',
    noLogs: 'هیچ تۆمارێک نییە.',
    revoke: 'هەڵوەشاندنەوەی کلیل',
    disable: 'ناچالاککردن',
    copy: 'کۆپی',
    copied: 'کلیل کۆپی کرا.',
    createdSubscriber: 'هەژمار دروستکرا.',
    createdKey: 'کلیل دروستکرا:',
    activated: 'بەشداری چالاککرا.',
    loginSuccess: 'چوونەژوورەوە سەرکەوتوو بوو.',
    loggedOut: 'چوونەدەرەوە ئەنجامدرا.',
    activeUntil: 'بەشداری چالاکە تا:',
    noActiveSubscription: 'بەشداری چالاک نییە.',
    amount: 'بڕ',
    unsupported: 'ئەم ئامرازە بە کردارێکی پشتڕاستکراوی CarX بەستراوە نییە.',
    disabled: 'ناچالاک',
    active: 'چالاک',
    revoked: 'هەڵوەشایەوە',
    used: 'بەکارهاتوو',
    unused: 'بەکارنەهاتوو',
    expires: 'بەسەرچوون',
    user: 'ئەندام',
    action: 'کردار',
    date: 'بەروار',
    adminOnly: 'ئەم هەژمارە ئەدمین نییە.',
    sessionError: 'دانیشتن بەسەرچوو؛ دووبارە بچۆ ژوورەوە.',
    money: 'زیادکردنی Money',
    gold: 'زیادکردنی Gold',
    xp: 'زیادکردنی XP',
    ep: 'زیادکردنی EP',
    fuel: 'Fuel MAX',
    nitro: 'Nitro MAX',
    unlock_cars: 'کردنەوەی ئۆتۆمبێل',
    unlock_maps: 'کردنەوەی نەخشە',
    unlock_street_pass: 'کردنەوەی Street Pass',
    clubs: 'یانەکان',
    neon: 'Neon',
    garages: 'گەراجەکان',
    speed: 'Speed Cars',
    accounts: 'دروستکردنی هەژمار',
    verify: 'پشتڕاستکردنەوە',
    ban: 'ناڕەزایی لە سزا'
  }
};

let language = 'ar';
const t = key => text[language][key] || text.ar[key] || key;

function notify(message) {
  clearTimeout(toastTimer);
  $('toast').textContent = message;
  $('toast').classList.add('show');
  toastTimer = setTimeout(() => $('toast').classList.remove('show'), 2600);
}

function message(id, value, error = false) {
  const el = $(id);
  el.textContent = value;
  el.classList.toggle('error', error);
  el.style.display = 'block';
}

function clearMessage(id) {
  $(id).style.display = 'none';
  $(id).textContent = '';
}

function setLanguage(lang) {
  language = text[lang] ? lang : 'ar';
  document.documentElement.lang = language === 'ku' ? 'ckb' : language;
  document.documentElement.dir = language === 'en' ? 'ltr' : 'rtl';
  $('language-select').value = language;
  document.querySelectorAll('[data-i18n]').forEach(el => {
    const value = t(el.dataset.i18n);
    if (value) el.innerHTML = value;
  });
  renderTools();
  if (currentUser && !isAdmin) {
    $('subscription-status').textContent = t('noActiveSubscription');
    restoreMemberSession();
  }
}

function setBusy(button, busy) {
  button.disabled = busy;
  if (busy) button.dataset.oldText = button.textContent;
  button.textContent = busy ? t('loading') : (button.dataset.oldText || button.textContent);
  if (!busy) delete button.dataset.oldText;
}

function showOnly(id) {
  ['subscriber-screen', 'admin-screen', 'admin-dashboard'].forEach(name => {
    $(name).classList.toggle('hidden', name !== id);
  });
}

function openAccess() {
  $('home-screen').classList.add('hidden');
  $('home-features').classList.add('hidden');
  $('member-dashboard').classList.add('hidden');
  $('key-system').classList.remove('hidden');
  showOnly(isAdmin ? 'admin-dashboard' : 'subscriber-screen');
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function returnHome() {
  $('home-screen').classList.remove('hidden');
  $('home-features').classList.remove('hidden');
  $('key-system').classList.add('hidden');
  $('member-dashboard').classList.add('hidden');
  closeFeature();
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function showMember() {
  $('home-screen').classList.add('hidden');
  $('home-features').classList.add('hidden');
  $('key-system').classList.add('hidden');
  $('member-dashboard').classList.remove('hidden');
  showOnly('subscriber-screen');
  renderTools();
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function errorText(error) {
  const value = String(error?.message || error || 'Request failed');
  if (/JWT|session|token|unauthorized|401/i.test(value)) return t('sessionError');
  return value;
}

async function accessToken() {
  const { data, error } = await supabaseClient.auth.getSession();
  if (error || !data.session?.access_token) throw new Error(t('sessionError'));
  return data.session.access_token;
}

async function edgeRequest(functionName, action, payload = {}) {
  const token = await accessToken();
  const response = await fetch(`${SUPABASE_URL}/functions/v1/${functionName}`, {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${token}`,
      apikey: SUPABASE_KEY,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ action, ...payload })
  });
  const raw = await response.text();
  let data;
  try { data = JSON.parse(raw); } catch { data = { error: raw || `HTTP ${response.status}` }; }
  if (!response.ok || data.error || data.ok === false) {
    throw new Error(data.message || data.error || data.code || `HTTP ${response.status}`);
  }
  return data;
}

async function adminRequest(action, payload = {}) {
  return edgeRequest('lurd-admin', action, payload);
}

async function signIn(emailId, passwordId, messageId) {
  const email = $(emailId).value.trim();
  const password = $(passwordId).value;
  if (!email || !password) throw new Error(t('required'));
  const { error } = await supabaseClient.auth.signInWithPassword({ email, password });
  if (error) throw error;
  $(passwordId).value = '';
  clearMessage(messageId);
}

async function logout() {
  await supabaseClient.auth.signOut();
  currentUser = null;
  isAdmin = false;
  subscribersCache = [];
  $('member-dashboard').classList.add('hidden');
  openAccess();
  showOnly('subscriber-screen');
  notify(t('loggedOut'));
}

async function restoreSession() {
  const { data } = await supabaseClient.auth.getUser();
  currentUser = data.user || null;
  isAdmin = currentUser?.id === ADMIN_UID;
  if (!currentUser) return;
  if (isAdmin) {
    openAccess();
    showOnly('admin-dashboard');
    await loadAdminData();
  } else {
    await restoreMemberSession();
  }
}

async function restoreMemberSession() {
  showMember();
  try {
    const data = await edgeRequest('lurd-carx', 'status');
    if (data.active || data.subscriptionActive || data.subscribed) {
      const until = data.expiresAt || data.expires_at || data.subscription?.expires_at;
      $('subscription-status').textContent = `${t('activeUntil')} ${until ? new Date(until).toLocaleString() : t('active')}`;
    } else {
      $('subscription-status').textContent = t('noActiveSubscription');
    }
  } catch {
    $('subscription-status').textContent = t('noActiveSubscription');
  }
}

$('language-select').addEventListener('change', event => setLanguage(event.target.value));
$('start-button').addEventListener('click', openAccess);
$('access-home').addEventListener('click', returnHome);
$('member-home').addEventListener('click', returnHome);
$('show-admin-login').addEventListener('click', () => showOnly('admin-screen'));
$('back-to-member').addEventListener('click', () => showOnly('subscriber-screen'));
$('admin-logout').addEventListener('click', logout);
$('member-logout').addEventListener('click', logout);

$('subscriber-login').addEventListener('click', async event => {
  const button = event.currentTarget;
  setBusy(button, true);
  try {
    await signIn('subscriber-email', 'subscriber-password', 'subscriber-message');
    notify(t('loginSuccess'));
    await restoreSession();
  } catch (error) {
    message('subscriber-message', errorText(error), true);
  } finally {
    setBusy(button, false);
  }
});

$('admin-login').addEventListener('click', async event => {
  const button = event.currentTarget;
  setBusy(button, true);
  try {
    await signIn('admin-email', 'admin-password', 'admin-message');
    const { data } = await supabaseClient.auth.getUser();
    if (data.user?.id !== ADMIN_UID) {
      await supabaseClient.auth.signOut();
      throw new Error(t('adminOnly'));
    }
    currentUser = data.user;
    isAdmin = true;
    showOnly('admin-dashboard');
    await loadAdminData();
    notify(t('loginSuccess'));
  } catch (error) {
    message('admin-message', errorText(error), true);
  } finally {
    setBusy(button, false);
  }
});

$('activate-key').addEventListener('click', async event => {
  const button = event.currentTarget;
  const key = $('subscriber-key').value.trim().toUpperCase();
  if (!currentUser) {
    message('subscriber-message', t('loginFirst'), true);
    return;
  }
  if (!key) {
    message('subscriber-message', t('required'), true);
    return;
  }
  setBusy(button, true);
  try {
    await adminRequest('activate_key', { key });
    $('subscriber-key').value = '';
    message('subscriber-message', t('activated'));
    await restoreMemberSession();
  } catch (error) {
    message('subscriber-message', errorText(error), true);
  } finally {
    setBusy(button, false);
  }
});

$('create-subscriber').addEventListener('click', async event => {
  const button = event.currentTarget;
  const email = $('new-subscriber-email').value.trim();
  const password = $('new-subscriber-password').value;
  if (!email || !password) {
    message('create-subscriber-message', t('required'), true);
    return;
  }
  if (password.length < 10 || password.length > 128) {
    message('create-subscriber-message', t('invalidPassword'), true);
    return;
  }
  setBusy(button, true);
  try {
    await adminRequest('create_subscriber', { email, password });
    $('new-subscriber-email').value = '';
    $('new-subscriber-password').value = '';
    message('create-subscriber-message', t('createdSubscriber'));
    await loadSubscribers();
  } catch (error) {
    message('create-subscriber-message', errorText(error), true);
  } finally {
    setBusy(button, false);
  }
});

$('create-key').addEventListener('click', async event => {
  const button = event.currentTarget;
  const userId = $('key-subscriber').value;
  const durationHours = Number($('key-duration').value);
  if (!userId) {
    message('created-message', t('noSubscribers'), true);
    return;
  }
  setBusy(button, true);
  try {
    const data = await adminRequest('create_key', {
      userId,
      subscriberId: userId,
      user_id: userId,
      durationHours
    });
    const key = data.key || data.plainKey || data.accessKey;
    if (!key) throw new Error('KEY_NOT_RETURNED');
    message('created-message', `${t('createdKey')}\n${key}`);
    await loadKeys();
  } catch (error) {
    message('created-message', errorText(error), true);
  } finally {
    setBusy(button, false);
  }
});

function element(tag, className, value) {
  const el = document.createElement(tag);
  if (className) el.className = className;
  if (value !== undefined) el.textContent = value;
  return el;
}

function listOf(data, names) {
  for (const name of names) if (Array.isArray(data?.[name])) return data[name];
  return Array.isArray(data) ? data : [];
}

async function loadSubscribers() {
  const data = await adminRequest('list_subscribers');
  subscribersCache = listOf(data, ['subscribers', 'users', 'members']);
  const root = $('subscriber-list');
  const select = $('key-subscriber');
  root.innerHTML = '';
  select.innerHTML = '';

  if (!subscribersCache.length) {
    root.append(element('p', 'key-meta', t('noSubscribers')));
    return;
  }

  subscribersCache.forEach(user => {
    const id = user.id || user.user_id;
    const email = user.email || user.user_email || id;
    const option = element('option', '', email);
    option.value = id;
    select.append(option);

    const row = element('div', 'subscriber-row');
    row.append(element('div', '', email));
    row.append(element('div', 'key-meta', `${t('user')}: ${id}`));
    if (user.expires_at || user.subscription?.expires_at) {
      row.append(element('div', 'key-meta', `${t('expires')}: ${user.expires_at || user.subscription.expires_at}`));
    }
    if (user.disabled !== true && user.is_disabled !== true) {
      const disable = element('button', 'btn small danger', t('disable'));
      disable.addEventListener('click', async () => {
        setBusy(disable, true);
        try {
          await adminRequest('disable_subscriber', { userId: id, subscriberId: id, user_id: id });
          await loadSubscribers();
        } catch (error) {
          notify(errorText(error));
        } finally {
          setBusy(disable, false);
        }
      });
      row.append(disable);
    } else {
      row.append(element('p', 'key-meta', t('disabled')));
    }
    root.append(row);
  });
}

async function loadKeys() {
  const data = await adminRequest('list_keys');
  const keys = listOf(data, ['keys', 'accessKeys', 'access_keys']);
  const root = $('subscriber-key-list');
  root.innerHTML = '';
  if (!keys.length) {
    root.append(element('p', 'key-meta', t('noKeys')));
    return;
  }
  keys.forEach(key => {
    const id = key.id || key.key_id;
    const row = element('div', 'key-row');
    const info = element('div');
    info.append(element('div', 'key-value', key.key_preview || key.preview || key.key_hash?.slice(0, 16) || id));
    info.append(element('div', 'key-meta', `${key.used_at ? t('used') : t('unused')} · ${key.revoked_at ? t('revoked') : t('active')}`));
    if (key.duration_hours) info.append(element('div', 'key-meta', `${key.duration_hours}h`));
    row.append(info);
    if (!key.revoked_at && !key.used_at) {
      const revoke = element('button', 'btn small danger', t('revoke'));
      revoke.addEventListener('click', async () => {
        setBusy(revoke, true);
        try {
          await adminRequest('revoke_key', { keyId: id, key_id: id });
          await loadKeys();
        } catch (error) {
          notify(errorText(error));
        } finally {
          setBusy(revoke, false);
        }
      });
      row.append(revoke);
    }
    root.append(row);
  });
}

async function loadLogs() {
  const data = await adminRequest('list_logs');
  const logs = listOf(data, ['logs', 'auditLogs', 'audit_logs']);
  const root = $('audit-log-list');
  root.innerHTML = '';
  if (!logs.length) {
    root.append(element('p', 'key-meta', t('noLogs')));
    return;
  }
  logs.slice(0, 60).forEach(log => {
    const row = element('div', 'log-row');
    row.append(element('div', '', `${t('action')}: ${log.action || log.operation || '-'}`));
    row.append(element('div', 'key-meta', `${t('user')}: ${log.actor_user_id || log.user_id || '-'}`));
    row.append(element('div', 'key-meta', `${t('date')}: ${log.created_at || '-'}`));
    root.append(row);
  });
}

async function loadAdminData() {
  try {
    await loadSubscribers();
  } catch (error) {
    message('create-subscriber-message', errorText(error), true);
  }
  try { await loadKeys(); } catch (error) { notify(errorText(error)); }
  try { await loadLogs(); } catch (error) { notify(errorText(error)); }
}

$('refresh-subscribers').addEventListener('click', () => loadSubscribers().catch(error => notify(errorText(error))));
$('refresh-keys').addEventListener('click', () => loadKeys().catch(error => notify(errorText(error))));
$('refresh-logs').addEventListener('click', () => loadLogs().catch(error => notify(errorText(error))));

const features = [
  ['money', 'amount', '◆'],
  ['gold', 'amount', '◇'],
  ['xp', 'amount', '★'],
  ['ep', 'amount', '✦'],
  ['fuel', 'amount', '⛽'],
  ['nitro', 'amount', 'ϟ'],
  ['unlock_cars', 'confirm', '🚘'],
  ['unlock_maps', 'confirm', '▦'],
  ['unlock_street_pass', 'confirm', '♜'],
  ['clubs', 'unsupported', '♛'],
  ['neon', 'unsupported', '✧'],
  ['garages', 'unsupported', '⌂'],
  ['speed', 'unsupported', '➤'],
  ['accounts', 'unsupported', '♙'],
  ['verify', 'unsupported', '✓'],
  ['ban', 'unsupported', '⚑']
];

function renderTools() {
  const root = $('member-grid');
  root.innerHTML = '';
  features.forEach(feature => {
    const button = element('button', 'member-tool');
    button.type = 'button';
    button.append(element('span', 'tool-icon', feature[2]));
    button.append(element('strong', '', t(feature[0])));
    button.addEventListener('click', () => openFeature(feature));
    root.append(button);
  });
}

function openFeature(feature) {
  activeFeature = feature;
  $('modal-title').textContent = t(feature[0]);
  $('modal-fields').innerHTML = '';
  clearMessage('feature-message');
  const submit = $('submit-feature');

  if (feature[1] === 'unsupported') {
    $('modal-fields').append(element('p', 'demo-note', t('unsupported')));
    submit.classList.add('hidden');
  } else {
    submit.classList.remove('hidden');
    if (feature[1] === 'amount') {
      const field = element('div', 'field');
      field.append(element('label', '', t('amount')));
      const input = element('input');
      input.id = 'feature-amount';
      input.type = 'number';
      input.min = '1';
      input.step = '1';
      input.inputMode = 'numeric';
      input.dir = 'ltr';
      field.append(input);
      $('modal-fields').append(field);
    } else {
      $('modal-fields').append(element('p', 'demo-note', t('confirm')));
    }
  }
  $('feature-modal').classList.remove('hidden');
}

function closeFeature() {
  $('feature-modal').classList.add('hidden');
  activeFeature = null;
}

$('close-feature').addEventListener('click', closeFeature);
$('feature-modal').addEventListener('click', event => {
  if (event.target === $('feature-modal')) closeFeature();
});
document.addEventListener('keydown', event => {
  if (event.key === 'Escape') closeFeature();
});

$('submit-feature').addEventListener('click', async event => {
  if (!activeFeature || requestBusy) return;
  const button = event.currentTarget;
  const operation = activeFeature[0];
  const payload = { operation };
  const limits = {
    money: 999999999,
    gold: 999999999,
    xp: 99999999,
    ep: 99999,
    fuel: 999,
    nitro: 999
  };

  if (activeFeature[1] === 'amount') {
    const amount = Number($('feature-amount')?.value);
    if (!Number.isSafeInteger(amount) || amount < 1 || amount > limits[operation]) {
      message('feature-message', `${t('amount')}: 1–${limits[operation]}`, true);
      return;
    }
    payload.amount = amount;
  }

  requestBusy = true;
  setBusy(button, true);
  try {
    const data = await edgeRequest('lurd-carx', 'inject', payload);
    message('feature-message', JSON.stringify(data, null, 2));
  } catch (error) {
    message('feature-message', errorText(error), true);
  } finally {
    requestBusy = false;
    setBusy(button, false);
  }
});

supabaseClient.auth.onAuthStateChange((event, session) => {
  currentUser = session?.user || null;
  isAdmin = currentUser?.id === ADMIN_UID;
  if (event === 'SIGNED_OUT') {
    isAdmin = false;
    subscribersCache = [];
  }
});

setLanguage('ar');
restoreSession().catch(error => {
  notify(errorText(error));
});
</script>
</body>
</html>
