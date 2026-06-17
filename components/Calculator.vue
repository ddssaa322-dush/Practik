<template>
  <section class="calculator">
    <div class="container">
      <h2 class="calculator__title">ОНЛАЙН КАЛЬКУЛЯТОР</h2>
      <p class="calculator__subtitle">
        Введите данные для предварительного расчета стоимости заказа
        услуги «Грузчики» и получите скидку <span class="calculator__discount">до 10%</span> на первый заказ.
      </p>
      
      <div class="calculator__tabs">
        <button 
          v-for="tab in tabs" 
          :key="tab.id"
          :class="['calculator__tab', { 'calculator__tab--active': activeTab === tab.id }]"
          @click="activeTab = tab.id"
        >
          {{ tab.name }}
        </button>
      </div>
      
      <!-- Грузчики -->
      <div v-if="activeTab === 'loaders'" class="calculator__form">
        <div class="calculator__row">
          <div class="calculator__field">
            <label>Кол-во грузчиков</label>
            <div class="calculator__counter">
              <div class="calculator__counter-icon">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                  <path d="M12 12C14.21 12 16 10.21 16 8C16 5.79 14.21 4 12 4C9.79 4 8 5.79 8 8C8 10.21 9.79 12 12 12ZM12 14C9.33 14 4 15.34 4 18V20H20V18C20 15.34 14.67 14 12 14Z" fill="#ED9121"/>
                </svg>
              </div>
              <span class="calculator__counter-value">{{ loadersForm.count }}</span>
              <div class="calculator__counter-controls">
                <button class="calculator__btn-control" @click="incrementLoaders">+</button>
                <button class="calculator__btn-control" @click="decrementLoaders">−</button>
              </div>
            </div>
          </div>
          
          <div class="calculator__field">
            <label>Дата/время</label>
            <div class="calculator__datetime">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <rect x="3" y="4" width="18" height="18" rx="2" stroke="#ED9121" stroke-width="2"/>
                <line x1="16" y1="2" x2="16" y2="6" stroke="#ED9121" stroke-width="2"/>
                <line x1="8" y1="2" x2="8" y2="6" stroke="#ED9121" stroke-width="2"/>
                <line x1="3" y1="10" x2="21" y2="10" stroke="#ED9121" stroke-width="2"/>
              </svg>
              <input type="datetime-local" v-model="loadersForm.datetime" class="calculator__input">
            </div>
          </div>
          
          <div class="calculator__field">
            <label>Кол-во часов</label>
            <div class="calculator__counter">
              <div class="calculator__counter-icon">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                  <circle cx="12" cy="12" r="10" stroke="#ED9121" stroke-width="2"/>
                  <path d="M12 6V12L16 14" stroke="#ED9121" stroke-width="2" stroke-linecap="round"/>
                </svg>
              </div>
              <span class="calculator__counter-value">{{ loadersForm.hours }}</span>
              <div class="calculator__counter-controls">
                <button class="calculator__btn-control" @click="incrementLoaderHours">+</button>
                <button class="calculator__btn-control" @click="decrementLoaderHours">−</button>
              </div>
            </div>
          </div>
        </div>
        
        <div class="calculator__checkbox-row">
          <label class="calculator__checkbox">
            <input type="checkbox" v-model="loadersForm.outsideCity">
            <span class="calculator__checkbox-mark"></span>
            <span>За городом</span>
          </label>
        </div>
        
        <div class="calculator__row">
          <div class="calculator__field">
            <input type="text" v-model="formData.name" placeholder="Имя" class="calculator__input-text">
          </div>
          <div class="calculator__field">
            <input type="tel" v-model="formData.phone" placeholder="+7" class="calculator__input-text" @input="formatPhone">
          </div>
          <button class="calculator__submit-btn" @click="calculate">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
              <rect x="4" y="2" width="16" height="20" rx="2" stroke="currentColor" stroke-width="2"/>
              <line x1="4" y1="8" x2="20" y2="8" stroke="currentColor" stroke-width="2"/>
              <line x1="8" y1="12" x2="8" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="12" y1="12" x2="12" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="16" y1="12" x2="16" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="8" y1="16" x2="8" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="12" y1="16" x2="12" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="16" y1="16" x2="16" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
            </svg>
            <span>Рассчитать стоимость</span>
          </button>
        </div>
      </div>
      
      <!-- Такелаж -->
      <div v-if="activeTab === 'rigging'" class="calculator__form">
        <div class="calculator__row calculator__row--2cols">
          <div class="calculator__field">
            <label>Вес груза в тоннах</label>
            <div class="calculator__counter">
              <div class="calculator__counter-icon">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                  <rect x="3" y="7" width="18" height="13" rx="2" stroke="#ED9121" stroke-width="2"/>
                  <path d="M8 7V5C8 3.9 8.9 3 10 3H14C15.1 3 16 3.9 16 5V7" stroke="#ED9121" stroke-width="2"/>
                </svg>
              </div>
              <span class="calculator__counter-value">{{ riggingForm.weight }}</span>
              <div class="calculator__counter-controls">
                <button class="calculator__btn-control" @click="incrementWeight">+</button>
                <button class="calculator__btn-control" @click="decrementWeight">−</button>
              </div>
            </div>
          </div>
          
          <div class="calculator__field">
            <label>Дата/время</label>
            <div class="calculator__datetime">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <rect x="3" y="4" width="18" height="18" rx="2" stroke="#ED9121" stroke-width="2"/>
                <line x1="16" y1="2" x2="16" y2="6" stroke="#ED9121" stroke-width="2"/>
                <line x1="8" y1="2" x2="8" y2="6" stroke="#ED9121" stroke-width="2"/>
                <line x1="3" y1="10" x2="21" y2="10" stroke="#ED9121" stroke-width="2"/>
              </svg>
              <input type="datetime-local" v-model="riggingForm.datetime" class="calculator__input">
            </div>
          </div>
        </div>
        
        <div class="calculator__row calculator__row--3cols">
          <div class="calculator__field">
            <label>Вид работ</label>
            <button class="calculator__select-button">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <path d="M12 2C6.48 2 2 6.48 2 12C2 17.52 6.48 22 12 22C17.52 22 22 17.52 22 12C22 6.48 17.52 2 12 2ZM12 20C7.59 20 4 16.41 4 12C4 7.59 7.59 4 12 4C16.41 4 20 7.59 20 12C20 16.41 16.41 20 12 20Z" fill="#ED9121"/>
                <path d="M10 8L16 12L10 16V8Z" fill="#ED9121"/>
              </svg>
              <span>Вид работ</span>
              <svg class="calculator__arrow" width="16" height="16" viewBox="0 0 24 24" fill="none">
                <path d="M7 10L12 15L17 10" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>
          
          <div class="calculator__field">
            <label>Вид техники</label>
            <button class="calculator__select-button">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <path d="M20 8H17V4H3C2.45 4 2 4.45 2 5V17H4C4 18.66 5.34 20 7 20C8.66 20 10 18.66 10 17H14C14 18.66 15.34 20 17 20C18.66 20 20 18.66 20 17H22V12L20 8ZM7 18C6.45 18 6 17.55 6 17C6 16.45 6.45 16 7 16C7.55 16 8 16.45 8 17C8 17.55 7.55 18 7 18ZM17 18C16.45 18 16 17.55 16 17C16 16.45 16.45 16 17 16C17.55 16 18 16.45 18 17C18 17.55 17.55 18 17 18ZM18 10.5L19.5 13H18V10.5Z" fill="#ED9121"/>
              </svg>
              <span>Вид техники</span>
              <svg class="calculator__arrow" width="16" height="16" viewBox="0 0 24 24" fill="none">
                <path d="M7 10L12 15L17 10" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>
          
          <div class="calculator__checkbox-row calculator__checkbox-row--align">
            <label class="calculator__checkbox">
              <input type="checkbox" v-model="riggingForm.transport">
              <span class="calculator__checkbox-mark"></span>
              <span>Требуется транспортировка</span>
            </label>
          </div>
        </div>
        
        <div class="calculator__row">
          <div class="calculator__field">
            <input type="text" v-model="formData.name" placeholder="Имя" class="calculator__input-text">
          </div>
          <div class="calculator__field">
            <input type="tel" v-model="formData.phone" placeholder="+7" class="calculator__input-text" @input="formatPhone">
          </div>
          <button class="calculator__submit-btn" @click="calculate">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
              <rect x="4" y="2" width="16" height="20" rx="2" stroke="currentColor" stroke-width="2"/>
              <line x1="4" y1="8" x2="20" y2="8" stroke="currentColor" stroke-width="2"/>
              <line x1="8" y1="12" x2="8" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="12" y1="12" x2="12" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="16" y1="12" x2="16" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="8" y1="16" x2="8" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="12" y1="16" x2="12" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="16" y1="16" x2="16" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
            </svg>
            <span>Рассчитать стоимость</span>
          </button>
        </div>
      </div>
      
      <!-- Переезд -->
      <div v-if="activeTab === 'move'" class="calculator__form">
        <div class="calculator__row">
          <div class="calculator__field">
            <label>Грузчики</label>
            <div class="calculator__counter">
              <div class="calculator__counter-icon">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                  <path d="M12 12C14.21 12 16 10.21 16 8C16 5.79 14.21 4 12 4C9.79 4 8 5.79 8 8C8 10.21 9.79 12 12 12ZM12 14C9.33 14 4 15.34 4 18V20H20V18C20 15.34 14.67 14 12 14Z" fill="#ED9121"/>
                </svg>
              </div>
              <span class="calculator__counter-value">{{ moveForm.loaders }}</span>
              <div class="calculator__counter-controls">
                <button class="calculator__btn-control" @click="incrementMoveLoaders">+</button>
                <button class="calculator__btn-control" @click="decrementMoveLoaders">−</button>
              </div>
            </div>
          </div>
          
          <div class="calculator__field">
            <label>Дата/время</label>
            <div class="calculator__datetime">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <rect x="3" y="4" width="18" height="18" rx="2" stroke="#ED9121" stroke-width="2"/>
                <line x1="16" y1="2" x2="16" y2="6" stroke="#ED9121" stroke-width="2"/>
                <line x1="8" y1="2" x2="8" y2="6" stroke="#ED9121" stroke-width="2"/>
                <line x1="3" y1="10" x2="21" y2="10" stroke="#ED9121" stroke-width="2"/>
              </svg>
              <input type="datetime-local" v-model="moveForm.datetime" class="calculator__input">
            </div>
          </div>
          
          <div class="calculator__field">
            <label>Кол-во часов</label>
            <div class="calculator__counter">
              <div class="calculator__counter-icon">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                  <circle cx="12" cy="12" r="10" stroke="#ED9121" stroke-width="2"/>
                  <path d="M12 6V12L16 14" stroke="#ED9121" stroke-width="2" stroke-linecap="round"/>
                </svg>
              </div>
              <span class="calculator__counter-value">{{ moveForm.hours }}</span>
              <div class="calculator__counter-controls">
                <button class="calculator__btn-control" @click="incrementMoveHours">+</button>
                <button class="calculator__btn-control" @click="decrementMoveHours">−</button>
              </div>
            </div>
          </div>
        </div>
        
        <div class="calculator__row">
          <div class="calculator__field">
            <label>Дополнительные услуги</label>
            <button class="calculator__select-button">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <rect x="3" y="3" width="7" height="7" stroke="#ED9121" stroke-width="2"/>
                <rect x="14" y="3" width="7" height="7" stroke="#ED9121" stroke-width="2"/>
                <rect x="3" y="14" width="7" height="7" stroke="#ED9121" stroke-width="2"/>
                <rect x="14" y="14" width="7" height="7" stroke="#ED9121" stroke-width="2"/>
              </svg>
              <span>Дополнительные услуги</span>
              <span class="calculator__badge">4</span>
            </button>
          </div>
          
          <div class="calculator__field">
            <label>Тип работ</label>
            <button class="calculator__select-button">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <path d="M12 2C6.48 2 2 6.48 2 12C2 17.52 6.48 22 12 22C17.52 22 22 17.52 22 12C22 6.48 17.52 2 12 2ZM12 20C7.59 20 4 16.41 4 12C4 7.59 7.59 4 12 4C16.41 4 20 7.59 20 12C20 16.41 16.41 20 12 20Z" fill="#ED9121"/>
                <path d="M10 8L16 12L10 16V8Z" fill="#ED9121"/>
              </svg>
              <span>Тип работ</span>
            </button>
          </div>
          
          <div class="calculator__field">
            <label>Выберите автомобиль</label>
            <button class="calculator__select-button">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <path d="M20 8H17V4H3C2.45 4 2 4.45 2 5V17H4C4 18.66 5.34 20 7 20C8.66 20 10 18.66 10 17H14C14 18.66 15.34 20 17 20C18.66 20 20 18.66 20 17H22V12L20 8ZM7 18C6.45 18 6 17.55 6 17C6 16.45 6.45 16 7 16C7.55 16 8 16.45 8 17C8 17.55 7.55 18 7 18ZM17 18C16.45 18 16 17.55 16 17C16 16.45 16.45 16 17 16C17.55 16 18 16.45 18 17C18 17.55 17.55 18 17 18ZM18 10.5L19.5 13H18V10.5Z" fill="#ED9121"/>
              </svg>
              <span>Выберите автомобиль</span>
              <svg class="calculator__arrow" width="16" height="16" viewBox="0 0 24 24" fill="none">
                <path d="M7 10L12 15L17 10" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>
        </div>
        
        <div class="calculator__checkbox-row">
          <label class="calculator__checkbox">
            <input type="checkbox" v-model="moveForm.intercity">
            <span class="calculator__checkbox-mark"></span>
            <span>Межгород</span>
          </label>
        </div>
        
        <div class="calculator__row">
          <div class="calculator__field">
            <input type="text" v-model="formData.name" placeholder="Имя" class="calculator__input-text">
          </div>
          <div class="calculator__field">
            <input type="tel" v-model="formData.phone" placeholder="+7" class="calculator__input-text" @input="formatPhone">
          </div>
          <button class="calculator__submit-btn" @click="calculate">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
              <rect x="4" y="2" width="16" height="20" rx="2" stroke="currentColor" stroke-width="2"/>
              <line x1="4" y1="8" x2="20" y2="8" stroke="currentColor" stroke-width="2"/>
              <line x1="8" y1="12" x2="8" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="12" y1="12" x2="12" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="16" y1="12" x2="16" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="8" y1="16" x2="8" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="12" y1="16" x2="12" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="16" y1="16" x2="16" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
            </svg>
            <span>Рассчитать стоимость</span>
          </button>
        </div>
      </div>
      
      <!-- Разнорабочие -->
      <div v-if="activeTab === 'workers'" class="calculator__form">
        <div class="calculator__row">
          <div class="calculator__field">
            <label>Кол-во рабочих</label>
            <div class="calculator__counter">
              <div class="calculator__counter-icon">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                  <path d="M12 12C14.21 12 16 10.21 16 8C16 5.79 14.21 4 12 4C9.79 4 8 5.79 8 8C8 10.21 9.79 12 12 12ZM12 14C9.33 14 4 15.34 4 18V20H20V18C20 15.34 14.67 14 12 14Z" fill="#ED9121"/>
                </svg>
              </div>
              <span class="calculator__counter-value">{{ workersForm.count }}</span>
              <div class="calculator__counter-controls">
                <button class="calculator__btn-control" @click="incrementWorkers">+</button>
                <button class="calculator__btn-control" @click="decrementWorkers">−</button>
              </div>
            </div>
          </div>
          
          <div class="calculator__field">
            <label>Дата/время</label>
            <div class="calculator__datetime">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <rect x="3" y="4" width="18" height="18" rx="2" stroke="#ED9121" stroke-width="2"/>
                <line x1="16" y1="2" x2="16" y2="6" stroke="#ED9121" stroke-width="2"/>
                <line x1="8" y1="2" x2="8" y2="6" stroke="#ED9121" stroke-width="2"/>
                <line x1="3" y1="10" x2="21" y2="10" stroke="#ED9121" stroke-width="2"/>
              </svg>
              <input type="datetime-local" v-model="workersForm.datetime" class="calculator__input">
            </div>
          </div>
          
          <div class="calculator__field">
            <label>Кол-во часов</label>
            <div class="calculator__counter">
              <div class="calculator__counter-icon">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                  <circle cx="12" cy="12" r="10" stroke="#ED9121" stroke-width="2"/>
                  <path d="M12 6V12L16 14" stroke="#ED9121" stroke-width="2" stroke-linecap="round"/>
                </svg>
              </div>
              <span class="calculator__counter-value">{{ workersForm.hours }}</span>
              <div class="calculator__counter-controls">
                <button class="calculator__btn-control" @click="incrementWorkerHours">+</button>
                <button class="calculator__btn-control" @click="decrementWorkerHours">−</button>
              </div>
            </div>
          </div>
        </div>
        
        <div class="calculator__row calculator__row--2cols">
          <div class="calculator__field">
            <label>Тип работ</label>
            <button class="calculator__select-button">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <path d="M12 2C6.48 2 2 6.48 2 12C2 17.52 6.48 22 12 22C17.52 22 22 17.52 22 12C22 6.48 17.52 2 12 2ZM12 20C7.59 20 4 16.41 4 12C4 7.59 7.59 4 12 4C16.41 4 20 7.59 20 12C20 16.41 16.41 20 12 20Z" fill="#ED9121"/>
                <path d="M10 8L16 12L10 16V8Z" fill="#ED9121"/>
              </svg>
              <span>Тип работ</span>
            </button>
          </div>
        </div>
        
        <div class="calculator__checkbox-row">
          <label class="calculator__checkbox">
            <input type="checkbox" v-model="workersForm.outsideCity">
            <span class="calculator__checkbox-mark"></span>
            <span>За городом</span>
          </label>
        </div>
        
        <div class="calculator__row">
          <div class="calculator__field">
            <input type="text" v-model="formData.name" placeholder="Имя" class="calculator__input-text">
          </div>
          <div class="calculator__field">
            <input type="tel" v-model="formData.phone" placeholder="+7" class="calculator__input-text" @input="formatPhone">
          </div>
          <button class="calculator__submit-btn" @click="calculate">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
              <rect x="4" y="2" width="16" height="20" rx="2" stroke="currentColor" stroke-width="2"/>
              <line x1="4" y1="8" x2="20" y2="8" stroke="currentColor" stroke-width="2"/>
              <line x1="8" y1="12" x2="8" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="12" y1="12" x2="12" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="16" y1="12" x2="16" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="8" y1="16" x2="8" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="12" y1="16" x2="12" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="16" y1="16" x2="16" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
            </svg>
            <span>Рассчитать стоимость</span>
          </button>
        </div>
      </div>
      
      <!-- Аутсорсинг -->
      <div v-if="activeTab === 'outsourcing'" class="calculator__form">
        <div class="calculator__row">
          <div class="calculator__field">
            <label>Кол-во персонала</label>
            <div class="calculator__counter">
              <div class="calculator__counter-icon">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                  <path d="M12 12C14.21 12 16 10.21 16 8C16 5.79 14.21 4 12 4C9.79 4 8 5.79 8 8C8 10.21 9.79 12 12 12ZM12 14C9.33 14 4 15.34 4 18V20H20V18C20 15.34 14.67 14 12 14Z" fill="#ED9121"/>
                </svg>
              </div>
              <span class="calculator__counter-value">{{ outsourcingForm.staff }}</span>
              <div class="calculator__counter-controls">
                <button class="calculator__btn-control" @click="incrementStaff">+</button>
                <button class="calculator__btn-control" @click="decrementStaff">−</button>
              </div>
            </div>
          </div>
          
          <div class="calculator__field">
            <label>Кол-во часов в смену</label>
            <div class="calculator__counter">
              <div class="calculator__counter-icon">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
                  <circle cx="12" cy="12" r="10" stroke="#ED9121" stroke-width="2"/>
                  <path d="M12 6V12L16 14" stroke="#ED9121" stroke-width="2" stroke-linecap="round"/>
                </svg>
              </div>
              <span class="calculator__counter-value">{{ outsourcingForm.hoursPerShift }}</span>
              <div class="calculator__counter-controls">
                <button class="calculator__btn-control" @click="incrementHoursPerShift">+</button>
                <button class="calculator__btn-control" @click="decrementHoursPerShift">−</button>
              </div>
            </div>
          </div>
          
          <div class="calculator__field">
            <label>Кол-во рабочих дней в неделю</label>
            <button class="calculator__select-button">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <rect x="3" y="4" width="18" height="18" rx="2" stroke="#ED9121" stroke-width="2"/>
                <line x1="16" y1="2" x2="16" y2="6" stroke="#ED9121" stroke-width="2"/>
                <line x1="8" y1="2" x2="8" y2="6" stroke="#ED9121" stroke-width="2"/>
                <line x1="3" y1="10" x2="21" y2="10" stroke="#ED9121" stroke-width="2"/>
              </svg>
              <span>{{ outsourcingForm.workDays }}</span>
              <svg class="calculator__arrow" width="16" height="16" viewBox="0 0 24 24" fill="none">
                <path d="M7 10L12 15L17 10" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>
        </div>
        
        <div class="calculator__row calculator__row--2cols">
          <div class="calculator__field">
            <label>Специальность</label>
            <button class="calculator__select-button">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <path d="M12 2C6.48 2 2 6.48 2 12C2 17.52 6.48 22 12 22C17.52 22 22 17.52 22 12C22 6.48 17.52 2 12 2ZM12 20C7.59 20 4 16.41 4 12C4 7.59 7.59 4 12 4C16.41 4 20 7.59 20 12C20 16.41 16.41 20 12 20Z" fill="#ED9121"/>
                <path d="M10 8L16 12L10 16V8Z" fill="#ED9121"/>
              </svg>
              <span>Специальность</span>
              <svg class="calculator__arrow" width="16" height="16" viewBox="0 0 24 24" fill="none">
                <path d="M7 10L12 15L17 10" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>
          
          <div class="calculator__field">
            <label>Питание</label>
            <button class="calculator__select-button">
              <svg class="calculator__field-icon" width="24" height="24" viewBox="0 0 24 24" fill="none">
                <path d="M11 9H9V2H7V9H5V2H3V9C3 11.21 4.79 13 7 13H9C11.21 13 13 11.21 13 9V2H11V9ZM16 13C18.21 13 20 11.21 20 9V2H18V9H16V2H14V9C14 11.21 15.79 13 18 13ZM12 17C7.58 17 4 18.79 4 21V22H20V21C20 18.79 16.42 17 12 17Z" fill="#ED9121"/>
              </svg>
              <span>Питание</span>
              <svg class="calculator__arrow" width="16" height="16" viewBox="0 0 24 24" fill="none">
                <path d="M7 10L12 15L17 10" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              </svg>
            </button>
          </div>
        </div>
        
        <div class="calculator__row calculator__row--radio">
          <div class="calculator__radio-group">
            <label class="calculator__radio-label">Пол</label>
            <div class="calculator__radio-options">
              <label class="calculator__radio">
                <input type="radio" name="gender" value="any" v-model="outsourcingForm.gender">
                <span class="calculator__radio-mark"></span>
                <span>Не имеет значения</span>
              </label>
              <label class="calculator__radio">
                <input type="radio" name="gender" value="male" v-model="outsourcingForm.gender">
                <span class="calculator__radio-mark"></span>
                <span>Мужской</span>
              </label>
              <label class="calculator__radio">
                <input type="radio" name="gender" value="female" v-model="outsourcingForm.gender">
                <span class="calculator__radio-mark"></span>
                <span>Женский</span>
              </label>
            </div>
          </div>
          
          <div class="calculator__radio-group">
            <label class="calculator__radio-label">Возраст</label>
            <div class="calculator__radio-options">
              <label class="calculator__radio">
                <input type="radio" name="age" value="45" v-model="outsourcingForm.age">
                <span class="calculator__radio-mark"></span>
                <span>до 45 лет</span>
              </label>
              <label class="calculator__radio">
                <input type="radio" name="age" value="30" v-model="outsourcingForm.age">
                <span class="calculator__radio-mark"></span>
                <span>до 30 лет</span>
              </label>
              <label class="calculator__radio">
                <input type="radio" name="age" value="any" v-model="outsourcingForm.age">
                <span class="calculator__radio-mark"></span>
                <span>без ограничений</span>
              </label>
            </div>
          </div>
        </div>
        
        <div class="calculator__row calculator__row--radio">
          <div class="calculator__radio-group">
            <label class="calculator__radio-label">Трансфер до объекта предоставляет</label>
            <div class="calculator__radio-options">
              <label class="calculator__radio">
                <input type="radio" name="transfer" value="none" v-model="outsourcingForm.transfer">
                <span class="calculator__radio-mark"></span>
                <span>не требуется</span>
              </label>
              <label class="calculator__radio">
                <input type="radio" name="transfer" value="client" v-model="outsourcingForm.transfer">
                <span class="calculator__radio-mark"></span>
                <span>заказчик</span>
              </label>
              <label class="calculator__radio">
                <input type="radio" name="transfer" value="provider" v-model="outsourcingForm.transfer">
                <span class="calculator__radio-mark"></span>
                <span>исполнитель</span>
              </label>
            </div>
          </div>
          
          <div class="calculator__radio-group">
            <label class="calculator__radio-label">Медицинские книжки работникам?</label>
            <div class="calculator__radio-options">
              <label class="calculator__radio">
                <input type="checkbox" v-model="outsourcingForm.medicalBooks">
                <span class="calculator__checkbox-mark"></span>
                <span>требуются</span>
              </label>
            </div>
          </div>
        </div>
        
        <div class="calculator__row">
          <div class="calculator__field">
            <input type="text" v-model="formData.name" placeholder="Имя" class="calculator__input-text">
          </div>
          <div class="calculator__field">
            <input type="tel" v-model="formData.phone" placeholder="+7" class="calculator__input-text" @input="formatPhone">
          </div>
          <button class="calculator__submit-btn" @click="calculate">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
              <rect x="4" y="2" width="16" height="20" rx="2" stroke="currentColor" stroke-width="2"/>
              <line x1="4" y1="8" x2="20" y2="8" stroke="currentColor" stroke-width="2"/>
              <line x1="8" y1="12" x2="8" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="12" y1="12" x2="12" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="16" y1="12" x2="16" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="8" y1="16" x2="8" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="12" y1="16" x2="12" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
              <line x1="16" y1="16" x2="16" y2="16" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
            </svg>
            <span>Рассчитать стоимость</span>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const tabs = [
  { id: 'loaders', name: 'Грузчики' },
  { id: 'rigging', name: 'Такелаж' },
  { id: 'move', name: 'Переезд' },
  { id: 'workers', name: 'Разнорабочие' },
  { id: 'outsourcing', name: 'Аутсорсинг' }
]

