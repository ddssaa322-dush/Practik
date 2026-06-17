<template>
  <div class="news-page">
    <TheHeader />
    
    <main>
      <section class="news-section">
        <div class="container">
          <h1 class="news-section__title">Блог</h1>
          
          <div class="news-list__grid">
            <article 
              v-for="article in articles" 
              :key="article.id"
              class="news-card"
            >
              <NuxtLink :to="article.link" class="news-card__link">
                <div class="news-card__image">
                  <img :src="article.image" :alt="article.title">
                </div>
                <div class="news-card__content">
                  <div class="news-card__meta">
                    <span class="news-card__date">{{ article.date }}</span>
                    <div class="news-card__rating">
                      <svg width="16" height="16" viewBox="0 0 24 24" fill="#ED9121">
                        <path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2Z"/>
                      </svg>
                      <span>{{ article.rating }}</span>
                    </div>
                  </div>
                  <h3 class="news-card__title">{{ article.title }}</h3>
                  <p class="news-card__excerpt">{{ article.excerpt }}</p>
                  <NuxtLink :to="article.link" class="news-card__btn">
                    Читать далее
                  </NuxtLink>
                </div>
              </NuxtLink>
            </article>
          </div>
          
          <!-- Пагинация -->
          <div class="pagination">
            <button class="pagination__btn pagination__btn--prev">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
                <path d="M15 18L9 12L15 6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </button>
            
            <button class="pagination__btn pagination__btn--active">1</button>
            <button class="pagination__btn">2</button>
            <button class="pagination__btn">3</button>
            <button class="pagination__btn">4</button>
            <button class="pagination__btn">5</button>
            <span class="pagination__dots">...</span>
            <button class="pagination__btn">15</button>
            
            <button class="pagination__btn pagination__btn--next">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
                <path d="M9 18L15 12L9 6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </button>
          </div>
        </div>
      </section>
      
      <CallBackForm />
      <BookmarkBlock />
    </main>
    
    <TheFooter />
  </div>
</template>

<script setup>
const articles = [
  {
    id: 1,
    title: 'Как перевозить холодильник?',
    excerpt: 'Холодильник является крупногабаритной бытовой техникой, и его перевозка должна осуществляться по особенным правилам.',
    date: '01.03.2023',
    rating: '4,8/5',
    image: '/images/news/warehouse.jpg',
    link: '/news/how-to-move-refrigerator'
  },
  {
    id: 2,
    title: 'Как упаковать вещи для переезда?',
    excerpt: 'Правильная упаковка вещей — залог успешного переезда. Узнайте, как грамотно упаковать различные категории вещей.',
    date: '15.03.2023',
    rating: '4,9/5',
    image: '/images/news/family-moving.jpg',
    link: '/news/how-to-pack-things'
  },
  {
    id: 3,
    title: 'Как перевозить холодильник?',
    excerpt: 'Холодильник является крупногабаритной бытовой техникой, и его перевозка должна осуществляться по особенным правилам.',
    date: '01.03.2023',
    rating: '4,8/5',
    image: '/images/news/truck-loading.jpg',
    link: '/news/how-to-move-refrigerator'
  },
  {
    id: 4,
    title: 'Как упаковать вещи для переезда?',
    excerpt: 'Правильная упаковка вещей — залог успешного переезда. Узнайте, как грамотно упаковать различные категории вещей.',
    date: '15.03.2023',
    rating: '4,9/5',
    image: '/images/news/workers-team.jpg',
    link: '/news/how-to-pack-things'
  },
  {
    id: 5,
    title: 'Как перевозить холодильник?',
    excerpt: 'Холодильник является крупногабаритной бытовой техникой, и его перевозка должна осуществляться по особенным правилам.',
    date: '01.03.2023',
    rating: '4,8/5',
    image: '/images/news/warehouse.jpg',
    link: '/news/how-to-move-refrigerator'
  },
  {
    id: 6,
    title: 'Как упаковать вещи для переезда?',
    excerpt: 'Правильная упаковка вещей — залог успешного переезда. Узнайте, как грамотно упаковать различные категории вещей.',
    date: '15.03.2023',
    rating: '4,9/5',
    image: '/images/news/family-moving.jpg',
    link: '/news/how-to-pack-things'
  },
  {
    id: 7,
    title: 'Как перевозить холодильник?',
    excerpt: 'Холодильник является крупногабаритной бытовой техникой, и его перевозка должна осуществляться по особенным правилам.',
    date: '01.03.2023',
    rating: '4,8/5',
    image: '/images/news/truck-loading.jpg',
    link: '/news/how-to-move-refrigerator'
  },
  {
    id: 8,
    title: 'Как упаковать вещи для переезда?',
    excerpt: 'Правильная упаковка вещей — залог успешного переезда. Узнайте, как грамотно упаковать различные категории вещей.',
    date: '15.03.2023',
    rating: '4,9/5',
    image: '/images/news/workers-team.jpg',
    link: '/news/how-to-pack-things'
  }
]
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.news-page {
  min-height: 100vh;
}

.news-section {
  padding: 80px 0;
  background: $gray-light;
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 48px;
    color: #000000;
    text-align: center;
    margin-bottom: 60px;
  }
}

.news-list__grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 32px;
  margin-bottom: 60px;
}

.news-card {
  background: $white;
  border-radius: 16px;
  overflow: hidden;
  transition: all 0.3s ease;
  
  &:hover {
    transform: translateY(-8px);
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.1);
  }
  
  &__link {
    display: block;
    text-decoration: none;
    color: inherit;
  }
  
  &__image {
    width: 100%;
    height: 240px;
    overflow: hidden;
    background: #f5f5f5;
    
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
    padding: 24px;
  }
  
  &__meta {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
  }
  
  &__date {
    font-size: 14px;
    color: #999;
  }
  
  &__rating {
    display: flex;
    align-items: center;
    gap: 4px;
    font-size: 14px;
    font-weight: 600;
    color: #ED9121;
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 18px;
    color: #000000;
    margin-bottom: 12px;
    line-height: 1.4;
  }
  
  &__excerpt {
    font-size: 14px;
    color: #666;
    line-height: 1.6;
    margin-bottom: 20px;
  }
  
  &__btn {
    display: inline-block;
    padding: 12px 28px;
    border: 2px solid #ED9121;
    border-radius: 100px;
    background: transparent;
    color: #ED9121;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 14px;
    font-weight: 600;
    text-decoration: none;
    transition: all 0.3s;
    
    &:hover {
      background: #ED9121;
      color: $white;
    }
  }
}

.pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
  
  &__btn {
    width: 40px;
    height: 40px;
    border: 2px solid #E0E0E0;
    border-radius: 50%;
    background: $white;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 14px;
    font-weight: 600;
    color: #666;
    transition: all 0.3s;
    
    &:hover {
      border-color: #ED9121;
      color: #ED9121;
    }
    
    &--active {
      background: #ED9121;
      border-color: #ED9121;
      color: $white;
    }
    
    &--prev,
    &--next {
      width: auto;
      padding: 0 16px;
      
      svg {
        transition: transform 0.3s;
      }
      
      &:hover svg {
        transform: translateX(4px);
      }
    }
    
    &--prev:hover svg {
      transform: translateX(-4px);
    }
  }
  
  &__dots {
    color: #999;
    padding: 0 8px;
  }
}

@media (max-width: 1200px) {
  .news-list__grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 768px) {
  .news-list__grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .news-section__title {
    font-size: 32px;
  }
}

@media (max-width: 480px) {
  .news-list__grid {
    grid-template-columns: 1fr;
  }
}
</style>