<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'


// 狀態管理：切換 'toolbox' (互動工具箱) 或 'quiz' (數位測驗卷)
const activeTab = ref('toolbox')


// --- p5.js 五彩紙屑 (Confetti) 特效邏輯 ---
const initP5 = () => {
  if (!window.p5) return
  new window.p5((p) => {
    let particles = []
    p.setup = () => {
      let canvas = p.createCanvas(p.windowWidth, p.windowHeight)
      canvas.parent('confetti-container')
      p.clear() // 背景透明
    }
    p.draw = () => {
      p.clear()
      for (let i = particles.length - 1; i >= 0; i--) {
        let pt = particles[i]
        pt.x += pt.vx
        pt.y += pt.vy
        pt.vy += 0.4 // 重力
        pt.angle += pt.spin // 紙屑旋轉
       
        p.push()
        p.noStroke()
        p.fill(pt.color)
        p.translate(pt.x, pt.y)
        p.rotate(pt.angle)
        p.rectMode(p.CENTER)
        p.rect(0, 0, pt.size, pt.size * 0.6)
        p.pop()
       
        if (pt.y > p.windowHeight + 20) particles.splice(i, 1)
      }
    }
    p.windowResized = () => p.resizeCanvas(p.windowWidth, p.windowHeight)
   
    window.fireConfetti = () => {
      for (let i = 0; i < 80; i++) {
        particles.push({
          x: p.windowWidth / 2, y: p.windowHeight / 2,
          vx: p.random(-10, 10), vy: p.random(-15, -5),
          size: p.random(10, 20),
          color: p.color(p.random(255), p.random(255), p.random(255)),
          angle: p.random(p.TWO_PI), spin: p.random(-0.2, 0.2)
        })
      }
    }
  })
}


const triggerConfetti = () => {
  if (window.fireConfetti) window.fireConfetti()
}


// --- 隨機抽籤機邏輯 ---
const namesInput = ref('')
const excludePicked = ref(false)
const currentNameDisplay = ref('等待抽籤...')
const isRolling = ref(false)
let rollInterval = null


const startPicking = () => {
  if (isRolling.value) return
  const nameList = namesInput.value.split('\n').map(n => n.trim()).filter(n => n)
  if (nameList.length === 0) {
    alert('請輸入學生名單！')
    return
  }


  isRolling.value = true
  let counter = 0
  // 模擬滾動動畫
  rollInterval = setInterval(() => {
    currentNameDisplay.value = nameList[Math.floor(Math.random() * nameList.length)]
    counter++
    // 滾動大約 2 秒後停止 (100ms * 20次)
    if (counter > 20) {
      clearInterval(rollInterval)
      const finalIndex = Math.floor(Math.random() * nameList.length)
      const winner = nameList[finalIndex]
      currentNameDisplay.value = `🎉 ${winner} 🎉`
      isRolling.value = false


      triggerConfetti() // 抽中結果噴發紙屑
      // 若勾選排除已抽中者，將其從名單中剔除
      if (excludePicked.value) {
        nameList.splice(finalIndex, 1)
        namesInput.value = nameList.join('\n')
      }
    }
  }, 100)
}


// --- 小組報告計時器邏輯 ---
const timerTotal = ref(0)
const timerLeft = ref(0)
const timerRunning = ref(false)
const timerFinished = ref(false)
let timerInterval = null


const setTimer = (mins) => {
  stopTimer()
  timerTotal.value = mins * 60
  timerLeft.value = mins * 60
  timerFinished.value = false
}


const startTimer = () => {
  if (timerLeft.value <= 0) return
  timerRunning.value = true
  timerFinished.value = false
  timerInterval = setInterval(() => {
    timerLeft.value--
    if (timerLeft.value <= 0) {
      stopTimer()
      timerFinished.value = true
    }
  }, 1000)
}


const stopTimer = () => {
  timerRunning.value = false
  if (timerInterval) clearInterval(timerInterval)
}


const toggleTimer = () => {
  if (timerRunning.value) stopTimer()
  else startTimer()
}


const resetTimer = () => {
  stopTimer()
  timerLeft.value = timerTotal.value
  timerFinished.value = false
}


const formattedTime = computed(() => {
  const m = Math.floor(timerLeft.value / 60)
  const s = timerLeft.value % 60
  return `${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`
})


// 計算 SVG 圓形進度條偏移量 (半徑 45，圓周長 = 2 * Math.PI * 45 ≈ 282.7)
const circleDashoffset = computed(() => {
  const circumference = 2 * Math.PI * 45
  if (timerTotal.value === 0) return circumference
  const progress = timerLeft.value / timerTotal.value
  return circumference * (1 - progress)
})


// --- 小組競賽記分板邏輯 ---
const newGroupName = ref('')
// 從 localStorage 讀取小組資料，若無則預設為空陣列
const groups = ref(JSON.parse(localStorage.getItem('competitionGroups') || '[]'))


// 深度監聽 groups，一有變動就自動寫入 localStorage
watch(groups, (newVal) => {
  localStorage.setItem('competitionGroups', JSON.stringify(newVal))
}, { deep: true })


const addGroup = () => {
  const name = newGroupName.value.trim()
  if (!name) return
  groups.value.push({ id: Date.now(), name, score: 0 })
  newGroupName.value = ''
}


const updateScore = (group, amount) => {
  group.score += amount
  if (amount > 0) triggerConfetti() // 加分噴發紙屑
}


const removeGroup = (id) => {
  groups.value = groups.value.filter(g => g.id !== id)
}


// 使用 computed 自動依照分數(score)由高至低排序
const sortedGroups = computed(() => {
  return [...groups.value].sort((a, b) => b.score - a.score)
})


// --- 數位測驗卷邏輯 ---
// 靜態 JSON 資料模擬題庫
const quizQuestions = ref([
  {
    id: 1,
    type: 'single',
    text: 'Vue.js 的核心特性之一是什麼？',
    options: ['需要編譯成 Java', '組件化開發', '只能用於後端開發', '必須依賴 jQuery 才能運作'],
    answer: 1,
    explanation: 'Vue.js 是一個用於建構使用者介面的漸進式框架，核心特性之一是組件化開發，這使得程式碼更容易維護與重複使用。'
  },
  {
    id: 2,
    type: 'single',
    text: '在 Vue 3 中，宣告響應式狀態推薦使用哪個 API？',
    options: ['useState', 'this.state', 'ref 與 reactive', 'createState'],
    answer: 2,
    explanation: 'Vue 3 引入了 Composition API，官方推薦使用 ref 和 reactive 來建立響應式狀態。'
  },
  {
    id: 3,
    type: 'single',
    text: '下列哪一個指令用於在 Vue 中進行列表渲染？',
    options: ['v-if', 'v-bind', 'v-model', 'v-for'],
    answer: 3,
    explanation: 'v-for 指令可以用來基於一個陣列來渲染一個列表。'
  },
  {
    id: 4,
    type: 'boolean',
    text: 'Vue 是一套用於建置使用者介面的後端框架。',
    options: ['是', '否'],
    answer: 1,
    explanation: '錯誤。Vue 是一套專注於前端 (視圖層) 的框架，並非後端框架。'
  },
  {
    id: 5,
    type: 'boolean',
    text: 'v-model 指令主要用來達成表單輸入和應用狀態的雙向綁定。',
    options: ['是', '否'],
    answer: 0,
    explanation: '正確。v-model 可以在表單 <input>、<textarea> 及 <select> 元素上輕鬆建立雙向資料綁定。'
  }
])


