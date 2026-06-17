<template>
  <div class="about-page">
    <TheHeader />
    
    <main>
          <!-- Hero секция -->
      <section class="about-hero">
        <div class="container">
          <div class="about-hero__content">
            <h1 class="about-hero__title">Компания «Стандарт Экспресс»</h1>
            <div class="about-hero__text">
              <p>
                Работая с 2013 года мы стали признанными экспертами в области погрузочно-разгрузочных работ. 
                Это подтверждается рекомендательными и благодарственными письмами от крупных корпораций 
                и сотнями положительных отзывов от клиентов.
              </p>
              <p>
                Помимо погрузочно-разгрузочных работ мы выполняем такелажные работы до 50 тонн, 
                перевозим грузы по всей России от 1 кг, предоставляем спецтехнику, разнорабочих, 
                аутсорсинг персонала на склады и любые другие объекты.
              </p>
              <p>
                В базе компаний более 150 000 клиентов "Стандарт Экспресс": частные лица, 
                крупные торговые и производственные предприятия.
              </p>
            </div>
          </div>
          
          <div class="about-hero__image">
            <img src="@/assets/images/about-hero.jpg" alt="Команда Стандарт Экспресс">
          </div>
        </div>
      </section>
      
      <!-- Статистика -->
      <section class="about-stats">
        <div class="container">
          <div class="about-stats__grid">
            <div class="stat-card">
              <div class="stat-card__image">
                <img src="@/assets/images/stat-cities.jpg" alt="Города России">
              </div>
              <div class="stat-card__content">
                <div class="stat-card__icon">
                  <svg width="32" height="32" viewBox="0 0 24 24" fill="none">
                    <path d="M12 2L2 7L12 12L22 7L12 2Z" stroke="#ED9121" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M2 17L12 22L22 17" stroke="#ED9121" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                    <path d="M2 12L12 17L22 12" stroke="#ED9121" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                  </svg>
                </div>
                <div class="stat-card__number">1047</div>
                <div class="stat-card__text">
                  Работаем в городах России, охват<br>
                  более 100 000 населенных пунктов
                </div>
              </div>
            </div>
            
            <div class="stat-card">
              <div class="stat-card__image">
                <img src="@/assets/images/stat-years.jpg" alt="Лет на рынке">
              </div>
              <div class="stat-card__content">
                <div class="stat-card__icon">
                  <svg width="32" height="32" viewBox="0 0 24 24" fill="none">
                    <rect x="3" y="4" width="18" height="18" rx="2" stroke="#ED9121" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                    <line x1="16" y1="2" x2="16" y2="6" stroke="#ED9121" stroke-width="2" stroke-linecap="round"/>
                    <line x1="8" y1="2" x2="8" y2="6" stroke="#ED9121" stroke-width="2" stroke-linecap="round"/>
                    <line x1="3" y1="10" x2="21" y2="10" stroke="#ED9121" stroke-width="2" stroke-linecap="round"/>
                  </svg>
                </div>
                <div class="stat-card__number">10+</div>
                <div class="stat-card__text">лет на рынке</div>
              </div>
            </div>
            
            <div class="stat-card">
              <div class="stat-card__image">
                <img src="@/assets/images/stat-orders.jpg" alt="Заказы">
              </div>
              <div class="stat-card__content">
                <div class="stat-card__icon">
                  <svg width="32" height="32" viewBox="0 0 24 24" fill="none">
                    <path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z" stroke="#ED9121" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                    <polyline points="3.27 6.96 12 12.01 20.73 6.96" stroke="#ED9121" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
                    <line x1="12" y1="22.08" x2="12" y2="12" stroke="#ED9121" stroke-width="2" stroke-linecap="round"/>
                  </svg>
                </div>
                <div class="stat-card__number">7 000</div>
                <div class="stat-card__text">заказов выполняем ежемесячно</div>
              </div>
            </div>
          </div>
        </div>
      </section>
      
      <!-- Миссия -->
      <section class="mission">
        <div class="mission__bg">
          <!-- Изображение с текстом уже внутри Fon.png -->
        </div>
      </section>

      <!-- Ценности -->
      <section class="values">
        <div class="container">
          <h2 class="values__title">НАШИ ЦЕННОСТИ</h2>
          
          <div class="values__grid">
            <div class="value-card">
              <div class="value-card__icon">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none">
                  <path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2Z" stroke="#ED9121" stroke-width="2"/>
                </svg>
              </div>
              <div class="value-card__text">Ответственность</div>
            </div>
            
            <div class="value-card">
              <div class="value-card__icon">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none">
                  <path d="M12 2L2 7L12 12L22 7L12 2Z" stroke="#ED9121" stroke-width="2"/>
                  <path d="M2 17L12 22L22 17" stroke="#ED9121" stroke-width="2"/>
                  <path d="M2 12L12 17L22 12" stroke="#ED9121" stroke-width="2"/>
                </svg>
              </div>
              <div class="value-card__text">
                Строить открытые<br>и честные отношения
              </div>
            </div>
            
            <div class="value-card">
              <div class="value-card__icon">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none">
                  <path d="M12 2L2 7L12 12L22 7L12 2Z" stroke="#ED9121" stroke-width="2"/>
                  <path d="M2 17L12 22L22 17" stroke="#ED9121" stroke-width="2"/>
                  <path d="M2 12L12 17L22 12" stroke="#ED9121" stroke-width="2"/>
                </svg>
              </div>
              <div class="value-card__text">
                Делать больше<br>с меньшими затратами
              </div>
            </div>
            
            <div class="value-card">
              <div class="value-card__icon">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none">
                  <path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20" stroke="#ED9121" stroke-width="2"/>
                  <path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z" stroke="#ED9121" stroke-width="2"/>
                </svg>
              </div>
              <div class="value-card__text">Учиться и развиваться</div>
            </div>
            
            <div class="value-card">
              <div class="value-card__icon">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none">
                  <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2" stroke="#ED9121" stroke-width="2"/>
                  <circle cx="9" cy="7" r="4" stroke="#ED9121" stroke-width="2"/>
                  <path d="M23 21v-2a4 4 0 0 0-3-3.87" stroke="#ED9121" stroke-width="2"/>
                  <path d="M16 3.13a4 4 0 0 1 0 7.75" stroke="#ED9121" stroke-width="2"/>
                </svg>
              </div>
              <div class="value-card__text">
                Создавать<br>позитивную команду
              </div>
            </div>
            
            <div class="value-card">
              <div class="value-card__icon">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none">
                  <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z" stroke="#ED9121" stroke-width="2"/>
                </svg>
              </div>
              <div class="value-card__text">Развивать чуткость</div>
            </div>
            
            <div class="value-card">
              <div class="value-card__icon">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none">
                  <circle cx="12" cy="12" r="10" stroke="#ED9121" stroke-width="2"/>
                  <path d="M8 14s1.5 2 4 2 4-2 4-2" stroke="#ED9121" stroke-width="2"/>
                  <line x1="9" y1="9" x2="9.01" y2="9" stroke="#ED9121" stroke-width="2"/>
                  <line x1="15" y1="9" x2="15.01" y2="9" stroke="#ED9121" stroke-width="2"/>
                </svg>
              </div>
              <div class="value-card__text">
                Не быть слишком<br>серьезным
              </div>
            </div>
            
            <div class="value-card">
              <div class="value-card__icon">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none">
                  <path d="M14 9V5a3 3 0 0 0-3-3l-4 9v11h11.28a2 2 0 0 0 2-1.7l1.38-9a2 2 0 0 0-2-2.3zM7 22H4a2 2 0 0 1-2-2v-7a2 2 0 0 1 2-2h3" stroke="#ED9121" stroke-width="2"/>
                </svg>
              </div>
              <div class="value-card__text">
                Позитивно влиять<br>на дела клиентов
              </div>
            </div>
          </div>
        </div>
      </section>
      
      <!-- Материалы для скачивания -->
      <section class="downloads">
        <div class="container">
          <h2 class="downloads__title">МАТЕРИАЛЫ ДЛЯ СКАЧИВАНИЯ</h2>
          
          <div class="downloads__logos">
            <div class="download-logo download-logo--black">
              <img src="@/assets/images/logo-white.png" alt="Логотип на черном">
            </div>
            <div class="download-logo download-logo--white">
              <img src="@/assets/images/logo-orange.png" alt="Логотип на белом">
            </div>
            <div class="download-logo download-logo--white">
              <img src="@/assets/images/logo-black.png" alt="Логотип черный">
            </div>
            <div class="download-logo download-logo--black">
              <img src="@/assets/images/logo-white-outline.png" alt="Логотип контурный">
            </div>
          </div>
          
          <div class="downloads__list">
            <div class="download-item">
              <span class="download-item__label">Логотип в формате</span>
              <a href="#" class="download-item__link">pdf</a>
            </div>
            <div class="download-item">
              <span class="download-item__label">Логотип в векторных форматах</span>
              <div class="download-item__formats">
                <a href="#" class="download-item__format">ai</a>
                <a href="#" class="download-item__format">cdr</a>
                <a href="#" class="download-item__format">eps</a>
              </div>
            </div>
            <div class="download-item">
              <span class="download-item__label">Логотип в растровых форматах</span>
              <div class="download-item__formats">
                <a href="#" class="download-item__format">png</a>
                <a href="#" class="download-item__format">png</a>
                <a href="#" class="download-item__format">psd</a>
              </div>
            </div>
          </div>
        </div>
      </section>
      
      <!-- Рекомендательные письма -->
      <RecommendationLetters />
      
      <!-- Клиенты -->
      <section class="clients">
        <div class="container">
          <h2 class="clients__title">НАШИ КЛИЕНТЫ</h2>
          <p class="clients__subtitle">
            Наша компания быстро растет и развивается. За время работы мы расширили спектр услуг, 
            приобрели множество постоянных клиентов.
          </p>
          
          <div class="clients__section">
            <h3 class="clients__section-title">Коммерческие</h3>
            <div class="clients__grid">
              <div class="client-logo">
                <img src="@/assets/images/client-cdek.png" alt="СДЭК">
              </div>
              <div class="client-logo">
                <img src="@/assets/images/client-megafon.png" alt="МегаФон">
              </div>
              <div class="client-logo">
                <img src="@/assets/images/client-rostelecom.png" alt="Ростелеком">
              </div>
              <div class="client-logo">
                <img src="@/assets/images/client-hh.png" alt="HeadHunter">
              </div>
              <div class="client-logo">
                <img src="@/assets/images/client-maria.png" alt="Мария">
              </div>
            </div>
          </div>
          
          <div class="clients__section">
            <h3 class="clients__section-title">Государственные</h3>
            <div class="clients__grid">
              <div class="client-logo">
                <img src="@/assets/images/client-moi-documents.png" alt="Мои документы">
              </div>
              <div class="client-logo">
                <img src="@/assets/images/client-fns.png" alt="ФНС">
              </div>
              <div class="client-logo">
                <img src="@/assets/images/client-ministry.png" alt="Министерство">
              </div>
              <div class="client-logo">
                <img src="@/assets/images/client-duma.png" alt="Госдума">
              </div>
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
// Компоненты импортируются автоматически
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.about-page {
  min-height: 100vh;
}

