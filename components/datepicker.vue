<script setup lang="ts">
import { ref, computed } from 'vue';

// State
const selectedDate = ref<Date>(new Date());
const currentMonth = ref<Date>(new Date());

// Computed properties
const formattedDate = computed(() => {
  return selectedDate.value.toLocaleDateString('en-US', {
    weekday: 'long',
    year: 'numeric',
    month: 'long',
    day: 'numeric'
  });
});

const monthYear = computed(() => {
  return currentMonth.value.toLocaleDateString('en-US', {
    month: 'long',
    year: 'numeric'
  });
});

const daysInMonth = computed(() => {
  const year = currentMonth.value.getFullYear();
  const month = currentMonth.value.getMonth();
  const firstDay = new Date(year, month, 1);
  const lastDay = new Date(year, month + 1, 0);
  
  // Get the day of week the month starts on (0 = Sunday)
  const startingDayOfWeek = firstDay.getDay();
  const numberOfDays = lastDay.getDate();
  
  const days: (number | null)[] = [];
  
  // Fill in empty spaces before month starts
  for (let i = 0; i < startingDayOfWeek; i++) {
    days.push(null);
  }
  
  // Fill in days of month
  for (let i = 1; i <= numberOfDays; i++) {
    days.push(i);
  }
  
  return days;
});

const weekDays = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'];

// Methods
const previousMonth = () => {
  currentMonth.value = new Date(
    currentMonth.value.getFullYear(),
    currentMonth.value.getMonth() - 1,
    1
  );
};

const nextMonth = () => {
  currentMonth.value = new Date(
    currentMonth.value.getFullYear(),
    currentMonth.value.getMonth() + 1,
    1
  );
};

const selectDate = (day: number) => {
  selectedDate.value = new Date(
    currentMonth.value.getFullYear(),
    currentMonth.value.getMonth(),
    day
  );
};

const isToday = (day: number | null): boolean => {
  if (day === null) return false;
  const today = new Date();
  return (
    day === today.getDate() &&
    currentMonth.value.getMonth() === today.getMonth() &&
    currentMonth.value.getFullYear() === today.getFullYear()
  );
};

const isSelected = (day: number | null): boolean => {
  if (day === null) return false;
  return (
    day === selectedDate.value.getDate() &&
    currentMonth.value.getMonth() === selectedDate.value.getMonth() &&
    currentMonth.value.getFullYear() === selectedDate.value.getFullYear()
  );
};
</script>

<template>
  <div class="date-picker">
    <!-- Selected Date Display -->
    <div class="date-picker__header">
      <p class="date-picker__selected-date">{{ formattedDate }}</p>
    </div>

    <!-- Calendar -->
    <div class="date-picker__calendar">
      <!-- Month/Year Navigation -->
      <div class="date-picker__controls">
        <button class="date-picker__nav-button" @click="previousMonth">‹</button>
        <h3 class="date-picker__month-year">{{ monthYear }}</h3>
        <button class="date-picker__nav-button" @click="nextMonth">›</button>
      </div>

      <!-- Weekday Headers -->
      <div class="date-picker__weekdays">
        <div v-for="day in weekDays" :key="day" class="date-picker__weekday">
          {{ day }}
        </div>
      </div>

      <!-- Days Grid -->
      <div class="date-picker__days">
        <button 
          v-for="(day, index) in daysInMonth" 
          :key="index"
          class="date-picker__day"
          :class="{
            'date-picker__day--empty': day === null,
            'date-picker__day--selected': isSelected(day),
            'date-picker__day--today': isToday(day)
          }"
          @click="day !== null && selectDate(day)"
          :disabled="day === null"
        >
          {{ day }}
        </button>
      </div>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.date-picker {
  display: flex;
  flex-direction: column;
  gap: 16px;
  width: 100%;
  max-width: 300px;
  margin: 0 auto;

  &__header {
    background-color: #2a2a2a;
    padding: 16px;
    border-radius: 8px;
    text-align: center;
  }

  &__selected-date {
    margin: 0;
    font-size: 16px;
    font-weight: 600;
    color: #6d98c2;
  }

  &__calendar {
    background-color: #2a2a2a;
    border-radius: 8px;
    padding: 16px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  &__controls {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
  }

  &__nav-button {
    background-color: transparent;
    border: 1px solid #444;
    color: #ffffff;
    font-size: 20px;
    width: 32px;
    height: 32px;
    border-radius: 4px;
    cursor: pointer;
    transition: all 0.2s ease;

    &:hover {
      border-color: #6d98c2;
      color: #6d98c2;
    }
  }

  &__month-year {
    margin: 0;
    font-size: 16px;
    font-weight: 600;
    color: #ffffff;
    flex: 1;
    text-align: center;
  }

  &__weekdays {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 4px;
  }

  &__weekday {
    text-align: center;
    font-size: 12px;
    font-weight: 600;
    color: #888;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    padding: 8px 0;
  }

  &__days {
    display: grid;
    grid-template-columns: repeat(7, 1fr);
    gap: 4px;
  }

  &__day {
    aspect-ratio: 1;
    border: 1px solid #444;
    background-color: transparent;
    color: #ffffff;
    font-size: 14px;
    border-radius: 4px;
    cursor: pointer;
    transition: all 0.2s ease;

    &:hover:not(&--empty):not(:disabled) {
      border-color: #6d98c2;
      color: #6d98c2;
    }

    &--empty {
      border: none;
      cursor: default;
      pointer-events: none;
    }

    &--selected {
      background-color: #6d98c2;
      border-color: #6d98c2;
      color: #ffffff;
      font-weight: 600;
    }

    &--today {
      border-color: #ffffff;
      font-weight: 600;
    }

    &:disabled {
      cursor: default;
    }
  }
}
</style>
