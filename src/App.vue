<script setup>
import {ref, reactive} from 'vue'
import axios from 'axios'


const produtos = ref([])
const novo_produto = reactive({
  nome: '',
  preco: '0',
})

async function buscarProdutos() {
  const response = await axios.get("/produtos")
  produtos.value = response.data
}

async function adicionarProduto() {
  await axios.post('/produtos', novo_produto)
  novo_produto.nome = ''
  novo_produto.preco = 0
}


</script>

<template>
  <h1>Listagem de produtos</h1>
  <form>
    <input v-model="novo_produto.nome" placeholder="Nome do produto" />
    <input v-model.number="novo_produto.preco" placeholder="Preço do produto" type="number" />
    <button @click.prevent="adicionarProduto">Adicionar produto</button>
  </form>

  <ul>
    <li v-for="produto in produtos" :key="produto.id">
      {{ produto.nome}}
    </li>
  </ul>
  <button @click="buscarProdutos">buscar</button>
</template>

<style scoped></style>

