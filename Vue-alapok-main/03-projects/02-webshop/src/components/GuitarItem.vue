<script setup>
import GuitarImage from './GuitarImage.vue';
import GuitarTitle from './GuitarTitle.vue';
import GuitarDescription from './GuitarDescription.vue';
import GuitarPrice from './GuitarPrice.vue';
import GuitarRating from './GuitarRating.vue';
import GuitarStock from './GuitarStock.vue';
import CartButton from './CartButton.vue';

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
            <GuitarRating :guitarrating="guitar.rating"/>
            <GuitarStock :guitarstock="guitar.stock"/>
            <CartButton v-if="guitar.stock > 0" :guitar="guitar"/>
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