const userAnswers = ref({})
const isSubmitted = ref(false)
const quizScore = ref(0)


const submitQuiz = () => {
  if (Object.keys(userAnswers.value).length < quizQuestions.value.length) {
    return alert('請確認所有題目皆已作答！')
  }
  const pointPerQuestion = 100 / quizQuestions.value.length
  let score = 0
  quizQuestions.value.forEach(q => { if (userAnswers.value[q.id] === q.answer) score += pointPerQuestion })
  quizScore.value = Math.round(score)
  isSubmitted.value = true
}


onMounted(() => {
  // 動態載入 p5.js 函式庫
  const script = document.createElement('script')
  script.src = 'https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/p5.min.js'
  script.onload = initP5
  document.head.appendChild(script)
})


onUnmounted(() => {
  if (rollInterval) clearInterval(rollInterval)
  if (timerInterval) clearInterval(timerInterval)
})
</script>


<template>
  <div class="app-container">
    <!-- p5.js 紙屑特效的畫布容器 -->
    <div id="confetti-container" class="confetti-layer"></div>


    <!-- 頂部標題列 Navbar -->
    <header class="navbar">
      <!-- 左側按鈕 -->
      <div class="navbar-left">
        <a href="https://www.et.tku.edu.tw/" target="_blank" rel="noopener noreferrer" class="nav-btn">淡江教科系</a>
      </div>
      <!-- 中間標題 -->
      <div class="navbar-center">
        <h1 class="navbar-title">互動程式設計_期中</h1>
      </div>
      <!-- 為了平衡排版預留的右側空間 -->
      <div class="navbar-right"></div>
    </header>


    <!-- 導覽選單 Tabs -->
    <nav class="tabs-container">
      <button
        class="tab-btn"
        :class="{ active: activeTab === 'toolbox' }"
        @click="activeTab = 'toolbox'"
      >
        互動工具箱
      </button>
      <button
        class="tab-btn"
        :class="{ active: activeTab === 'quiz' }"
        @click="activeTab = 'quiz'"
      >
        數位測驗卷
      </button>
    </nav>


    <!-- 主要內容區塊 -->
    <main class="content-area">
      <!-- 工具箱區塊 -->
      <section v-if="activeTab === 'toolbox'" class="tab-panel toolbox-panel">
        <h2 class="section-title">🛠️ 互動工具箱</h2>
        <div class="tools-grid">
         
          <!-- 隨機抽籤機 -->
          <div class="tool-card">
            <h3>🎲 隨機抽籤機</h3>
            <textarea
              v-model="namesInput"
              class="tool-textarea"
              placeholder="請在此輸入學生名單...&#10;（每行輸入一個名字）"
              rows="6"
            ></textarea>
            <div class="tool-options">
              <label><input type="checkbox" v-model="excludePicked" /> 排除已抽中者</label>
            </div>
            <button class="action-btn primary" @click="startPicking" :disabled="isRolling">
              {{ isRolling ? '抽籤中...' : '開始抽籤' }}
            </button>
            <div class="result-display" :class="{ rolling: isRolling }">{{ currentNameDisplay }}</div>
          </div>


          <!-- 小組報告計時器 -->
          <div class="tool-card" :class="{ 'flashing-alert': timerFinished }">
            <h3>⏱️ 小組報告計時器</h3>
            <div class="timer-presets">
              <button class="preset-btn" @click="setTimer(3)">3 分鐘</button>
              <button class="preset-btn" @click="setTimer(5)">5 分鐘</button>
              <button class="preset-btn" @click="setTimer(10)">10 分鐘</button>
            </div>
           
            <div class="timer-circle-wrap" @click="toggleTimer">
              <svg class="timer-svg" viewBox="0 0 100 100">
                <circle class="timer-bg" cx="50" cy="50" r="45"></circle>
                <circle class="timer-progress" cx="50" cy="50" r="45" :stroke-dashoffset="circleDashoffset"></circle>
              </svg>
              <div class="timer-text">{{ formattedTime }}</div>
            </div>
           
            <div class="timer-controls">
              <button class="action-btn secondary" @click="toggleTimer">{{ timerRunning ? '暫停' : '開始' }}</button>
              <button class="action-btn secondary outline" @click="resetTimer">重設</button>
            </div>
          </div>


          <!-- 小組競賽記分板 -->
          <div class="tool-card scoreboard-card">
            <h3>🏆 小組競賽記分板</h3>
            <div class="add-group-form">
              <input v-model="newGroupName" @keyup.enter="addGroup" placeholder="輸入小組名稱..." class="tool-input" />
              <button class="action-btn primary inline-btn" @click="addGroup">新增</button>
            </div>
           
            <!-- 使用 transition-group 來讓排序交換時擁有平滑動畫 -->
            <transition-group name="list" tag="div" class="group-list">
              <div v-for="(group, index) in sortedGroups" :key="group.id" class="group-item">
                <div class="group-rank">#{{ index + 1 }}</div>
                <div class="group-info">
                  <div class="group-name">{{ group.name }}</div>
                  <div class="group-score">{{ group.score }} 分</div>
                </div>
                <div class="group-actions">
                  <button class="score-btn" @click="updateScore(group, -1)">-1</button>
                  <button class="score-btn plus" @click="updateScore(group, 1)">+1</button>
                  <button class="score-btn plus" @click="updateScore(group, 5)">+5</button>
                  <button class="score-btn delete" @click="removeGroup(group.id)" title="刪除小組">🗑️</button>
                </div>
              </div>
            </transition-group>
            <div v-if="groups.length === 0" class="empty-state">尚未新增任何小組</div>
          </div>


        </div>
      </section>


      <!-- 測驗卷區塊 -->
      <section v-else-if="activeTab === 'quiz'" class="tab-panel quiz-panel">
        <h2 class="section-title">📝 數位測驗卷</h2>
       
        <!-- 分數結算區塊 -->
        <div v-if="isSubmitted" class="quiz-result" :class="quizScore >= 60 ? 'pass' : 'fail'">
          <h3>測驗完成！</h3>
          <div class="score-display">您的總分：<span>{{ quizScore }}</span> / 100</div>
        </div>


        <div class="quiz-container">
          <div v-for="(q, index) in quizQuestions" :key="q.id" class="question-card">
            <div class="question-text">
              <span class="question-number">{{ index + 1 }}.</span> {{ q.text }}
              <span class="question-type">({{ q.type === 'single' ? '單選題' : '是非題' }})</span>
            </div>
            <div class="options-list">
              <label v-for="(opt, optIndex) in q.options" :key="optIndex" class="option-label"
                :class="{
                  'selected': !isSubmitted && userAnswers[q.id] === optIndex,
                  'correct': isSubmitted && optIndex === q.answer,
                  'incorrect': isSubmitted && userAnswers[q.id] === optIndex && optIndex !== q.answer,
                  'disabled': isSubmitted
                }">
                <input type="radio" :name="'question-' + q.id" :value="optIndex" v-model="userAnswers[q.id]" :disabled="isSubmitted" />
                <span class="option-text">{{ opt }}</span>
                <span v-if="isSubmitted && optIndex === q.answer" class="icon correct-icon">✓</span>
                <span v-if="isSubmitted && userAnswers[q.id] === optIndex && optIndex !== q.answer" class="icon incorrect-icon">✗</span>
              </label>
            </div>
            <!-- 解析區塊 -->
            <div v-if="isSubmitted" class="explanation-box">
              <strong>💡 解析：</strong>
              <p>{{ q.explanation }}</p>
            </div>
          </div>
        </div>
        <button v-if="!isSubmitted" class="action-btn primary submit-btn" @click="submitQuiz">提交測驗</button>
      </section>
    </main>
  </div>
