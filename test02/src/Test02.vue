<script setup>
const props = defineProps({
    name: {
        type: String,
        required: true
    }
})

// const emit = defineEmits(['greet', 'remove'])
const emit = defineEmits({
    greet: (name) => {
        // 回傳 true/false
        if(!name){
            console.warn('greet 事件缺少 name 參數');
            return false
        }
        return true
    },
    remove: null
})
</script>
<template>
    <div>
        <p>{{ props.name }}</p>
        <button @click="emit('greet')">打招呼</button>
        <button @click="emit('remove', props.name)">移除</button>
    </div>
</template>
<style scoped></style>