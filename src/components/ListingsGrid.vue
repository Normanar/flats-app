<script setup lang="ts">
import { ref, computed, onMounted, watch, TransitionGroup } from 'vue'
import { ElPagination } from 'element-plus'
import ListingCard from './ListingCard.vue'
import flatsData from '../data/flats.json'

interface Flat {
  id: number
  price: number
  area: number
  rooms: number
  address: string
  image: string
}

interface Filters {
  areaFrom: number | null
  areaTo: number | null
  selectedRooms: number[]
  address: string
}

const props = defineProps<{
  filters?: Filters
}>()

const allFlats = ref<Flat[]>([])
const currentPage = ref(1)
const pageSize = 9
const loadError = ref<string | null>(null)
const isLoading = ref(true)

onMounted(() => {
  try {
    if (!flatsData || !Array.isArray(flatsData)) {
      loadError.value =
        'Произошла ошибка при загрузке данных. Попробуйте позже.'
      allFlats.value = []
      isLoading.value = false
      return
    }

    const flats = flatsData as Flat[]

    const validatedFlats = flats.filter((flat) => {
      return (
        typeof flat.id === 'number' &&
        typeof flat.price === 'number' &&
        typeof flat.area === 'number' &&
        typeof flat.rooms === 'number' &&
        typeof flat.address === 'string' &&
        typeof flat.image === 'string' &&
        flat.price > 0 &&
        flat.area > 0 &&
        flat.rooms > 0
      )
    })

    if (validatedFlats.length === 0) {
      loadError.value =
        'Произошла ошибка при загрузке данных. Попробуйте позже.'
      allFlats.value = []
      isLoading.value = false
      return
    }

    allFlats.value = validatedFlats
  } catch (error) {
    loadError.value = 'Произошла ошибка при загрузке данных. Попробуйте позже.'
    console.error('Ошибка при загрузке квартир', error)
    allFlats.value = []
  } finally {
    isLoading.value = false
  }
})

const filteredFlats = computed(() => {
  let result = [...allFlats.value]

  if (props.filters) {
    const { areaFrom, areaTo, selectedRooms, address } = props.filters

    if (areaFrom !== null) {
      result = result.filter((flat) => flat.area >= areaFrom)
    }

    if (areaTo !== null) {
      result = result.filter((flat) => flat.area <= areaTo)
    }

    if (selectedRooms && selectedRooms.length > 0) {
      result = result.filter((flat) => {
        if (selectedRooms.includes(5)) {
          return flat.rooms >= 5 || selectedRooms.includes(flat.rooms)
        }
        return selectedRooms.includes(flat.rooms)
      })
    }

    if (address && address.trim() !== '') {
      const searchTerm = address.toLowerCase().trim()
      result = result.filter((flat) =>
        flat.address.toLowerCase().includes(searchTerm),
      )
    }
  }

  return result
})

watch(
  () => props.filters,
  () => {
    currentPage.value = 1
  },
  { deep: true },
)

const totalPages = computed(() => {
  return Math.ceil(filteredFlats.value.length / pageSize)
})

const paginatedFlats = computed(() => {
  const start = (currentPage.value - 1) * pageSize
  const end = start + pageSize
  return filteredFlats.value.slice(start, end)
})

