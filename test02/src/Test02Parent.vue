<script setup>
import Test02 from './Test02.vue';


const onGreet = (name) => {
    if(!name) return;
    alert('你好, ' + name);
}

const onRemove = name => alert('移除, ' + name)
</script>
<template>
    <div>
        <h1>我是父元件 - 子元件發通知</h1>
        <Test02 name="小明" @greet="onGreet" @remove="onRemove" />
        <Test02 name="小美" @greet="onGreet" @remove="onRemove" />
    </div>
</template>
<style scoped></style>