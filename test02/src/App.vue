<script setup lang="ts">
import MyButton1 from './components/MyButton1.vue';
import MyButton2 from './components/MyButton2.vue';

</script>

<script setup></script>
<template>
  <div class="container pt-5">
    <!-- <MyButton1 size="sm">
      <template #icon>
        <i class="fa-solid fa-registered"></i>
      </template>
      註冊
    </MyButton1>
    <br><br>
    <MyButton1>
      登入
      <template #icon>
        <i class="fa-solid fa-right-to-bracket"></i>
      </template>
    </MyButton1>
    <br><br>
    <MyButton1 size="lg">
      <template #icon>
        <i class="fa-solid fa-bookmark"></i>
      </template>
      加入我的最愛
    </MyButton1> -->

    <!-- MyButton2 size 只改變 icon 大小 -->
    <MyButton2 size="sm">
      <template #icon="{iconSize}">
        <i :class="['fa-solid', 'fa-registered', iconSize]"></i>
      </template>
      註冊
    </MyButton2>
    <br><br>
    <MyButton2>
      登入
      <template #icon="{iconSize}">
        <i :class="['fa-solid', 'fa-right-to-bracket', iconSize]"></i>
      </template>
    </MyButton2>
    <br><br>
    <MyButton2 size="lg">
      <template #icon="{iconSize}">
        <i :class="['fa-solid', 'fa-bookmark', iconSize]"></i>
      </template>
      加入我的最愛
    </MyButton2>
    <br><br>
    <i class="fa-solid fa-bookmark fa-xs"></i>
    <i class="fa-solid fa-bookmark fa-xl"></i>
    <i class="fa-solid fa-bookmark fa-3x"></i>
  </div>
</template>
<style scoped></style>