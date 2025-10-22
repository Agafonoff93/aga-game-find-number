<template>
  <div class="home">
    <h1>Добро пожаловать в Aga Game 🎮</h1>
    <router-link to="/game">
      <button>Начать игру</button>
    </router-link>
  </div>
</template>

<script setup>
// Можно пока оставить пустым
</script>

<style scoped>
.home {
  text-align: center;
  margin-top: 100px;
}
button {
  padding: 10px 20px;
  font-size: 18px;
  cursor: pointer;
}
</style>
