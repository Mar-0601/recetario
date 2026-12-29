
<script setup>
import { ref, computed } from 'vue'
import recetas from './data/recetas.json'
import RecetaCard from './components/RecetaCard.vue'
import Modal from './components/Modal.vue'

const busqueda = ref('')
const categoriaSeleccionada = ref('Todas')
const dificultadSeleccionada = ref('Todas')
const soloFavoritas = ref(false)

const favoritas = ref(
  JSON.parse(localStorage.getItem('favoritas')) || []
)

const recetaSeleccionada = ref(null)
const raciones = ref(2)

const categorias = computed(() => [
  'Todas',
  ...new Set(recetas.map(receta => receta.categoria))
])

const recetasFiltradas = computed(() => {
  return recetas.filter(receta => {
    const texto = busqueda.value.toLowerCase()

    const coincideBusqueda =
      receta.nombre.toLowerCase().includes(texto) ||
      receta.ingredientes.some(ingrediente =>
        ingrediente.nombre.toLowerCase().includes(texto)
      )

    const coincideCategoria =
      categoriaSeleccionada.value === 'Todas' ||
      receta.categoria === categoriaSeleccionada.value

    const coincideDificultad =
      dificultadSeleccionada.value === 'Todas' ||
      receta.dificultad === dificultadSeleccionada.value

    const coincideFavoritas =
      !soloFavoritas.value || favoritas.value.includes(receta.id)

    return coincideBusqueda &&
      coincideCategoria &&
      coincideDificultad &&
      coincideFavoritas
  })
})

function alternarFavorita(id) {
  if (favoritas.value.includes(id)) {
    favoritas.value = favoritas.value.filter(favorita => favorita !== id)
  } else {
    favoritas.value.push(id)
  }

  localStorage.setItem('favoritas', JSON.stringify(favoritas.value))
}

function limpiarFiltros() {
  busqueda.value = ''
  categoriaSeleccionada.value = 'Todas'
  dificultadSeleccionada.value = 'Todas'
  soloFavoritas.value = false
}

function abrirModal(receta) {
  recetaSeleccionada.value = receta
  raciones.value = 2
}

function cerrarModal() {
  recetaSeleccionada.value = null
}
</script>

<template>
  <main class="min-h-screen bg-orange-50 px-4 py-8">

    <div class="mx-auto max-w-7xl">

      <header class="mb-8 text-center">
        <h1 class="mb-2 text-4xl font-bold text-orange-600">
          Mi Recetario
        </h1>

        <p class="text-gray-600">
          Descubre recetas deliciosas para cada ocasión
        </p>
      </header>

      <!-- Buscador y filtros -->
      <section class="mb-8 space-y-5 rounded-2xl bg-white p-5 shadow-sm">

        <input
          v-model="busqueda"
          type="text"
          placeholder="Buscar por receta o ingrediente..."
          class="w-full rounded-lg border border-gray-300 p-3 outline-none focus:border-orange-500"
        />

        <!-- Categorías -->
        <div class="flex flex-wrap gap-2">
          <button
            v-for="categoria in categorias"
            :key="categoria"
            @click="categoriaSeleccionada = categoria"
            class="rounded-full px-4 py-2 text-sm font-medium transition"
            :class="categoriaSeleccionada === categoria
              ? 'bg-orange-500 text-white'
              : 'bg-orange-100 text-orange-700 hover:bg-orange-200'"
          >
            {{ categoria }}
          </button>
        </div>

        <!-- Dificultad y favoritas -->
        <div class="flex flex-wrap items-center justify-between gap-4">

          <select
            v-model="dificultadSeleccionada"
            class="rounded-lg border border-gray-300 p-2"
          >
            <option value="Todas">Todas las dificultades</option>
            <option value="Fácil">Fácil</option>
            <option value="Media">Media</option>
            <option value="Difícil">Difícil</option>
          </select>

          <button
            @click="soloFavoritas = !soloFavoritas"
            class="rounded-lg px-4 py-2 font-semibold transition"
            :class="soloFavoritas
              ? 'bg-red-500 text-white'
              : 'bg-red-100 text-red-600'"
          >
            ♥ {{ soloFavoritas ? 'Ver todas' : 'Ver favoritas' }}
            ({{ favoritas.length }})
          </button>

        </div>

        <!-- Limpiar filtros -->
        <button
          @click="limpiarFiltros"
          class="rounded-lg bg-gray-100 px-4 py-2 text-sm font-semibold text-gray-700 transition hover:bg-gray-200"
        >
          Limpiar filtros
        </button>

      </section>

      <p class="mb-4 text-gray-600">
        {{ recetasFiltradas.length }} recetas encontradas
      </p>

      <!-- Listado de recetas -->
      <section
        v-if="recetasFiltradas.length"
        class="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3"
      >
        <RecetaCard
          v-for="receta in recetasFiltradas"
          :key="receta.id"
          :receta="receta"
          :es-favorita="favoritas.includes(receta.id)"
          @ver-detalle="abrirModal"
          @favorita="alternarFavorita"
        />
      </section>

      <p v-else class="py-12 text-center text-gray-500">
        No se han encontrado recetas.
      </p>

    </div>

    <!-- Modal de detalles -->
    <Teleport to="body">
      <Modal
        v-if="recetaSeleccionada"
        @cerrar="cerrarModal"
      >

        <template #titulo>
          {{ recetaSeleccionada.nombre }}
        </template>

        <img
          :src="recetaSeleccionada.imagen"
          :alt="recetaSeleccionada.nombre"
          class="mb-4 h-56 w-full rounded-xl object-cover"
        />

        <p class="mb-4 text-gray-600">
          {{ recetaSeleccionada.tiempo }} minutos ·
          {{ recetaSeleccionada.dificultad }}
        </p>

        <!-- Raciones -->
        <div class="mb-5">
          <label class="mb-2 block font-semibold">
            Número de raciones:
          </label>

          <input
            v-model.number="raciones"
            type="number"
            min="1"
            class="w-24 rounded-lg border border-gray-300 p-2"
          />
        </div>

        <!-- Ingredientes -->
        <h3 class="mb-3 text-lg font-bold text-orange-600">
          Ingredientes
        </h3>

        <ul class="mb-6 list-inside list-disc space-y-2">
          <li
            v-for="ingrediente in recetaSeleccionada.ingredientes"
            :key="ingrediente.nombre"
          >
            {{ Math.round(ingrediente.cantidad * Math.max(1, raciones) / 2 * 100) / 100 }}
            {{ ingrediente.unidad }}
            de {{ ingrediente.nombre }}
          </li>
        </ul>

        <!-- Preparación -->
        <h3 class="mb-3 text-lg font-bold text-orange-600">
          Preparación
        </h3>

        <ol class="list-inside list-decimal space-y-3">
          <li
            v-for="(paso, index) in recetaSeleccionada.pasos"
            :key="index"
          >
            {{ paso }}
          </li>
        </ol>

      </Modal>
    </Teleport>

  </main>
</template>

