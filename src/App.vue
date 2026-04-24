<script setup>
import { ref, computed } from 'vue'
import ProdutoChild from './components/ProdutoChild.vue'
import { listaProdutos } from './data/produtos';

const produtos = ref(listaProdutos);
const novaTarefa = ref('');
const alterando = ref(-1);
const filtro = ref('');


function salvarEdicao() {
  if (!novaTarefa.value.trim()) return;

  if (alterando.value !== -1) {

    produtos.value[alterando.value].desc = novaTarefa.value;
    alterando.value = -1;
  } else {

    const novoId = produtos.value.length + 1;
    produtos.value.push({ id: novoId, desc: novaTarefa.value, status: 'pendente' });
  }
  novaTarefa.value = '';
}

function editarTarefa(id) {
  const item = produtos.value.find(p => p.id === id);
  if (item) {
    alterando.value = produtos.value.indexOf(item);
    novaTarefa.value = item.desc;
  }
}

function excluirTarefa(id) {
  produtos.value = produtos.value.filter(p => p.id !== id);
}


function alternarStatus(id) {
  const posicao = produtos.value.findIndex(item => item.id === id);
  if (posicao !== -1) {
    const novoStatus = produtos.value[posicao].status === 'pendente' ? 'concluida' : 'pendente';
    produtos.value[posicao].status = novoStatus;
  }
}

const totalPendentes = computed(() => {
  return produtos.value.filter(item => item.status === 'pendente').length;
});

const totalConcluidas = computed(() => {
  return produtos.value.filter(item => item.status === 'concluida').length;
});

const tarefasFiltradas = computed(() => {
  if (filtro.value.trim().length > 0) {
    return produtos.value.filter(item => item.desc.toLowerCase().includes(filtro.value.toLowerCase()));
  } else {
    return produtos.value;
  }
});

</script>

<template>
  <div class="container">
    <h1>Lista de Tarefa:</h1>

    <div v-show="alterando !== -1">
      <label>Editar Tarefa</label>
      <input type="text" v-model="novaTarefa" placeholder="Digite a nova tarefa">
      <button @click.prevent="salvarEdicao()">Salvar</button>
      <button @click.prevent="alterando = -1; novaTarefa = ''">Cancelar</button>
    </div>

    <div v-show="alterando === -1">
      <label>Adicionar Tarefa</label>
      <input type="text" v-model="novaTarefa" placeholder="Digite a nova tarefa">
      <button @click.prevent="salvarEdicao()">Adicionar Tarefa</button>

    </div>

    <div>
      <ul>
        <ProdutoChild v-for="produto in tarefasFiltradas" :key="produto.id" :desc="produto.desc"
          :status="produto.status" :id="produto.id" @excluir="excluirTarefa" @alternar="alternarStatus"
          @editar="editarTarefa">

        </ProdutoChild>
      </ul>

    </div>

    <input type="text" placeholder="Filtrar Tarefas" v-model="filtro">

    <div class="contador">
      <p>Pendentes: {{ totalPendentes }}</p>
      <p>Concluídas: {{ totalConcluidas }}</p>
    </div>
  </div>
</template>

<style scoped>
.container {
  padding: 30px;
  background-color: #f9f9f9;
  border-radius: 8px;

}

button {
  background-color: rgb(50, 6, 100);
  border: none;
  color: white;
  font-size: 14px;
  border-radius: 6px;
  box-shadow: rgb(69, 96, 176) 1px 1px 3px;
  margin: 7px 10px;
  padding: 3px 10px;
}

h1 {
  color: rgb(92, 29, 194);
  font-weight: bold;
  padding: 1vw 7vw;
  font-size: 2vw;
}

input {
  padding: 3px;
  border-radius: 6px;
  border: 1px solid #ccc;
  font-size: 14px;
}

p {
  display: flex;
  font-size: 15px;
  color: rgb(119, 28, 161);
  font-weight: bold;
}
</style>
