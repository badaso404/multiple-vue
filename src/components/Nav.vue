<script setup>
import { RouterLink } from "vue-router";
</script>

<template>
  <div class="nav">
    <div class="nav-a">
      <a href="/"> Home </a>
      <a href="/About"> About</a>
    </div>
    |
    <div class="nav-b">
      <RouterLink active-class="hover" to="/"> Home </RouterLink>
      <RouterLink active-class="hover" to="/About"> About</RouterLink>
    </div>
  </div>
</template>

<style scoped>
.nav {
  display: flex;
  flex: wrap;
}
a {
  margin-right: 10px;
  text-decoration: none;
  color: blue;
}
.nav-a {
  padding-right: 10px;
}
.nav-b {
  padding-left: 10px;
}
.hover {
  color: white;
  background-color: blue;
  padding: 2px 5px;
  border-radius: 3px;
  text-decoration: none;
}
</style>
s
