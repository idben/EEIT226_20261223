<script setup>
import { ref } from 'vue';
import TestModel2 from './TestModel2.vue';


const userName = ref("小明")
</script>
<template>
    <div>
        <h1>雙向綁定子元件2</h1>
        <!-- <input type="text" v-model="userName"> -->
        <TestModel2 
            v-model="userName"
        />
        <br>
        父層元件的值 : {{ userName }}
    </div>
</template>
<style scoped></style>