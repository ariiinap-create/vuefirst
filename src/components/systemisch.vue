<script setup>
import { ref } from 'vue';

const numberInput = ref('');
const fromBase = ref('');
const toBase = ref('');
const result = ref('');
const error = ref('');

function convert() {
  result.value = '';
  error.value = '';

  if (numberInput.value === '' || fromBase.value === ''  ||toBase.value === '') {
    error.value = 'Число..надо...и выбери все.....';
  } else {
    let baseFrom = Number(fromBase.value);
    let baseTo = Number(toBase.value);
    let str = numberInput.value;

    let isNegative = false;
    if (str[0] == '-') {
      isNegative = true;
      str = str.slice(1);
    }

    if (str.length == 0) {
      error.value = 'Нормальное число введи';
    } else {
let decimal = 0;
let hasError = false;

for (let i = 0; i < str.length && !hasError; i++) {
  let ch = str[i];

  if (ch < '0' || ch > '9') {
    error.value = 'число..должно быть целым..и БЫТЬ ЧИСЛОМ';
    hasError = true;
  } else {
    let digit = Number(ch);
    if (digit >= baseFrom) {
      error.value = 'Это: ' + digit + ' не подходит для системы исчисления ' + baseFrom + '!';
      hasError = true;
    } else {
      decimal = decimal * baseFrom + digit;
    }
  }
}

      if (!hasError) {
        if (decimal == 0) {
          result.value = '0...';
        } else {
          let converted = '';
          while (decimal > 0) {
            let remainder = decimal % baseTo;
            converted = remainder + converted;
            decimal = Math.floor(decimal / baseTo);
          }

          if (isNegative) {
            converted = '-' + converted;
          }

          result.value = 'Результат: ' + converted;
        }
      }
    }
  }
}
</script>

<template>
  <div class="card">
    <h2>Системы исчисления</h2>

    <div class="field">
      <label>Введи целое число:</label>
      <input type="text" v-model.trim="numberInput">
    </div>

    <div class="field">
      <label>Из какой системы:</label>
      <select v-model="fromBase">
        <option value="" disabled>Выберите систему</option>
        <option value="2">2 (двоичная)</option>
        <option value="3">3 (троичная)</option>
        <option value="4">4 (четверичная)</option>
        <option value="5">5 (пятеричная)</option>
        <option value="6">6 (шестеричная)</option>
        <option value="7">7 (семеричная)</option>
        <option value="8">8 (восьмеричная)</option>
        <option value="9">9 (девятеричная)</option>
        <option value="10">10 (десятичная)</option>
      </select>
    </div>

    <div class="field">
      <label>В какую систему:</label>
      <select v-model="toBase">
        <option value="" disabled>Выберите систему</option>
        <option value="2">2 (двоичная)</option>
        <option value="3">3 (троичная)</option>
        <option value="4">4 (четверичная)</option>
        <option value="5">5 (пятеричная)</option>
        <option value="6">6 (шестеричная)</option>
        <option value="7">7 (семеричная)</option>
        <option value="8">8 (восьмеричная)</option>
        <option value="9">9 (девятеричная)</option>
        <option value="10">10 (десятичная)</option>
      </select>
    </div>

    <button @click="convert">Делать грязь</button>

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