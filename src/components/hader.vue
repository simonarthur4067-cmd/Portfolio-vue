<template>
  <div class="portfolio">
    <header>
      <img src="@/assets/Maphoto.jpg" alt="Mon logo" class="logo" />
      <h1>SIMON Arthur</h1>
      <nav class="navbar">
        <div class="burger" @click="toggleMenu">☰</div>
        <ul id="nav-link" :class="{ open: menuOpen }">
          <li><a href="#Accueil">Accueil</a></li>
          <li><a href="#Softskill">Softskill</a></li>
          <li><a href="#Projets">Projets</a></li>
          <li><a href="#Apropos">À propos</a></li>
          <li><a href="#Technologie">Technologie</a></li>
          <li><a href="#candidature">Candidature</a></li>
          <li><a href="#Contact">Contact</a></li>
        </ul>
      </nav>
    </header>
  </div>
</template>

<script>
export default {
  name: "Portfolio",
  data() {
    return {
      menuOpen: false,
    };
  },
  methods: {
    toggleMenu() {
      this.menuOpen = !this.menuOpen;
    },
  },
};
</script>
