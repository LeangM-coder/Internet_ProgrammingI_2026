<script setup lang="ts">
import { computed, onMounted, ref } from "vue";
import { storeToRefs } from "pinia";
import { useRoute } from "vue-router";
import { useEventsStore } from "../stores/events";
import EventList from "../components/EventList.vue";
import StatusMessage from "../components/StatusMessage.vue";

const store = useEventsStore();
// storeToRefs keeps reactivity when destructuring state and getters
const { events, status, error } = storeToRefs(store);
const route = useRoute();

const query = ref("");

// Case-insensitive match on title and location
const filtered = computed(() => {
  const q = query.value.trim().toLowerCase();
  if (q === "") return events.value;
  return events.value.filter(e =>
    `${e.title} ${e.location}`.toLowerCase().includes(q)
  );
});

onMounted(() => {
  if (status.value !== "success") store.fetchAll();
});
</script>

<template>
  <h1>Upcoming events</h1>
  <p v-if="route.query.denied" class="notice" role="alert">Only organisers can create events.</p>

  <input
    v-model="query"
    type="search"
    placeholder="Search events"
    aria-label="Search events"
  />

  <StatusMessage v-if="status === 'loading' || status === 'idle'" kind="loading" />
  <StatusMessage v-else-if="status === 'error'" kind="error" :message="error ?? undefined" @retry="store.fetchAll()" />
  <p v-else-if="events.length === 0" class="empty">No events yet.</p>
  <p v-else-if="filtered.length === 0" class="empty">No events match your search.</p>
  <EventList v-else :events="filtered" />
</template>

<style scoped>
.notice { background: #fff8c5; padding: 8px 12px; border-radius: 6px; }
.empty { padding: 32px; text-align: center; background: white; border-radius: 10px; }
input[type="search"] { display: block; width: 100%; max-width: 360px; margin: 12px 0; padding: 8px 10px; }
</style>