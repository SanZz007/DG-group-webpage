<!-- app.vue -->
<template>
  <!-- A wrapper div for the entire application, with a light gray background and min-height -->
  <div class="bg-gray-100 min-h-screen font-sans">
    <!-- Use the Header component. Nuxt auto-imports it from the components directory. -->
    <Header />

    <!-- Use the Body component, which also contains our main content. -->
    <Body/>
  </div>
</template>

<script setup>
// The Header and Body components are automatically imported by Nuxt.
// So, there's no need for explicit import statements here.
import Body from '@/components/Body.vue'
</script>
