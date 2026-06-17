<template>
  <section class="callback">
    <div class="container callback__container">
      <div class="callback__content">
        <h2 class="callback__title">У ВАС ЕСТЬ<br>ВОПРОСЫ?</h2>
        <p class="callback__subtitle">Оставьте телефон и мы вам перезвоним</p>
        
        <form class="callback__form" @submit.prevent="submitForm">
          <input 
            type="tel" 
            v-model="phone"
            placeholder="+7"
            class="callback__input"
            @input="formatPhone"
          >
          <button type="submit" class="callback__btn">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
              <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.362 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0 1 22 16.92z" stroke="currentColor" stroke-width="2"/>
            </svg>
            <span>Перезвоните мне</span>
          </button>
        </form>
        
        <p class="callback__policy">
          Отправляя заявку, вы соглашаетесь с <a href="#">политикой обработки персональных данных</a>
        </p>
      </div>
      
      <div class="callback__image">
        <img 
         src="~/assets/images/callback.png" 
         alt="Грузчик и семья"
         class="callback__image-img"
        >
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const phone = ref('')

const formatPhone = () => {
  let value = phone.value.replace(/\D/g, '')
  if (value.length > 0) {
    if (value[0] === '7' || value[0] === '8') {
      value = value.substring(1)
    }
    let formatted = '+7'
    if (value.length > 0) {
      formatted += ' (' + value.substring(0, 3)
    }
    if (value.length >= 3) {
      formatted += ') ' + value.substring(3, 6)
    }
    if (value.length >= 6) {
      formatted += '-' + value.substring(6, 8)
    }
    if (value.length >= 8) {
      formatted += '-' + value.substring(8, 10)
    }
    phone.value = formatted
  }
}

const submitForm = () => {
  if (phone.value.length < 18) {
    alert('Пожалуйста, введите корректный номер телефона')
    return
  }
  alert(`Спасибо! Мы перезвоним вам на номер ${phone.value}`)
  phone.value = ''
}
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.callback {
  padding: 80px 0;
  background: $white;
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
    position: relative;
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 42px;
    line-height: 50px;
    color: #000000;
    margin-bottom: 24px;
    letter-spacing: 1px;
  }
  
  &__subtitle {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    color: #000000;
    margin-bottom: 32px;
  }
  
  &__form {
    display: flex;
    gap: 16px;
    margin-bottom: 16px;
    
    @media (max-width: 768px) {
      flex-direction: column;
    }
  }
  
  &__input {
    flex: 1;
    padding: 16px 24px;
    border: 2px solid #E0E0E0;
    border-radius: 100px;
    font-size: 16px;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    outline: none;
    transition: border-color 0.3s;
    
    &:focus {
      border-color: #ED9121;
    }
    
    &::placeholder {
      color: #999;
    }
  }
  
  &__btn {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 16px 32px;
    background: #ED9121;
    color: $white;
    border: none;
    border-radius: 100px;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
    white-space: nowrap;
    
    &:hover {
      background: adjust-color(#ED9121, $lightness: -10%);
      transform: translateY(-2px);
      box-shadow: 0 4px 12px rgba(237, 145, 33, 0.4);
    }
  }
  
  &__policy {
    font-size: 12px;
    color: #999;
    line-height: 1.5;
    
    a {
      color: #999;
      text-decoration: underline;
      
      &:hover {
        color: #ED9121;
      }
    }
  }
  
  &__image {
    position: relative;
    
    &-img {
      width: 100%;
      height: auto;
      border-radius: 20px;
      object-fit: cover;
    }
  }
}

@media (max-width: 968px) {
  .callback {
    &__container {
      grid-template-columns: 1fr;
    }
    
    &__title {
      font-size: 32px;
      line-height: 40px;
    }
    
    &__image {
      order: -1;
    }
  }
}
</style>