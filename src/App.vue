<script setup>
import { ref, computed } from 'vue';

let novatarefa = ref('');

let filtro = ref ('');
let tarefas = ref([
  { id: 1, desc: 'estudar vueJS', status: 'pendente' },
  { id: 2, desc: 'fazer todo-list', status: 'pendente' },
  { id: 3, desc: 'deploy contador vue', status: 'concluida' },
])
let tarefasFiltradas = computed(() => {
  if (filtro.value.trim().length > 0){
    return tarefas.value.filter(item => item.desc.includes(filtro.value));
  }
  else {
    return tarefas.value
  }
})

function adicionartarefa() {
  if (novatarefa.value.trim().length < 5) {
    aviso.value = true;
  } else {
    if (alteracao.value == -1) {
      tarefas.value.push({
        id: Math.max(...tarefas.value.map(item => item.id)) + 1,
        desc: novatarefa.value,
        status: 'pendente'
      });
      novatarefa.value = -1;
    }
  }
}
function deleteTarefa(item) {
  alert(item);
  const posicao = tarefas.value.findIndex(items => items.id === item)
  tarefas.value.splice(posicao, 1);
}
function editarTarefa(item) {
  alteracao.value = tarefas.value.indexOf(item);
  novatarefa.value = item;
}
function marcarConcluida(id) {
  
}

</script>

<template>
  <div class="container">
        <input v-model="novatarefa" @keyup.enter ="adicionartarefa"  type="text" >
        <button class="addtar"
     v-on:click="adicionartarefa">adicionar tarefa
     
  
    </button>
    <ul>
      <li 
        v-for="item in tarefasFiltradas" 
        :key="item.id"
        :class="{ concluida : item.status == 'concluida' }"
        @click="marcarConcluida(item.id)"
      >
        {{ item.desc }}

        <span>
          <a href="#" @click.prevent="editarTarefa(tarefa)">editar</a>
          <a href="#" @click.prevent="deleteTarefa(item.id)">delete</a>
        </span>
      </li>
    </ul>
    <input type="text" placeholder="filtrar tarefas" v-model="filtro">


    </div>
</template>

<style scoped>
  li {
    cursor: pointer;
  }
  .concluida {
    text-decoration: line-through;
  }
</style>
