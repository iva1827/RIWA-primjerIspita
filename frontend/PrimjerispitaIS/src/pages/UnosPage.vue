<template>
  <q-page class="q-pa-md">
    <div class="q-gutter-md" style="max-width: 400px">
      <q-input v-model="ime" label="Ime" outlined />
      <q-input v-model="prezime" label="Prezime" outlined />
      <q-btn label="Spremi" color="primary" @click="spremiPodatke" />

      <q-card v-if="prikaziKarticu" class="q-mt-md">
        <q-card-section>
          <div class="text-h6">Uneseni podaci</div>
          <div>Ime: {{ spremljenoIme }}</div>
          <div>Prezime: {{ spremljenoPrezime }}</div>
        </q-card-section>
      </q-card>
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const ime = ref('')
const prezime = ref('')
const spremljenoIme = ref('')
const spremljenoPrezime = ref('')
const prikaziKarticu = ref(false)

function spremiPodatke() {
  console.log('Ime:', ime.value, 'Prezime:', prezime.value)
  spremljenoIme.value = ime.value
  spremljenoPrezime.value = prezime.value
  prikaziKarticu.value = true
}
</script>