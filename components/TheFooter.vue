<template>
  <footer class="footer">
    <div class="container">
      <!-- Верхняя часть -->
      <div class="footer__top">
        <NuxtLink to="/" class="footer__logo">
          <img src="@/assets/images/logo.png" alt="СЭ" class="footer__logo-icon">
          <div class="footer__logo-text">
            <span class="footer__logo-main">Стандарт</span>
            <span class="footer__logo-sub">Экспресс</span>
          </div>
        </NuxtLink>
        
        <nav class="footer__nav">
          <NuxtLink to="/about" class="footer__link">О компании</NuxtLink>
          <NuxtLink to="/vacancies" class="top-nav__link">Вакансии</NuxtLink>
          <NuxtLink to="/news" class="top-nav__link">Новости</NuxtLink>
          <NuxtLink to="/contacts" class="footer__link">Контакты</NuxtLink>
        </nav>
        
        <div class="footer__contacts">
          <div class="footer__phone-block">
            <svg class="footer__icon" width="20" height="20" viewBox="0 0 24 24" fill="none">
              <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.362 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0 1 22 16.92z" stroke="currentColor" stroke-width="2"/>
            </svg>
            <div>
              <a href="tel:88007005153" class="footer__phone-main">8 (800) 700-51-53</a>
              <a href="tel:+79652265790" class="footer__phone-add">+7 (965) 226-57-90</a>
              <span class="footer__work-time">Принимаем звонки ежедневно<br>с 8:00 до 20:00 (по МСК)</span>
            </div>
          </div>
          
          <div class="footer__email-block">
            <svg class="footer__icon" width="20" height="20" viewBox="0 0 24 24" fill="none">
              <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z" stroke="currentColor" stroke-width="2"/>
              <path d="M22 6l-10 7L2 6" stroke="currentColor" stroke-width="2"/>
            </svg>
            <div>
              <a href="mailto:info@standart-express.ru" class="footer__email">info@standart-express.ru</a>
              <span class="footer__email-note">Выполняем заказы: 24/7</span>
            </div>
          </div>
        </div>
        
        <button @click="openCallbackModal('Заказать консультацию')" class="footer__cta-btn">
          Заказать консультацию
        </button>
      </div>
      
      <!-- Разделитель -->
      <div class="footer__divider"></div>
      
      <!-- Нижняя часть -->
      <div class="footer__bottom">
        <div class="footer__copyright">
          © 2024 Стандарт Экспресс. Все права защищены
        </div>
        
        <div class="footer__legal">
          <a href="#" class="footer__legal-link">Политика конфиденциальности</a>
          <a href="#" class="footer__legal-link">Пользовательское соглашение</a>
        </div>
        
        <div class="footer__company-info">
          ООО «Стандарт Экспресс»<br>
          ОГРН 1141690046871<br>
          ИНН 1657143487
        </div>
      </div>
    </div>
  </footer>
</template>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.footer {
  background: #1A1A1A;
  color: $white;
  padding: 40px 0 30px;
  
  .container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 24px;
  }
  
  &__top {
    display: flex;
    align-items: center;
    gap: 32px;
    margin-bottom: 32px;
  }
  
  &__logo {
    display: flex;
    align-items: center;
    gap: 12px;
    text-decoration: none;
    flex-shrink: 0;
    
    &-icon {
      width: 48px;
      height: 48px;
      object-fit: contain;
      flex-shrink: 0;
    }
    
    &-text {
      display: flex;
      flex-direction: column;
    }
    
    &-main {
      font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
      font-size: 18px;
      font-weight: 700;
      color: $white;
      line-height: 1.2;
    }
    
    &-sub {
      font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
      font-size: 14px;
      color: rgba(255, 255, 255, 0.7);
      line-height: 1.2;
    }
  }
  
  &__nav {
    display: flex;
    gap: 20px;
    flex-shrink: 0;
  }
  
  &__link {
    color: rgba(255, 255, 255, 0.8);
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 15px;
    text-decoration: none;
    transition: color 0.3s;
    white-space: nowrap;
    
    &:hover {
      color: #ED9121;
    }
  }
  
  &__contacts {
    display: flex;
    gap: 32px;
    flex: 1;
  }
  
  &__phone-block,
  &__email-block {
    display: flex;
    align-items: flex-start;
    gap: 12px;
  }
  
  &__icon {
    color: rgba(255, 255, 255, 0.7);
    flex-shrink: 0;
    margin-top: 2px;
  }
  
  &__phone-main {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    font-weight: 700;
    color: $white;
    text-decoration: none;
    display: block;
    
    &:hover {
      color: #ED9121;
    }
  }
  
  &__phone-add {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 14px;
    color: rgba(255, 255, 255, 0.7);
    text-decoration: none;
    display: block;
    
    &:hover {
      color: #ED9121;
    }
  }
  
  &__work-time {
    font-size: 12px;
    color: rgba(255, 255, 255, 0.6);
    line-height: 1.5;
    display: block;
    margin-top: 4px;
  }
  
  &__email {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 15px;
    color: $white;
    text-decoration: none;
    display: block;
    
    &:hover {
      color: #ED9121;
    }
  }
  
  &__email-note {
    font-size: 12px;
    color: rgba(255, 255, 255, 0.6);
    display: block;
    margin-top: 4px;
  }
  
  &__cta-btn {
    padding: 14px 28px;
    background: #ED9121;
    color: $white;
    border: none;
    border-radius: 100px;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
    white-space: nowrap;
    flex-shrink: 0;
    
    &:hover {
      background: adjust-color(#ED9121, $lightness: -10%);
      transform: translateY(-2px);
      box-shadow: 0 4px 12px rgba(237, 145, 33, 0.4);
    }
  }
  
  &__divider {
    height: 1px;
    background: rgba(255, 255, 255, 0.1);
    margin-bottom: 24px;
  }
  
  &__bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 24px;
  }
  
  &__copyright {
    font-size: 14px;
    color: rgba(255, 255, 255, 0.6);
    flex-shrink: 0;
  }
  
  &__legal {
    display: flex;
    gap: 24px;
  }
  
  &__legal-link {
    font-size: 14px;
    color: rgba(255, 255, 255, 0.6);
    text-decoration: underline;
    
    &:hover {
      color: #ED9121;
    }
  }
  
  &__company-info {
    font-size: 13px;
    color: rgba(255, 255, 255, 0.6);
    text-align: right;
    line-height: 1.6;
    flex-shrink: 0;
  }
}

@media (max-width: 1024px) {
  .footer {
    &__top {
      flex-wrap: wrap;
    }
    
    &__contacts {
      flex-direction: column;
      gap: 20px;
    }
  }
}

@media (max-width: 768px) {
  .footer {
    &__top {
      flex-direction: column;
      align-items: flex-start;
    }
    
    &__nav {
      flex-wrap: wrap;
    }
    
    &__contacts {
      flex-direction: column;
    }
    
    &__bottom {
      flex-direction: column;
      text-align: center;
    }
    
    &__legal {
      flex-direction: column;
      gap: 12px;
    }
    
    &__company-info {
      text-align: center;
    }
  }
}
</style>