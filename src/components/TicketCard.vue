<script setup>
import { ref, computed } from "vue";

const props = defineProps({
  ticket: Object,
});

const favourite = ref(false);

const buttonText = computed(() => {
  return favourite.value ? "❤️ Favourite" : "🤍 Add Favourite";
});

function toggleFavourite() {
  favourite.value = !favourite.value;
}
</script>

<template>
  <div class="card" :class="{ featured: ticket.featured }">
    <img :src="ticket.image" :alt="ticket.name" class="ticket-image" />
    <h2>{{ ticket.name }}</h2>

    <h3>{{ ticket.price }}</h3>

    <ul>
      <li v-for="benefit in ticket.benefits" :key="benefit">
        {{ benefit }}
      </li>
    </ul>

    <button @click="toggleFavourite">
      {{ buttonText }}
    </button>
  </div>
</template>
