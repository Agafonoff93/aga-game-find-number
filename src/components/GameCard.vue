<template>
  <div class="game-card">
    <h2>Найди число: {{ targetNumber }}</h2>
    <div class="numbers">
      <button v-for="num in numbers" :key="num" @click="checkNumber(num)">
        {{ num }}
      </button>
    </div>
    <p v-if="message">{{ message }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const targetNumber = ref(Math.floor(Math.random() * 100) + 1)
const numbers = ref([targetNumber.value, 1, 35, 7, 885, 40].sort(() => Math.random() - 0.5))
const message = ref('')

function checkNumber(num) {
  if (num === targetNumber.value) {
    message.value = 'Верно!'
  } else {
    message.value = 'Попробуй ещё раз'
  }
}
</script>

<style scoped>
button { margin: 5px; padding: 10px; font-size: 18px; }
</style>
