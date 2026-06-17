<template>
  <section class="seo-text">
    <div class="container">
      <h2 class="seo-text__title">УСЛУГИ ГРУЗЧИКОВ В МОСКВЕ</h2>
      
      <div class="seo-text__content">
        <p class="seo-text__paragraph">
          Независимо от того, грузоперевозка каких грузов и на какое расстояние вам требуется, вы всегда можете рассчитывать на нашу помощь. Перевозим мебель, сейфы, торговое оборудование, банкоматы и т.д. Выезжаем в любую точку области, просто сообщите свой адрес. Время подачи машины лучше согласовать заранее с нашим оператором. Выберите дату, час и оставьте заявку по телефону или напишите обращение. Наши грузчики выполняют широкий спектр услуг – разбирают и упаковывают мебель и технику, выполняют снос и вынос на этаж, могут помочь разобрать склад. Перенесут тяжелую мебель или оборудование. Звоните, предоставим профессионалов под любые задачи. Сотрудники нашей фирмы проходят инструктаж и владеют проф. инструментом. Рабочие пунктуальные, к выполнению заказов подходят ответственно. Если сомневаетесь с выбором машины и количестве грузчиков - обратитесь к нам за консультацией. Если вы представляете юридическое лицо - расскажите нам о вашей задаче и мы вышлем вам свое коммерческое предложение. Кроме того, грузчики в Москве проводят погрузочно-разгрузочные работы с соблюдением техники безопасности и несут ответственность за сохранность и целостность вещей. После переезда по вашему желанию сделаем уборку на старом месте, соберем мебель на новом. Бригады наших грузчиков оснащены необходимыми аксессуарами и инвентарем для качественного выполнения своей работы. Поэтому, если вам нужны опытные, профессиональные грузчики, услуги которых стоят недорого, приглашаем к сотрудничеству с нашей компанией. Сделать заказ на помощь такелажника или грузчиков для перевозки личных вещей вы можете как предварительно, так и срочно. Мы найдем взаимовыгодное и удобное для всех решение. Оказываем услуги частным лицам и компаниям, помогаем избавиться от любых хлопот, связанных с организацией переезда и перевозкой грузов. Наши «минимальные цены вас приятно удивят. Предлагаем различные способы оплаты - карта, наличные, по безналу.
        </p>
        
        <button 
          class="seo-text__toggle"
          @click="showMore = !showMore"
        >
          <svg 
            width="24" 
            height="24" 
            viewBox="0 0 24 24" 
            fill="none"
            :class="{ 'seo-text__toggle--rotated': showMore }"
          >
            <path d="M6 9L12 15L18 9" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </button>
        
        <transition name="expand">
          <div v-if="showMore" class="seo-text__more">
            <p class="seo-text__paragraph">
              Заказать услугу «Грузчики» Вы можете круглосуточно по всей территории Москвы и Московской области: Балашиха, Бронницы, Видное, Волоколамск, Воскресенск, Дзержинский, Дмитров, Долгопрудный, Домодедово, Дубна, Егорьевск, Жуковский, Зарайск, Истра, Кашира, Клин, Коломна, Королёв, Котельники, Красногорск, Лобня, Лосино-Петровский, Лотошино, Луховицы, Лыткарино, Люберцы, Можайск, Мытищи, Наро-Фоминск, Ногинск, Одинцово, Орехово-Зуево, Павловский Посад, Подольск, Пушкино, Раменское, Реутов, Руза, Сергиев Посад, Серебряные Пруды, Серпухов, Солнечногорск, Ступино, Талдом, Фрязино, Химки, Черноголовка, Чехов, Шатура, Шаховская, Щёлково, Электросталь, Боброво, Бутово, Горки Ленинские, Дрожжино, Лопатино, Измайлово, Новодрожжино, Сычёво, Осташёво, Белоозёрский, Яхрома,
            </p>
            
            <button 
              class="seo-text__toggle"
              @click="showMore = false"
            >
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                <path d="M6 9L12 15L18 9" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </button>
          </div>
        </transition>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const showMore = ref(false)
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.seo-text {
  background: $gray-light;
  padding: 80px 0;
  position: relative;
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 36px;
    text-align: center;
    margin-bottom: 40px;
    color: #000000;
    letter-spacing: 1px;
  }
  
  &__content {
    max-width: 900px;
    margin: 0 auto;
  }
  
  &__paragraph {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 15px;
    line-height: 1.8;
    color: #333;
    text-align: justify;
    margin-bottom: 20px;
  }
  
  &__toggle {
    display: block;
    margin: 0 auto 20px;
    padding: 12px;
    background: transparent;
    border: none;
    cursor: pointer;
    transition: transform 0.3s;
    
    &--rotated {
      transform: rotate(180deg);
    }
    
    &:hover svg path {
      stroke: #ED9121;
    }
  }
  
  &__more {
    margin-top: 20px;
  }
}

.expand-enter-active,
.expand-leave-active {
  transition: all 0.3s ease;
}

.expand-enter-from,
.expand-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

@media (max-width: 768px) {
  .seo-text {
    &__title {
      font-size: 24px;
    }
    
    &__paragraph {
      font-size: 14px;
      text-align: left;
    }
  }
}
</style>