</template>


<style scoped>
/* 基礎設定 */
.app-container {
  font-family: 'Helvetica Neue', Arial, sans-serif;
  min-height: 100vh;
  background-color: #f4f7f6;
  color: #333;
}


/* 五彩紙屑特效畫布，需滿版且不可阻擋滑鼠點擊 */
.confetti-layer {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  pointer-events: none;
  z-index: 9999;
}


/* --- 全域按鈕縮放回饋動效 --- */
.nav-btn:active, .tab-btn:active, .action-btn:active:not(:disabled), .preset-btn:active, .score-btn:active, .submit-btn:active {
  transform: scale(0.93) !important;
}
.nav-btn:hover, .action-btn:hover:not(:disabled), .preset-btn:hover, .score-btn:hover, .submit-btn:hover {
  transform: scale(1.03);
}


/* Navbar 樣式 (質感深色) */
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background-color: #1e293b; /* 質感深藍灰 */
  color: #ffffff;
  padding: 16px 24px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}


.navbar-left, .navbar-right {
  flex: 1;
}


.navbar-center {
  text-align: center;
}


.nav-btn {
  display: inline-block;
  background-color: #3b82f6; /* 質感藍色 */
  color: white;
  text-decoration: none;
  padding: 8px 16px;
  border-radius: 6px;
  font-weight: bold;
  transition: all 0.2s ease;
  white-space: nowrap;
}


.nav-btn:hover {
  background-color: #2563eb;
}


.navbar-title {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 600;
  letter-spacing: 1px;
}


/* Tabs 樣式 */
.tabs-container {
  display: flex;
  justify-content: center;
  background-color: #ffffff;
  border-bottom: 2px solid #e2e8f0;
}


.tab-btn {
  flex: 1;
  max-width: 200px;
  background: none;
  border: none;
  padding: 16px 20px;
  font-size: 1.1rem;
  font-weight: bold;
  color: #64748b;
  cursor: pointer;
  position: relative;
  transition: all 0.2s ease;
}


.tab-btn:hover {
  color: #0f172a;
}


.tab-btn.active {
  color: #3b82f6;
}


.tab-btn.active::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 100%;
  height: 3px;
  background-color: #3b82f6;
  border-radius: 3px 3px 0 0;
}


/* Content Area 樣式 */
.content-area {
  padding: 40px 20px;
  max-width: 800px;
  margin: 0 auto;
}


.tab-panel {
  background: #ffffff;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
  min-height: 300px;
}


.tab-panel h2 {
  margin-top: 0;
  color: #1e293b;
}


.tab-panel p {
  color: #64748b;
  line-height: 1.6;
}


/* 工具箱網格排版 (預設手機垂直排列) */
.section-title {
  text-align: center;
  margin-bottom: 24px;
}


.tools-grid {
  display: grid;
  grid-template-columns: 1fr; /* 單欄 */
  gap: 20px;
}


.tool-card {
  background-color: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  transition: background-color 0.3s ease;
}


.tool-card h3 {
  margin-top: 0;
  margin-bottom: 16px;
  color: #334155;
}


/* 抽籤機元件樣式 */
.tool-textarea {
  width: 100%;
  box-sizing: border-box;
  padding: 12px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  resize: vertical;
  font-family: inherit;
  margin-bottom: 10px;
}


.tool-options {
  width: 100%;
  text-align: left;
  margin-bottom: 16px;
  color: #475569;
  font-size: 0.95rem;
}


.action-btn {
  width: 100%;
  padding: 10px;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.15s ease-out;
}


