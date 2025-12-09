<script setup lang="ts">
import ColorPicker from './components/colorpicker2.vue';
import buttongroup from './components/buttongroup.vue';
import DatePicker from './components/datepicker.vue';
import TextInput from './components/textinput.vue';
import Dropdown from './components/dropdown.vue';
</script>

<template>
  <div class="app">
    <header class="app__header">
      <h1 class="app__header--title">welcome to the component playground!</h1>
    </header>

    <main class="app__main">
      <!-- BASICS -->
      <section class="app__section">
        <div class="component-slot component-slot--button-group">
          <buttongroup />
        </div>
        <div class="component-slot component-slot--icon">h</div>
        <div class="component-slot component-slot--text-input">
          <TextInput />
        </div>
        <div class="component-slot component-slot--card">h</div>
        <div class="component-slot component-slot--separator">h</div>
      </section>

      <!-- MEDIUM -->
      <section class="app__section">
        <div class="component-slot component-slot--footer">f</div>
        <div class="component-slot component-slot--checkbox">f</div>
        <div class="component-slot component-slot--radio-button">f</div>
        <div class="component-slot component-slot--skeleton">f</div>
        <div class="component-slot component-slot--dropdown">
          <Dropdown />
        </div>
        <div class="component-slot component-slot--file-upload">f</div>
        <div class="component-slot component-slot--search-input">f</div>
      </section>

      <!-- ADVANCED -->
      <section class="app__section">
        <div class="component-slot component-slot--color-picker">
          <ColorPicker />
        </div>
        <div class="component-slot component-slot--date-picker">
          <DatePicker />
        </div>
        <div class="component-slot component-slot--slider">d</div>
      </section>
    </main>
  </div>
</template>

<style lang="scss" scoped>
.app {
  background-color: #202020;
  min-height: 100vh;

  &__header {
    background-color: #1a1a1a;

      &--title {
        color: white;
        text-align: center;
        padding:20px;
      }
  }

  &__main {
    padding: 20px;
  }

  &__section {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-bottom: 40px;
  }
}

.component-slot {
  background-color: #2a2a2a;
  height: auto;
  padding: 20px;
}
</style>

<!--
checklist:

basics:
buttongroup[//]
icon[]
text input[]
card[/]
seperator[]

medium:
footer[]
checkbox[]
radio button group[]
skeleton[]
dropdown menu[/]
file upload[]
search input[]

advanced:
color picker[//]
date picker[//]
slider[]


i would like to keep it fairly simple in design so it is reusable for future projects. the previous requirements of utilising scss and BEM still apply. i also dont want to utilise any component frameworks like vuetify, even tho i have that installed on this project. could you walk me through this? 
-->