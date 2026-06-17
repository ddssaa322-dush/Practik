<template>
  <Teleport to="body">
    <Transition name="drawer">
      <div v-if="isOpen" class="menu-drawer-overlay" @click="closeMenu">
        <div class="menu-drawer" @click.stop>
          <!-- Шапка -->
          <div class="menu-drawer__header">
            <button class="menu-drawer__close" @click="closeMenu">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                <path d="M18 6L6 18M6 6L18 18" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
            
            <NuxtLink to="/" class="menu-drawer__logo" @click="closeMenu">
              <img src="@/assets/images/logo.png" alt="Стандарт Экспресс">
              <span>Стандарт Экспресс</span>
            </NuxtLink>
          </div>
          
          <!-- Контакты -->
          <div class="menu-drawer__contacts">
            <a href="tel:88007005153" class="menu-drawer__phone">8 (800) 700-51-53</a>
            <a href="tel:+79652265790" class="menu-drawer__phone-secondary">+7 (965) 226-57-90</a>
            <p class="menu-drawer__hours">Принимаем звонки ежедневно с 8:00 до 20:00 (по МСК)</p>
            <a href="mailto:info@standart-express.ru" class="menu-drawer__email">info@standart-express.ru</a>
            <p class="menu-drawer__work-time">Выполняем заказы: 24/7</p>
          </div>
          
          <!-- Мессенджеры -->
          <div class="menu-drawer__messengers">
            <a href="#" class="messenger-btn">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
              </svg>
              WhatsApp
            </a>
            <a href="#" class="messenger-btn">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                <path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"/>
              </svg>
              Telegram
            </a>
          </div>
          
          <!-- Кнопка перезвонить -->
          <button class="menu-drawer__callback-btn" @click="openCallbackModal">
            Перезвоните мне
          </button>

          <!-- Кнопка выбора города -->
          <div class="menu-drawer__city-selector">
            <button class="menu-drawer__city-btn" @click="openCitySelector">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none">
                <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" stroke="#ED9121" stroke-width="2"/>
                <circle cx="12" cy="10" r="3" fill="#ED9121"/>
              </svg>
              <span>{{ currentCityName }}</span>
              <svg width="14" height="14" viewBox="0 0 24 24" fill="none">
                <path d="M6 9l6 6 6-6" stroke="currentColor" stroke-width="2"/>
              </svg>
            </button>
          </div>

          <!-- Политика -->
          <div class="menu-drawer__legal">
            <a href="/privacy" class="menu-drawer__legal-link">Политика конфиденциальности</a>
            <a href="/terms" class="menu-drawer__legal-link">Пользовательское соглашение</a>
          </div>
          
          <!-- Разделитель -->
          <div class="menu-drawer__divider"></div>
          
          <!-- Навигация -->
          <nav class="menu-drawer__nav">
            <div class="menu-drawer__services">
              <div v-for="service in services" :key="service.name" class="service-item">
                <button class="service-item__header" @click="toggleService(service.name)">
                  <span class="service-item__name">{{ service.name }}</span>
                  <svg 
                    width="20" 
                    height="20" 
                    viewBox="0 0 24 24" 
                    fill="none"
                    :class="{ 'service-item__arrow--open': openService === service.name }"
                  >
                    <path d="M6 9l6 6 6-6" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                  </svg>
                </button>
                
                <Transition name="accordion">
                  <div v-if="openService === service.name" class="service-item__content">
                    <NuxtLink 
                      v-for="item in service.items" 
                      :key="item.name"
                      :to="item.link"
                      class="service-item__link"
                      @click="closeMenu"
                    >
                      {{ item.name }}
                    </NuxtLink>
                  </div>
                </Transition>
              </div>
            </div>
          </nav>
        </div>
      </div>
    </Transition>
    
    <!-- CitySelector внутри Teleport -->
    <CitySelector 
      :is-open="isCitySelectorOpen" 
      :selected-city="currentCity"
      @close="isCitySelectorOpen = false"
      @select="handleCitySelect"
    />
  </Teleport>
