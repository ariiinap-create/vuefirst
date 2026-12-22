<script setup>
import { ref } from 'vue';

const numInput = ref('');
const result = ref('');
const error = ref('');

function factorize() {
  result.value = '';
  error.value = '';

  if (numInput.value === '') {
    error.value = 'ч..ч...ис..число...';
  } else {
    let n = Number(numInput.value);

    if (isNaN(n) || n <= 0 || n % 1 != 0) {
      error.value = 'Целое. Положительное. Больше нуля. Введи';
    } else if (n == 1) {
      result.value = '1 лох без простых множителей';
    } else {
      let delitel = 2;
      let factors = '';

      while (n > 1) {
        if (n % delitel == 0) {
          if (factors == '') {
            factors = '' + delitel;
          } else {
            factors = factors + ' * ' + delitel;
          }
          n = n / delitel;
        } else {
          delitel++;
        }
      }

      result.value = 'ответик: ' + factors;
    }
  }
}
</script>

<template>
  <div class="card">
    <h2>Простые множители</h2>

    <div class="field">
      <label>Целое число больше 0:</label>
      <input type="text" v-model.trim="numInput">
    </div>

    <button @click="factorize">Скибиди тоилет ризз</button>

    <div v-if="error" class="error">{{ error }}</div>
    <div v-if="result" class="result">{{ result }}</div>
  </div>
</template>

<style scoped>
.card {
    background-color: rgb(206, 188, 223);
    display: flex;
    flex-direction: column;
    gap: 12px;
    align-items: center;
}

.field {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    width: 250px;
}

input {
    width: 100%;
    padding: 8px;
    margin-top: 4px;
    border: 1px solid #f3f0f5;
    box-sizing: border-box;
}

button {
    background-color: rgb(128, 100, 154);
}

.error {
    color: red;
    font-weight: bold;
}

.result {
    color: green;
    font-weight: bold;
    font-size: 18px;
    background-color: rgb(194, 255, 188);
}
</style>