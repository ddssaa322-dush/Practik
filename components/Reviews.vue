<template>
  <section class="reviews">
    <div class="container">
      <h2 class="reviews__title">ОТЗЫВЫ</h2>
      
      <p class="reviews__description">
        Грузчики от компании с опытом работы в Москве с 2013 года. Для нас ценно, что за это время
        у нас сформировалась большая база постоянных клиентов, рекомендующих нас другим.
      </p>
      
      <div class="reviews__rating">
        <svg class="reviews__star" width="20" height="20" viewBox="0 0 24 24" fill="#ED9121">
          <path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2Z"/>
        </svg>
        <span>338 оценок средняя <strong>4,37</strong> из 5</span>
      </div>
      
      <!-- Вкладки -->
      <div class="reviews__tabs">
        <button 
          v-for="tab in tabs" 
          :key="tab.id"
          :class="['reviews__tab', { 'reviews__tab--active': activeTab === tab.id }]"
          @click="activeTab = tab.id"
        >
          {{ tab.name }}
        </button>
      </div>
      
      <!-- Карусель отзывов -->
      <div class="reviews__slider">
        <div 
          class="reviews__track"
          :style="{ transform: `translateX(-${currentSlide * 33.333}%)` }"
        >
          <div 
            v-for="(review, index) in reviews" 
            :key="index"
            class="reviews__slide"
          >
            <div class="reviews__card">
              <img :src="review.thumbnail" :alt="review.author" class="reviews__thumbnail">
              <button class="reviews__play" @click="playReview(review)">
                <svg width="32" height="32" viewBox="0 0 24 24" fill="white">
                  <path d="M8 5v14l11-7z"/>
                </svg>
              </button>
            </div>
          </div>
        </div>
      </div>
      
      <!-- Кнопки навигации -->
      <div class="reviews__controls">
        <button class="reviews__btn" @click="prevSlide">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
            <path d="M15 18L9 12L15 6" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
        <button class="reviews__btn" @click="nextSlide">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
            <path d="M9 18L15 12L9 6" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

import review1 from '~/assets/images/review-1.png'
import review2 from '~/assets/images/review-2.png'
import review3 from '~/assets/images/review-3.png'

const tabs = [
  { id: 'video', name: 'Видео отзывы' },
  { id: 'audio', name: 'Аудио отзывы' },
  { id: 'internet', name: 'Отзывы из интернета' },
  { id: 'tenchat', name: 'Отзывы из TenChat' },
  { id: 'your', name: 'Ваши отзывы' }
]

const activeTab = ref('video')

const reviews = [
  { id: 1, thumbnail: review1, author: 'Отзыв 1' },
  { id: 2, thumbnail: review2, author: 'Отзыв 2' },
  { id: 3, thumbnail: review3, author: 'Отзыв 3' }
]

const currentSlide = ref(0)

const nextSlide = () => {
  if (currentSlide.value < reviews.length - 3) {
    currentSlide.value++
  } else {
    currentSlide.value = 0
  }
}

const prevSlide = () => {
  if (currentSlide.value > 0) {
    currentSlide.value--
  } else {
    currentSlide.value = reviews.length - 3
  }
}

const playReview = (review) => {
  console.log('Play review:', review.author)
}
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.reviews {
  background: #1A1A1A;
  color: $white;
  padding: 80px 0 60px;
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
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 42px;
    text-align: center;
    margin-bottom: 24px;
    color: $white;
    position: relative;
    z-index: 1;
  }
  
  &__description {
    text-align: center;
    max-width: 700px;
    margin: 0 auto 24px;
    font-size: 16px;
    line-height: 1.6;
    opacity: 0.9;
    position: relative;
    z-index: 1;
  }
  
  &__rating {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    margin-bottom: 32px;
    font-size: 16px;
    position: relative;
    z-index: 1;
    
    strong {
      font-weight: 700;
    }
  }
  
  &__star {
    flex-shrink: 0;
  }
  
  &__tabs {
    display: flex;
    justify-content: center;
    gap: 32px;
    margin-bottom: 48px;
    flex-wrap: wrap;
    position: relative;
    z-index: 1;
  }
  
  &__tab {
    background: none;
    border: none;
    color: rgba(255, 255, 255, 0.7);
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    font-weight: 500;
    padding: 8px 4px;
    cursor: pointer;
    transition: all 0.3s;
    border-bottom: 2px dashed transparent;
    
    &:hover {
      color: $white;
    }
    
    &--active {
      color: #ED9121;
      border-bottom-color: #ED9121;
      font-weight: 600;
    }
  }
  
  &__slider {
    overflow: hidden;
    margin: 0 -16px;
    position: relative;
    z-index: 1;
  }
  
  &__track {
    display: flex;
    transition: transform 0.5s ease;
  }
  
  &__slide {
    flex: 0 0 33.333%;
    padding: 0 16px;
    box-sizing: border-box;
    
    @media (max-width: 768px) {
      flex: 0 0 100%;
    }
  }
  
  &__card {
    position: relative;
    border-radius: 16px;
    overflow: hidden;
    aspect-ratio: 16/9;
  }
  
  &__thumbnail {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
  }
  
  &__play {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 72px;
    height: 72px;
    background: rgba(237, 145, 33, 0.9);
    border: none;
    border-radius: 50%;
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
  
  &__controls {
    display: flex;
    justify-content: center;
    gap: 16px;
    margin-top: 40px;
    position: relative;
    z-index: 1;
  }
  
  &__btn {
    width: 48px;
    height: 48px;
    border-radius: 50%;
    background: transparent;
    border: 2px solid rgba(255, 255, 255, 0.3);
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s;
    
    &:hover {
      border-color: $white;
      background: rgba(255, 255, 255, 0.1);
    }
  }
}
</style>