<script setup>
import { ref, computed } from 'vue'
const props = defineProps(['pytanie', 'numer', 'total'])
const emit = defineEmits(['odpowiedziano'])

const wybranyIndeks = ref(null)
const czyZatwierdzono = ref(false)

const postep = computed(() => (props.numer / props.total) * 100)

const sprawdz = (indeks) => {
  if (czyZatwierdzono.value) return
  wybranyIndeks.value = indeks
  czyZatwierdzono.value = true
}

const dalej = () => {
  emit('odpowiedziano', wybranyIndeks.value === props.pytanie.poprawna)
  wybranyIndeks.value = null
  czyZatwierdzono.value = false
}
</script>

<template>
  <div>
    <p>Pytanie {{ numer }} / {{ total }}</p>
    <div style="width: 100%; height: 10px; background: #eee; border-radius: 5px; margin-bottom: 20px;">
      <div :style="{ width: postep + '%', height: '100%', background: '#42b883', borderRadius: '5px', transition: '0.3s' }"></div>
    </div>

    <h3>{{ pytanie.tresc }}</h3>

    <div style="display: flex; flex-direction: column; gap: 10px;">
      <button 
        v-for="(odp, i) in pytanie.odpowiedzi" :key="i"
        @click="sprawdz(i)"
        :disabled="czyZatwierdzono"
        :style="{
          padding: '12px',
          cursor: czyZatwierdzono ? 'default' : 'pointer',
          borderRadius: '8px',
          border: '1px solid #ccc',
          background: czyZatwierdzono && i === pytanie.poprawna ? '#d4edda' : 
                      czyZatwierdzono && i === wybranyIndeks ? '#f8d7da' : 'white',
          color: czyZatwierdzono && i === pytanie.poprawna ? '#155724' : 'black',
          fontWeight: czyZatwierdzono && i === pytanie.poprawna ? 'bold' : 'normal'
        }"
      >
        {{ odp }}
      </button>
    </div>

    <button v-if="czyZatwierdzono" @click="dalej" style="margin-top: 20px; padding: 10px 20px; background: #2c3e50; color: white; border: none; border-radius: 5px; cursor: pointer;">
      {{ numer === total ? 'Zobacz wynik' : 'Następne pytanie' }}
    </button>
  </div>
</template>