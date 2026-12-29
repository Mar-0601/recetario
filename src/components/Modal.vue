
<script setup>
import { onMounted, onUnmounted } from 'vue'

const emit = defineEmits(['cerrar'])

function cerrarConEscape(event) {
  if (event.key === 'Escape') {
    emit('cerrar')
  }
}

onMounted(() => {
  window.addEventListener('keydown', cerrarConEscape)
})

onUnmounted(() => {
  window.removeEventListener('keydown', cerrarConEscape)
})
</script>

<template>
  <div
    class="fixed inset-0 z-50 flex items-center justify-center bg-black/60 p-4"
    @click.self="emit('cerrar')"
  >
    <div class="max-h-[90vh] w-full max-w-2xl overflow-y-auto rounded-2xl bg-white p-6 shadow-2xl">

      <div class="mb-4 flex items-center justify-between">
        <h2 class="text-xl font-bold text-gray-800">
          <slot name="titulo" />
        </h2>

        <button
          @click="emit('cerrar')"
          class="text-2xl text-gray-500 hover:text-red-500"
          aria-label="Cerrar ventana"
        >
          ×
        </button>
      </div>

      <slot />

    </div>
  </div>
</template>
