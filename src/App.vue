<template>
  <div class="pokedex-container">
    <h1 class="title">Buscar Pokemon</h1>
    <div class="search-container">
      <input v-model="searchTerm" type="text" placeholder="Nombre del Pokémon o número" @keyup.enter="buscarPokemon" class="search-input" />
      <button @click="buscarPokemon" class="search-button">Buscar</button>
    </div>
    <div v-if="cargando" class="loading">Cargando...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else-if="pokemon" class="pokemon-card">
      <div class="card-header" :style="getCardHeaderStyle()">
        <h2 class="pokemon-name">{{ pokemon.name.toUpperCase() }}</h2>
        <p class="pokemon-id">#{{ String(pokemon.id).padStart(3, '0') }}</p>
      </div>
      <div class="card-body">
        <div class="pokemon-image">
          <img :src="pokemon.sprites.front_default" alt="Imagen del Pokémon" />
        </div>
        <div class="pokemon-details">
          <div class="detail-section">
            <h3>Información Básica</h3>
            <p><strong>Altura:</strong> {{ pokemon.height / 10 }} m</p>
            <p><strong>Peso:</strong> {{ pokemon.weight / 10 }} kg</p>
            <p><strong>Tipos:</strong> <span v-for="type in pokemon.types" :key="type.type.name" class="type-badge" :class="type.type.name">{{ type.type.name }}</span></p>
          </div>
          <div class="detail-section">
            <h3>Habilidades</h3>
            <ul>
              <li v-for="ability in pokemon.abilities" :key="ability.ability.name">{{ ability.ability.name }} <span v-if="ability.is_hidden">(Oculta)</span></li>
            </ul>
          </div>
          <div class="detail-section">
            <h3>Debilidades</h3>
            <div v-if="weaknesses.length > 0">
              <span v-for="weak in weaknesses" :key="weak" class="type-badge" :class="weak">{{ weak }}</span>
            </div>
            <p v-else>No tiene debilidades conocidas.</p>
          </div>
          <div class="detail-section">
            <h3>Estadísticas Base</h3>
            <div v-for="stat in pokemon.stats" :key="stat.stat.name" class="stat-bar">
              <span class="stat-name">{{ stat.stat.name.toUpperCase() }}</span>
              <div class="stat-value">{{ stat.base_stat }}</div>
              <div class="stat-fill" :style="{ width: (stat.base_stat / 255) * 100 + '%', ...getStatFillStyle() }"></div>
            </div>
          </div>
        </div>
      </div>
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
const weaknesses = ref([])

const getTypeColor = (type) => {
  const colors = {
    normal: '#A8A878',
    fire: '#F08030',
    water: '#6890F0',
    electric: '#F8D030',
    grass: '#78C850',
    ice: '#98D8D8',
    fighting: '#C03028',
    poison: '#A040A0',
    ground: '#E0C068',
    flying: '#A890F0',
    psychic: '#F85888',
    bug: '#A8B820',
    rock: '#B8A038',
    ghost: '#705898',
    dragon: '#7038F8',
    dark: '#705848',
    steel: '#B8B8D0',
    fairy: '#EE99AC'
  }
  return colors[type] || '#667eea'
}

const getCardHeaderStyle = () => {
  if (!pokemon.value) return {}
  const types = pokemon.value.types
  if (types.length === 1) {
    const color = getTypeColor(types[0].type.name)
    return { background: color }
  } else {
    const colors = types.map(t => getTypeColor(t.type.name))
    return { background: `linear-gradient(45deg, ${colors.join(', ')})` }
  }
}

const getStatFillStyle = () => {
  if (!pokemon.value) return {}
  const types = pokemon.value.types
  if (types.length === 1) {
    const color = getTypeColor(types[0].type.name)
    return { background: `linear-gradient(90deg, ${color}, ${color}aa)` }
  } else {
    const colors = types.map(t => getTypeColor(t.type.name))
    return { background: `linear-gradient(90deg, ${colors.join(', ')})` }
  }
}

const buscarPokemon = async () => {
  if (!searchTerm.value.trim()) return
  cargando.value = true
  error.value = null
  pokemon.value = null
  weaknesses.value = []
  try {
    const respuesta = await axios.get(`https://pokeapi.co/api/v2/pokemon/${searchTerm.value.toLowerCase()}`)
    pokemon.value = respuesta.data
    // debilidades
    const typePromises = pokemon.value.types.map(type => axios.get(type.type.url))
    const typeResponses = await Promise.all(typePromises)
    const allWeaknesses = new Set()
    typeResponses.forEach(res => {
      res.data.damage_relations.double_damage_from.forEach(weak => allWeaknesses.add(weak.name))
    })
    weaknesses.value = Array.from(allWeaknesses)
  } catch (err) {
    error.value = 'Pokémon no encontrado, ingrese un nombre o número válido.'
  } finally {
    cargando.value = false
  }
}
</script>

