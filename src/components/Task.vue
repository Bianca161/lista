<script setup>
defineProps(['texto']) 
</script>

<template>
  <div class="task-card">

    <span>{{ texto }}</span>

    <button @click="$emit('remover')">Excluir</button>
  </div>
</template>

<style scoped>

</style>