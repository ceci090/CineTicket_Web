<template>
  <!-- 🔹 Aquí Vue Router inyectará LoginForm o Home según la ruta -->
  <router-view></router-view>
</template>

<script>
export default {
  name: "App"
};
</script>

<style>
#app {
  font-family: Arial, sans-serif;
  min-height: 100vh; /* ✅ Permite que crezca si hay más contenido */
  display: block;    /* ✅ Evita que se centre todo el contenido */
  background-color: #f7f7f7;
  margin: 0;
  padding: 0;
}
</style>
