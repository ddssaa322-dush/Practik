<template>
  <div class="vacancies-page">
    <TheHeader />
    
    <main>
      <!-- Hero секция -->
      <section class="vacancies-hero">
        <div class="container">
          <div class="vacancies-hero__content">
            <h1 class="vacancies-hero__title">
              Компания «Стандарт Экспресс» ведет набор персонала на частичную и полную занятость
            </h1>
            <p class="vacancies-hero__subtitle">
              Для более подробной информации звоните по телефону:
            </p>
            <a href="tel:+79874044157" class="vacancies-hero__phone">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
              </svg>
              +7 (987) 404-41-57
            </a>
          </div>
          
          <div class="vacancies-hero__video">
            <div class="vacancies-hero__video-wrapper">
              <img src="@/assets/images/vacancies/hero-video.jpg" alt="Видео о компании">
              <button class="vacancies-hero__play-btn">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="none">
                  <path d="M5 3l14 9-14 9V3z" fill="white"/>
                </svg>
              </button>
            </div>
          </div>
        </div>
      </section>
      
      <!-- Вакансии -->
      <section class="vacancies-list">
        <div class="container">
          <h2 class="vacancies-list__title">ВАКАНСИИ</h2>
          <p class="vacancies-list__subtitle">Ведём постоянный набор</p>
          
          <div class="vacancies-list__grid">
            <div class="vacancy-card">
              <div class="vacancy-card__image">
                <img src="@/assets/images/vacancies/loaders.jpg" alt="Грузчики">
              </div>
              <div class="vacancy-card__content">
                <h3 class="vacancy-card__title">Грузчики</h3>
                <div class="vacancy-card__section">
                  <h4 class="vacancy-card__section-title">Обязанности:</h4>
                  <ul class="vacancy-card__list">
                    <li>Погрузочно-разгрузочные работы;</li>
                    <li>Погрузка/разгрузка грузовых машин;</li>
                    <li>Складские работы;</li>
                    <li>Работа на строительных объектах;</li>
                    <li>Такелаж;</li>
                    <li>Демонтаж;</li>
                    <li>Подсобные работы.</li>
                  </ul>
                </div>
              </div>
            </div>
            
            <div class="vacancy-card">
              <div class="vacancy-card__image">
                <img src="@/assets/images/vacancies/workers.jpg" alt="Разнорабочие">
              </div>
              <div class="vacancy-card__content">
                <h3 class="vacancy-card__title">Разнорабочие</h3>
                <div class="vacancy-card__section">
                  <h4 class="vacancy-card__section-title">Требования:</h4>
                  <ul class="vacancy-card__list">
                    <li>Пунктуальность;</li>
                    <li>Можно без опыта работы (обучение в процессе);</li>
                    <li>Физическая активность;</li>
                    <li>Вежливость и аккуратность.</li>
                  </ul>
                </div>
              </div>
            </div>
            
            <div class="vacancy-card">
              <div class="vacancy-card__image">
                <img src="@/assets/images/vacancies/riggers.jpg" alt="Такелажники">
              </div>
              <div class="vacancy-card__content">
                <h3 class="vacancy-card__title">Такелажники</h3>
                <div class="vacancy-card__section">
                  <h4 class="vacancy-card__section-title">Условия:</h4>
                  <ul class="vacancy-card__list">
                    <li>Почасовая или посменная оплата;</li>
                    <li>Стабильные выплаты, еженедельно без задержек;</li>
                    <li>Работа разъездного характера в разных районах.</li>
                  </ul>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
      
      <!-- Рекомендательные письма -->
      <RecommendationLetters />
      
      <!-- Bookmark block -->
      <BookmarkBlock />
    </main>
    
    <TheFooter />
  </div>
</template>

<script setup>
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.vacancies-page {
  min-height: 100vh;
}

.vacancies-hero {
  padding: 80px 0;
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
    font-size: 36px;
    color: #000000;
    margin-bottom: 24px;
    line-height: 1.3;
  }
  
  &__subtitle {
    font-size: 16px;
    color: #666;
    margin-bottom: 16px;
  }
  
  &__phone {
    display: inline-flex;
    align-items: center;
    gap: 12px;
    font-size: 20px;
    font-weight: 600;
    color: #000000;
    text-decoration: none;
    transition: color 0.3s;
    
    &:hover {
      color: #ED9121;
    }
    
    svg {
      color: #25D366;
    }
  }
  
  &__video {
    position: relative;
    
    &-wrapper {
      position: relative;
      border-radius: 20px;
      overflow: hidden;
      box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
      
      img {
        width: 100%;
        height: auto;
        display: block;
      }
    }
  }
  
  &__play-btn {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 80px;
    height: 80px;
    border-radius: 50%;
    background: rgba(237, 145, 33, 0.9);
    border: none;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s;
    
    &:hover {
      background: #ED9121;
      transform: translate(-50%, -50%) scale(1.1);
    }
  }
}

.vacancies-list {
  padding: 80px 0;
  background: $white;
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 42px;
    text-align: center;
    margin-bottom: 16px;
    color: #000000;
    letter-spacing: 2px;
  }
  
  &__subtitle {
    text-align: center;
    font-size: 18px;
    color: #666;
    margin-bottom: 60px;
  }
  
  &__grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 32px;
    max-width: 1200px;
    margin: 0 auto;
  }
}

.vacancy-card {
  background: $gray-light;
  border-radius: 20px;
  overflow: hidden;
  transition: all 0.3s ease;
  
  &:hover {
    transform: translateY(-8px);
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.1);
  }
  
  &__image {
    width: 100%;
    height: 240px;
    overflow: hidden;
    
    img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.5s ease;
    }
  }
  
  &:hover &__image img {
    transform: scale(1.05);
  }
  
  &__content {
    padding: 32px;
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 24px;
    color: #000000;
    margin-bottom: 24px;
  }
  
  &__section {
    margin-bottom: 16px;
    
    &:last-child {
      margin-bottom: 0;
    }
  }
  
  &__section-title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 600;
    font-size: 16px;
    color: #333;
    margin-bottom: 12px;
  }
  
  &__list {
    list-style: none;
    padding: 0;
    margin: 0;
    
    li {
      font-size: 15px;
      color: #666;
      line-height: 1.6;
      margin-bottom: 8px;
      padding-left: 20px;
      position: relative;
      
      &::before {
        content: '•';
        position: absolute;
        left: 0;
        color: #ED9121;
        font-weight: 700;
      }
    }
  }
}

@media (max-width: 1024px) {
  .vacancies-hero {
    .container {
      grid-template-columns: 1fr;
    }
  }
  
  .vacancies-list__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .vacancies-hero__title {
    font-size: 28px;
  }
  
  .vacancies-list__title {
    font-size: 32px;
  }
  
  .vacancies-list__grid {
    grid-template-columns: 1fr;
  }
}
</style>