<template>
  <section class="gallery">
    <div class="container">
      <h2 class="gallery__title">ФОТОГАЛЕРЕЯ</h2>
      
      <div class="gallery__slider">
        <div 
          class="gallery__track"
          :style="{ transform: `translateX(-${currentSlide * slideWidth}%)` }"
        >
          <div 
            v-for="(photo, index) in photos" 
            :key="index"
            class="gallery__slide"
          >
            <div class="gallery__card">
              <img :src="photo.src" :alt="photo.alt" class="gallery__image">
            </div>
          </div>
        </div>
      </div>
      
      <div class="gallery__controls">
        <button class="gallery__btn gallery__btn--prev" @click="prevSlide">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
            <path d="M15 18L9 12L15 6" stroke="#ED9121" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
        <button class="gallery__btn gallery__btn--next" @click="nextSlide">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
            <path d="M9 18L15 12L9 6" stroke="#ED9121" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

// Импортируем все изображения заранее
import gallery1 from '~/assets/images/gallery-1.png'
import gallery2 from '~/assets/images/gallery-2.png'
import gallery3 from '~/assets/images/gallery-3.png'
import gallery4 from '~/assets/images/gallery-4.png'
import gallery5 from '~/assets/images/gallery-5.png'
import gallery6 from '~/assets/images/gallery-6.png'

const photos = [
  { src: gallery1, alt: 'Грузчик в машине' },
  { src: gallery2, alt: 'Грузовик компании' },
  { src: gallery3, alt: 'Грузчики с коробками' },
  { src: gallery4, alt: 'Команда грузчиков' },
  { src: gallery5, alt: 'Переезд офиса' },
  { src: gallery6, alt: 'Упаковка вещей' }
]

const currentSlide = ref(0)
const visibleSlides = 4

const maxSlide = computed(() => {
  return Math.max(0, photos.length - visibleSlides)
})

const slideWidth = computed(() => {
  return 100 / visibleSlides
})

const nextSlide = () => {
  if (currentSlide.value < maxSlide.value) {
    currentSlide.value++
  } else {
    currentSlide.value = 0
  }
}

const prevSlide = () => {
  if (currentSlide.value > 0) {
    currentSlide.value--
  } else {
    currentSlide.value = maxSlide.value
  }
}
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.gallery {
  background: $gray-light;
  padding: 80px 0 60px;
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 36px;
    text-align: center;
    margin-bottom: 48px;
    color: #000000;
    letter-spacing: 1px;
  }
  
  &__slider {
    overflow: hidden;
    margin: 0 -12px;
  }
  
  &__track {
    display: flex;
    transition: transform 0.5s ease;
  }
  
  &__slide {
    flex: 0 0 25%;
    padding: 0 12px;
    box-sizing: border-box;
    
    @media (max-width: 1024px) {
      flex: 0 0 33.333%;
    }
    
    @media (max-width: 768px) {
      flex: 0 0 50%;
    }
    
    @media (max-width: 480px) {
      flex: 0 0 100%;
    }
  }
  
  &__card {
    background: $white;
    border-radius: 20px;
    padding: 12px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
    overflow: hidden;
  }
  
  &__image {
    width: 100%;
    height: 320px;
    object-fit: cover;
    border-radius: 12px;
    display: block;
    
    @media (max-width: 768px) {
      height: 240px;
    }
  }
  
  &__controls {
    display: flex;
    justify-content: center;
    gap: 16px;
    margin-top: 40px;
  }
  
  &__btn {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    background: $white;
    border: 2px solid #ED9121;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s;
    
    &:hover {
      background: #ED9121;
      
      svg path {
        stroke: $white;
      }
    }
  }
}
</style>