<script setup>
import { ref } from 'vue'
import BMIChallenge from './components/BMIChallenge.vue'
import EkranStart from './components/EkranStart.vue'
import EkranPytanie from './components/EkranPytanie.vue'
import EkranWynik from './components/EkranWynik.vue'

const faza = ref('start')
const punkty = ref(0)
const nrPytania = ref(0)

const pytania = [
  { tresc: 'Jaki wskaźnik BMI to waga prawidłowa?', odpowiedzi: ['15-18.5', '18.5-24.99', '25-30', '30+'], poprawna: 1 },
  { tresc: 'Która witamina pochodzi ze słońca?', odpowiedzi: ['A', 'B', 'C', 'D'], poprawna: 3 },
  { tresc: 'Ile wody pić dziennie?', odpowiedzi: ['0.5l', '2l', '5l', '10l'], poprawna: 1 },
  { tresc: 'Główne źródło energii dla mózgu to:', odpowiedzi: ['Białko', 'Tłuszcz', 'Glukoza', 'Błonnik'], poprawna: 2 },
  { tresc: 'Co buduje mocne kości?', odpowiedzi: ['Żelazo', 'Wapń', 'Magnez', 'Sód'], poprawna: 1 }
]

const nastepne = (poprawnie) => {
  if (poprawnie) punkty.value++
  if (nrPytania.value < pytania.length - 1) nrPytania.value++
  else faza.value = 'wynik'
}

const reset = () => {
  faza.value = 'start'
  punkty.value = 0
  nrPytania.value = 0
}
</script>

<template>
  <div style="max-width: 500px; margin: 40px auto; font-family: sans-serif; border: 1px solid #eee; padding: 20px; border-radius: 15px;">
    <BMIChallenge />
    <hr style="margin: 40px 0;">
    <EkranStart v-if="faza === 'start'" @zacznij="faza = 'quiz'" />
    <EkranPytanie v-else-if="faza === 'quiz'" 
      :pytanie="pytania[nrPytania]" :numer="nrPytania + 1" :total="pytania.length"
      @odpowiedziano="nastepne" />
    <EkranWynik v-else :wynik="punkty" :total="pytania.length" @reset="reset" />
  </div>
</template>