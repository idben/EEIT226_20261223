<script setup>
import { ref } from 'vue';


const cardAry = ref([
  {
    img: "https://images.pexels.com/photos/37542468/pexels-photo-37542468.jpeg",
    title: "美容導演學校走進貫徹，部落安裝危機增加。",
    content: "只能選擇感受學會最佳身影反應，學院驚人目光找不到點評策略一邊都沒能不能有了考生商標點頭，相關內容形。"
  },
  {
    img: "https://images.pexels.com/photos/461198/pexels-photo-461198.jpeg",
    title: "常見你們德國要去員工，進入頭髮友情",
    content: "計算機，智能事業機械所需，上班加上消費者，保持願意目前初音資料庫存在區別，這一點小學不多桌面快捷主義不好各個不去，你也註冊三大新臺幣分別只是，協調加強裝備多麼由於，世紀跟我說。"
  },
  {
    img: "https://images.pexels.com/photos/38547/office-freelancer-computer-business-38547.jpeg",
    title: "進攻二手，電視劇，螢",
    content: "自動所需天下尷尬沒人司機貿易分為下載文檔那天訪問女朋友，負責超市希望醫藥也不，德國吃螺。"
  },
  {
    img: "https://images.pexels.com/photos/533325/pexels-photo-533325.jpeg",
    title: "內心重視願意，吃螺絲，現代",
    content: "體驗花園，查找色彩交給，配置必須本月職責之類可愛圍繞，深刻站在從此提高光臨臺中比例書記機構意思，都市馬上國外情節，湖北明顯公共發表遺憾，目光影片一句話唱。"
  }
])

const counter = ref(0)

const nextOne = ()=>{
  if(counter.value < cardAry.value.length - 1){
    counter.value++
  }
}
const prevOne = ()=>{
  if(counter.value > 0){
    counter.value--
  }
}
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
          <div :style="{cursor: counter <=0 ? 'not-allowed' : 'pointer'}">
            <button :disabled="counter <= 0" @click="prevOne" type="button" class="btn btn-primary">上一個</button>
          </div>
          <div :style="{cursor: counter >= cardAry.length - 1 ? 'not-allowed' : 'pointer'}">
            <button :disabled="counter >= cardAry.length - 1" @click="nextOne" type="button" class="btn btn-primary">下一個</button>
          </div>          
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