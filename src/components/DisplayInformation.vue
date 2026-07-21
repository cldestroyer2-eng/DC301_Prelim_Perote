<script setup>

import { ref } from 'vue'

defineProps({
    MemberName: String,
    MembershipID: String,
    Program: String,
    YearLevel: Number
})

</script>

<template>

    <h1>Member Name: {{ MemberName }}</h1>
    <p>Membership ID: {{ MembershipID }}</p>
    <p>Program: {{ Program }}</p>
    <p>Year Level: {{ YearLevel }}rd year</p>
 
    
</template>

