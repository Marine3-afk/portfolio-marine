<script setup>
import WelcomeItem from './WelcomeItem.vue'
import DocumentationIcon from './icons/IconDocumentation.vue'
import ToolingIcon from './icons/IconTooling.vue'
import CommunityIcon from './icons/IconCommunity.vue'
import SupportIcon from './icons/IconSupport.vue'
</script>

<template>
  <WelcomeItem :delay="0">
    <template #icon><DocumentationIcon /></template>
    <template #heading>Me connaître</template>
    Ayant travaillé 18 ans dans le domaine de la vente, j'ai décidé de me reconvertir dans une formation en webdesign.
    <br />
    Mes professeurs m'ont transmis tout leur savoir et leur motivation pour me permettre de transformer vos rêves en réalité, tout en respectant les normes du web et les règles d'accessibilité.
  </WelcomeItem>

  <WelcomeItem :delay="150">
    <template #icon><ToolingIcon /></template>
    <template #heading>Compétences</template>
    J'ai des connaissances pour les langages HTML, CSS et JavaScript, ainsi que le framework Vue.js. Je suis également compétente en design graphique, ce qui me permet de créer des sites web esthétiques et fonctionnels.
    <br />
    J'utilise également des outils de développement tels que Visual Studio Code, Canva et Figma pour assurer une collaboration efficace et une gestion de projet fluide.
  </WelcomeItem>

  <WelcomeItem :delay="300">
    <template #icon><CommunityIcon /></template>
    <template #heading>Me contacter</template>
    Je suis toujours ouverte à de nouvelles opportunités et collaborations. N'hésitez pas à me contacter pour discuter de vos projets ou pour toute question que vous pourriez avoir. Je serais ravie de travailler avec vous pour créer des expériences web exceptionnelles.
  </WelcomeItem>

  <WelcomeItem :delay="450">
    <template #icon><SupportIcon /></template>
    <template #heading>Mes projets</template>
    Je suis fière de présenter mes projets de webdesign, qui démontrent ma créativité et mes compétences techniques. Chaque projet est une opportunité pour moi de mettre en pratique mes connaissances et de créer des expériences utilisateur uniques. N'hésitez pas à explorer mes projets pour voir comment je peux transformer vos idées en réalité.
  </WelcomeItem>
</template>
