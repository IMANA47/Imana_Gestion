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

        <v-app-bar border="b" class="ps-4 bg-indigo-darken-1" flat>
            <v-app-bar-nav-icon v-if="$vuetify.display.smAndDown" @click="drawer = !drawer" />
            
            <v-app-bar-title>Imana Gestion</v-app-bar-title>
            
            <template #append>
                <v-btn class="text-none me-2" height="48" slim>
                <v-avatar size="32" class="surface-light" :image="userIcon" />
                    
                    <v-menu activator="parent">
                        <v-list density="compact" class="bg-indigo-darken-1" nav>
                            <v-list-item append-icon="mdi-cog-outline" link title="Setting"/>
                            <v-list-item append-icon="mdi-logout" link title="Logout"/>
                        </v-list>

                    </v-menu>
                
                </v-btn>
            </template>
        </v-app-bar>

            <v-main>
                <div class="pa-4" v-if="showContent">
                  <slot/>
                </div>
            </v-main>

    </v-layout>
</v-app>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import userIcon from '~/assets/icons/mylogo.svg'

onMounted(() => {
  const isAdminStorage = localStorage.getItem("isAdmin")
  if (isAdminStorage != "true")
    navigateTo('/login')
  else
    showContent.value = true
})

const drawer = ref(true)

const showContent = ref(true)

const items = ref([
  {title: 'Dashboard', prependIcon: 'mdi-view-dashboard', url: '/' },
  {title: 'Users', prependIcon: 'mdi-account-group', url: '/users' },
  {title: 'Settings', prependIcon: 'mdi-cog', url: '/settings' },
  {title: 'Team', prependIcon: 'mdi-account-multiple', url: '/team'},
  {title: 'Projects', prependIcon: 'mdi-briefcase-outline', url: '/projects'},
  {title: 'Reports', prependIcon: 'mdi-file-chart', url: '/reports'},
  {title: 'Contacts', prependIcon: 'mdi-phone', url:'/contacts'}
])

const navigateToPage = async (page: any) => {
  await navigateTo(page)
}
</script>
