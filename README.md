<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, minimum-scale=1, user-scalable=no, viewport-fit=cover">
<title>حصار القلعة</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@600;800&family=Tajawal:wght@400;500;700&display=swap');

  :root{
    --bg:#141821;
    --panel:#1f2530;
    --panel-2:#262e3c;
    --stone:#6b7280;
    --wood:#8a5a34;
    --amber:#e8a33d;
    --amber-dim:#8a5f24;
    --parchment:#e9dfc7;
    --blood:#b0413e;
    --green:#4c8c5b;
  }
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
  html,body{margin:0;padding:0;background:var(--bg);color:var(--parchment);font-family:'Tajawal',sans-serif;overflow:hidden;height:100%;
    touch-action:manipulation;overscroll-behavior:none;}
  h1,h2,h3,.disp{font-family:'Cinzel',serif;}

  #app{display:flex;height:100vh;width:100vw;height:100dvh;}

  #sidebar{
    width:300px;min-width:300px;background:linear-gradient(180deg,var(--panel),var(--panel-2));
    padding:16px;display:flex;flex-direction:column;gap:14px;border-left:3px solid var(--amber-dim);
    overflow-y:auto;
  }
  #boardWrap{flex:1;position:relative;display:flex;align-items:center;justify-content:center;background:#0d0f14;overflow:auto;min-height:0;min-width:0;}
  canvas{background:radial-gradient(ellipse at center,#2b3a24 0%,#20291d 70%,#171d14 100%);border:2px solid #3a4030;
    max-width:100%;max-height:100%;width:auto;height:auto;touch-action:none;display:block;}

  .title{font-size:20px;font-weight:800;color:var(--amber);letter-spacing:1px;text-align:center;margin:0 0 4px 0;}
  .sub{font-size:12px;color:#a9a08a;text-align:center;margin-top:-10px;}

  .card{background:rgba(0,0,0,0.25);border:1px solid #3a4356;border-radius:8px;padding:10px 12px;}
  .card h3{margin:0 0 8px 0;font-size:14px;color:var(--amber);border-bottom:1px solid #3a4356;padding-bottom:6px;}

  .row{display:flex;justify-content:space-between;align-items:center;font-size:13px;margin:5px 0;}
  .row .val{font-weight:700;color:var(--parchment);}
  .row .cap{color:#8b8570;font-size:11px;}

  .icon{display:inline-block;width:16px;text-align:center;margin-left:6px;}

  button{
    font-family:'Tajawal',sans-serif;font-weight:700;font-size:12.5px;
    background:linear-gradient(180deg,#3a4356,#2a3140);color:var(--parchment);
    border:1px solid #4a556b;border-radius:6px;padding:10px 8px;cursor:pointer;
    transition:transform .08s ease, background .15s ease;width:100%;text-align:right;
    touch-action:manipulation;min-height:44px;
  }
  button:hover:not(:disabled){background:linear-gradient(180deg,#4a556b,#3a4356);transform:translateY(-1px);}
  button:disabled{opacity:0.4;cursor:not-allowed;}
  button.active{outline:2px solid var(--amber);background:linear-gradient(180deg,#5a4322,#3a2e18);}
  .cost{color:#c9bd9a;font-weight:400;font-size:11px;display:block;margin-top:2px;}

  .grid2{display:grid;grid-template-columns:1fr 1fr;gap:8px;}

  #timerWrap{text-align:center;}
  #timerNum{font-size:34px;font-weight:800;font-family:'Cinzel',serif;color:var(--amber);}
  #phaseLabel{font-size:13px;color:#c9bd9a;letter-spacing:1px;}
  #skipBtn{margin-top:6px;background:linear-gradient(180deg,var(--amber-dim),#5c3f18);}

  #roundBadge{position:absolute;top:14px;right:14px;background:rgba(20,24,33,0.85);border:1px solid var(--amber-dim);
    border-radius:8px;padding:8px 14px;font-family:'Cinzel',serif;color:var(--amber);font-weight:800;font-size:15px;}
  #reachedBadge{position:absolute;top:14px;left:14px;background:rgba(20,24,33,0.85);border:1px solid var(--blood);
    border-radius:8px;padding:8px 14px;color:#f0a5a3;font-size:13px;font-weight:700;}

  #toast{position:absolute;bottom:16px;left:50%;transform:translateX(-50%);background:rgba(20,24,33,0.9);
    border:1px solid var(--amber-dim);color:var(--parchment);padding:8px 16px;border-radius:20px;font-size:13px;
    opacity:0;transition:opacity .3s ease;pointer-events:none;}
  #toast.show{opacity:1;}

  #overlay{position:absolute;inset:0;background:rgba(10,10,14,0.88);display:none;align-items:center;justify-content:center;flex-direction:column;gap:14px;z-index:20;}
  #overlay h1{font-size:38px;color:var(--blood);}
  #overlay p{color:#c9bd9a;font-size:15px;}
  #overlay button{width:auto;padding:12px 30px;font-size:15px;}

  #introOverlay{position:absolute;inset:0;background:rgba(10,10,14,0.92);display:none;align-items:center;justify-content:center;z-index:30;padding:20px;}

  #mainMenuOverlay{position:absolute;inset:0;background:rgba(10,10,14,0.95);display:flex;align-items:center;justify-content:center;z-index:40;padding:20px;}
  #menuBox{background:linear-gradient(180deg,var(--panel),var(--panel-2));border:1px solid var(--amber-dim);border-radius:12px;padding:32px 36px;max-width:420px;width:100%;text-align:center;}
  #menuBox h1{font-size:30px;color:var(--amber);margin:0 0 26px 0;letter-spacing:1px;}
  #menuBox button{margin-bottom:12px;padding:13px;font-size:15px;}
  #menuBox button:last-child{margin-bottom:0;}

  #devOverlay{position:absolute;inset:0;background:rgba(10,10,14,0.96);display:none;align-items:center;justify-content:center;z-index:41;padding:20px;}
  #devBox{background:linear-gradient(180deg,var(--panel),var(--panel-2));border:1px solid var(--amber-dim);border-radius:12px;padding:32px 36px;max-width:420px;width:100%;text-align:center;position:relative;}
  #devBox h1{font-size:26px;color:var(--amber);margin:0 0 16px 0;}
  #devBox p{font-size:16px;color:#e9dfc7;margin:0;}
  #devBackBtn{position:absolute;top:14px;left:14px;width:auto;padding:6px 14px;font-size:12.5px;}

  #shopOverlay{position:absolute;inset:0;background:rgba(10,10,14,0.96);display:none;align-items:center;justify-content:center;z-index:42;padding:16px;}
  #shopBox{
    background:linear-gradient(180deg,var(--panel),var(--panel-2));border:1px solid var(--amber-dim);border-radius:14px;
    padding:26px 24px 22px 24px;max-width:760px;width:100%;max-height:90vh;overflow-y:auto;position:relative;
    box-shadow:0 12px 40px rgba(0,0,0,0.6);
    animation:shopPopIn .28s cubic-bezier(.2,.9,.3,1.2);
  }
  @keyframes shopPopIn{
    from{ opacity:0; transform:scale(.92) translateY(14px); }
    to{ opacity:1; transform:scale(1) translateY(0); }
  }
  #shopBox h1{font-size:24px;color:var(--amber);text-align:center;margin:0 0 6px 0;}
  #shopGoldRow{text-align:center;font-size:14px;color:#f5d488;margin-bottom:16px;font-weight:700;}
  #shopBackBtn{position:absolute;top:14px;left:14px;width:auto;padding:6px 14px;font-size:12.5px;}

  #shopTabs{display:flex;gap:8px;margin-bottom:18px;border-bottom:1px solid #3a4356;padding-bottom:12px;}
  .shopTabBtn{
    width:auto;flex:1;padding:10px 6px;font-size:12.5px;background:rgba(0,0,0,0.25);
    border:1px solid #3a4356;color:#c9bd9a;transition:background .2s ease,color .2s ease,border-color .2s ease;
  }
  .shopTabBtn.active{background:linear-gradient(180deg,var(--amber-dim),#5c3f18);color:var(--parchment);border-color:var(--amber);}

  #shopGrid{
    display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:14px;
    animation:shopGridFade .25s ease;
  }
  @keyframes shopGridFade{
    from{ opacity:0; transform:translateY(6px); }
    to{ opacity:1; transform:translateY(0); }
  }

  .skinCard{
    background:rgba(0,0,0,0.28);border:1px solid #3a4356;border-radius:10px;padding:12px 10px;text-align:center;
    display:flex;flex-direction:column;align-items:center;gap:8px;position:relative;
    transition:transform .18s ease,border-color .18s ease,box-shadow .18s ease;
  }
  .skinCard:hover{transform:translateY(-3px);border-color:var(--amber-dim);}
  .skinCard.equipped{border-color:var(--amber);box-shadow:0 0 0 2px rgba(232,163,61,0.35) inset;}
  .skinPreview{
    width:72px;height:72px;border-radius:10px;display:flex;align-items:center;justify-content:center;
    font-size:32px;border:1px solid rgba(255,255,255,0.08);
  }
  .skinName{font-size:12.5px;font-weight:700;color:var(--parchment);}
  .skinPrice{font-size:11.5px;color:#c9bd9a;}
  .skinCard button{padding:8px 6px;font-size:11.5px;margin-top:2px;}
  .ownedBadge{
    position:absolute;top:6px;right:6px;background:var(--green);color:#0d1a10;font-size:9.5px;font-weight:800;
    padding:2px 6px;border-radius:10px;
  }
  .equippedBadge{
    position:absolute;top:6px;left:6px;background:var(--amber);color:#2a1c05;font-size:9.5px;font-weight:800;
    padding:2px 6px;border-radius:10px;
  }

  #menuSaveInfo{transition:opacity .2s ease;}

  #towerPopup{position:fixed;background:linear-gradient(180deg,var(--panel),var(--panel-2));border:1px solid var(--amber-dim);
    border-radius:10px;padding:12px 14px;z-index:38;display:none;min-width:170px;box-shadow:0 4px 14px rgba(0,0,0,0.5);}
  #towerPopup h4{margin:0 0 8px 0;font-size:13.5px;color:var(--amber);}
  #towerPopup .tpRow{font-size:12px;color:#c9bd9a;margin:3px 0;display:flex;justify-content:space-between;}
  #towerPopup button{margin-top:8px;padding:8px;font-size:12.5px;}
  #introBox{background:linear-gradient(180deg,var(--panel),var(--panel-2));border:1px solid var(--amber-dim);border-radius:12px;padding:22px 26px;max-width:480px;max-height:88vh;overflow-y:auto;}
  #introBox h1{font-size:24px;color:var(--amber);text-align:center;margin:0 0 12px 0;}
  #introBox h4{font-size:13px;color:var(--amber);margin:14px 0 6px 0;border-bottom:1px solid #3a4356;padding-bottom:4px;}
  #introBox p, #introBox li{font-size:13px;color:#d9d0b8;line-height:1.9;margin:2px 0;}
  #introBox ul{margin:0;padding-right:18px;}
  #introBox button{width:100%;margin-top:16px;padding:12px;font-size:14.5px;background:linear-gradient(180deg,var(--amber-dim),#5c3f18);}

  #tutHighlight{position:fixed;border:2px solid var(--amber);border-radius:8px;box-shadow:0 0 0 9999px rgba(8,10,14,0.8);pointer-events:none;z-index:35;transition:all .25s ease;}
  #tutTooltip{position:fixed;background:linear-gradient(180deg,var(--panel),var(--panel-2));border:1px solid var(--amber-dim);border-radius:10px;padding:12px 14px;max-width:260px;z-index:36;transition:all .25s ease;}
  #tutTooltip p{margin:0 0 10px 0;font-size:13px;color:#e9dfc7;line-height:1.7;}
  #tutTooltip .tutRow{display:flex;justify-content:space-between;align-items:center;gap:8px;}
  #tutTooltip .tutStepNum{font-size:11px;color:#a9a08a;}
  #tutTooltip button{width:auto;padding:6px 14px;font-size:12.5px;}

  ::-webkit-scrollbar{width:8px;}
  ::-webkit-scrollbar-thumb{background:#3a4356;border-radius:4px;}

  /* ---------- mobile / small-screen layout ---------- */
  @media (max-width: 860px){
    #app{flex-direction:column;}
    #sidebar{
      width:100%;min-width:0;max-height:38vh;border-left:none;
      border-bottom:3px solid var(--amber-dim);padding:10px;gap:10px;
    }
    #boardWrap{width:100%;flex:1;min-height:0;}
    .title{font-size:17px;}
    .card h3{font-size:13px;}
    button{font-size:13px;padding:11px 8px;}
    #timerNum{font-size:26px;}
    #roundBadge,#reachedBadge{font-size:12px;padding:6px 10px;}
    #introBox,#menuBox,#devBox{padding:18px 16px;}
    #menuBox h1{font-size:24px;}
    #shopBox{padding:18px 14px;}
    #shopGrid{grid-template-columns:repeat(auto-fill,minmax(130px,1fr));}
  }

  @media (max-width: 860px) and (orientation: landscape){
    #sidebar{max-height:100%;width:230px;min-width:230px;border-bottom:none;border-left:3px solid var(--amber-dim);
      flex-direction:column;overflow-y:auto;}
    #app{flex-direction:row;}
    #boardWrap{width:auto;}
  }

  @media (max-width: 480px){
    .grid2{gap:6px;}
    button{font-size:12px;}
    #fullscreenBtn, #skipTutorialBtn, #showSidebarBtn{font-size:11px !important;padding:7px 10px !important;}
  }
</style>
</head>
<body>
<div id="app">
  <div id="sidebar">
    <div class="title">حصار القلعة</div>
    <div class="sub">دافع عن قاعدتك حتى النهاية</div>
    <button id="hideSidebarBtn">إخفاء القائمة ◀</button>
    <button id="soundToggleBtn">🔊 المؤثرات الصوتية: تشغيل</button>

    <div id="timerWrap" class="card">
      <div id="phaseLabel">مرحلة التحضير</div>
      <div id="timerNum">02:00</div>
      <button id="skipBtn">تخطي المؤقت ⏭</button>
    </div>

    <div class="card" id="resourcesCard">
      <h3>الموارد</h3>
      <div class="row"><span><span class="icon">🌲</span>خشب</span><span class="val" id="woodVal">16</span></div>
      <div class="row"><span><span class="icon">🪨</span>حجر</span><span class="val" id="stoneVal">16</span></div>
      <div class="row"><span><span class="icon">🪙</span>ذهب</span><span class="val" id="goldVal">0</span></div>
    </div>

    <div class="card">
      <h3>العمال (<span id="workerCount">0</span>/30)</h3>
      <div class="grid2">
        <button id="addWoodWorker">عامل خشب<span class="cost" id="woodWorkerCost">مجاني</span><span class="cost" id="woodWorkerCountLabel">العدد: 0</span></button>
        <button id="addStoneWorker">عامل حجر<span class="cost" id="stoneWorkerCost">مجاني</span><span class="cost" id="stoneWorkerCountLabel">العدد: 0</span></button>
      </div>
    </div>

    <div class="card">
      <h3>الأبراج</h3>
      <div class="grid2">
        <button id="buildArrowTower">برج سهام<span class="cost" id="arrowTowerCostLabel">20 خشب</span><span class="cost" id="arrowTowerCountLabel">العدد: 0</span></button>
        <button id="buildStoneTower">برج صخور<span class="cost" id="stoneTowerCostLabel">25 خشب + 10 حجر</span><span class="cost" id="stoneTowerCountLabel">العدد: 0</span></button>
      </div>
    </div>

    <div class="card">
      <h3>الجنود (<span id="soldierCount">0</span>/50)</h3>
      <div class="grid2">
        <button id="addArcher">رامي سهام<span class="cost" id="archerCostLabel">5 خشب + 2 حجر</span><span class="cost" id="archerCountLabel">العدد: 0</span></button>
        <button id="addSwordsman">جندي سيف<span class="cost" id="swordCostLabel">5 حجر + 2 خشب</span><span class="cost" id="swordCountLabel">العدد: 0</span></button>
      </div>
    </div>

    <div class="card" id="hintCard">
      <h3>الحالة</h3>
      <div id="hintText" style="font-size:12.5px;color:#c9bd9a;line-height:1.7;">اختر برجاً ثم اضغط على الخريطة لوضعه.</div>
    </div>
  </div>

  <div id="boardWrap">
    <canvas id="board" width="900" height="640"></canvas>
    <button id="fullscreenBtn" style="position:absolute;top:14px;right:50%;transform:translateX(50%);width:auto;padding:8px 14px;z-index:10;">⛶ ملء الشاشة</button>
    <button id="skipTutorialBtn" style="position:absolute;top:56px;right:50%;transform:translateX(50%);width:auto;padding:6px 14px;z-index:31;display:none;font-size:12px;">تخطي البرنامج التعليمي ⏭</button>
    <button id="showSidebarBtn" style="position:absolute;top:64px;left:14px;width:auto;padding:8px 14px;z-index:10;display:none;">▶ إظهار القائمة</button>
    <div id="roundBadge">الجولة 1</div>
    <div id="reachedBadge">وصل للقلعة: 0 / 5</div>
    <div id="toast"></div>
    <div id="overlay">
      <h1 id="overTitle">سقطت القلعة</h1>
      <p id="overText">وصل 5 أعداء إلى قلعتك.</p>
      <button id="restartBtn">إعادة المحاولة</button>
    </div>

    <div id="mainMenuOverlay">
      <div id="menuBox">
        <h1>🏰 حصار القلعة</h1>
        <div id="menuSaveInfo" style="display:none;font-size:12px;color:#c9bd9a;margin:-14px 0 16px 0;">
          أفضل جولة: <span id="menuBestRound">1</span> &nbsp;|&nbsp; الذهب المدّخر: <span id="menuGoldAmount">0</span> 🪙
        </div>
        <button id="menuContinueBtn" style="display:none;">متابعة اللعب ▶</button>
        <button id="menuNewGameBtn">لعبة جديدة</button>
        <button id="menuPlayBtn">العب</button>
        <button id="menuTutorialBtn">البرنامج التعليمي</button>
        <button id="menuShopBtn">🛒 المتجر</button>
        <button id="menuDevBtn">المطورين</button>
        <button id="menuDeleteSaveBtn" style="display:none;background:linear-gradient(180deg,#5a2422,#3a1615);">حذف بيانات الحفظ 🗑</button>
      </div>
    </div>

    <div id="devOverlay">
      <div id="devBox">
        <button id="devBackBtn">◀ عودة</button>
        <h1>المطورين</h1>
        <p>عبدالعزيز السماري</p>
      </div>
    </div>

    <div id="shopOverlay">
      <div id="shopBox">
        <button id="shopBackBtn">◀ عودة</button>
        <h1>🛒 المتجر</h1>
        <div id="shopGoldRow">رصيدك: <span id="shopGoldAmount">0</span> 🪙</div>

        <div id="shopTabs">
          <button id="shopTabCastle" class="shopTabBtn active">مظاهر القلعة</button>
          <button id="shopTabTower" class="shopTabBtn">مظاهر الأبراج</button>
          <button id="shopTabSoldier" class="shopTabBtn">مظاهر الجنود</button>
        </div>

        <div id="shopGrid"></div>
      </div>
    </div>

    <div id="introOverlay">
      <div id="introBox">
        <h1>🏰 حصار القلعة</h1>
        <p>دافع عن قلعتك في المنتصف ضد موجات متزايدة من الأعداء.</p>

        <h4>الموارد والعمال</h4>
        <ul>
          <li>تبدأ بـ16 خشب و16 حجر</li>
          <li>وظّف عمال خشب أو حجر (حد أقصى 30) ليجمعوا الموارد تلقائياً من الأشجار والصخور</li>
          <li>سعر كل عامل يرتفع 30% مع كل عامل من نفسه</li>
        </ul>

        <h4>الأبراج والجنود</h4>
        <ul>
          <li>ابنِ أبراج سهام أو صخور تهاجم الأعداء تلقائياً ضمن مداها</li>
          <li>جنّد رماة سهام (يبقون في مكانهم) أو جنود سيف (يطاردون أي عدو قريب)</li>
          <li>البناء والتجنيد متاحان فقط في مرحلة التحضير</li>
        </ul>

        <h4>الهجوم</h4>
        <ul>
          <li>مؤقت دقيقتين للتحضير، ويمكنك تخطيه</li>
          <li>بعده يهاجم الأعداء (يزدادون عدداً وسرعة كل جولة)، وأحياناً يظهرون كمجموعات</li>
          <li>إذا وصل 5 أعداء إلى القلعة إجمالاً، تخسر اللعبة</li>
        </ul>

        <button id="startGameBtn">ابدأ اللعب ⚔</button>
      </div>
    </div>

    <div id="tutHighlight" style="display:none;"></div>
    <div id="tutTooltip" style="display:none;">
      <p id="tutText"></p>
      <div class="tutRow">
        <span class="tutStepNum" id="tutStepNum">1 / 5</span>
      </div>
    </div>

    <div id="towerPopup">
      <h4 id="towerPopupTitle">برج</h4>
      <div class="tpRow"><span>المستوى</span><span id="towerPopupLevel">1</span></div>
      <div class="tpRow"><span>الضرر</span><span id="towerPopupDamage">0</span></div>
      <div class="tpRow"><span>المدى</span><span id="towerPopupRange">0</span></div>
      <button id="towerUpgradeBtn">ترقية</button>
    </div>
  </div>
</div>

<script>
(function(){
  const canvas = document.getElementById('board');
  const ctx = canvas.getContext('2d');
  const W = canvas.width, H = canvas.height;
  const BASE = {x: W/2, y: H/2};

  // ---------- sound effects (no background music) ----------
  const Sound = (function(){
    let actx = null;
    let enabled = true;
    try{ const saved = localStorage.getItem('sfxEnabled'); if(saved!==null) enabled = saved==='1'; }catch(e){}

    function ensureCtx(){
      if(!actx){
        try{ actx = new (window.AudioContext||window.webkitAudioContext)(); }catch(e){ actx=null; }
      }
      if(actx && actx.state==='suspended'){ actx.resume(); }
      return actx;
    }

    function tone(freq, dur, type, gainVal, delay, freqEnd){
      const ac = ensureCtx();
      if(!ac || !enabled) return;
      const t0 = ac.currentTime + (delay||0);
      const osc = ac.createOscillator();
      const gain = ac.createGain();
      osc.type = type||'sine';
      osc.frequency.setValueAtTime(freq, t0);
      if(freqEnd){ osc.frequency.exponentialRampToValueAtTime(Math.max(20,freqEnd), t0+dur); }
      gain.gain.setValueAtTime(gainVal||0.15, t0);
      gain.gain.exponentialRampToValueAtTime(0.001, t0+dur);
      osc.connect(gain); gain.connect(ac.destination);
      osc.start(t0); osc.stop(t0+dur+0.02);
    }

    function noise(dur, filterFreq, gainVal, delay){
      const ac = ensureCtx();
      if(!ac || !enabled) return;
      const t0 = ac.currentTime + (delay||0);
      const bufferSize = Math.floor(ac.sampleRate*dur);
      const buffer = ac.createBuffer(1, bufferSize, ac.sampleRate);
      const data = buffer.getChannelData(0);
      for(let i=0;i<bufferSize;i++){ data[i] = Math.random()*2-1; }
      const src = ac.createBufferSource();
      src.buffer = buffer;
      const filt = ac.createBiquadFilter();
      filt.type = 'lowpass';
      filt.frequency.setValueAtTime(filterFreq||1000, t0);
      const gain = ac.createGain();
      gain.gain.setValueAtTime(gainVal||0.2, t0);
      gain.gain.exponentialRampToValueAtTime(0.001, t0+dur);
      src.connect(filt); filt.connect(gain); gain.connect(ac.destination);
      src.start(t0);
    }

    const effects = {
      arrowShot: ()=> tone(900, 0.1, 'triangle', 0.12, 0, 300),
      rockThrow: ()=> noise(0.18, 300, 0.22),
      swordHit: ()=>{ tone(700,0.06,'square',0.14,0,200); noise(0.07,2500,0.12,0.02); },
      enemyHit: ()=> noise(0.08, 900, 0.15),
      enemyDeath: ()=> tone(320,0.3,'sawtooth',0.15,0,70),
      towerBuilt: ()=>{ tone(523,0.14,'triangle',0.15); tone(659,0.16,'triangle',0.15,0.1); },
      towerUpgrade: ()=>{ tone(523,0.12,'triangle',0.14); tone(659,0.12,'triangle',0.14,0.09); tone(784,0.18,'triangle',0.16,0.18); },
      resourceCollect: ()=>{ tone(1050,0.06,'sine',0.1); tone(1300,0.08,'sine',0.1,0.05); },
      waveStart: ()=> tone(110,0.55,'sawtooth',0.16,0,95),
      roundEnd: ()=>{ tone(523,0.16,'triangle',0.14); tone(659,0.16,'triangle',0.14,0.12); tone(784,0.26,'triangle',0.16,0.24); },
      gameLose: ()=> tone(400,0.6,'sawtooth',0.16,0,140),
      buttonClick: ()=> tone(1800,0.03,'square',0.06),
    };

    return {
      play(name){ if(effects[name]) effects[name](); },
      isEnabled(){ return enabled; },
      setEnabled(v){
        enabled = v;
        try{ localStorage.setItem('sfxEnabled', v?'1':'0'); }catch(e){}
      },
      unlock(){ ensureCtx(); }
    };
  })();

  const soundToggleBtn = document.getElementById('soundToggleBtn');
  function refreshSoundBtnLabel(){
    soundToggleBtn.textContent = Sound.isEnabled() ? '🔊 المؤثرات الصوتية: تشغيل' : '🔇 المؤثرات الصوتية: إيقاف';
  }
  refreshSoundBtnLabel();
  soundToggleBtn.addEventListener('click', ()=>{
    Sound.setEnabled(!Sound.isEnabled());
    refreshSoundBtnLabel();
  });
  document.addEventListener('pointerdown', ()=>{ Sound.unlock(); }, {once:true});
  document.addEventListener('click', (ev)=>{
    if(ev.target && ev.target.tagName==='BUTTON' && ev.target.id!=='soundToggleBtn'){ Sound.play('buttonClick'); }
  }, true);

  // ---------- persistent save system (localStorage) ----------
  const SAVE_KEY = 'castleSiegeSave_v1';

  const SKIN_DATA = {
    castle: [
      {id:'wood',   name:'القلعة الخشبية', price:0,   icon:'🏚️', colors:{body:'#41454f', band:'#565b69', crenel:'#666b7a', gate:'#2a2d34', flag:'#b0413e'}},
      {id:'stone',  name:'القلعة الحجرية', price:80,  icon:'🏯', colors:{body:'#5a5f66', band:'#787d84', crenel:'#8a8f96', gate:'#24262b', flag:'#8a8f96'}},
      {id:'royal',  name:'القلعة الملكية', price:200, icon:'🏰', colors:{body:'#2d3a5c', band:'#3f5080', crenel:'#5069a8', gate:'#1a2138', flag:'#d4af37'}},
      {id:'golden', name:'القلعة الذهبية', price:400, icon:'🏆', colors:{body:'#7a5a1e', band:'#a9812c', crenel:'#d4af37', gate:'#3a2a10', flag:'#fff3d0'}},
      {id:'dark',   name:'القلعة المظلمة', price:350, icon:'🌑', colors:{body:'#1c1f26', band:'#2a2e38', crenel:'#3a3f4a', gate:'#0a0b0e', flag:'#7a2020'}},
    ],
    tower: [
      {id:'wood',   name:'برج خشبي', price:0,   icon:'🗼', arrowColor:'#7a4c2c', stoneColor:'#5f6472', roofColor:'#e8a33d'},
      {id:'stone',  name:'برج حجري', price:70,  icon:'🏛️', arrowColor:'#6b6f78', stoneColor:'#54585f', roofColor:'#9aa0a8'},
      {id:'royal',  name:'برج ملكي', price:180, icon:'👑', arrowColor:'#2d3a5c', stoneColor:'#3f5080', roofColor:'#d4af37'},
      {id:'golden', name:'برج ذهبي', price:350, icon:'✨', arrowColor:'#8a6a1e', stoneColor:'#a9812c', roofColor:'#fff3d0'},
      {id:'magic',  name:'برج سحري', price:300, icon:'🔮', arrowColor:'#4a2d6b', stoneColor:'#5e2d6b', roofColor:'#c9a0e0'},
    ],
    soldier: [
      {id:'normal',       name:'جندي عادي',   price:0,   icon:'🙂', archerColor:'#4c8c5b', swordColor:'#8a3230'},
      {id:'knight',       name:'فارس',         price:90,  icon:'🛡️', archerColor:'#3a5a8c', swordColor:'#5a6a8c'},
      {id:'samurai',      name:'ساموراي',      price:220, icon:'⚔️', archerColor:'#8c1a2a', swordColor:'#1a1a1a'},
      {id:'goldenknight', name:'فارس ذهبي',    price:380, icon:'🏅', archerColor:'#a9812c', swordColor:'#d4af37'},
      {id:'royalguard',   name:'حارس ملكي',    price:320, icon:'💂', archerColor:'#2d3a5c', swordColor:'#4a1a1a'},
    ],
  };

  function defaultSaveData(){
    return {
      bestRound: 1,
      gold: 0,
      ownedSkins: { castle:['wood'], tower:['wood'], soldier:['normal'] },
      currentSkins: { castle:'wood', tower:'wood', soldier:'normal' },
      run: null,
    };
  }

  function loadSave(){
    try{
      const raw = localStorage.getItem(SAVE_KEY);
      if(!raw) return null;
      const parsed = JSON.parse(raw);
      const defaults = defaultSaveData();
      return {
        bestRound: parsed.bestRound || defaults.bestRound,
        gold: typeof parsed.gold==='number' ? parsed.gold : defaults.gold,
        ownedSkins: {
          castle: (parsed.ownedSkins && parsed.ownedSkins.castle) || defaults.ownedSkins.castle,
          tower: (parsed.ownedSkins && parsed.ownedSkins.tower) || defaults.ownedSkins.tower,
          soldier: (parsed.ownedSkins && parsed.ownedSkins.soldier) || defaults.ownedSkins.soldier,
        },
        currentSkins: {
          castle: (parsed.currentSkins && parsed.currentSkins.castle) || defaults.currentSkins.castle,
          tower: (parsed.currentSkins && parsed.currentSkins.tower) || defaults.currentSkins.tower,
          soldier: (parsed.currentSkins && parsed.currentSkins.soldier) || defaults.currentSkins.soldier,
        },
        run: parsed.run || null,
      };
    }catch(e){ return null; }
  }

  function hasExistingSave(){
    try{ return localStorage.getItem(SAVE_KEY) !== null; }catch(e){ return false; }
  }

  function hasRunSave(){
    return !!(saveData.run);
  }

  let saveData = loadSave() || defaultSaveData();

  function persistSave(){
    try{ localStorage.setItem(SAVE_KEY, JSON.stringify(saveData)); }catch(e){}
  }

  // ---------- run-state snapshot (saved/loaded through the exact same persistSave mechanism as gold) ----------
  function serializeRunState(){
    return {
      wood: state.wood,
      stone: state.stone,
      round: state.round,
      timer: state.timer,
      phase: state.phase==='combat' ? 'prep' : state.phase, // resume safely in prep, never mid-wave
      reached: state.reached,
      workers: state.workers.map(w=>({ type:w.type, x:w.x, y:w.y, carried:w.carried })),
      soldiers: state.soldiers.map(s=>({ type:s.type, hp:s.hp, maxhp:s.maxhp })),
      towers: state.towers.map(t=>({ kind:t.kind, x:t.x, y:t.y, level:t.level, hp:t.hp, maxhp:t.maxhp, damage:t.damage, range:t.range, rate:t.rate })),
    };
  }

  function persistRunState(){
    saveData.run = serializeRunState();
    persistSave();
  }

  function restoreRunState(run){
    state.wood = run.wood;
    state.stone = run.stone;
    state.round = run.round;
    state.timer = run.timer;
    state.phase = 'prep';
    state.reached = run.reached;
    state.toSpawn = 0;
    state.spawnClock = 0;
    state.enemies = [];

    state.workers = (run.workers||[]).map(w=>{
      const node = nearestNode(w.type);
      node.taken++;
      return { type:w.type, x:w.x, y:w.y, target:node, state:'toResource', carried:w.carried||0, gatherT:0, speed:70 };
    });

    state.soldiers = (run.soldiers||[]).map(s=>({
      type:s.type, x:BASE.x, y:BASE.y, hp:s.hp, maxhp:s.maxhp,
      range: s.type==='archer'?190:32,
      chaseRange: s.type==='archer'?0:150,
      damage: s.type==='archer'?9:18,
      rate: s.type==='archer'?0.9:1.1,
      cd:0, homeX:BASE.x, homeY:BASE.y, noDamageTimer:5, lastAttacker:null,
    }));
    relayoutSoldiers();

    state.towers = (run.towers||[]).map(t=>({
      kind:t.kind, x:t.x, y:t.y, level:t.level||1, hp:t.hp, maxhp:t.maxhp,
      damage:t.damage, range:t.range, rate:t.rate, cd:0, noDamageTimer:5,
    }));
  }

  function getSkin(category, id){
    return SKIN_DATA[category].find(s=>s.id===id) || SKIN_DATA[category][0];
  }

  // ---------- state ----------
  let state = {
    wood: 16, stone: 16, gold: saveData.gold,
    workers: [], maxWorkers: 30,
    soldiers: [], maxSoldiers: 50,
    towers: [],
    enemies: [],
    round: 1,
    reached: 0,
    phase: 'prep', // prep | combat
    timer: 120,
    lastTs: null,
    placing: null, // 'arrow' | 'stone' tower placement mode
    toSpawn: 0,
    spawnClock: 0,
    gameOver: false,
    tutorialActive: false,
  };

  const nodes = []; // resource nodes {type:'wood'|'stone', x,y}
  const treePositions = [
    [180,140],[720,150],[150,470],[740,480],[260,320],[640,330],[440,120]
  ];
  const rockPositions = [
    [110,300],[790,300],[300,540],[590,540],[450,540],[220,80],[680,80]
  ];
  treePositions.forEach(([x,y])=>nodes.push({type:'wood',x,y,taken:0}));
  rockPositions.forEach(([x,y])=>nodes.push({type:'stone',x,y,taken:0}));

  function dist(a,b){return Math.hypot(a.x-b.x,a.y-b.y);}

  function shadeColor(hex, percent){
    const num = parseInt(hex.replace('#',''),16);
    let r = (num>>16) + Math.round(255*percent);
    let g = ((num>>8)&0x00FF) + Math.round(255*percent);
    let b = (num&0x0000FF) + Math.round(255*percent);
    r = Math.max(0,Math.min(255,r));
    g = Math.max(0,Math.min(255,g));
    b = Math.max(0,Math.min(255,b));
    return '#' + (0x1000000 + r*0x10000 + g*0x100 + b).toString(16).slice(1);
  }

  function nearestNode(type){
    let candidates = nodes.filter(n=>n.type===type);
    candidates.sort((a,b)=> (a.taken - b.taken) || (dist(a,BASE)-dist(b,BASE)) );
    return candidates[0];
  }

  // ---------- workers ----------
  function nextWorkerCost(type){
    const n = state.workers.filter(w=>w.type===type).length;
    if(n===0) return 0;
    return Math.ceil(5 * Math.pow(1.3, n-1));
  }

  function addWorker(type){
    if(state.workers.length >= state.maxWorkers){ toast('وصلت للحد الأقصى من العمال (30)'); return; }
    const cost = nextWorkerCost(type);
    if(cost>0){
      if(type==='wood' && state.stone<cost){ toast('لا تملك حجر كافٍ'); return; }
      if(type==='stone' && state.wood<cost){ toast('لا تملك خشب كافٍ'); return; }
      if(type==='wood') state.stone -= cost; else state.wood -= cost;
    }
    const node = nearestNode(type);
    node.taken++;
    const w = {
      type, x: BASE.x, y: BASE.y, target: node,
      state:'toResource', carried:0, gatherT:0, speed:70,
    };
    state.workers.push(w);
    renderCounts();
  }

  function updateWorker(w, dt){
    if(state.phase==='combat'){
      moveToward(w, BASE, dt);
      return;
    }
    if(w.state==='toResource'){
      moveToward(w, w.target, dt);
      if(dist(w,w.target) < 6){ w.state='gathering'; w.gatherT=0; }
    } else if(w.state==='gathering'){
      w.gatherT += dt;
      if(w.gatherT > 1.4){
        w.gatherT = 0; w.carried++;
        if(w.carried >= 5){ w.state='toBase'; }
      }
    } else if(w.state==='toBase'){
      moveToward(w, BASE, dt);
      if(dist(w,BASE) < 10){
        if(w.type==='wood') state.wood += w.carried; else state.stone += w.carried;
        if(w.carried>0) Sound.play('resourceCollect');
        w.carried = 0;
        w.state='toResource';
        renderCounts();
      }
    }
  }

  function moveToward(obj, target, dt){
    const d = dist(obj,target);
    if(d<1) return;
    const spd = obj.speed||70;
    const step = Math.min(d, spd*dt);
    obj.x += (target.x-obj.x)/d*step;
    obj.y += (target.y-obj.y)/d*step;
  }

  // ---------- soldiers ----------
  function guardSlot(index, total){
    const angle = (index/Math.max(total,1))*Math.PI*2;
    const r = 95;
    return {x: BASE.x + Math.cos(angle)*r, y: BASE.y + Math.sin(angle)*r};
  }

  function relayoutSoldiers(){
    state.soldiers.forEach((s,i)=>{
      const slot = guardSlot(i, state.soldiers.length);
      s.homeX = slot.x; s.homeY = slot.y;
    });
  }

  function soldierCost(type){
    const n = state.soldiers.filter(s=>s.type===type).length;
    const mult = Math.pow(1.2, n);
    const base = type==='archer' ? {wood:5,stone:2} : {wood:2,stone:5};
    return {wood: Math.ceil(base.wood*mult), stone: Math.ceil(base.stone*mult)};
  }

  function addSoldier(type){
    if(state.phase!=='prep'){ toast('لا يمكن التجنيد أثناء الهجوم'); return; }
    if(state.soldiers.length >= state.maxSoldiers){ toast('وصلت للحد الأقصى من الجنود (50)'); return; }
    const costs = soldierCost(type);
    if(state.wood < costs.wood || state.stone < costs.stone){ toast('لا تملك موارد كافية'); return; }
    state.wood -= costs.wood; state.stone -= costs.stone;
    const s = {
      type, x:BASE.x, y:BASE.y, hp: type==='archer'?30:60, maxhp: type==='archer'?30:60,
      range: type==='archer'?190:32,
      chaseRange: type==='archer'?0:150,
      damage: type==='archer'?9:18,
      rate: type==='archer'?0.9:1.1,
      cd:0, homeX:BASE.x, homeY:BASE.y,
    };
    state.soldiers.push(s);
    relayoutSoldiers();
    renderCounts();
  }

  function updateSoldier(s, dt){
    if(s.noDamageTimer===undefined) s.noDamageTimer = 5;
    s.noDamageTimer += dt;
    if(s.noDamageTimer >= 5 && s.hp < s.maxhp){
      s.hp = Math.min(s.maxhp, s.hp + s.maxhp*0.05*dt);
    }
    if(s.type==='swordsman'){
      let target=null, best=Infinity;
      if(s.lastAttacker && state.enemies.includes(s.lastAttacker) && s.lastAttacker.hp>0){
        target = s.lastAttacker;
      } else {
        s.lastAttacker = null;
        for(const e of state.enemies){
          const d = dist(s,e);
          if(d<=s.chaseRange && d<best){ best=d; target=e; }
        }
      }
      if(target){
        if(dist(s,target) > s.range) moveToward(s,target,dt);
      } else {
        const homeDist = Math.hypot(s.x-s.homeX, s.y-s.homeY);
        if(homeDist>4){ moveToward(s, {x:s.homeX,y:s.homeY}, dt); }
      }
    } else {
      const homeDist = Math.hypot(s.x-s.homeX, s.y-s.homeY);
      if(homeDist>4){ moveToward(s, {x:s.homeX,y:s.homeY}, dt); }
    }
    s.cd -= dt;
    if(s.cd<=0){
      let target=null, best=Infinity;
      for(const e of state.enemies){
        const d = dist(s,e);
        if(d<=s.range && d<best){ best=d; target=e; }
      }
      if(target){
        target.hp -= s.damage; s.cd = s.rate; spawnShot(s,target);
        Sound.play(s.type==='archer' ? 'arrowShot' : 'swordHit');
        if(target.hp<=0){ awardGoldForKill(target); } else { Sound.play('enemyHit'); }
      }
    }
  }

  // ---------- towers ----------
  function towerCost(kind){
    const n = state.towers.filter(t=>t.kind===kind).length;
    const mult = Math.pow(1.3, n);
    const base = kind==='arrow' ? {wood:20,stone:0} : {wood:25,stone:10};
    return {wood: Math.ceil(base.wood*mult), stone: Math.ceil(base.stone*mult)};
  }

  const towerUpgradeBase = { arrow:{wood:10,stone:0}, stone:{wood:12,stone:5} };
  const TOWER_MAX_LEVEL = 5;
  function towerUpgradeCost(t){
    const mult = Math.pow(2, t.level-1);
    const base = towerUpgradeBase[t.kind];
    return {wood: Math.ceil(base.wood*mult), stone: Math.ceil(base.stone*mult)};
  }

  function upgradeTower(t){
    if(t.level >= TOWER_MAX_LEVEL){ toast('البرج وصل للحد الأقصى للمستوى'); return; }
    const cost = towerUpgradeCost(t);
    if(state.wood<cost.wood || state.stone<cost.stone){ toast('لا تملك موارد كافية للترقية'); return; }
    state.wood -= cost.wood; state.stone -= cost.stone;
    t.level++;
    t.damage = Math.ceil(t.damage*1.2);
    t.range = Math.round(t.range*1.05);
    t.rate = Math.max(0.2, +(t.rate*0.9).toFixed(2));
    t.maxhp = Math.ceil(t.maxhp*1.15);
    t.hp = t.maxhp;
    Sound.play('towerUpgrade');
    renderCounts();
    updateTowerPopup();
  }

  function startPlacing(kind){
    if(state.phase!=='prep'){ toast('لا يمكن البناء أثناء الهجوم'); return; }
    const cost = towerCost(kind);
    if(state.wood<cost.wood || state.stone<cost.stone){ toast('لا تملك موارد كافية'); return; }
    state.placing = kind;
    document.getElementById('hintText').textContent = 'اضغط على مكان في الخريطة لوضع البرج (بعيداً عن القلعة مباشرة).';
    document.getElementById('buildArrowTower').classList.toggle('active', kind==='arrow');
    document.getElementById('buildStoneTower').classList.toggle('active', kind==='stone');
  }

  function placeTower(x,y){
    const kind = state.placing;
    if(!kind) return;
    if(dist({x,y},BASE) < 60){ toast('بعيد قليلاً عن القلعة'); return; }
    for(const t of state.towers){
      if(dist({x,y},t) < 45){ toast('يوجد برج هنا بالفعل، اختر مكاناً آخر'); return; }
    }
    const cost = towerCost(kind);
    if(state.wood<cost.wood || state.stone<cost.stone){ toast('لا تملك موارد كافية'); state.placing=null; clearActive(); return; }
    state.wood -= cost.wood; state.stone -= cost.stone;
    const t = kind==='arrow'
      ? {kind,x,y,range:200,damage:7,rate:0.55,cd:0,hp:60,maxhp:60,level:1}
      : {kind,x,y,range:150,damage:26,rate:1.5,cd:0,hp:110,maxhp:110,level:1};
    state.towers.push(t);
    state.placing = null;
    clearActive();
    document.getElementById('hintText').textContent = 'اختر برجاً ثم اضغط على الخريطة لوضعه.';
    Sound.play('towerBuilt');
    renderCounts();
  }

  function clearActive(){
    document.getElementById('buildArrowTower').classList.remove('active');
    document.getElementById('buildStoneTower').classList.remove('active');
  }

  function updateTower(t, dt){
    if(t.noDamageTimer===undefined) t.noDamageTimer = 5;
    t.noDamageTimer += dt;
    if(t.noDamageTimer >= 5 && t.hp < t.maxhp){
      t.hp = Math.min(t.maxhp, t.hp + t.maxhp*0.05*dt);
    }
    t.cd -= dt;
    if(t.cd<=0){
      let target=null, best=Infinity;
      for(const e of state.enemies){
        const d = dist(t,e);
        if(d<=t.range && d<best){ best=d; target=e; }
      }
      if(target){
        target.hp -= t.damage; t.cd = t.rate; spawnShot(t,target);
        Sound.play(t.kind==='arrow' ? 'arrowShot' : 'rockThrow');
        if(target.hp<=0){ awardGoldForKill(target); } else { Sound.play('enemyHit'); }
      }
    }
  }

  // ---------- enemies ----------
  function enemiesForRound(r){ return 7 + 3*(r-1); }

  function awardGoldForKill(e){
    if(e.rewarded) return;
    e.rewarded = true;
    const goldAmount = Math.max(1, Math.round(2 + state.round*0.6));
    state.gold += goldAmount;
    renderCounts();
    Sound.play('enemyDeath');
  }

  function beginCombat(){
    state.phase = 'combat';
    state.toSpawn = enemiesForRound(state.round);
    state.spawnClock = 0;
    Sound.play('waveStart');
    toast('الجولة ' + state.round + ': ' + state.toSpawn + ' أعداء قادمون! العمال يحتمون بالقلعة');
  }

  function makeEnemyAt(x,y){
    const hpBonus = Math.floor(state.round/2)*5;
    const baseSpeed = 34+Math.random()*10;
    const speedMult = Math.min(1 + (state.round-1)*0.12, 5);
    const isArcher = state.round>5 && Math.random()<0.35;
    const archerHp = 22+hpBonus;
    const archerDamage = 4+Math.floor(state.round/3);
    return {
      x,y,isArcher,
      hp: isArcher ? archerHp : archerHp*2,
      maxhp: isArcher ? archerHp : archerHp*2,
      speed: baseSpeed*speedMult*(isArcher?0.9:1),
      attackRange: isArcher ? 170 : 42,
      damage: isArcher ? archerDamage : archerDamage*2,
      rate: isArcher ? 1.3 : 1.0,
      cd:0
    };
  }

  function spawnEnemy(){
    const edge = Math.floor(Math.random()*4);
    let x,y;
    if(edge===0){x=Math.random()*W; y=-20;}
    else if(edge===1){x=Math.random()*W; y=H+20;}
    else if(edge===2){x=-20; y=Math.random()*H;}
    else {x=W+20; y=Math.random()*H;}
    state.enemies.push(makeEnemyAt(x,y));
  }

  function spawnEnemyGroup(n){
    const edge = Math.floor(Math.random()*4);
    let x,y;
    if(edge===0){x=Math.random()*W; y=-20;}
    else if(edge===1){x=Math.random()*W; y=H+20;}
    else if(edge===2){x=-20; y=Math.random()*H;}
    else {x=W+20; y=Math.random()*H;}
    for(let i=0;i<n;i++){
      const ox = (Math.random()-0.5)*50;
      const oy = (Math.random()-0.5)*50;
      state.enemies.push(makeEnemyAt(x+ox, y+oy));
    }
  }

  function updateEnemy(e, dt){
    if(!e.isArcher){
      let target=null, targetType=null, best=Infinity;
      for(const s of state.soldiers){
        const d = dist(e,s);
        if(d<best){ best=d; target=s; targetType='soldier'; }
      }
      for(const t of state.towers){
        const d = dist(e,t);
        if(d<best){ best=d; target=t; targetType='tower'; }
      }
      const dBase = dist(e,BASE);
      if(dBase<best){ target=null; targetType='base'; best=dBase; }

      if(targetType==='base'){
        moveToward(e, BASE, dt);
        if(dist(e,BASE) < 24){
          state.reached++;
          e.dead = true;
          renderCounts();
          if(state.reached >= 5){ endGame(false); }
        }
        return;
      }

      if(dist(e,target) <= e.attackRange){
        e.cd -= dt;
        if(e.cd<=0){
          target.hp -= e.damage;
          if(targetType==='tower') target.noDamageTimer = 0;
          if(targetType==='soldier'){ target.noDamageTimer = 0; target.lastAttacker = e; }
          e.cd = e.rate;
          spawnShot(e,target);
          Sound.play('swordHit');
          if(target.hp<=0){
            if(targetType==='soldier'){
              state.soldiers = state.soldiers.filter(s=>s!==target);
              relayoutSoldiers();
            } else {
              state.towers = state.towers.filter(t=>t!==target);
            }
            renderCounts();
          }
        }
      } else {
        moveToward(e, target, dt);
      }
      return;
    }

    let target=null, best=Infinity, targetType=null;
    for(const s of state.soldiers){
      const d = dist(e,s);
      if(d<=e.attackRange && d<best){ best=d; target=s; targetType='soldier'; }
    }
    for(const t of state.towers){
      const d = dist(e,t);
      if(d<=e.attackRange && d<best){ best=d; target=t; targetType='tower'; }
    }
    if(target){
      e.cd -= dt;
      if(e.cd<=0){
        target.hp -= e.damage;
        if(targetType==='tower') target.noDamageTimer = 0;
        if(targetType==='soldier'){ target.noDamageTimer = 0; target.lastAttacker = e; }
        e.cd = e.rate;
        spawnShot(e,target);
        Sound.play('arrowShot');
        if(target.hp<=0){
          if(targetType==='soldier'){
            state.soldiers = state.soldiers.filter(s=>s!==target);
            relayoutSoldiers();
          } else {
            state.towers = state.towers.filter(t=>t!==target);
          }
          renderCounts();
        }
      }
      return;
    }
    moveToward(e, BASE, dt);
    if(dist(e,BASE) < 24){
      state.reached++;
      e.dead = true;
      renderCounts();
      if(state.reached >= 5){ endGame(false); }
    }
  }

  // ---------- shots (visual only) ----------
  let shots = [];
  function spawnShot(from,to){
    shots.push({x1:from.x,y1:from.y,x2:to.x,y2:to.y,life:0.12});
  }

  // ---------- game loop ----------
  function tick(ts){
    if(state.gameOver) return;
    if(state.lastTs==null) state.lastTs = ts;
    let dt = (ts - state.lastTs)/1000;
    dt = Math.min(dt, 0.05);
    state.lastTs = ts;

    if(state.autoSaveClock===undefined) state.autoSaveClock = 0;
    state.autoSaveClock += dt;
    if(state.autoSaveClock >= 2){
      state.autoSaveClock = 0;
      persistRunState();
    }

    if(state.phase==='prep'){
      state.timer -= dt;
      if(state.timer<=0){ state.timer=0; beginCombat(); }
    } else if(state.phase==='combat'){
      state.spawnClock -= dt;
      if(state.toSpawn>0 && state.spawnClock<=0){
        if(state.toSpawn>=3 && Math.random()<0.3){
          const groupSize = Math.min(5, state.toSpawn);
          spawnEnemyGroup(groupSize);
          state.toSpawn -= groupSize;
          state.spawnClock = 1.5;
        } else {
          spawnEnemy(); state.toSpawn--; state.spawnClock = 0.9;
        }
      }
      state.enemies = state.enemies.filter(e=> !e.dead && e.hp>0);
      if(state.toSpawn<=0 && state.enemies.length===0){
        state.phase='prep';
        state.round++;
        state.timer=120;
        state.workers.forEach(w=>{ w.state='toResource'; w.gatherT=0; });
        if(state.round > saveData.bestRound){ saveData.bestRound = state.round; persistSave(); }
        Sound.play('roundEnd');
        toast('صمدت القاعدة! استعد للجولة ' + state.round);
      }
    }

    state.workers.forEach(w=>updateWorker(w,dt));
    state.soldiers.forEach(s=>updateSoldier(s,dt));
    state.towers.forEach(t=>updateTower(t,dt));
    state.enemies.forEach(e=>updateEnemy(e,dt));
    shots.forEach(s=>s.life-=dt);
    shots = shots.filter(s=>s.life>0);

    updateHud();
    checkTutorialProgress();
    if(selectedTower) updateTowerPopup();
    draw();
    requestAnimationFrame(tick);
  }

  let tutorialRequested = false;
  let continuingRun = false;
  let gameStarted = false;

  document.getElementById('sidebar').style.display = 'none';
  document.getElementById('roundBadge').style.display = 'none';
  document.getElementById('reachedBadge').style.display = 'none';

  function enterGame(){
    document.getElementById('mainMenuOverlay').style.display='none';
    document.getElementById('introOverlay').style.display='none';
    document.getElementById('sidebar').style.display = 'flex';
    document.getElementById('roundBadge').style.display = 'block';
    document.getElementById('reachedBadge').style.display = 'block';
    if(continuingRun && saveData.run){
      restoreRunState(saveData.run);
    }
    continuingRun = false;
    gameStarted = true;
    renderCounts();
    state.lastTs = null;
    requestAnimationFrame(tick);
    if(tutorialRequested) startTutorial();
  }

  document.getElementById('startGameBtn').onclick = ()=>{
    enterGame();
  };

  document.getElementById('menuPlayBtn').onclick = ()=>{
    tutorialRequested = false;
    continuingRun = false;
    document.getElementById('mainMenuOverlay').style.display='none';
    document.getElementById('introOverlay').style.display='flex';
  };
  document.getElementById('menuTutorialBtn').onclick = ()=>{
    tutorialRequested = true;
    continuingRun = false;
    document.getElementById('mainMenuOverlay').style.display='none';
    document.getElementById('introOverlay').style.display='flex';
  };
  document.getElementById('menuDevBtn').onclick = ()=>{
    document.getElementById('mainMenuOverlay').style.display='none';
    document.getElementById('devOverlay').style.display='flex';
  };
  document.getElementById('devBackBtn').onclick = ()=>{
    document.getElementById('devOverlay').style.display='none';
    document.getElementById('mainMenuOverlay').style.display='flex';
  };

  // ---------- main menu save-state UI (continue / new game / delete save) ----------
  function refreshMenuSaveUI(){
    const exists = hasExistingSave();
    const continueBtn = document.getElementById('menuContinueBtn');
    const deleteBtn = document.getElementById('menuDeleteSaveBtn');
    const saveInfo = document.getElementById('menuSaveInfo');
    continueBtn.style.display = hasRunSave() ? 'block' : 'none';
    if(exists){
      deleteBtn.style.display = 'block';
      saveInfo.style.display = 'block';
      document.getElementById('menuBestRound').textContent = saveData.bestRound;
      document.getElementById('menuGoldAmount').textContent = saveData.gold;
    } else {
      deleteBtn.style.display = 'none';
      saveInfo.style.display = 'none';
    }
  }
  refreshMenuSaveUI();

  document.getElementById('menuContinueBtn').onclick = ()=>{
    tutorialRequested = false;
    continuingRun = true;
    enterGame();
  };

  document.getElementById('menuNewGameBtn').onclick = ()=>{
    saveData.run = null;
    persistSave();
    state.gold = saveData.gold;
    gameStarted = false;
    renderCounts();
    refreshMenuSaveUI();
    tutorialRequested = false;
    continuingRun = false;
    document.getElementById('mainMenuOverlay').style.display='none';
    document.getElementById('introOverlay').style.display='flex';
  };

  document.getElementById('menuDeleteSaveBtn').onclick = ()=>{
    const confirmed = window.confirm('هل أنت متأكد من حذف بيانات الحفظ؟ سيتم فقدان أفضل جولة والمظاهر المشتراة والذهب المدّخر والتقدم الحالي نهائياً.');
    if(!confirmed) return;
    try{ localStorage.removeItem(SAVE_KEY); }catch(e){}
    saveData = defaultSaveData();
    state.gold = saveData.gold;
    gameStarted = false;
    continuingRun = false;
    renderCounts();
    refreshMenuSaveUI();
    toast('تم حذف بيانات الحفظ');
  };

  // ---------- shop ----------
  let shopCurrentTab = 'castle';

  function skinPreviewStyle(category, skin){
    if(category==='castle'){ return 'background:linear-gradient(160deg,'+skin.colors.band+','+skin.colors.body+');'; }
    if(category==='tower'){ return 'background:linear-gradient(160deg,'+skin.roofColor+','+skin.arrowColor+');'; }
    return 'background:linear-gradient(160deg,'+skin.archerColor+','+skin.swordColor+');';
  }

  function renderShop(category){
    shopCurrentTab = category;
    document.getElementById('shopTabCastle').classList.toggle('active', category==='castle');
    document.getElementById('shopTabTower').classList.toggle('active', category==='tower');
    document.getElementById('shopTabSoldier').classList.toggle('active', category==='soldier');
    document.getElementById('shopGoldAmount').textContent = saveData.gold;

    const grid = document.getElementById('shopGrid');
    grid.innerHTML = '';
    grid.style.animation = 'none';
    grid.offsetHeight; // force reflow to restart animation
    grid.style.animation = '';

    SKIN_DATA[category].forEach(skin=>{
      const owned = saveData.ownedSkins[category].includes(skin.id);
      const equipped = saveData.currentSkins[category] === skin.id;

      const card = document.createElement('div');
      card.className = 'skinCard' + (equipped ? ' equipped' : '');

      if(owned){
        const badge = document.createElement('div');
        badge.className = 'ownedBadge';
        badge.textContent = 'تم الشراء';
        card.appendChild(badge);
      }
      if(equipped){
        const eqBadge = document.createElement('div');
        eqBadge.className = 'equippedBadge';
        eqBadge.textContent = 'قيد الاستخدام';
        card.appendChild(eqBadge);
      }

      const preview = document.createElement('div');
      preview.className = 'skinPreview';
      preview.setAttribute('style', skinPreviewStyle(category, skin));
      preview.textContent = skin.icon;
      card.appendChild(preview);

      const name = document.createElement('div');
      name.className = 'skinName';
      name.textContent = skin.name;
      card.appendChild(name);

      const price = document.createElement('div');
      price.className = 'skinPrice';
      price.textContent = skin.price===0 ? 'مجاني' : (skin.price + ' 🪙');
      card.appendChild(price);

      const actionBtn = document.createElement('button');
      if(equipped){
        actionBtn.textContent = 'مستخدم حالياً';
        actionBtn.disabled = true;
      } else if(owned){
        actionBtn.textContent = 'استخدام';
        actionBtn.onclick = ()=> useSkin(category, skin.id);
      } else {
        actionBtn.textContent = 'شراء (' + skin.price + ' 🪙)';
        actionBtn.disabled = saveData.gold < skin.price;
        actionBtn.onclick = ()=> buySkin(category, skin.id);
      }
      card.appendChild(actionBtn);

      grid.appendChild(card);
    });
  }

  function buySkin(category, skinId){
    const skin = getSkin(category, skinId);
    if(saveData.ownedSkins[category].includes(skinId)) return;
    if(saveData.gold < skin.price){ toast('لا تملك ذهباً كافياً'); return; }
    saveData.gold -= skin.price;
    saveData.ownedSkins[category].push(skinId);
    state.gold = saveData.gold;
    persistSave();
    renderCounts();
    Sound.play('towerBuilt');
    renderShop(category);
  }

  function useSkin(category, skinId){
    if(!saveData.ownedSkins[category].includes(skinId)) return;
    saveData.currentSkins[category] = skinId;
    persistSave();
    renderShop(category);
  }

  document.getElementById('menuShopBtn').onclick = ()=>{
    document.getElementById('mainMenuOverlay').style.display='none';
    document.getElementById('shopOverlay').style.display='flex';
    renderShop(shopCurrentTab);
  };
  document.getElementById('shopBackBtn').onclick = ()=>{
    document.getElementById('shopOverlay').style.display='none';
    document.getElementById('mainMenuOverlay').style.display='flex';
    refreshMenuSaveUI();
  };
  document.getElementById('shopTabCastle').onclick = ()=> renderShop('castle');
  document.getElementById('shopTabTower').onclick = ()=> renderShop('tower');
  document.getElementById('shopTabSoldier').onclick = ()=> renderShop('soldier');

  // ---------- tutorial ----------
  const tutorialSteps = [
    {selector:'#addWoodWorker', text:'اضغط هنا لتوظيف أول عامل خشب — سيتوجه تلقائياً لأقرب شجرة ويبدأ الجمع.', check:()=> state.workers.length>=1},
    {selector:'#buildArrowTower', text:'اضغط لاختيار برج السهام، ثم اضغط مكاناً في الخريطة بعيداً عن القلعة لوضعه.', check:()=> state.towers.length>=1},
    {selector:'#addArcher', text:'جنّد رامي سهام أو جندي سيف للدفاع عن قلعتك.', check:()=> state.soldiers.length>=1},
    {selector:'#skipBtn', text:'انتظر انتهاء المؤقت أو اضغط تخطي المؤقت لبدء الهجوم الأول.', check:()=> state.phase==='combat'},
    {selector:'#boardWrap', text:'دافع عن قلعتك الآن! سيستمر هذا الشرح حتى تصمد أمام الهجوم الأول بالكامل.', check:()=> state.phase==='prep' && state.round>=2},
  ];
  let tutStep = 0;

  function positionTutorial(){
    const step = tutorialSteps[tutStep];
    const el = document.querySelector(step.selector);
    if(!el) return;
    const rect = el.getBoundingClientRect();
    const hl = document.getElementById('tutHighlight');
    hl.style.top = (rect.top-6)+'px';
    hl.style.left = (rect.left-6)+'px';
    hl.style.width = (rect.width+12)+'px';
    hl.style.height = (rect.height+12)+'px';

    const tip = document.getElementById('tutTooltip');
    document.getElementById('tutText').textContent = step.text;
    document.getElementById('tutStepNum').textContent = (tutStep+1) + ' / ' + tutorialSteps.length;

    tip.style.display = 'block';
    const tipW = 260;
    let top = rect.bottom + 12;
    let left = rect.left + rect.width/2 - tipW/2;
    if(top + 100 > window.innerHeight){ top = rect.top - 110; }
    if(left < 10) left = 10;
    if(left + tipW > window.innerWidth-10) left = window.innerWidth-10-tipW;
    tip.style.top = top+'px';
    tip.style.left = left+'px';
  }

  function checkTutorialProgress(){
    if(!state.tutorialActive) return;
    const step = tutorialSteps[tutStep];
    if(step.check()){
      tutStep++;
      if(tutStep >= tutorialSteps.length){ endTutorial(); return; }
      positionTutorial();
    } else {
      positionTutorial();
    }
  }

  function startTutorial(){
    tutStep = 0;
    state.tutorialActive = true;
    document.getElementById('tutHighlight').style.display = 'block';
    document.getElementById('tutTooltip').style.display = 'block';
    document.getElementById('skipTutorialBtn').style.display = 'block';
    positionTutorial();
  }

  function endTutorial(){
    state.tutorialActive = false;
    document.getElementById('tutHighlight').style.display = 'none';
    document.getElementById('tutTooltip').style.display = 'none';
    document.getElementById('skipTutorialBtn').style.display = 'none';
  }

  document.getElementById('skipTutorialBtn').onclick = endTutorial;

  // ---------- drawing ----------
  function draw(){
    ctx.clearRect(0,0,W,H);

    // ground texture dots
    ctx.save();
    ctx.globalAlpha = 0.15;
    for(let i=0;i<40;i++){
      ctx.fillStyle = i%2? '#3a4a2c':'#2c3a20';
      ctx.beginPath();
      ctx.arc((i*173)%W, (i*97)%H, 2, 0, 7);
      ctx.fill();
    }
    ctx.restore();

    // resource nodes
    nodes.forEach(n=>{
      if(n.type==='wood'){
        ctx.fillStyle = 'rgba(0,0,0,0.25)';
        ctx.beginPath(); ctx.ellipse(n.x,n.y+16,14,5,0,0,7); ctx.fill();
        ctx.fillStyle = '#6b3f21';
        ctx.fillRect(n.x-3,n.y+4,6,14);
        ctx.fillStyle = '#264d24';
        ctx.beginPath(); ctx.arc(n.x,n.y+2,17,0,7); ctx.fill();
        ctx.fillStyle = '#356b34';
        ctx.beginPath(); ctx.arc(n.x-5,n.y-4,13,0,7); ctx.fill();
        ctx.fillStyle = '#4c8c48';
        ctx.beginPath(); ctx.arc(n.x+4,n.y-9,10,0,7); ctx.fill();
      } else {
        ctx.fillStyle = 'rgba(0,0,0,0.25)';
        ctx.beginPath(); ctx.ellipse(n.x,n.y+13,15,4,0,0,7); ctx.fill();
        ctx.fillStyle = '#68666e';
        ctx.beginPath();
        ctx.moveTo(n.x-14,n.y+10); ctx.lineTo(n.x-6,n.y-12); ctx.lineTo(n.x+8,n.y-10);
        ctx.lineTo(n.x+14,n.y+8); ctx.closePath(); ctx.fill();
        ctx.strokeStyle='#454851'; ctx.stroke();
        ctx.fillStyle = 'rgba(160,164,172,0.55)';
        ctx.beginPath();
        ctx.moveTo(n.x-6,n.y-12); ctx.lineTo(n.x+2,n.y-8); ctx.lineTo(n.x-2,n.y-2); ctx.closePath(); ctx.fill();
      }
    });

    // towers
    const towerSkin = getSkin('tower', saveData.currentSkins.tower);
    state.towers.forEach(t=>{
      const lvl = t.level || 1;
      const bodyH = 40 + (lvl-1)*4;
      const bodyTop = t.y-24-(lvl-1)*4;
      const roofTip = t.y-40-(lvl-1)*7;
      const bodyColor = t.kind==='arrow' ? towerSkin.arrowColor : towerSkin.stoneColor;
      const trimColor = shadeColor(bodyColor, 0.18);
      const turretColor = shadeColor(bodyColor, -0.15);

      ctx.strokeStyle = 'rgba(232,163,61,0.12)';
      ctx.beginPath(); ctx.arc(t.x,t.y,t.range,0,7); ctx.stroke();

      if(lvl>=5){
        const grad = ctx.createRadialGradient(t.x,t.y-10,4,t.x,t.y-10,50);
        grad.addColorStop(0,'rgba(232,163,61,0.35)');
        grad.addColorStop(1,'rgba(232,163,61,0)');
        ctx.fillStyle = grad;
        ctx.beginPath(); ctx.arc(t.x,t.y-10,50,0,7); ctx.fill();
      }

      ctx.fillStyle = 'rgba(0,0,0,0.25)';
      ctx.beginPath(); ctx.ellipse(t.x,t.y+18,16,5,0,0,7); ctx.fill();

      if(lvl>=3){
        ctx.fillStyle = turretColor;
        ctx.fillRect(t.x-19,bodyTop+6,7,bodyH-6);
        ctx.fillRect(t.x+12,bodyTop+6,7,bodyH-6);
      }

      ctx.fillStyle = bodyColor;
      ctx.fillRect(t.x-14,bodyTop,28,bodyH);
      ctx.fillStyle = trimColor;
      ctx.fillRect(t.x-14,bodyTop,28,6);

      if(lvl>=3){
        ctx.fillStyle = trimColor;
        for(let i=-1;i<=1;i++){ ctx.fillRect(t.x-14+ (i+1)*9 -3, bodyTop-6, 6, 6); }
      }

      if(lvl>=4){
        ctx.strokeStyle = '#e8c37a'; ctx.lineWidth = 1.5;
        ctx.strokeRect(t.x-14,bodyTop,28,bodyH);
      }

      ctx.fillStyle = lvl>=5 ? shadeColor(towerSkin.roofColor,0.15) : towerSkin.roofColor;
      ctx.beginPath(); ctx.moveTo(t.x-16,bodyTop); ctx.lineTo(t.x,roofTip); ctx.lineTo(t.x+16,bodyTop); ctx.closePath(); ctx.fill();

      if(lvl>=5){
        ctx.fillStyle = '#fff3d0';
        ctx.beginPath(); ctx.arc(t.x,roofTip+6,3.5,0,7); ctx.fill();
      }

      ctx.fillStyle = '#c9862e';
      ctx.fillRect(t.x-2,roofTip,4,8);
      if(lvl>=2){
        ctx.fillStyle = t.kind==='arrow' ? '#b0413e' : towerSkin.roofColor;
        ctx.beginPath();
        ctx.moveTo(t.x+2,roofTip+2); ctx.lineTo(t.x+14,roofTip+6); ctx.lineTo(t.x+2,roofTip+10); ctx.closePath(); ctx.fill();
      }

      const w=26;
      ctx.fillStyle='#222'; ctx.fillRect(t.x-w/2, roofTip-8, w, 4);
      ctx.fillStyle='#e8a33d'; ctx.fillRect(t.x-w/2, roofTip-8, w*Math.max(0,t.hp/t.maxhp), 4);
      ctx.fillStyle='#e9dfc7'; ctx.font='9px Tajawal';
      ctx.fillText('Lv'+lvl, t.x-8, roofTip-11);
    });

    // base / castle
    const castleSkin = getSkin('castle', saveData.currentSkins.castle);
    ctx.fillStyle = 'rgba(0,0,0,0.3)';
    ctx.beginPath(); ctx.ellipse(BASE.x,BASE.y+40,50,10,0,0,7); ctx.fill();
    ctx.fillStyle = castleSkin.colors.body;
    ctx.fillRect(BASE.x-45, BASE.y-35, 90, 70);
    ctx.fillStyle = castleSkin.colors.band;
    ctx.fillRect(BASE.x-45, BASE.y-35, 90, 10);
    ctx.fillStyle = castleSkin.colors.crenel;
    for(let i=-1;i<=1;i++){
      ctx.fillRect(BASE.x-45+ (i+1)*30 -6, BASE.y-48, 12, 16);
    }
    ctx.fillStyle = castleSkin.colors.gate;
    ctx.beginPath();
    ctx.moveTo(BASE.x-12,BASE.y+35); ctx.lineTo(BASE.x-12,BASE.y+6);
    ctx.quadraticCurveTo(BASE.x,BASE.y-4,BASE.x+12,BASE.y+6);
    ctx.lineTo(BASE.x+12,BASE.y+35); ctx.closePath(); ctx.fill();
    ctx.strokeStyle = castleSkin.colors.flag;
    ctx.beginPath(); ctx.moveTo(BASE.x,BASE.y-48); ctx.lineTo(BASE.x,BASE.y-64); ctx.stroke();
    ctx.fillStyle = castleSkin.colors.flag;
    ctx.beginPath(); ctx.moveTo(BASE.x,BASE.y-64); ctx.lineTo(BASE.x+16,BASE.y-58); ctx.lineTo(BASE.x,BASE.y-52); ctx.closePath(); ctx.fill();
    ctx.strokeStyle='rgba(176,65,62,0.15)';
    ctx.beginPath(); ctx.arc(BASE.x,BASE.y,24,0,7); ctx.stroke();

    // workers
    state.workers.forEach(w=>{
      const bodyColor = w.type==='wood' ? '#7a5230' : '#6b6f78';
      ctx.fillStyle = 'rgba(0,0,0,0.25)';
      ctx.beginPath(); ctx.ellipse(w.x,w.y+8,6,2.5,0,0,7); ctx.fill();
      ctx.fillStyle = bodyColor;
      ctx.beginPath(); ctx.moveTo(w.x-4,w.y+7); ctx.lineTo(w.x-3.5,w.y-1);
      ctx.quadraticCurveTo(w.x,w.y-5,w.x+3.5,w.y-1); ctx.lineTo(w.x+4,w.y+7); ctx.closePath(); ctx.fill();
      ctx.fillStyle = '#e0c9a0';
      ctx.beginPath(); ctx.arc(w.x,w.y-7,4,0,7); ctx.fill();
      if(w.type==='wood'){
        ctx.strokeStyle = '#5c3f24'; ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(w.x+4,w.y+3); ctx.lineTo(w.x+9,w.y-7); ctx.stroke();
        ctx.fillStyle = '#9aa0a8';
        ctx.beginPath(); ctx.moveTo(w.x+9,w.y-7); ctx.lineTo(w.x+13,w.y-9); ctx.lineTo(w.x+10,w.y-3); ctx.closePath(); ctx.fill();
      } else {
        ctx.strokeStyle = '#5c3f24'; ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(w.x+4,w.y+3); ctx.lineTo(w.x+8,w.y-7); ctx.stroke();
        ctx.fillStyle = '#8d9096';
        ctx.beginPath(); ctx.moveTo(w.x+5,w.y-8); ctx.lineTo(w.x+11,w.y-9); ctx.lineTo(w.x+8,w.y-3); ctx.closePath(); ctx.fill();
      }
      if(w.carried>0){
        ctx.fillStyle='#e9dfc7'; ctx.font='10px Tajawal';
        ctx.fillText(w.carried, w.x-3, w.y-14);
      }
    });

    // soldiers
    const soldierSkin = getSkin('soldier', saveData.currentSkins.soldier);
    state.soldiers.forEach(s=>{
      const bodyColor = s.type==='archer' ? soldierSkin.archerColor : soldierSkin.swordColor;
      ctx.fillStyle = 'rgba(0,0,0,0.25)';
      ctx.beginPath(); ctx.ellipse(s.x,s.y+9,7,3,0,0,7); ctx.fill();
      ctx.fillStyle = bodyColor;
      ctx.beginPath(); ctx.moveTo(s.x-5,s.y+8); ctx.lineTo(s.x-4,s.y-2);
      ctx.quadraticCurveTo(s.x,s.y-6,s.x+4,s.y-2); ctx.lineTo(s.x+5,s.y+8); ctx.closePath(); ctx.fill();
      ctx.fillStyle = '#e0c9a0';
      ctx.beginPath(); ctx.arc(s.x,s.y-8,4.5,0,7); ctx.fill();
      if(s.type==='archer'){
        ctx.strokeStyle = '#5c3f24'; ctx.lineWidth = 1.5;
        ctx.beginPath(); ctx.arc(s.x+7,s.y-2,6,-1.1,1.1); ctx.stroke();
      } else {
        ctx.strokeStyle = '#c7cbd1'; ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(s.x+6,s.y+4); ctx.lineTo(s.x+11,s.y-9); ctx.stroke();
        ctx.strokeStyle = '#7a5a2c'; ctx.lineWidth = 3;
        ctx.beginPath(); ctx.moveTo(s.x+6,s.y+4); ctx.lineTo(s.x+8,s.y+1); ctx.stroke();
      }
      const w=18;
      ctx.fillStyle='#222'; ctx.fillRect(s.x-w/2, s.y-16, w, 3);
      ctx.fillStyle='#4c8c5b'; ctx.fillRect(s.x-w/2, s.y-16, w*Math.max(0,s.hp/s.maxhp), 3);
    });

    // enemies
    state.enemies.forEach(e=>{
      const bodyColor = e.isArcher ? '#5e2d6b' : '#5c1f1c';
      ctx.fillStyle = 'rgba(0,0,0,0.3)';
      ctx.beginPath(); ctx.ellipse(e.x,e.y+10,8,3,0,0,7); ctx.fill();
      ctx.fillStyle = bodyColor;
      ctx.beginPath(); ctx.moveTo(e.x-6,e.y+9); ctx.lineTo(e.x-5,e.y-2);
      ctx.quadraticCurveTo(e.x,e.y-6,e.x+5,e.y-2); ctx.lineTo(e.x+6,e.y+9); ctx.closePath(); ctx.fill();
      ctx.fillStyle = e.isArcher ? '#8e44ad' : '#c0392b';
      ctx.beginPath(); ctx.arc(e.x,e.y-9,5,0,7); ctx.fill();
      ctx.fillStyle = '#1a1a1a';
      ctx.beginPath(); ctx.arc(e.x-1.8,e.y-9.5,0.9,0,7); ctx.fill();
      ctx.beginPath(); ctx.arc(e.x+1.8,e.y-9.5,0.9,0,7); ctx.fill();
      if(e.isArcher){
        ctx.strokeStyle = '#c9a0e0'; ctx.lineWidth = 1.5;
        ctx.beginPath(); ctx.arc(e.x-8,e.y-2,6,1.9,4.4); ctx.stroke();
        ctx.strokeStyle='rgba(142,68,173,0.15)';
        ctx.beginPath(); ctx.arc(e.x,e.y,e.attackRange,0,7); ctx.stroke();
      } else {
        ctx.strokeStyle = '#8a8f97'; ctx.lineWidth = 2.5;
        ctx.beginPath(); ctx.moveTo(e.x-6,e.y+3); ctx.lineTo(e.x-12,e.y-8); ctx.stroke();
        ctx.fillStyle = '#8a8f97';
        ctx.beginPath(); ctx.moveTo(e.x-12,e.y-8); ctx.lineTo(e.x-17,e.y-11); ctx.lineTo(e.x-14,e.y-4); ctx.closePath(); ctx.fill();
      }
      // hp bar
      const w = 20;
      ctx.fillStyle='#222';
      ctx.fillRect(e.x-w/2, e.y-18, w, 4);
      ctx.fillStyle='#e8a33d';
      ctx.fillRect(e.x-w/2, e.y-18, w*Math.max(0,e.hp/e.maxhp), 4);
    });

    // shots
    shots.forEach(s=>{
      ctx.strokeStyle = 'rgba(232,163,61,0.8)';
      ctx.lineWidth = 2;
      ctx.beginPath(); ctx.moveTo(s.x1,s.y1); ctx.lineTo(s.x2,s.y2); ctx.stroke();
    });

    // placing preview
    if(state.placing){
      ctx.fillStyle='rgba(232,163,61,0.25)';
    }
  }

  // ---------- hud ----------
  function fmtTime(t){
    t = Math.max(0,Math.ceil(t));
    const m = Math.floor(t/60), s = t%60;
    return String(m).padStart(2,'0')+':'+String(s).padStart(2,'0');
  }
  function updateHud(){
    document.getElementById('timerNum').textContent = fmtTime(state.timer);
    document.getElementById('phaseLabel').textContent = state.phase==='prep' ? 'مرحلة التحضير' : 'هجوم الأعداء!';
    document.getElementById('skipBtn').style.display = state.phase==='prep' ? 'block' : 'none';
    document.getElementById('roundBadge').textContent = 'الجولة ' + state.round;
    document.getElementById('reachedBadge').textContent = 'وصل للقلعة: ' + state.reached + ' / 5';
    const inCombat = state.phase!=='prep';
    const arrowCost = towerCost('arrow');
    const stoneTowerCostVal = towerCost('stone');
    document.getElementById('buildArrowTower').disabled = inCombat || state.wood<arrowCost.wood || state.stone<arrowCost.stone;
    document.getElementById('buildStoneTower').disabled = inCombat || state.wood<stoneTowerCostVal.wood || state.stone<stoneTowerCostVal.stone;
    const archerCost = soldierCost('archer');
    const swordCost = soldierCost('swordsman');
    document.getElementById('addArcher').disabled = inCombat || state.soldiers.length>=state.maxSoldiers || state.wood<archerCost.wood || state.stone<archerCost.stone;
    document.getElementById('addSwordsman').disabled = inCombat || state.soldiers.length>=state.maxSoldiers || state.wood<swordCost.wood || state.stone<swordCost.stone;
    document.getElementById('archerCostLabel').textContent = archerCost.wood + ' خشب + ' + archerCost.stone + ' حجر';
    document.getElementById('swordCostLabel').textContent = swordCost.wood + ' خشب + ' + swordCost.stone + ' حجر';
    document.getElementById('archerCountLabel').textContent = 'العدد: ' + state.soldiers.filter(s=>s.type==='archer').length;
    document.getElementById('swordCountLabel').textContent = 'العدد: ' + state.soldiers.filter(s=>s.type==='swordsman').length;
    document.getElementById('arrowTowerCountLabel').textContent = 'العدد: ' + state.towers.filter(t=>t.kind==='arrow').length;
    document.getElementById('stoneTowerCountLabel').textContent = 'العدد: ' + state.towers.filter(t=>t.kind==='stone').length;
    document.getElementById('arrowTowerCostLabel').textContent = arrowCost.wood + ' خشب';
    document.getElementById('stoneTowerCostLabel').textContent = stoneTowerCostVal.wood + ' خشب + ' + stoneTowerCostVal.stone + ' حجر';
    if(inCombat && state.placing){ state.placing=null; clearActive(); document.getElementById('hintText').textContent='اختر برجاً ثم اضغط على الخريطة لوضعه.'; }
  }
  function renderCounts(){
    document.getElementById('woodVal').textContent = state.wood;
    document.getElementById('stoneVal').textContent = state.stone;
    document.getElementById('goldVal').textContent = state.gold;
    if(saveData.gold !== state.gold){ saveData.gold = state.gold; persistSave(); }
    if(gameStarted && !state.gameOver && state.round>0){ persistRunState(); }
    document.getElementById('workerCount').textContent = state.workers.length;
    document.getElementById('soldierCount').textContent = state.soldiers.length;
    const wCost = nextWorkerCost('wood');
    const sCost = nextWorkerCost('stone');
    document.getElementById('woodWorkerCost').textContent = wCost===0 ? 'مجاني' : (wCost + ' حجر');
    document.getElementById('stoneWorkerCost').textContent = sCost===0 ? 'مجاني' : (sCost + ' خشب');
    const atMaxWorkers = state.workers.length>=state.maxWorkers;
    document.getElementById('addWoodWorker').disabled = atMaxWorkers || (wCost>0 && state.stone<wCost);
    document.getElementById('addStoneWorker').disabled = atMaxWorkers || (sCost>0 && state.wood<sCost);
    document.getElementById('woodWorkerCountLabel').textContent = 'العدد: ' + state.workers.filter(w=>w.type==='wood').length;
    document.getElementById('stoneWorkerCountLabel').textContent = 'العدد: ' + state.workers.filter(w=>w.type==='stone').length;
    const inCombatNow = state.phase!=='prep';
    const archerCostNow = soldierCost('archer');
    const swordCostNow = soldierCost('swordsman');
    document.getElementById('addArcher').disabled = inCombatNow || state.soldiers.length>=state.maxSoldiers || state.wood<archerCostNow.wood || state.stone<archerCostNow.stone;
    document.getElementById('addSwordsman').disabled = inCombatNow || state.soldiers.length>=state.maxSoldiers || state.wood<swordCostNow.wood || state.stone<swordCostNow.stone;
  }

  let toastTimer=null;
  function toast(msg){
    const el = document.getElementById('toast');
    el.textContent = msg;
    el.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(()=>el.classList.remove('show'), 2400);
  }

  function endGame(win){
    state.gameOver = true;
    if(!win) Sound.play('gameLose');
    if(state.round > saveData.bestRound){ saveData.bestRound = state.round; }
    saveData.run = null;
    persistSave();
    document.getElementById('overlay').style.display='flex';
    document.getElementById('overTitle').textContent = win ? 'صمدت القلعة!' : 'سقطت القلعة';
    document.getElementById('overText').textContent = win ? 'دافعت ببسالة.' : 'وصل 5 أعداء إلى قلعتك في الجولة ' + state.round + '.';
  }

  // ---------- events ----------
  document.getElementById('addWoodWorker').onclick = ()=>addWorker('wood');
  document.getElementById('addStoneWorker').onclick = ()=>addWorker('stone');
  document.getElementById('buildArrowTower').onclick = ()=>startPlacing('arrow');
  document.getElementById('buildStoneTower').onclick = ()=>startPlacing('stone');
  document.getElementById('addArcher').onclick = ()=>addSoldier('archer');
  document.getElementById('addSwordsman').onclick = ()=>addSoldier('swordsman');
  document.getElementById('skipBtn').onclick = ()=>{ if(state.phase==='prep'){ state.timer=0; } };
  document.getElementById('restartBtn').onclick = ()=>location.reload();

  const fsBtn = document.getElementById('fullscreenBtn');
  fsBtn.onclick = ()=>{
    const el = document.getElementById('app');
    if(!document.fullscreenElement){
      (el.requestFullscreen || el.webkitRequestFullscreen || el.msRequestFullscreen).call(el);
    } else {
      (document.exitFullscreen || document.webkitExitFullscreen || document.msExitFullscreen).call(document);
    }
  };
  document.addEventListener('fullscreenchange', ()=>{
    fsBtn.textContent = document.fullscreenElement ? '✕ إغلاق ملء الشاشة' : '⛶ ملء الشاشة';
  });

  const sidebarEl = document.getElementById('sidebar');
  const showSidebarBtn = document.getElementById('showSidebarBtn');
  document.getElementById('hideSidebarBtn').onclick = ()=>{
    sidebarEl.style.display = 'none';
    showSidebarBtn.style.display = 'block';
  };
  showSidebarBtn.onclick = ()=>{
    sidebarEl.style.display = 'flex';
    showSidebarBtn.style.display = 'none';
  };

  // ---------- tower upgrade popup ----------
  let selectedTower = null;

  function updateTowerPopup(){
    if(!selectedTower || !state.towers.includes(selectedTower)){
      selectedTower = null;
      document.getElementById('towerPopup').style.display = 'none';
      return;
    }
    const t = selectedTower;
    const cost = towerUpgradeCost(t);
    document.getElementById('towerPopupTitle').textContent = (t.kind==='arrow' ? 'برج سهام' : 'برج صخور') + ' - المستوى ' + t.level + '/' + TOWER_MAX_LEVEL;
    document.getElementById('towerPopupLevel').textContent = t.level + '/' + TOWER_MAX_LEVEL;
    document.getElementById('towerPopupDamage').textContent = t.damage;
    document.getElementById('towerPopupRange').textContent = t.range;
    const btn = document.getElementById('towerUpgradeBtn');
    if(t.level >= TOWER_MAX_LEVEL){
      btn.textContent = 'الحد الأقصى للمستوى';
      btn.disabled = true;
    } else {
      const canAfford = state.wood>=cost.wood && state.stone>=cost.stone;
      btn.textContent = 'ترقية (' + cost.wood + ' خشب' + (cost.stone>0 ? ' + '+cost.stone+' حجر' : '') + ')';
      btn.disabled = !canAfford;
    }

    const rect = canvas.getBoundingClientRect();
    const scaleX = rect.width / canvas.width;
    const scaleY = rect.height / canvas.height;
    const screenX = rect.left + t.x*scaleX;
    const screenY = rect.top + t.y*scaleY;
    const pop = document.getElementById('towerPopup');
    pop.style.display = 'block';
    let left = screenX + 26;
    let top = screenY - 40;
    if(left + 190 > window.innerWidth-10) left = screenX - 210;
    if(top < 10) top = 10;
    if(top + 150 > window.innerHeight-10) top = window.innerHeight-160;
    pop.style.left = left+'px';
    pop.style.top = top+'px';
  }

  document.getElementById('towerUpgradeBtn').onclick = ()=>{
    if(selectedTower) upgradeTower(selectedTower);
  };

  function findTowerAt(x,y){
    for(const t of state.towers){
      if(dist({x,y},t) < 26) return t;
    }
    return null;
  }

  canvas.addEventListener('click', (ev)=>{
    const rect = canvas.getBoundingClientRect();
    const x = (ev.clientX-rect.left) * (canvas.width/rect.width);
    const y = (ev.clientY-rect.top) * (canvas.height/rect.height);
    if(state.placing){ placeTower(x,y); return; }
    const hit = findTowerAt(x,y);
    if(hit){ selectedTower = hit; updateTowerPopup(); }
    else { selectedTower = null; document.getElementById('towerPopup').style.display='none'; }
  });

  document.addEventListener