</template>

<script setup>
import { ref, inject, computed, onMounted } from 'vue'

const props = defineProps({
  isOpen: Boolean
})

const emit = defineEmits(['close'])

const openCallbackModal = inject('openCallbackModal')
const openService = ref(null)

const currentCity = ref({ id: 1, name: 'Москва' })
const currentCityName = computed(() => currentCity.value.name)
const isCitySelectorOpen = ref(false)

const services = [
  {
    name: 'ГРУЗЧИКИ',
    items: [
      { name: 'Подъем/спуск на этаж', link: '/loaders' },
      { name: 'Стоимость грузчиков', link: '/loaders#price' },
      { name: 'Вывоз мусора/материалов', link: '/loaders#waste' },
      { name: 'Грузчики на производство', link: '/loaders#production' },
      { name: 'Грузчики на разовую работу', link: '/loaders#onetime' },
      { name: 'Грузчики на погрузочно-разгрузочные работы', link: '/loaders#loading' }
    ]
  },
  {
    name: 'ОФИСНЫЙ ПЕРЕЕЗД',
    items: [
      { name: 'Переезд офиса', link: '/moving' },
      { name: 'Стоимость переезда', link: '/moving#price' }
    ]
  },
  {
    name: 'ТАКЕЛАЖНЫЕ РАБОТЫ',
    items: [
      { name: 'Такелажные работы', link: '/tackle' },
      { name: 'Стоимость такелажа', link: '/tackle#price' }
    ]
  },
  {
    name: 'ГРУЗОПЕРЕВОЗКИ',
    items: [
      { name: 'Грузоперевозки', link: '/cargo' },
      { name: 'Стоимость перевозки', link: '/cargo#price' }
    ]
  },
  {
    name: 'АРЕНДА СПЕЦТЕХНИКИ',
    items: [
      { name: 'Аренда техники', link: '/rental' },
      { name: 'Стоимость аренды', link: '/rental#price' }
    ]
  },
  {
    name: 'ЮРИДИЧЕСКИМ ЛИЦАМ',
    items: [
      { name: 'Услуги для юр лиц', link: '/legal' },
      { name: 'Стоимость', link: '/legal#price' }
    ]
  },
  {
    name: 'ПЕРЕЕЗД',
    items: [
      { name: 'Квартирный переезд', link: '/moving' },
      { name: 'Стоимость переезда', link: '/moving#price' }
    ]
  }
]

const toggleService = (name) => {
  openService.value = openService.value === name ? null : name
}

const closeMenu = () => {
  emit('close')
}

const openCitySelector = () => {
  isCitySelectorOpen.value = true
}

const handleCitySelect = (city) => {
  currentCity.value = city
  localStorage.setItem('selectedCity', JSON.stringify(city))
}

onMounted(() => {
  const savedCity = localStorage.getItem('selectedCity')
  if (savedCity) {
    try {
      currentCity.value = JSON.parse(savedCity)
    } catch (e) {
      currentCity.value = { id: 1, name: 'Москва' }
    }
  }
})
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.menu-drawer__city-selector {
  margin: 16px 0;
}

.menu-drawer__city-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  width: 100%;
  padding: 14px 20px;
  background: $white;
  border: 2px solid #E0E0E0;
  border-radius: 100px;
  font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
  font-size: 15px;
  color: #333;
  cursor: pointer;
  transition: all 0.3s;
  font-weight: 500;
  
  svg:first-child {
    flex-shrink: 0;
  }
  
  svg:last-child {
    color: #999;
    transition: transform 0.3s;
  }
  
  &:hover {
    border-color: #ED9121;
    color: #ED9121;
    
    svg:last-child {
      transform: translateY(2px);
    }
  }
}

.menu-drawer-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  z-index: 10000;
  display: flex;
  justify-content: flex-end;
}

