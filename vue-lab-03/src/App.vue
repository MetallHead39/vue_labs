<script setup lang="ts">
import Users from '@/components/Users.vue'
</script>

<template>
  <main class="app-main">
    <Users />
  </main>
</template>

<style>
/* Global resets and baseline styles */
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 0;
  background-color: #f8fafc;
  color: #0f172a;
  min-height: 100vh;
}

#app {
  width: 100%;
}
</style>

<style scoped>
.app-main {
  min-height: 100vh;
}
</style>
