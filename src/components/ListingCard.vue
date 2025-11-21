<script setup lang="ts">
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

const formatPrice = (price: number): string => {
  return new Intl.NumberFormat('ru-RU', {
    style: 'currency',
    currency: 'KZT',
    maximumFractionDigits: 0
  }).format(price)
}
</script>

<template>
  <div class="listing-card">
    <div class="card-image">
      <img :src="flat.image" :alt="flat.address" />
    </div>
    <div class="card-content">
      <div class="card-price">{{ formatPrice(flat.price) }}</div>
      <div class="card-info">
        <div class="info-item">
          <span class="info-label">Площадь:</span>
          <span class="info-value">{{ flat.area }} м²</span>
        </div>
        <div class="info-item">
          <span class="info-label">Комнат:</span>
          <span class="info-value">{{ flat.rooms }}</span>
        </div>
      </div>
      <div class="card-address">{{ flat.address }}</div>
    </div>
  </div>
</template>

<style scoped>
.listing-card {
  background: var(--color-card);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  overflow: hidden;
  transition: all 0.3s ease;
  cursor: pointer;
  display: flex;
  flex-direction: column;
  height: 100%;
}

.listing-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 24px rgba(59, 130, 246, 0.15);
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
  transition: transform 0.3s ease;
}

.listing-card:hover .card-image img {
  transform: scale(1.05);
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
  background: linear-gradient(135deg, var(--color-primary) 0%, #2563EB 100%);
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

@media (max-width: 576px) {
  .card-content {
    padding: 12px;
    gap: 10px;
  }
  
  .card-info {
    gap: 12px;
    padding: 10px 0;
  }
  
  .listing-card:hover {
    transform: none;
  }
}
</style>
