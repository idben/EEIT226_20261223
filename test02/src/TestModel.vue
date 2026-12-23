<script setup>
const props = defineProps({
    modelValue: {
        type: String,
        required: true
    }
})

const emit = defineEmits(['update:modelValue'])
</script>
<template>
    <div class="card">
        <!-- :value="props.modelValue" 這段是顯示用 -->
        <input 
            type="text" 
            :value="props.modelValue"
            @input="emit('update:modelValue', $event.target.value)"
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