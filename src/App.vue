<script setup>
import { ref } from "vue";
import axios from "axios";

function getList() {
  axios.get("http://localhost:3000/f").then((res) => {
    items.value = res.data;
  });
}
var items = ref([]);
</script>

<template>
  <div>
    <button @click="getList()">hehe</button>
    <ul>
      <li v-for="(item, index) in items" :key="item">
        {{ item }} –> {{ index }}
      </li>
    </ul>
  </div>
</template>
<style scoped></style>
