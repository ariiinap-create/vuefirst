<script setup>
import { ref } from 'vue';

const a = ref("")
const b = ref("")
const result = ref("")
const error = ref("")

function solve() {
    result.value = ""
    error.value = ""

    if (a.value === "" || b.value === "") {
        error.value = "Заполни оба поля эу.."
    } else {
        let numA = Number(a.value)
        let numB = Number(b.value)

        if (isNaN(numA) || isNaN(numB)) {
            error.value = "Введи число пж...а не это........"
        } else if (numA == 0 && numB == 0){
            result.value = "х - любое какое хочешь"
        } else if (numA == 0) {
            result.value = "Решений нет"
        } else {
            let x = -numB / numA
            if (x == 0) {
                x = 0
            }
            result.value = "x =" + x
        }
    }
}
</script>

<template>
    <div class="card">
        <h1>ax + b = 0</h1>

        <div class="field">
            <label>Значение а:</label>
            <input type="text" v-model.trim="a">
        </div>

        <div class="field">
            <label>Значение b:</label>
            <input type="text" v-model.trim="b">
        </div>

        <button @click="solve">ПОГНАЛИ</button>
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