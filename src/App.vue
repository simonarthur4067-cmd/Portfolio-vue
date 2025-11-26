<template>
  <div id="app">
    <Portfolio />
  </div>
</template>

<script>
import Portfolio from "./components/portfolio.vue";

export default {
  name: "App",
  components: {
    Portfolio,
  },
};
</script>

<style>
/* Styles globaux */
body {
  margin: 0;
  font-family: Arial, sans-serif;
}

#app {
  width: 100%;
}
</style>
