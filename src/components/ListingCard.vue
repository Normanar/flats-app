<script setup lang="ts">
import { ref } from 'vue'

interface Flat {
  id: number
  price: number
  area: number
  rooms: number
  address: string
  image: string
}

defineProps<{
  flat: Flat
}>()

const imageError = ref(false)
const imageLoaded = ref(false)

const formatPrice = (price: number): string => {
  return new Intl.NumberFormat('ru-RU', {
    style: 'currency',
    currency: 'KZT',
    maximumFractionDigits: 0,
  }).format(price)
}

const handleImageError = () => {
  imageError.value = true
}

const handleImageLoad = () => {
  imageLoaded.value = true
}
</script>

<template>
  <article
    class="listing-card"
    role="article"
    :aria-label="`Квартира по адресу ${flat.address}, ${flat.rooms} комнат, ${flat.area} м²`"
  >
    <div class="card-image">
      <img
        v-if="!imageError"
        :src="flat.image"
        :alt="`Фото квартиры по адресу ${flat.address}`"
        loading="lazy"
        @error="handleImageError"
        @load="handleImageLoad"
        :class="{ 'image-loading': !imageLoaded }"
      />
      <div v-else class="image-error">
        <span aria-hidden="true">📷</span>
        <span class="sr-only">Изображение недоступно</span>
      </div>
    </div>
    <div class="card-content">
      <div class="card-price" aria-label="Цена">
        {{ formatPrice(flat.price) }}
      </div>
      <div class="card-info" role="group" aria-label="Характеристики квартиры">
        <div class="info-item">
          <span class="info-label">Площадь:</span>
          <span class="info-value" aria-label="Площадь"
            >{{ flat.area }} м²</span
          >
        </div>
        <div class="info-item">
          <span class="info-label">Комнат:</span>
          <span class="info-value" aria-label="Количество комнат">{{
            flat.rooms
          }}</span>
        </div>
      </div>
      <div class="card-address" aria-label="Адрес">{{ flat.address }}</div>
    </div>
  </article>
</template>

<style scoped>
.listing-card {
  background: var(--color-card);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  overflow: hidden;
  transition: transform 0.3s cubic-bezier(0.4, 0, 0.2, 1),
    box-shadow 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
  display: flex;
  flex-direction: column;
  height: 100%;
  width: 100%;
  max-width: 100%;
  will-change: transform;
}

.listing-card:hover {
  transform: translateY(-4px) scale(1.01);
  box-shadow: 0 8px 24px rgba(59, 130, 246, 0.15);
}

.listing-card:active {
  transform: translateY(-2px) scale(0.99);
  transition: transform 0.1s ease, box-shadow 0.1s ease;
}

@media (hover: none) {
  .listing-card:active {
    transform: scale(0.97);
  }
  
  .listing-card:hover {
    transform: none;
  }
}

.card-image {
  width: 100%;
  height: clamp(180px, 40vw, 200px);
  overflow: hidden;
  background: var(--color-background);
  position: relative;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition:
    transform 0.4s cubic-bezier(0.4, 0, 0.2, 1),
    opacity 0.3s ease;
  will-change: transform;
}

.card-image img.image-loading {
  opacity: 0.7;
}

.image-error {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--color-background);
  color: var(--color-text);
  opacity: 0.5;
  font-size: 48px;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}

.listing-card:hover .card-image img {
  transform: scale(1.05);
  transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.card-content {
  padding: clamp(12px, 3vw, 16px);
  display: flex;
  flex-direction: column;
  gap: 12px;
  flex: 1;
}

.card-price {
  font-size: clamp(18px, 4vw, 22px);
  font-weight: 700;
  color: var(--color-primary);
  background: linear-gradient(135deg, var(--color-primary) 0%, #2563eb 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.card-info {
  display: flex;
  gap: 16px;
  padding: 12px 0;
  border-top: 1px solid var(--color-border);
  border-bottom: 1px solid var(--color-border);
}

.info-item {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.info-label {
  font-size: clamp(11px, 2.5vw, 12px);
  color: var(--color-text);
  opacity: 0.6;
  font-weight: 500;
}

.info-value {
  font-size: clamp(14px, 3.5vw, 16px);
  font-weight: 600;
  color: var(--color-text);
}

.card-address {
  font-size: clamp(13px, 3vw, 14px);
  color: var(--color-text);
  opacity: 0.8;
  line-height: 1.5;
  flex: 1;
}

@media (max-width: 768px) {
  .card-image {
    height: clamp(160px, 35vw, 180px);
  }

  .card-content {
    padding: 14px;
  }
}

@media (max-width: 576px) {
  .card-content {
    padding: 12px;
    gap: 10px;
  }

  .card-info {
    gap: 12px;
    padding: 10px 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .listing-card,
  .filters-panel,
  .room-button,
  :deep(.el-pagination .btn-prev),
  :deep(.el-pagination .btn-next),
  :deep(.el-pagination .number) {
    transition: none;
    animation: none;
  }
  
  .list-enter-active,
  .list-leave-active,
  .list-move {
    transition: none;
  }
}

@media (max-width: 400px) {
  .card-image {
    height: 150px;
  }

  .card-content {
    padding: 10px;
    gap: 8px;
  }

  .card-info {
    gap: 10px;
    padding: 8px 0;
  }
}
</style>
