<script setup lang="ts">
import { ref } from 'vue'

const isSpinning = ref(false)

function toggleSpin() {
  isSpinning.value = true
  setTimeout(() => {
    isSpinning.value = false
  }, 600)
}
</script>

<template>
  <div class="container">
    <h1 class="title">
      <span class="berglind-wrap" :class="{ spin: isSpinning }"><span class="berglind">Berglind</span></span><span class="rest"> the AI CEO</span>
    </h1>
    <button class="spin-btn" @click="toggleSpin">Spin Berglind</button>
  </div>
</template>

<style scoped>
.container {
  text-align: center;
  margin-top: 4rem;
}

.title {
  font-family: 'Pacifico', cursive;
  font-size: 3rem;
}

.berglind-wrap {
  display: inline-block;
}

.berglind {
  display: inline-block;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.berglind-wrap.spin {
  animation: spin 0.6s ease-in-out;
}

.rest {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

@keyframes spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.spin-btn {
  margin-top: 1.5rem;
  padding: 0.5rem 1rem;
  font-size: 1rem;
  cursor: pointer;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 0.5rem;
  font-family: inherit;
}

.spin-btn:hover {
  opacity: 0.9;
}
</style>
