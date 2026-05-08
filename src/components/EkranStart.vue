<script setup>
defineEmits(['zacznij'])
</script>

<template>
  <div style="text-align: center; padding: 40px 0;">
    <h1 style="color: #2c3e50;">Quiz Wiedzy o Zdrowiu 🍎</h1>
    <p>Sprawdź, czy wiesz jak o siebie dbać! 5 pytań przed Tobą.</p>
    <button @click="$emit('zacznij')" style="padding: 15px 30px; font-size: 1.1rem; background: #42b883; color: white; border: none; border-radius: 8px; cursor: pointer;">
      Rozpocznij quiz
    </button>
  </div>
</template>