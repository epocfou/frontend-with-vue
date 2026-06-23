<script setup>
import { ref } from "vue";
import axios from "axios";

var innercount = 0;

function getImages() {
  axios.get("http://localhost:3000/g").then((res) => {
    for (var i = 0; i < res.data.length; i++) {
      items.value.push(res.data[i]);
    }
    innercount = innercount + res.data.length;
  });
}
var items = ref([]);
</script>

<template>
  <div class="container">
    <div class="center-align">
      <ul>
        <li v-for="(item, index) in items">
          <img :src="item" />
        </li>
      </ul>
      <a @click="getImages()" class="waves-effect waves-light btn-large"
        >Click
        <p style="display: inline" id="innercount">{{ innercount }}</p></a
      >
    </div>
  </div>
</template>
<style scoped></style>
