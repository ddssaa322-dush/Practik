<template>
  <section class="hero">
    <div class="container hero__container">
      <div class="hero__content">
        <!-- Декоративная линия слева -->
        <div class="hero__decorative-line">
          <svg width="120" height="60" viewBox="0 0 120 60" fill="none">
            <path d="M0 30 Q60 30 60 60" stroke="#ED9121" stroke-width="2" fill="none"/>
            <circle cx="60" cy="60" r="4" fill="#ED9121"/>
          </svg>
        </div>
        
        <h1 class="hero__title">
          Услуги грузчиков<br>
          в
          <span class="hero__price">от 249₽/час</span>
        </h1>
        
        <p class="hero__subtitle">Ваш заказ будет курировать персональный менеджер</p>
        
        <div class="hero__buttons">
          <button class="hero__cta" @click="scrollToCalculator">
            <svg class="hero__cta-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
              <rect x="4" y="2" width="16" height="20" rx="2" stroke="currentColor" stroke-width="2"/>
              <line x1="4" y1="8" x2="20" y2="8" stroke="currentColor" stroke-width="2"/>
              <line x1="8" y1="12" x2="8" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="12" y1="12" x2="12" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="16" y1="12" x2="16" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="8" y1="16" x2="8" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="12" y1="16" x2="12" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="16" y1="16" x2="16" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
            </svg>
            <span>Рассчитать стоимость</span>
          </button>
          
          <button class="hero__callback-btn" @click="openCallbackModal">
            Перезвоните мне
          </button>
        </div>
      </div>
      
      <div class="hero__image">
        <img 
          src="@/assets/images/hero-worker.png" 
          alt="Грузчик с коробкой"
          class="hero__image-img"
        >
        <!-- Декоративная линия справа внизу -->
        <div class="hero__decorative-circle">
          <svg width="100" height="100" viewBox="0 0 100 100" fill="none">
            <circle cx="50" cy="50" r="48" stroke="#ED9121" stroke-width="2" opacity="0.3"/>
          </svg>
        </div>
      </div>
    </div>
    
    <!-- Модальное окно выбора города -->
    <CitySelector 
      :is-open="isCitySelectorOpen" 
      :selected-city="currentCity"
      @close="closeCitySelector"
      @select="handleCitySelect"
    />
  </section>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const currentCityName = computed(() => currentCity.value.name)

const scrollToCalculator = () => {
  const calculatorSection = document.querySelector('.calculator')
  if (calculatorSection) {
    calculatorSection.scrollIntoView({ 
      behavior: 'smooth',
      block: 'start'
    })
  }
}

const openCallbackModal = () => {
  // Здесь можно вызвать глобальное модальное окно
  console.log('Открыть модалку обратного звонка')
}

onMounted(() => {
  const savedCity = localStorage.getItem('selectedCity')
  if (savedCity) {
    try {
      currentCity.value = JSON.parse(savedCity)
    } catch (e) {
      currentCity.value = { id: 1, name: 'Москва' }
    }
  }
})
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.hero {
  background: $gray-light;
  padding: 60px 0;
  min-height: auto;
  position: relative;
  
  &__container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items: center;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 24px;
  }
  
  &__content {
    text-align: left;
    position: relative;
  }
  
  &__decorative-line {
    position: absolute;
    top: -40px;
    left: -40px;
    opacity: 0.6;
    pointer-events: none;
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-style: normal;
    font-weight: 700;
    font-size: 50px;
    line-height: 63px;
    color: #000000;
    margin-bottom: 20px;
  }
  
  &__city-link {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: none;
    border: none;
    border-bottom: 2px dashed #ED9121;
    color: #000000;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 50px;
    line-height: 63px;
    cursor: pointer;
    padding: 0;
    transition: all 0.3s;
    
    svg {
      color: #ED9121;
      margin-bottom: 8px;
    }
    
    &:hover {
      color: #ED9121;
    }
  }
  
  &__price {
    display: inline-flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    padding: 11px 18px;
    gap: 10px;
    
    width: 226px;
    height: 63px;
    
    background: #ED9121;
    border-radius: 100px;
    
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-style: normal;
    font-weight: 700;
    font-size: 32px;
    line-height: 41px;
    color: #FFFFFF;
    
    margin-left: 16px;
    vertical-align: middle;
  }
  
  &__subtitle {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-style: normal;
    font-weight: 400;
    font-size: 16px;
    line-height: 20px;
    color: #000000;
    margin-bottom: 40px;
  }
  
  &__buttons {
    display: flex;
    gap: 16px;
    flex-wrap: wrap;
    align-items: center;
  }
  
  &__cta {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    padding: 20px 30px;
    gap: 10px;
    
    width: 283px;
    height: 63px;
    
    background: #020202;
    border-radius: 100px;
    border: none;
    
    color: $white;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s ease;
    
    &:hover {
      background: #1b1b1b;
      transform: translateY(-2px);
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
    }
    
    &-icon {
      width: 24px;
      height: 24px;
      flex-shrink: 0;
    }
  }
  
  &__callback-btn {
    padding: 18px 28px;
    background: #ED9121;
    border: none;
    border-radius: 100px;
    color: $white;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
    
    &:hover {
      background: #c97818;
      transform: translateY(-2px);
    }
  }
  
  &__image {
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
    
    &-img {
      width: 100%;
      max-width: 500px;
      height: auto;
      border-radius: 16px;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
    }
  }
  
  &__decorative-circle {
    position: absolute;
    bottom: -30px;
    right: -30px;
    width: 100px;
    height: 100px;
    z-index: -1;
    opacity: 0.5;
  }
}

@media (max-width: 968px) {
  .hero {
    &__container {
      grid-template-columns: 1fr;
    }
    
    &__title {
      font-size: 36px;
      line-height: 45px;
    }
    
    &__city-link {
      font-size: 36px;
      line-height: 45px;
    }
    
    &__price {
      display: inline-block;
      width: auto;
      height: auto;
      padding: 8px 16px;
      font-size: 24px;
      margin-top: 10px;
    }
    
    &__cta {
      width: 100%;
      max-width: 283px;
    }
    
    &__buttons {
      flex-direction: column;
      align-items: stretch;
    }
    
    &__callback-btn,
    &__city-btn {
      justify-content: center;
    }
    
    &__image-img {
      max-width: 100%;
      height: 400px;
      object-fit: cover;
    }
    
    &__decorative-line {
      display: none;
    }
    
    &__decorative-circle {
      display: none;
    }
  }
}
</style>