.about-hero {
  padding: 80px 0 0;
  background: $gray-light;
  
  .container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items: center;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 24px;
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 42px;
    color: #000000;
    margin-bottom: 32px;
    line-height: 1.2;
  }
  
  &__text {
    p {
      font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
      font-size: 16px;
      line-height: 1.8;
      color: #333;
      margin-bottom: 20px;
    }
  }
  
  &__image {
    img {
      width: 100%;
      height: auto;
      border-radius: 20px;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
    }
  }
}

.about-stats {
  padding: 80px 0;
  background: $gray-light;
  
  &__grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 40px;
    max-width: 1200px;
    margin: 0 auto;
  }
}

.stat-card {
  background: $white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  transition: all 0.3s ease;
  
  &:hover {
    transform: translateY(-8px);
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15);
  }
  
  &__image {
    width: 100%;
    height: 200px;
    overflow: hidden;
    
    img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.5s ease;
    }
  }
  
  &:hover &__image img {
    transform: scale(1.1);
  }
  
  &__content {
    padding: 32px 24px;
    text-align: center;
  }
  
  &__text {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 14px; /* Уменьшили с 15px */
    color: #666;
    line-height: 1.5;
  }
  
  &__content {
    padding: 24px 20px; /* Уменьшили отступы */
    text-align: center;
  }
  
  &__image {
    width: 100%;
    height: 160px; /* Уменьшили с 200px */
    overflow: hidden;
    
    img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.5s ease;
    }
  }
}

