<script setup>
import { ref } from "vue";
import axios from "axios";
function print() {
  axios.get("http://localhost:3000/c").then((res) => {
    xxx.value = res.data;
  });
}

function oye(x, y) {
  var c = x + y;
  return c;
}
const xxx = ref("");
</script>

<template>
  <div>
    <button @click="print()">hehe</button>
    <h1>{{ xxx }}</h1>
  </div>
</template>
<style scoped></style>
