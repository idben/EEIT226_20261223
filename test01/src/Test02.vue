<script setup>
import { computed, ref } from 'vue';


const price = ref(100)
const quantity = ref(3)
// const total = computed(() => {
//     return price.value * quantity.value
// })
// Arrow func 的簡寫
const total = computed(() => price.value * quantity.value)
</script>
<template>
    <div>
        <h1>計算屬性</h1>
        <div>
            單價：<input type="number" v-model.number="price">
        </div>
        <div>
            數量：<input type="number" v-model.number="quantity">
        </div>
        <div>
            總價：{{ total }}
        </div>
    </div>
</template>
<style scoped></style>