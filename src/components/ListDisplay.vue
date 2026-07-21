<script setup>

import {ref} from 'vue'

const books = ref([
    'The Hobbit',
    '1984',
    'To Kill a Mockingbird',
    'Pride and Prejudice',
    'The Great Gatsby'
])

</script>

<template>

<div>
    <h1>Books</h1>
    <ul>
        <li v-for="book in books" :key="book">{{ book }}</li>
    </ul>
</div>
</template>