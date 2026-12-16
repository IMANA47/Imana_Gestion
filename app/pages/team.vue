<template>
    <v-sheet>

        <v-spacer />
        <v-data-table :items="usersData" v-if="usersData">
                  <template v-slot:top>
        <v-toolbar flat>
          <v-toolbar-title>
            <v-icon color="medium-emphasis" icon="mdi-book-multiple" size="x-small" start></v-icon>

            Gestions utilisateurs
          </v-toolbar-title>

          <v-btn
            class="me-2"
            prepend-icon="mdi-plus"
            rounded="lg"
            text="Add a Book"
            border
          ></v-btn>
        </v-toolbar>
      </template>

      <template v-slot:no-data>
        <v-btn
          prepend-icon="mdi-backup-restore"
          rounded="lg"
          text="Reset data"
          variant="text"
          border
          @click="reset"
        ></v-btn>
      </template>
        </v-data-table>
        
        <v-skeleton-loader v-else type="table"></v-skeleton-loader> 
    </v-sheet>
      <v-dialog v-model="dialog" max-width="500">
    <v-card
    >
      <template v-slot:text>
        <v-row>
          <v-col cols="12">
            <v-text-field  label="id"></v-text-field>
          </v-col>

          <v-col cols="12" md="6">
            <v-text-field  label="Email"></v-text-field>
          </v-col>
          <v-col cols="12" md="6">
            <v-text-field  label="Password"></v-text-field>
          </v-col>
        </v-row>
      </template>

      <v-divider></v-divider>

      <v-card-actions class="bg-surface-light">
        <v-btn text="Cancel" variant="plain" @click="dialog = false"></v-btn>

        <v-spacer></v-spacer>

        <v-btn text="Save" @click="save"></v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup lang="ts">
import { onMounted, ref, shallowRef, toRef } from 'vue'

const { data: usersData } = await useFetch('http://localhost:3002/users')

  const dialog = shallowRef(false)

</script>