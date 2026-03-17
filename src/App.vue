<script setup>
  const now = new Date();
</script>

<template>
  {{ now.toLocaleDateString('ru-RU') }}
</template>

<style scoped>
</style>
