<script setup>
import { ref } from 'vue';


const cardAry = ref([
  {
    img: "https://images.pexels.com/photos/37542468/pexels-photo-37542468.jpeg",
    title: "美容導演學校走進貫徹，部落安裝危機增加。",
    content: "只能選擇感受學會最佳身影反應，學院驚人目光找不到點評策略一邊都沒能不能有了考生商標點頭，相關內容形。"
  }
])

const counter = ref(0)
</script>
<template>
  <div class="container mt-3">
    <div class="d-flex justify-content-center">
      <div class="card w400px mh300px">
        <img :src="cardAry[counter].img" class="card-img-top" alt="...">
        <div class="card-body">
          <h3 class="fw-bold">
            {{ cardAry[counter].title }}
          </h3>
          <p>
            {{ cardAry[counter].content }}
          </p>
        </div>
        <div class="card-footer bg-white d-flex justify-content-between border-top-0">
          <button type="button" class="btn btn-primary">上一個</button>
          <button type="button" class="btn btn-primary">下一個</button>
        </div>
      </div>
    </div>
  </div>
</template>
<style scoped>
.w400px {
  width: 400px;
}

.mh300px {
  min-height: 300px;
}
</style>