@media (max-width: 1024px) {
  .about-stats__grid {
    grid-template-columns: 1fr;
    gap: 32px;
  }
}

.mission {
  &__bg {
    height: 400px;
    background-image: url('@/assets/images/Fon.png');
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
  }
}

.values {
  padding: 80px 0;
  background: $gray-light;
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 36px;
    text-align: center;
    margin-bottom: 60px;
    color: #000000;
  }
  
  &__grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 40px;
    max-width: 1200px;
    margin: 0 auto;
  }
}

.value-card {
  text-align: center;
  
  &__icon {
    width: 96px;
    height: 96px;
    background: $white;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 20px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  }
  
  &__text {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 15px;
    color: #333;
    line-height: 1.5;
  }
}

.downloads {
  padding: 80px 0;
  background: $white;
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 36px;
    text-align: center;
    margin-bottom: 48px;
    color: #000000;
  }
  
  &__logos {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 24px;
    max-width: 1000px;
    margin: 0 auto 48px;
  }
  
  &__list {
    max-width: 600px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 16px;
  }
}

.download-logo {
  background: $gray-light;
  padding: 40px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  
  img {
    max-width: 100%;
    height: auto;
  }
  
  &--black {
    background: #1A1A1A;
  }
  
  &--white {
    background: $white;
  }
}