<style>

* {
  font-family: 'Ketchum';
}

body {
  font-family: 'Ketchum', sans-serif;
  background: url('/kubone.jpg') no-repeat center center fixed;
  background-size: cover;
  margin: 0;
  padding: 20px;
  min-height: 100vh;
  color: #333;
}

.pokedex-container {
  max-width: 1400px;
  width: 95%;
  margin: 0 auto;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  padding: 40px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
}

.title {
  text-align: center;
  color: #fce300;
  font-size: 6em;
  margin-bottom: 40px;
  text-shadow: 2px 2px 4px rgb(0, 35, 233);
}

.search-container {
  display: flex;
  justify-content: center;
  margin-bottom: 30px;
}

.search-input {
  padding: 15px 25px;
  font-size: 18px;
  border: 2px solid #ddd;
  border-radius: 25px 0 0 25px;
  width: 400px;
  outline: none;
  transition: border-color 0.3s;
}

.search-input:focus {
  border-color: #667eea;
}

.search-button {
  padding: 15px 40px;
  font-size: 18px;
  background: linear-gradient(45deg, #6677bb, #1552d8);
  color: rgb(247, 231, 20);
  border: none;
  border-radius: 0 25px 25px 0;
  cursor: pointer;
  transition: transform 0.2s;
}

.search-button:hover {
  transform: scale(1.05);
}

.loading, .error {
  text-align: center;
  font-size: 18px;
  margin: 20px 0;
}

.error {
  color: #e74c3c;
}

.pokemon-card {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  animation: slideIn 0.5s ease-out;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.card-header {
  color: white;
  padding: 20px;
  text-align: center;
}

.pokemon-name {
  margin: 0;
  font-size: 2.5em;
  font-weight: bold;
}

.pokemon-id {
  margin: 5px 0 0 0;
  font-size: 1.2em;
  opacity: 0.9;
}

.card-body {
  display: flex;
  padding: 30px;
}

.pokemon-image {
  flex: 0.5;
  text-align: center;
  margin-right: 20px;
}

.pokemon-image img {
  max-width: 200px;
  height: 200px;
  border-radius: 10px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);

}

.pokemon-details {
  flex: 2;
}

.detail-section {
  margin-bottom: 20px;
}

.detail-section h3 {
  color: #2c3e50;
  border-bottom: 2px solid #464957;
  padding-bottom: 8px;
  margin-bottom: 15px;
  font-size: 1.3em;
}

.detail-section p {
  margin: 8px 0;
  font-size: 1.1em;
}

.type-badge {
  display: inline-block;
  padding: 6px 15px;
  margin: 3px;
  border-radius: 20px;
  color: white;
  font-size: 1em;
  font-weight: bold;
  text-transform: capitalize;
}

.type-badge.normal { background-color: #A8A878; }
.type-badge.fire { background-color: #F08030; }
.type-badge.water { background-color: #6890F0; }
.type-badge.electric { background-color: #F8D030; }
.type-badge.grass { background-color: #78C850; }
.type-badge.ice { background-color: #98D8D8; }
.type-badge.fighting { background-color: #C03028; }
.type-badge.poison { background-color: #A040A0; }
.type-badge.ground { background-color: #E0C068; }
.type-badge.flying { background-color: #A890F0; }
.type-badge.psychic { background-color: #F85888; }
.type-badge.bug { background-color: #A8B820; }
.type-badge.rock { background-color: #B8A038; }
.type-badge.ghost { background-color: #705898; }
.type-badge.dragon { background-color: #7038F8; }
.type-badge.dark { background-color: #705848; }
.type-badge.steel { background-color: #B8B8D0; }
.type-badge.fairy { background-color: #EE99AC; }

.detail-section ul {
  list-style-type: none;
  padding: 0;
}

.detail-section li {
  background: #f8f9fa;
  margin: 6px 0;
  padding: 10px 15px;
  border-radius: 5px;
  border-left: 4px solid #444852;
  font-size: 1.05em;
}

.stat-bar {
  display: flex;
  align-items: center;
  margin: 8px 0;
  position: relative;
}

.stat-name {
  width: 140px;
  font-size: 1em;
  font-weight: bold;
}

.stat-value {
  width: 50px;
  text-align: right;
  margin-right: 15px;
  font-weight: bold;
  font-size: 1.1em;
}

.stat-fill {
  flex: 1;
  height: 25px;
  border-radius: 12px;
  position: relative;
  overflow: hidden;
}

.stat-fill::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  height: 100%;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 10px;
}

@media (max-width: 768px) {
  .card-body {
    flex-direction: column;
  }

  .pokemon-image {
    margin-right: 0;
    margin-bottom: 20px;
  }

  .search-container {
    flex-direction: column;
  }

  .search-input {
    border-radius: 25px;
    margin-bottom: 10px;
  }

  .search-button {
    border-radius: 25px;
  }
}
</style>
