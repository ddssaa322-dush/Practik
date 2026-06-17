<template>
  <div class="article-page">
    <TheHeader />
    
    <main>
      <article class="article">
        <div class="container">
          <NuxtLink to="/news" class="article__back">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
              <path d="M15 18L9 12L15 6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
            Назад к новостям
          </NuxtLink>
          
          <header class="article__header">
            <h1 class="article__title">Как упаковать вещи для переезда?</h1>
            
            <div class="article__meta">
              <span class="article__date">15.03.2023</span>
              <div class="article__rating">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="#ED9121">
                  <path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2Z"/>
                </svg>
                <span>4,9/5</span>
              </div>
            </div>
          </header>
          
          <div class="article__layout">
            <!-- Оглавление -->
            <aside class="article__toc">
              <nav class="toc">
                <a href="#preparation" class="toc__link">Подготовка к упаковке</a>
                <a href="#materials" class="toc__link">Необходимые материалы</a>
                <a href="#clothes" class="toc__link">Упаковка одежды</a>
                <a href="#dishes" class="toc__link">Упаковка посуды</a>
                <a href="#electronics" class="toc__link">Упаковка электроники</a>
                <a href="#furniture" class="toc__link">Упаковка мебели</a>
                <a href="#labeling" class="toc__link">Маркировка коробок</a>
              </nav>
            </aside>
            
            <!-- Основной контент -->
            <div class="article__content">
              <div class="article__image">
                <img src="/images/news/family-moving.jpg" alt="Упаковка вещей для переезда">
              </div>
              
              <p class="article__lead">
                Переезд — это всегда стресс, но правильная упаковка вещей может значительно снизить нагрузку и сохранить ваше имущество в целости. В этой статье мы расскажем, как грамотно упаковать различные категории вещей для безопасной транспортировки.
              </p>
              
              <p>
                Качественная упаковка — залог успешного переезда. Неправильно упакованные вещи могут повредиться при транспортировке, что приведёт к дополнительным расходам и испорченному настроению. Следуя нашим рекомендациям, вы сможете сохранить все ваши вещи в идеальном состоянии.
              </p>
              
              <h2 id="preparation">Подготовка к упаковке</h2>
              
              <p>
                Перед началом упаковки необходимо провести тщательную подготовку. Это поможет организовать процесс и сделать его более эффективным.
              </p>
              
              <h3>Основные этапы подготовки:</h3>
              <ul>
                <li>Составьте план упаковки — начните с вещей, которые используются реже всего</li>
                <li>Проведите ревизию — избавьтесь от ненужных вещей, которые не стоит перевозить</li>
                <li>Подготовьте все необходимые упаковочные материалы заранее</li>
                <li>Выделите отдельное помещение для упаковки, чтобы не загромождать жилые комнаты</li>
                <li>Начинайте упаковку минимум за 2-3 недели до переезда</li>
              </ul>
              
              <div class="article__tip">
                <strong>💡 Совет:</strong> Упаковывайте вещи по комнатам — это значительно упростит процесс распаковки на новом месте.
              </div>
              
              <h2 id="materials">Необходимые материалы</h2>
              
              <p>
                Для качественной упаковки вам понадобятся различные материалы. Лучше приобрести их с запасом, чем столкнуться с нехваткой в процессе.
              </p>
              
              <h3>Базовый набор упаковочных материалов:</h3>
              <ul>
                <li><strong>Картонные коробки</strong> разных размеров — для книг, одежды, посуды</li>
                <li><strong>Пузырчатая плёнка</strong> — для хрупких предметов и электроники</li>
                <li><strong>Стретч-плёнка</strong> — для фиксации предметов и защиты от пыли</li>
                <li><strong>Упаковочная бумага</strong> — для обёртывания посуды и декора</li>
                <li><strong>Скотч</strong> — широкий и узкий для запечатывания коробок</li>
                <li><strong>Маркеры</strong> — для подписывания коробок</li>
                <li><strong>Мешки для мусора</strong> — для мягких вещей и текстиля</li>
                <li><strong>Верёвки и ремни</strong> — для фиксации крупногабаритных предметов</li>
              </ul>
              
              <div class="article__image article__image--secondary">
                <img src="/images/news/warehouse.jpg" alt="Упаковочные материалы">
              </div>
              
              <h2 id="clothes">Упаковка одежды</h2>
              
              <p>
                Одежда — одна из самых простых категорий вещей для упаковки, но и здесь есть свои нюансы.
              </p>
              
              <h3>Способы упаковки одежды:</h3>
              <ol>
                <li><strong>Чемоданы и дорожные сумки</strong> — идеальный вариант для одежды на плечиках. Можно перевозить прямо в них, не снимая с вешалок.</li>
                <li><strong>Вакуумные пакеты</strong> — отлично подходят для объёмных вещей: курток, одеял, подушек. Экономят до 70% места.</li>
                <li><strong>Картонные коробки</strong> — для сложенной одежды. Складывайте вещи плотно, чтобы они не мялись.</li>
                <li><strong>Мешки</strong> — для несезонной одежды, которую не нужно сохранять в идеальном состоянии.</li>
              </ol>
              
              <p>
                Не забудьте оставить отдельную коробку с вещами первой необходимости — то, что понадобится вам в первый день на новом месте: смена одежды, toiletries, документы.
              </p>
              
              <h2 id="dishes">Упаковка посуды</h2>
              
              <p>
                Посуда требует особого внимания при упаковке, так как является одной из самых хрупких категорий вещей.
              </p>
              
              <h3>Правила упаковки посуды:</h3>
              <ul>
                <li>Каждый предмет оборачивайте в упаковочную бумагу или пузырчатую плёнку</li>
                <li>Тарелки упаковывайте вертикально, а не стопкой — так они меньше подвержены сколам</li>
                <li>Чашки и стаканы оборачивайте индивидуально и помещайте в коробки с наполнителем</li>
                <li>Хрупкие предметы (бокалы, вазы) оборачивайте в несколько слоёв пузырчатой плёнки</li>
                <li>Не оставляйте пустот в коробках — заполняйте их бумагой или мягкими вещами</li>
                <li>Подписывайте коробки как "Хрупкое" и указывайте верхнюю сторону</li>
              </ul>
              
              <div class="article__warning">
                <strong>⚠️ Важно:</strong> Никогда не используйте газеты для упаковки посуды — типографская краска может испачкать предметы.
              </div>
              
              <h2 id="electronics">Упаковка электроники</h2>
              
              <p>
                Электроника требует бережного обращения и специальной упаковки для защиты от повреждений и статического электричества.
              </p>
              
              <h3>Рекомендации по упаковке электроники:</h3>
              <ol>
                <li><strong>Телевизоры и мониторы</strong> — лучше всего перевозить в оригинальной упаковке. Если её нет, используйте специальные чехлы или оберните в несколько слоёв пузырчатой плёнки и поместите в коробку с мягкими вставками по углам.</li>
                <li><strong>Компьютеры</strong> — извлеките все диски и флешки, зафиксируйте внутренние компоненты. Упакуйте в антистатические пакеты и оберните пузырчатой плёнкой.</li>
                <li><strong>Мелкая электроника</strong> — фотоаппараты, планшеты, игровые приставки упаковывайте в оригинальные коробки или в коробки с мягким наполнителем.</li>
                <li><strong>Кабели и аксессуары</strong> — соберите в отдельные пакеты, подпишите и упакуйте вместе с соответствующим устройством.</li>
              </ol>
              
              <h2 id="furniture">Упаковка мебели</h2>
              
              <p>
                Мебель — самая крупногабаритная категория вещей, требующая особого подхода к упаковке.
              </p>
              
              <h3>Способы упаковки мебели:</h3>
              <ul>
                <li><strong>Мягкая мебель</strong> — оберните стретч-плёнкой для защиты от пыли и влаги. Углы и выступающие части дополнительно защитите картоном или пузырчатой плёнкой.</li>
                <li><strong>Шкафы и комоды</strong> — извлеките все содержимое, зафиксируйте дверцы и ящики скотчем или верёвками. Оберните стретч-плёнкой.</li>
                <li><strong>Столы</strong> — снимите ножки если возможно, оберните столешницу картоном и стретч-плёнкой. Ножки упакуйте отдельно.</li>
                <li><strong>Зеркала и картины</strong> — используйте специальные коробки для зеркал или создайте защитный сэндвич из картона. Обязательно пометьте как "Хрупкое".</li>
              </ul>
              
              <div class="article__tip">
                <strong>💡 Совет профессионала:</strong> Для перевозки ценной или антикварной мебели лучше обратиться к профессиональным грузчикам, которые имеют опыт и специальное оборудование.
              </div>
              
              <h2 id="labeling">Маркировка коробок</h2>
              
              <p>
                Правильная маркировка коробок значительно упрощает процесс распаковки и помогает быстро найти нужные вещи.
              </p>
              
              <h3>Правила маркировки:</h3>
              <ol>
                <li><strong>Указывайте комнату</strong> — в какую комнату должна быть доставлена коробка (кухня, спальня, гостиная)</li>
                <li><strong>Описывайте содержимое</strong> — краткое описание того, что внутри (посуда, книги, зимняя одежда)</li>
                <li><strong>Отмечайте хрупкое</strong> — крупно и ярко помечайте коробки с хрупкими вещами</li>
                <li><strong>Указывайте верх</strong> — стрелками показывайте, какой стороной должна стоять коробка</li>
                <li><strong>Нумеруйте коробки</strong> — это поможет контролировать количество и ничего не потерять</li>
                <li><strong>Составьте опись</strong> — список всех коробок с их содержимым для быстрого поиска</li>
              </ol>
              
              <div class="article__image article__image--secondary">
                <img src="/images/news/workers-team.jpg" alt="Профессиональная упаковка">
              </div>
              
              <h3>Примеры маркировки:</h3>
              <ul>
                <li>"Кухня — Посуда (хрупкое) — верх"</li>
                <li>"Спальня — Зимняя одежда"</li>
                <li>"Гостиная — Книги — тяжёлое"</li>
                <li>"Ванная — toiletries — открыть первой"</li>
              </ul>
              
              <p>
                Правильная упаковка — это инвестиция в спокойствие вашего переезда. Потратив время на качественную упаковку, вы сохраните свои вещи и нервы.
              </p>
              
              <div class="article__tip">
                <strong>💡 Итоговый совет:</strong> Если вы не уверены в своих силах или у вас много ценных вещей, доверьте упаковку профессионалам. Компания "Стандарт Экспресс" предоставляет услуги по качественной упаковке и перевозке вещей любой сложности.
              </div>
            </div>
          </div>
        </div>
      </article>
      
      <!-- Другие статьи -->
      <section class="related-articles">
        <div class="container">
          <h2 class="related-articles__title">ДРУГИЕ СТАТЬИ</h2>
          
          <div class="related-articles__grid">
            <article v-for="article in relatedArticles" :key="article.id" class="news-card">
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
                  <button class="news-card__btn">Читать далее</button>
                </div>
              </NuxtLink>
            </article>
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
const relatedArticles = [
  {
    id: 1,
    title: 'Как перевозить холодильник?',
    excerpt: 'Холодильник является крупногабаритной бытовой техникой, и его перевозка должна осуществляться по особенным правилам.',
    date: '01.03.2023',
    rating: '4,8/5',
    image: '/images/news/truck-loading.jpg',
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
    image: '/images/news/warehouse.jpg',
    link: '/news/how-to-move-refrigerator'
  },
  {
    id: 4,
    title: 'Как перевозить холодильник?',
    excerpt: 'Холодильник является крупногабаритной бытовой техникой, и его перевозка должна осуществляться по особенным правилам.',
    date: '01.03.2023',
    rating: '4,8/5',
    image: '/images/news/workers-team.jpg',
    link: '/news/how-to-move-refrigerator'
  }
]
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.article-page {
  min-height: 100vh;
  background: $gray-light;
}

