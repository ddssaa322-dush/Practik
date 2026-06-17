<template>
  <section class="video-block">
    <div class="container">
      <div class="video-block__wrapper">
        <img 
          src="@/assets/images/video-thumbnail.png" 
          alt="Видео о компании"
          class="video-block__image"
        >
        <button class="video-block__play" @click="playVideo">
          <svg width="32" height="32" viewBox="0 0 24 24" fill="white">
            <path d="M8 5v14l11-7z"/>
          </svg>
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
const playVideo = () => {
  // Здесь можно добавить логику открытия видео
  console.log('Play video')
}
</script>

<style lang="scss" scoped>
@import '@/assets/scss/variables';

.video-block {
  padding: 60px 0;
  background: $gray-light;
  
  &__wrapper {
    position: relative;
    max-width: 1200px;
    margin: 0 auto;
    border-radius: 16px;
    overflow: hidden;
  }
  
  &__image {
    width: 100%;
    height: auto;
    display: block;
    border-radius: 16px;
  }
  
  &__play {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 80px;
    height: 80px;
    background: $primary-orange;
    border: none;
    border-radius: 50%;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s;
    box-shadow: 0 4px 20px rgba(237, 145, 33, 0.4);
    
    &:hover {
      transform: translate(-50%, -50%) scale(1.1);
      background: darken($primary-orange, 10%);
    }
  }
}
</style>