.download-item {
  display: flex;
  align-items: center;
  gap: 12px;
  font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
  
  &__label {
    font-size: 16px;
    color: #666;
  }
  
  &__link,
  &__format {
    color: #ED9121;
    text-decoration: underline;
    font-size: 16px;
    
    &:hover {
      color: #c77a1a; /* Тёмно-оранжевый вместо darken() */
    }
  }
  
  &__formats {
    display: flex;
    gap: 8px;
  }
}

.clients {
  padding: 80px 0;
  background: $gray-light;
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 36px;
    text-align: center;
    margin-bottom: 24px;
    color: #000000;
  }
  
  &__subtitle {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    text-align: center;
    color: #666;
    max-width: 800px;
    margin: 0 auto 48px;
    line-height: 1.6;
  }
  
  &__section {
    margin-bottom: 48px;
  }
  
  &__section-title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    font-weight: 600;
    color: #666;
    margin-bottom: 24px;
  }
  
  &__grid {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 40px;
    align-items: center;
  }
}

.client-logo {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100px; /* Фиксированная высота контейнера */
  
  img {
    max-width: 150px; /* Максимальная ширина */
    max-height: 60px; /* Максимальная высота */
    width: auto;
    height: auto;
    object-fit: contain;
    filter: grayscale(100%);
    opacity: 0.6;
    transition: all 0.3s;
    
    &:hover {
      filter: grayscale(0%);
      opacity: 1;
    }
  }
}

@media (max-width: 1024px) {
  .about-hero {
    .container {
      grid-template-columns: 1fr;
    }
  }
  
  .about-stats__grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }
  
  .values__grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .downloads__logos {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .clients__grid {
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
  }
}

@media (max-width: 768px) {
  .about-hero__title {
    font-size: 28px;
  }
  
  .mission__title {
    font-size: 28px;
  }
  
  .values__grid {
    grid-template-columns: 1fr;
  }
  
  .clients__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}
</style>