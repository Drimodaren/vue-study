<script setup>
import {ref} from 'vue'

const count = ref(0)
function increment() {
  count.value = count.value +1
}
function decrement() {
  count.value = count.value -1
}
</script>

<template>
<div>
  <h1>{{count}}</h1>
  <button @click="increment">Increment</button>
  <button @click="decrement">Decrement</button>
</div>
</template>

<style>
div {
  text-align: center;
  margin-top: 50px;
}

</style>
