<script setup>
import products from "../data/products.json";
import { RouterLink } from "vue-router";
</script>

<template>
  <div>
    <h1>Home</h1>
    <div class="products">
      <RouterLink
        active-class="hover"
        v-for="product in products"
        :key="product.id"
        :to="`/products/${product.id}`"
      >
        {{ product.name }}
      </RouterLink>
    </div>
  </div>
</template>

<style scoped>
.products {
  display: flex;
  flex: wrap;
  gap: 10px;
}
</style>
