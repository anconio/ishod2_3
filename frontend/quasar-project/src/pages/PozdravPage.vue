<template>
  <q-page padding>
    <q-input v-model="Ime" label="Ime" />
    <q-btn color="primary" label="Spremi" @click="pozdrav" />
    <q-card>
      <q-card-section>
        <div class="text-h6">Pozdrav</div>
        <div class="text-subtitle2">Dobrodošli {{ komponenta }}</div>
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup>
  import { ref } from 'vue';
  
  const Ime = ref('');
  const komponenta = ref('');

  function pozdrav() {
    komponenta.value = `${Ime.value}`;
  }
</script>