const handlePageChange = (page: number) => {
  currentPage.value = page
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const hasActiveFilters = computed(() => {
  if (!props.filters) return false
  const { areaFrom, areaTo, selectedRooms, address } = props.filters
  return (
    areaFrom !== null ||
    areaTo !== null ||
    (selectedRooms && selectedRooms.length > 0) ||
    (address && address.trim() !== '')
  )
})

const getResultsCountText = computed(() => {
  const count = filteredFlats.value.length
  if (count === 0) return ''

  const lastDigit = count % 10
  const lastTwoDigits = count % 100

  let word = 'квартир'
  if (lastTwoDigits >= 11 && lastTwoDigits <= 19) {
    word = 'квартир'
  } else if (lastDigit === 1) {
    word = 'квартира'
  } else if (lastDigit >= 2 && lastDigit <= 4) {
    word = 'квартиры'
  }

  return `Найдено ${count} ${word}`
})
</script>

<template>
  <section class="listings-container" aria-label="Список квартир">
    <div
      v-if="isLoading"
      class="loading-container"
      role="status"
      aria-live="polite"
    >
      <div class="loading-spinner"></div>
      <span class="loading-text">Загрузка...</span>
    </div>
    <template v-else>
      <div
        v-if="loadError"
        class="error-message"
        role="alert"
        aria-live="polite"
      >
        {{ loadError }}
      </div>
      <template v-else>
        <div
          v-if="getResultsCountText"
          class="results-count"
          aria-live="polite"
        >
          {{ getResultsCountText }}
        </div>

        <div
          v-if="filteredFlats.length === 0 && hasActiveFilters"
          class="empty-message"
          role="status"
          aria-live="polite"
        >
          Ничего не найдено
        </div>
        <div
          v-else-if="filteredFlats.length === 0"
          class="empty-message"
          role="status"
          aria-live="polite"
        >
          Квартиры не найдены
        </div>
        <template v-else>
          <TransitionGroup
            name="list"
            tag="div"
            class="listings-grid"
            role="list"
            :aria-label="`Список из ${paginatedFlats.length} квартир`"
          >
            <ListingCard
              v-for="(flat, index) in paginatedFlats"
              :key="flat.id"
              :flat="flat"
              role="listitem"
              :style="{ '--delay': `${index * 0.05}s` }"
            />
          </TransitionGroup>

          <nav
            class="pagination-wrapper"
            v-if="totalPages > 1"
            aria-label="Навигация по страницам"
          >
            <ElPagination
              v-model:current-page="currentPage"
              :page-size="pageSize"
              :total="filteredFlats.length"
              layout="prev, pager, next"
              @current-change="handlePageChange"
              class="pagination"
              :aria-label="`Страница ${currentPage} из ${totalPages}`"
            />
          </nav>
        </template>
      </template>
    </template>
  </section>
</template>

<style scoped>
.listings-container {
  display: flex;
  flex-direction: column;
  gap: clamp(20px, 5vw, 32px);
  position: relative;
  min-height: 200px;
  width: 100%;
  max-width: 100%;
  overflow: hidden;
}

.listings-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: clamp(16px, 4vw, 24px);
  width: 100%;
  max-width: 100%;
  overflow: hidden;
}

