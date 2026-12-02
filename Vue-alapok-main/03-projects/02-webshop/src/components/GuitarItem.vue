<script setup>
import GuitarImage from './GuitarImage.vue';
import GuitarTitle from './GuitarTitle.vue';
import GuitarDescription from './GuitarDescription.vue';
import GuitarPrice from './GuitarPrice.vue';
import GuitarRating from './GuitarRating.vue';
import GuitarStock from './GuitarStock.vue';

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
            <GuitarTitle :guitartitle="guitar.title"/>
            <GuitarDescription :guitardescription="guitar.description"/>
            <GuitarPrice :guitarprice="guitar.price"/>
            <p>{{"★".repeat(guitar.rating)}}{{"☆".repeat(5-guitar.rating)}}({{guitar.rating}})</p>
            <GuitarRating :guitarrating="guitar.rating"/>
            <p v-if="guitar.stock == 0" style="color: red;">Out of stock</p>
            <p v-else-if="guitar.stock < 3" style="color: orange;">Last chance, only {{guitar.stock}} left</p>
            <p v-else style="color: green;">In stock</p>
            <GuitarStock :title="guitar.stock"/>
        </div>
    </div>
</template>

<style scoped>
.left-column {
    float: left;
    width: 10%;
}   

.right-column {
    float: left;
    width: 90%;
}
</style>