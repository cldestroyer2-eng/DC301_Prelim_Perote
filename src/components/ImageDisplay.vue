<script setup>

import {ref} from 'vue'

const image = ref("https://stanforddaily.com/wp-content/uploads/2018/05/building-aisle-library-public-library-inventory-bookselling-24143-pxhere.com_.jpg")

</script>

<template>

<div>
    <br>
    <img :src="image" style="width: 300px; height: 300px;">
</div>

</template>