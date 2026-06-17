<template>
  <div>
    <NuxtPage />
    <CallbackModal 
      :is-open="isCallbackModalOpen" 
      :title="modalTitle"
      @close="closeCallbackModal"
      @submit="handleCallbackSubmit"
    />
  </div>
</template>

<script setup>
import { ref, provide } from 'vue'

const isCallbackModalOpen = ref(false)
const modalTitle = ref('Заказать консультацию')

const openCallbackModal = (title = 'Заказать консультацию') => {
  modalTitle.value = title
  isCallbackModalOpen.value = true
}

const closeCallbackModal = () => {
  isCallbackModalOpen.value = false
}

const handleCallbackSubmit = (data) => {
  console.log('Callback submitted:', data)
  // Здесь обработка данных формы
}

// Предоставляем методы всем компонентам
provide('openCallbackModal', openCallbackModal)
</script>