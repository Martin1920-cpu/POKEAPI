<template>
  <div>
    <h1>Buscar Pokémon</h1>
    <input v-model="searchTerm" type="text" placeholder="Nombre del pokemon o numero" @keyup.enter="buscarPokemon" />
    <button @click="buscarPokemon">Search</button>
    <div v-if="cargando">Cargando...</div>
    <div v-else-if="error">{{ error }}</div>
    <div v-else-if="pokemon">
      <h2>{{ pokemon.name }}</h2>
      <p>Number: {{ pokemon.id }}</p>
      <img :src="pokemon.sprites.front_default" alt="Pokemon image" />
      <p>Height: {{ pokemon.height }}</p>
      <p>Weight: {{ pokemon.weight }}</p>
      <p>Types: {{ pokemon.types.map(t => t.type.name).join(', ') }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const searchTerm = ref('')
const pokemon = ref(null)
const cargando = ref(false)
const error = ref(null)

const buscarPokemon = async () => {
  if (!searchTerm.value.trim()) return
  cargando.value = true
  error.value = null
  pokemon.value = null
  try {
    const respuesta = await axios.get(`https://pokeapi.co/api/v2/pokemon/${searchTerm.value.toLowerCase()}`)
    pokemon.value = respuesta.data
  } catch (err) {
    error.value = 'Pokémon not found'
  } finally {
    cargando.value = false
  }
}
</script>

<style>
body {
  font-family: Arial, sans-serif;
  margin: 20px;
}
</style>
