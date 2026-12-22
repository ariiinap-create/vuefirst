<script setup>
import { ref } from 'vue';

const a = ref("")
const b = ref("")
const c = ref("")
const result = ref("")
const error = ref("")

function solve() {
    result.value = ""
    error.value = ""

    if (a.value === "" || b.value === "" || c.value === "") {
        error.value = "ВВЕДИ ЧТО-НИБУДЬ"
    } else {
        let numA = Number(a.value)
        let numB = Number(b.value)
        let numC = Number(c.value)

        if (isNaN(numA) || isNaN(numB) || isNaN(numC)) {
            error.value = "Цифры....пж..."
        } else if (numA == 0) {
            error.value = "Нет. Не 0. Отказано."
        } else {
            let d = numB * numB - 4 * numA * numC

            if (d<0) {
                result.value = "Уродец некий мистер D меньше 0. Корней нет"
            } else if (d == 0) {
                let x = -numB / (2*numA)
                if (x==0) {
                    x = 0
                }
                result.value = "x =" + x
            } else  {
                let x1 = (-numB + Math.sqrt(d)) / (2*numA)
                let x2 = (-numB - Math.sqrt(d)) / (2*numA)
                result.value = " x1 =" + x1 + " x2 =" + x2
            }
        }
    }
}
</script>

<template>

    <div class="card">
<h1>ax <sup>2</sup>+ bx + c = 0</h1>

<div class="field">
<label>Введите а:</label>
<input type="text" v-model.trim="a">
</div>

<div class="field">
<label>Введите b:</label>
<input type="text" v-model.trim="b">
</div>

<div class="field">
<label>Введите c:</label>
<input type="text" v-model.trim="c">
</div>

<button @click="solve">Гугугага</button>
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