<script setup>
import { ref, watch } from 'vue';
const props = defineProps({
    guitar: {
        type: Object,
        required: true
    }
})

const count = ref(0);

watch (count, () => {
    const minCount = 0;
    const maxCount = props.guitar.stock;
    if (count.value < minCount) {
        count.value = minCount;
    } else if (count.value > maxCount) {
        count.value = maxCount;
    }
});

function handleDecreaseCountClick(){
    if (count.value > 0) {
        count.value--;
    }
}
function handleIncreaseCountClick(){
    if (count.value < props.guitar.stock) {
        count.value++;
    }
}
</script>

<template>
    <div class="cart">
        <button @click = "handleDecreaseCountClick()">-</button>
        <input v-model="count" type ="text" name="" id="">
        <button @click = "handleIncreaseCountClick()">+</button>
        <button @click = "handleCartButtonClick()" class = "add-to-cart">Add to cart</button>
       
    </div>
</template>

<style scoped>
button{    
    padding: 0.5rem 1rem;
    background: var(--dark);
    color: var(--light);
}
input{ 
    padding: 0.5rem;
    width: 1rem;
}
</style>