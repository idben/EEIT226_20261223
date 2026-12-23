<script setup>
const props = defineProps({
    name: {
        type: String,
        required: true
    }
})

const emit = defineEmits(['greet', 'remove'])
</script>
<template>
    <div>
        <p>{{ props.name }}</p>
        <button @click="emit('greet', props.name)">打招呼</button>
        <button @click="emit('remove', props.name)">移除</button>
    </div>
</template>
<style scoped></style>