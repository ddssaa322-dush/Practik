<template>
  <div class="handyman-page">
    <TheHeader />
    
    <main>
      <!-- Hero секция -->
      <section class="handyman-hero">
        <div class="container">
          <div class="handyman-hero__content">
            <div class="handyman-hero__decorative-line">
              <svg width="120" height="60" viewBox="0 0 120 60" fill="none">
                <path d="M0 30 Q60 30 60 60" stroke="#ED9121" stroke-width="2" fill="none"/>
                <circle cx="60" cy="60" r="4" fill="#ED9121"/>
              </svg>
            </div>
            
            <h1 class="handyman-hero__title">
              Услуги разнорабочих<br>
              в Москве <span class="handyman-hero__price">от 249₽/час</span>
            </h1>
            
            <p class="handyman-hero__subtitle">
              Ваш заказ будет курировать персональный менеджер
            </p>
            
            <button class="handyman-hero__btn" @click="openModal('Рассчитать стоимость разнорабочих')">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
                <rect x="3" y="6" width="18" height="18" rx="2" stroke="currentColor" stroke-width="2"/>
                <path d="M7 12h10M7 16h10M7 8h10" stroke="currentColor" stroke-width="2"/>
              </svg>
              Рассчитать стоимость
            </button>
          </div>
          
          <div class="handyman-hero__image">
            <img src="@/assets/images/handyman-hero.jpg" alt="Услуги разнорабочих">
            <div class="handyman-hero__decorative-circle"></div>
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
import { ref } from 'vue'

const isModalOpen = ref(false)
const modalTitle = ref('Заказать консультацию')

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
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.handyman-page {
  min-height: 100vh;
}

.handyman-hero {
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
    
    img {
      width: 100%;
      height: auto;
      border-radius: 20px;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
    }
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
  }
}

@media (max-width: 768px) {
  .handyman-hero {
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
}
</style>