<script setup lang="ts">
import { RouterView } from 'vue-router'
</script>

<template>
  <RouterView />
</template>

<style>
*,
*::before,
*::after {
  box-sizing: border-box;
}
html,
body {
  margin: 0;
  padding: 0;
}
body {
  background: #0c0907;
  font-family: 'Spectral', Georgia, serif;
  -webkit-font-smoothing: antialiased;
}
::selection {
  background: #7c5cd6;
  color: #fff;
}
::-webkit-scrollbar {
  width: 10px;
  height: 10px;
}
::-webkit-scrollbar-thumb {
  background: #2c2419;
  border-radius: 6px;
}
</style>
