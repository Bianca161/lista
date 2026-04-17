<script setup>
defineProps(['clique'])
</script>

<template>

  <button @click.prevent="$emit('clique')">
    <slot>

    </slot>
  </button>
  
</template>

<style scoped>

</style>