<template>
  <div class="min-h-screen flex items-center justify-center bg-gray-100">
    <div class="bg-white p-6 rounded-lg shadow-md w-80 text-center">
      <h1 class="text-2xl font-bold text-blue-600 mb-4">
        Vue + Tailwind
      </h1>

      <p class="text-gray-700 mb-4">
        Count: <span class="font-semibold">{{ count }}</span>
      </p>

      <div class="flex justify-center gap-4">
        <button
          @click="count--"
          class="px-4 py-2 bg-red-500 text-white rounded hover:bg-red-600"
        >
          -
        </button>

        <button
          @click="count++"
          class="px-4 py-2 bg-green-500 text-white rounded hover:bg-green-600"
        >
          +
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<style scoped>
/* Tailwind handles styling */
</style>
