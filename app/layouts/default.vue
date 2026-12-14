<template>
  <v-app>
    <v-layout>
        <v-navigation-drawer 
            class="bg-indigo"
            theme="dark"
            permanent>
            <v-list density="compact" item-props nav>
                <v-list-subheader>Administration</v-list-subheader>
                <v-list-item v-for="item in items" 
                    :key="item.title" 
                    :title="item.title" 
                    :prepend-icon="item.prependIcon"
                    @click="navigateToPage(item.url)"
                />
            </v-list>
        </v-navigation-drawer>

        <v-app-bar border="b" class="bg-indigo-darken-1" flat>
            <v-app-bar-nav-icon v-if="$vuetify.display.smAndDown" @click="drawer = !drawer" />
            <v-app-bar-title>Imana Gestion</v-app-bar-title>
            
            <template #append>
                <v-btn class="text-none me-2" height="48" slim>
                    <v-avatar size="32" class="surface-light" images="https://cdn.vuetifyjs.com/images/john.jpg" />
                </v-btn>
            </template>
        </v-app-bar>
    </v-layout>
</v-app>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const drawer = ref(true)

const items = ref([
  { title: 'Dashboard', prependIcon: 'mdi-view-dashboard', url: '/' },
  { title: 'Users', prependIcon: 'mdi-account-group', url: '/users' },
  { title: 'Settings', prependIcon: 'mdi-cog', url: '/settings' },
  {title: 'Team', prependIcon: 'mdi-account-multiple', url: '/team'},
  {title: 'Reports', prependIcon: 'mdi-file-chart', url: '/reports'}
])

const navigateToPage = async (page: any) => {
  await navigateTo(page)
}
</script>
