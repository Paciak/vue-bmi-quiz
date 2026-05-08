<script setup>
import { computed } from 'vue'
const props = defineProps(['wynik', 'total'])
defineEmits(['reset'])

const procent = computed(() => Math.round((props.wynik / props.total) * 100))

const ocena = computed(() => {
  if (procent.value === 100) return { tekst: 'Doskonale! Bezbłędny wynik! 🏆', kolor: '#28a745' }
  if (procent.value >= 80) return { tekst: 'Bardzo dobrze! 🎉', kolor: '#42b883' }
  if (procent.value >= 60) return { tekst: 'Nieźle, ale jest pole do poprawy', kolor: '#ffc107' }
  return { tekst: 'Warto powtórzyć materiał 📚', kolor: '#dc3545' }
})
</script>

<template>
  <div style="text-align: center; padding: 20px;">
    <h2>Twój wynik: {{ wynik }} / {{ total }}</h2>
    <h1 :style="{ color: ocena.kolor }">{{ procent }}%</h1>
    <p style="font-size: 1.2rem; margin-bottom: 30px;">{{ ocena.tekst }}</p>
    <button @click="$emit('reset')" style="padding: 10px 20px; cursor: pointer;">Zagraj ponownie</button>
  </div>
</template>