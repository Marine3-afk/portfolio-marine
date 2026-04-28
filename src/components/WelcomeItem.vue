<script setup>
import { ref, onMounted } from 'vue'

const itemRef = ref(null)
const visible = ref(false)

defineProps({
  delay: {
    type: Number,
    default: 0
  }
})

onMounted(() => {
  const observer = new IntersectionObserver(
    ([entry]) => {
      if (entry.isIntersecting) {
        visible.value = true
        observer.disconnect()
      }
    },
    { threshold: 0.1 }
  )
  if (itemRef.value) observer.observe(itemRef.value)
})
</script>

<template>
  <div
    ref="itemRef"
    class="item"
    :class="{ visible }"
    :style="{ transitionDelay: delay + 'ms' }"
  >
    <div class="icon-wrapper">
      <slot name="icon" />
    </div>
    <div class="details">
      <h3 class="heading">
        <slot name="heading" />
      </h3>
      <slot />
    </div>
  </div>
</template>

<style scoped>
.item {
  margin-top: 2rem;
  display: flex;
  position: relative;
  opacity: 0;
  transform: translateY(30px);
  transition:
    opacity 0.6s ease,
    transform 0.6s ease;
}

/* Accessibilité : désactive les animations si l'utilisateur le préfère */
@media (prefers-reduced-motion: reduce) {
  .item {
    transition: none;
    opacity: 1;
    transform: none;
  }
}

.item.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Option 3 : animation bounce sur l'icône au hover */
.icon-wrapper {
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.3s ease;
}

.item:hover .icon-wrapper {
  animation: bounce 0.4s ease;
}

@keyframes bounce {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-6px);
  }
}

.details {
  flex: 1;
  margin-left: 1rem;
}

.heading {
  font-size: 1.2rem;
  font-weight: 600;
  margin-bottom: 0.4rem;
  color: var(--color-heading);
}

@media (min-width: 1024px) {
  .item {
    margin-top: 0;
    padding: 0.4rem 0 1rem;
  }

  .item::before {
    content: ' ';
    border-left: 1px solid var(--color-border);
    position: absolute;
    left: 0;
    bottom: calc(50% + 25px);
    top: 0;
  }

  .item::after {
    content: ' ';
    border-left: 1px solid var(--color-border);
    position: absolute;
    left: 0;
    top: calc(50% + 25px);
    bottom: 0;
  }

  .icon-wrapper {
    top: calc(50% - 25px);
    left: -26px;
    position: absolute;
    border: 1px solid var(--color-border);
    background: var(--color-background);
    border-radius: 8px;
    width: 50px;
    height: 50px;
  }

  .details {
    margin-left: 2rem;
  }
}
</style>
