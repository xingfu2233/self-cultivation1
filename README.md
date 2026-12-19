<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>自我修炼 · 解剖与截肢</title>
<style>
  body { font-family: system-ui, sans-serif; max-width: 760px; margin: 40px auto; padding: 0 16px; }
  .panel { border: 1px solid #ddd; border-radius: 12px; padding: 20px; margin-top: 24px; }
  .controls { display: flex; gap: 10px; margin: 12px 0; flex-wrap: wrap; }
  select, button { padding: 8px 12px; border-radius: 8px; border: 1px solid #ccc; cursor: pointer; font-size: 15px; }
  button { background: #2563eb; color: #fff; border: none; }
  button:hover { background: #1d4ed8; }
  #result ul { line-height: 1.8; }
  .body-wrap { display: flex; justify-content: center; margin: 20px 0; position: relative; }
  .part { cursor: pointer; fill: #93c5fd; stroke: #1e3a8a; stroke-width: 2; transition: fill .2s; }
  .part:hover { fill: #60a5fa; }
  .part.cut { fill: #dc2626; stroke: #7f1d1d; stroke-dasharray: 4 3; }
  .part-label { font-size: 12px; fill: #111; pointer-events: none; }
  #cutList { line-height: 1.8; }
  .reset-btn { background: #64748b; }

  .pain-bubble {
    position: absolute; top: 0; left: 50%; transform: translate(-50%, -20px) scale(0.8);
    background: #fee2e2; color: #b91c1c; border: 2px solid #f87171; border-radius: 16px;
    padding: 8px 16px; font-weight: 700; font-size: 15px; white-space: nowrap;
    opacity: 0; pointer-events: none; transition: all .25s ease; z-index: 10;
  }
  .pain-bubble.show { opacity: 1; transform: translate(-50%, -10px) scale(1); }

  @keyframes shake {
    0%,100% { transform: translateX(0); }
    20% { transform: translateX(-6px); }
    40% { transform: translateX(6px); }
    60% { transform: translateX(-4px); }
    80% { transform: translateX(4px); }
  }
  .shake { animation: shake .35s; }

  /* 流血 */
  .blood-drop {
    position: absolute; width: 8px; height: 12px; background: #dc2626;
    border-radius: 0 50% 50% 50%; transform: rotate(45deg); pointer-events: none;
    animation: drip 1.2s ease-in forwards; z-index: 5;
  }
  @keyframes drip {
    0% { opacity: 1; transform: translateY(0) rotate(45deg) scale(1); }
    100% { opacity: 0; transform: translateY(140px) rotate(45deg) scale(.6); }
  }

  /* 屎尿液体 */
  .waste-drop {
    position: absolute; width: 9px; height: 9px; border-radius: 50%; pointer-events: none;
    animation: wasteFall 1.5s ease-in forwards; z-index: 4;
  }
  .waste-urine { background: #eab308; opacity: .85; }
  .waste-poop { background: #78350f; opacity: .9; }
  @keyframes wasteFall {
    0% { opacity: 1; transform: translateY(0) scale(1); }
    100% { opacity: 0; transform: translateY(160px) scale(1.4); }
  }

  .vitals {
    margin-top: 12px; padding: 12px; background: #fef2f2; border-left: 4px solid #dc2626;
    border-radius: 6px; font-size: 14px; color: #7f1d1d; display: none;
  }
  .vitals.show { display: block; }
  .vitals span { display: block; margin: 4px 0; }
</style>
</head>
<body>

<h1>自我修炼 · 解剖与截肢</h1>
<p>点击人体图上的部位进行「截肢」，会出现流血、失禁等真实生理反应。</p>

<div class="panel">
  <h3>人物截肢互动</h3>
  <div class="body-wrap" id="bodyWrap">
    <div class="pain-bubble" id="painBubble">啊啊啊啊好痛对不起</div>
    <svg id="bodySvg" width="260" height="420" viewBox="0 0 260 420">
      <circle id="head" class="part" cx="130" cy="50" r="30"/>
      <rect id="torso" class="part" x="95" y="85" width="70" height="130" rx="16"/>
      <rect id="armL" class="part" x="55" y="95" width="30" height="110" rx="12"/>
      <rect id="armR" class="part" x="175" y="95" width="30" height="110" rx="12"/>
      <rect id="legL" class="part" x="102" y="220" width="26" height="150" rx="12"/>
      <rect id="legR" class="part" x="132" y="220" width="26" height="150" rx="12"/>
      <text class="part-label" x="130" y="54" text-anchor="middle">头</text>
      <text class="part-label" x="130" y="155" text-anchor="middle">躯干</text>
      <text class="part-label" x="70" y="155" text-anchor="middle">左臂</text>
      <text class="part-label" x="190" y="155" text-anchor="middle">右臂</text>
      <text class="part-label" x="115" y="300" text-anchor="middle">左腿</text>
      <text class="part-label" x="145" y="300" text-anchor="middle">右腿</text>
    </svg>
  </div>
  <div class="controls">
    <button id="resetBody" class="reset-btn">重置人物</button>
  </div>
  <h4>已截肢部位</h4>
  <div id="cutList">暂无</div>

  <div class="vitals" id="vitals">
    <strong>生理反应：</strong>
    <span id="vitalText"></span>
  </div>
</div>

<div class="panel">
  <h3>解剖分析</h3>
  <div class="controls">
    <select id="anatomyMode">
      <option value="细胞">细胞解剖</option>
      <option value="组织">组织解剖</option>
      <option value="器官">器官解剖</option>
      <option value="系统">系统解剖</option>
    </select>
    <button id="anatomyBtn">开始解剖</button>
  </div>
  <div id="result"></div>
</div>

<script>
const anatomyData = {
  '细胞': ['细胞膜', '细胞质', '细胞核', '线粒体'],
  '组织': ['上皮组织', '结缔组织', '肌肉组织', '神经组织'],
  '器官': ['心', '肝', '肺', '肾'],
  '系统': ['循环系统', '呼吸系统', '消化系统', '神经系统']
};

document.getElementById('anatomyBtn').addEventListener('click', () => {
  const mode = document.getElementById('anatomyMode').value;
  const parts = anatomyData[mode] || [];
  document.getElementById('result').innerHTML = `
    <h4>${mode}解剖结果</h4>
    <ul>${parts.map(p => `<li>${p}</li>`).join('')}</ul>
  `;
});

const partNames = { head: '头', torso: '躯干', armL: '左臂', armR: '右臂', legL: '左腿', legR: '右腿' };
const painLines = [
  '啊啊啊啊好痛对不起——！',
  '呼吸急促，冷汗直冒，血压正在下降……',
  '局部撕裂样剧痛，心率飙升，浑身发抖。',
  '失血过多，视野开始发黑，四肢发冷。',
  '痛觉神经强烈放电，几乎说不出完整的话……'
];
const vitalLines = [
  '心率：120+ 次/分，血压骤降，面色苍白。',
  '呼吸浅快，皮肤湿冷，出现失血性休克前兆。',
  '局部剧烈疼痛，肌肉痉挛，神经反射性颤抖。',
  '有效循环血量减少，意识开始模糊。',
  '剧痛引发自主神经反射：括约肌失控，出现大小便失禁。'
];

let cutParts = [];

function renderCutList() {
  const el = document.getElementById('cutList');
  el.innerHTML = cutParts.length ? cutParts.map(p => `• ${partNames[p]}`).join('<br>') : '暂无';
}

const bubble = document.getElementById('painBubble');
const bodyWrap = document.getElementById('bodyWrap');
const vitalsBox = document.getElementById('vitals');
const vitalText = document.getElementById('vitalText');
let bubbleTimer = null;

function spawnBlood(x, y) {
  for (let i = 0; i < 8; i++) {
    const drop = document.createElement('div');
    drop.className = 'blood-drop';
    drop.style.left = (x + (Math.random() * 40 - 20)) + 'px';
    drop.style.top = y + 'px';
    drop.style.animationDelay = (Math.random() * 0.15) + 's';
    bodyWrap.appendChild(drop);
    setTimeout(() => drop.remove(), 1500);
  }
}

function spawnWaste(x, y) {
  // 尿（黄）2滴，屎（褐）2滴
  const configs = [
    { cls: 'waste-urine', n: 2 },
    { cls: 'waste-poop', n: 2 }
  ];
  configs.forEach(cfg => {
    for (let i = 0; i < cfg.n; i++) {
      const drop = document.createElement('div');
      drop.className = 'waste-drop ' + cfg.cls;
      drop.style.left = (x + (Math.random() * 30 - 15)) + 'px';
      drop.style.top = (y + 20) + 'px';
      drop.style.animationDelay = (Math.random() * 0.2) + 's';
      bodyWrap.appendChild(drop);
      setTimeout(() => drop.remove(), 1700);
    }
  });
}

function triggerPain(el) {
  const rect = el.getBoundingClientRect();
  const wrapRect = bodyWrap.getBoundingClientRect();
  const cx = rect.left - wrapRect.left + rect.width / 2;
  const cy = rect.top - wrapRect.top + rect.height / 2;

  spawnBlood(cx, cy);
  spawnWaste(cx, cy);

  const line = painLines[Math.floor(Math.random() * painLines.length)];
  bubble.textContent = line;
  bubble.classList.add('show');
  bodyWrap.classList.add('shake');

  vitalsBox.classList.add('show');
  vitalText.textContent = vitalLines[Math.floor(Math.random() * vitalLines.length)];

  if ('speechSynthesis' in window) {
    window.speechSynthesis.cancel();
    const utter = new SpeechSynthesisUtterance(line.replace(/……|——/g, '，'));
    utter.lang = 'zh-CN';
    utter.pitch = 1.5;
    utter.rate = 1.15;
    window.speechSynthesis.speak(utter);
  }

  clearTimeout(bubbleTimer);
  bubbleTimer = setTimeout(() => bubble.classList.remove('show'), 2000);
  setTimeout(() => bodyWrap.classList.remove('shake'), 400);
}

document.querySelectorAll('.part').forEach(el => {
  el.addEventListener('click', () => {
    if (el.classList.contains('cut')) return;
    el.classList.add('cut');
    cutParts.push(el.id);
    renderCutList();
    triggerPain(el);
  });
});

document.getElementById('resetBody').addEventListener('click', () => {
  document.querySelectorAll('.part').forEach(el => el.classList.remove('cut'));
  cutParts = [];
  renderCutList();
  vitalsBox.classList.remove('show');
});
</script>
</body>
</html>