const activeTab = ref('loaders')
const formData = ref({ name: '', phone: '' })

const loadersForm = ref({ count: 2, hours: 10, datetime: '', outsideCity: false })
const riggingForm = ref({ weight: 2, datetime: '', transport: false })
const moveForm = ref({ loaders: 2, hours: 10, datetime: '', intercity: false })
const workersForm = ref({ count: 2, hours: 10, datetime: '', outsideCity: false })
const outsourcingForm = ref({ 
  staff: 2, hoursPerShift: 2, workDays: 2, 
  gender: 'any', age: '45', transfer: 'client', medicalBooks: true 
})

// Функции для Грузчиков
const incrementLoaders = () => loadersForm.value.count++
const decrementLoaders = () => { if(loadersForm.value.count > 1) loadersForm.value.count-- }
const incrementLoaderHours = () => loadersForm.value.hours++
const decrementLoaderHours = () => { if(loadersForm.value.hours > 1) loadersForm.value.hours-- }

// Функции для Такелажа
const incrementWeight = () => riggingForm.value.weight++
const decrementWeight = () => { if(riggingForm.value.weight > 1) riggingForm.value.weight-- }

// Функции для Переезда
const incrementMoveLoaders = () => moveForm.value.loaders++
const decrementMoveLoaders = () => { if(moveForm.value.loaders > 1) moveForm.value.loaders-- }
const incrementMoveHours = () => moveForm.value.hours++
const decrementMoveHours = () => { if(moveForm.value.hours > 1) moveForm.value.hours-- }

