<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#050905">
<title>LURD | CarX Street Panel</title>
<style>
:root{--bg:#030603;--panel:#091109;--panel2:#101b0d;--green:#a5ff00;--green2:#70ff16;--muted:#aeb8a7;--line:rgba(165,255,0,.34);--glow:0 0 12px rgba(160,255,0,.42),0 0 28px rgba(130,255,0,.13)}
*{box-sizing:border-box}html{scroll-behavior:smooth}
body{margin:0;background:radial-gradient(ellipse at 50% 0%,#17230b 0,#050905 35%,var(--bg) 78%);color:#f3f6ef;font-family:Tahoma,Arial,sans-serif}
button,input{font:inherit}button{cursor:pointer}
.wrap{width:min(100% - 28px,760px);margin:auto}
.topbar{position:sticky;top:0;z-index:5;background:rgba(3,7,3,.91);backdrop-filter:blur(14px);border-bottom:1px solid rgba(165,255,0,.18)}
.nav{min-height:74px;display:flex;align-items:center;justify-content:space-between;gap:10px}
.brand{font-weight:1000;font-size:clamp(22px,5vw,31px);font-style:italic;letter-spacing:-1px;direction:ltr;color:#fff;text-shadow:0 0 14px #8cff00}
.brand span{color:var(--green)}
.nav-actions{display:flex;gap:8px;align-items:center}
.nav-pill,.icon-btn{border:1px solid var(--line);background:#071007;color:#eaffd5;border-radius:12px;padding:10px 13px;box-shadow:var(--glow)}
.icon-btn{font-size:20px;color:var(--green);font-weight:bold}
.hero{text-align:center;padding:36px 0 26px}
.status{display:inline-flex;align-items:center;gap:10px;border:1px solid var(--green);border-radius:30px;padding:9px 20px;color:#caff8b;letter-spacing:2px;font:bold 13px monospace;box-shadow:var(--glow);direction:ltr}
.dot{width:9px;height:9px;border-radius:50%;background:var(--green);box-shadow:0 0 12px var(--green)}
h1{font-size:clamp(43px,11vw,76px);line-height:1;margin:30px 0 10px;font-weight:1000;font-style:italic;letter-spacing:-3px;direction:ltr;text-shadow:0 0 20px #80ff0038}
h1 span{color:var(--green)}
.subtitle{font-size:clamp(16px,4vw,22px);font-weight:bold;font-style:italic;direction:ltr}
.description{max-width:540px;margin:34px auto;color:#aeb8a7;line-height:1.9;font-size:15px}
.stats{display:grid;grid-template-columns:repeat(3,1fr);max-width:530px;margin:30px auto}
.stat{padding:8px;border-left:1px solid #53604b}.stat:last-child{border:0}
.stat b{display:block;font-size:38px;line-height:1.3;color:white}.stat .symbol{font-size:29px;color:var(--green);text-shadow:var(--glow)}
.stat small{color:#d6dfcf}
.actions{display:flex;gap:14px;justify-content:center;flex-wrap:wrap;margin:28px 0}
.btn{border:1px solid var(--line);border-radius:15px;padding:15px 24px;min-width:190px;background:#071007;color:#f5ffe9;font-weight:bold;box-shadow:var(--glow);transition:.2s}
.btn:hover,.tile:hover{transform:translateY(-2px);border-color:var(--green)}
.btn.primary{background:linear-gradient(135deg,#baff21,#72e900);color:#071000;border:0;font-size:18px}
.section{margin:48px 0}
.section-head{display:flex;align-items:center;gap:10px;color:var(--green);font:bold 14px monospace;letter-spacing:2px;direction:ltr}
.section h2{margin:12px 0 20px;font-size:clamp(23px,6vw,32px)}
.section h2 span{color:var(--green)}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}
.tile,.panel{background:linear-gradient(145deg,rgba(17,29,14,.95),rgba(5,11,5,.98));border:1px solid rgba(165,255,0,.2);border-radius:20px;box-shadow:inset 0 0 22px rgba(165,255,0,.035),0 8px 24px #0008}
.tile{padding:22px 14px;text-align:center;min-height:155px;transition:.2s}
.tile .ico{font-size:32px;color:var(--green);text-shadow:var(--glow);margin-bottom:10px}
.tile strong{display:block;font-size:17px;margin-bottom:8px}
.tile p{margin:0;color:#aeb8a7;font-size:14px;line-height:1.7}
.panel{padding:20px;margin:18px 0}
.panel-title{display:flex;justify-content:space-between;align-items:center;margin-bottom:17px;font-weight:bold;font-size:19px}
.panel-title span{color:var(--green)}
.tools{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.tool{display:flex;align-items:center;gap:11px;text-align:right;padding:13px 11px;border-radius:14px;background:#080e08;border:1px solid rgba(165,255,0,.16);color:#f4f8ef;min-height:72px}
.tool .tool-ico{font-size:23px;color:var(--green);min-width:28px;text-align:center}
.tool small{display:block;color:#9ca995;font-size:11px;margin-top:5px}
.tool:active{transform:scale(.98)}
.account-tools .tool{min-height:68px}
.terminal{background:#050a05;border:1px solid rgba(165,255,0,.32);border-radius:16px;padding:14px;box-shadow:var(--glow);font:12px monospace;color:#8eea55;direction:ltr;text-align:left;min-height:160px}
.terminal-top{color:#a6b49c;margin-bottom:14px}
.terminal-line{white-space:pre-wrap;line-height:1.8}
.cursor{display:inline-block;width:8px;height:14px;background:var(--green);vertical-align:middle;animation:blink 1s steps(2) infinite}
@keyframes blink{50%{opacity:0}}
.footer{margin:50px 0 22px;padding:25px 12px;text-align:center;border:1px solid var(--line);border-radius:20px;background:linear-gradient(145deg,#0d170a,#030603);box-shadow:var(--glow)}
.footer .owner{font-size:22px;font-weight:bold;direction:ltr}.owner span{color:var(--green)}
.telegram{display:inline-block;margin-top:12px;color:#caff8b;text-decoration:none;direction:ltr;font-weight:bold}
.note{color:#899584;font-size:11px;line-height:1.7;margin-top:20px}
.toast{position:fixed;bottom:20px;left:50%;transform:translate(-50%,20px);opacity:0;pointer-events:none;background:#c0ff42;color:#071000;padding:12px 18px;border-radius:12px;font-weight:bold;box-shadow:var(--glow);transition:.25s;z-index:10;max-width:90%;text-align:center}
.toast.show{opacity:1;transform:translate(-50%,0)}
@media(max-width:480px){.wrap{width:min(100% - 22px,760px)}.nav{min-height:64px}.nav-pill{padding:9px}.hero{padding-top:28px}.stats{margin:22px auto}.stat b{font-size:32px}.grid{gap:10px}.tile{padding:18px 10px;min-height:148px}.panel{padding:14px}.tools{gap:8px}.tool{padding:11px 8px;font-size:13px}.tool small{font-size:10px}.btn{min-width:155px;padding:13px 16px}}

.auth-panel{margin:20px 0;padding:20px;border:1px solid rgba(165,255,0,.28);border-radius:18px;background:linear-gradient(145deg,#101b0d,#050a05);box-shadow:var(--glow)}
.auth-panel h3{margin:0 0 9px;font-size:20px}.auth-panel p{color:#aeb8a7;font-size:13px;line-height:1.8;margin:0 0 16px}
.field{display:flex;flex-direction:column;gap:8px;margin:12px 0;text-align:right}
.field label{font-size:13px;color:#cfe9b9}
.field input,.field select{width:100%;padding:13px;border:1px solid rgba(165,255,0,.3);border-radius:11px;background:#030803;color:#f4ffe9;outline:none}
.field input:focus,.field select:focus{border-color:var(--green);box-shadow:var(--glow)}
.auth-actions{display:flex;gap:9px;flex-wrap:wrap;margin-top:13px}
.auth-actions .btn{min-width:130px;flex:1;padding:12px}
.auth-status{padding:11px;border-radius:10px;background:#0a1408;color:#baff72;font-size:13px;line-height:1.7;margin-top:12px;display:none}
.key-list{display:grid;gap:9px;margin-top:15px}
.key-row{padding:12px;border:1px solid rgba(165,255,0,.2);border-radius:12px;background:#050b05;display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.key-value{direction:ltr;text-align:left;font:13px monospace;color:#caff8b;overflow-wrap:anywhere}
.key-meta{font-size:11px;color:#9daa91;margin-top:6px;line-height:1.6}
.key-row button{border:1px solid rgba(165,255,0,.35);background:#0b1608;color:#caff8b;padding:8px 10px;border-radius:9px}
.hidden{display:none!important}


.auth-panel{margin:20px auto;padding:clamp(22px,5vw,38px);max-width:650px;border:1px solid rgba(165,255,0,.36);border-radius:25px;background:radial-gradient(ellipse at 50% 0%,rgba(74,122,16,.16),transparent 55%),linear-gradient(145deg,#0d160b,#030703);box-shadow:0 0 20px rgba(165,255,0,.12),inset 0 0 28px rgba(165,255,0,.035)}
.auth-badge{display:inline-block;padding:10px 16px;border:1px solid var(--green);border-radius:9px;color:var(--green);font-weight:bold;box-shadow:var(--glow);margin-bottom:12px}
.auth-badge.cyan{color:#22eaff;border-color:#22eaff;box-shadow:0 0 14px #22eaff55}
.auth-heading{font-size:clamp(34px,8vw,54px)!important;margin:8px 0 4px!important}
.auth-subtitle{font-size:17px!important;font-weight:bold;color:#c5cec0!important;margin:8px 0 32px!important}
.auth-panel .field{margin:22px 0}
.auth-panel .field label{font-size:15px;font-weight:bold}
.auth-panel .field input,.auth-panel .field select{min-height:62px;border:2px solid rgba(165,255,0,.5);border-radius:15px;background:#020602;font-size:17px;padding:14px 17px;letter-spacing:.5px}
.auth-panel .field input:focus{border-color:var(--green);box-shadow:0 0 18px #a5ff0055}
.auth-submit{width:100%;min-height:68px;font-size:23px;margin-top:10px}
.auth-divider{height:1px;background:linear-gradient(90deg,transparent,rgba(165,255,0,.35),transparent);margin:34px 0 22px}
.switch-link{display:block;margin:0 0 0 auto;border:0;background:none;color:#21e9f3;text-decoration:underline;text-underline-offset:6px;font-size:17px;font-weight:bold;padding:8px 0}
.auth-status{padding:13px;border-radius:11px;background:#0a1408;color:#caff8b;font-size:14px;line-height:1.8;margin-top:15px;display:none;overflow-wrap:anywhere}
.key-list{display:grid;gap:9px;margin-top:17px}
.key-row{padding:12px;border:1px solid rgba(165,255,0,.2);border-radius:12px;background:#050b05;display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.key-value{direction:ltr;text-align:left;font:13px monospace;color:#caff8b;overflow-wrap:anywhere}
.key-meta{font-size:11px;color:#9daa91;margin-top:6px;line-height:1.6}
.key-row button{border:1px solid rgba(165,255,0,.35);background:#0b1608;color:#caff8b;padding:8px 10px;border-radius:9px}


.lang-select{max-width:112px;padding:9px 8px!important;font-weight:bold}
.member-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px;direction:ltr}
.member-tool{min-height:112px;padding:15px 10px;border:1px solid rgba(165,255,0,.28);border-radius:15px;background:linear-gradient(145deg,#101c0d,#050a05);color:#f3f8ed;box-shadow:inset 0 0 18px #a5ff0008;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:9px;text-align:center;transition:.18s}
.member-tool:hover{border-color:var(--green);box-shadow:var(--glow);transform:translateY(-2px)}
.member-tool .tool-icon{font-size:25px;color:var(--green);text-shadow:var(--glow)}
.member-tool strong{font-size:13px;line-height:1.45}
.feature-modal{position:fixed;inset:0;z-index:20;background:#000c;display:flex;align-items:center;justify-content:center;padding:18px}
.feature-modal.hidden{display:none}
.feature-dialog{position:relative;width:min(100%,480px);max-height:88vh;overflow:auto;padding:24px;border:1px solid var(--green);border-radius:20px;background:linear-gradient(145deg,#101b0d,#030703);box-shadow:0 0 28px #a5ff0044}
.feature-dialog h3{font-size:25px;margin:6px 0 20px}
.modal-close{position:absolute;top:12px;left:14px;border:0;background:transparent;color:var(--green);font-size:30px}
.feature-dialog .field{margin:15px 0}
.feature-dialog .field input,.feature-dialog .field select{min-height:52px;border:1px solid var(--line);border-radius:11px;background:#020602;color:white;padding:12px;width:100%}
.feature-dialog .choice-row{display:flex;gap:9px;flex-wrap:wrap}
.choice-row label{display:flex;align-items:center;gap:6px;border:1px solid var(--line);padding:10px;border-radius:10px;font-size:13px}
.demo-note{color:#8f9a87;font-size:11px;line-height:1.7;margin-top:18px}
@media(min-width:620px){.member-grid{grid-template-columns:repeat(4,minmax(0,1fr))}}


.developer-nav,.developer-button{display:inline-flex;align-items:center;justify-content:center;text-decoration:none}
.developer-nav{font-size:20px}
.developer-button{border-color:rgba(165,255,0,.5)}
.hero .description{font-size:clamp(17px,4.3vw,22px);font-weight:800;color:#e9f5df;line-height:1.8;max-width:650px}
.hero .status{letter-spacing:1px}
.member-grid{grid-template-columns:repeat(2,minmax(0,1fr));direction:rtl}
@media(min-width:700px){.member-grid{grid-template-columns:repeat(4,minmax(0,1fr))}}
[dir="ltr"] .field{text-align:left}
[dir="ltr"] .switch-link{margin-left:auto;margin-right:0}
[dir="ltr"] .member-grid{direction:ltr}
#key-system{scroll-margin-top:90px}


/* LURD V5 visual refinement */
:root{--green:#b5ff35;--green2:#80edff;--line:rgba(181,255,53,.34);--glow:0 12px 28px rgba(0,0,0,.48),0 0 22px rgba(160,255,40,.13)}
body{background:radial-gradient(ellipse at 50% -8%,#263b19 0,#080e08 38%,#020402 82%)}
.topbar{background:rgba(3,7,4,.88);border-bottom:1px solid rgba(181,255,53,.24)}
.brand{text-shadow:0 4px 0 #26391a,0 0 22px #8cff36}
.hero{padding-top:40px}
.carx-showcase{position:relative;overflow:hidden;margin:28px auto 12px;max-width:690px;border-radius:26px;border:1px solid rgba(181,255,53,.42);box-shadow:0 22px 45px #000b,0 0 28px #a5ff0025;transform:perspective(900px) rotateX(1deg)}
.carx-showcase:after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,transparent 52%,rgba(0,0,0,.78));pointer-events:none}
.carx-showcase img{display:block;width:100%;aspect-ratio:16/8;object-fit:cover}
.showcase-credit{position:absolute;z-index:1;bottom:17px;left:20px;display:flex;flex-direction:column;align-items:flex-start;gap:4px;direction:ltr;text-shadow:0 2px 8px #000}
.showcase-credit strong{font-size:clamp(23px,5vw,34px);letter-spacing:3px;color:#d9ffad}
.showcase-credit span{font-size:16px;font-weight:800;color:#fff}
.grid{gap:17px}
.tile{position:relative;overflow:hidden;min-height:170px;padding:25px 16px;border:1px solid rgba(181,255,53,.25);border-radius:23px;background:linear-gradient(145deg,#1b2b16 0%,#0b140a 48%,#050905 100%);box-shadow:inset 1px 1px 0 #ffffff16,inset -5px -7px 18px #0009,0 13px 0 #030603,0 20px 30px #0009;transform:translateY(-3px);transition:transform .22s,border-color .22s,box-shadow .22s}
.tile:before{content:"";position:absolute;inset:0;background:linear-gradient(125deg,#ffffff0d,transparent 42%);pointer-events:none}
.tile:hover{transform:translateY(-7px);box-shadow:inset 1px 1px 0 #ffffff20,0 18px 0 #030603,0 27px 36px #000b,0 0 24px #a5ff0030}
.tile .ico{font-size:35px;color:#c4ff6b;text-shadow:0 3px 0 #34531a,0 0 18px #a5ff0080}
.tile strong{font-size:18px}
.member-tool{position:relative;overflow:hidden;min-height:126px;border-radius:20px;border:1px solid #b5ff354d;background:linear-gradient(145deg,#23351c,#0d180b 55%,#050905);box-shadow:inset 1px 1px 0 #ffffff18,inset -5px -7px 15px #0009,0 8px 0 #030603,0 15px 22px #0009;transform:translateY(-2px);transition:.2s}
.member-tool:before{content:"";position:absolute;inset:0;background:linear-gradient(130deg,#ffffff12,transparent 50%);pointer-events:none}
.member-tool:hover{transform:translateY(-6px);box-shadow:inset 1px 1px 0 #ffffff20,0 12px 0 #030603,0 20px 28px #000b,0 0 22px #a5ff0033}
.member-tool .tool-icon{font-size:29px;color:#c8ff7a;text-shadow:0 3px 0 #35521c,0 0 18px #a5ff0080}
.auth-panel,.panel,.feature-dialog{background:linear-gradient(145deg,#172515,#080e07 58%,#030603);border:1px solid rgba(181,255,53,.32);box-shadow:inset 1px 1px 0 #ffffff12,0 18px 38px #000a,0 0 24px #a5ff0014}
.btn{box-shadow:inset 0 1px 0 #ffffff20,0 7px 0 #030603,0 12px 20px #0008;transition:.2s}
.btn:active{transform:translateY(4px);box-shadow:0 2px 0 #030603}
.home-return{display:block;position:sticky;top:78px;z-index:4;margin:0 0 18px auto;padding:12px 18px;border:1px solid #b5ff3570;border-radius:14px;background:linear-gradient(145deg,#263b1c,#0a1308);color:#eaffd5;font-weight:800;box-shadow:inset 0 1px #ffffff20,0 6px 0 #020402,0 12px 20px #0009}
.home-return:active{transform:translateY(3px);box-shadow:0 2px 0 #020402}
.footer{background:linear-gradient(145deg,#172515,#050905);box-shadow:inset 1px 1px 0 #ffffff14,0 15px 0 #020402,0 22px 32px #000a,0 0 25px #a5ff0028}
@media(max-width:480px){.carx-showcase{border-radius:19px;margin-top:23px}.showcase-credit{bottom:12px;left:14px}.showcase-credit span{font-size:14px}.tile{min-height:160px}.home-return{top:68px}}


/* Premium treatment limited to the two requested feature cards */
.tile.premium-feature{
  background:
    radial-gradient(ellipse at 50% 0%,rgba(112,151,190,.17),transparent 58%),
    linear-gradient(150deg,#202a35 0%,#111923 52%,#090e14 100%);
  border:1px solid rgba(174,198,220,.28);
  border-radius:25px;
  box-shadow:inset 0 1px 0 rgba(255,255,255,.13),
             inset 0 -18px 30px rgba(0,0,0,.28),
             0 13px 0 #070b10,0 22px 34px rgba(0,0,0,.58);
}
.tile.premium-feature:before{
  background:linear-gradient(125deg,rgba(255,255,255,.10),transparent 43%);
}
.tile.premium-feature .premium-icon{
  width:58px;height:58px;margin:0 auto 13px;
  display:grid;place-items:center;
  color:#c8d8e8;
  filter:drop-shadow(0 4px 8px rgba(103,153,204,.28));
}
.tile.premium-feature .premium-icon svg{
  width:48px;height:48px;fill:none;
  stroke:currentColor;stroke-width:1.8;
  stroke-linecap:round;stroke-linejoin:round;
}
.tile.premium-feature strong{color:#f0f3f7}
.tile.premium-feature p{color:#aebdcb}
.tile.premium-feature:hover{
  border-color:rgba(190,215,238,.52);
  box-shadow:inset 0 1px 0 rgba(255,255,255,.17),
             0 18px 0 #070b10,0 28px 38px rgba(0,0,0,.62),
             0 0 24px rgba(128,170,210,.12);
}

</style>
<style>
/* V9 refined 3D stats */
.stats{align-items:end;gap:8px}
.stat{border-left:1px solid rgba(181,255,53,.22);min-height:112px;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;gap:8px}
.stat:first-child{border-left:0}.stat small{font-weight:800;letter-spacing:.15px;text-align:center;line-height:1.35}
.tool-badge{width:92px;height:62px;position:relative;display:flex;align-items:center;justify-content:center;gap:2px;border-radius:18px;transform:perspective(260px) rotateX(10deg) rotateZ(-2deg);background:linear-gradient(155deg,#eaffbd 0%,#9ad642 13%,#416c18 48%,#142508 100%);border:2px solid #d1ff78;box-shadow:inset 0 3px 2px #ffffffbb,inset 0 -9px 13px #071000,0 5px 0 #17270d,0 10px 17px #000b,0 0 20px #a5ff0050}
.tool-badge:before{content:"";position:absolute;inset:5px;border-radius:12px;border:1px solid #efffc477;box-shadow:inset 0 0 8px #07100099}
.tool-badge:after{content:"";position:absolute;width:35px;height:9px;top:7px;left:11px;border-radius:50%;background:#ffffff66;filter:blur(4px);transform:rotate(-12deg)}
.tool-badge-plus,.tool-badge strong{position:relative;z-index:1;color:#f5ffdf;text-shadow:0 3px 0 #20390c,0 0 10px #d4ff8a;font-weight:1000;line-height:1}.tool-badge-plus{font-size:27px}.tool-badge strong{font-size:38px;letter-spacing:-2px}.tool-badge i{position:absolute;right:10px;bottom:9px;width:7px;height:7px;border-radius:50%;background:#e6ffb2;box-shadow:0 0 8px #e6ffb2}
.level-medal{width:78px;height:78px;position:relative;display:flex;flex-direction:column;align-items:center;justify-content:center;border-radius:50%;color:#fff;transform:perspective(250px) rotateX(7deg);background:radial-gradient(circle at 32% 24%,#f8fff0 0 5%,#c9ff66 6% 13%,#6ca826 34%,#233d12 67%,#0b1307 100%);border:3px solid #caff72;box-shadow:inset 0 3px 3px #fff9,inset 0 -8px 12px #0009,0 5px 0 #17270d,0 9px 16px #000b,0 0 18px #a5ff0055}
.level-medal:after{content:"";position:absolute;inset:7px;border-radius:50%;border:1px solid #eaffb0aa;box-shadow:inset 0 0 7px #0b1906}.level-medal span,.level-medal strong{position:relative;z-index:1;line-height:1;text-shadow:0 2px 2px #102006}.level-medal span{font-size:10px;letter-spacing:1.5px;color:#efffd4}.level-medal strong{font-size:29px;color:#fff}
.coin-pair{height:78px;display:flex;align-items:center;justify-content:center;position:relative;min-width:92px;transform:perspective(250px) rotateX(8deg)}
.coin{width:56px;height:56px;position:relative;border-radius:50%;border:3px solid;box-shadow:inset 0 3px 3px #fff9,inset 0 -8px 12px #0009,0 5px 0 #181818,0 9px 15px #000b}.coin:before{content:"";position:absolute;inset:8px;border-radius:50%;border:2px solid #ffffff88;box-shadow:inset 0 0 0 3px #0002,inset 0 0 8px #0008}.coin:after{content:"";position:absolute;width:27px;height:8px;top:9px;left:11px;border-radius:50%;background:#ffffff99;filter:blur(3px);transform:rotate(-28deg)}
.coin-gold{z-index:2;margin-right:-15px;border-color:#ffe58a;background:radial-gradient(circle at 30% 22%,#fffbd1 0 5%,#ffd85b 18%,#bd7510 56%,#513007 100%)}.coin-silver{border-color:#dce9f2;background:radial-gradient(circle at 30% 22%,#fff 0 5%,#dce8f2 18%,#7c8d9b 57%,#2a343d 100%)}
@media(max-width:480px){.stat{min-height:102px}.tool-badge{width:82px;height:57px}.tool-badge strong{font-size:33px}.level-medal{width:68px;height:68px}.coin{width:48px;height:48px}.coin-pair{min-width:80px}.stat small{font-size:10px}}
</style>
<style>

/* V10 refined hero controls and premium section divider */
.actions{gap:16px;margin-top:32px}
.actions .btn{min-width:206px;min-height:62px;display:inline-flex;align-items:center;justify-content:center;gap:11px;position:relative;overflow:hidden;letter-spacing:.15px}
.btn-icon{width:31px;height:31px;display:grid;place-items:center;flex:0 0 31px;border-radius:10px}
.btn-icon svg{width:24px;height:24px;fill:none;stroke:currentColor;stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round}
.developer-button{background:linear-gradient(145deg,#1d3220,#0b160b 58%,#050905)!important;border-color:#b5ff3570!important;color:#eaffd5!important;box-shadow:inset 0 1px 0 #ffffff24,0 6px 0 #020402,0 14px 24px #0009!important}
.developer-button .developer-icon{color:#bfff63;background:linear-gradient(145deg,#304e25,#0b180a);border:1px solid #b5ff3566;box-shadow:inset 0 1px #ffffff28,0 0 13px #a5ff0033}
.developer-button .btn-arrow{font-size:20px;color:#bfff63;margin-right:1px;line-height:1}
.start-button{background:linear-gradient(145deg,#d8ff73 0%,#a5ee2e 32%,#63b91e 70%,#3b7616 100%)!important;color:#071000!important;border:1px solid #ddff9b!important;box-shadow:inset 0 2px 0 #ffffffaa,inset 0 -8px 12px #316b0d,0 7px 0 #23480e,0 15px 25px #000a,0 0 22px #a5ff0055!important}
.start-button .play-icon{color:#f4ffd9;background:linear-gradient(145deg,#315d13,#17340a);border:1px solid #d9ff89;box-shadow:inset 0 1px #ffffff44,0 0 12px #173008}
.start-button .play-icon svg{fill:none;stroke:#efffcf}
.start-button:hover,.developer-button:hover{transform:translateY(-4px)!important}
.start-button:active,.developer-button:active{transform:translateY(3px)!important}
.premium-section-head{position:relative;display:flex;align-items:center;gap:10px;width:100%;padding:0 0 15px;color:#cfff79;font-size:12px;letter-spacing:3px;font-weight:1000;text-shadow:0 0 12px #a5ff0070}
.premium-section-head:after{content:"";position:absolute;right:0;bottom:0;width:100%;height:2px;background:linear-gradient(90deg,transparent 0%,#263c18 12%,#b5ff35 50%,#263c18 88%,transparent 100%);box-shadow:0 0 10px #a5ff0055}
.premium-section-head i{height:7px;width:7px;border-radius:50%;background:#e2ff9e;box-shadow:0 0 0 4px #a5ff0018,0 0 14px #caff72;transform:translateY(0)}
.section-glyph{font-size:18px;color:#e4ffad;text-shadow:0 0 14px #b5ff35;line-height:1}
.power-title{position:relative;margin:20px 0 24px!important;font-size:clamp(26px,7vw,38px)!important;letter-spacing:-.8px;text-shadow:0 3px 0 #17280d,0 0 18px #a5ff0028}
.power-title span{color:#caff72;background:linear-gradient(110deg,#eaffbf,#a5ff35 55%,#6ac51e);-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent;filter:drop-shadow(0 2px 0 #264512)}
@media(max-width:480px){.actions .btn{min-width:160px;min-height:57px;padding:12px 14px}.premium-section-head{font-size:10px;letter-spacing:2px}.power-title{margin-top:17px!important}}
</style>
<style>

/* V11 clarity pass: restrained CTA, stronger type, currency infinity and footer identity */
.start-button{background:linear-gradient(145deg,#8fca32 0%,#5c8f20 52%,#345714 100%)!important;color:#f7ffe9!important;border:1px solid #b9e866!important;box-shadow:inset 0 1px 0 #efffcf66,inset 0 -6px 10px #1d390d,0 5px 0 #1b350d,0 10px 17px #0009!important;text-shadow:0 1px 2px #173008}
.start-button .play-icon{color:#efffcf;background:linear-gradient(145deg,#426e19,#203a0e);border-color:#bde875;box-shadow:inset 0 1px #ffffff33,0 0 7px #94c94a55}
.start-button:hover{filter:brightness(1.08)}
.power-title{font-family:"Trebuchet MS",Tahoma,Arial,sans-serif;font-weight:1000!important;letter-spacing:-.3px!important;color:#f3f8ed!important;text-shadow:0 2px 0 #15250c,0 0 14px #a5ff0020!important}
.power-title span{color:#d9ff9a;background:none;-webkit-text-fill-color:#d9ff9a;filter:none;text-shadow:0 2px 0 #31521a,0 0 12px #a5ff0038}
.resource-infinity{display:block;height:17px;margin-top:-3px;color:#d8ff91;font:bold 23px Georgia,serif;line-height:.75;text-shadow:0 0 9px #a5ff0066}
.stat-currency{gap:6px}
.footer .owner{display:flex;align-items:baseline;justify-content:center;gap:7px;direction:ltr;font-family:"Trebuchet MS",Tahoma,Arial,sans-serif;font-size:clamp(21px,5vw,28px);font-weight:900;letter-spacing:.2px;color:#f1f5eb;text-shadow:0 2px 0 #17250f,0 0 12px #ffffff12}
.footer .owner:before{content:"✦";font-size:14px;color:#baff62;text-shadow:0 0 12px #baff62;transform:translateY(-2px)}
.footer .owner span{font-weight:1000;color:#caff72;letter-spacing:2px;text-shadow:0 2px 0 #365b18,0 0 14px #a5ff0050}
.footer .telegram{position:relative;margin-top:17px;padding:10px 18px;border:1px solid #a5ff0050;border-radius:999px;background:linear-gradient(145deg,#142410,#071007);box-shadow:inset 0 1px #ffffff14,0 5px 0 #020402,0 9px 18px #0008;color:#d8ff9a;font-family:"Trebuchet MS",Tahoma,Arial,sans-serif;font-size:15px;letter-spacing:.4px;text-shadow:0 1px 0 #142208}
.footer .telegram:before{content:"➤";display:inline-block;margin-right:8px;color:#baff62;font-size:13px;transform:rotate(-12deg)}
.footer .telegram:hover{border-color:#caff72;transform:translateY(-2px)}
.footer .note{font-family:"Trebuchet MS",Tahoma,Arial,sans-serif;color:#899b86;letter-spacing:.2px}
@media(max-width:480px){.footer .owner{font-size:20px}.footer .telegram{font-size:13px;padding:9px 14px}.resource-infinity{font-size:21px}}
</style>
<style>

/* V12 balanced palette: charcoal, silver and restrained mint instead of full neon green */
:root{--green:#d4eadb;--green2:#8fd9e6;--line:rgba(190,220,207,.25);--glow:0 10px 25px rgba(0,0,0,.55),0 0 14px rgba(143,217,230,.12)}
body{background:radial-gradient(ellipse at 50% -8%,#26332c 0,#0d1411 34%,#030504 82%);color:#f1f5f1}
.topbar{background:rgba(3,7,6,.93);border-bottom-color:rgba(166,215,201,.2)}
.brand{text-shadow:0 3px 0 #1a2820,0 0 16px #9bd9c666}.brand span,h1 span{color:#c8e6d1}
.status{border-color:#9bd9c6;color:#dff5e6;box-shadow:0 0 13px #8fd9e622}.dot{background:#a9e6bf;box-shadow:0 0 10px #a9e6bf}
.hero .description{font-family:Georgia,"Times New Roman",Tahoma,serif;font-size:clamp(18px,4.5vw,24px);font-weight:900;letter-spacing:.1px;color:#edf5ef;line-height:1.9;text-shadow:0 2px 0 #101b14,0 0 14px #d5f5df20;max-width:680px;padding:15px 20px;border:1px solid rgba(185,222,201,.16);border-radius:18px;background:linear-gradient(145deg,rgba(36,52,43,.48),rgba(7,12,9,.18));box-shadow:inset 0 1px #ffffff12,0 10px 22px #0004}
.stat .symbol,.section h2 span,.tile .ico,.member-tool .tool-icon{color:#b8e3c5;text-shadow:0 0 13px #9bd9c655}
.tile,.panel,.auth-panel,.feature-dialog{border-color:rgba(176,210,193,.21);background:linear-gradient(145deg,rgba(25,38,31,.96),rgba(7,12,9,.99));box-shadow:inset 0 0 20px rgba(174,220,195,.035),0 14px 30px #0009}
.tile:hover,.member-tool:hover{border-color:#b8e3c5;box-shadow:inset 1px 1px 0 #ffffff1c,0 14px 0 #030504,0 24px 32px #000b,0 0 20px #a5d9bb25}
.auth-badge,.switch-link{color:#aee1ef}.auth-badge{border-color:#91cdd6;box-shadow:0 0 12px #8fd9e633}
.auth-panel .field input,.auth-panel .field select{border-color:rgba(158,210,194,.36)}
.btn.primary{background:linear-gradient(145deg,#b9e1c4,#6fa886 58%,#426653);color:#07100a;border-color:#c8ecd2;box-shadow:inset 0 1px #ffffff66,0 6px 0 #1d3024,0 12px 20px #0009}
.premium-section-head{color:#c3e7cf;text-shadow:0 0 10px #9bd9c655}.premium-section-head:after{background:linear-gradient(90deg,transparent,#58766a 22%,#c4ead3 50%,#58766a 78%,transparent);box-shadow:0 0 9px #9bd9c644}.premium-section-head i{background:#d3f5df;box-shadow:0 0 0 4px #9bd9c622,0 0 12px #c4ead3}
.power-title span{color:#d9eee0;-webkit-text-fill-color:#d9eee0;text-shadow:0 2px 0 #294535,0 0 10px #bdebd055}
.tool-badge{border-color:#b8df86;box-shadow:inset 0 3px 2px #ffffffaa,inset 0 -9px 13px #071000,0 5px 0 #17270d,0 10px 17px #000b,0 0 13px #9dcf6240}
.coin-gold{box-shadow:inset 0 3px 3px #fff,inset 0 -8px 12px #0009,0 5px 0 #181818,0 9px 15px #000b,0 0 18px #ffd45b99,0 0 34px #f5b52d44}
.coin-silver{box-shadow:inset 0 3px 3px #fff,inset 0 -8px 12px #0009,0 5px 0 #181818,0 9px 15px #000b,0 0 18px #e4f5ffbb,0 0 34px #a9d8f055}
.coin-gold:after,.coin-silver:after{background:#ffffffdd;filter:blur(2px);box-shadow:0 0 10px #fff8}
.resource-infinity{color:#dfffe9;text-shadow:0 0 10px #d3f5dfaa}
.footer{border-color:rgba(178,216,194,.3);background:linear-gradient(145deg,#17231c,#050806);box-shadow:inset 1px 1px 0 #ffffff14,0 15px 0 #020402,0 22px 32px #000a,0 0 22px #9bd9c625}.footer .owner span{color:#d1f1d9;text-shadow:0 2px 0 #314d38,0 0 12px #bce8ca55}.footer .telegram{border-color:#9bd9c655;color:#d5f3dd}
@media(max-width:480px){.hero .description{padding:13px 14px;font-size:17px}}
</style>
<style>

/* V13 status light and brighter currency medallions */
.status{color:#e2f8ff;border-color:#79d1d2;background:linear-gradient(145deg,rgba(18,43,43,.78),rgba(5,15,14,.84));box-shadow:inset 0 1px #ffffff18,0 0 10px #68d6d044,0 0 24px #62b6a522;text-shadow:0 1px 2px #071516}
.status>span{color:#def8ff;font-weight:1000;letter-spacing:1.2px;text-shadow:0 0 8px #7ee6e888}
.status .dot{width:11px;height:11px;flex:0 0 11px;background:#b9ffb0;border:2px solid #e8ffe6;box-shadow:0 0 0 3px #9be7ff22,0 0 8px #b9ffb0,0 0 17px #7ee6e8,0 0 28px #7ee6e855;animation:statusPulse 1.8s ease-in-out infinite}
@keyframes statusPulse{0%,100%{transform:scale(.92);filter:brightness(.95)}50%{transform:scale(1.12);filter:brightness(1.35)}}
.coin-pair:before{content:"";position:absolute;width:86px;height:56px;border-radius:50%;background:radial-gradient(ellipse,#ffeaa055 0%,#bfeaff35 40%,transparent 73%);filter:blur(7px);opacity:.9}
.coin{filter:brightness(1.2) saturate(1.15)}
.coin-gold{border-color:#fff0a6;box-shadow:inset 0 3px 4px #fff,inset 0 -8px 12px #0007,0 5px 0 #181818,0 9px 15px #000b,0 0 12px #ffe28a,0 0 25px #ffc94fbb,0 0 42px #f5b52d66}
.coin-silver{border-color:#f3fbff;box-shadow:inset 0 3px 4px #fff,inset 0 -8px 12px #0007,0 5px 0 #181818,0 9px 15px #000b,0 0 12px #ffffff,0 0 25px #c8edffcc,0 0 42px #a9d8f088}
.coin:before{border-color:#ffffffbb;box-shadow:inset 0 0 0 3px #0001,inset 0 0 9px #0007,0 0 6px #ffffff55}
.coin:after{background:#ffffffee;filter:blur(2px);box-shadow:0 0 11px #fff9}
</style>
<style>

/* V14 green status accent and graphite +20 badge */
.status .dot{background:#caff72;border-color:#f0ffd0;box-shadow:0 0 0 3px #a5ff0022,0 0 8px #caff72,0 0 17px #83d52f,0 0 28px #65ad2855}
.tool-badge{width:98px;height:62px;border-radius:15px 27px 15px 27px;transform:perspective(280px) rotateX(10deg) rotateZ(-2deg);background:linear-gradient(150deg,#f1f7f0 0%,#9eada4 15%,#4c5a52 48%,#1b2520 78%,#0b100d 100%);border:2px solid #b7d3bf;box-shadow:inset 0 3px 2px #ffffffcc,inset 0 -9px 13px #050806,0 5px 0 #101812,0 10px 17px #000b,0 0 16px #9bca9c44}
.tool-badge:before{content:"";position:absolute;inset:5px;border-radius:10px 21px 10px 21px;border:1px solid #e8fff080;box-shadow:inset 0 0 8px #07100a99}
.tool-badge:after{content:"";position:absolute;width:40px;height:8px;top:7px;left:13px;border-radius:50%;background:#ffffff88;filter:blur(4px);transform:rotate(-12deg)}
.tool-badge-plus,.tool-badge strong{color:#f3fff5;text-shadow:0 3px 0 #17241b,0 0 9px #d5ffe0;font-weight:1000}
.tool-badge-plus{font-size:28px}.tool-badge strong{font-size:38px;letter-spacing:-2px}.tool-badge i{background:#caff72;box-shadow:0 0 8px #baff62}
@media(max-width:480px){.tool-badge{width:86px;height:57px}.tool-badge strong{font-size:33px}}
</style>
<style>

/* V15 registration gateway title */
.registration-gateway{position:relative;margin:16px 0 25px!important;padding:17px 21px 18px!important;border:1px solid rgba(155,214,222,.4);border-radius:18px;background:linear-gradient(145deg,rgba(28,57,57,.76),rgba(7,18,18,.92));color:#dffbff!important;font-family:"Trebuchet MS",Tahoma,Arial,sans-serif;font-size:clamp(28px,7vw,40px)!important;font-weight:1000!important;letter-spacing:.2px;text-shadow:0 2px 0 #102b2b,0 0 16px #8eeaf055;box-shadow:inset 0 1px #ffffff20,inset 0 -10px 18px #020908,0 8px 0 #04100e,0 15px 25px #0009}
.registration-gateway:before{content:"";display:inline-block;width:9px;height:9px;margin-left:10px;vertical-align:middle;border-radius:50%;background:#caff72;box-shadow:0 0 0 4px #b8f46f1c,0 0 12px #baff62}
.registration-gateway:after{content:"";position:absolute;right:18px;left:18px;bottom:7px;height:1px;background:linear-gradient(90deg,transparent,#9be7dfaa,transparent);box-shadow:0 0 8px #8eeaf044}
@media(max-width:480px){.registration-gateway{padding:14px 16px 16px!important;font-size:26px!important}.registration-gateway:before{width:7px;height:7px;margin-left:7px}}
</style>
<style>

/* V17 hero description redesign */
.hero .description{position:relative;display:block;margin:30px auto 34px;padding:17px 25px 18px;max-width:700px;border:1px solid rgba(160,222,226,.42);border-radius:15px 34px 15px 34px;background:linear-gradient(105deg,rgba(19,41,42,.9),rgba(11,24,27,.72) 52%,rgba(25,43,36,.82));color:#e8fbff;font-family:"Trebuchet MS",Tahoma,Arial,sans-serif;font-size:clamp(17px,4.4vw,23px);font-weight:1000;line-height:1.85;letter-spacing:.1px;text-shadow:0 2px 0 #0a2022,0 0 13px #a9eff044;box-shadow:inset 0 1px #ffffff2b,inset 0 -8px 15px #03090a,0 6px 0 #071313,0 13px 24px #0008,0 0 18px #8bdfe533}
.hero .description:before{content:"";position:absolute;top:-2px;right:14%;left:14%;height:2px;border-radius:99px;background:linear-gradient(90deg,transparent,#b9f5dc,#8edfe9,transparent);box-shadow:0 0 10px #9cebdc88}
.hero .description:after{content:"✦";position:absolute;top:50%;right:13px;transform:translateY(-50%);font-size:13px;color:#caff72;text-shadow:0 0 11px #baff62}
@media(max-width:480px){.hero .description{margin-top:25px;padding:14px 22px 15px;border-radius:13px 26px 13px 26px;font-size:16px}.hero .description:after{right:8px;font-size:11px}}
</style>
<style>

/* V19 premium xVIP status typography */
.status{padding:10px 21px 11px;gap:11px;font-family:"Trebuchet MS",Tahoma,Arial,sans-serif;font-size:14px;font-weight:900;letter-spacing:.5px}
.status>span{display:inline-flex;align-items:center;gap:9px;color:#e6f8ef;font-size:15px;font-weight:900;letter-spacing:.3px;text-shadow:0 1px 2px #071516}
.status .vip-mark{display:inline-block;color:#caff72;font-family:Arial Black,"Trebuchet MS",Tahoma,sans-serif;font-size:1.42em;font-style:italic;font-weight:1000;letter-spacing:1.4px;line-height:.9;text-shadow:0 2px 0 #294a1c,0 0 7px #baff62,0 0 15px #7bc84e88;transform:skewX(-8deg)}
.status .vip-mark:after{content:"";display:block;height:2px;margin-top:4px;border-radius:99px;background:linear-gradient(90deg,transparent,#e4ffb0,transparent);box-shadow:0 0 7px #caff72}
@media(max-width:480px){.status{padding:9px 16px 10px;font-size:12px}.status>span{font-size:13px;gap:7px}.status .vip-mark{font-size:1.38em}}
</style>
<style>

/* V20 clearer READY typography and stronger green status beacon */
.status>span{gap:10px;align-items:center}
.status .ready-copy{display:inline-block;color:#f2fff5;font-family:Georgia,"Times New Roman",Tahoma,serif;font-size:1.08em;font-weight:900;letter-spacing:.1px;line-height:1.1;text-shadow:0 2px 0 #15271d,0 0 8px #e4ffe855}
.status .vip-mark{margin-right:2px}
.status .dot{width:12px;height:12px;flex:0 0 12px;background:#d8ff88;border:2px solid #f3ffd8;box-shadow:0 0 0 3px #a5ff0030,0 0 7px #d8ff88,0 0 15px #b5ff35,0 0 28px #8dff2c,0 0 42px #a5ff0066;animation:greenBeacon 1.45s ease-in-out infinite}
@keyframes greenBeacon{0%,100%{transform:scale(.86);filter:brightness(.95);box-shadow:0 0 0 3px #a5ff0025,0 0 7px #caff72,0 0 16px #9dff37,0 0 28px #6fd51f}50%{transform:scale(1.22);filter:brightness(1.5);box-shadow:0 0 0 5px #a5ff0040,0 0 11px #eaffb0,0 0 24px #b5ff35,0 0 45px #8dff2c,0 0 65px #a5ff0066}}
@media(max-width:480px){.status .ready-copy{font-size:1.04em}.status .dot{width:11px;height:11px;flex-basis:11px}}
</style>
<style>

/* V21 unmistakable READY badge */
.status{gap:12px;padding:11px 20px 12px}
.status>span{gap:8px}
.status .ready-copy{display:inline-block;padding:6px 11px 7px;border:1px solid rgba(214,247,229,.65);border-radius:9px 16px 9px 16px;background:linear-gradient(145deg,rgba(232,255,242,.2),rgba(67,109,87,.22));color:#f5fff8;font-family:Arial Black,"Trebuchet MS",Tahoma,Arial,sans-serif;font-size:clamp(16px,4vw,20px);font-style:italic;font-weight:1000;letter-spacing:.4px;line-height:1;text-shadow:0 2px 0 #173025,0 0 9px #e5fff088;box-shadow:inset 0 1px #ffffff55,inset 0 -4px 8px #06100a,0 3px 0 #102319,0 0 13px #bfead044;transform:skewX(-4deg)}
.status .ready-copy:after{content:"";display:block;width:70%;height:2px;margin:5px auto 0;border-radius:99px;background:linear-gradient(90deg,transparent,#eaffef,transparent);box-shadow:0 0 7px #d8ffe5}
@media(max-width:480px){.status{padding:9px 14px 10px}.status .ready-copy{font-size:15px;padding:5px 8px 6px}.status>span{gap:6px}}
</style>
<style>

/* V22 premium CORE SYSTEM label, star and beacon */
.premium-section-head{position:relative;display:flex;align-items:center;gap:11px;width:100%;min-height:54px;padding:9px 15px 17px;border:1px solid rgba(149,211,211,.25);border-radius:15px 28px 15px 28px;background:linear-gradient(105deg,rgba(16,35,36,.9),rgba(7,16,17,.76) 58%,rgba(28,37,27,.62));color:#e4fbff;font-family:Arial Black,"Trebuchet MS",Tahoma,Arial,sans-serif;font-size:clamp(12px,3vw,15px);font-weight:1000;letter-spacing:3.5px;text-shadow:0 2px 0 #0c2021,0 0 12px #b1eff066;box-shadow:inset 0 1px #ffffff20,inset 0 -8px 13px #020808,0 5px 0 #06100f,0 10px 19px #0008}
.premium-section-head:after{content:"";position:absolute;right:14%;left:14%;bottom:8px;width:auto;height:2px;background:linear-gradient(90deg,transparent,#b9f7d4 35%,#8fe1ee 50%,#b9f7d4 65%,transparent);box-shadow:0 0 11px #a5f0dc99}
.section-glyph{width:31px;height:31px;display:grid;place-items:center;flex:0 0 31px;border:1px solid #baffd177;border-radius:10px 15px 10px 15px;background:linear-gradient(145deg,#314f3c,#102019);color:#e7ffba;font-size:19px;line-height:1;text-shadow:0 0 7px #eaffb0,0 0 15px #baff62;box-shadow:inset 0 1px #ffffff40,0 0 9px #baff6244;animation:starGlow 2.1s ease-in-out infinite}
.premium-section-head i{display:block;width:10px;height:10px;flex:0 0 10px;margin-right:auto;border-radius:50%;background:#ffd86a;border:2px solid #fff0ad;box-shadow:0 0 0 4px #ffd86a25,0 0 8px #ffd86a,0 0 17px #ffb52d,0 0 29px #ffcc5c99;animation:sectionBeacon 1.7s ease-in-out infinite}
@keyframes starGlow{0%,100%{filter:brightness(.95);transform:rotate(-3deg)}50%{filter:brightness(1.35);transform:rotate(3deg)}}
@keyframes sectionBeacon{0%,100%{transform:scale(.82);filter:brightness(.92)}50%{transform:scale(1.22);filter:brightness(1.4)}}
@media(max-width:480px){.premium-section-head{min-height:50px;padding:8px 11px 16px;font-size:10px;letter-spacing:2px}.section-glyph{width:28px;height:28px;flex-basis:28px;font-size:17px}.premium-section-head i{width:9px;height:9px;flex-basis:9px}}
</style>
<style>

/* V23 luminous LURD brand and premium language selector */
.brand{position:relative;color:#eafff0;background:linear-gradient(105deg,#f4fff5 0%,#b9ffcf 24%,#82e6b0 48%,#f4fff5 62%,#9edbb6 85%,#effff5 100%);background-size:240% auto;-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent;animation:brandShine 4.2s linear infinite,brandFloat 2.8s ease-in-out infinite;text-shadow:none;filter:drop-shadow(0 3px 0 #193324) drop-shadow(0 0 9px #a5ffb066)}
.brand span{color:#caff72;-webkit-text-fill-color:#caff72;text-shadow:0 0 10px #baff62;animation:dotPulse 1.8s ease-in-out infinite}
@keyframes brandShine{0%{background-position:180% center}100%{background-position:-80% center}}
@keyframes brandFloat{0%,100%{transform:translateY(0)}50%{transform:translateY(-1px)}}
@keyframes dotPulse{0%,100%{opacity:.85;filter:brightness(.95)}50%{opacity:1;filter:brightness(1.35)}}
.lang-select{appearance:none;min-width:136px;padding:11px 15px 11px 37px!important;border:1px solid rgba(170,222,210,.4)!important;border-radius:15px!important;background-color:rgba(10,25,20,.9)!important;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='14' height='14' viewBox='0 0 24 24' fill='none' stroke='%23caffdf' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='m6 9 6 6 6-6'/%3E%3C/svg%3E")!important;background-repeat:no-repeat!important;background-position:12px center!important;color:#eafff0!important;font-family:"Trebuchet MS",Tahoma,Arial,sans-serif;font-size:14px!important;font-weight:900!important;box-shadow:inset 0 1px #ffffff1c,0 5px 0 #03100b,0 10px 17px #0009,0 0 14px #8fe8c633!important;text-shadow:0 1px 2px #07150e}
.lang-select:hover,.lang-select:focus{border-color:#caffdf!important;box-shadow:inset 0 1px #ffffff2b,0 0 16px #9debc055!important;outline:none}
.lang-select option{background:#0b1711;color:#ecfff2;font-weight:700}
@media(max-width:480px){.lang-select{min-width:118px;padding:10px 12px 10px 34px!important;font-size:13px!important;background-position:10px center!important}}
</style>
<style>

/* V24 unified stat geometry and visual rhythm */
.stats{max-width:560px;gap:4px;align-items:start}
.stat{min-height:132px;padding:4px 8px 6px;border-left:1px solid rgba(181,215,200,.22);display:flex;flex-direction:column;align-items:center;justify-content:flex-start;gap:5px}
.stat:first-child{border-left:0}
.stat-visual{width:96px;height:80px;display:flex;align-items:center;justify-content:center;margin:0 auto}
.stat-visual .tool-badge{width:88px;height:60px;margin:0;transform:perspective(280px) rotateX(10deg) rotateZ(-2deg)}
.stat-visual .level-medal{width:74px;height:74px;margin:0;transform:perspective(250px) rotateX(7deg)}
.stat-visual .coin-pair{width:96px;height:76px;min-width:96px;margin:0;transform:perspective(250px) rotateX(8deg)}
.stat small{min-height:18px;display:block;max-width:118px;color:#d9ebe0;font-size:12px;font-weight:900;line-height:1.35;text-align:center}
.stat-currency{gap:2px}.stat-currency .resource-infinity{height:17px;margin-top:-1px}
@media(max-width:480px){.stats{gap:1px}.stat{padding-left:2px;padding-right:2px;min-height:122px}.stat-visual{width:84px;height:73px}.stat-visual .tool-badge{width:78px;height:55px}.stat-visual .level-medal{width:67px;height:67px}.stat-visual .coin-pair{width:84px;min-width:84px;height:70px}.stat-visual .coin{width:50px;height:50px}.stat small{font-size:10px;max-width:88px}}
</style>
<style>

/* V25 animated power, max and rocket accents */
.stat small{display:flex;align-items:center;justify-content:center;gap:4px;flex-wrap:wrap;min-height:20px}
.power-emoji,.max-emoji,.rocket-emoji{display:inline-block;font-family:"Apple Color Emoji","Segoe UI Emoji",sans-serif;line-height:1;transform-origin:center}
.power-emoji{font-size:1.35em;filter:drop-shadow(0 0 3px #ff9d38) drop-shadow(0 0 8px #ff541f);animation:fireFlicker 1.05s ease-in-out infinite}
.max-emoji{font-size:1.18em;color:#ffe36e;text-shadow:0 0 5px #fff2a6,0 0 11px #ffc52f;animation:boltPulse 1.2s ease-in-out infinite}
.resource-infinity{display:flex;align-items:center;justify-content:center;gap:5px}
.rocket-emoji{font-size:1.12em;filter:drop-shadow(0 0 3px #ffba6b) drop-shadow(0 0 8px #ff7038);animation:rocketLift 1.7s ease-in-out infinite}
@keyframes fireFlicker{0%,100%{transform:translateY(0) scale(.92) rotate(-4deg);filter:drop-shadow(0 0 3px #ffb13b) drop-shadow(0 0 7px #ff5122)}50%{transform:translateY(-2px) scale(1.08) rotate(4deg);filter:drop-shadow(0 0 5px #ffe08a) drop-shadow(0 0 13px #ff5d22)}}
@keyframes boltPulse{0%,100%{transform:scale(.9) rotate(-5deg);filter:brightness(.95)}50%{transform:scale(1.18) rotate(5deg);filter:brightness(1.5)}}
@keyframes rocketLift{0%,100%{transform:translateY(1px) rotate(-5deg) scale(.94)}50%{transform:translateY(-3px) rotate(5deg) scale(1.08)}}
@media(max-width:480px){.power-emoji{font-size:1.25em}.max-emoji,.rocket-emoji{font-size:1.06em}}
</style>
</head>

<body>
<header class="topbar">
  <div class="wrap nav">
    <div class="brand">LURD<span>.</span></div>
    <div class="nav-actions">
      <select class="nav-pill lang-select" aria-label="Language" onchange="setLanguage(this.value)" id="language-select">
        <option value="ar">العربية</option><option value="en">English</option><option value="ku">کوردی</option>
      </select>
      <a class="icon-btn developer-nav" href="https://t.me/S_45C" target="_blank" rel="noopener" data-i18n="developerShort">↗</a>
    </div>
  </div>
</header>

<main class="wrap">
  <section class="hero" id="home-screen">
    <div class="status"><i class="dot"></i><span data-i18n="readyStatus"><strong class="ready-copy">جاهز للعمل</strong> <strong class="vip-mark">xVIP</strong></span></div>
    <h1>CARX<span>BARON</span></h1>
    <div class="subtitle" data-i18n="heroSubtitle">The Ultimate CarX Street Panel</div>
    
    <p class="description" data-i18n="heroDescription">أقوى أداة لتعديل حسابات CarX Street وحقن كل ما تريد!</p>
    <div class="stats">
      <div class="stat stat-tools"><div class="stat-visual"><div class="tool-badge"><span class="tool-badge-plus">+</span><strong>20</strong><i></i></div></div><small data-i18n="toolsCount">ميزة تعديل خارقة <span class="power-emoji">🔥</span></small></div>
      <div class="stat stat-level"><div class="stat-visual"><div class="level-medal"><span>MAX</span><strong>50</strong></div></div><small data-i18n="maxLevel">المستوى MAX <span class="max-emoji">⚡</span></small></div>
      <div class="stat stat-currency"><div class="stat-visual"><div class="coin-pair" aria-label="Gold and Silver"><span class="coin coin-gold"></span><span class="coin coin-silver"></span></div></div><small data-i18n="resources">ذهب / فضة</small><span class="resource-infinity" aria-hidden="true">∞ <span class="rocket-emoji">🚀</span></span></div>
    </div>
    <div class="actions">
      <a class="btn developer-button" href="https://t.me/S_45C" target="_blank" rel="noopener"><span class="btn-icon developer-icon" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M9 7.5a3.5 3.5 0 1 1 7 0A3.5 3.5 0 0 1 9 7.5ZM5.5 19c.4-3.2 2.3-5 7-5s6.6 1.8 7 5"/><path d="m4 10 2 2 3-3"/></svg></span><span data-i18n="developer">المطور</span><span class="btn-arrow" aria-hidden="true">↗</span></a>
      <button class="btn primary start-button" onclick="openAccess()"><span class="btn-icon play-icon" aria-hidden="true"><svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="m10 8 6 4-6 4V8Z"/></svg></span><span data-i18n="startNow">ابدأ الآن</span></button>
    </div>
  </section>

  <section class="section home-features" id="home-features">
    <div class="section-head premium-section-head"><span class="section-glyph" aria-hidden="true">✦</span><span data-i18n="featuresLabel">CORE SYSTEM</span><i aria-hidden="true"></i></div>
    <h2 class="power-title" data-i18n="featuresTitle">منظومة متكاملة، <span>بإمكانات احترافية</span></h2>
    <div class="grid">
      <article class="tile premium-feature"><div class="ico premium-icon"><svg viewBox="0 0 48 48" aria-hidden="true"><rect x="8" y="9" width="32" height="24" rx="5"/><path d="M17 39h14M24 33v6M15 16h18M15 22h10"/></svg></div><strong data-i18n="featureOne">واجهة سهلة</strong><p data-i18n="featureOneText">تصميم واضح وسريع الاستخدام</p></article>
      <article class="tile premium-feature"><div class="ico premium-icon"><svg viewBox="0 0 48 48" aria-hidden="true"><path d="M24 6 39 12v11c0 10-6.5 16-15 20C15.5 39 9 33 9 23V12L24 6Z"/><path d="M18 23a6 6 0 1 1 12 0v2H18v-2ZM16 35c1.8-4 4.5-6 8-6s6.2 2 8 6"/></svg></div><strong data-i18n="featureTwo">دخول المشتركين</strong><p data-i18n="featureTwoText">الوصول بمفتاح ترخيص صالح</p></article>
      <article class="tile premium-feature"><div class="ico premium-icon"><svg viewBox="0 0 48 48" aria-hidden="true"><path d="M24 6 39 12v11c0 10-6.5 16-15 20C15.5 39 9 33 9 23V12L24 6Z"/><path d="M16 20h16M16 26h16M16 32h9"/><circle cx="34" cy="32" r="4"/></svg></div><strong data-i18n="featureThree">إدارة التراخيص</strong><p data-i18n="featureThreeText">إنشاء المفاتيح من حساب الإدارة</p></article>
      <article class="tile premium-feature"><div class="ico premium-icon"><svg viewBox="0 0 48 48" aria-hidden="true"><circle cx="24" cy="24" r="16"/><path d="M8 24h32M24 8c5 5 7 10.3 7 16s-2 11-7 16M24 8c-5 5-7 10.3-7 16s2 11 7 16M11 15h26M11 33h26"/></svg></div><strong data-i18n="featureFour">ثلاث لغات</strong><p data-i18n="featureFourText">العربية والإنجليزية والكردية</p></article>
    </div>
  </section>

  <section class="section hidden" id="key-system">
    <button class="home-return" onclick="returnHome()" type="button" data-i18n="homeReturn">⌂ العودة للرئيسية</button>
    <div class="section-head">SECURE ACCESS ///</div>
    <h2 class="registration-gateway" data-i18n="gatewayTitle">بوابة التسجيل</h2>

    <div class="auth-panel" id="subscriber-screen">
      <div class="auth-badge" data-i18n="memberLoginBadge">♙ دخول المشترك</div>
      <h2 class="auth-heading" data-i18n="licenseTitle">مفتاح الترخيص</h2>
      <p class="auth-subtitle" data-i18n="licenseSubtitle">أدخل مفتاح الترخيص الخاص بك</p>
      <div class="field">
        <label for="subscriber-key" data-i18n="licenseLabel">/// مفتاح الترخيص</label>
        <input id="subscriber-key" type="text" placeholder="LURD-XXXX-2026-XXXX" autocomplete="off" dir="ltr">
      </div>
      <button class="btn primary auth-submit" onclick="verifySubscriber()" data-i18n="activate">تفعيل ←</button>
      <div class="auth-status" id="subscriber-message"></div>
      <div class="auth-divider"></div>
      <button class="switch-link" onclick="showScreen('admin-screen')" data-i18n="adminLoginLink">♙ تسجيل دخول الإدارة</button>
    </div>

    <div class="auth-panel hidden" id="admin-screen">
      <div class="auth-badge cyan" data-i18n="adminBadge">⬡ دخول المسؤول</div>
      <h2 class="auth-heading" data-i18n="adminTitle">دخول الإدارة</h2>
      <p class="auth-subtitle" data-i18n="adminSubtitle">واجهة مخصصة للمطور فقط</p>
      <div class="field">
        <label for="admin-email" data-i18n="emailLabel">البريد الإلكتروني</label>
        <input id="admin-email" type="email" placeholder="Email" autocomplete="username" dir="ltr">
      </div>
      <div class="field">
        <label for="admin-password" data-i18n="passwordLabel">كلمة المرور</label>
        <input id="admin-password" type="password" placeholder="Password" autocomplete="current-password" dir="ltr">
      </div>
      <button class="btn primary auth-submit" onclick="adminLogin()" data-i18n="login">دخول ←</button>
      <div class="auth-status" id="admin-message"></div>
      <div class="auth-divider"></div>
      <button class="switch-link" onclick="showScreen('subscriber-screen')" data-i18n="backToMember">دخول المشترك</button>
    </div>

    <div class="auth-panel hidden" id="admin-dashboard">
      <div class="auth-badge cyan" data-i18n="adminBadge">⬡ مسؤول النظام</div>
      <h2 class="auth-heading" data-i18n="licenseManagement">إدارة التراخيص</h2>
      <p class="auth-subtitle" data-i18n="licenseManagementText">إنشاء مفاتيح للمشتركين وإدارة صلاحيتها</p>
      <div class="field">
        <label for="key-duration" data-i18n="subscriptionDuration">مدة الاشتراك</label>
        <select id="key-duration">
          <option value="12" data-i18n="twelveHours">12 ساعة</option>
          <option value="24" data-i18n="oneDay">يوم واحد</option>
          <option value="72" data-i18n="threeDays">3 أيام</option>
          <option value="168" data-i18n="oneWeek">أسبوع</option>
          <option value="720" data-i18n="oneMonth">شهر (30 يوم)</option>
        </select>
      </div>
      <button class="btn primary auth-submit" onclick="createSubscriberKey()" data-i18n="createKey">＋ إنشاء مفتاح مشترك</button>
      <div class="auth-status" id="created-message"></div>
      <div id="subscriber-key-list" class="key-list"><p class="key-meta" data-i18n="noKeysYet">لا توجد مفاتيح بعد.</p></div>
      <div class="auth-divider"></div>
      <button class="switch-link" onclick="adminLogout()" data-i18n="adminLogout">تسجيل خروج الإدارة</button>
    </div>
  </section>

  <section class="auth-panel hidden" id="member-dashboard">
    <button class="home-return" onclick="returnHome()" type="button" data-i18n="homeReturn">⌂ العودة للرئيسية</button>
    <div class="auth-badge">LURD xVIP</div>
    <h2 class="auth-heading" data-i18n="memberTitle">لوحة الأدوات</h2>
    <p class="auth-subtitle" data-i18n="memberSubtitle">اختر الأداة لعرض إعداداتها</p>
    <div class="member-grid" id="member-grid"></div>
    <div class="auth-divider"></div>
    <button class="switch-link" onclick="memberLogout()" data-i18n="memberLogout">تسجيل الخروج</button>
    <p class="demo-note" data-i18n="demoNote">واجهة إعدادات ومعاينة فقط؛ لا تنفذ تعديلات داخل اللعبة.</p>
  </section>

  <div class="feature-modal hidden" id="feature-modal">
    <div class="feature-dialog">
      <button class="modal-close" onclick="closeFeature()">×</button>
      <div class="auth-badge">LURD TOOL</div>
      <h3 id="modal-title">Tool</h3>
      <div id="modal-fields"></div>
      <button class="btn primary auth-submit" onclick="submitFeatureConfig()" data-i18n="saveConfig">حفظ الإعدادات</button>
      <div class="auth-status" id="feature-message"></div>
    </div>
  </div>

  <footer class="footer">
    <div class="owner">Developed by: <span>LURD</span></div>
    <a class="telegram" href="https://t.me/S_45C" target="_blank" rel="noopener">@S_45C — Telegram</a>
    <div class="note">CARXBARON xVIP · LURD<br><span data-i18n="footerNote">موقع متكامل لتعديل CarxStreet تم بواسطة LURD</span></div>
    <div class="carx-showcase footer-showcase"><img src="data:image/jpeg;base64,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" alt="CarX Street racing scene"></div>
    <div class="showcase-credit footer-credit"><strong>LURD</strong><span>@S_45C</span></div>
  </footer>
</main>
<div class="toast" id="toast"></div>
<script>

let toastTimer;
function notify(message){
  const t=document.getElementById('toast');
  t.textContent=message;t.classList.add('show');
  clearTimeout(toastTimer);toastTimer=setTimeout(()=>t.classList.remove('show'),2400);
}
function runTool(name){
  const log=document.getElementById('log');
  const stamp=new Date().toLocaleTimeString('en-GB');
  log.innerHTML='$ '+stamp+' — '+name+'<br>$ demo mode: no game connection <span class="cursor"></span>';
  notify(name+' — وضع تجريبي فقط');
}

function showScreen(id){
  ['subscriber-screen','admin-screen','admin-dashboard'].forEach(x=>document.getElementById(x).classList.add('hidden'));
  document.getElementById(id).classList.remove('hidden');
}
function showMessage(id,msg){
  const el=document.getElementById(id);el.textContent=msg;el.style.display='block';
}
async function apiRequest(path,method='GET',body=null){
  const options={method,headers:{'Content-Type':'application/json'},credentials:'include'};
  if(body)options.body=JSON.stringify(body);
  const response=await fetch(path,options);
  let data={};try{data=await response.json()}catch(e){}
  if(!response.ok)throw new Error(data.message||'تعذر إكمال الطلب.');
  return data;
}
async function adminLogin(){
  const email=document.getElementById('admin-email').value.trim();
  const password=document.getElementById('admin-password').value;
  if(!email||!password){
    showMessage('admin-message','أدخل البريد الإلكتروني وكلمة المرور.');
    return;
  }
  showMessage('admin-message','جارٍ التحقق من حساب الإدارة...');
  try{
    const {createClient}=await import('https://esm.sh/@supabase/supabase-js@2');
    const db=createClient(
      'https://aliadyovwhbqllynbzqo.supabase.co',
      'sb_publishable_9biGoIdcfeNs-wyZMhdY-g_ppgOApJw'
    );
    const {error}=await db.auth.signInWithPassword({email,password});
    if(error)throw error;

    const {data}=await db.auth.getUser();
    if(!data.user||data.user.id!=='3bfa3aa2-31f2-437b-aa51-c9e3b1d7ee4e'){
      await db.auth.signOut();
      throw new Error('NOT_ADMIN');
    }

    document.getElementById('admin-password').value='';
    document.getElementById('admin-message').style.display='none';
    showScreen('admin-dashboard');
await loadKeys();
    notify('تم تسجيل دخول الإدارة');
  }catch(error){
    document.getElementById('admin-password').value='';
    showMessage('admin-message',
      error.message==='NOT_ADMIN'
        ?'هذا الحساب ليس حساب الإدارة.'
        :'تعذر تسجيل الدخول. تحقق من البريد وكلمة المرور.'
    );
  }
}
async function adminLogout(){
  try{await apiRequest('/api/admin/logout','POST',{});}catch(e){}
  showScreen('subscriber-screen');
  }
async function createSubscriberKey(){
const durationSelect=document.getElementById('key-duration');
durationSelect.options[0].value='6';
durationSelect.options[0].textContent='6 ساعات';

const hours=Number(durationSelect.value);
if(![6,24,72,168,720].includes(hours)){
  showMessage('created-message','مدة الاشتراك غير صالحة.');
  return;
}
  showMessage('created-message','جارٍ إنشاء المفتاح...');
  try{
    const {createClient}=await import('https://esm.sh/@supabase/supabase-js@2');
    const db=createClient(
      'https://aliadyovwhbqllynbzqo.supabase.co',
      'sb_publishable_9biGoIdcfeNs-wyZMhdY-g_ppgOApJw'
    );

    const {data:sessionData}=await db.auth.getSession();
    const token=sessionData.session?.access_token;
    if(!token)throw new Error('سجّل دخول الإدارة أولاً.');

    const response=await fetch(
      'https://aliadyovwhbqllynbzqo.supabase.co/functions/v1/lurd-admin',
      {
        method:'POST',
        headers:{
          'Content-Type':'application/json',
          'Authorization':'Bearer '+token
        },
        body:JSON.stringify({
          action:'create_key',
          durationHours:hours
        })
      }
    );

    const data=await response.json().catch(()=>({}));
    if(!response.ok||data.error||!data.key){
      throw new Error(data.message||'تعذر إنشاء المفتاح.');
    }

    showMessage('created-message','تم إنشاء المفتاح بنجاح: '+data.key);
    notify('تم إنشاء المفتاح بنجاح');
  }catch(error){
    showMessage('created-message','تعذر إنشاء المفتاح: '+error.message);
  }
}
async function loadKeys(){
  const root=document.getElementById('subscriber-key-list');
  root.textContent='جارٍ تحميل المفاتيح...';

  try{
    const {createClient}=await import('https://esm.sh/@supabase/supabase-js@2');
    const db=createClient(
      'https://aliadyovwhbqllynbzqo.supabase.co',
      'sb_publishable_9biGoIdcfeNs-wyZMhdY-g_ppgOApJw'
    );

    const {data:sessionData}=await db.auth.getSession();
    const token=sessionData.session?.access_token;
    if(!token)throw new Error('سجّل دخول الإدارة أولاً.');

    const response=await fetch(
      'https://aliadyovwhbqllynbzqo.supabase.co/functions/v1/lurd-admin',
      {
        method:'POST',
        headers:{
          'Content-Type':'application/json',
          'Authorization':'Bearer '+token
        },
        body:JSON.stringify({action:'list_keys'})
      }
    );

    const data=await response.json().catch(()=>({}));
    if(!response.ok||data.error){
      throw new Error(String(data.message||data.error||'تعذر تحميل المفاتيح.'));
    }

    root.innerHTML='';
    const keys=Array.isArray(data.keys)?data.keys:[];

    if(!keys.length){
      root.innerHTML='<p class="key-meta">لا توجد مفاتيح بعد.</p>';
      return;
    }
keys.forEach(item=>{
  const row=document.createElement('div');
  row.className='key-row';

  const info=document.createElement('div');
  const value=document.createElement('div');
  value.className='key-value';
  value.textContent=item.key_prefix||'LURD-••••';

  const meta=document.createElement('div');
  meta.className='key-meta';

  const status=item.active===false
    ?'ملغى'
    :item.redeemed_at
      ?'مستخدم'
      :'غير مستخدم';

  meta.textContent='الحالة: '+status+
    (item.expires_at
      ?' • ينتهي: '+new Date(item.expires_at).toLocaleString('ar')
      :'');

  info.append(value,meta);

  if(item.active!==false&&!item.redeemed_at){
    const revoke=document.createElement('button');
    revoke.type='button';
    revoke.textContent='إلغاء المفتاح';

    revoke.onclick=async()=>{
      if(!confirm('هل تريد إلغاء مفتاح الاختبار؟'))return;

      try{
        const response=await fetch(
          'https://aliadyovwhbqllynbzqo.supabase.co/functions/v1/lurd-admin',
          {
            method:'POST',
            headers:{
              'Content-Type':'application/json',
              'Authorization':'Bearer '+token
            },
            body:JSON.stringify({
              action:'revoke_key',
              keyId:item.id
            })
          }
        );

        const result=await response.json().catch(()=>({}));
        if(!response.ok||result.error){
          throw new Error(String(result.message||result.error||'تعذر إلغاء المفتاح.'));
        }

        notify('تم إلغاء المفتاح');
        await loadKeys();
      }catch(error){
        notify('تعذر إلغاء المفتاح: '+error.message);
      }
    };

    row.append(info,revoke);
  }else{
    row.append(info);
  }

  root.append(row);
}
 );

    const result=await response.json().catch(()=>({}));
    if(!response.ok||result.error){
      throw new Error(String(result.message||result.error||'تعذر إلغاء المفتاح.'));
    }

    notify('تم إلغاء المفتاح');
    await loadKeys();
  }catch(error){
    notify('تعذر إلغاء المفتاح: '+error.message);
  }
};

row.append(info,revoke);
      root.append(row);
    });
  }catch(error){
    root.textContent='تعذر تحميل المفاتيح: '+error.message;
  }
}
async function verifySubscriber(){
  const key=document.getElementById('subscriber-key').value.trim();
  if(!key){showMessage('subscriber-message','أدخل مفتاح الترخيص أولاً.');return}
  try{
    const data=await apiRequest('/api/subscriber/verify','POST',{key});
    document.getElementById('key-system').classList.add('hidden');
    document.getElementById('member-dashboard').classList.remove('hidden');
    renderMemberTools(document.documentElement.lang==='ckb'?'ku':document.documentElement.lang);
    notify(data.message||'تم التحقق من المفتاح');
  }catch(e){showMessage('subscriber-message',e.message==='Failed to fetch'?'التحقق الحقيقي يحتاج إلى ربط الموقع بسيرفر وقاعدة بيانات.':e.message);}
}


const translations={
ar:{homeTitle:'كل الإمكانيات، <span>في لوحة واحدة</span>',homeOne:'واجهة منظمة',homeOneText:'أدواتك ضمن لوحة واحدة',homeTwo:'دخول للمشتركين',homeTwoText:'الوصول بمفتاح ترخيص صالح',homeThree:'إدارة آمنة',homeThreeText:'إدارة المفاتيح من لوحة المدير',homeFour:'متعدد اللغات',homeFourText:'العربية والكردية والإنجليزية',memberTitle:'لوحة المشترك',memberSubtitle:'اختر الأداة لعرض إعداداتها',memberLogout:'تسجيل الخروج',demoNote:'هذه واجهة إعدادات تجريبية؛ لا تنفذ تعديلات داخل اللعبة دون خدمة رسمية مصرح بها.',saveConfig:'حفظ الإعدادات',amount:'الكمية',xp:'قيمة XP',carMode:'تطبيق على السيارات',allCars:'كل السيارات',selectedCars:'سيارات محددة',carName:'اسم السيارة',choose:'اختر',configSaved:'تم حفظ الإعدادات محلياً كمعاينة فقط. لا يوجد تنفيذ داخل اللعبة.',ban:'مساعدة الاعتراض على الحظر'},
ku:{homeTitle:'هەموو تایبەتمەندییەکان، <span>لە یەک پانێڵدا</span>',homeOne:'ڕووکارێکی ڕێکخراو',homeOneText:'هەموو ئامرازەکان لە یەک شوێن',homeTwo:'چوونەژوورەوەی ئەندامان',homeTwoText:'بە کلیلی مۆڵەتی دروست',homeThree:'بەڕێوەبردنی پارێزراو',homeThreeText:'بەڕێوەبردنی کلیلی ئەندامان',homeFour:'فرە زمان',homeFourText:'عەرەبی، کوردی و ئینگلیزی',memberTitle:'پانێڵی ئەندام',memberSubtitle:'ئامرازێک هەڵبژێرە بۆ بینینی ڕێکخستنەکانی',memberLogout:'چوونەدەرەوە',demoNote:'ئەمە ڕووکارێکی تاقیکارییە؛ لە یارییەکەدا هیچ گۆڕانکارییەک ئەنجام نادات.',saveConfig:'پاشەکەوتکردنی ڕێکخستنەکان',amount:'بڕ',xp:'بڕی XP',carMode:'جێبەجێکردن بۆ ئۆتۆمبێلەکان',allCars:'هەموو ئۆتۆمبێلەکان',selectedCars:'ئۆتۆمبێلی دیاریکراو',carName:'ناوی ئۆتۆمبێل',choose:'هەڵبژێرە',configSaved:'ڕێکخستنەکان تەنها وەک پێشبینین پاشەکەوت کران.',ban:'یارمەتی ناڕەزایی لە سزا'},
en:{homeTitle:'All features, <span>in one panel</span>',homeOne:'Organized interface',homeOneText:'Your tools in one place',homeTwo:'Member access',homeTwoText:'Access with a valid license key',homeThree:'Secure management',homeThreeText:'Keys managed by the admin',homeFour:'Multilingual',homeFourText:'Arabic, Kurdish and English',memberTitle:'Member Dashboard',memberSubtitle:'Choose a tool to view its settings',memberLogout:'Log out',demoNote:'Demo settings interface only; it does not modify the game.',saveConfig:'Save settings',amount:'Amount',xp:'XP value',carMode:'Apply to cars',allCars:'All cars',selectedCars:'Selected cars',carName:'Car name',choose:'Choose',configSaved:'Settings saved locally as a preview only. No in-game action was performed.',ban:'Ban appeal support'}
};
const featureDefs=[
['silver','Silver Injection','◆','amount'],['gold','Gold Injection','◇','amount'],['ep','EP Injection','✦','amount'],['xp','Increase XP','★','xp'],['cars','Add Cars','🚘','car'],['maps','Unlock Maps','▦','simple'],['profile','Profile Features','◈','simple'],['clubs','Complete All Clubs','♛','simple'],['neon','Unlock All Neon','✧','simple'],['garages','Unlock All Garages','⌂','simple'],['nitro','Nitro + Gasoline MAX','ϟ','carscope'],['battle','Unlock Battle Pass','♜','simple'],['speed','Speed Cars','➤','carscope'],['accounts','Create Accounts','♙','simple'],['verify','Verify Account','✓','simple'],['ban','Ban Appeal Support','⚑','simple']
];
let activeFeature=null;
function setLanguage(lang){
  const t=translations[lang]||translations.ar;
  document.documentElement.lang=lang==='ku'?'ckb':lang;
  document.documentElement.dir=lang==='en'?'ltr':'rtl';
  document.querySelectorAll('[data-i18n]').forEach(el=>{
    const key=el.getAttribute('data-i18n');if(t[key])el.innerHTML=t[key];
  });
  renderMemberTools(lang);
}
function renderMemberTools(lang='ar'){
  const root=document.getElementById('member-grid');if(!root)return;
  const names={
    ar:['حقن Silver','حقن Gold','حقن EP','زيادة المستوى XP','إضافة سيارات','فتح الخرائط','خصائص البروفايل','تختيم جميع النوادي','فتح كل Neon','فتح كل المرائب','Nitro + Gasoline MAX','فتح Battle Pass','Speed Cars','إنشاء حسابات','توثيق الحساب','الاعتراض على الحظر'],
    ku:['زیادکردنی Silver','زیادکردنی Gold','زیادکردنی EP','زیادکردنی XP','زیادکردنی ئۆتۆمبێل','کردنەوەی نەخشەکان','تایبەتمەندییەکانی پرۆفایل','تەواوکردنی هەموو یانەکان','کردنەوەی Neon','کردنەوەی گەراجەکان','Nitro + Gasoline MAX','کردنەوەی Battle Pass','ئۆتۆمبێلی خێرا','دروستکردنی هەژمار','پشتڕاستکردنەوەی هەژمار','یارمەتی ناڕەزایی لە سزا'],
    en:featureDefs.map(x=>x[1])
  };
  root.innerHTML='';
  featureDefs.forEach((f,i)=>{
    const btn=document.createElement('button');btn.className='member-tool';btn.type='button';
    btn.innerHTML='<span class="tool-icon">'+f[2]+'</span><strong>'+names[lang][i]+'</strong>';
    btn.onclick=()=>openFeature(f,lang);root.appendChild(btn);
  });
}
function openFeature(feature,lang='ar'){
  activeFeature=feature;
  const t=translations[lang]||translations.ar;
  const modal=document.getElementById('feature-modal');
  document.getElementById('modal-title').textContent=(lang==='ar'?({
    silver:'حقن Silver',gold:'حقن Gold',ep:'حقن EP',xp:'زيادة المستوى XP',cars:'إضافة سيارات',maps:'فتح الخرائط',profile:'خصائص البروفايل',clubs:'تختيم جميع النوادي',neon:'فتح كل Neon',garages:'فتح كل المرائب',nitro:'Nitro + Gasoline MAX',battle:'فتح Battle Pass',speed:'Speed Cars',accounts:'إنشاء حسابات',verify:'توثيق الحساب',ban:'الاعتراض على الحظر'
  })[feature[0]]:feature[1]);
  const fields=document.getElementById('modal-fields');fields.innerHTML='';
  const field=(label,content)=>{const wrap=document.createElement('div');wrap.className='field';const l=document.createElement('label');l.textContent=label;wrap.append(l,content);fields.append(wrap)};
  const input=(type='number',placeholder='0')=>{const el=document.createElement('input');el.type=type;el.placeholder=placeholder;el.min='0';el.id='feature-value';return el};
  if(feature[3]==='amount'||feature[3]==='xp'){
    field(t[feature[3]==='xp'?'xp':'amount'],input('number','1000'));
  }else if(feature[3]==='car'){
    field(t.carName,input('text','Car name'));
  }else if(feature[3]==='carscope'){
    const wrap=document.createElement('div');wrap.className='choice-row';
    wrap.innerHTML='<label><input type="radio" name="car-scope" value="all" checked> '+t.allCars+'</label><label><input type="radio" name="car-scope" value="selected"> '+t.selectedCars+'</label>';
    field(t.carMode,wrap);
    const car=input('text','e.g. Nissan GT-R');car.id='selected-car';car.style.display='none';field(t.carName,car);
    wrap.querySelectorAll('input').forEach(r=>r.addEventListener('change',()=>car.style.display=r.value==='selected'&&r.checked?'block':'none'));
  }else{
    const p=document.createElement('p');p.className='demo-note';p.textContent=lang==='en'?'This option is a visual configuration preview only.':lang==='ku'?'ئەم هەڵبژاردنە تەنها پێشبینینی ڕووکارە.':'هذا الخيار يعرض إعدادات شكلية فقط.';
    fields.append(p);
  }
  document.getElementById('feature-message').style.display='none';
  modal.classList.remove('hidden');
}
function closeFeature(){document.getElementById('feature-modal').classList.add('hidden')}
function submitFeatureConfig(){
  const lang=document.documentElement.lang==='ckb'?'ku':document.documentElement.lang;
  const t=translations[lang]||translations.ar;
  const values={feature:activeFeature?.[0],value:document.getElementById('feature-value')?.value||null,car:document.getElementById('selected-car')?.value||null,scope:document.querySelector('input[name="car-scope"]:checked')?.value||null};
  try{const list=JSON.parse(localStorage.getItem('lurd_demo_configs')||'[]');list.push({...values,savedAt:new Date().toISOString()});localStorage.setItem('lurd_demo_configs',JSON.stringify(list));}catch(e){}
  showMessage('feature-message',t.configSaved);
}
function memberLogout(){document.getElementById('member-dashboard').classList.add('hidden');document.getElementById('key-system').classList.remove('hidden');showScreen('subscriber-screen');document.getElementById('subscriber-key').value='';window.scrollTo({top:0,behavior:'smooth'});}
renderMemberTools('ar');



const uiTexts={
ar:{
readyStatus:'<strong class="ready-copy">جاهز للعمل</strong> <strong class="vip-mark">xVIP</strong>',heroSubtitle:'The Ultimate CarX Street Panel',heroDescription:'أقوى أداة لتعديل حسابات CarX Street وحقن كل ما تريد!',
toolsCount:'+20 ميزة تعديل خارقة <span class="power-emoji">🔥</span>',maxLevel:'المستوى MAX <span class="max-emoji">⚡</span>',resources:'ذهب / فضة',developer:'المطور',developerShort:'↗',startNow:'ابدأ الآن',
featuresLabel:'CORE SYSTEM',featuresTitle:'منظومة متكاملة، <span>بإمكانات احترافية</span>',featureOne:'واجهة سهلة',featureOneText:'تصميم واضح وسريع الاستخدام',featureTwo:'دخول المشتركين',featureTwoText:'الوصول بمفتاح ترخيص صالح',featureThree:'إدارة التراخيص',featureThreeText:'إنشاء المفاتيح من حساب الإدارة',featureFour:'ثلاث لغات',featureFourText:'العربية والإنجليزية والكردية',
gatewayTitle:'بوابة التسجيل',memberLoginBadge:'♙ دخول المشترك',licenseTitle:'مفتاح الترخيص',licenseSubtitle:'أدخل مفتاح الترخيص الخاص بك',licenseLabel:'/// مفتاح الترخيص',activate:'تفعيل ←',adminLoginLink:'♙ تسجيل دخول الإدارة',adminBadge:'⬡ دخول المسؤول',adminTitle:'دخول الإدارة',adminSubtitle:'واجهة مخصصة للمطور فقط',emailLabel:'البريد الإلكتروني',passwordLabel:'كلمة المرور',login:'دخول ←',backToMember:'دخول المشترك',licenseManagement:'إدارة التراخيص',licenseManagementText:'إنشاء مفاتيح للمشتركين وإدارة صلاحيتها',subscriptionDuration:'مدة الاشتراك',twelveHours:'12 ساعة',oneDay:'يوم واحد',threeDays:'3 أيام',oneWeek:'أسبوع',oneMonth:'شهر (30 يوم)',createKey:'＋ إنشاء مفتاح مشترك',noKeysYet:'لا توجد مفاتيح بعد.',adminLogout:'تسجيل خروج الإدارة',
homeReturn:'⌂ العودة للرئيسية',memberTitle:'لوحة الأدوات',memberSubtitle:'اختر الأداة لعرض إعداداتها',memberLogout:'تسجيل الخروج',demoNote:'واجهة إعدادات ومعاينة فقط؛ لا تنفذ تعديلات داخل اللعبة.',saveConfig:'حفظ الإعدادات',footerNote:'موقع متكامل لتعديل CarxStreet تم بواسطة LURD'
},
en:{
readyStatus:'<strong class="ready-copy">READY TO WORK</strong> <strong class="vip-mark">xVIP</strong>',heroSubtitle:'The Ultimate CarX Street Panel',heroDescription:'The ultimate tool for managing CarX Street accounts and configuring your options!',
toolsCount:'+20 SUPER MOD FEATURES <span class="power-emoji">🔥</span>',maxLevel:'MAX LEVEL <span class="max-emoji">⚡</span>',resources:'GOLD / SILVER',developer:'Developer',developerShort:'↗',startNow:'START NOW',
featuresLabel:'CORE SYSTEM',featuresTitle:'One complete system, <span>built for professionals</span>',featureOne:'Easy interface',featureOneText:'Clear and fast to use',featureTwo:'Member access',featureTwoText:'Access with a valid license key',featureThree:'License management',featureThreeText:'Keys created by the admin account',featureFour:'Three languages',featureFourText:'Arabic, English and Kurdish',
gatewayTitle:'REGISTRATION GATEWAY',memberLoginBadge:'♙ MEMBER LOGIN',licenseTitle:'LICENSE KEY',licenseSubtitle:'Enter your personal license key',licenseLabel:'/// LICENSE KEY',activate:'ACTIVATE →',adminLoginLink:'♙ ADMIN LOGIN',adminBadge:'⬡ ADMIN ACCESS',adminTitle:'ADMIN LOGIN',adminSubtitle:'Developer-only interface',emailLabel:'Email address',passwordLabel:'Password',login:'LOGIN →',backToMember:'Member login',licenseManagement:'LICENSE MANAGEMENT',licenseManagementText:'Create member keys and manage their validity',subscriptionDuration:'Subscription duration',twelveHours:'12 hours',oneDay:'1 day',threeDays:'3 days',oneWeek:'1 week',oneMonth:'1 month (30 days)',createKey:'＋ CREATE MEMBER KEY',noKeysYet:'No keys yet.',adminLogout:'ADMIN LOGOUT',
homeReturn:'⌂ BACK TO HOME',memberTitle:'TOOLS DASHBOARD',memberSubtitle:'Choose a tool to view its settings',memberLogout:'LOG OUT',demoNote:'Settings preview only; no changes are made to the game.',saveConfig:'SAVE SETTINGS',footerNote:'Complete website for CarxStreet modifications, made by LURD.'
},
ku:{
readyStatus:'<strong class="ready-copy">ئامادەیە بۆ کار</strong> <strong class="vip-mark">xVIP</strong>',heroSubtitle:'The Ultimate CarX Street Panel',heroDescription:'ئامرازی بەهێز بۆ بەڕێوەبردنی هەژمارەکانی CarX Street و ڕێکخستنی هەڵبژاردەکانت!',
toolsCount:'+20 تایبەتمەندیی دەستکاریکردنی بەهێز <span class="power-emoji">🔥</span>',maxLevel:'ئاستی MAX <span class="max-emoji">⚡</span>',resources:'زێڕ / زیو',developer:'گەشەپێدەر',developerShort:'↗',startNow:'ئێستا دەست پێبکە',
featuresLabel:'سیستەمی سەرەکی',featuresTitle:'سیستەمێکی تەواو، <span>بۆ توانای پیشەیی</span>',featureOne:'ڕووکارێکی ئاسان',featureOneText:'ڕوون و خێرا بۆ بەکارهێنان',featureTwo:'چوونەژوورەوەی ئەندامان',featureTwoText:'چوونەژوورەوە بە کلیلی مۆڵەتی دروست',featureThree:'بەڕێوەبردنی مۆڵەت',featureThreeText:'دروستکردنی کلیلی ئەندامان لەلایەن بەڕێوەبەرەوە',featureFour:'سێ زمان',featureFourText:'عەرەبی، ئینگلیزی و کوردی',
gatewayTitle:'دەروازەی تۆمارکردن',memberLoginBadge:'♙ چوونەژوورەوەی ئەندام',licenseTitle:'کلیلی مۆڵەت',licenseSubtitle:'کلیلی مۆڵەتی تایبەتی خۆت بنووسە',licenseLabel:'/// کلیلی مۆڵەت',activate:'چالاککردن ←',adminLoginLink:'♙ چوونەژوورەوەی بەڕێوەبەر',adminBadge:'⬡ چوونەژوورەوەی بەڕێوەبەر',adminTitle:'چوونەژوورەوەی بەڕێوەبەر',adminSubtitle:'ڕووکارێکی تایبەتە تەنها بۆ گەشەپێدەر',emailLabel:'ئیمەیڵ',passwordLabel:'وشەی نهێنی',login:'چوونەژوورەوە ←',backToMember:'چوونەژوورەوەی ئەندام',licenseManagement:'بەڕێوەبردنی مۆڵەتەکان',licenseManagementText:'دروستکردن و بەڕێوەبردنی کلیلی ئەندامان',subscriptionDuration:'ماوەی بەشداری',twelveHours:'١٢ کاتژمێر',oneDay:'یەک ڕۆژ',threeDays:'٣ ڕۆژ',oneWeek:'یەک هەفتە',oneMonth:'یەک مانگ (٣٠ ڕۆژ)',createKey:'＋ دروستکردنی کلیلی ئەندام',noKeysYet:'هێشتا هیچ کلیلیەک نییە.',adminLogout:'چوونەدەرەوەی بەڕێوەبەر',
homeReturn:'⌂ گەڕانەوە بۆ سەرەتا',memberTitle:'پانێڵی ئامرازەکان',memberSubtitle:'ئامرازێک هەڵبژێرە بۆ بینینی ڕێکخستنەکانی',memberLogout:'چوونەدەرەوە',demoNote:'تەنها پێشبینینی ڕێکخستنەکانە؛ هیچ گۆڕانکارییەک لە یارییەکەدا ناکات.',saveConfig:'پاشەکەوتکردنی ڕێکخستنەکان',footerNote:'ماڵپەڕێکی تەواو بۆ دەستکاریکردنی CarxStreet، لەلایەن LURD.'
}};
function setLanguage(lang){
  const t=uiTexts[lang]||uiTexts.ar;
  document.documentElement.lang=lang==='ku'?'ckb':lang;
  document.documentElement.dir=lang==='en'?'ltr':'rtl';
  document.querySelectorAll('[data-i18n]').forEach(el=>{
    const key=el.getAttribute('data-i18n');
    if(t[key]!==undefined)el.innerHTML=t[key];
  });
  renderMemberTools(lang);
}
function returnHome(){
  document.getElementById('key-system').classList.add('hidden');
  document.getElementById('member-dashboard').classList.add('hidden');
  document.getElementById('home-screen').classList.remove('hidden');
  document.getElementById('home-features').classList.remove('hidden');
  showScreen('subscriber-screen');
  document.getElementById('feature-modal').classList.add('hidden');
  window.scrollTo({top:0,behavior:'smooth'});
}
function openAccess(){
  document.getElementById('home-screen').classList.add('hidden');
  document.getElementById('home-features').classList.add('hidden');
  document.getElementById('key-system').classList.remove('hidden');
  showScreen('subscriber-screen');
  window.scrollTo({top:0,behavior:'smooth'});
}

</script>
</body>

</html>
<style>
/* V6: showcase belongs beneath the footer copy */
.footer-showcase{margin:22px auto 10px;max-width:760px;width:100%;border-radius:22px;overflow:hidden;position:relative;border:1px solid rgba(181,255,53,.38);box-shadow:0 16px 34px #000b,0 0 22px #a5ff0020;transform:none}
.footer-showcase:after{display:none}
.footer-showcase img{display:block;width:100%;height:auto;aspect-ratio:16/8;object-fit:cover}
.footer-credit{position:static;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:3px;direction:ltr;text-align:center;margin:8px auto 2px;text-shadow:0 2px 8px #000}
.footer-credit strong{font-size:17px;line-height:1.25;letter-spacing:2px;font-weight:900;color:#caff83}
.footer-credit span{font-size:13px;line-height:1.3;font-weight:800;letter-spacing:.4px;color:#f0ffd9}
.footer .note{margin-bottom:14px}
@media(max-width:480px){.footer-showcase{margin-top:18px;border-radius:17px}.footer-credit strong{font-size:16px}.footer-credit span{font-size:12px}}

/* Premium treatment limited to the two requested feature cards */
.tile.premium-feature{
  background:
    radial-gradient(ellipse at 50% 0%,rgba(112,151,190,.17),transparent 58%),
    linear-gradient(150deg,#202a35 0%,#111923 52%,#090e14 100%);
  border:1px solid rgba(174,198,220,.28);
  border-radius:25px;
  box-shadow:inset 0 1px 0 rgba(255,255,255,.13),
             inset 0 -18px 30px rgba(0,0,0,.28),
             0 13px 0 #070b10,0 22px 34px rgba(0,0,0,.58);
}
.tile.premium-feature:before{
  background:linear-gradient(125deg,rgba(255,255,255,.10),transparent 43%);
}
.tile.premium-feature .premium-icon{
  width:58px;height:58px;margin:0 auto 13px;
  display:grid;place-items:center;
  color:#c8d8e8;
  filter:drop-shadow(0 4px 8px rgba(103,153,204,.28));
}
.tile.premium-feature .premium-icon svg{
  width:48px;height:48px;fill:none;
  stroke:currentColor;stroke-width:1.8;
  stroke-linecap:round;stroke-linejoin:round;
}
.tile.premium-feature strong{color:#f0f3f7}
.tile.premium-feature p{color:#aebdcb}
.tile.premium-feature:hover{
  border-color:rgba(190,215,238,.52);
  box-shadow:inset 0 1px 0 rgba(255,255,255,.17),
             0 18px 0 #070b10,0 28px 38px rgba(0,0,0,.62),
             0 0 24px rgba(128,170,210,.12);
}

</style>
