<script setup>
// import HelloWorld from './components/HelloWorld.vue'
import DisplayInformation from './Library/DisplayInformation.vue';
import InteractiveCounter from './Library/InteractiveCounter.vue';
import ImageDisplay from './Library/ImageDisplay.vue';
import ListDisplay from './Library/ListDisplay.vue';
import StatusDisplay from './Library/StatusDisplay.vue';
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
