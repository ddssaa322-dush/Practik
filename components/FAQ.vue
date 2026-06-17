<template>
  <section class="faq">
    <div class="container">
      <h2 class="faq__title">ЧАСТО ЗАДАВАЕМЫЕ ВОПРОСЫ</h2>
      
      <div class="faq__list">
        <div 
          v-for="(item, index) in visibleItems" 
          :key="index"
          class="faq-item"
          :class="{ 'faq-item--open': openIndex === index }"
        >
          <button class="faq-item__question" @click="toggleItem(index)">
            <span>{{ item.question }}</span>
            <span class="faq-item__icon">
              {{ openIndex === index ? '−' : '+' }}
            </span>
          </button>
          <transition name="fade">
            <div v-if="openIndex === index" class="faq-item__answer">
              {{ item.answer }}
            </div>
          </transition>
        </div>
      </div>
      
      <button 
        v-if="faqItems.length > visibleCount"
        class="faq__show-all"
        @click="showAll"
      >
        {{ showAllItems ? 'Свернуть' : 'Показать все' }}
      </button>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const openIndex = ref(0)
const showAllItems = ref(false)
const visibleCount = 4

const faqItems = [
  {
    question: 'Как узнать стоимость погрузочно-разгрузочных работ?',
    answer: 'В онлайн-калькуляторе на нашем сайте вы можете ввести данные для предварительного расчета стоимости заказа услуги «Грузчики». Также вы можете позвонить нам по телефону 8 (800) 700-51-53 и получить консультацию оператора.'
  },
  {
    question: 'Какие люди у Вас работают?',
    answer: 'У нас работают профессиональные грузчики с опытом работы от 3 лет. Все сотрудники проходят инструктаж по технике безопасности и владеют профессиональным инструментом. Рабочие пунктуальные и ответственно подходят к выполнению заказов.'
  },
  {
    question: 'Вы работаете по безналичному расчету?',
    answer: 'Да, мы работаем как с наличными, так и с безналичным расчетом. Для юридических лиц предоставляем полный пакет документов.'
  },
  {
    question: 'Вы работаете с НДС?',
    answer: 'Да, мы предоставляем услуги как с НДС, так и без НДС. При оформлении заказа уточните необходимый формат работы.'
  },
  {
    question: 'Как оплачивается заказ?',
    answer: 'Оплата производится после выполнения работ. Вы можете оплатить наличными, банковской картой или по безналичному расчету.'
  },
  {
    question: 'У вас есть свой типовой договор?',
    answer: 'Да, у нас есть типовой договор, который мы предоставляем клиентам. Для юридических лиц готовим индивидуальный договор под ваши задачи.'
  },
  {
    question: 'Вы несете материальную ответственность?',
    answer: 'Да, мы несем полную материальную ответственность за сохранность вашего имущества во время выполнения работ.'
  }
]

const visibleItems = computed(() => {
  if (showAllItems.value) {
    return faqItems
  }
  return faqItems.slice(0, visibleCount)
})

const toggleItem = (index) => {
  openIndex.value = openIndex.value === index ? -1 : index
}

const showAll = () => {
  showAllItems.value = !showAllItems.value
}
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.faq {
  background: $gray-light;
  padding: 80px 0;
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 36px;
    text-align: center;
    margin-bottom: 48px;
    color: #000000;
    letter-spacing: 1px;
  }
  
  &__list {
    max-width: 900px;
    margin: 0 auto 32px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  
  &__show-all {
    display: block;
    margin: 0 auto;
    padding: 12px 32px;
    background: transparent;
    border: 2px solid #ED9121;
    border-radius: 100px;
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

.faq-item {
  background: $white;
  border-radius: 16px;
  overflow: hidden;
  transition: all 0.3s;
  
  &--open {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  }
  
  &__question {
    width: 100%;
    padding: 24px 28px;
    background: none;
    border: none;
    display: flex;
    justify-content: space-between;
    align-items: center;
    cursor: pointer;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    font-weight: 600;
    color: #000000;
    text-align: left;
    transition: all 0.3s;
    
    &:hover {
      color: #ED9121;
    }
  }
  
  &__icon {
    font-size: 24px;
    font-weight: 300;
    color: #666;
    flex-shrink: 0;
    margin-left: 16px;
  }
  
  &__answer {
    padding: 0 28px 24px;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 15px;
    line-height: 1.6;
    color: #333;
  }
}

.fade-enter-active,
.fade-leave-active {
  transition: all 0.3s ease;
}

.fade-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}

.fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

@media (max-width: 768px) {
  .faq {
    &__title {
      font-size: 24px;
    }
    
    &__list {
      gap: 8px;
    }
  }
  
  .faq-item {
    &__question {
      padding: 18px 20px;
      font-size: 14px;
    }
    
    &__answer {
      padding: 0 20px 18px;
      font-size: 14px;
    }
  }
}
</style>