.menu-drawer {
  width: 100%;
  max-width: 400px;
  background: #1a1a1a;
  color: $white;
  overflow-y: auto;
  padding: 24px;
  animation: slideIn 0.3s ease;
}

.menu-drawer__header {
  margin-bottom: 24px;
}

.menu-drawer__close {
  position: absolute;
  top: 20px;
  right: 20px;
  background: none;
  border: none;
  color: $white;
  cursor: pointer;
  padding: 8px;
}

.menu-drawer__logo {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
  color: $white;
  
  img {
    width: 40px;
    height: 40px;
  }
  
  span {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 18px;
  }
}

.menu-drawer__contacts {
  margin-bottom: 24px;
  padding-bottom: 24px;
  border-bottom: 1px solid #333;
}

.menu-drawer__phone {
  display: block;
  font-size: 24px;
  font-weight: 700;
  color: $white;
  text-decoration: none;
  margin-bottom: 8px;
  
  &:hover {
    color: #ED9121;
  }
}

.menu-drawer__phone-secondary {
  display: block;
  font-size: 16px;
  color: #999;
  text-decoration: none;
  margin-bottom: 12px;
  
  &:hover {
    color: #ED9121;
  }
}

.menu-drawer__hours {
  font-size: 13px;
  color: #999;
  margin-bottom: 16px;
  line-height: 1.5;
}

.menu-drawer__email {
  display: block;
  font-size: 16px;
  color: $white;
  text-decoration: none;
  margin-bottom: 8px;
  
  &:hover {
    color: #ED9121;
  }
}

.menu-drawer__work-time {
  font-size: 13px;
  color: #999;
  margin-bottom: 0;
}

.menu-drawer__messengers {
  display: flex;
  gap: 12px;
  margin-bottom: 20px;
}

.messenger-btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px;
  background: #2a2a2a;
  border-radius: 100px;
  color: $white;
  text-decoration: none;
  font-size: 14px;
  transition: all 0.3s;
  
  &:hover {
    background: #3a3a3a;
  }
}

.menu-drawer__callback-btn {
  width: 100%;
  padding: 16px;
  background: #ED9121;
  color: $white;
  border: none;
  border-radius: 100px;
  font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  margin-bottom: 20px;
  
  &:hover {
    background: #c97818;
  }
}

.menu-drawer__legal {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 24px;
  
  &-link {
    font-size: 13px;
    color: #999;
    text-decoration: underline;
    
    &:hover {
      color: #ED9121;
    }
  }
}

.menu-drawer__divider {
  height: 1px;
  background: #333;
  margin-bottom: 24px;
}

.menu-drawer__nav {
  padding-bottom: 40px;
}

.menu-drawer__services {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.service-item {
  &__header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: 100%;
    padding: 12px 0;
    background: none;
    border: none;
    color: $white;
    cursor: pointer;
    font-size: 14px;
    font-weight: 700;
    text-align: left;
    text-transform: uppercase;
  }
  
  &__arrow {
    transition: transform 0.3s;
    
    &--open {
      transform: rotate(180deg);
    }
  }
  
  &__content {
    padding-left: 0;
    padding-top: 12px;
    display: flex;
    flex-direction: column;
    gap: 12px;
    border-top: 1px solid #333;
  }
  
  &__link {
    color: #999;
    text-decoration: none;
    font-size: 14px;
    text-transform: none;
    transition: color 0.3s;
    
    &:hover {
      color: #ED9121;
    }
  }
}

@keyframes slideIn {
  from {
    transform: translateX(100%);
  }
  to {
    transform: translateX(0);
  }
}

.drawer-enter-active,
.drawer-leave-active {
  transition: opacity 0.3s ease;
}

.drawer-enter-from,
.drawer-leave-to {
  opacity: 0;
}

.accordion-enter-active,
.accordion-leave-active {
  transition: all 0.3s ease;
}

.accordion-enter-from,
.accordion-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

@media (min-width: 769px) {
  .menu-drawer-overlay {
    display: none;
  }
}
</style>