<script setup>
import { ref } from 'vue'
import ListaChild from './components/ListaChild.vue'

import { useListaStore } from './stores/listaStore'
const listaStore = useListaStore()
  
</script>

<template>
  <div class="container">
    <h1>Lista de Tarefas</h1>

    <div>
      <ul></ul>
    </div>
  </div>
</template>

<style scoped></style>
