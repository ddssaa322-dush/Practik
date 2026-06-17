<template>
  <section class="manager">
    <div class="container manager__container">
      <div class="manager__content">
        <div class="manager__quote">
          <svg class="manager__quote-icon" width="40" height="40" viewBox="0 0 40 40" fill="none">
            <path d="M8 20C8 13.37 13.37 8 20 8V4C11.16 4 4 11.16 4 20H8ZM4 20C4 28.84 11.16 36 20 36V32C13.37 32 8 26.63 8 20H4Z" fill="#ED9121"/>
            <path d="M24 20C24 13.37 29.37 8 36 8V4C27.16 4 20 11.16 20 20H24ZM20 20C20 28.84 27.16 36 36 36V32C29.37 32 24 26.63 24 20H20Z" fill="#ED9121"/>
          </svg>
        </div>
        
        <div class="manager__text">
          <h2 class="manager__title">Я - Рустам, руководитель отдела по работе с клиентами.</h2>
          
          <p class="manager__subtitle">
            Спасибо, что просмотрели сайт до конца!<br>
            Оставьте заявку в этой форме и получите скидку
          </p>
          
          <p class="manager__description">
            Укажите номер телефона, мы перезвоним вам в течение 1-ой минуты
          </p>
          
          <form class="manager__form" @submit.prevent="submitForm">
            <input 
              type="tel" 
              v-model="phone"
              placeholder="+7"
              class="manager__input"
              @input="formatPhone"
            >
            <button type="submit" class="manager__btn">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
                <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.362 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0 1 22 16.92z" stroke="currentColor" stroke-width="2"/>
              </svg>
              <span>Перезвоните мне</span>
            </button>
          </form>
          
          <p class="manager__policy">
            Отправляя заявку, вы соглашаетесь с <a href="#">политикой обработки персональных данных</a>
          </p>
        </div>
      </div>
      
      <div class="manager__image">
        <img 
          src="~/assets/images/manager.png" 
          alt="Рустам - руководитель отдела"
          class="manager__image-img"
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
  alert(`Спасибо! Мы перезвоним вам на номер ${phone.value} в течение минуты!`)
  phone.value = ''
}
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.manager {
  padding: 80px 0;
  background: $white;
  position: relative;
  
  &__container {
    display: grid;
    grid-template-columns: 1.2fr 0.8fr;
    gap: 60px;
    align-items: center;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 24px;
  }
  
  &__content {
    position: relative;
    padding-left: 60px;
    
    &::before {
      content: '';
      position: absolute;
      left: 0;
      top: 0;
      bottom: 0;
      width: 2px;
      background: linear-gradient(to bottom, transparent, #ED9121, transparent);
    }
  }
  
  &__quote {
    margin-bottom: 24px;
    
    &-icon {
      display: block;
    }
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 32px;
    line-height: 1.3;
    color: #000000;
    margin-bottom: 24px;
  }
  
  &__subtitle {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    line-height: 1.6;
    color: #333;
    margin-bottom: 16px;
  }
  
  &__description {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 15px;
    color: #666;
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
    
    &::before {
      content: '';
      position: absolute;
      top: -20px;
      right: -20px;
      width: 100%;
      height: 100%;
      border: 2px solid #ED9121;
      border-radius: 20px;
      z-index: -1;
    }
    
    &-img {
      width: 100%;
      max-width: 400px;
      height: auto;
      border-radius: 20px;
      object-fit: cover;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
    }
  }
}

@media (max-width: 968px) {
  .manager {
    &__container {
      grid-template-columns: 1fr;
    }
    
    &__content {
      padding-left: 40px;
    }
    
    &__title {
      font-size: 24px;
    }
    
    &__image {
      order: -1;
      
      &-img {
        max-width: 300px;
        margin: 0 auto;
        display: block;
      }
    }
  }
}
</style>