<script setup lang="ts">

defineProps<{ msg: string }>()

</script>

<template>
  <h1 class="hello" >{{ msg }}</h1>

</template>

<style scoped>
.hello{
  color: green;
}
.hello:hover {
  color: blue;
  font-size: 10vh;
}

</style>