.article {
  padding: 60px 0;
  
  &__back {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    color: #666;
    text-decoration: none;
    margin-bottom: 24px;
    transition: color 0.3s;
    font-size: 15px;
    
    &:hover {
      color: #ED9121;
    }
  }
  
  &__header {
    margin-bottom: 40px;
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 42px;
    color: #000000;
    margin-bottom: 24px;
    line-height: 1.3;
  }
  
  &__meta {
    display: flex;
    align-items: center;
    gap: 24px;
    margin-bottom: 32px;
  }
  
  &__date {
    font-size: 16px;
    color: #999;
  }
  
  &__rating {
    display: flex;
    align-items: center;
    gap: 4px;
    font-size: 16px;
    font-weight: 600;
    color: #ED9121;
  }
  
  &__layout {
    display: grid;
    grid-template-columns: 280px 1fr;
    gap: 40px;
    align-items: start;
  }
  
  &__toc {
    position: sticky;
    top: 100px;
    background: $white;
    padding: 24px;
    border-radius: 16px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  }
  
  &__image {
    width: 100%;
    height: 500px;
    margin-bottom: 40px;
    border-radius: 20px;
    overflow: hidden;
    
    img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
    
    &--secondary {
      height: 400px;
      margin: 40px 0;
    }
  }
  
  &__content {
    p {
      font-size: 18px;
      line-height: 1.8;
      color: #333;
      margin-bottom: 24px;
    }
    
    h2 {
      font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
      font-weight: 700;
      font-size: 32px;
      color: #000000;
      margin: 40px 0 24px;
      scroll-margin-top: 100px;
    }
    
    h3 {
      font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
      font-weight: 600;
      font-size: 22px;
      color: #000000;
      margin: 32px 0 16px;
    }
    
    ul, ol {
      padding-left: 24px;
      margin-bottom: 24px;
      
      li {
        font-size: 18px;
        line-height: 1.8;
        color: #333;
        margin-bottom: 12px;
      }
    }
    
    strong {
      font-weight: 600;
    }
    
    a {
      color: #ED9121;
      text-decoration: underline;
      transition: color 0.3s;
      
      &:hover {
        color: #c77a1a;
      }
    }
  }
  
  &__lead {
    font-size: 20px;
    line-height: 1.8;
    color: #444;
    font-weight: 500;
    margin-bottom: 32px !important;
  }
  
  &__tip {
    background: #FFF8F0;
    border-left: 4px solid #ED9121;
    padding: 24px;
    border-radius: 8px;
    margin: 32px 0;
    
    strong {
      color: #ED9121;
      font-size: 18px;
      display: block;
      margin-bottom: 12px;
    }
    
    p {
      margin-bottom: 0 !important;
    }
  }
  
  &__warning {
    background: #FFF5F5;
    border-left: 4px solid #DC3545;
    padding: 24px;
    border-radius: 8px;
    margin: 32px 0;
    
    strong {
      color: #DC3545;
      font-size: 18px;
      display: block;
      margin-bottom: 12px;
    }
    
    p {
      margin-bottom: 0 !important;
    }
  }
}

