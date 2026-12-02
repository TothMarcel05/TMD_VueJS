<script setup>
import GuitarImage from './GuitarImage.vue';

defineProps({
    guitar: {
        type: Object,
        required: true
    }
})
</script>

<template>
    <div>
        <div class = "left-column">
            <GuitarImage :title="guitar.title"/>   
        </div>
        <div class = "right-column">
            <h2>{{guitar.title}}</h2>   
            <p>{{guitar.description}}</p>
            <h2>Price: ${{guitar.price}}</h2>
            <p>{{"★".repeat(guitar.rating)}}({{guitar.rating}})</p>
            <p v-if="guitar.stock == 0" style="color: red;">Out of stock</p>
            <p v-else-if="guitar.stock < 3" style="color: orange;">Last chance, only {{guitar.stock}} left</p>
            <p v-else style="color: green;">In stock</p>
        </div>
    </div>
</template>

<style scoped></style>