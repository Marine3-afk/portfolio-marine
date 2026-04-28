<script setup>
defineProps({
  title: { type: String, required: true },
  image: { type: String, required: true },
  url: { type: String, default: null },
  description: { type: String, default: '' },
  type: { type: String, default: 'graphic' } // 'graphic' ou 'web'
})
</script>

<template>
  <!-- Carte pour les créations graphiques -->
  <div v-if="type === 'graphic'" class="card card-graphic">
    <img :src="image" :alt="title" />
    <div class="card-overlay">
      <p class="card-title">{{ title }}</p>
    </div>
  </div>

  <!-- Carte pour les sites web -->
  <div v-else class="card card-web">
    <div class="card-web-header">
      <img :src="image" :alt="title + ' logo'" class="logo" />
      <h3 class="card-title-web">{{ title }}</h3>
    </div>
    <p class="card-description">{{ description }}</p>
    <a v-if="url" :href="url" target="_blank" rel="noopener noreferrer" class="btn-link">
      Visiter le site →
    </a>
    <span v-else class="btn-disabled">Bientôt en ligne</span>
  </div>
</template>

<style scoped>
/* ── Carte graphique ── */
.card-graphic {
  position: relative;
  overflow: hidden;
  border-radius: 10px;
  cursor: pointer;
  aspect-ratio: 4/3;
  background: #111;
}

.card-graphic img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease, filter 0.4s ease;
  display: block;
}

.card-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  opacity: 0;
  display: flex;
  align-items: flex-end;
  padding: 1rem;
  transition: opacity 0.4s ease;
}

.card-graphic:hover img {
  transform: scale(1.06);
  filter: brightness(0.7);
}

.card-graphic:hover .card-overlay {
  opacity: 1;
}

.card-title {
  color: white;
  font-weight: 600;
  font-size: 1rem;
}

/* ── Carte site web ── */
.card-web {
  border-radius: 14px;
  padding: 1.8rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  background: linear-gradient(135deg, #1a1a2e, #16213e);
  color: white;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.25);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  position: relative;
  overflow: hidden;
}

.card-web::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(100, 200, 150, 0.08) 0%, transparent 60%);
  pointer-events: none;
}

.card-web:hover {
  transform: translateY(-6px);
  box-shadow: 0 16px 40px rgba(0, 0, 0, 0.35);
}

.card-web-header {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.logo {
  width: 56px;
  height: 56px;
  object-fit: contain;
  border-radius: 10px;
  background: white;
  padding: 4px;
}

.card-title-web {
  font-size: 1.3rem;
  font-weight: 700;
  color: white;
}

.card-description {
  font-size: 0.95rem;
  color: rgba(235, 235, 235, 0.75);
  line-height: 1.6;
}

.btn-link {
  display: inline-block;
  margin-top: auto;
  padding: 0.6rem 1.2rem;
  background: linear-gradient(90deg, hsla(160, 100%, 37%, 1), hsla(160, 80%, 45%, 1));
  color: white;
  text-decoration: none;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.9rem;
  transition: opacity 0.3s ease, transform 0.2s ease;
  align-self: flex-start;
}

.btn-link:hover {
  opacity: 0.85;
  transform: translateX(3px);
}

.btn-disabled {
  display: inline-block;
  margin-top: auto;
  padding: 0.6rem 1.2rem;
  background: rgba(255, 255, 255, 0.1);
  color: rgba(255, 255, 255, 0.4);
  border-radius: 8px;
  font-size: 0.9rem;
  align-self: flex-start;
}
</style>
