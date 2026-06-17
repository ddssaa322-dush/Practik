<template>
  <div class="contacts-page">
    <TheHeader />
    
    <main>
      <section class="contacts-hero">
        <div class="container">
          <h1 class="contacts-hero__title">Контакты</h1>
        </div>
      </section>
      
      <section class="contacts-info">
        <div class="container">
          <div class="contacts-info__grid">
            <!-- Контактная информация -->
            <div class="contacts-info__content">
              <div class="contact-block">
                <h2 class="contact-block__title">Адрес</h2>
                <div class="contact-block__value">
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
                    <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" stroke="#ED9121" stroke-width="2"/>
                    <circle cx="12" cy="10" r="3" fill="#ED9121"/>
                  </svg>
                  <span>127018, Россия, г. Москва, Сущевский вал 5 стр 19</span>
                </div>
              </div>
              
              <div class="contact-block">
                <h2 class="contact-block__title">Телефон</h2>
                <div class="contact-block__value">
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
                    <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.362 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0 1 22 16.92z" stroke="#ED9121" stroke-width="2"/>
                  </svg>
                  <div>
                    <a href="tel:88007005153">8 (800) 700-51-53</a>, <a href="tel:+79652265790">+7 (965) 226-57-90</a>
                    <span class="contact-block__note">Принимаем звонки ежедневно с 8:00 до 20:00 (по МСК)</span>
                  </div>
                </div>
              </div>
              
              <div class="contact-block">
                <h2 class="contact-block__title">Почта</h2>
                <div class="contact-block__value">
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
                    <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z" stroke="#ED9121" stroke-width="2"/>
                    <path d="M22 6l-10 7L2 6" stroke="#ED9121" stroke-width="2"/>
                  </svg>
                  <div>
                    <a href="mailto:info@standart-express.ru">info@standart-express.ru</a>
                    <span class="contact-block__note">Выполняем заказы: 24/7</span>
                  </div>
                </div>
              </div>
              
              <div class="contact-block">
                <h2 class="contact-block__title">Мы в социальных сетях</h2>
                <div class="social-links">
                  <a href="#" class="social-link">
                    <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                      <path d="M12.48 10.92v3.28h7.84c-.24 1.84-.853 3.187-1.787 4.133-1.147 1.147-2.933 2.4-6.053 2.4-4.827 0-8.6-3.893-8.6-8.72s3.773-8.72 8.6-8.72c2.6 0 4.507 1.027 5.907 2.347l2.307-2.307C18.747 1.44 16.133 0 12.48 0 5.867 0 .307 5.387.307 12s5.56 12 12.173 12c3.573 0 6.267-1.173 8.373-3.36 2.16-2.16 2.84-5.213 2.84-7.667 0-.76-.053-1.467-.173-2.053H12.48z"/>
                    </svg>
                  </a>
                  <a href="#" class="social-link">
                    <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                      <path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/>
                    </svg>
                  </a>
                  <a href="#" class="social-link">
                    <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                      <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
                    </svg>
                  </a>
                  <a href="#" class="social-link">
                    <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                      <path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"/>
                    </svg>
                  </a>
                </div>
              </div>
            </div>
            
            <!-- Форма обратной связи -->
            <div class="contacts-form">
              <div class="contacts-form__card">
                <h2 class="contacts-form__title">Заказать консультацию</h2>
                <form class="contacts-form__form" @submit.prevent="submitForm">
                  <input 
                    type="text" 
                    v-model="formData.name" 
                    placeholder="Имя" 
                    class="contacts-form__input"
                    required
                  >
                  <input 
                    type="tel" 
                    v-model="formData.phone" 
                    placeholder="Телефон" 
                    class="contacts-form__input"
                    @input="formatPhone"
                    required
                  >
                  <button type="submit" class="contacts-form__btn">
                    Отправить
                  </button>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
      
      <!-- Карта -->
      <section class="contacts-map-section">
        <div class="container">
          <div class="contacts-map-wrapper">
            <div class="contacts-map">
              <iframe 
                src="https://yandex.ru/map-widget/v1/?um=constructor%3A0a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0&amp;source=constructor"
                width="100%" 
                height="500" 
                frameborder="0"
                allowfullscreen
              ></iframe>
            </div>
          </div>
          
          <!-- Описание под картой -->
          <div class="contacts-map-description">
            <h2 class="contacts-map-description__title">
              Заказать услугу «Грузчики» Вы можете круглосуточно по всей территории Москвы и Московской области
            </h2>
            <p class="contacts-map-description__text">
              Балашиха, Бронницы, Видное, Волоколамск, Воскресенск, Дзержинский, Дмитров, Долгопрудный, Домодедово, Дубна, Егорьевск, Жуковский, Зарайск, Истра, Кашира, Клин, Коломна, Королёв, Котельники, Красногорск, Лобня, Лосино-Петровский, Луховицы, Лыткарино, Люберцы, Можайск, Мытищи, Наро-Фоминск, Ногинск, Одинцово, Орехово-Зуево, Павловский Посад, Подольск, Пушкино, Раменское, Реутов, Руза, Сергиев Посад, Серебряные Пруды, Серпухов, Солнечногорск, Ступино, Талдом, Фрязино, Химки, Чехов, Щёлково, Электрогорск, Электросталь, Балабаново, Бутово, Горки Ленинские, Дрожжино, Лопатино, Измайлово, Новокосино, Солнцево
            </p>
            <button class="contacts-map-description__btn">Показать все</button>
          </div>
        </div>
      </section>
      
      <!-- Блок с менеджером -->
      <section class="contacts-manager">
        <div class="container">
          <div class="contacts-manager__content">
            <div class="contacts-manager__text">
              <div class="contacts-manager__quote">"</div>
              <h2 class="contacts-manager__title">Я - Рустам, руководитель отдела по работе с клиентами.</h2>
              <p class="contacts-manager__description">
                Спасибо, что просмотрели сайт до конца!<br>
                Оставьте заявку в этой форме и получите скидку
              </p>
              <p class="contacts-manager__note">
                Укажите номер телефона, мы перезвоним вам в течение 1-ой минуты
              </p>
              <form class="contacts-manager__form" @submit.prevent="submitManagerForm">
                <input 
                  type="tel" 
                  v-model="managerData.phone" 
                  placeholder="+7" 
                  class="contacts-manager__input"
                  @input="formatManagerPhone"
                  required
                >
                <button type="submit" class="contacts-manager__btn">
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
                    <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.362 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0 1 22 16.92z" stroke="currentColor" stroke-width="2"/>
                  </svg>
                  Перезвоните мне
                </button>
              </form>
              <p class="contacts-manager__privacy">
                Отправляя заявку, вы соглашаетесь с политикой обработки персональных данных
              </p>
            </div>
            <div class="contacts-manager__image">
              <img src="@/assets/images/manager.png" alt="Рустам - руководитель отдела">
            </div>
          </div>
        </div>
      </section>
      
      <!-- Bookmark block -->
      <BookmarkBlock />
    </main>
    
    <TheFooter />
  </div>
