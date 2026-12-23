<script setup>
import { ref } from 'vue';

const message = ref("我是子元件")
</script>
<template>
    <div class="child">{{ message }}</div>
</template>
<style scoped>
.child{
    display: inline-block;
    background-color: #dbee6a;
    font-size: 24px;
    padding-left: 24px;
    padding-right: 24px;
    border-radius: 9999px;
    user-select: none;
}
</style>