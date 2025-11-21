<script setup lang="ts">
import { ref } from 'vue'
import FiltersPanel from "./components/FiltersPanel.vue";
import ListingsGrid from "./components/ListingsGrid.vue";

interface Filters {
  areaFrom: number | null
  areaTo: number | null
  selectedRooms: number[]
  address: string
}

const activeFilters = ref<Filters | null>(null)

const handleApplyFilters = (filters: Filters) => {
  activeFilters.value = {
    areaFrom: filters.areaFrom,
    areaTo: filters.areaTo,
    selectedRooms: [...filters.selectedRooms],
    address: filters.address
  }
}
</script>

<template>
  <div class="container">
    <FiltersPanel @apply-filters="handleApplyFilters"/>
    <ListingsGrid :filters="activeFilters"/>
  </div>
</template>

<style scoped>

</style>