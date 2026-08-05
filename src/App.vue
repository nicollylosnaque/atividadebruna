<script setup lang="ts">
import {ref} from 'vue';

let nome = ref('')
let ano  = ref(0)

const mostrar = ref(false);

const enviar = ()=>{
  mostrar.value = true;
}

const voltar = ()=>{
  mostrar.value = false;
}

</script>

<template>
  <h1>Atividade nome e ano Vue.js</h1>

  <div v-if="!mostrar">
  <label for="nome">Digite seu nome:</label>
  <input type="text" id="nome" v-model="nome">

  <label for="data">Digite seu ano de nascimento:</label>
  <input type="number" id="datanascimento" v-model="ano">
  
  <div>
    <button @click="enviar">Enviar</button>
  </div>
</div>
  <div v-if="mostrar">
    <p>Seu nome é {{ nome }}</p>
    <p>Sua idade é {{ 2026 - ano }}</p>
    <button @click="voltar">Voltar</button>
  </div>
  
</template>

<style scoped></style>