// Функции для Разнорабочих
const incrementWorkers = () => workersForm.value.count++
const decrementWorkers = () => { if(workersForm.value.count > 1) workersForm.value.count-- }
const incrementWorkerHours = () => workersForm.value.hours++
const decrementWorkerHours = () => { if(workersForm.value.hours > 1) workersForm.value.hours-- }

// Функции для Аутсорсинга
const incrementStaff = () => outsourcingForm.value.staff++
const decrementStaff = () => { if(outsourcingForm.value.staff > 1) outsourcingForm.value.staff-- }
const incrementHoursPerShift = () => outsourcingForm.value.hoursPerShift++
const decrementHoursPerShift = () => { if(outsourcingForm.value.hoursPerShift > 1) outsourcingForm.value.hoursPerShift-- }

const formatPhone = () => {
  let value = formData.value.phone.replace(/\D/g, '')
  if (value.length > 0) {
    if (value[0] === '7' || value[0] === '8') value = value.substring(1)
    let formatted = '+7'
    if (value.length > 0) formatted += ' (' + value.substring(0, 3)
    if (value.length >= 3) formatted += ') ' + value.substring(3, 6)
    if (value.length >= 6) formatted += '-' + value.substring(6, 8)
    if (value.length >= 8) formatted += '-' + value.substring(8, 10)
    formData.value.phone = formatted
  }
}

