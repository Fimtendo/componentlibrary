<script setup lang="ts">
import { ref, computed } from 'vue';

// State
const selectedColor = ref<string>('#6d98c2');

// Computed properties
const isValidHex = computed(() => {
  return /^#[0-9A-F]{6}$/i.test(selectedColor.value);
});

// Predefined color palette
const colorPalette = [
  '#FF6B6B', '#FFA500', '#FFD93D', '#6BCB77', '#4D96FF',
  '#9D84B7', '#FF1493', '#00CED1', '#32CD32', '#FF4500',
  '#1E90FF', '#FFB6C1', '#00FA9A', '#FF69B4', '#3CB371',
  '#DC143C', '#FF8C00', '#20B2AA', '#9370DB', '#00BFFF'
];

// Methods
const updateColor = (color: string) => {
  selectedColor.value = color;
};

const handleInputChange = (event: Event) => {
  const target = event.target as HTMLInputElement;
  const value = target.value;
  
  if (value.startsWith('#')) {
    selectedColor.value = value.toUpperCase();
  } else {
    selectedColor.value = '#' + value.toUpperCase();
  }
};
</script>

<template>
  <div class="color-picker">
    <div class="color-picker__header">
      <div 
        class="color-picker__preview" 
        :style="{ backgroundColor: isValidHex ? selectedColor : '#cccccc' }"
      ></div>
      
      <input 
        type="text" 
        class="color-picker__input"
        :value="selectedColor"
        @input="handleInputChange"
        placeholder="#000000"
        maxlength="7"
      />
    </div>

    <div class="color-picker__palette">
      <button 
        v-for="color in colorPalette"
        :key="color"
        class="color-picker__palette-item"
        :style="{ backgroundColor: color }"
        :title="color"
        @click="updateColor(color)"
        :class="{ 'color-picker__palette-item--active': selectedColor === color }"
      ></button>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.color-picker {
  display: flex;
  flex-direction: column;
  gap: 16px;

  &__header {
    display: flex;
    gap: 12px;
    align-items: center;
  }

  &__preview {
    width: 50px;
    height: 50px;
    border-radius: 4px;
    border: 2px solid #444;
    flex-shrink: 0;
  }

  &__input {
    flex: 1;
    padding: 8px 12px;
    font-size: 14px;
    background-color: #2a2a2a;
    color: #ffffff;
    border: 1px solid #444;
    border-radius: 4px;
    font-family: monospace;
    text-transform: uppercase;

    &:focus {
      outline: none;
      border-color: #6d98c2;
    }
  }

  &__palette {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 8px;
  }

  &__palette-item {
    aspect-ratio: 1;
    border: 2px solid #444;
    border-radius: 4px;
    cursor: pointer;
    transition: all 0.2s ease;
    padding: 0;

    &:hover {
      transform: scale(1.1);
      border-color: #6d98c2;
    }

    &--active {
      border-color: #ffffff;
      box-shadow: 0 0 8px rgba(255, 255, 255, 0.5);
    }
  }
}
</style>