</template>

<script setup>
import { ref } from 'vue'

const formData = ref({
  name: '',
  phone: ''
})

const managerData = ref({
  phone: ''
})

const formatPhone = () => {
  let value = formData.value.phone.replace(/\D/g, '')
  if (value.length > 0) {
    if (value[0] === '7' || value[0] === '8') value = value.substring(1)
    let formatted = '+7'
    if (value.length > 0) formatted += ' (' + value.substring(0, 3)
    if (value.length >= 3) formatted += ') ' + value.substring(3, 6)
    if (value.length >= 6) formatted += '-' + value.substring(6, 8)
    if (value.length >= 8) formatted += '-' + value.substring(8, 10)
    formData.value.phone = formatted
  }
}

const formatManagerPhone = () => {
  let value = managerData.value.phone.replace(/\D/g, '')
  if (value.length > 0) {
    if (value[0] === '7' || value[0] === '8') value = value.substring(1)
    let formatted = '+7'
    if (value.length > 0) formatted += ' (' + value.substring(0, 3)
    if (value.length >= 3) formatted += ') ' + value.substring(3, 6)
    if (value.length >= 6) formatted += '-' + value.substring(6, 8)
    if (value.length >= 8) formatted += '-' + value.substring(8, 10)
    managerData.value.phone = formatted
  }
}

const submitForm = () => {
  if (!formData.value.name || !formData.value.phone) {
    alert('Пожалуйста, заполните все поля')
    return
  }
  alert(`Спасибо, ${formData.value.name}! Мы перезвоним вам на номер ${formData.value.phone}`)
  formData.value.name = ''
  formData.value.phone = ''
}

const submitManagerForm = () => {
  if (!managerData.value.phone) {
    alert('Пожалуйста, введите номер телефона')
    return
  }
  alert(`Спасибо! Мы перезвоним вам на номер ${managerData.value.phone} в течение 1 минуты`)
  managerData.value.phone = ''
}
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.contacts-page {
  min-height: 100vh;
}

.contacts-hero {
  padding: 60px 0;
  background: $gray-light;
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 48px;
    color: #000000;
  }
}

.contacts-info {
  padding: 60px 0;
  background: $white;
  
  &__grid {
    display: grid;
    grid-template-columns: 1fr 400px;
    gap: 60px;
    max-width: 1000px;
    margin: 0 auto;
    padding: 0 40px;
    }
}

.contact-block {
  margin-bottom: 32px;
  
  &:last-child {
    margin-bottom: 0;
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 20px;
    color: #000000;
    margin-bottom: 16px;
  }
  
  &__value {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    color: #333;
    font-size: 16px;
    line-height: 1.6;
    
    svg {
      flex-shrink: 0;
      margin-top: 2px;
    }
    
    a {
      color: #333;
      text-decoration: none;
      font-weight: 600;
      
      &:hover {
        color: #ED9121;
      }
    }
  }
  
  &__note {
    display: block;
    font-size: 14px;
    color: #666;
    margin-top: 4px;
  }
}

