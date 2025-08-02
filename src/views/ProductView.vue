<script setup>
import { useRoute } from 'vue-router';

const route = useRoute();
</script>

<template>
  <main>
    {{ route.params.id }}
  </main>
</template>
