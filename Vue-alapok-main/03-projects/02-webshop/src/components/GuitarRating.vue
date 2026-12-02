<script setup>
defineProps({
    guitarrating: {
        type: Number,
        required: true
    }
})
</script>

<template>
    <p>{{"★".repeat(guitarrating)}}{{"☆".repeat(5-guitarrating)}}({{guitarrating}})</p>
</template>

<style scoped>

</style>