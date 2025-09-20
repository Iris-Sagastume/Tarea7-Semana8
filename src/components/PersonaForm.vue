<script setup>
import { ref } from 'vue'
import axios from 'axios'

const nombre = ref('')
const edad = ref('')
const loading = ref(false)
const okMsg = ref(null)
const errMsg = ref(null)

const API = import.meta.env.VITE_API_BASE || 'http://localhost:3000'

const crearPersona = async () => {
  okMsg.value = null
  errMsg.value = null

  if (!nombre.value || !edad.value) {
    errMsg.value = 'Todos los campos son obligatorios.'
    return
  }
  const edadNum = Number(edad.value)
  if (Number.isNaN(edadNum) || edadNum < 0) {
    errMsg.value = 'Edad debe ser un número válido.'
    return
  }

  try {
    loading.value = true
    const { data } = await axios.post(`${API}/api/personas`, {
      nombre: nombre.value.trim(),
      edad: edadNum
    })
    okMsg.value = `Creado: ${data?.nombre} (ID: ${data?._id})`
    nombre.value = ''
    edad.value = ''
  } catch (e) {
    errMsg.value = e?.response?.data?.error || 'Error al crear la persona'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div style="max-width:480px; margin:2rem auto; padding:1.25rem; border:1px solid #e5e7eb; border-radius:12px;">
    <h2 style="margin:0 0 1rem;">Nueva Persona</h2>

    <label style="display:block; margin:.25rem 0;">Nombre</label>
    <input v-model="nombre" type="text" placeholder="Ej. Iris"
           style="width:100%; padding:.6rem; border:1px solid #ccc; border-radius:8px; margin-bottom:.75rem;" />

    <label style="display:block; margin:.25rem 0;">Edad</label>
    <input v-model="edad" type="number" min="0" placeholder="Ej. 28"
           style="width:100%; padding:.6rem; border:1px solid #ccc; border-radius:8px; margin-bottom:1rem;" />

    <button :disabled="loading" @click="crearPersona"
            style="width:100%; padding:.8rem; border:none; border-radius:10px; cursor:pointer;">
      {{ loading ? 'Guardando...' : 'Guardar' }}
    </button>

    <p v-if="okMsg" style="color:green; margin-top:1rem;">{{ okMsg }}</p>
    <p v-if="errMsg" style="color:#b00020; margin-top:1rem;">{{ errMsg }}</p>
  </div>
</template>
