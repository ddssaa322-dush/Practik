<template>
  <div class="moving-page">
    <TheHeader />
    
    <main>
      <!-- Hero секция -->
      <section class="moving-hero">
        <div class="container">
          <div class="moving-hero__content">
            <div class="moving-hero__decorative-line">
              <svg width="120" height="60" viewBox="0 0 120 60" fill="none">
                <path d="M0 30 Q60 30 60 60" stroke="#ED9121" stroke-width="2" fill="none"/>
                <circle cx="60" cy="60" r="4" fill="#ED9121"/>
              </svg>
            </div>
            
            <h1 class="moving-hero__title">
              Переезд с грузчиками<br>
              в Москве <span class="moving-hero__price">от 249₽/час</span>
            </h1>
            
            <p class="moving-hero__subtitle">
              Ваш заказ будет курировать персональный менеджер
            </p>
            
            <button class="moving-hero__btn" @click="openModal('Рассчитать стоимость переезда')">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
                <rect x="3" y="6" width="18" height="18" rx="2" stroke="currentColor" stroke-width="2"/>
                <path d="M7 12h10M7 16h10M7 8h10" stroke="currentColor" stroke-width="2"/>
              </svg>
              Рассчитать стоимость
            </button>
          </div>
          
          <div class="moving-hero__image">
            <div class="slider">
              <TransitionGroup name="slide">
                <div 
                  v-for="(image, index) in images" 
                  v-show="currentSlide === index"
                  :key="index"
                  class="slider__item"
                >
                  <img :src="image" alt="Переезд">
                </div>
              </TransitionGroup>
              
              <!-- Индикаторы -->
              <div class="slider__dots">
                <button 
                  v-for="(image, index) in images" 
                  :key="index"
                  class="slider__dot"
                  :class="{ 'slider__dot--active': currentSlide === index }"
                  @click="goToSlide(index)"
                ></button>
              </div>
            </div>
            <div class="moving-hero__decorative-circle"></div>
          </div>
        </div>
      </section>
    </main>
    
    <TheFooter />
    
    <CallbackModal 
      :is-open="isModalOpen" 
      :title="modalTitle"
      @close="closeModal"
      @submit="handleSubmit"
    />
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isModalOpen = ref(false)
const modalTitle = ref('Заказать консультацию')
const currentSlide = ref(0)
let slideInterval = null

// Правильный импорт изображений через new URL
const images = [
  new URL('@/assets/images/moving-1.jpg', import.meta.url).href,
  new URL('@/assets/images/moving-2.jpg', import.meta.url).href,
  new URL('@/assets/images/moving-3.jpg', import.meta.url).href
]

const openModal = (title) => {
  modalTitle.value = title
  isModalOpen.value = true
}

const closeModal = () => {
  isModalOpen.value = false
}

const handleSubmit = (data) => {
  console.log('Form submitted:', data)
}

const goToSlide = (index) => {
  currentSlide.value = index
  resetInterval()
}

const nextSlide = () => {
  currentSlide.value = (currentSlide.value + 1) % images.length
}

const resetInterval = () => {
  clearInterval(slideInterval)
  slideInterval = setInterval(nextSlide, 4000)
}

onMounted(() => {
  slideInterval = setInterval(nextSlide, 4000)
})

onUnmounted(() => {
  clearInterval(slideInterval)
})
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.moving-page {
  min-height: 100vh;
}

.moving-hero {
  padding: 80px 0;
  background: $gray-light;
  position: relative;
  
  .container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items: center;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 24px;
  }
  
  &__content {
    position: relative;
  }
  
  &__decorative-line {
    position: absolute;
    top: -40px;
    left: -40px;
    opacity: 0.5;
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 48px;
    color: #000000;
    line-height: 1.2;
    margin-bottom: 24px;
  }
  
  &__price {
    display: inline-block;
    background: #ED9121;
    color: $white;
    padding: 8px 24px;
    border-radius: 100px;
    font-size: 32px;
    margin-left: 16px;
  }
  
  &__subtitle {
    font-size: 18px;
    color: #666;
    margin-bottom: 32px;
  }
  
  &__btn {
    display: inline-flex;
    align-items: center;
    gap: 12px;
    padding: 18px 32px;
    background: #000000;
    color: $white;
    border: none;
    border-radius: 100px;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
    
    &:hover {
      background: #333;
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
    }
  }
  
  &__image {
    position: relative;
  }
  
  &__decorative-circle {
    position: absolute;
    bottom: -30px;
    right: -30px;
    width: 100px;
    height: 100px;
    border: 3px solid #ED9121;
    border-radius: 50%;
    opacity: 0.3;
    z-index: 10;
  }
}

.slider {
  position: relative;
  width: 100%;
  height: 500px;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
  
  &__item {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    
    img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
  }
  
  &__dots {
    position: absolute;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    gap: 8px;
    z-index: 5;
  }
  
  &__dot {
    width: 12px;
    height: 12px;
    height: 12px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.5);
    border: none;
    cursor: pointer;
    transition: all 0.3s;
    
    &--active {
      background: $white;
      transform: scale(1.2);
    }
    
    &:hover {
      background: $white;
    }
  }
}

// Анимация слайдера
.slide-enter-active {
  transition: opacity 0.8s ease;
}

.slide-leave-active {
  transition: opacity 0.8s ease;
}

.slide-enter-from {
  opacity: 0;
}

.slide-leave-to {
  opacity: 0;
}

@media (max-width: 768px) {
  .moving-hero {
    .container {
      grid-template-columns: 1fr;
    }
    
    &__title {
      font-size: 32px;
    }
    
    &__price {
      display: block;
      margin: 16px 0 0;
      font-size: 24px;
    }
  }
  
  .slider {
    height: 350px;
  }
}
</style>