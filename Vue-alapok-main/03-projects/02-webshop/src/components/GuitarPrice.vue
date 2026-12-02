<script setup>
defineProps({
    guitarprice: {
        type: Number,
        required: true
    }
})
</script>

<template>
    <p>Price: ${{guitarprice.toFixed(2)}}</p>
</template>

<style scoped>

</style>