<template>
  <Teleport to="body">
    <Transition name="menu">
      <div v-if="isOpen" class="desktop-menu-overlay" @click="closeMenu">
        <div class="desktop-menu" @click.stop>
          <!-- Левая тёмная панель -->
          <aside class="desktop-menu__sidebar">
            
            <NuxtLink to="/" class="sidebar__logo" @click="closeMenu">
              <img src="@/assets/images/logo.png" alt="СЭ">
              <span>Стандарт<br>Экспресс</span>
            </NuxtLink>
            
            <div class="sidebar__divider"></div>
            
            <div class="sidebar__contacts">
              <a href="tel:88007005153" class="sidebar__phone">8 (800) 700-51-53</a>
              <a href="tel:+79652265790" class="sidebar__phone-secondary">+7 (965) 226-57-90</a>
              
              <div class="sidebar__info">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none">
                  <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.127.96.362 1.903.7 2.81a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.338 1.85.573 2.81.7A2 2 0 0 1 22 16.92z" stroke="#999" stroke-width="2"/>
                </svg>
                <span>Принимаем звонки ежедневно<br>с 8:00 до 20:00 (по МСК)</span>
              </div>
              
              <a href="mailto:info@standart-express.ru" class="sidebar__email">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none">
                  <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z" stroke="#999" stroke-width="2"/>
                  <path d="M22 6l-10 7L2 6" stroke="#999" stroke-width="2"/>
                </svg>
                info@standart-express.ru
              </a>
              
              <div class="sidebar__info">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none">
                  <circle cx="12" cy="12" r="10" stroke="#999" stroke-width="2"/>
                  <path d="M12 6v6l4 2" stroke="#999" stroke-width="2"/>
                </svg>
                <span>Выполняем заказы: 24/7</span>
              </div>
            </div>
            
            <div class="sidebar__divider"></div>
            
            <div class="sidebar__messengers">
              <a href="#" class="messenger-btn messenger-btn--whatsapp">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
                </svg>
                WhatsApp
              </a>
              <a href="#" class="messenger-btn messenger-btn--telegram">
                <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"/>
                </svg>
                Telegram
              </a>
            </div>
            
            <button class="sidebar__callback-btn" @click="openCallbackModal">
              Перезвоните мне
            </button>
            
            <div class="sidebar__legal">
              <a href="/privacy" class="sidebar__legal-link">Политика конфиденциальности</a>
              <a href="/terms" class="sidebar__legal-link">Пользовательское соглашение</a>
            </div>
            
            <div class="sidebar__copyright">
              © 2024 Стандарт Экспресс. Все права защищены
            </div>
          </aside>
          
          <!-- Правая белая часть с меню -->
          <div class="desktop-menu__content">
            <!-- Верхняя панель с крестиком и городом -->
            <div class="desktop-menu__top-bar">
              <button class="desktop-menu__city-btn" @click="openCitySelector">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none">
                  <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z" stroke="currentColor" stroke-width="2"/>
                  <circle cx="12" cy="10" r="3" fill="currentColor"/>
                </svg>
                <span>{{ currentCityName }}</span>
                <svg width="14" height="14" viewBox="0 0 24 24" fill="none">
                  <path d="M6 9l6 6 6-6" stroke="currentColor" stroke-width="2"/>
                </svg>
              </button>
              
              <button class="desktop-menu__close" @click="closeMenu">
                <svg width="28" height="28" viewBox="0 0 24 24" fill="none">
                  <path d="M18 6L6 18M6 6L18 18" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
                </svg>
              </button>
            </div>
            
            <div class="desktop-menu__grid">
              <!-- ГРУЗЧИКИ -->
              <div class="menu-column">
                <div class="menu-column__header">
                  <svg class="menu-column__icon" width="28" height="28" viewBox="0 0 24 24" fill="none">
                    <rect x="2" y="6" width="20" height="14" rx="2" stroke="#ED9121" stroke-width="1.5"/>
                    <path d="M6 10h4v4H6V10z" fill="#ED9121"/>
                    <path d="M14 10h4v4h-4V10z" fill="#ED9121"/>
                  </svg>
                  <h3>ГРУЗЧИКИ</h3>
                </div>
                <ul class="menu-column__list">
                  <li><NuxtLink to="/loaders" @click="closeMenu">Подъем/спуск на этаж</NuxtLink></li>
                  <li><NuxtLink to="/loaders#price" @click="closeMenu">Стоимость грузчиков</NuxtLink></li>
                  <li><NuxtLink to="/loaders#waste" @click="closeMenu">Вывоз мусора/материалов</NuxtLink></li>
                  <li><NuxtLink to="/loaders#production" @click="closeMenu">Грузчики на производство</NuxtLink></li>
                  <li><NuxtLink to="/loaders#onetime" @click="closeMenu">Грузчики на разовую работу</NuxtLink></li>
                  <li><NuxtLink to="/loaders#loading" @click="closeMenu">Грузчики на погрузочно-разгрузочные работы</NuxtLink></li>
                </ul>
              </div>
              
              <!-- РАЗНОРАБОЧИЕ -->
              <div class="menu-column">
                <div class="menu-column__header">
                  <svg class="menu-column__icon" width="28" height="28" viewBox="0 0 24 24" fill="none">
                    <path d="M12 2L2 7l10 5 10-5-10-5z" stroke="#ED9121" stroke-width="1.5"/>
                    <path d="M2 17l10 5 10-5" stroke="#ED9121" stroke-width="1.5"/>
                    <path d="M2 12l10 5 10-5" stroke="#ED9121" stroke-width="1.5"/>
                  </svg>
                  <h3>РАЗНОРАБОЧИЕ</h3>
                </div>
                <ul class="menu-column__list">
                  <li><NuxtLink to="/handyman" @click="closeMenu">Уборка территории</NuxtLink></li>
                  <li><NuxtLink to="/handyman#construction" @click="closeMenu">Разнорабочие на стройку</NuxtLink></li>
                  <li><NuxtLink to="/handyman#trench" @click="closeMenu">Рытье траншей и ям</NuxtLink></li>
                  <li><NuxtLink to="/handyman#leaves" @click="closeMenu">Уборка листьев</NuxtLink></li>
                  <li><NuxtLink to="/handyman#snow" @click="closeMenu">Уборка снега</NuxtLink></li>
                </ul>
              </div>
              
              <!-- ФИЗИЧЕСКИМ ЛИЦАМ -->
              <div class="menu-column">
                <div class="menu-column__header">
                  <svg class="menu-column__icon" width="28" height="28" viewBox="0 0 24 24" fill="none">
                    <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2" stroke="#ED9121" stroke-width="1.5"/>
                    <circle cx="12" cy="7" r="4" stroke="#ED9121" stroke-width="1.5"/>
                  </svg>
                  <h3>ФИЗИЧЕСКИМ ЛИЦАМ</h3>
                </div>
                <ul class="menu-column__list">
                  <li><NuxtLink to="/moving" @click="closeMenu">Перевозка вещей</NuxtLink></li>
                  <li><NuxtLink to="/moving#furniture" @click="closeMenu">Перевозка мебели</NuxtLink></li>
                  <li><NuxtLink to="/moving#appliances" @click="closeMenu">Перевозка бытовой техники</NuxtLink></li>
                  <li><NuxtLink to="/moving#debris" @click="closeMenu">Вывоз строительного мусора</NuxtLink></li>
                  <li><NuxtLink to="/moving#dacha" @click="closeMenu">Перевозка мебели на дачу</NuxtLink></li>
                  <li><NuxtLink to="/moving#packing" @click="closeMenu">Упаковка мебели</NuxtLink></li>
                  <li><NuxtLink to="/moving#refrigerator" @click="closeMenu">Перевозка холодильника</NuxtLink></li>
                </ul>
              </div>
              
              <!-- ГРУЗОПЕРЕВОЗКИ -->
              <div class="menu-column">
                <div class="menu-column__header">
                  <svg class="menu-column__icon" width="28" height="28" viewBox="0 0 24 24" fill="none">
                    <rect x="1" y="3" width="15" height="13" stroke="#ED9121" stroke-width="1.5"/>
                    <polygon points="16 8 20 8 23 11 23 16 16 16 16 8" stroke="#ED9121" stroke-width="1.5"/>
                    <circle cx="5.5" cy="18.5" r="2.5" stroke="#ED9121" stroke-width="1.5"/>
                    <circle cx="18.5" cy="18.5" r="2.5" stroke="#ED9121" stroke-width="1.5"/>
                  </svg>
                  <h3>ГРУЗОПЕРЕВОЗКИ</h3>
                </div>
                <ul class="menu-column__list">
                  <li><NuxtLink to="/cargo" @click="closeMenu">Доставка и экспедирование грузов</NuxtLink></li>
                  <li><NuxtLink to="/cargo#city" @click="closeMenu">Городские перевозки</NuxtLink></li>
                  <li><NuxtLink to="/cargo#delivery" @click="closeMenu">Доставка по городу</NuxtLink></li>
                  <li><NuxtLink to="/cargo#intercity" @click="closeMenu">Междугородние</NuxtLink></li>
                  <li><NuxtLink to="/cargo#oversized" @click="closeMenu">Негабаритные</NuxtLink></li>
                  <li><NuxtLink to="/cargo#gazel" @click="closeMenu">Газель для перевозки мебели</NuxtLink></li>
                  <li><NuxtLink to="/cargo#materials" @click="closeMenu">Перевозка строительных материалов</NuxtLink></li>
                </ul>
              </div>
              
              <!-- ПЕРЕЕЗД -->
              <div class="menu-column">
                <div class="menu-column__header">
                  <svg class="menu-column__icon" width="28" height="28" viewBox="0 0 24 24" fill="none">
                    <rect x="3" y="3" width="18" height="18" rx="2" stroke="#ED9121" stroke-width="1.5"/>
                    <path d="M3 9h18M9 21V9" stroke="#ED9121" stroke-width="1.5"/>
                  </svg>
                  <h3>ПЕРЕЕЗД</h3>
                </div>
                <ul class="menu-column__list">
                  <li><NuxtLink to="/moving" @click="closeMenu">Переезд под ключ</NuxtLink></li>
                  <li><NuxtLink to="/moving#gazel" @click="closeMenu">Переезд Газелью</NuxtLink></li>
                  <li><NuxtLink to="/moving#apartment" @click="closeMenu">Квартирный переезд</NuxtLink></li>
                  <li><NuxtLink to="/moving#house" @click="closeMenu">Переезд дома/коттеджа</NuxtLink></li>
                  <li><NuxtLink to="/moving#country" @click="closeMenu">Дачный переезд</NuxtLink></li>
                  <li><NuxtLink to="/moving#storage" @click="closeMenu">Хранение вещей</NuxtLink></li>
                  <li><NuxtLink to="/moving#intercity" @click="closeMenu">Газель для междугородних перевозок</NuxtLink></li>
                </ul>
              </div>
              
              <!-- ОФИСНЫЙ ПЕРЕЕЗД -->
              <div class="menu-column">
                <div class="menu-column__header">
                  <svg class="menu-column__icon" width="28" height="28" viewBox="0 0 24 24" fill="none">
                    <rect x="2" y="7" width="20" height="14" rx="2" stroke="#ED9121" stroke-width="1.5"/>
                    <path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16" stroke="#ED9121" stroke-width="1.5"/>
                  </svg>
                  <h3>ОФИСНЫЙ ПЕРЕЕЗД</h3>
                </div>
                <ul class="menu-column__list">
                  <li><NuxtLink to="/moving#office-gazel" @click="closeMenu">Газель для междугородних перевозок</NuxtLink></li>
                  <li><NuxtLink to="/moving#office-packing" @click="closeMenu">Упаковка хрупких вещей</NuxtLink></li>
                </ul>
              </div>
              
              <!-- ЮРИДИЧЕСКИМ ЛИЦАМ -->
              <div class="menu-column">
                <div class="menu-column__header">
                  <svg class="menu-column__icon" width="28" height="28" viewBox="0 0 24 24" fill="none">
                    <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z" stroke="#ED9121" stroke-width="1.5"/>
                    <polyline points="14 2 14 8 20 8" stroke="#ED9121" stroke-width="1.5"/>
                    <line x1="16" y1="13" x2="8" y2="13" stroke="#ED9121" stroke-width="1.5"/>
                    <line x1="16" y1="17" x2="8" y2="17" stroke="#ED9121" stroke-width="1.5"/>
                  </svg>
                  <h3>ЮРИДИЧЕСКИМ ЛИЦАМ</h3>
                </div>
                <ul class="menu-column__list">
                  <li><NuxtLink to="/legal#transport" @click="closeMenu">Транспортным компаниям</NuxtLink></li>
                  <li><NuxtLink to="/legal#outsourcing" @click="closeMenu">Аутсорсинг персонала</NuxtLink></li>
                  <li><NuxtLink to="/legal#warehouse" @click="closeMenu">Складские работы</NuxtLink></li>
                  <li><NuxtLink to="/legal#marking" @click="closeMenu">Маркировочные работы</NuxtLink></li>
                </ul>
              </div>
              
              <!-- ТАКЕЛАЖНЫЕ РАБОТЫ -->
              <div class="menu-column">
                <div class="menu-column__header">
                  <svg class="menu-column__icon" width="28" height="28" viewBox="0 0 24 24" fill="none">
                    <path d="M12 2v20M2 12h20" stroke="#ED9121" stroke-width="1.5"/>
                    <circle cx="12" cy="12" r="9" stroke="#ED9121" stroke-width="1.5"/>
                  </svg>
                  <h3>ТАКЕЛАЖНЫЕ РАБОТЫ</h3>
                </div>
                <ul class="menu-column__list">
                  <li><NuxtLink to="/tackle#industrial" @click="closeMenu">Промышленный такелаж</NuxtLink></li>
                  <li><NuxtLink to="/tackle#atm" @click="closeMenu">Перевозка банкоматов</NuxtLink></li>
                  <li><NuxtLink to="/tackle#equipment" @click="closeMenu">Такелаж оборудования и станков</NuxtLink></li>
                  <li><NuxtLink to="/tackle#safe" @click="closeMenu">Перевозка сейфов и железной мебели</NuxtLink></li>
                  <li><NuxtLink to="/tackle#piano" @click="closeMenu">Перевозка пианино и рояля</NuxtLink></li>
                  <li><NuxtLink to="/tackle#equipment" @click="closeMenu">Такелаж оборудования</NuxtLink></li>
                  <li><NuxtLink to="/tackle#medical" @click="closeMenu">Такелаж медицинского оборудования</NuxtLink></li>
                  <li><NuxtLink to="/tackle#machines" @click="closeMenu">Такелаж станков</NuxtLink></li>
                </ul>
              </div>
            </div>
          </div>
          
          <!-- Модальное окно выбора города -->
          <CitySelector 
            :is-open="isCitySelectorOpen" 
            :selected-city="currentCity"
            @close="closeCitySelector"
            @select="handleCitySelect"
          />
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { ref, computed, watch, inject, onMounted } from 'vue'

