<script setup>
import { computed } from 'vue';

const props = defineProps({
    size: {
        type: String,
        default: "md"
    }
})

const iconSize = computed(() => {
    if(props.size == "sm") return "fa-xs"
    if(props.size == "lg") return "fa-3x"
    return "fa-xl"
})
</script>
<template>
    <button 
        :class="['btn', 'btn-primary', 'btn-color1', 'm-1', 'd-flex', 'align-items-center']"
    >
        <slot name="icon" :iconSize="iconSize"></slot>
        <slot name="default">我是按鈕</slot>
    </button>
</template>
<style scoped>
.btn-color1 {
    --bs-btn-color: #fff;
    --bs-btn-bg: #7c3aed;
    --bs-btn-border-color: #7c3aed;
    --bs-btn-hover-color: #fff;
    --bs-btn-hover-bg: #6d28d9;
    --bs-btn-hover-border-color: #6d28d9;
    --bs-btn-active-color: #fff;
    --bs-btn-active-bg: #5b21b6;
    --bs-btn-active-border-color: #5b21b6;
    --bs-btn-disabled-color: #fff;
    --bs-btn-disabled-bg: #c4b5fd;
    --bs-btn-disabled-border-color: #c4b5fd;
}
</style>