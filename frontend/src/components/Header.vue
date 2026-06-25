<template>
  <v-app-bar height="64">
    <img :style="{ marginLeft:'1%'}" height="100%" src="/fox.png"/>
    <v-toolbar-title>LISA</v-toolbar-title>
    <!-- Agents dropdown -->
    <v-menu open-on-hover>
      <template v-slot:activator="{ props }">
        <v-btn v-bind="props" text="Agents" />
      </template>
      <v-list>
        <v-list-item href="/agents?os=windows">
          <v-list-item-title>
            <v-icon size="16" class="mr-2">mdi-microsoft-windows</v-icon>
            Windows Agents
          </v-list-item-title>
        </v-list-item>
        <v-list-item href="/agents?os=linux">
          <v-list-item-title>
            <v-icon size="16" class="mr-2">mdi-linux</v-icon>
            Linux Agents
          </v-list-item-title>
        </v-list-item>
      </v-list>
    </v-menu>
    <!-- Custom Roles dropdown -->
    <v-menu open-on-hover>
      <template v-slot:activator="{ props }">
        <v-btn v-bind="props" text="Custom Roles" />
      </template>
      <v-list>
        <v-list-item href="/role-builder?os=windows">
          <v-list-item-title>
            <v-icon size="16" class="mr-2">mdi-microsoft-windows</v-icon>
            Windows
          </v-list-item-title>
        </v-list-item>
        <v-list-item href="/role-builder?os=linux">
          <v-list-item-title>
            <v-icon size="16" class="mr-2">mdi-linux</v-icon>
            Linux
          </v-list-item-title>
        </v-list-item>
      </v-list>
    </v-menu>
    <!-- Schedule -->
    <v-btn variant="text" href="/schedule">Schedule</v-btn>
    <v-spacer />
    <v-btn @click="toggleTheme">Сменить тему</v-btn>
  </v-app-bar>
</template>
<script setup>
import { useTheme } from 'vuetify'
const theme = useTheme()
function toggleTheme() {
  theme.global.name.value = theme.global.name.value === 'dark' ? 'light' : 'dark'
}
</script>
