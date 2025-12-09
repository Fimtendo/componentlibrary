<script setup lang="ts">
import { ref, computed } from 'vue';

// State
const hue = ref<number>(0);
const saturation = ref<number>(100);
const brightness = ref<number>(100);

// Computed properties
const hexColor = computed(() => {
  return hsvToHex(hue.value, saturation.value, brightness.value);
});

const rgbColor = computed(() => {
  return hexToRgb(hexColor.value);
});

// Convert HSV to Hex
function hsvToHex(h: number, s: number, v: number): string {
  const c = (v / 100) * (s / 100);
  const x = c * (1 - Math.abs(((h / 60) % 2) - 1));
  const m = v / 100 - c;

  let r = 0, g = 0, b = 0;

  if (h < 60) {
    r = c;
    g = x;
    b = 0;
  } else if (h < 120) {
    r = x;
    g = c;
    b = 0;
  } else if (h < 180) {
    r = 0;
    g = c;
    b = x;
  } else if (h < 240) {
    r = 0;
    g = x;
    b = c;
  } else if (h < 300) {
    r = x;
    g = 0;
    b = c;
  } else {
    r = c;
    g = 0;
    b = x;
  }

  const toHex = (n: number) => {
    const hex = Math.round((n + m) * 255).toString(16);
    return hex.length === 1 ? '0' + hex : hex;
  };

  return '#' + toHex(r) + toHex(g) + toHex(b);
}

// Convert Hex to RGB
function hexToRgb(hex: string): { r: number; g: number; b: number } {
  const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex);
  return result ? {
    r: parseInt(result[1]!, 16),
    g: parseInt(result[2]!, 16),
    b: parseInt(result[3]!, 16)
  } : { r: 0, g: 0, b: 0 };
}

// Get background gradient for saturation/brightness picker
const gradientBackground = computed(() => {
  const baseColor = hsvToHex(hue.value, 100, 100);
  return `linear-gradient(135deg, white, ${baseColor})`;
});

// Get background for hue slider
const hueGradient = `linear-gradient(to right, 
  #ff0000 0%, 
  #ffff00 17%, 
  #00ff00 33%, 
  #00ffff 50%, 
  #0000ff 67%, 
  #ff00ff 83%, 
  #ff0000 100%)`;
</script>

<template>
  <div class="color-picker">
    <!-- Color Preview -->
    <div class="color-picker__preview-section">
      <div 
        class="color-picker__preview"
        :style="{ backgroundColor: hexColor }"
      ></div>
      <div class="color-picker__value-display">
        <div class="color-picker__value-item">
          <span class="color-picker__value-label">HEX</span>
          <span class="color-picker__value-text">{{ hexColor }}</span>
        </div>
        <div class="color-picker__value-item">
          <span class="color-picker__value-label">RGB</span>
          <span class="color-picker__value-text">{{ rgbColor.r }}, {{ rgbColor.g }}, {{ rgbColor.b }}</span>
        </div>
      </div>
    </div>

    <!-- Hue Slider -->
    <div class="color-picker__control">
      <label class="color-picker__control-label">Hue</label>
      <div class="color-picker__slider-track" :style="{ background: hueGradient }">
        <input 
          v-model.number="hue"
          type="range" 
          class="color-picker__slider-input"
          min="0" 
          max="360"
        />
      </div>
      <span class="color-picker__value-badge">{{ Math.round(hue) }}°</span>
    </div>

    <!-- Saturation Slider -->
    <div class="color-picker__control">
      <label class="color-picker__control-label">Saturation</label>
      <div 
        class="color-picker__slider-track"
        :style="{ 
          background: `linear-gradient(to right, 
            hsl(${hue}, 0%, ${brightness}%), 
            hsl(${hue}, 100%, ${brightness}%))` 
        }"
      >
        <input 
          v-model.number="saturation"
          type="range" 
          class="color-picker__slider-input"
          min="0" 
          max="100"
        />
      </div>
      <span class="color-picker__value-badge">{{ Math.round(saturation) }}%</span>
    </div>

    <!-- Brightness Slider -->
    <div class="color-picker__control">
      <label class="color-picker__control-label">Brightness</label>
      <div 
        class="color-picker__slider-track"
        :style="{ 
          background: `linear-gradient(to right, 
            hsl(${hue}, ${saturation}%, 0%), 
            hsl(${hue}, ${saturation}%, 100%))` 
        }"
      >
        <input 
          v-model.number="brightness"
          type="range" 
          class="color-picker__slider-input"
          min="0" 
          max="100"
        />
      </div>
      <span class="color-picker__value-badge">{{ Math.round(brightness) }}%</span>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.color-picker {
  display: flex;
  flex-direction: column;
  gap: 16px;
  width: 100%;

  &__preview-section {
    display: flex;
    gap: 12px;
    align-items: center;
  }

  &__preview {
    width: 60px;
    height: 60px;
    border-radius: 4px;
    border: 2px solid #444;
    flex-shrink: 0;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
  }

  &__value-display {
    display: flex;
    flex-direction: column;
    gap: 6px;
    flex: 1;
  }

  &__value-item {
    display: flex;
    flex-direction: column;
    gap: 2px;
  }

  &__value-label {
    font-size: 11px;
    color: #888;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  &__value-text {
    font-family: monospace;
    font-size: 13px;
    color: #ffffff;
    font-weight: 600;
  }

  &__control {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  &__control-label {
    font-size: 12px;
    color: #aaa;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    font-weight: 600;
  }

  &__slider-track {
    position: relative;
    height: 24px;
    border-radius: 4px;
    border: 1px solid #444;
    overflow: hidden;
    display: flex;
    align-items: center;
  }

  &__slider-input {
    width: 100%;
    height: 100%;
    margin: 0;
    padding: 0;
    cursor: pointer;
    -webkit-appearance: none;
    appearance: none;
    background: transparent;
    border: none;

    &::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: #ffffff;
      border: 2px solid #333;
      cursor: pointer;
      box-shadow: 0 0 6px rgba(0, 0, 0, 0.5);
      transition: all 0.1s ease;

      &:hover {
        box-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
      }

      &:active {
        transform: scale(1.1);
      }
    }

    &::-moz-range-thumb {
      width: 20px;
      height: 20px;
      border-radius: 50%;
      background: #ffffff;
      border: 2px solid #333;
      cursor: pointer;
      box-shadow: 0 0 6px rgba(0, 0, 0, 0.5);
      transition: all 0.1s ease;

      &:hover {
        box-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
      }

      &:active {
        transform: scale(1.1);
      }
    }
  }

  &__value-badge {
    font-size: 12px;
    color: #6d98c2;
    font-weight: 600;
  }
}
</style>