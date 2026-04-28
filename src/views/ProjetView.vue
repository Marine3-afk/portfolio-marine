<script setup>
import ProjetCard from '../components/ProjetCard.vue'

// ── Tes créations graphiques ──
// Remplace les noms de fichiers par les tiens dans assets/
const creations = [
  { title: 'Carte de visite', image: new URL('../assets/Carte visiteR_Chine&renove.jpg', import.meta.url).href },
  { title: 'Carte de visite', image: new URL('../assets/Carte visiteV_Chine&renove.jpg', import.meta.url).href },
  { title: 'Création 3', image: new URL('../assets/Identité visuelle_3x20.jpg', import.meta.url).href },
  { title: 'Création 4', image: new URL('../assets/MaquetteMobile_3x20.png', import.meta.url).href },
  { title: 'Création 5', image: new URL('../assets/MaquettePC_3x20.png', import.meta.url).href },
  { title: 'Création 6', image: new URL('../assets/MaquetteHome_Hara de Zicavo.jpg', import.meta.url).href },
  { title: 'Création 7', image: new URL('../assets/MaquetteMobile_Ikebana.jpg', import.meta.url).href },
  { title: 'Création 8', image: new URL('../assets/MaquettePC_Ikebana.jpg', import.meta.url).href },
  { title: 'Création 9', image: new URL('../assets/Identitevisuelle_Bontine.jpg', import.meta.url).href },
  { title: 'Création 10', image: new URL('../assets/Bontines_qrcode.png', import.meta.url).href },
]

// ── Tes sites web ──
// Remplace par tes vraies infos
const sites = [
  {
    title: 'Les Bontines Etoilées',
    image: new URL('../assets/Bontine_logo.jpg', import.meta.url).href,
    description: 'Site e-commerce fictif',
    url: 'https://www.sitemarinebdum.com/cms2/'
  },
  {
    title: 'MMConsulting',
    image: new URL('../assets/Version rouge.png', import.meta.url).href,
    description: 'Courte description du site web numéro 2.',
    url: 'https://www.maudmanlius.eu/'
  },
]
</script>

<template>
  <main class="projets">

    <!-- Section créations graphiques -->
    <section class="section">
      <h2 class="section-title">Mes créations graphiques</h2>
      <div class="grid-graphic">
        <ProjetCard
          v-for="(item, index) in creations"
          :key="index"
          type="graphic"
          :title="item.title"
          :image="item.image"
        />
      </div>
    </section>

    <!-- Section sites web -->
    <section class="section">
      <h2 class="section-title">Mes sites web</h2>
      <div class="grid-web">
        <ProjetCard
          v-for="(site, index) in sites"
          :key="index"
          type="web"
          :title="site.title"
          :image="site.image"
          :description="site.description"
          :url="site.url"
        />
      </div>
    </section>

  </main>
</template>

<style scoped>
.projets {
  padding: 2rem 1rem;
}

.section {
  margin-bottom: 4rem;
}

.section-title {
  font-size: 1.6rem;
  font-weight: 700;
  color: var(--color-heading);
  margin-bottom: 1.5rem;
  padding-bottom: 0.5rem;
  border-bottom: 2px solid hsla(160, 100%, 37%, 0.5);
}

/* Grille créations graphiques : 2 colonnes mobile, 3 sur desktop, 4 sur grand écran */
.grid-graphic {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
}

@media (min-width: 768px) {
  .grid-graphic {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (min-width: 1200px) {
  .grid-graphic {
    grid-template-columns: repeat(4, 1fr);
    gap: 1.2rem;
  }
}

/* Grille sites web : 1 colonne mobile, 2 sur desktop */
.grid-web {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
}

@media (min-width: 768px) {
  .grid-web {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>
