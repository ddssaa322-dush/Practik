<template>
  <section class="services">
    <div class="container">
      <h2 class="services__title">ПОПУЛЯРНЫЕ УСЛУГИ С ЦЕНАМИ</h2>
      
      <div class="services__list">
        <div 
          class="service-item" 
          v-for="(service, index) in services" 
          :key="index"
          :class="{ 'service-item--active': index === 0 }"
        >
          <div class="service-item__content">
            <h3 
              class="service-item__title"
              :class="{ 'service-item__title--active': index === 0 }"
            >
              {{ service.title }}
            </h3>
          </div>
          <div class="service-item__price">от 149₽</div>
          <button 
            class="service-item__btn"
            :class="{ 'service-item__btn--filled': index === 0 }"
          >
            Заказать
          </button>
        </div>
      </div>
      
      <button class="services__show-all">Показать все</button>
    </div>
  </section>
</template>

<script setup>
const services = [
  { title: 'Услуги грузчиков для юридических лиц' },
  { title: 'Услуги грузчиков для гос. структур' },
  { title: 'Грузчики на производство' },
  { title: 'Погрузка/разгрузка грузовых машин' },
  { title: 'Грузчики на ночные работы' },
  { title: 'Грузчики с НДС' },
  { title: 'Грузчики без НДС' },
]
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.services {
  background: $gray-light;
  padding: 60px 0 40px;
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 36px;
    text-align: center;
    margin-bottom: 32px;
    color: #000000;
    letter-spacing: 0.5px;
  }
  
  &__list {
    display: flex;
    flex-direction: column;
    gap: 12px;
    max-width: 1000px;
    margin: 0 auto 32px;
  }
  
  &__show-all {
    display: block;
    margin: 0 auto;
    padding: 12px 32px;
    background: transparent;
    border: 2px solid #ED9121;
    border-radius: 100px;
    color: #ED9121;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
    
    &:hover {
      background: #ED9121;
      color: $white;
    }
  }
}

.service-item {
  background: $white;
  padding: 20px 24px;
  border-radius: 16px;
  display: flex;
  align-items: center;
  gap: 16px;
  transition: all 0.3s;
  border: 2px solid transparent;
  
  &--active {
    border-color: #ED9121;
  }
  
  &__content {
    flex: 1;
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    font-weight: 500;
    color: #000000;
    margin: 0;
    
    &--active {
      color: #ED9121;
      text-decoration: underline;
      text-decoration-style: dashed;
      text-underline-offset: 4px;
    }
  }
  
  &__price {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 20px;
    font-weight: 700;
    color: #000000;
    white-space: nowrap;
  }
  
  &__btn {
    padding: 12px 28px;
    border-radius: 100px;
    border: 2px solid #ED9121;
    background: transparent;
    color: #ED9121;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
    white-space: nowrap;
    
    &:hover {
      background: #ED9121;
      color: $white;
    }
    
    &--filled {
      background: #ED9121;
      color: $white;
      
      &:hover {
        background: adjust-color(#ED9121, $lightness: -10%);
      }
    }
  }
}

@media (max-width: 768px) {
  .service-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 12px;
  }
  
  .service-item__price {
    margin: 4px 0;
  }
  
  .service-item__btn {
    width: 100%;
    text-align: center;
  }
  
  .services__title {
    font-size: 24px;
  }
}
</style>