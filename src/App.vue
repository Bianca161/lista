<script setup>
import ButtonChid from './components/ButtonChid.vue';
</script>

<template>


  <div class="container">
    <h1>
      Lista de Tarefas
    </h1>

    <div class="add">
      <p>
        Adicionar Tarefa:
      </p>

      <input type="text" placeholder="Adicionar nova tarefa" />
      <button>Adicionar</button>

      <ul>
         <Task v-for="tarefa in tarefasFiltradas" :desc="tarefa.desc" :key="tarefa.id"/>
      </ul>
 <ul>
      <Task v-for="tarefa in tarefasFiltradas" :desc="tarefa.desc" :key="tarefa.id" :id="tarefa.id"
      @excluir=""/>
    </ul>
    import Task from "./components/Task.vue";
    </div>
  </div>
</template>

<style scoped></style>
