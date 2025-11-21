<script setup lang="ts">
import { ref, onMounted, onUnmounted, computed } from 'vue'
import { ElAutocomplete, ElInputNumber, ElCard, ElButton } from 'element-plus'
import flatsData from '../data/flats.json'

interface Filters {
  areaFrom: number | null
  areaTo: number | null
  selectedRooms: number[]
  address: string
}

const filters = ref<Filters>({
  areaFrom: null,
  areaTo: null,
  selectedRooms: [],
  address: '',
})

const toggleRoom = (room: number) => {
  const index = filters.value.selectedRooms.indexOf(room)
  if (index > -1) {
    filters.value.selectedRooms.splice(index, 1)
  } else {
    filters.value.selectedRooms.push(room)
  }
}

const isRoomSelected = (room: number) => {
  return filters.value.selectedRooms.includes(room)
}

const allAddresses = ref<string[]>([])
const debounceTimer = ref<number | null>(null)

onMounted(() => {
  try {
    if (Array.isArray(flatsData)) {
      const addresses = flatsData
        .map((flat: { address: string }) => flat?.address)
        .filter(
          (address): address is string =>
            typeof address === 'string' && address.length > 0,
        )
      allAddresses.value = [...new Set(addresses)]
    }
  } catch (error) {
    console.error('Ошибка при загрузке адресов', error)
    allAddresses.value = []
  }
})

onUnmounted(() => {
  if (debounceTimer.value) {
    clearTimeout(debounceTimer.value)
    debounceTimer.value = null
  }
})

const searchAddresses = (
  queryString: string,
  callback: (suggestions: Array<{ value: string }>) => void,
) => {
  if (!queryString || queryString.trim().length === 0) {
    callback([])
    return
  }

  if (debounceTimer.value) {
    clearTimeout(debounceTimer.value)
  }

  debounceTimer.value = setTimeout(() => {
    const searchTerm = queryString.toLowerCase().trim()

    if (searchTerm.length === 0) {
      callback([])
      return
    }

    const suggestions = allAddresses.value
      .filter((address) => address.toLowerCase().includes(searchTerm))
      .slice(0, 10)
      .map((address) => ({ value: address }))

    callback(suggestions)
  }, 500)
}

const emit = defineEmits<{
  (e: 'apply-filters', filters: Filters): void
}>()

defineExpose({
  filters,
})

const resetFilters = () => {
  filters.value = {
    areaFrom: null,
    areaTo: null,
    selectedRooms: [],
    address: '',
  }
  emit('apply-filters', { ...filters.value })
}

const isAreaRangeValid = computed(() => {
  if (filters.value.areaFrom === null || filters.value.areaTo === null) {
    return true
  }
  return filters.value.areaFrom <= filters.value.areaTo
})

const areaValidationError = computed(() => {
  if (!isAreaRangeValid.value) {
    return 'Значение "От" не может быть больше значения "До"'
  }
  return null
})

const applyFilters = () => {
  if (!isAreaRangeValid.value) {
    return
  }
  emit('apply-filters', { ...filters.value })
}
</script>

<template>
  <ElCard class="filters-panel">
    <template #header>
      <div class="filters-header">
        <h3>Фильтры поиска</h3>
      </div>
    </template>

    <div class="filters-content">
      <div class="filters-row">
        <div class="filter-group">
          <label class="filter-label" for="area-from-input"
            >Площадь квартиры (м²)</label
          >
          <div class="filter-range" role="group" aria-label="Диапазон площади">
            <ElInputNumber
              id="area-from-input"
              v-model="filters.areaFrom"
              :min="0"
              :precision="1"
              :controls="false"
              placeholder="От"
              :class="[
                'filter-input',
                { 'filter-input-error': !isAreaRangeValid },
              ]"
              :aria-invalid="!isAreaRangeValid"
              :aria-describedby="areaValidationError ? 'area-error' : undefined"
            />
            <span class="range-separator" aria-hidden="true">—</span>
            <ElInputNumber
              id="area-to-input"
              v-model="filters.areaTo"
              :min="0"
              :precision="1"
              :controls="false"
              placeholder="До"
              :class="[
                'filter-input',
                { 'filter-input-error': !isAreaRangeValid },
              ]"
              :aria-invalid="!isAreaRangeValid"
              :aria-describedby="areaValidationError ? 'area-error' : undefined"
            />
          </div>
          <div
            v-if="areaValidationError"
            id="area-error"
            class="validation-error"
            role="alert"
          >
            {{ areaValidationError }}
          </div>
        </div>

        <div class="filter-group">
          <div class="rooms-filter" role="group" aria-label="Количество комнат">
            <span class="rooms-label" id="rooms-label">Количество комнат</span>
            <div
              class="rooms-buttons"
              role="group"
              aria-labelledby="rooms-label"
            >
              <button
                v-for="room in [1, 2, 3, 4, 5]"
                :key="room"
                @click="toggleRoom(room)"
                :class="['room-button', { active: isRoomSelected(room) }]"
                :aria-pressed="isRoomSelected(room)"
                :aria-label="`${room === 5 ? '5 и более' : room} ${room === 1 ? 'комната' : room < 5 ? 'комнаты' : 'комнат'}`"
              >
                {{ room === 5 ? '5+' : room }}
              </button>
            </div>
          </div>
        </div>
      </div>

      <div class="filter-group">
        <label for="address-input" class="filter-label">Адрес</label>
        <ElAutocomplete
          id="address-input"
          v-model="filters.address"
          :fetch-suggestions="searchAddresses"
          placeholder="Введите адрес для поиска"
          clearable
          :trigger-on-focus="false"
          class="filter-input-full"
        />
      </div>

      <div
        class="filters-actions"
        role="group"
        aria-label="Действия с фильтрами"
      >
        <ElButton
          @click="resetFilters"
          class="reset-button"
          aria-label="Сбросить все фильтры"
        >
          Сбросить
        </ElButton>
        <ElButton
          type="primary"
          @click="applyFilters"
          class="apply-button"
          :disabled="!isAreaRangeValid"
          :aria-label="
            isAreaRangeValid
              ? 'Применить фильтры'
              : 'Исправьте ошибки в фильтрах перед применением'
          "
        >
          Показать результат
        </ElButton>
      </div>
    </div>
  </ElCard>
