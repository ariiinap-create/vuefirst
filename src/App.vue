<script setup>
import { ref } from 'vue';

import Lineynoe from './components/lineynoe.vue';
import Kvadratnoe from './components/kvadratnoe.vue';
import Prostmnozh from './components/prostmnozh.vue';
import Systemisch from './components/systemisch.vue';

const activePArt = ref(1)
</script>

<template>
  <div class="page">
<div class="container">
  <div class="menu">
    <button @click="activePArt = 1">Линейное</button>
    <button @click="activePArt = 2">Квадратное</button>
    <button @click="activePArt = 3">Простые множители</button>
    <button @click="activePArt = 4">Системы исчисления </button>
  </div>

  <div class="content">
    <Lineynoe v-if="activePArt == 1" />
    <Kvadratnoe v-else-if="activePArt == 2" />
    <Prostmnozh v-else-if="activePArt == 3" />
    <Systemisch v-else-if="activePArt == 4" />
  </div>

</div>    
  </div>

</template>

<style scoped>



.page {
  min-height: 100vh;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;

background-image: url(https://i.pinimg.com/736x/c4/9e/a7/c49ea7c6577ddaaa3c0be65d6b7bd947.jpg);
background-size: cover;
background-position: center;
background-repeat: no-repeat;
}

.container {
  max-width: 750px;
  width: 100%;
  padding: 25px;
  background-color: rgb(205, 183, 227);
  border-radius: 8px;
  display: flex;
  gap: 30px;
  align-items: flex-start;
  font-family: Arial, Helvetica, sans-serif;
}

.menu {
display: flex;
flex-direction: column;
gap: 10px;
min-width: 170px;
}

.menu button:hover {
  background-color: blueviolet;
}

.content {
  flex: 1;
}

</style>
