<template>
  <div class="error-page">
    <TheHeader />
    
    <main>
      <section class="error-content">
        <div class="container">
          <div class="error-content__bubble">
            <span class="error-content__bubble-title">Ошибка</span>
            <span class="error-content__bubble-code">404</span>
          </div>
          
        <div class="error-content__illustration">
            <img src="@/assets/images/error.png" alt="Коробка" class="error-content__box-img">
        </div>
          
          <h1 class="error-content__title">Страница не найдена или была удалена</h1>
          
          <NuxtLink to="/" class="error-content__btn">
            На главную
          </NuxtLink>
        </div>
      </section>
    </main>
    
    <TheFooter />
  </div>
</template>

<script setup>
const props = defineProps({
  error: Object
})

const handleError = () => {
  clearError({ redirect: '/' })
}
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.error-page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.error-content {
  flex: 1;
  padding: 80px 0;
  background: $gray-light;
  display: flex;
  align-items: center;
  justify-content: center;
  
  .container {
    max-width: 600px;
    margin: 0 auto;
    text-align: center;
  }
  
  &__bubble {
    display: inline-flex;
    flex-direction: column;
    align-items: center;
    background: rgba(237, 145, 33, 0.1);
    border-radius: 50px;
    padding: 20px 60px;
    margin-bottom: 40px;
    position: relative;
    
    &::after {
      content: '';
      position: absolute;
      bottom: -10px;
      left: 50%;
      transform: translateX(-50%);
      width: 0;
      height: 0;
      border-left: 15px solid transparent;
      border-right: 15px solid transparent;
      border-top: 15px solid rgba(237, 145, 33, 0.1);
    }
  }
  
  &__bubble-title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 24px;
    font-weight: 700;
    color: #000000;
  }
  
  &__bubble-code {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 72px;
    font-weight: 700;
    color: #ED9121;
    line-height: 1;
  }
  
    &__illustration {
        margin-bottom: 40px;
        display: flex;
        justify-content: center;
    }

    &__box-img {
        max-width: 300px;
        width: 100%;
        height: auto;
    }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 600;
    font-size: 24px;
    color: #000000;
    margin-bottom: 40px;
  }
  
  &__btn {
    display: inline-block;
    padding: 16px 40px;
    background: #ED9121;
    color: $white;
    border-radius: 100px;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    font-weight: 600;
    text-decoration: none;
    transition: all 0.3s;
    
    &:hover {
      background: darken(#ED9121, 10%);
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(237, 145, 33, 0.4);
    }
  }
}

@media (max-width: 768px) {
  .error-content {
    padding: 40px 0;
    
    &__bubble {
      padding: 16px 40px;
      
      &-title {
        font-size: 18px;
      }
      
      &-code {
        font-size: 48px;
      }
    }
    
    &__title {
      font-size: 18px;
    }
  }
}
</style>