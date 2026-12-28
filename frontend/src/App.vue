<script setup>
import { RouterView } from 'vue-router'
import {ref} from 'vue'

const id=ref('')

fetch('http://127.0.0.1:5000/api/20')
.then(response=>response.json())
.then(data=>{
  id.value=data.id
})
</script>

<template>
  <RouterView />
  <h2>ID:{{ id }}</h2>
</template>

