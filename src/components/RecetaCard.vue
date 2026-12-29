
<script setup>
defineProps({
  receta: {
    type: Object,
    required: true
  },
  esFavorita: {
    type: Boolean,
    default: false
  }
})

defineEmits(['ver-detalle', 'favorita'])
</script>

<template>
  <article class="overflow-hidden rounded-2xl bg-white shadow-md transition hover:-translate-y-1 hover:shadow-xl">

    <img
      :src="receta.imagen"
      :alt="receta.nombre"
      class="h-48 w-full object-cover"
    />

    <div class="p-5">

      <div class="mb-3 flex items-center justify-between">
        <span class="rounded-full bg-orange-100 px-3 py-1 text-sm text-orange-700">
          {{ receta.categoria }}
        </span>

        <button
          @click="$emit('favorita', receta.id)"
          class="text-2xl"
          :class="esFavorita ? 'text-red-500' : 'text-gray-300'"
          :aria-label="esFavorita ? 'Quitar de favoritas' : 'Añadir a favoritas'"
        >
          ♥
        </button>
      </div>

      <h2 class="mb-3 text-xl font-bold text-gray-800">
        {{ receta.nombre }}
      </h2>

      <div class="mb-4 flex justify-between text-sm text-gray-500">
        <span>⏱ {{ receta.tiempo }} min</span>
        <span>{{ receta.dificultad }}</span>
      </div>

      <button
        @click="$emit('ver-detalle', receta)"
        class="w-full rounded-lg bg-orange-500 py-2 font-semibold text-white transition hover:bg-orange-600"
      >
        Ver receta
      </button>

    </div>
  </article>
</template>
