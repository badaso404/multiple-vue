<script setup>
import { useRoute } from "vue-router";
import Product from "../data/products.json";

const route = useRoute();
const { owner } = Product.find((p) => p.id === parseInt(route.params.id));
</script>

<template>
  <div>
    <h1>Owner</h1>
  </div>
  <div>
    <h2>{{ owner.name }}</h2>
    <p>Email: {{ owner.email }}</p>
    <p>Phone: {{ owner.phone }}</p>
  </div>
</template>