.action-btn.primary { background-color: #3b82f6; color: white; }
.action-btn.primary:hover { background-color: #2563eb; }
.action-btn.primary:disabled { background-color: #94a3b8; cursor: not-allowed; }


.result-display {
  margin-top: 20px;
  font-size: 1.5rem;
  font-weight: bold;
  color: #1e293b;
  min-height: 36px;
}
.result-display.rolling { color: #64748b; font-size: 1.25rem; }


/* 計時器元件樣式 */
.timer-presets {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
.preset-btn {
  padding: 6px 12px;
  border: 1px solid #cbd5e1;
  background: white;
  border-radius: 20px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: all 0.15s ease-out;
}
.preset-btn:hover { background: #f1f5f9; }


.timer-circle-wrap {
  position: relative;
  width: 160px;
  height: 160px;
  margin-bottom: 20px;
  cursor: pointer;
}
.timer-svg { transform: rotate(-90deg); width: 100%; height: 100%; }
.timer-bg { fill: none; stroke: #e2e8f0; stroke-width: 6; }
.timer-progress {
  fill: none; stroke: #10b981; stroke-width: 6;
  stroke-linecap: round;
  stroke-dasharray: 282.7; /* 2 * PI * 45 */
  transition: stroke-dashoffset 1s linear;
}
.timer-text {
  position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
  font-size: 2.2rem; font-weight: bold; font-variant-numeric: tabular-nums; color: #1e293b;
}
.timer-controls { display: flex; gap: 10px; width: 100%; }
.action-btn.secondary { background-color: #e2e8f0; color: #334155; }
.action-btn.secondary.outline { background-color: transparent; border: 2px solid #e2e8f0; }


.flashing-alert { animation: flash-bg 0.8s infinite alternate; }
@keyframes flash-bg { 0% { background-color: #f8fafc; } 100% { background-color: #fef2f2; border-color: #ef4444; } }


/* 記分板元件樣式 */
.tool-input {
  flex: 1;
  padding: 10px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 1rem;
}
.add-group-form {
  display: flex;
  gap: 10px;
  width: 100%;
  margin-bottom: 20px;
}
.inline-btn { width: auto; padding: 10px 20px; }
.group-list { width: 100%; display: flex; flex-direction: column; gap: 10px; position: relative; }
.group-item {
  display: flex;
  align-items: center;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 12px 16px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.02);
  width: 100%;
  box-sizing: border-box;
}
.group-rank { font-size: 1.2rem; font-weight: bold; color: #94a3b8; width: 45px; }
.group-info { flex: 1; display: flex; flex-direction: column; min-width: 0; }
.group-name { font-weight: bold; color: #334155; font-size: 1.1rem; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.group-score { color: #3b82f6; font-weight: bold; margin-top: 4px; }
.group-actions { display: flex; gap: 6px; flex-wrap: wrap; justify-content: flex-end; }
.score-btn {
  padding: 6px 12px;
  border: 1px solid #cbd5e1;
  background: #f8fafc;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
  color: #475569;
  transition: all 0.15s ease-out;
}
.score-btn:hover { background: #e2e8f0; box-shadow: 0 2px 4px rgba(0,0,0,0.05); }
.score-btn.plus { background: #dcfce7; border-color: #a7f3d0; color: #059669; }
.score-btn.plus:hover { background: #bbf7d0; }
.score-btn.delete { background: transparent; border: none; font-size: 1.2rem; padding: 4px 8px; }
.empty-state { text-align: center; color: #94a3b8; padding: 20px; width: 100%; }


/* Vue Transition Group 動畫設定 */
.list-move,
.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}
.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}
.list-leave-active {
  position: absolute;
}


/* --- 測驗卷元件樣式 --- */
.quiz-panel { text-align: left; }
.quiz-result {
  background-color: #f8fafc; border: 2px solid #e2e8f0; border-radius: 12px;
  padding: 20px; text-align: center; margin-bottom: 30px;
}
.quiz-result.pass { border-color: #10b981; background-color: #ecfdf5; }
.quiz-result.fail { border-color: #ef4444; background-color: #fef2f2; }
.score-display { font-size: 1.25rem; margin: 15px 0; }
.score-display span { font-size: 2.5rem; font-weight: bold; }
.quiz-result.pass .score-display span { color: #059669; }
.quiz-result.fail .score-display span { color: #dc2626; }


.question-card {
  background: #ffffff; border: 1px solid #e2e8f0; border-radius: 10px;
  padding: 24px; margin-bottom: 20px; box-shadow: 0 2px 4px rgba(0,0,0,0.02);
}
.question-text { font-size: 1.15rem; font-weight: bold; color: #1e293b; margin-bottom: 16px; }
.question-number { color: #3b82f6; margin-right: 4px; }
.question-type { font-size: 0.9rem; color: #94a3b8; font-weight: normal; margin-left: 8px; }


.options-list { display: flex; flex-direction: column; gap: 12px; }
.option-label {
  display: flex; align-items: center; padding: 12px 16px; border: 2px solid #e2e8f0;
  border-radius: 8px; cursor: pointer; transition: all 0.2s ease; background-color: #f8fafc;
}
.option-label:hover:not(.disabled) { background-color: #f1f5f9; border-color: #cbd5e1; }
.option-label.selected { border-color: #3b82f6; background-color: #eff6ff; }
.option-label.correct { border-color: #10b981; background-color: #d1fae5; color: #065f46; }
.option-label.incorrect { border-color: #ef4444; background-color: #fee2e2; color: #991b1b; }
.option-label.disabled { cursor: not-allowed; opacity: 0.8; }
.option-label input[type="radio"] { margin-right: 12px; transform: scale(1.2); }
.icon { margin-left: auto; font-weight: bold; font-size: 1.2rem; }
.correct-icon { color: #10b981; }
.incorrect-icon { color: #ef4444; }


.explanation-box {
  margin-top: 20px; padding: 16px; background-color: #fffbeb;
  border-left: 4px solid #f59e0b; border-radius: 4px 8px 8px 4px; color: #78350f;
}
.explanation-box strong { color: #b45309; }
.explanation-box p { margin: 8px 0 0 0; line-height: 1.5; }


.submit-btn { margin-top: 10px; padding: 14px; font-size: 1.2rem; }


/* 響應式設計 (RWD) */
@media (max-width: 600px) {
  .navbar {
    flex-direction: column;
    gap: 10px;
    padding: 12px 16px;
  }
 
  .navbar-left, .navbar-right {
    flex: none;
    width: 100%;
    text-align: center;
  }
 
  .navbar-title {
    font-size: 1.25rem;
  }
 
  .tab-btn {
    padding: 12px 10px;
    font-size: 1rem;
  }
 
  .content-area {
    padding: 20px 15px;
  }
 
  .action-btn {
    padding: 14px; /* 增加手機端點擊範圍 */
    font-size: 1.1rem;
  }
 
  .preset-btn {
    padding: 10px 18px; /* 增加手指觸控範圍 */
    font-size: 1rem;
  }


  .group-actions {
    gap: 8px; /* 確保按鈕之間在手機版有足夠的防誤觸間距 */
  }
  .score-btn {
    padding: 10px 14px; /* 放寬觸控範圍 */
    font-size: 1.05rem;
  }
}


/* 電腦版時並排顯示 */
@media (min-width: 768px) {
  .tools-grid {
    grid-template-columns: 1fr 1fr; /* 兩欄並排 */
  }
  /* 讓記分板佔滿兩個欄位，畫面看起來更大氣 */
  .scoreboard-card {
    grid-column: span 2;
  }
}
</style>


 setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'


// 狀態管理：切換 'toolbox' (互動工具箱) 或 'quiz' (數位測驗卷)
const activeTab = ref('toolbox')


// --- p5.js 五彩紙屑 (Confetti) 特效邏輯 ---
const initP5 = () => {
  if (!window.p5) return
  new window.p5((p) => {
    let particles = []
    p.setup = () => {
      let canvas = p.createCanvas(p.windowWidth, p.windowHeight)
      canvas.parent('confetti-container')
      p.clear() // 背景透明
    }
    p.draw = () => {
      p.clear()
      for (let i = particles.length - 1; i >= 0; i--) {
        let pt = particles[i]
        pt.x += pt.vx
        pt.y += pt.vy
        pt.vy += 0.4 // 重力
        pt.angle += pt.spin // 紙屑旋轉
       
        p.push()
        p.noStroke()
        p.fill(pt.color)
        p.translate(pt.x, pt.y)
        p.rotate(pt.angle)
        p.rectMode(p.CENTER)
        p.rect(0, 0, pt.size, pt.size * 0.6)
        p.pop()
       
        if (pt.y > p.windowHeight + 20) particles.splice(i, 1)
      }
    }
    p.windowResized = () => p.resizeCanvas(p.windowWidth, p.windowHeight)
   
    window.fireConfetti = () => {
      for (let i = 0; i < 80; i++) {
        particles.push({
          x: p.windowWidth / 2, y: p.windowHeight / 2,
          vx: p.random(-10, 10), vy: p.random(-15, -5),
          size: p.random(10, 20),
          color: p.color(p.random(255), p.random(255), p.random(255)),
          angle: p.random(p.TWO_PI), spin: p.random(-0.2, 0.2)
        })
      }
    }
  })
}


const triggerConfetti = () => {
  if (window.fireConfetti) window.fireConfetti()
}


// --- 隨機抽籤機邏輯 ---
const namesInput = ref('')
const excludePicked = ref(false)
const currentNameDisplay = ref('等待抽籤...')
const isRolling = ref(false)
let rollInterval = null


const startPicking = () => {
  if (isRolling.value) return
  const nameList = namesInput.value.split('\n').map(n => n.trim()).filter(n => n)
  if (nameList.length === 0) {
    alert('請輸入學生名單！')
    return
  }


  isRolling.value = true
  let counter = 0
  // 模擬滾動動畫
  rollInterval = setInterval(() => {
    currentNameDisplay.value = nameList[Math.floor(Math.random() * nameList.length)]
    counter++
    // 滾動大約 2 秒後停止 (100ms * 20次)
    if (counter > 20) {
      clearInterval(rollInterval)
      const finalIndex = Math.floor(Math.random() * nameList.length)
      const winner = nameList[finalIndex]
      currentNameDisplay.value = `🎉 ${winner} 🎉`
      isRolling.value = false


      triggerConfetti() // 抽中結果噴發紙屑
      // 若勾選排除已抽中者，將其從名單中剔除
      if (excludePicked.value) {
        nameList.splice(finalIndex, 1)
        namesInput.value = nameList.join('\n')
      }
    }
  }, 100)
}


// --- 小組報告計時器邏輯 ---
const timerTotal = ref(0)
const timerLeft = ref(0)
const timerRunning = ref(false)
const timerFinished = ref(false)
let timerInterval = null


const setTimer = (mins) => {
  stopTimer()
  timerTotal.value = mins * 60
  timerLeft.value = mins * 60
  timerFinished.value = false
}


const startTimer = () => {
  if (timerLeft.value <= 0) return
  timerRunning.value = true
  timerFinished.value = false
  timerInterval = setInterval(() => {
    timerLeft.value--
    if (timerLeft.value <= 0) {
      stopTimer()
      timerFinished.value = true
    }
  }, 1000)
}


const stopTimer = () => {
  timerRunning.value = false
  if (timerInterval) clearInterval(timerInterval)
}


const toggleTimer = () => {
  if (timerRunning.value) stopTimer()
  else startTimer()
}


const resetTimer = () => {
  stopTimer()
  timerLeft.value = timerTotal.value
  timerFinished.value = false
}


const formattedTime = computed(() => {
  const m = Math.floor(timerLeft.value / 60)
  const s = timerLeft.value % 60
  return `${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`
})


// 計算 SVG 圓形進度條偏移量 (半徑 45，圓周長 = 2 * Math.PI * 45 ≈ 282.7)
const circleDashoffset = computed(() => {
  const circumference = 2 * Math.PI * 45
  if (timerTotal.value === 0) return circumference
  const progress = timerLeft.value / timerTotal.value
  return circumference * (1 - progress)
})


// --- 小組競賽記分板邏輯 ---
const newGroupName = ref('')
// 從 localStorage 讀取小組資料，若無則預設為空陣列
const groups = ref(JSON.parse(localStorage.getItem('competitionGroups') || '[]'))


// 深度監聽 groups，一有變動就自動寫入 localStorage
watch(groups, (newVal) => {
  localStorage.setItem('competitionGroups', JSON.stringify(newVal))
}, { deep: true })


const addGroup = () => {
  const name = newGroupName.value.trim()
  if (!name) return
  groups.value.push({ id: Date.now(), name, score: 0 })
  newGroupName.value = ''
}


const updateScore = (group, amount) => {
  group.score += amount
  if (amount > 0) triggerConfetti() // 加分噴發紙屑
}


const removeGroup = (id) => {
  groups.value = groups.value.filter(g => g.id !== id)
}


// 使用 computed 自動依照分數(score)由高至低排序
const sortedGroups = computed(() => {
  return [...groups.value].sort((a, b) => b.score - a.score)
})


// --- 數位測驗卷邏輯 ---
// 靜態 JSON 資料模擬題庫
const quizQuestions = ref([
  {
    id: 1,
    type: 'single',
    text: 'Vue.js 的核心特性之一是什麼？',
    options: ['需要編譯成 Java', '組件化開發', '只能用於後端開發', '必須依賴 jQuery 才能運作'],
    answer: 1,
    explanation: 'Vue.js 是一個用於建構使用者介面的漸進式框架，核心特性之一是組件化開發，這使得程式碼更容易維護與重複使用。'
  },
  {
    id: 2,
    type: 'single',
    text: '在 Vue 3 中，宣告響應式狀態推薦使用哪個 API？',
    options: ['useState', 'this.state', 'ref 與 reactive', 'createState'],
    answer: 2,
    explanation: 'Vue 3 引入了 Composition API，官方推薦使用 ref 和 reactive 來建立響應式狀態。'
  },
  {
    id: 3,
    type: 'single',
    text: '下列哪一個指令用於在 Vue 中進行列表渲染？',
    options: ['v-if', 'v-bind', 'v-model', 'v-for'],
    answer: 3,
    explanation: 'v-for 指令可以用來基於一個陣列來渲染一個列表。'
  },
  {
    id: 4,
    type: 'boolean',
    text: 'Vue 是一套用於建置使用者介面的後端框架。',
    options: ['是', '否'],
    answer: 1,
    explanation: '錯誤。Vue 是一套專注於前端 (視圖層) 的框架，並非後端框架。'
  },
  {
    id: 5,
    type: 'boolean',
    text: 'v-model 指令主要用來達成表單輸入和應用狀態的雙向綁定。',
    options: ['是', '否'],
    answer: 0,
    explanation: '正確。v-model 可以在表單 <input>、<textarea> 及 <select> 元素上輕鬆建立雙向資料綁定。'
  }
])


const userAnswers = ref({})
const isSubmitted = ref(false)
const quizScore = ref(0)


const submitQuiz = () => {
  if (Object.keys(userAnswers.value).length < quizQuestions.value.length) {
    return alert('請確認所有題目皆已作答！')
  }
  const pointPerQuestion = 100 / quizQuestions.value.length
  let score = 0
  quizQuestions.value.forEach(q => { if (userAnswers.value[q.id] === q.answer) score += pointPerQuestion })
  quizScore.value = Math.round(score)
  isSubmitted.value = true
}


onMounted(() => {
  // 動態載入 p5.js 函式庫
  const script = document.createElement('script')
  script.src = 'https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.9.0/p5.min.js'
  script.onload = initP5
  document.head.appendChild(script)
})


onUnmounted(() => {
  if (rollInterval) clearInterval(rollInterval)
  if (timerInterval) clearInterval(timerInterval)
})
</script>


<template>
  <div class="app-container">
    <!-- p5.js 紙屑特效的畫布容器 -->
    <div id="confetti-container" class="confetti-layer"></div>


    <!-- 頂部標題列 Navbar -->
    <header class="navbar">
      <!-- 左側按鈕 -->
      <div class="navbar-left">
        <a href="https://www.et.tku.edu.tw/" target="_blank" rel="noopener noreferrer" class="nav-btn">淡江教科系</a>
      </div>
      <!-- 中間標題 -->
      <div class="navbar-center">
        <h1 class="navbar-title">互動程式設計_期中</h1>
      </div>
      <!-- 為了平衡排版預留的右側空間 -->
      <div class="navbar-right"></div>
    </header>


    <!-- 導覽選單 Tabs -->
    <nav class="tabs-container">
      <button
        class="tab-btn"
        :class="{ active: activeTab === 'toolbox' }"
        @click="activeTab = 'toolbox'"
      >
        互動工具箱
      </button>
      <button
        class="tab-btn"
        :class="{ active: activeTab === 'quiz' }"
        @click="activeTab = 'quiz'"
      >
        數位測驗卷
      </button>
    </nav>


    <!-- 主要內容區塊 -->
    <main class="content-area">
      <!-- 工具箱區塊 -->
      <section v-if="activeTab === 'toolbox'" class="tab-panel toolbox-panel">
        <h2 class="section-title">🛠️ 互動工具箱</h2>
        <div class="tools-grid">
         
          <!-- 隨機抽籤機 -->
          <div class="tool-card">
            <h3>🎲 隨機抽籤機</h3>
            <textarea
              v-model="namesInput"
              class="tool-textarea"
              placeholder="請在此輸入學生名單...&#10;（每行輸入一個名字）"
              rows="6"
            ></textarea>
            <div class="tool-options">
              <label><input type="checkbox" v-model="excludePicked" /> 排除已抽中者</label>
            </div>
            <button class="action-btn primary" @click="startPicking" :disabled="isRolling">
              {{ isRolling ? '抽籤中...' : '開始抽籤' }}
            </button>
            <div class="result-display" :class="{ rolling: isRolling }">{{ currentNameDisplay }}</div>
          </div>


          <!-- 小組報告計時器 -->
          <div class="tool-card" :class="{ 'flashing-alert': timerFinished }">
            <h3>⏱️ 小組報告計時器</h3>
            <div class="timer-presets">
              <button class="preset-btn" @click="setTimer(3)">3 分鐘</button>
              <button class="preset-btn" @click="setTimer(5)">5 分鐘</button>
              <button class="preset-btn" @click="setTimer(10)">10 分鐘</button>
            </div>
           
            <div class="timer-circle-wrap" @click="toggleTimer">
              <svg class="timer-svg" viewBox="0 0 100 100">
                <circle class="timer-bg" cx="50" cy="50" r="45"></circle>
                <circle class="timer-progress" cx="50" cy="50" r="45" :stroke-dashoffset="circleDashoffset"></circle>
              </svg>
              <div class="timer-text">{{ formattedTime }}</div>
            </div>
           
            <div class="timer-controls">
              <button class="action-btn secondary" @click="toggleTimer">{{ timerRunning ? '暫停' : '開始' }}</button>
              <button class="action-btn secondary outline" @click="resetTimer">重設</button>
            </div>
          </div>


          <!-- 小組競賽記分板 -->
          <div class="tool-card scoreboard-card">
            <h3>🏆 小組競賽記分板</h3>
            <div class="add-group-form">
              <input v-model="newGroupName" @keyup.enter="addGroup" placeholder="輸入小組名稱..." class="tool-input" />
              <button class="action-btn primary inline-btn" @click="addGroup">新增</button>
            </div>
           
            <!-- 使用 transition-group 來讓排序交換時擁有平滑動畫 -->
            <transition-group name="list" tag="div" class="group-list">
              <div v-for="(group, index) in sortedGroups" :key="group.id" class="group-item">
                <div class="group-rank">#{{ index + 1 }}</div>
                <div class="group-info">
                  <div class="group-name">{{ group.name }}</div>
                  <div class="group-score">{{ group.score }} 分</div>
                </div>
                <div class="group-actions">
                  <button class="score-btn" @click="updateScore(group, -1)">-1</button>
                  <button class="score-btn plus" @click="updateScore(group, 1)">+1</button>
                  <button class="score-btn plus" @click="updateScore(group, 5)">+5</button>
                  <button class="score-btn delete" @click="removeGroup(group.id)" title="刪除小組">🗑️</button>
                </div>
              </div>
            </transition-group>
            <div v-if="groups.length === 0" class="empty-state">尚未新增任何小組</div>
          </div>


        </div>
      </section>


      <!-- 測驗卷區塊 -->
      <section v-else-if="activeTab === 'quiz'" class="tab-panel quiz-panel">
        <h2 class="section-title">📝 數位測驗卷</h2>
       
        <!-- 分數結算區塊 -->
        <div v-if="isSubmitted" class="quiz-result" :class="quizScore >= 60 ? 'pass' : 'fail'">
          <h3>測驗完成！</h3>
          <div class="score-display">您的總分：<span>{{ quizScore }}</span> / 100</div>
        </div>


        <div class="quiz-container">
          <div v-for="(q, index) in quizQuestions" :key="q.id" class="question-card">
            <div class="question-text">
              <span class="question-number">{{ index + 1 }}.</span> {{ q.text }}
              <span class="question-type">({{ q.type === 'single' ? '單選題' : '是非題' }})</span>
            </div>
            <div class="options-list">
              <label v-for="(opt, optIndex) in q.options" :key="optIndex" class="option-label"
                :class="{
                  'selected': !isSubmitted && userAnswers[q.id] === optIndex,
                  'correct': isSubmitted && optIndex === q.answer,
                  'incorrect': isSubmitted && userAnswers[q.id] === optIndex && optIndex !== q.answer,
                  'disabled': isSubmitted
                }">
                <input type="radio" :name="'question-' + q.id" :value="optIndex" v-model="userAnswers[q.id]" :disabled="isSubmitted" />
                <span class="option-text">{{ opt }}</span>
                <span v-if="isSubmitted && optIndex === q.answer" class="icon correct-icon">✓</span>
                <span v-if="isSubmitted && userAnswers[q.id] === optIndex && optIndex !== q.answer" class="icon incorrect-icon">✗</span>
              </label>
            </div>
            <!-- 解析區塊 -->
            <div v-if="isSubmitted" class="explanation-box">
              <strong>💡 解析：</strong>
              <p>{{ q.explanation }}</p>
            </div>
          </div>
        </div>
        <button v-if="!isSubmitted" class="action-btn primary submit-btn" @click="submitQuiz">提交測驗</button>
      </section>
    </main>
  </div>
</template>


<style scoped>
/* 基礎設定 */
.app-container {
  font-family: 'Helvetica Neue', Arial, sans-serif;
  min-height: 100vh;
  background-color: #f4f7f6;
  color: #333;
}


/* 五彩紙屑特效畫布，需滿版且不可阻擋滑鼠點擊 */
.confetti-layer {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  pointer-events: none;
  z-index: 9999;
}


/* --- 全域按鈕縮放回饋動效 --- */
.nav-btn:active, .tab-btn:active, .action-btn:active:not(:disabled), .preset-btn:active, .score-btn:active, .submit-btn:active {
  transform: scale(0.93) !important;
}
.nav-btn:hover, .action-btn:hover:not(:disabled), .preset-btn:hover, .score-btn:hover, .submit-btn:hover {
  transform: scale(1.03);
}


/* Navbar 樣式 (質感深色) */
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background-color: #1e293b; /* 質感深藍灰 */
  color: #ffffff;
  padding: 16px 24px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}


.navbar-left, .navbar-right {
  flex: 1;
}


.navbar-center {
  text-align: center;
}


.nav-btn {
  display: inline-block;
  background-color: #3b82f6; /* 質感藍色 */
  color: white;
  text-decoration: none;
  padding: 8px 16px;
  border-radius: 6px;
  font-weight: bold;
  transition: all 0.2s ease;
  white-space: nowrap;
}


.nav-btn:hover {
  background-color: #2563eb;
}


.navbar-title {
  margin: 0;
  font-size: 1.5rem;
  font-weight: 600;
  letter-spacing: 1px;
}


/* Tabs 樣式 */
.tabs-container {
  display: flex;
  justify-content: center;
  background-color: #ffffff;
  border-bottom: 2px solid #e2e8f0;
}


.tab-btn {
  flex: 1;
  max-width: 200px;
  background: none;
  border: none;
  padding: 16px 20px;
  font-size: 1.1rem;
  font-weight: bold;
  color: #64748b;
  cursor: pointer;
  position: relative;
  transition: all 0.2s ease;
}


.tab-btn:hover {
  color: #0f172a;
}


.tab-btn.active {
  color: #3b82f6;
}


.tab-btn.active::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 100%;
  height: 3px;
  background-color: #3b82f6;
  border-radius: 3px 3px 0 0;
}


/* Content Area 樣式 */
.content-area {
  padding: 40px 20px;
  max-width: 800px;
  margin: 0 auto;
}


.tab-panel {
  background: #ffffff;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
  min-height: 300px;
}


.tab-panel h2 {
  margin-top: 0;
  color: #1e293b;
}


.tab-panel p {
  color: #64748b;
  line-height: 1.6;
}


/* 工具箱網格排版 (預設手機垂直排列) */
.section-title {
  text-align: center;
  margin-bottom: 24px;
}


.tools-grid {
  display: grid;
  grid-template-columns: 1fr; /* 單欄 */
  gap: 20px;
}


.tool-card {
  background-color: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  padding: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  transition: background-color 0.3s ease;
}


.tool-card h3 {
  margin-top: 0;
  margin-bottom: 16px;
  color: #334155;
}


/* 抽籤機元件樣式 */
.tool-textarea {
  width: 100%;
  box-sizing: border-box;
  padding: 12px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  resize: vertical;
  font-family: inherit;
  margin-bottom: 10px;
}


.tool-options {
  width: 100%;
  text-align: left;
  margin-bottom: 16px;
  color: #475569;
  font-size: 0.95rem;
}


.action-btn {
  width: 100%;
  padding: 10px;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.15s ease-out;
}


.action-btn.primary { background-color: #3b82f6; color: white; }
.action-btn.primary:hover { background-color: #2563eb; }
.action-btn.primary:disabled { background-color: #94a3b8; cursor: not-allowed; }


.result-display {
  margin-top: 20px;
  font-size: 1.5rem;
  font-weight: bold;
  color: #1e293b;
  min-height: 36px;
}
.result-display.rolling { color: #64748b; font-size: 1.25rem; }


/* 計時器元件樣式 */
.timer-presets {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
.preset-btn {
  padding: 6px 12px;
  border: 1px solid #cbd5e1;
  background: white;
  border-radius: 20px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: all 0.15s ease-out;
}
.preset-btn:hover { background: #f1f5f9; }


.timer-circle-wrap {
  position: relative;
  width: 160px;
  height: 160px;
  margin-bottom: 20px;
  cursor: pointer;
}
.timer-svg { transform: rotate(-90deg); width: 100%; height: 100%; }
.timer-bg { fill: none; stroke: #e2e8f0; stroke-width: 6; }
.timer-progress {
  fill: none; stroke: #10b981; stroke-width: 6;
  stroke-linecap: round;
  stroke-dasharray: 282.7; /* 2 * PI * 45 */
  transition: stroke-dashoffset 1s linear;
}
.timer-text {
  position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
  font-size: 2.2rem; font-weight: bold; font-variant-numeric: tabular-nums; color: #1e293b;
}
.timer-controls { display: flex; gap: 10px; width: 100%; }
.action-btn.secondary { background-color: #e2e8f0; color: #334155; }
.action-btn.secondary.outline { background-color: transparent; border: 2px solid #e2e8f0; }


.flashing-alert { animation: flash-bg 0.8s infinite alternate; }
@keyframes flash-bg { 0% { background-color: #f8fafc; } 100% { background-color: #fef2f2; border-color: #ef4444; } }


/* 記分板元件樣式 */
.tool-input {
  flex: 1;
  padding: 10px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 1rem;
}
.add-group-form {
  display: flex;
  gap: 10px;
  width: 100%;
  margin-bottom: 20px;
}
.inline-btn { width: auto; padding: 10px 20px; }
.group-list { width: 100%; display: flex; flex-direction: column; gap: 10px; position: relative; }
.group-item {
  display: flex;
  align-items: center;
  background: white;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  padding: 12px 16px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.02);
  width: 100%;
  box-sizing: border-box;
}
.group-rank { font-size: 1.2rem; font-weight: bold; color: #94a3b8; width: 45px; }
.group-info { flex: 1; display: flex; flex-direction: column; min-width: 0; }
.group-name { font-weight: bold; color: #334155; font-size: 1.1rem; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.group-score { color: #3b82f6; font-weight: bold; margin-top: 4px; }
.group-actions { display: flex; gap: 6px; flex-wrap: wrap; justify-content: flex-end; }
.score-btn {
  padding: 6px 12px;
  border: 1px solid #cbd5e1;
  background: #f8fafc;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
  color: #475569;
  transition: all 0.15s ease-out;
}
.score-btn:hover { background: #e2e8f0; box-shadow: 0 2px 4px rgba(0,0,0,0.05); }
.score-btn.plus { background: #dcfce7; border-color: #a7f3d0; color: #059669; }
.score-btn.plus:hover { background: #bbf7d0; }
.score-btn.delete { background: transparent; border: none; font-size: 1.2rem; padding: 4px 8px; }
.empty-state { text-align: center; color: #94a3b8; padding: 20px; width: 100%; }


/* Vue Transition Group 動畫設定 */
.list-move,
.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}
.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(30px);
}
.list-leave-active {
  position: absolute;
}


/* --- 測驗卷元件樣式 --- */
.quiz-panel { text-align: left; }
.quiz-result {
  background-color: #f8fafc; border: 2px solid #e2e8f0; border-radius: 12px;
  padding: 20px; text-align: center; margin-bottom: 30px;
}
.quiz-result.pass { border-color: #10b981; background-color: #ecfdf5; }
.quiz-result.fail { border-color: #ef4444; background-color: #fef2f2; }
.score-display { font-size: 1.25rem; margin: 15px 0; }
.score-display span { font-size: 2.5rem; font-weight: bold; }
.quiz-result.pass .score-display span { color: #059669; }
.quiz-result.fail .score-display span { color: #dc2626; }


.question-card {
  background: #ffffff; border: 1px solid #e2e8f0; border-radius: 10px;
  padding: 24px; margin-bottom: 20px; box-shadow: 0 2px 4px rgba(0,0,0,0.02);
}
.question-text { font-size: 1.15rem; font-weight: bold; color: #1e293b; margin-bottom: 16px; }
.question-number { color: #3b82f6; margin-right: 4px; }
.question-type { font-size: 0.9rem; color: #94a3b8; font-weight: normal; margin-left: 8px; }


.options-list { display: flex; flex-direction: column; gap: 12px; }
.option-label {
  display: flex; align-items: center; padding: 12px 16px; border: 2px solid #e2e8f0;
  border-radius: 8px; cursor: pointer; transition: all 0.2s ease; background-color: #f8fafc;
}
.option-label:hover:not(.disabled) { background-color: #f1f5f9; border-color: #cbd5e1; }
.option-label.selected { border-color: #3b82f6; background-color: #eff6ff; }
.option-label.correct { border-color: #10b981; background-color: #d1fae5; color: #065f46; }
.option-label.incorrect { border-color: #ef4444; background-color: #fee2e2; color: #991b1b; }
.option-label.disabled { cursor: not-allowed; opacity: 0.8; }
.option-label input[type="radio"] { margin-right: 12px; transform: scale(1.2); }
.icon { margin-left: auto; font-weight: bold; font-size: 1.2rem; }
.correct-icon { color: #10b981; }
.incorrect-icon { color: #ef4444; }


.explanation-box {
  margin-top: 20px; padding: 16px; background-color: #fffbeb;
  border-left: 4px solid #f59e0b; border-radius: 4px 8px 8px 4px; color: #78350f;
}
.explanation-box strong { color: #b45309; }
.explanation-box p { margin: 8px 0 0 0; line-height: 1.5; }


.submit-btn { margin-top: 10px; padding: 14px; font-size: 1.2rem; }


/* 響應式設計 (RWD) */
@media (max-width: 600px) {
  .navbar {
    flex-direction: column;
    gap: 10px;
    padding: 12px 16px;
  }
 
  .navbar-left, .navbar-right {
    flex: none;
    width: 100%;
    text-align: center;
  }
 
  .navbar-title {
    font-size: 1.25rem;
  }
 
  .tab-btn {
    padding: 12px 10px;
    font-size: 1rem;
  }
 
  .content-area {
    padding: 20px 15px;
  }
 
  .action-btn {
    padding: 14px; /* 增加手機端點擊範圍 */
    font-size: 1.1rem;
  }
 
  .preset-btn {
    padding: 10px 18px; /* 增加手指觸控範圍 */
    font-size: 1rem;
  }


  .group-actions {
    gap: 8px; /* 確保按鈕之間在手機版有足夠的防誤觸間距 */
  }
  .score-btn {
    padding: 10px 14px; /* 放寬觸控範圍 */
    font-size: 1.05rem;
  }
}


/* 電腦版時並排顯示 */
@media (min-width: 768px) {
  .tools-grid {
    grid-template-columns: 1fr 1fr; /* 兩欄並排 */
  }
  /* 讓記分板佔滿兩個欄位，畫面看起來更大氣 */
  .scoreboard-card {
    grid-column: span 2;
  }
}
</style>



