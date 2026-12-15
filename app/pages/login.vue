<template>
<v-sheet class="mx-auto" width="100%">
    <h1>Se connecter </h1>
    <v-spacer/>
        <v-alert
            v-show="error"
            text="Invalid credentials"
            title="Error de connexion"
            type="error"
        />
        <v-text-field class="mt-4" label="email" v-model="userData.email"></v-text-field>
        <v-spacer/>
        <v-text-field class="mt-4" label="Mot de passe" v-model="userData.pass" type="password"></v-text-field>

        <v-btn class="mt-4" color="primary" @click="login">Se connecter</v-btn>
</v-sheet>
</template>
<script setup>
  import { ref } from 'vue'

  definePageMeta({
    layout: 'login',
  })
  const userData = ref({
    email: '',
    pass: ''
  })
  const error = ref(false)
  const login = async () => {

    const { data: responsData } = await useFetch(
      `http://localhost:3002/checkUser?email=${userData.value.email}&pass=${userData.value.pass}`,
      { method: 'get' },
    )
      if (responsData.value.length == 0) {
        error.value = true
      } 
      
      else {
        localStorage.setItem("isAdmin", "true")
        navigateTo('/')
      }
  }

</script>