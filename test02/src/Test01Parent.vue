<script setup lang="ts">
import Test01 from './Test01.vue';

</script>

<script setup></script>
<template>
    <div>
        <h1>我是父元件</h1>
        <Test01 name="小明" :age="38" />
        <Test01 name="小華" />
    </div>
</template>
<style scoped></style>