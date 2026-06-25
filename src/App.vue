<script setup>
import { ref } from "vue";
import TicketCard from "./components/TicketCard.vue";

const tickets = ref([
  {
    id: 1,
    name: "Bronze",
    price: "R150",
    image: "/images/bronze.jpg",
    benefits: ["General Entry", "Food Stalls"],
    featured: false,
  },

  {
    id: 2,
    name: "Silver",
    price: "R300",
    image: "/images/silver.jpg",
    benefits: ["Priority Entry", "Live Music", "Food Stalls"],
    featured: true,
  },

  {
    id: 3,
    name: "Gold",
    price: "R500",
    image: "/images/gold.jpg",
    benefits: ["VIP Lounge", "Priority Entry", "Free Drink"],
    featured: false,
  },
]);
</script>
<template>
  <div>
    <header class="hero">
      <div class="hero-content">
        <h1>Cape Town Food Fest 2026</h1>

        <p>
          Experience delicious food, live music, and unforgettable memories.
        </p>

        <button class="hero-btn">Get Festival Updates</button>
      </div>

      <div class="confetti" aria-hidden="true">
        <span
          style="left: 6%; top: 12%; background: var(--color-accent-1)"
        ></span>
        <span
          style="left: 22%; top: 8%; background: var(--color-accent-2)"
        ></span>
        <span
          style="left: 40%; top: 18%; background: var(--color-accent-3)"
        ></span>
        <span
          style="left: 62%; top: 10%; background: var(--color-accent-4)"
        ></span>
        <span
          style="left: 82%; top: 20%; background: var(--color-accent-2)"
        ></span>
        <span
          style="left: 12%; top: 60%; background: var(--color-accent-3)"
        ></span>
        <span
          style="left: 48%; top: 68%; background: var(--color-accent-1)"
        ></span>
      </div>
    </header>

    <div class="ticket-container">
      <TicketCard v-for="ticket in tickets" :key="ticket.id" :ticket="ticket" />
    </div>

    <section class="highlights">
      <h2>Festival Highlights</h2>

      <div class="highlight-grid">
        <div>🎵 Live Music</div>
        <div>🍔 Street Food</div>
        <div>👨‍🍳 Celebrity Chefs</div>
        <div>🎡 Family Fun</div>
      </div>
    </section>
  </div>
</template>