</template>

<style scoped>
.filters-panel {
  margin-bottom: 24px;
  background: var(--color-card);
  border: 1px solid var(--color-border);
  box-shadow: 0 2px 8px rgba(59, 130, 246, 0.08);
  transition: box-shadow 0.3s ease, transform 0.3s ease;
  animation: slideDown 0.3s ease-out;
  width: 100%;
  max-width: 100%;
  overflow: hidden;
  will-change: transform, opacity;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.filters-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.filters-header h3 {
  margin: 0;
  font-size: clamp(14px, 3.5vw, 16px);
  font-weight: 700;
  color: var(--color-primary);
  background: linear-gradient(135deg, var(--color-primary) 0%, #2563eb 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.filters-content {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.filters-row {
  display: flex;
  gap: 24px;
  align-items: flex-end;
}

.filter-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
  flex: 1;
}

.filter-label {
  font-size: clamp(12px, 3vw, 13px);
  font-weight: 600;
  color: var(--color-text);
  margin-bottom: 2px;
}

.filter-range {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  max-width: 100%;
}

.filter-input {
  flex: 1;
  min-width: 0;
  max-width: 100%;
}

.filter-input-full {
  width: 100%;
  max-width: 100%;
}

.range-separator {
  color: var(--color-primary);
  opacity: 0.8;
  font-weight: 600;
  font-size: clamp(13px, 3.2vw, 14px);
}

.filters-actions {
  display: flex;
  gap: 10px;
  margin-top: 4px;
  padding-top: 16px;
  border-top: 1px solid var(--color-border);
}

.reset-button {
  flex: 1;
  height: clamp(44px, 10vw, 48px);
  min-height: 44px;
  font-weight: 600;
  font-size: clamp(13px, 3.2vw, 14px);
  border-color: var(--color-primary);
  color: var(--color-primary);
  touch-action: manipulation;
  -webkit-tap-highlight-color: transparent;
}

.reset-button:hover {
  background-color: rgba(59, 130, 246, 0.1);
  border-color: var(--color-primary);
  color: var(--color-primary);
}

.apply-button {
  flex: 2;
  height: clamp(44px, 10vw, 48px);
  min-height: 44px;
  font-weight: 600;
  font-size: clamp(13px, 3.2vw, 14px);
  background: linear-gradient(135deg, var(--color-primary) 0%, #2563eb 100%);
  border: none;
  touch-action: manipulation;
  -webkit-tap-highlight-color: transparent;
}

.apply-button:hover {
  background: linear-gradient(135deg, #2563eb 0%, #1d4ed8 100%);
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
  will-change: transform;
}

:deep(.el-input__wrapper) {
  background-color: var(--color-background);
  border-color: var(--color-border);
  border-width: 1px;
  transition: all 0.2s ease;
  min-height: clamp(40px, 9vw, 44px);
  padding: 0 clamp(10px, 2.5vw, 12px);
}

:deep(.el-input__inner) {
  font-size: clamp(13px, 3.2vw, 14px);
  height: clamp(40px, 9vw, 44px);
  line-height: clamp(40px, 9vw, 44px);
}

:deep(.el-input__wrapper:hover) {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

:deep(.el-input__wrapper.is-focus) {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15);
}

:deep(.el-input-number) {
  width: 100%;
  max-width: 100%;
  min-width: 0;
}

:deep(.el-input-number .el-input__wrapper) {
  min-height: clamp(40px, 9vw, 44px);
  padding: 0 clamp(10px, 2.5vw, 12px);
}

:deep(.el-input-number .el-input__inner) {
  font-size: clamp(13px, 3.2vw, 14px);
  height: clamp(40px, 9vw, 44px);
  line-height: clamp(40px, 9vw, 44px);
}

:deep(.el-input-number__increase),
:deep(.el-input-number__decrease) {
  color: var(--color-primary);
}

:deep(.el-input-number__increase:hover),
:deep(.el-input-number__decrease:hover) {
  color: #2563eb;
}

:deep(.el-card__header) {
  padding: 12px 16px;
  border-bottom: 1px solid var(--color-border);
  background: linear-gradient(to bottom, rgba(59, 130, 246, 0.03), transparent);
}

:deep(.el-card__body) {
  padding: 16px;
}

.rooms-filter {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 10px;
  flex-wrap: wrap;
}

.rooms-label {
  font-size: clamp(12px, 3vw, 13px);
  font-weight: 600;
  color: var(--color-text);
}

.rooms-buttons {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
  width: 100%;
  max-width: 100%;
  justify-content: flex-end;
}

.room-button {
  min-width: clamp(44px, 10vw, 48px);
  height: clamp(44px, 10vw, 48px);
  min-height: 44px;
  padding: 0 clamp(12px, 3vw, 14px);
  background: var(--color-card);
  border: 1px solid var(--color-border);
  border-radius: 6px;
  font-size: clamp(13px, 3.2vw, 14px);
  font-weight: 600;
  color: var(--color-text);
  cursor: pointer;
  transition: transform 0.2s ease,
    background 0.2s ease,
    border-color 0.2s ease,
    color 0.2s ease,
    box-shadow 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  touch-action: manipulation;
  -webkit-tap-highlight-color: transparent;
  will-change: transform;
}

.room-button:hover {
  border-color: var(--color-primary);
  background: rgba(59, 130, 246, 0.1);
  color: var(--color-primary);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.2);
}

.room-button.active {
  background: linear-gradient(135deg, var(--color-primary) 0%, #2563eb 100%);
  border-color: var(--color-primary);
  color: white;
  box-shadow: 0 4px 12px rgba(59, 130, 246, 0.3);
}

.room-button.active:hover {
  background: linear-gradient(135deg, #2563eb 0%, #1d4ed8 100%);
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(59, 130, 246, 0.4);
}

.validation-error {
  font-size: clamp(11px, 2.5vw, 12px);
  color: #ef4444;
  margin-top: 4px;
  font-weight: 500;
}

.filter-input-error :deep(.el-input__wrapper) {
  border-color: #ef4444;
}

.filter-input-error :deep(.el-input__wrapper:hover),
.filter-input-error :deep(.el-input__wrapper.is-focus) {
  border-color: #ef4444;
  box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.1);
}

@media (max-width: 768px) {
  .filters-panel {
    margin-bottom: 16px;
  }

  .filters-content {
    gap: 12px;
    width: 100%;
    max-width: 100%;
  }

  .filters-row {
    flex-direction: column;
    align-items: stretch;
    gap: 16px;
    width: 100%;
    max-width: 100%;
  }

  .filter-group {
    gap: 6px;
    width: 100%;
    max-width: 100%;
  }

  .rooms-filter {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
    width: 100%;
    max-width: 100%;
  }

  .rooms-buttons {
    width: 100%;
    max-width: 100%;
    justify-content: flex-start;
  }

  .filters-actions {
    flex-direction: column;
    gap: 8px;
    width: 100%;
    max-width: 100%;
  }

  .filters-actions .el-button+.el-button {
    margin-left: 0;
  }

  .reset-button,
  .apply-button {
    width: 100%;
    max-width: 100%;
    flex: none;
  }
}

@media (max-width: 600px) {
  .filters-panel {
    margin-bottom: 12px;
  }

  .filters-content {
    gap: 10px;
  }

  .filters-row {
    gap: 12px;
  }

  .filter-range {
    gap: 8px;
    width: 100%;
    max-width: 100%;
  }

  .filter-input {
    max-width: calc(50% - 4px);
  }

  :deep(.el-input-number) {
    max-width: 100%;
  }

  :deep(.el-input-number .el-input__wrapper) {
    max-width: 100%;
  }

  .rooms-buttons {
    gap: 6px;
    width: 100%;
    max-width: 100%;
  }

  .room-button {
    flex: 1;
    min-width: calc(33.333% - 4px);
    max-width: calc(33.333% - 4px);
  }
}

@media (max-width: 576px) {
  .filters-panel {
    margin-bottom: 12px;
  }

  :deep(.el-card__header) {
    padding: 10px 12px;
  }

  :deep(.el-card__body) {
    padding: 12px;
  }

  .filter-range {
    gap: 8px;
  }

  .rooms-buttons {
    gap: 4px;
  }
}

@media (max-width: 400px) {
  .filters-panel {
    margin-bottom: 10px;
  }

  :deep(.el-card__header) {
    padding: 8px 10px;
  }

  :deep(.el-card__header h3) {
    font-size: 14px;
  }

  :deep(.el-card__body) {
    padding: 10px;
  }

  .filters-content {
    gap: 10px;
  }

  .filters-row {
    gap: 12px;
  }

  .filter-range {
    flex-direction: column;
    gap: 6px;
    align-items: stretch;
  }

  .range-separator {
    display: none;
  }

  .rooms-buttons {
    flex-wrap: wrap;
    gap: 6px;
  }

  .room-button {
    flex: 1;
    min-width: calc(50% - 3px);
  }
}
</style>