.social-links {
  display: flex;
  gap: 12px;
}

.social-link {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: #000;
  display: flex;
  align-items: center;
  justify-content: center;
  color: $white;
  transition: all 0.3s;
  
  &:hover {
    background: #ED9121;
    transform: translateY(-3px);
  }
}

.contacts-form {
  &__card {
    background: $white;
    border-radius: 20px;
    padding: 40px;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 24px;
    text-align: center;
    margin-bottom: 32px;
    color: #000000;
  }
  
  &__form {
    display: flex;
    flex-direction: column;
    gap: 20px;
  }
  
&__input {
    width: 100%;
    padding: 16px 24px;
    border: 2px solid #E0E0E0;
    border-radius: 100px;
    font-size: 16px;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    outline: none;
    transition: border-color 0.3s;
    box-sizing: border-box; /* ✅ Добавлено */
    
    &:focus {
        border-color: #ED9121;
    }
    
    &::placeholder {
        color: #999;
    }
}

    &__btn {
        width: 100%;
        padding: 18px 32px;
        background: #ED9121;
        color: $white;
        border: none;
        border-radius: 100px;
        font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
        font-size: 16px;
        font-weight: 600;
        cursor: pointer;
        transition: all 0.3s;
        box-sizing: border-box; /* ✅ Добавлено */
        
        &:hover {
            background: darken(#ED9121, 10%);
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(237, 145, 33, 0.4);
        }
    }
}

.contacts-map-section {
  padding: 60px 0;
  background: $gray-light;
}

.contacts-map-wrapper {
  max-width: 1200px;
  margin: 0 auto;
  border-left: 3px solid #ED9121;
  border-right: 3px solid #ED9121;
  overflow: hidden;
}

.contacts-map {
  width: 100%;
  height: 500px;
  
  iframe {
    width: 100%;
    height: 100%;
    border: none;
  }
}

.contacts-map-description {
  max-width: 1200px;
  margin: 40px auto 0;
  padding: 40px;
  background: $white;
  border-radius: 16px;
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 32px;
    color: #000000;
    margin-bottom: 24px;
    line-height: 1.3;
  }
  
  &__text {
    font-size: 15px;
    line-height: 1.8;
    color: #666;
    margin-bottom: 24px;
  }
  
  &__btn {
    padding: 12px 28px;
    border: 2px solid #ED9121;
    border-radius: 100px;
    background: transparent;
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

.contacts-manager {
  padding: 80px 0;
  background: $white;
  
  &__content {
    display: grid;
    grid-template-columns: 1fr 400px;
    gap: 60px;
    align-items: center;
    max-width: 1200px;
    margin: 0 auto;
  }
  
  &__text {
    position: relative;
    padding-left: 40px;
  }
  
  &__quote {
    font-size: 80px;
    color: #ED9121;
    line-height: 1;
    position: absolute;
    left: 0;
    top: 0;
    font-family: Georgia, serif;
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 28px;
    color: #000000;
    margin-bottom: 24px;
    padding-left: 20px;
  }
  
  &__description {
    font-size: 16px;
    line-height: 1.6;
    color: #333;
    margin-bottom: 16px;
  }
  
  &__note {
    font-size: 15px;
    color: #666;
    margin-bottom: 32px;
  }
  
  &__form {
    display: flex;
    gap: 16px;
    margin-bottom: 16px;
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
  }
  
  &__btn {
    display: flex;
    align-items: center;
    gap: 8px;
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
      background: darken(#ED9121, 10%);
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(237, 145, 33, 0.4);
    }
  }
  
  &__privacy {
    font-size: 13px;
    color: #999;
    line-height: 1.5;
  }
  
  &__image {
    img {
      width: 100%;
      height: auto;
      border-radius: 20px;
      box-shadow: 0 8px 32px rgba(0, 0, 0, 0.15);
    }
  }
}

@media (max-width: 1024px) {
  .contacts-info__grid {
    grid-template-columns: 1fr;
  }
  
  .contacts-form__card {
    max-width: 500px;
    margin: 0 auto;
  }
  
  .contacts-manager__content {
    grid-template-columns: 1fr;
  }
  
  .contacts-manager__image {
    order: -1;
    max-width: 400px;
    margin: 0 auto;
  }
}

@media (max-width: 768px) {
  .contacts-hero__title {
    font-size: 32px;
  }
  
  .contact-block__value {
    flex-direction: column;
    gap: 8px;
  }
  
  .social-links {
    flex-wrap: wrap;
  }
  
  .contacts-map {
    height: 300px;
  }
  
  .contacts-map-description {
    padding: 24px;
    
    &__title {
      font-size: 24px;
    }
  }
  
  .contacts-manager__form {
    flex-direction: column;
  }
  
  .contacts-manager__text {
    padding-left: 20px;
  }
  
  .contacts-manager__quote {
    display: none;
  }
}
</style>