<script setup>
import { ref } from 'vue';
import TestModel from './TestModel.vue';


const userName = ref("小明")
</script>
<template>
    <div>
        <h1>雙向綁定子元件</h1>
        <!-- <input type="text" v-model="userName"> -->
        <TestModel 
            :modelValue="userName" 
            @update:modelValue="userName = $event" 
        />
        <br>
        父層元件的值 : {{ userName }}
    </div>
</template>
<style scoped></style>