<template>
    <q-card class="q-pa-md">
        <q-card section>
            <q-input color="primary" v-model="komponenta" label="Ime"></q-input>
            <q-btn color="primary" @click="pozdrav()">Pozdrav</q-btn>
        </q-card>
    </q-card>
</template>

<script setup>
import {ref} from 'vue'

const komponenta= ref('')

function pozdrav() {
    console.log('Pozdrav: ', komponenta.value )
}


</script>