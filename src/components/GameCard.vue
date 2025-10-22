<template>
  <div class="game">
    <div v-if="!started" class="start-screen">
      <h2>Игра на реакцию “Найди число”</h2>
      <button class="start-btn" @click="startGame">Начать</button>
    </div>

    <div v-else>
      <div class="header">
        <h2>Найди число: <span>{{ targetNumber }}</span></h2>
        <div class="info">
          <p>⏱ Время: {{ time }} сек</p>
          <p>✅ Очки: {{ score }}</p>
        </div>
      </div>

      <div class="grid" :style="gridStyle">
        <button
          v-for="num in numbers"
          :key="num"
          @click="checkNumber(num)"
          class="cell"
        >
          {{ num }}
        </button>
      </div>

      <p v-if="gameOver" class="result">
        ⏰ Время вышло! <br />
        Твой результат: {{ score }} очков
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onUnmounted } from 'vue'

const started = ref(false)
const gameOver = ref(false)
const time = ref(60)
const score = ref(0)
const targetNumber = ref(0)
const numbers = ref([])
const gridSize = ref(3) // начальная сетка 3x3

let timerInterval

// Стили сетки
const gridStyle = computed(() => ({
  display: 'grid',
  gridTemplateColumns: `repeat(${gridSize.value}, 80px)`,
  gridGap: '10px',
  justifyContent: 'center',
}))

// Генерация уникальных чисел
function generateUniqueNumbers(size) {
  const set = new Set()
  while (set.size < size) {
    set.add(Math.floor(Math.random() * 99) + 1)
  }
  return Array.from(set)
}

// Создаёт новую сетку
function generateGrid() {
  const totalCells = gridSize.value * gridSize.value
  const newNumbers = generateUniqueNumbers(totalCells)
  targetNumber.value =
    newNumbers[Math.floor(Math.random() * newNumbers.length)]
  numbers.value = newNumbers
}

// Увеличение сложности: ровная сетка (3x3 → 4x4 → 5x5)
function increaseDifficulty() {
  if (score.value % 2 === 0 && gridSize.value < 5) {
    gridSize.value++
  }
}

// Проверка числа
function checkNumber(num) {
  if (gameOver.value) return

  if (num === targetNumber.value) {
    score.value++
    increaseDifficulty()
    generateGrid()
  }
}

// Запуск игры
function startGame() {
  started.value = true
  score.value = 0
  gridSize.value = 3
  time.value = 60
  gameOver.value = false
  generateGrid()

  timerInterval = setInterval(() => {
    if (time.value > 0) {
      time.value--
    } else {
      gameOver.value = true
      clearInterval(timerInterval)
    }
  }, 1000)
}

onUnmounted(() => clearInterval(timerInterval))
</script>

<style scoped>
.game {
  text-align: center;
  margin-top: 50px;
  font-family: system-ui, sans-serif;
}

.header {
  margin-bottom: 20px;
}

.grid {
  margin-top: 20px;
}

.cell {
  font-size: 22px;
  padding: 20px;
  border-radius: 12px;
  border: 2px solid #ccc;
  background: #f7f7f7;
  cursor: pointer;
  transition: 0.2s;
}

.cell:hover {
  background: #ffeb99;
}

.result {
  margin-top: 30px;
  font-size: 22px;
  font-weight: bold;
}

.start-screen {
  margin-top: 100px;
}

.start-btn {
  padding: 15px 30px;
  font-size: 20px;
  cursor: pointer;
  border: none;
  background: linear-gradient(90deg, #b8860b, #f5c16c);
  border-radius: 12px;
  color: white;
  font-weight: bold;
  transition: 0.3s;
}

.start-btn:hover {
  transform: scale(1.05);
}
</style>
