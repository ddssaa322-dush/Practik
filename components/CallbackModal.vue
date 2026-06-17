<template>
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="isOpen" class="modal-overlay" @click="closeModal">
        <div class="modal-container" @click.stop>
          <button class="modal-close" @click="closeModal">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none">
              <path d="M18 6L6 18M6 6L18 18" stroke="#999" stroke-width="2" stroke-linecap="round"/>
            </svg>
          </button>
          
          <h2 class="modal-title">{{ title }}</h2>
          
          <form class="modal-form" @submit.prevent="submitForm">
            <input 
              type="text" 
              v-model="formData.name" 
              placeholder="Имя" 
              class="modal-input"
              required
            >
            <input 
              type="tel" 
              v-model="formData.phone" 
              placeholder="Телефон" 
              class="modal-input"
              @input="formatPhone"
              required
            >
            <button type="submit" class="modal-submit">
              Отправить
            </button>
            <p class="modal-privacy">
              Отправляя заявку, вы соглашаетесь с 
              <a href="/privacy" class="modal-privacy__link">политикой обработки персональных данных</a>
            </p>
          </form>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  isOpen: Boolean,
  title: {
    type: String,
    default: 'Заказать консультацию'
  }
})

const emit = defineEmits(['close', 'submit'])

const formData = ref({
  name: '',
  phone: ''
})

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

const closeModal = () => {
  emit('close')
  formData.value.name = ''
  formData.value.phone = ''
}

const submitForm = () => {
  if (!formData.value.name || !formData.value.phone) {
    alert('Пожалуйста, заполните все поля')
    return
  }
  
  emit('submit', formData.value)
  
  // Здесь можно добавить отправку данных на сервер
  console.log('Form submitted:', formData.value)
  
  alert('Спасибо! Мы перезвоним вам в ближайшее время.')
  closeModal()
}

// Закрытие по Escape
watch(() => props.isOpen, (newVal) => {
  if (newVal) {
    document.addEventListener('keydown', handleEscape)
    document.body.style.overflow = 'hidden'
  } else {
    document.removeEventListener('keydown', handleEscape)
    document.body.style.overflow = ''
  }
})

const handleEscape = (e) => {
  if (e.key === 'Escape') {
    closeModal()
  }
}
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10000;
  padding: 20px;
}

.modal-container {
  background: $white;
  border-radius: 20px;
  padding: 40px;
  max-width: 500px;
  width: 100%;
  position: relative;
  animation: slideUp 0.3s ease;
}

.modal-close {
  position: absolute;
  top: 20px;
  right: 20px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 8px;
  transition: transform 0.3s;
  
  &:hover {
    transform: rotate(90deg);
  }
}

.modal-title {
  font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
  font-weight: 700;
  font-size: 28px;
  text-align: center;
  margin-bottom: 32px;
  color: #000000;
}

.modal-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.modal-input {
  width: 100%;
  padding: 18px 24px;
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

.modal-submit {
  width: 100%;
  padding: 18px 32px;
  background: #ED9121;
  color: $white;
  border: none;
  border-radius: 100px;
  font-family: 'Euclid Circular A', 'Inter', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  
  &:hover {
    background: #c97818;
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(237, 145, 33, 0.4);
  }
}

.modal-privacy {
  font-size: 13px;
  color: #999;
  text-align: center;
  line-height: 1.5;
  
  &__link {
    color: #999;
    text-decoration: underline;
    
    &:hover {
      color: #ED9121;
    }
  }
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(50px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-active .modal-container,
.modal-leave-active .modal-container {
  transition: transform 0.3s ease;
}

.modal-enter-from .modal-container,
.modal-leave-to .modal-container {
  transform: translateY(50px);
}

@media (max-width: 768px) {
  .modal-container {
    padding: 32px 24px;
  }
  
  .modal-title {
    font-size: 24px;
  }
}
</style>