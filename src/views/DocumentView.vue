<template>
  <v-app>
    <v-main>
      <v-container class="mt-5">
        <h1>Document Viewer</h1>
        <p>Repository: {{ repository }}</p>
        <p>Title: {{ title }}</p>
        <!-- Put your document content here -->
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()
const repository = route.params.repository
const title = route.params.title
</script>
