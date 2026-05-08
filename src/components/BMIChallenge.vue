<script setup>
import { ref, computed } from 'vue'

const waga = ref('')
const wzrost = ref('')

const bmi = computed(() => {
  const w = parseFloat(waga.value)
  const h = parseFloat(wzrost.value) / 100
  if (w > 0 && h > 0) {
    return (w / (h * h)).toFixed(2)
  }
  return null
})

const kategoria = computed(() => {
  if (!bmi.value) return null
  const v = parseFloat(bmi.value)
  if (v < 18.5) return { nazwa: 'Niedowaga', kolor: '#ffc107' }
  if (v < 25) return { nazwa: 'Waga prawidłowa', kolor: '#28a745' }
  if (v < 30) return { nazwa: 'Nadwaga', kolor: '#fd7e14' }
  return { nazwa: 'Otyłość', kolor: '#dc3545' }
})
</script>

<template>
  <div style="padding: 20px; border: 1px solid #eee; border-radius: 10px; background: #f9f9f9;">
    <h2>Kalkulator BMI</h2>
    <div style="display: flex; gap: 10px; margin-bottom: 20px;">
      <input v-model="waga" type="number" placeholder="Waga (kg)" style="padding: 8px; width: 100px;">
      <input v-model="wzrost" type="number" placeholder="Wzrost (cm)" style="padding: 8px; width: 100px;">
    </div>

    <div v-if="bmi" style="margin-top: 15px;">
      <p style="font-size: 1.2rem;">Twoje BMI: <strong>{{ bmi }}</strong></p>
      <p :style="{ color: kategoria.kolor, fontWeight: 'bold', fontSize: '1.4rem' }">
        Kategoria: {{ kategoria.nazwa }}
      </p>
    </div>
  </div>
</template>