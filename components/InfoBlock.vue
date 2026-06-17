<template>
  <section class="info-block">
    <div class="container info-block__container">
      <div class="info-block__content">
        <h2 class="info-block__title">
          ПО ВАШЕЙ ЗАЯВКЕ УСЛУГА «ГРУЗЧИКИ»<br>
          БУДЕТ ВЫПОЛНЕНА ТОЧНО В СРОК И ПО<br>
          ЦЕНЕ, КОТОРУЮ ВЫ МОЖЕТЕ<br>
          РАССЧИТАТЬ НА НАШЕМ САЙТЕ.
        </h2>
        <p class="info-block__subtitle">
          Работаем круглосуточно! Выезжаем на объекты в Москве.
        </p>
      </div>
    </div>
  </section>
</template>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.info-block {
  padding: 80px 0;
  background: $white;
  
  &__container {
    max-width: 900px;
    margin: 0 auto;
    text-align: center;
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 32px;
    line-height: 40px;
    color: #000000;
    margin-bottom: 24px;
  }
  
  &__subtitle {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 18px;
    color: $text-dark;
  }
}

@media (max-width: 768px) {
  .info-block {
    &__title {
      font-size: 24px;
      line-height: 32px;
    }
  }
}
</style>