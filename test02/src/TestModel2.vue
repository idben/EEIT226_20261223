<script setup>
const model = defineModel({
    type: String,
    required: true
})
</script>
<template>
    <div class="card">
        <input 
            type="text" 
            v-model="model"
        >
    </div>
</template>
<style scoped>
.card{
    display: inline-block;
    padding: 5px;
    background-color: #f37878;
    border-radius: 4px;
    input{
        border: 0
    }
}
</style>