const props = defineProps({
  isOpen: Boolean
})

const emit = defineEmits(['close'])
const openCallbackModal = inject('openCallbackModal')

const isCitySelectorOpen = ref(false)
const currentCity = ref({ id: 1, name: 'Москва' })
const currentCityName = computed(() => currentCity.value.name)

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

const closeMenu = () => {
  emit('close')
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

watch(() => props.isOpen, (newVal) => {
  if (newVal) {
    document.body.style.overflow = 'hidden'
  } else {
    document.body.style.overflow = ''
  }
})
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.desktop-menu-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  z-index: 10000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.desktop-menu {
  display: flex;
  width: 100%;
  max-width: 1400px;
  height: 90vh;
  max-height: 850px;
  background: $white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  position: relative;
}

.desktop-menu__sidebar {
  width: 320px;
  background: #1a1a1a;
  color: $white;
  padding: 32px 28px;
  display: flex;
  flex-direction: column;
  gap: 20px;
  flex-shrink: 0;
  overflow-y: auto;
}

.sidebar__logo {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
  color: $white;
  
  img {
    width: 48px;
    height: 48px;
  }
  
  span {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 18px;
    line-height: 1.2;
  }
}

.sidebar__divider {
  height: 1px;
  background: #333;
  margin: 4px 0;
}

.sidebar__contacts {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.sidebar__phone {
  font-size: 22px;
  font-weight: 700;
  color: $white;
  text-decoration: none;
  display: block;
  line-height: 1.2;
  
  &:hover {
    color: #ED9121;
  }
}

.sidebar__phone-secondary {
  font-size: 16px;
  color: #999;
  text-decoration: none;
  display: block;
  
  &:hover {
    color: #ED9121;
  }
}

.sidebar__info {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 13px;
  color: #999;
  line-height: 1.4;
  
  svg {
    flex-shrink: 0;
    margin-top: 2px;
  }
}

.sidebar__email {
  font-size: 15px;
  color: $white;
  text-decoration: none;
  display: flex;
  align-items: center;
  gap: 10px;
  
  svg {
    flex-shrink: 0;
  }
  
  &:hover {
    color: #ED9121;
  }
}

.sidebar__messengers {
  display: flex;
  gap: 10px;
}

.messenger-btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 16px;
  border-radius: 100px;
  color: $white;
  text-decoration: none;
  font-size: 14px;
  font-weight: 500;
  transition: all 0.3s;
  
  &--whatsapp {
    background: #25D366;
    
    &:hover {
      background: #1da851;
    }
  }
  
  &--telegram {
    background: #0088cc;
    
    &:hover {
      background: #006fa6;
    }
  }
}

.sidebar__callback-btn {
  width: 100%;
  padding: 16px;
  background: #ED9121;
  color: $white;
  border: none;
  border-radius: 100px;
  font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  
  &:hover {
    background: #c97818;
    transform: translateY(-2px);
  }
}

.sidebar__legal {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-top: auto;
}

.sidebar__legal-link {
  font-size: 13px;
  color: #999;
  text-decoration: underline;
  text-underline-offset: 2px;
  
  &:hover {
    color: $white;
  }
}

.sidebar__copyright {
  font-size: 12px;
  color: #666;
}

.desktop-menu__content {
  flex: 1;
  padding: 40px 48px;
  overflow-y: auto;
  position: relative;
}

// ===== ВЕРХНЯЯ ПАНЕЛЬ =====
.desktop-menu__top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 32px;
}

