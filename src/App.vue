<script setup>
// import HelloWorld from './components/HelloWorld.vue'
import DisplayInformation from './components/DisplayInformation.vue';
import InteractiveCounter from './components/InteractiveCounter.vue';
import ImageDisplay from './components/ImageDisplay.vue';
import ListDisplay from './components/ListDisplay.vue';
import StatusDisplay from './components/StatusDisplay.vue';
</script>

<template>
  <DisplayInformation
    MemberName="Amber Perote"
    MembershipID="21830"
    Program="BSIT"
    YearLevel="3"
  />
  
  <InteractiveCounter />
  <ImageDisplay />
  <ListDisplay />
  <StatusDisplay />
  </template>
