<script setup>
// Marche de niveau : cinq barres qui montent, remplies jusqu'au niveau i dans la couleur du niveau.
// Décorative : le nom du niveau, à côté, porte le sens.
defineProps({ i: { type: Number, required: true }, color: String, size: { type: Number, default: 16 } })
</script>

<template>
  <svg :width="size * 1.25" :height="size" viewBox="0 0 20 16" aria-hidden="true" class="shrink-0">
    <rect v-for="k in 5" :key="k" :x="(k - 1) * 4" :y="16 - (k * 3 + 1)" width="3" :height="k * 3 + 1" rx="1"
      :fill="k - 1 <= i ? color : 'currentColor'" :fill-opacity="k - 1 <= i ? 1 : 0.18" />
  </svg>
</template>
