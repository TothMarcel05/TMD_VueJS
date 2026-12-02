<script setup>

defineProps({
    guitarstock: {
        type: Number,
        required: true,
    }
})
</script>

<template>
    <p v-if="guitarstock == 0" style="color: red;">Out of stock</p>
    <p v-else-if="guitarstock < 3" style="color: orange;">Last chance, only {{guitarstock}} left</p>
    <p v-else style="color: green;">In stock</p>
</template>
<style scoped>

</style>