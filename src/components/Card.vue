

<style scoped>
    .card {
        width: 50px;
        height: 50px;
        background-color: #9e70da;
        color: white;
    }
</style>
<template>
  <div class="card" :class="{ flipped: isFlipped }" @click="$emit('click')">
    <div class="card-inner">
      <div class="card-front"></div>
      <div class="card-back">{{ value }}</div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  value: [String, Number],
})

const isFlipped = computed(() => props.value !== '?')
</script>

<style scoped>
.card {
  width: 80px;
  height: 80px;
  perspective: 1000px;
  cursor: pointer;
}

.card-inner {
  width: 100%;
  height: 100%;
  transition: transform 0.6s;
  transform-style: preserve-3d;
  position: relative;
}

.card.flipped .card-inner {
  transform: rotateY(180deg);
}

.card-front,
.card-back {
  position: absolute;
  width: 100%;
  height: 100%;
  backface-visibility: hidden;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 28px;
  border-radius: 10px;
  box-shadow: 0 0 5px rgba(0, 0, 0, 0.2);
}

.card-front {
  background: #9e70da;
  color: white;
}

.card-back {
  background:  var(--bg-color);
  color: var(--text-color);
  transform: rotateY(180deg);
}
</style>
