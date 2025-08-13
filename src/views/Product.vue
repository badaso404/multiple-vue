<script setup>
import { useRoute, useRouter, RouterView } from "vue-router";
import products from "../data/products.json";

const route = useRoute();
const router = useRouter();
const productId = parseInt(route.params.id);

const product = products.find((p) => p.id === productId);

function showOwner() {
  router.push({
    name: "owner",
    params: { id: productId },
  });
}
</script>

<template>
  <div v-if="product">
    <h1>{{ product.name }}</h1>
    <ul>
      <li>Price: {{ product.price }}</li>
      <li>Description : {{ product.description }}</li>
    </ul>
    <button @click="showOwner">Owner</button>
    <RouterView />
  </div>
  <div v-else>
    <h1>Product not found</h1>
  </div>
</template>
