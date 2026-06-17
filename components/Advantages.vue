<template>
  <section class="advantages">
    <div class="container advantages__container">
      <div class="advantage-card">
        <div class="advantage-card__icon">
          <img src="@/assets/images/icon-discount.png" alt="Скидка">
        </div>
        <div class="advantage-card__content">
          <h3>Скидка 10% на<br>первый заказ</h3>
        </div>
      </div>
      
      <div class="advantage-card">
        <div class="advantage-card__icon">
          <img src="@/assets/images/icon-time.png" alt="Время">
        </div>
        <div class="advantage-card__content">
          <h3>Будем у вас<br>через 60 минут</h3>
        </div>
      </div>
      
      <div class="advantage-card">
        <div class="advantage-card__icon">
          <img src="@/assets/images/icon-clients.png" alt="Клиенты">
        </div>
        <div class="advantage-card__content">
          <h3>Более 300<br>постоянных клиентов</h3>
        </div>
      </div>
    </div>
  </section>
</template>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.advantages {
  background: #E8E8E8;
  padding: 40px 0;
  
  &__container {
    display: flex;
    justify-content: center;
    gap: 80px;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 24px;
  }
}

.advantage-card {
  display: flex;
  align-items: center;
  gap: 16px;
  
  &__icon {
    width: 60px;
    height: 60px;
    background: $white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
    
    img {
      width: 32px;
      height: 32px;
      object-fit: contain;
    }
  }
  
  &__content h3 {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 600;
    font-size: 20px;
    line-height: 25px;
    color: #000000;
    margin: 0;
  }
}

@media (max-width: 768px) {
  .advantages {
    &__container {
      flex-direction: column;
      gap: 32px;
      align-items: center;
    }
  }
}
</style>