.toc {
  &__link {
    display: block;
    padding: 12px 0;
    color: #666;
    text-decoration: none;
    font-size: 15px;
    line-height: 1.5;
    border-bottom: 1px solid #E0E0E0;
    transition: all 0.3s;
    
    &:last-child {
      border-bottom: none;
    }
    
    &:hover {
      color: #ED9121;
      padding-left: 8px;
    }
    
    &.active {
      color: #ED9121;
      font-weight: 600;
    }
  }
}

.related-articles {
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
  
  &__grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 32px;
  }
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
    cursor: pointer;
    transition: all 0.3s;
    
    &:hover {
      background: #ED9121;
      color: $white;
    }
  }
}

@media (max-width: 1200px) {
  .article__layout {
    grid-template-columns: 1fr;
  }
  
  .article__toc {
    position: static;
    margin-bottom: 32px;
  }
  
  .related-articles__grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 768px) {
  .article {
    &__title {
      font-size: 28px;
    }
    
    &__image {
      height: 300px;
      
      &--secondary {
        height: 250px;
      }
    }
    
    &__content {
      p, ul, ol li {
        font-size: 16px;
      }
      
      h2 {
        font-size: 24px;
      }
      
      h3 {
        font-size: 18px;
      }
    }
  }
  
  .related-articles__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .related-articles__grid {
    grid-template-columns: 1fr;
  }
}
</style>