<template>
  <header class="header">
    <div class="container">
      <!-- Верхняя часть -->
      <div class="header__top">
        <button class="header__menu-btn" @click="openMobileMenu">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
            <path d="M3 12h18M3 6h18M3 18h18" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
          </svg>
          <span>Меню</span>
        </button>
        
        <!-- Навигация -->
        <nav class="header__nav">
          <NuxtLink to="/about" class="header__link">О компании</NuxtLink>
          <NuxtLink to="/vacancies" class="header__link">Вакансии</NuxtLink>
          <NuxtLink to="/news" class="header__link">Новости</NuxtLink>
          <NuxtLink to="/contacts" class="header__link">Контакты</NuxtLink>
        </nav>
        
        <!-- Контакты -->
        <div class="header__contacts">
          <a href="mailto:info@standart-express.ru" class="header__contact">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
              <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z" stroke="currentColor" stroke-width="2"/>
              <path d="M22 6l-10 7L2 6" stroke="currentColor" stroke-width="2"/>
            </svg>
            info@standart-express.ru
          </a>
          <div class="header__phones">
            <a href="tel:88007005153" class="header__phone">8 (800) 700-51-53</a>
            <a href="tel:+79652265790" class="header__phone-secondary">+7 (965) 226-57-90</a>
          </div>
          <div class="header__messengers">
            <a href="#" class="header__messenger">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
              </svg>
            </a>
            <a href="#" class="header__messenger">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                <path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"/>
              </svg>
            </a>
          </div>
          
          <!-- Кнопка выбора города -->
          <button class="header__city-selector" @click="openCitySelector">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none">
              <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" stroke="currentColor" stroke-width="2"/>
              <circle cx="12" cy="10" r="3" fill="currentColor"/>
            </svg>
            <span>{{ currentCityName }}</span>
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none">
              <path d="M6 9l6 6 6-6" stroke="currentColor" stroke-width="2"/>
            </svg>
          </button>
          
          <button class="header__callback-btn" @click="openCallbackModal">
            Перезвоните мне
          </button>
        </div>
      </div>
      
      <!-- Нижняя часть с логотипом и меню -->
      <div class="header__bottom">
        <NuxtLink to="/" class="header__logo">
          <img src="@/assets/images/logo.png" alt="Стандарт Экспресс">
          <span>Стандарт Экспресс</span>
        </NuxtLink>
        
        <nav class="header__bottom-nav">
          <NuxtLink to="/loaders" class="header__bottom-link">Грузчики</NuxtLink>
          <NuxtLink to="/moving" class="header__bottom-link">Переезды</NuxtLink>
          <NuxtLink to="/tackle" class="header__bottom-link">Такелажные работы</NuxtLink>
          <NuxtLink to="/cargo" class="header__bottom-link">Грузоперевозки</NuxtLink>
          <NuxtLink to="/handyman" class="header__bottom-link">Разнорабочие</NuxtLink>
          <NuxtLink to="/legal" class="header__bottom-link">Юридическим лицам</NuxtLink>
        </nav>
      </div>
    </div>
    
    <!-- Мобильное меню -->
    <MenuDrawer :is-open="isMobileMenuOpen" @close="closeMobileMenu" />
    
    <!-- Десктопное меню -->
    <DesktopMenu :is-open="isDesktopMenuVisible" @close="closeDesktopMenu" />
    
    <!-- Выбор города -->
    <CitySelector 
      :is-open="isCitySelectorOpen" 
      :selected-city="currentCity"
      @close="closeCitySelector"
      @select="handleCitySelect"
    />
  </header>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

const isMobileMenuOpen = ref(false)
const isDesktopMenuVisible = ref(false)
const isCitySelectorOpen = ref(false)
const currentCity = ref({ id: 1, name: 'Москва' })

const currentCityName = computed(() => currentCity.value.name)

const openCallbackModal = inject('openCallbackModal')

const openMobileMenu = () => {
  isMobileMenuOpen.value = true
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

const toggleDesktopMenu = () => {
  isDesktopMenuVisible.value = true
}

const closeDesktopMenu = () => {
  isDesktopMenuVisible.value = false
}

const openCitySelector = () => {
  isCitySelectorOpen.value = true
}

const closeCitySelector = () => {
  isCitySelectorOpen.value = false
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

.header {
  background: $white;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  position: sticky;
  top: 0;
  z-index: 1000;
  
  .container {
    max-width: 1400px;
    margin: 0 auto;
    padding: 0 24px;
  }
}

.header__top {
  display: flex;
  align-items: center;
  gap: 32px;
  padding: 16px 0;
  border-bottom: 1px solid #f0f0f0;
}

.header__menu-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  background: none;
  border: none;
  cursor: pointer;
  font-size: 14px;
  color: #333;
  padding: 8px 16px;
  border-radius: 8px;
  transition: all 0.3s;
  
  &:hover {
    background: $gray-light;
  }
}

.header__nav {
  display: none;
  align-items: center;
  gap: 24px;
  
  @media (min-width: 769px) {
    display: flex;
  }
}

.header__link {
  font-size: 14px;
  color: #666;
  text-decoration: none;
  transition: color 0.3s;
  
  &:hover {
    color: #ED9121;
  }
}

.header__contacts {
  display: none;
  align-items: center;
  gap: 24px;
  margin-left: auto;
  
  @media (min-width: 1024px) {
    display: flex;
  }
}

.header__contact {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #333;
  text-decoration: none;
}

.header__phones {
  display: flex;
  flex-direction: column;
}

.header__phone {
  font-size: 14px;
  font-weight: 600;
  color: #333;
  text-decoration: none;
}

.header__phone-secondary {
  font-size: 12px;
  color: #999;
  text-decoration: none;
}

.header__messengers {
  display: flex;
  gap: 8px;
}

.header__messenger {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: #f5f5f5;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #333;
  text-decoration: none;
  transition: all 0.3s;
  
  &:hover {
    background: #ED9121;
    color: $white;
  }
}

.header__city-selector {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 16px;
  background: $white;
  border: 2px solid #E0E0E0;
  border-radius: 100px;
  font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
  font-size: 14px;
  color: #333;
  cursor: pointer;
  transition: all 0.3s;
  font-weight: 500;
  flex-shrink: 0;
  
  svg:first-child {
    color: #ED9121;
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

.header__callback-btn {
  padding: 12px 24px;
  background: #ED9121;
  color: $white;
  border: none;
  border-radius: 100px;
  font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  
  &:hover {
    background: #c97818;
  }
}

.header__bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 0;
  gap: 24px;
}

.header__logo {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
  color: #333;
  flex-shrink: 0;
  
  img {
    width: 48px;
    height: 48px;
  }
  
  span {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 18px;
  }
}

.header__bottom-nav {
  display: flex;
  gap: 32px;
  margin-left: auto;
}

.header__bottom-link {
  font-size: 15px;
  color: #333;
  text-decoration: none;
  transition: color 0.3s;
  
  &:hover {
    color: #ED9121;
  }
}

@media (max-width: 768px) {
  .header__bottom-nav {
    display: none;
  }
}
</style>