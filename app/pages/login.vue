<template>
<v-sheet class="mx-auto" width="100%">
    <h1>Se connecter </h1>
    <v-spacer/>
        <v-alert
            v-show="error"
            :text="errorMessage"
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
  const errorMessage = ref('')
  const login = async () => {
    error.value = false
    errorMessage.value = ''

    let responseData
    try {
      responseData = await $fetch('http://localhost:3002/checkUser', {
        method: 'GET',
        query: {
          email: userData.value.email,
          pass: userData.value.pass,
        },
      })
    } catch (requestError) {
      console.error('Impossible de contacter le service de connexion.', requestError)
      errorMessage.value = 'Le service de connexion est indisponible.'
      error.value = true
      return
    }

    if (!Array.isArray(responseData)) {
      console.error('Le service de connexion a renvoyé une réponse invalide.')
      errorMessage.value = 'Réponse invalide du service de connexion.'
      error.value = true
      return
    }

    if (responseData.length === 0) {
      errorMessage.value = 'Identifiants invalides.'
      error.value = true
      return
    }

    localStorage.setItem('isAdmin', 'true')
    await navigateTo('/')
  }

</script>