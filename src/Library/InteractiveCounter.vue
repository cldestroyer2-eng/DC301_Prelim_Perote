<script setup>
import { ref } from 'vue'

const borrowedBooks = ref(0)

const borrow = () => {
  borrowedBooks.value += 1
}

const returned = () => {
  if (borrowedBooks.value > 0) {
    borrowedBooks.value -= 1
  }
}
</script>

<template>
  <div>    
    <p>Borrowed Books: {{ borrowedBooks }}</p>
    <button type="button" @click="borrow">Borrow</button>
    <button type="button" @click="returned">Return</button>
  </div>
</template>