.desktop-menu__city-btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 10px 18px;
  background: $white;
  border: 2px solid #E0E0E0;
  border-radius: 100px;
  font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
  font-size: 14px;
  color: #333;
  cursor: pointer;
  transition: all 0.3s;
  font-weight: 500;
  
  svg:first-child {
    color: #ED9121;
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

.desktop-menu__close {
  background: none;
  border: none;
  color: #999;
  cursor: pointer;
  padding: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
  z-index: 10;
  
  &:hover {
    color: #000;
    transform: rotate(90deg);
  }
}

.desktop-menu__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px 40px;
}

.menu-column {
  &__header {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 16px;
    
    h3 {
      font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
      font-weight: 700;
      font-size: 14px;
      color: #666;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      margin: 0;
    }
  }
  
  &__icon {
    flex-shrink: 0;
  }
  
  &__list {
    list-style: none;
    padding: 0;
    margin: 0;
    
    li {
      margin-bottom: 10px;
      
      a {
        color: #333;
        text-decoration: none;
        font-size: 14px;
        line-height: 1.4;
        transition: color 0.3s;
        display: block;
        
        &:hover {
          color: #ED9121;
        }
      }
    }
  }
}

// ===== АНИМАЦИИ =====
.menu-enter-active,
.menu-leave-active {
  transition: opacity 0.3s ease;
}

.menu-enter-from,
.menu-leave-to {
  opacity: 0;
}

.menu-enter-active .desktop-menu,
.menu-leave-active .desktop-menu {
  transition: transform 0.3s ease, opacity 0.3s ease;
}

.menu-enter-from .desktop-menu {
  transform: scale(0.95);
  opacity: 0;
}

.menu-leave-to .desktop-menu {
  transform: scale(0.95);
  opacity: 0;
}

// ===== АДАПТИВНОСТЬ =====
@media (max-width: 1200px) {
  .desktop-menu__grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 968px) {
  .desktop-menu__sidebar {
    width: 280px;
    padding: 24px 20px;
  }
  
  .desktop-menu__content {
    padding: 32px 24px;
  }
}

@media (max-width: 768px) {
  .desktop-menu-overlay {
    display: none;
  }
}
</style>