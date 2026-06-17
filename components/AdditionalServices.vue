<template>
  <section class="additional-services">
    <div class="container">
      <h2 class="additional-services__title">ДОПОЛНИТЕЛЬНЫЕ УСЛУГИ В МОСКВЕ</h2>
      
      <div class="additional-services__cloud">
        <a 
          v-for="(service, index) in services" 
          :key="index"
          href="#"
          class="additional-services__tag"
        >
          {{ service }}
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
const services = [
  'Грузчики для офисного переезда',
  'Квартирный переезд с грузчиками',
  'Перевозка мебели с грузчиками',
  'Грузчики на производство',
  'Переезд дома с грузчиками',
  'Грузчики для вывоза мусора',
  'Грузчики в Москве на разовые работы',
  'Погрузочно-разгрузочные работы',
  'Нанять грузчиков на такелаж',
  'Грузчики с машиной',
  'Демонтаж дома',
  'Услуги грузчиков в Москве',
  'Грузчики в Москве',
  'Дачный переезд',
  'Подъем на этаж в домах без лифта',
  'Перевозка пианино'
]
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.additional-services {
  background: $gray-light;
  padding: 80px 0;
  position: relative;
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 36px;
    text-align: center;
    margin-bottom: 48px;
    color: #000000;
    letter-spacing: 1px;
  }
  
  &__cloud {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 16px;
    max-width: 1100px;
    margin: 0 auto;
  }
  
  &__tag {
    display: inline-block;
    padding: 14px 28px;
    background: $white;
    border: 1px solid #E0E0E0;
    border-radius: 100px;
    color: #000000;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 15px;
    font-weight: 500;
    text-decoration: none;
    transition: all 0.3s;
    white-space: nowrap;
    
    &:hover {
      background: #ED9121;
      border-color: #ED9121;
      color: $white;
      transform: translateY(-2px);
      box-shadow: 0 4px 12px rgba(237, 145, 33, 0.3);
    }
  }
}

@media (max-width: 768px) {
  .additional-services {
    &__title {
      font-size: 24px;
    }
    
    &__tag {
      padding: 12px 20px;
      font-size: 14px;
    }
  }
}
</style>