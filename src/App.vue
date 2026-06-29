<script setup>
import { ref, onMounted } from "vue";
import axios from "axios";

var innercount = 0;
var items = ref([]);

onMounted(() => {
  axios.get("http://localhost:3000/h").then((aaa) => {
    for (var i = 0; i < aaa.data.length; i++) {
      items.value.push(aaa.data[i]);
    }
    innercount = innercount + aaa.data.length;
  });
});

function getImages() {
  axios.get("http://localhost:3000/g").then((res) => {
    for (var i = 0; i < res.data.length; i++) {
      items.value.push(res.data[i]);
    }
    innercount = innercount + res.data.length;
  });
}

function copy(v) {
  navigator.clipboard
    .writeText(v)
    .then(() => {
      console.log("copied");
    })
    .catch((err) => {
      console.log(err);
    });
}
</script>

<template>
  <div class="container">
    <div class="center-align">
      <ul>
        <li v-for="(item, index) in items">
          <img :src="item" @click="copy(item)" />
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
