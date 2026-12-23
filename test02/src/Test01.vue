<script setup>
defineProps({
    name: {
        type: String,
        required: true
    },
    age: {
        type: Number,
        default: 18
    }
})
</script>
<template>
    <div class="card">
        <p>姓名: {{ name }}</p>
        <p>年齡: {{ age }}</p>
    </div>
</template>
<style scoped></style>