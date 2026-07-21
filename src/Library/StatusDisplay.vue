<script setup>

import {ref} from 'vue'

const status = ref(true);

</script>

<template>

<div>
    <h1>Classification</h1>
    <p v-if="status == false">Active</p>
    <p v-else>Expired</p>
</div>
</template>