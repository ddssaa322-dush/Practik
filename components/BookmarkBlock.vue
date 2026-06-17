<template>
  <section class="bookmark">
    <div class="container bookmark__container">
      <p class="bookmark__text">
        Чтобы не потерять наш сайт добавьте его<br>
        в избранное (закладки) или сохраните
      </p>
      <div class="bookmark__hint">
        <span class="bookmark__hint-text">Нажмите сочетание<br>клавиш в браузере</span>
        <div class="bookmark__keys">
          <kbd>Ctrl</kbd>
          <span class="bookmark__plus">+</span>
          <kbd>D</kbd>
        </div>
      </div>
    </div>
  </section>
</template>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.bookmark {
  background: #1A1A1A;
  padding: 60px 0;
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
  
  &__container {
    max-width: 800px;
    margin: 0 auto;
    text-align: center;
    position: relative;
    z-index: 1;
  }
  
  &__text {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 24px;
    font-weight: 600;
    color: $white;
    margin-bottom: 32px;
    line-height: 1.4;
  }
  
  &__hint {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 40px;
    flex-wrap: wrap;
  }
  
  &__hint-text {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 18px;
    color: rgba(255, 255, 255, 0.8);
    line-height: 1.5;
    text-align: left;
  }
  
  &__keys {
    display: flex;
    align-items: center;
    gap: 16px;
    
    kbd {
      background: $white;
      color: #000;
      padding: 20px 40px;
      border-radius: 16px;
      font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
      font-size: 28px;
      font-weight: 700;
      min-width: 120px;
      text-align: center;
    }
  }
  
  &__plus {
    font-size: 28px;
    font-weight: 700;
    color: $white;
  }
}

@media (max-width: 768px) {
  .bookmark {
    &__text {
      font-size: 18px;
    }
    
    &__hint {
      flex-direction: column;
      gap: 24px;
    }
    
    &__hint-text {
      text-align: center;
    }
    
    &__keys {
      kbd {
        padding: 16px 32px;
        font-size: 22px;
        min-width: 90px;
      }
      
      &__plus {
        font-size: 22px;
      }
    }
  }
}
</style>