.list-enter-active {
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.list-enter-active[style*="--delay"] {
  transition-delay: var(--delay, 0s);
}

.list-leave-active {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: absolute;
  width: 100%;
}

.list-move {
  transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.list-enter-from {
  opacity: 0;
  transform: translateY(20px) scale(0.95);
}

.list-leave-to {
  opacity: 0;
  transform: scale(0.9);
}

.list-enter-to,
.list-leave-from {
  opacity: 1;
  transform: translateY(0) scale(1);
}

.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
  gap: 16px;
}

.loading-spinner {
  width: 48px;
  height: 48px;
  border: 4px solid var(--color-border);
  border-top-color: var(--color-primary);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}

.loading-text {
  font-size: clamp(14px, 3.5vw, 16px);
  color: var(--color-text);
  opacity: 0.7;
}

.pagination-wrapper {
  display: flex;
  justify-content: center;
  padding: clamp(16px, 4vw, 24px) 0;
  animation: fadeIn 0.3s ease-in;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

:deep(.el-pagination) {
  --el-pagination-button-color: var(--color-text);
  --el-pagination-hover-color: var(--color-primary);
  --el-pagination-bg-color: var(--color-card);
  --el-pagination-border-radius: 50%;
  gap: 12px;
}

:deep(.el-pagination .el-pager) {
  display: flex;
  gap: 12px;
}

:deep(.el-pagination .btn-prev),
:deep(.el-pagination .btn-next) {
  background: var(--color-card);
  border: 2px solid var(--color-border);
  color: var(--color-text);
  font-weight: 600;
  transition: transform 0.2s ease,
    background 0.2s ease,
    border-color 0.2s ease,
    color 0.2s ease,
    box-shadow 0.2s ease;
  border-radius: 50%;
  width: clamp(40px, 9vw, 44px);
  height: clamp(40px, 9vw, 44px);
  min-width: clamp(40px, 9vw, 44px);
  min-height: 44px;
  will-change: transform;
}

:deep(.el-pagination .btn-prev:hover),
:deep(.el-pagination .btn-next:hover) {
  background: var(--color-primary);
  border-color: var(--color-primary);
  color: white;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
}

:deep(.el-pagination .number) {
  background: var(--color-card);
  border: 2px solid var(--color-border);
  color: var(--color-text);
  font-weight: 600;
  transition: transform 0.2s ease,
    background 0.2s ease,
    border-color 0.2s ease,
    color 0.2s ease,
    box-shadow 0.2s ease;
  border-radius: 50%;
  width: clamp(40px, 9vw, 44px);
  height: clamp(40px, 9vw, 44px);
  min-width: clamp(40px, 9vw, 44px);
  min-height: 44px;
  will-change: transform;
}

:deep(.el-pagination .number:hover) {
  background: rgba(59, 130, 246, 0.1);
  border-color: var(--color-primary);
  color: var(--color-primary);
}

:deep(.el-pagination .number.is-active) {
  background: linear-gradient(135deg, var(--color-primary) 0%, #2563eb 100%);
  border-color: var(--color-primary);
  color: white;
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
}

.error-message {
  padding: clamp(16px, 4vw, 24px);
  background-color: #fef2f2;
  border: 1px solid #fecaca;
  border-radius: 12px;
  color: #dc2626;
  font-size: clamp(13px, 3.2vw, 14px);
  text-align: center;
  margin: clamp(16px, 4vw, 24px) 0;
}

.results-count {
  margin-bottom: clamp(12px, 3vw, 16px);
  font-size: clamp(13px, 3.2vw, 14px);
  color: var(--color-text);
  opacity: 0.7;
  font-weight: 500;
}

.empty-message {
  padding: clamp(32px, 8vw, 48px) clamp(16px, 4vw, 24px);
  text-align: center;
  color: var(--color-text);
  opacity: 0.6;
  font-size: clamp(14px, 3.5vw, 16px);
}

@media (max-width: 992px) {
  .listings-grid {
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  }
}

@media (max-width: 768px) {
  .listings-grid {
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 16px;
    width: 100%;
    max-width: 100%;
  }

  .listings-container {
    gap: 20px;
    width: 100%;
    max-width: 100%;
  }
}

@media (max-width: 600px) {
  .listings-grid {
    grid-template-columns: 1fr;
    gap: 14px;
    width: 100%;
    max-width: 100%;
  }

  .listings-container {
    gap: 16px;
    width: 100%;
    max-width: 100%;
  }

  .pagination-wrapper {
    width: 100%;
    max-width: 100%;
    overflow-x: auto;
    padding: 16px 0;
  }

  :deep(.el-pagination) {
    width: 100%;
    max-width: 100%;
    justify-content: center;
    flex-wrap: wrap;
  }
}

@media (max-width: 576px) {
  .listings-grid {
    grid-template-columns: 1fr;
    gap: 12px;
  }

  .listings-container {
    gap: 16px;
  }

  .pagination-wrapper {
    padding: 16px 0;
  }

  :deep(.el-pagination) {
    gap: 8px;
  }

  :deep(.el-pagination .el-pager) {
    gap: 8px;
  }
}

@media (max-width: 400px) {
  .listings-grid {
    gap: 10px;
  }

  .listings-container {
    gap: 12px;
  }

  .results-count {
    font-size: 12px;
    margin-bottom: 10px;
  }

  .empty-message {
    padding: 32px 12px;
    font-size: 14px;
  }

  .pagination-wrapper {
    padding: 12px 0;
  }

  :deep(.el-pagination) {
    gap: 6px;
  }

  :deep(.el-pagination .el-pager) {
    gap: 6px;
  }

  :deep(.el-pagination .btn-prev),
  :deep(.el-pagination .btn-next),
  :deep(.el-pagination .number) {
    width: 36px;
    height: 36px;
    min-width: 36px;
    min-height: 36px;
  }
}
</style>
