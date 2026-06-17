<template>
  <section class="recommendations">
    <div class="container">
      <h2 class="recommendations__title">РЕКОМЕНДАТЕЛЬНЫЕ ПИСЬМА<br>ОТ КРУПНЫХ КЛИЕНТОВ</h2>
      
      <div class="recommendations__slider">
        <div 
          class="recommendations__track"
          :style="{ transform: `translateX(-${currentSlide * 25}%)` }"
        >
          <div 
            v-for="(letter, index) in letters" 
            :key="index"
            class="recommendations__slide"
          >
            <div class="recommendations__card">
              <img :src="letter.src" :alt="letter.alt" class="recommendations__image">
            </div>
          </div>
        </div>
      </div>
      
      <div class="recommendations__controls">
        <button class="recommendations__btn" @click="prevSlide">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
            <path d="M15 18L9 12L15 6" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
        <button class="recommendations__btn" @click="nextSlide">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
            <path d="M9 18L15 12L9 6" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

import letter1 from '~/assets/images/letter-mts.png'
import letter2 from '~/assets/images/letter-pek.png'
import letter3 from '~/assets/images/letter-avito.png'
import letter4 from '~/assets/images/letter-delovye.png'

const letters = [
  { src: letter1, alt: 'Рекомендательное письмо МТС' },
  { src: letter2, alt: 'Рекомендательное письмо ПЭК' },
  { src: letter3, alt: 'Рекомендательное письмо Avito' },
  { src: letter4, alt: 'Рекомендательное письмо Деловые линии' }
]

const currentSlide = ref(0)

const nextSlide = () => {
  if (currentSlide.value < letters.length - 4) {
    currentSlide.value++
  } else {
    currentSlide.value = 0
  }
}

const prevSlide = () => {
  if (currentSlide.value > 0) {
    currentSlide.value--
  } else {
    currentSlide.value = letters.length - 4
  }
}
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.recommendations {
  background: #1A1A1A;
  color: $white;
  padding: 80px 0 60px;
  position: relative;
  overflow: hidden;
  
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: 
      linear-gradient(45deg, transparent 48%, rgba(255,255,255,0.03) 49%, rgba(255,255,255,0.03) 51%, transparent 52%),
      linear-gradient(-45deg, transparent 48%, rgba(255,255,255,0.03) 49%, rgba(255,255,255,0.03) 51%, transparent 52%);
    background-size: 60px 60px;
    pointer-events: none;
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 36px;
    text-align: center;
    margin-bottom: 48px;
    color: $white;
    letter-spacing: 1px;
    position: relative;
    z-index: 1;
  }
  
  &__slider {
    max-width: 1200px; // Ограничиваем ширину
    margin: 0 auto; // Центрируем
    padding: 0 24px; // Отступы по бокам
    position: relative;
    z-index: 1;
    overflow: hidden;
  }
  
  &__track {
    display: flex;
    transition: transform 0.5s ease;
  }
  
  &__slide {
    flex: 0 0 25%;
    padding: 0 12px;
    box-sizing: border-box;
    min-width: 0; // Предотвращаем переполнение
    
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
    background: #3D3D3D;
    padding: 12px;
    border-radius: 4px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
    aspect-ratio: 3/4; // Фиксированное соотношение сторон
    overflow: hidden;
  }
  
  &__image {
    width: 100%;
    height: 100%;
    object-fit: contain; // Сохраняем пропорции документа
    display: block;
    background: $white;
    border-radius: 2px;
  }
  
  &__controls {
    display: flex;
    justify-content: center;
    gap: 16px;
    margin-top: 40px;
    position: relative;
    z-index: 1;
  }
  
  &__btn {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    background: transparent;
    border: 2px solid rgba(255, 255, 255, 0.3);
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s;
    
    &:hover {
      border-color: $white;
      background: rgba(255, 255, 255, 0.1);
    }
  }
}
</style>