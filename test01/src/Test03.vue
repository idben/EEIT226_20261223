<script setup>
import { computed, ref } from 'vue';

const todos = ref([
  { id: 1, text: '學習 Vue', completed: true },
  { id: 2, text: '完成專案', completed: false },
  { id: 3, text: '準備簡報', completed: false },
])
const filter = ref("all") // all / active / completed

const totalCount = computed(()=>todos.value.length)
// const completedCount = computed(()=>{
//     return todos.value.filter((value)=>{
//         if(value.completed == true){
//             return true
//         }
//         return false
//     }).length
// })

const completedCount = computed(() => todos.value.filter(value => value.completed).length)

const reaminingCount = computed(() => todos.value.filter(value => !value.completed).length)

const filteredTodos = computed(() => {
    switch(filter.value){
        case 'active':
            return todos.value.filter(t => !t.completed);
        case 'completed':
            return todos.value.filter(t => t.completed);
        default:
            return todos.value
    }
})
</script>
<template>
    <div>
        <h1>待辦事項</h1>
        <button class="filter-btn" :class="{active: filter == 'all'}" @click="filter = 'all'">全部</button>
        <button class="filter-btn" :class="{active: filter == 'active'}" @click="filter = 'active'">待處理</button>
        <button class="filter-btn" :class="{active: filter == 'completed'}" @click="filter = 'completed'">已完成</button>
        
        <ul>
            <li 
            v-for="todo in filteredTodos" 
            :key="todo.id"
            :class="{done: todo.completed}"
            >
                {{ todo.text }}
            </li>
        </ul>
        <div>全部: {{ totalCount }}</div>
        <div>待處理: {{ reaminingCount }}</div>
        <div>已完成: {{ completedCount }}</div>
    </div>
</template>
<style scoped>
.done {
  text-decoration: line-through;
  color: #aaa;
}
.filter-btn {
  padding: 6px 14px;
  border: none;
  background: #f1f3f4;
  border-radius: 16px;
  cursor: pointer;
}
.filter-btn.active {
  background: #0984e3;
  color: white;
}
</style>