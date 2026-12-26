<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#080b14">
<title>LURD | لوحة التحكم</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
:root{--bg:#080b14;--panel:#101624;--panel2:#151d2e;--line:#26334a;--text:#f3f6ff;
--muted:#91a0b8;--purple:#8b5cf6;--cyan:#22d3ee;--green:#22c55e;--red:#ef4444;--yellow:#f59e0b}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Tahoma,"Segoe UI",Arial,sans-serif;background:
radial-gradient(circle at 90% 0%,rgba(139,92,246,.15),transparent 32%),var(--bg);
color:var(--text);min-height:100vh;line-height:1.7}
button,input,select{font:inherit}button{cursor:pointer}
.hidden{display:none!important}
.shell{width:min(1000px,100%);margin:auto;padding:0 16px 40px}
.top{position:sticky;top:0;z-index:50;background:rgba(8,11,20,.9);backdrop-filter:blur(14px);
border-bottom:1px solid var(--line)}
.top-in{width:min(1000px,100%);margin:auto;padding:12px 16px;display:flex;
justify-content:space-between;align-items:center;gap:10px}
.brand strong{font-size:22px;letter-spacing:3px}
.brand small{display:block;color:var(--muted);font-size:10px}
.top a{color:var(--cyan);text-decoration:none;font-size:13px}
.btn{border:0;border-radius:11px;padding:11px 16px;color:#fff;font-weight:bold;
background:linear-gradient(135deg,var(--purple),#6d28d9);margin-top:12px;width:100%}
.btn:disabled{opacity:.45;cursor:not-allowed}
.btn.sec{background:var(--panel2);border:1px solid var(--line)}
.btn.dan{background:#b91c1c}.btn.gr{background:#15803d}
.btn.sm{width:auto;padding:6px 12px;margin:0;font-size:12px}
.card{background:var(--panel);border:1px solid var(--line);border-radius:16px;
padding:20px;margin-top:16px}
.card h2{font-size:19px;margin-bottom:4px}.card h3{font-size:15px}
.sub{color:var(--muted);font-size:13px;margin-bottom:12px}
label{display:block;color:var(--muted);font-size:12px;margin:10px 0 5px}
input,select{width:100%;background:#0b111e;color:var(--text);border:1px solid var(--line);
border-radius:10px;padding:11px 12px;outline:none}
input:focus{border-color:var(--purple)}
.msg{display:none;padding:11px 13px;border-radius:10px;font-size:13px;margin-top:12px;
white-space:pre-wrap;overflow-wrap:anywhere}
.msg.show{display:block}
.msg.ok{color:#86efac;background:rgba(34,197,94,.09);border:1px solid rgba(34,197,94,.3)}
.msg.err{color:#fca5a5;background:rgba(239,68,68,.09);border:1px solid rgba(239,68,68,.3)}
.warn{color:#fcd34d;background:rgba(245,158,11,.07);border:1px solid rgba(245,158,11,.25);
border-radius:11px;padding:12px;font-size:12px;margin-top:14px}
.auth{max-width:430px;margin:60px auto}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-top:16px}
.stat{text-align:center;background:var(--panel2);border:1px solid var(--line);
padding:13px;border-radius:12px}
.stat b{font-size:23px;display:block;color:#c4b5fd}
.stat span{font-size:11px;color:var(--muted)}
.item{display:flex;justify-content:space-between;align-items:center;gap:10px;
border-bottom:1px solid var(--line);padding:11px 0;font-size:12px;flex-wrap:wrap}
.item:last-child{border:0}
.muted{color:var(--muted)}
.badge{display:inline-block;padding:3px 10px;border-radius:99px;font-size:11px;
background:rgba(139,92,246,.15);color:#c4b5fd}
.badge.g{color:#86efac;background:rgba(34,197,94,.12)}
.badge.r{color:#fca5a5;background:rgba(239,68,68,.12)}
.keybox{direction:ltr;text-align:left;word-break:break-all;background:#080d17;
border:1px solid var(--line);padding:12px;border-radius:10px;color:#c4b5fd;
font-family:monospace;margin-top:10px;font-size:13px}
.tabs{display:flex;gap:6px;flex-wrap:wrap;margin-top:16px}
.tabs button{background:var(--panel2);border:1px solid var(--line);color:var(--muted);
padding:8px 13px;border-radius:9px;font-size:13px}
.tabs button.on{color:#fff;border-color:var(--purple)}
footer{text-align:center;color:var(--muted);font-size:12px;margin-top:28px;
border-top:1px solid var(--line);padding-top:18px}
footer a{color:var(--cyan);text-decoration:none}
@media(max-width:600px){.stats{grid-template-columns:repeat(2,1fr)}}
</style>
</head>
<body>

<header class="top"><div class="top-in">
  <div class="brand"><strong>LURD</strong><small>CARX STREET CONTROL — @S_45C</small></div>
  <div style="display:flex;gap:10px;align-items:center">
    <a href="https://t.me/S_45C" target="_blank" rel="noopener">Telegram</a>
    <button id="logoutBtn" class="btn sm dan hidden" onclick="logout()">خروج</button>
  </div>
</div></header>

<div class="shell">

<!-- LOGIN -->
<section id="view-login" class="card auth">
  <h2>تسجيل الدخول إلى LURD</h2>
  <p class="sub">الدخول للأدمن والمشتركين المسجلين فقط. لا يوجد تسجيل عام.</p>
  <label>البريد الإلكتروني</label>
  <input id="loginEmail" type="email" autocomplete="username">
  <label>كلمة المرور</label>
  <input id="loginPass" type="password" autocomplete="current-password">
  <button id="loginBtn" class="btn" onclick="login()">دخول</button>
  <div id="loginMsg" class="msg"></div>
</section>

<!-- ADMIN -->
<section id="view-admin" class="hidden">
  <div class="stats">
    <div class="stat"><b id="sSubs">0</b><span>مشتركون</span></div>
    <div class="stat"><b id="sKeys">0</b><span>مفاتيح</span></div>
    <div class="stat"><b id="sActive">0</b><span>مفاتيح متاحة</span></div>
    <div class="stat"><b id="sLogs">0</b><span>سجلات</span></div>
  </div>
  <div class="tabs">
    <button class="on" data-tab="tab-subs" onclick="tab(this)">المشتركون</button>
    <button data-tab="tab-keys" onclick="tab(this)">المفاتيح</button>
    <button data-tab="tab-logs" onclick="tab(this)">السجلات</button>
  </div>

  <div id="tab-subs">
    <div class="card">
      <h2>إنشاء مشترك جديد</h2>
      <p class="sub">كلمة المرور 10 أحرف على الأقل. سلّمها للمشترك مباشرة.</p>
      <label>بريد المشترك</label><input id="newEmail" type="email">
      <label>كلمة المرور</label><input id="newPass" type="text">
      <button class="btn gr" onclick="createSubscriber()">إنشاء الحساب</button>
      <div id="createMsg" class="msg"></div>
    </div>
    <div class="card"><h3>قائمة المشتركين</h3><div id="subsList"></div></div>
  </div>

  <div id="tab-keys" class="hidden">
    <div class="card">
      <h2>إنشاء مفتاح</h2>
      <p class="sub">المدة تبدأ من لحظة استرداد المشترك للمفتاح.</p>
      <label>النوع</label>
      <select id="keyTier"><option value="premium">Premium</option><option value="free">Free</option></select>
      <label>المدة</label>
      <select id="keyDur">
        <option value="6">6 ساعات</option><option value="24">يوم</option>
        <option value="72">3 أيام</option><option value="168">أسبوع</option>
        <option value="720">شهر</option>
      </select>
      <button class="btn gr" onclick="createKey()">إنشاء المفتاح</button>
      <div id="newKeyOut"></div>
    </div>
    <div class="card"><h3>المفاتيح</h3><div id="keysList"></div></div>
  </div>

  <div id="tab-logs" class="hidden">
    <div class="card"><h3>آخر العمليات</h3><div id="logsList"></div></div>
  </div>
</section>

<!-- SUBSCRIBER -->
<section id="view-sub" class="hidden">
  <div class="card">
    <h2>حساب المشترك</h2>
    <div id="subStatus"></div>
  </div>
  <div class="card">
    <h3>تفعيل مفتاح الاشتراك</h3>
    <p class="sub">أدخل المفتاح الذي استلمته من الإدارة. يُستخدم مرة واحدة.</p>
    <input id="redeemKey" class="keybox" style="margin:0" placeholder="LURD-XXXXX-XXXXX-XXXXX-XXXXX">
    <button class="btn gr" onclick="redeem()">تفعيل</button>
    <div id="redeemMsg" class="msg"></div>
  </div>
  <div class="card">
    <h3>حقن CarX Street</h3>
    <div class="warn">الحقن غير مفعّل حالياً: لا يوجد API موثّق للعبة متصل بهذه اللوحة. لن تظهر أي نتيجة نجاح وهمية.</div>
  </div>
</section>

<footer>LURD — الإشراف والتطوير <a href="https://t.me/S_45C" target="_blank" rel="noopener">@S_45C</a></footer>
</div>

<script>
"use strict";
const SUPABASE_URL = "https://aliadyovwhbqllynbzqo.supabase.co";
const SUPABASE_KEY = "sb_publishable_9biGoIdcfeNs-wyZMhdY-g_ppgOApJw";
const client = window.supabase.createClient(SUPABASE_URL, SUPABASE_KEY);

const $ = id => document.getElementById(id);
const esc = v => String(v ?? "").replace(/[&<>"']/g, c =>
  ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"})[c]);

function msg(id, text, type){ const e=$(id); e.textContent=text; e.className="msg show "+type; }
function show(id){ ["view-login","view-admin","view-sub"].forEach(v=>$(v).classList.add("hidden"));
  $(id).classList.remove("hidden"); $("logoutBtn").classList.toggle("hidden", id==="view-login"); }
function tab(btn){ document.querySelectorAll(".tabs button").forEach(b=>b.classList.remove("on"));
  btn.classList.add("on"); ["tab-subs","tab-keys","tab-logs"].forEach(t=>$(t).classList.add("hidden"));
  $(btn.dataset.tab).classList.remove("hidden"); }

async function callFn(action, payload={}){
  const { data, error } = await client.functions.invoke("lurd-admin", { body:{ action, ...payload } });
  if (error) throw new Error(data?.error || error.message);
  if (data?.error) throw new Error(data.error);
  return data;
}

async function login(){
  $("loginBtn").disabled = true;
  try{
    const { error } = await client.auth.signInWithPassword({
      email: $("loginEmail").value.trim(), password: $("loginPass").value });
    if (error) throw error;
    $("loginPass").value = "";
  }catch(e){ msg("loginMsg","فشل الدخول: "+e.message,"err"); }
  finally{ $("loginBtn").disabled = false; }
}
async function logout(){ await client.auth.signOut(); }

client.auth.onAuthStateChange(async (_event, session)=>{
  if(!session){ show("view-login"); return; }
  if(session.user.app_metadata?.role === "admin"){ show("view-admin"); refreshAdmin(); }
  else{ show("view-sub"); renderSubStatus(); }
});

async function refreshAdmin(){
  try{
    const { stats } = await callFn("overview");
    $("sSubs").textContent=stats.subscribers; $("sKeys").textContent=stats.keys;
    $("sActive").textContent=stats.activeKeys; $("sLogs").textContent=stats.logs;
  }catch(e){ console.error(e); }
  loadSubs(); loadKeys(); loadLogs();
}

async function createSubscriber(){
  try{
    await callFn("create_subscriber",{ email:$("newEmail").value.trim(), password:$("newPass").value });
    msg("createMsg","تم إنشاء المشترك. الحساب معطّل حتى يسترد مفتاحاً.","ok");
    $("newEmail").value=""; $("newPass").value=""; refreshAdmin();
  }catch(e){ msg("createMsg","خطأ: "+e.message,"err"); }
}

async function loadSubs(){
  try{
    const { users } = await callFn("list_subscribers");
    $("subsList").innerHTML = !users.length ? '<p class="muted">لا يوجد مشتركون.</p>' :
      users.map(u=>`<div class="item"><div><div>${esc(u.email)}</div>
        <div class="muted">${esc(u.subscription?.status||"—")} — ينتهي: ${
          u.subscription?.expires_at ? esc(new Date(u.subscription.expires_at).toLocaleString("ar")) : "—"}</div></div>
        <button class="btn sm ${u.bannedUntil?"gr":"dan"}" onclick="toggleSub('${u.id}',${!!u.bannedUntil})">
        ${u.bannedUntil?"تفعيل":"تعطيل"}</button></div>`).join("");
  }catch(e){ $("subsList").innerHTML='<p class="muted">'+esc(e.message)+"</p>"; }
}
async function toggleSub(id, enable){
  await callFn("set_subscriber_status",{ userId:id, active:enable }).catch(e=>alert(e.message));
  refreshAdmin();
}

async function createKey(){
  try{
    const r = await callFn("create_key",{ tier:$("keyTier").value, durationHours:Number($("keyDur").value) });
    $("newKeyOut").innerHTML = `<div class="keybox">${esc(r.key)}</div>
      <button class="btn sm sec" style="margin-top:8px" onclick="navigator.clipboard.writeText('${esc(r.key)}')">نسخ</button>
      <p class="muted" style="font-size:12px;margin-top:6px">يظهر مرة واحدة فقط — انسخه الآن.</p>`;
    refreshAdmin();
  }catch(e){ alert(e.message); }
}

async function loadKeys(){
  try{
    const { keys } = await callFn("list_keys");
    $("keysList").innerHTML = !keys.length ? '<p class="muted">لا توجد مفاتيح.</p>' :
      keys.map(k=>`<div class="item"><div>
        <span class="badge ${k.active&&!k.redeemed_by?"g":"r"}">${
          !k.active?"ملغى":k.redeemed_by?"مسترد":"متاح"}</span>
        ${esc(k.tier)} — ${k.duration_hours} ساعة
        <div class="muted">${esc(new Date(k.created_at).toLocaleString("ar"))}</div></div>
        ${k.active?`<button class="btn sm dan" onclick="revoke('${k.id}')">إلغاء</button>`:""}</div>`).join("");
  }catch(e){ $("keysList").innerHTML='<p class="muted">'+esc(e.message)+"</p>"; }
}
async function revoke(id){
  if(!confirm("إلغاء هذا المفتاح؟")) return;
  await callFn("revoke_key",{ keyId:id }).catch(e=>alert(e.message));
  refreshAdmin();
}

async function loadLogs(){
  try{
    const { logs } = await callFn("list_logs");
    $("logsList").innerHTML = !logs.length ? '<p class="muted">لا توجد سجلات.</p>' :
      logs.map(l=>`<div class="item"><div>${esc(l.action)}
        <span class="badge ${l.status==="success"?"g":"r"}">${esc(l.status)}</span>
        <div class="muted">${esc(new Date(l.created_at).toLocaleString("ar"))}</div></div></div>`).join("");
  }catch(e){ $("logsList").innerHTML='<p class="muted">'+esc(e.message)+"</p>"; }
}

async function renderSubStatus(){
  const { data } = await client.from("subscriptions").select("*").maybeSingle();
  const s = data;
  const active = s && s.status==="active" && s.expires_at && new Date(s.expires_at) > new Date();
  $("subStatus").innerHTML = `<div class="item"><span>الحالة</span>
    <span class="badge ${active?"g":"r"}">${active?"اشتراك فعّال":"غير مفعّل"}</span></div>
    <div class="item"><span>الانتهاء</span><span>${
      s?.expires_at ? esc(new Date(s.expires_at).toLocaleString("ar")) : "—"}</span></div>`;
}

async function redeem(){
  try{
    const r = await callFn("redeem_key",{ key:$("redeemKey").value.trim() });
    msg("redeemMsg","تم التفعيل. ينتهي اشتراكك في: "+new Date(r.expiresAt).toLocaleString("ar"),"ok");
    $("redeemKey").value=""; renderSubStatus();
  }catch(e){ msg("redeemMsg","فشل التفعيل: "+e.message,"err"); }
}

$("loginPass").addEventListener("keydown", e=>{ if(e.key==="Enter") login(); });
</script>
</body>
</html>
