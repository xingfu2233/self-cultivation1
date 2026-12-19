```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>自我修炼 · 解剖功能</title>
<style>
  body { font-family: system-ui, sans-serif; max-width: 720px; margin: 40px auto; padding: 0 16px; }
  .panel { border: 1px solid #ddd; border-radius: 12px; padding: 20px; margin-top: 24px; }
  .controls { display: flex; gap: 10px; margin: 12px 0; flex-wrap: wrap; }
  select, button { padding: 8px 12px; border-radius: 8px; border: 1px solid #ccc; cursor: pointer; font-size: 15px; }
  button { background: #2563eb; color: #fff; border: none; }
  button:hover { background: #1d4ed8; }
  button:disabled { background: #93c5fd; cursor: not-allowed; }
  #result ul { line-height: 1.8; }
  .quiz-q { font-size: 18px; font-weight: 600; margin: 14px 0; }
  .quiz-options { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .quiz-options button { background: #f1f5f9; color: #111; border: 1px solid #cbd5e1; }
  .quiz-options button:hover { background: #e2e8f0; }
  .quiz-options button.correct { background: #16a34a; color: #fff; border-color: #16a34a; }
  .quiz-options button.wrong { background: #dc2626; color: #fff; border-color: #dc2626; }
  .score { margin-top: 12px; font-weight: 600; }
</style>
</head>
<body>

<h1>自我修炼</h1>
<p>点击下方按钮，对当前内容进行「解剖分析」，或进入解剖小游戏。</p>

<!-- 解剖分析 -->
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

<!-- 解剖小游戏 -->
<div class="panel">
  <h3>解剖小游戏</h3>
  <p>根据题目选择正确部位，答对加分。</p>
  <button id="startQuiz">开始游戏</button>
  <div id="quizArea"></div>
</div>

<script>
const anatomyData = {
  '细胞': ['细胞膜', '细胞质', '细胞核', '线粒体'],
  '组织': ['上皮组织', '结缔组织', '肌肉组织', '神经组织'],
  '器官': ['心', '肝', '肺', '肾'],
  '系统': ['循环系统', '呼吸系统', '消化系统', '神经系统']
};

// 解剖分析
document.getElementById('anatomyBtn').addEventListener('click', () => {
  const mode = document.getElementById('anatomyMode').value;
  const parts = anatomyData[mode] || [];
  document.getElementById('result').innerHTML = `
    <h4>${mode}解剖结果</h4>
    <ul>${parts.map(p => `<li>${p}</li>`).join('')}</ul>
  `;
});

// 小游戏
let score = 0;
let total = 0;
const quizArea = document.getElementById('quizArea');
const startBtn = document.getElementById('startQuiz');

const quizBank = [
  { q: '哪个属于细胞结构？', correct: '细胞核', options: ['细胞核', '心脏', '胃', '皮肤'] },
  { q: '哪个属于器官？', correct: '肝', options: ['线粒体', '肝', '肌肉组织', '神经系统'] },
  { q: '哪个属于组织？', correct: '肌肉组织', options: ['肌肉组织', '肺', '细胞膜', '消化系统'] },
  { q: '哪个属于系统？', correct: '循环系统', options: ['循环系统', '肾', '细胞质', '上皮组织'] },
  { q: '哪个属于细胞结构？', correct: '线粒体', options: ['线粒体', '神经组织', '心', '呼吸系统'] }
];

function shuffle(arr) {
  return arr.slice().sort(() => Math.random() - 0.5);
}

function nextQuestion() {
  if (total >= quizBank.length) {
    quizArea.innerHTML = `<div class="score">游戏结束！得分：${score} / ${total}</div>`;
    startBtn.disabled = false;
    startBtn.textContent = '再玩一次';
    return;
  }
  const item = quizBank[total];
  const opts = shuffle(item.options);
  quizArea.innerHTML = `
    <div class="quiz-q">${total + 1}. ${item.q}</div>
    <div class="quiz-options">
      ${opts.map(o => `<button data-opt="${o}">${o}</button>`).join('')}
    </div>
    <div class="score">当前得分：${score} / ${total}</div>
  `;
  quizArea.querySelectorAll('.quiz-options button').forEach(btn => {
    btn.addEventListener('click', () => {
      if (btn.dataset.opt === item.correct) {
        btn.classList.add('correct');
        score++;
      } else {
        btn.classList.add('wrong');
        quizArea.querySelectorAll('.quiz-options button').forEach(b => {
          if (b.dataset.opt === item.correct) b.classList.add('correct');
        });
      }
      quizArea.querySelectorAll('.quiz-options button').forEach(b => b.disabled = true);
      total++;
      setTimeout(nextQuestion, 800);
    });
  });
}

startBtn.addEventListener('click', () => {
  score = 0;
  total = 0;
  startBtn.disabled = true;
  startBtn.textContent = '游戏中...';
  nextQuestion();
});
</script>
</body>
</html>
```
