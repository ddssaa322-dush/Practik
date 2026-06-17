<template>
  <Teleport to="body">
    <Transition name="fade">
      <div v-if="isOpen" class="city-selector-overlay" @click="closeModal">
        <div class="city-selector" @click.stop>
          <button class="city-selector__close" @click="closeModal">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
              <path d="M18 6L6 18M6 6L18 18" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </button>
          
          <h2 class="city-selector__title">Мы работаем в следующих городах</h2>
          
          <div class="city-selector__search">
            <input 
              v-model="searchQuery"
              type="text" 
              placeholder="Введите название города"
              class="city-selector__input"
              @input="filterCities"
            >
            <button class="city-selector__search-btn" @click="filterCities">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none">
                <circle cx="11" cy="11" r="8" stroke="currentColor" stroke-width="2"/>
                <path d="M21 21L16.65 16.65" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>
          
          <div class="city-selector__grid">
            <button 
              v-for="city in filteredCities" 
              :key="city.id"
              :class="['city-selector__item', { 'city-selector__item--active': selectedCity?.id === city.id }]"
              @click="selectCity(city)"
            >
              {{ city.name }}
            </button>
          </div>
          
          <div v-if="filteredCities.length === 0" class="city-selector__empty">
            Города не найдены
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  isOpen: Boolean,
  selectedCity: Object
})

const emit = defineEmits(['close', 'select'])

const searchQuery = ref('')
const filteredCities = ref([])

const cities = [
  { id: 1, name: 'Москва' },
  { id: 2, name: 'Санкт-Петербург' },
  { id: 3, name: 'Нижний Новгород' },
  { id: 4, name: 'Екатеринбург' },
  { id: 5, name: 'Казань' },
  { id: 6, name: 'Краснодар' },
  { id: 7, name: 'Ростов-на-Дону' },
  { id: 8, name: 'Воронеж' },
  { id: 9, name: 'Курск' },
  { id: 10, name: 'Саратов' },
  { id: 11, name: 'Ярославль' },
  { id: 12, name: 'Орехово-Зуево' },
  { id: 13, name: 'Белгород' },
  { id: 14, name: 'Новосибирск' },
  { id: 15, name: 'Челябинск' },
  { id: 16, name: 'Самара' },
  { id: 17, name: 'Омск' },
  { id: 18, name: 'Уфа' },
  { id: 19, name: 'Красноярск' },
  { id: 20, name: 'Пермь' },
  { id: 21, name: 'Волгоград' },
  { id: 22, name: 'Тюмень' },
  { id: 23, name: 'Тольятти' },
  { id: 24, name: 'Ижевск' },
  { id: 25, name: 'Барнаул' },
  { id: 26, name: 'Ульяновск' },
  { id: 27, name: 'Иркутск' },
  { id: 28, name: 'Хабаровск' },
  { id: 29, name: 'Владивосток' },
  { id: 30, name: 'Махачкала' },
  { id: 31, name: 'Томск' },
  { id: 32, name: 'Оренбург' },
  { id: 33, name: 'Кемерово' },
  { id: 34, name: 'Новокузнецк' },
  { id: 35, name: 'Тула' },
  { id: 36, name: 'Астрахань' },
  { id: 37, name: 'Пенза' },
  { id: 38, name: 'Липецк' },
  { id: 39, name: 'Киров' },
  { id: 40, name: 'Чебоксары' },
  { id: 41, name: 'Калининград' },
  { id: 42, name: 'Брянск' },
  { id: 43, name: 'Иваново' },
  { id: 44, name: 'Магнитогорск' },
  { id: 45, name: 'Тверь' },
  { id: 46, name: 'Ставрополь' },
  { id: 47, name: 'Сочи' }
]

watch(() => props.isOpen, (newValue) => {
  if (newValue) {
    filteredCities.value = [...cities]
    searchQuery.value = ''
  }
})

const filterCities = () => {
  if (searchQuery.value.trim() === '') {
    filteredCities.value = [...cities]
  } else {
    filteredCities.value = cities.filter(city => 
      city.name.toLowerCase().includes(searchQuery.value.toLowerCase())
    )
  }
}

const selectCity = (city) => {
  emit('select', city)
  closeModal()
}

const closeModal = () => {
  emit('close')
}
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.city-selector-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10001;
  padding: 20px;
}

.city-selector {
  background: $white;
  border-radius: 20px;
  padding: 48px;
  max-width: 900px;
  width: 100%;
  max-height: 85vh;
  overflow-y: auto;
  position: relative;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  
  &__close {
    position: absolute;
    top: 20px;
    right: 20px;
    background: none;
    border: none;
    color: #999;
    cursor: pointer;
    padding: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    border-radius: 50%;
    transition: all 0.3s;
    width: 40px;
    height: 40px;
    
    &:hover {
      background: $gray-light;
      color: #000;
      transform: rotate(90deg);
    }
  }
  
  &__title {
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-weight: 700;
    font-size: 32px;
    text-align: center;
    margin-bottom: 36px;
    color: #000000;
  }
  
  &__search {
    display: flex;
    gap: 12px;
    margin-bottom: 36px;
    max-width: 600px;
    margin-left: auto;
    margin-right: auto;
  }
  
  &__input {
    flex: 1;
    padding: 18px 28px;
    border: 2px solid #E0E0E0;
    border-radius: 100px;
    font-size: 16px;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    outline: none;
    transition: border-color 0.3s;
    box-sizing: border-box;
    
    &:focus {
      border-color: #ED9121;
    }
    
    &::placeholder {
      color: #999;
    }
  }
  
  &__search-btn {
    width: 56px;
    height: 56px;
    background: #ED9121;
    border: none;
    border-radius: 50%;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    color: $white;
    transition: all 0.3s;
    flex-shrink: 0;
    
    &:hover {
      background: darken(#ED9121, 10%);
      transform: scale(1.05);
    }
  }
  
  &__grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
    gap: 12px;
  }
  
  &__item {
    padding: 14px 20px;
    background: $gray-light;
    border: 2px solid transparent;
    border-radius: 10px;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 15px;
    color: #000000;
    cursor: pointer;
    transition: all 0.3s;
    text-align: center;
    
    &:hover {
      background: #f0f0f0;
      border-color: #ED9121;
      color: #ED9121;
    }
    
    &--active {
      background: #ED9121;
      color: $white;
      font-weight: 600;
      border-color: #ED9121;
      
      &:hover {
        background: darken(#ED9121, 10%);
        color: $white;
      }
    }
  }
  
  &__empty {
    text-align: center;
    padding: 40px;
    color: #999;
    font-size: 16px;
  }
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.fade-enter-active .city-selector {
  animation: slideUp 0.3s ease;
}

@keyframes slideUp {
  from {
    transform: translateY(30px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

@media (max-width: 768px) {
  .city-selector {
    padding: 32px 24px;
    
    &__title {
      font-size: 24px;
      margin-bottom: 24px;
    }
    
    &__grid {
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
    }
    
    &__item {
      padding: 12px 16px;
      font-size: 14px;
    }
  }
}
</style>