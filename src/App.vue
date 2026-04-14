<script setup>
import Task from './components/Task.vue'

export default {
  components: {
    Task
  },
  data() {
    return {
      novaTarefa: '', 
      listaTarefas: [] 
    }
  },
  methods: {
    adicionarTarefa() {
      if (this.novaTarefa.trim() !== '') {
        this.listaTarefas.push(this.novaTarefa);
        this.novaTarefa = ''; 
      }
    },
    excluirTarefa(index) {
      
      this.listaTarefas.splice(index, 1);
    }
  }
}
</script>

<template>
  <div id="app">
    <h2>Minha Lista de Tarefas</h2>

    <div class="input-group">
      <input 
        v-model="novaTarefa" 
        @keyup.enter="adicionarTarefa" 
        placeholder="Digite uma tarefa..."
      >
      <button @click="adicionarTarefa">Adicionar</button>
    </div>

    <div class="lista">
      <Task 
        v-for="(tarefa, index) in listaTarefas" 
        :key="index" 
        :texto="tarefa" 
        @remover="excluirTarefa(index)"
      />
    </div>
    
  </div>
</template>


<style scoped>

</style>