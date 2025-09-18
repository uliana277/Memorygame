<template>
  <div class="full-screen">
    <h1>Memory Master</h1>

    <div class="box">
      <div class="top-panel">
        <div class="texts">
          <p>Time: <span>{{ seconds }}</span> sec.</p>
          <p>Score: <span>{{ score }}</span></p>
          <p>Mistakes: <span>{{ mistakes }}</span></p>
          <div class="difficulty">
            <p>Difficulty</p>
            <div class="diff-buttons">
              <button @click="setDifficulty(4)">Easy</button>
              <button @click="setDifficulty(6)">Medium</button>
              <button @click="setDifficulty(8)">Hard</button>
            </div>
          </div>
        </div>
        <div class="restart-wrap">
          
        </div>
        <div class="theme-toggle">
          <button @click="toggleTheme">
            {{ theme === 'dark' ? '🌙 Night' : '☀️ Day' }}
          </button>
        </div>
      </div>
      
    </div>

    <div class="box2">
      <div class = "win" v-if="hasWon">
        <h2>You won🎉</h2>
       <p style="font-size: 23px;">Change level or restart the Game</p>
       <button class="restart" @click="restartGame">Restart</button>
       <button class="nextLevel" @click="nextLevel">Next Level</button>
      </div>
      <div class = "gameOver" v-if="hasLose">
        <h2>You Lose</h2>
       <p style="font-size: 23px;">Restart the Game</p>
       <button class="restart" @click="restartGame">Restart</button>
      </div>
      <div v-if="!hasWon,!hasLose" >
      <div class="row" v-for="(row, yIndex) in cards" :key="yIndex">
       <Card
      v-for="(card, xIndex) in row"
      :key="xIndex"
      :value="isTurned(xIndex, yIndex) ? card : '?'"
      @click="cardClicked(xIndex, yIndex)"
    />
    </div>
    </div>
 </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'
import Card from './components/Card.vue'

const seconds = ref(0)
const start = ref(false)
const score = ref(0)
const mistakes = ref(0)
const cards = ref([])
const turnedCards = ref([])
const matchedCards = ref([])
const hasWon = ref(false)
const hasLose = ref(false)


let timer = null
const gridSize = ref(4) 

const theme = ref('light')
const toggleTheme = () => {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
  document.documentElement.setAttribute('data-theme', theme.value)
}

onMounted(() => {
  generateCards()

  const savedTheme = localStorage.getItem('theme')
  if (savedTheme) {
    theme.value = savedTheme
    document.documentElement.setAttribute('data-theme', savedTheme)
  }
})

watch(theme, (newTheme) => {
  localStorage.setItem('theme', newTheme)
})

const generateCards = () => {
  const total = gridSize.value * gridSize.value
  let values = Array.from({ length: total / 2 }, (_, i) => i + 1)
  values = [...values, ...values].sort(() => Math.random() - 0.5)

  const rows = []
  while (values.length) {
    rows.push(values.splice(0, gridSize.value))
  }
  cards.value = rows
}

const isTurned = (x, y) => {
  let isMatched = false;

  matchedCards.value.forEach((matched) => {
    if (matched.some((element) => element[0] === x && element[1] === y)) {
      isMatched = true;
    }
  });

  return (
    turnedCards.value.some((element) => element[0] === x && element[1] === y) ||
    isMatched
  )
}


const cardClicked = (x, y) => {
  console.log(turnedCards.value, matchedCards.value)

  if (isTurned(x, y)) return
  if (turnedCards.value.length >= 2)
 return

  turnedCards.value.push([x, y])

  if (!start.value) {
    start.value = true
    timer = setInterval(() => {
      seconds.value++
    }, 1000)
  }

  if (turnedCards.value.length === 2) {
    const [[x1, y1], [x2, y2]] = turnedCards.value
    const val1 = cards.value[y1][x1]
    const val2 = cards.value[y2][x2]
    
    if (val1 === val2) {
      score.value++
      matchedCards.value.push([[x1, y1], [x2, y2]])
      turnedCards.value = []
    } else {
      
      setTimeout(() => {
        turnedCards.value = []
        mistakes.value++ 
      }, 1000)
      
    
    }
    


    if (matchedCards.value.length * 2 === gridSize.value * gridSize.value) {
      hasWon.value = true
      clearInterval(timer)
      
    }
    if (mistakes.value === 3) {
      hasLose.value = true
      clearInterval(timer)
      
      
    }
  }
}

const restartGame = () => {
  clearInterval(timer)
  timer = null
  seconds.value = 0
  start.value = false
  score.value = 0
  turnedCards.value = []
  matchedCards.value = []
  hasWon.value = false
  hasLose.value = false
  mistakes.value = 0
  generateCards()
  
  
}

const setDifficulty = (size) => {
  gridSize.value = size
  restartGame()
}
</script>

<style >
.win  {
  background-color: #9e70da;
  padding: 1rem;
  border-radius: 50px;
  width: 100%;
  height: 190px;
  max-width: 1200px;
  font-size: 50px;
  text-align: center;
  color: #faffc7;
}
.gameOver  {
  background-color: #000000;
  padding: 1rem;
  border-radius: 50px;
  width: 100%;
  height: 190px;
  max-width: 1200px;
  font-size: 50px;
  text-align: center;
  color: #faffc7;
}

:root {
  --bg-color: #9e70da;
  --text-color: #000000;
  --panel-color: #faffc7;
  --button-bg: #9e70da;
  --button-text: #faffc7;
}

[data-theme="dark"] {
  --bg-color: #1e1e1e;
  --text-color: #ffffff;
  --panel-color: #2b2b2b;
  --button-bg: #6a4cad;
  --button-text: #ffffff;
}


body {
  background-color: var(--bg-color);
  color: var(--text-color);
}

.full-screen {
  background-color: var(--bg-color);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 2rem;
  gap: 2rem;
}

h1 {
  background-color: var(--panel-color);
  color: var(--text-color);
  padding: 1rem 2rem;
  border-radius: 10px;
  text-align: center;
  width: 100%;
  max-width: 1200px;
}

.box {
  background-color: var(--panel-color);
  padding: 1rem;
  border-radius: 10px;
  width: 100%;
  max-width: 1200px;
}

.box2 {
  background-color: var(--panel-color);
  padding: 1rem;
  border-radius: 10px;
  width: 100%;
  max-width: 800px;
}

.top-panel {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 1rem;
}

.texts {
  display: flex;
  gap: 2rem;
  align-items: center;
}

.difficulty {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.diff-buttons {
  display: flex;
  gap: 0.5rem;
}

.row {
  display: flex;
  gap: 5px;
  margin-bottom: 5px;
}

button {
  background-color: var(--button-bg);
  color: var(--button-text);
  border: none;
  padding: 0.6rem 1.2rem;
  border-radius: 100px;
  font-weight: bold;
  cursor: pointer;
}

.restart {
  background: linear-gradient(90deg, var(--button-bg), #414fce);
  color: var(--button-text);
  padding: 0.8rem 2rem;
  border-radius: 999px;
}

.theme-toggle button {
  padding: 0.6rem 1.2rem;
  border-radius: 100px;
  background-color: var(--button-bg);
  color: var(--button-text);
  border: none;
  cursor: pointer;
  font-weight: bold;
}
</style>

