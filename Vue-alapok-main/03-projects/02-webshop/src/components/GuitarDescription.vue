<script setup>
defineProps({
    guitardescription: {
        type: String,
        required: true
    }
})
</script>

<template>
    <p>{{guitardescription}}</p>
</template>

<style scoped>

</style>