const calculate = () => {
  if (!formData.value.name || !formData.value.phone) {
    alert('Пожалуйста, заполните имя и телефон')
    return
  }
  alert(`Заявка отправлена! Мы перезвоним вам на номер ${formData.value.phone}`)
}
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.calculator {
  background: #1A1A1A;
  color: $white;
  padding: 80px 0;
  position: relative;
  overflow: hidden;
  
  &::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0; bottom: 0;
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
    margin-bottom: 16px;
    color: $white;
    position: relative;
    z-index: 1;
  }
  
  &__subtitle {
    text-align: center;
    max-width: 700px;
    margin: 0 auto 40px;
    font-size: 16px;
    line-height: 1.6;
    position: relative;
    z-index: 1;
  }
  
  &__discount {
    background: #ED9121;
    padding: 4px 12px;
    border-radius: 12px;
    font-weight: 700;
    color: $white;
  }
  
  &__tabs {
    display: flex;
    justify-content: center;
    gap: 24px;
    margin-bottom: 40px;
    position: relative;
    z-index: 1;
    flex-wrap: wrap;
  }
  
  &__tab {
    background: none;
    border: none;
    color: rgba(255, 255, 255, 0.6);
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    font-weight: 500;
    padding: 8px 4px;
    cursor: pointer;
    transition: all 0.3s;
    border-bottom: 2px dashed transparent;
    
    &:hover { color: $white; }
    
    &--active {
      color: #ED9121;
      border-bottom-color: #ED9121;
      font-weight: 600;
    }
  }
  
  &__form {
    max-width: 1100px;
    margin: 0 auto;
    position: relative;
    z-index: 1;
  }
  
  &__row {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-bottom: 20px;
    
    &--2cols { grid-template-columns: repeat(2, 1fr); }
    &--3cols { grid-template-columns: repeat(3, 1fr); }
    
    @media (max-width: 768px) { grid-template-columns: 1fr; }
  }
  
  &__field {
    display: flex;
    flex-direction: column;
    gap: 8px;
    
    label {
      font-size: 13px;
      color: rgba(255, 255, 255, 0.6);
      font-weight: 500;
    }
  }
  
  &__counter {
    background: $white;
    border-radius: 16px;
    padding: 16px 20px;
    display: flex;
    align-items: center;
    gap: 16px;
    height: 70px;
    
    &-icon { display: flex; align-items: center; }
    
    &-value {
      flex: 1;
      font-size: 20px;
      font-weight: 700;
      color: #000000;
    }
    
    &-controls {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
  }
  
  &__btn-control {
    width: 32px;
    height: 32px;
    border-radius: 50%;
    border: none;
    background: #F0F0F0;
    cursor: pointer;
    font-size: 18px;
    font-weight: 700;
    color: #000000;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s;
    
    &:hover {
      background: #ED9121;
      color: $white;
    }
  }
  
  &__datetime {
    background: $white;
    border-radius: 16px;
    height: 70px;
    display: flex;
    align-items: center;
    padding: 0 20px;
    gap: 12px;
    
    input[type="datetime-local"] {
      border: none;
      background: transparent;
      font-size: 16px;
      color: #000000;
      flex: 1;
      outline: none;
      font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    }
  }
  
  &__field-icon { flex-shrink: 0; }
  
  &__select-button {
    background: $white;
    border: none;
    border-radius: 16px;
    padding: 0 20px;
    height: 70px;
    display: flex;
    align-items: center;
    gap: 12px;
    cursor: pointer;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    color: #000000;
    transition: all 0.3s;
    
    span { flex: 1; text-align: left; }
    
    &:hover { background: #F5F5F5; }
  }
  
  &__badge {
    background: #ED9121;
    color: $white;
    width: 28px;
    height: 28px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 14px;
    font-weight: 700;
    flex-shrink: 0;
  }
  
  &__arrow { color: #999; flex-shrink: 0; }
  
  &__input-text {
    background: $white;
    border: none;
    border-radius: 16px;
    padding: 0 24px;
    height: 70px;
    font-size: 16px;
    color: #000000;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    outline: none;
    width: 100%;
    box-sizing: border-box;
    
    &::placeholder { color: #999; }
  }
  
  &__submit-btn {
    background: #ED9121;
    border: none;
    border-radius: 100px;
    padding: 0 32px;
    height: 70px;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 12px;
    cursor: pointer;
    font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
    font-size: 16px;
    font-weight: 600;
    color: $white;
    transition: all 0.3s;
    
    &:hover {
      background: adjust-color(#ED9121, $lightness: -10%);
      transform: translateY(-2px);
      box-shadow: 0 4px 12px rgba(237, 145, 33, 0.4);
    }
  }
  
  &__checkbox-row {
    margin-bottom: 20px;
    
    &--align {
      display: flex;
      align-items: flex-end;
      padding-bottom: 8px;
    }
  }
  
  &__checkbox {
    display: flex;
    align-items: center;
    gap: 10px;
    cursor: pointer;
    font-size: 14px;
    color: rgba(255, 255, 255, 0.8);
    
    input { display: none; }
    
    &-mark {
      width: 20px;
      height: 20px;
      border-radius: 4px;
      border: 2px solid rgba(255, 255, 255, 0.4);
      display: flex;
      align-items: center;
      justify-content: center;
      transition: all 0.3s;
      flex-shrink: 0;
    }
    
    input:checked + &-mark {
      background: #ED9121;
      border-color: #ED9121;
      
      &::after {
        content: '✓';
        color: white;
        font-size: 12px;
        font-weight: 700;
      }
    }
  }
  
  &__radio-group {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  
  &__radio-label {
    font-size: 14px;
    font-weight: 600;
    color: $white;
  }
  
  &__radio-options {
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
  }
  
  &__radio {
    display: flex;
    align-items: center;
    gap: 8px;
    cursor: pointer;
    font-size: 14px;
    color: rgba(255, 255, 255, 0.8);
    
    input { display: none; }
    
    &-mark {
      width: 20px;
      height: 20px;
      border-radius: 50%;
      border: 2px solid rgba(255, 255, 255, 0.4);
      display: flex;
      align-items: center;
      justify-content: center;
      transition: all 0.3s;
      flex-shrink: 0;
    }
    
    input:checked + &-mark {
      border-color: #ED9121;
      
      &::after {
        content: '';
        width: 10px;
        height: 10px;
        border-radius: 50%;
        background: #ED9121;
      }
    }
  }
  
  &__row--radio {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 32px;
    margin-bottom: 20px;
    
    @media (max-width: 768px) { grid-template-columns: 1fr; }
  }
}
</style>