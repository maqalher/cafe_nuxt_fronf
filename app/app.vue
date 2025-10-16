<script setup>
import { Notivue, Notification } from 'notivue';
</script>

<template>
  <NuxtLayout>
    <!-- <NuxtRouteAnnouncer /> -->
    <NuxtPage :key="$route.fullPath" />
  </NuxtLayout>
  <Notivue v-slot="item">
    <Notification :item="item" />
  </Notivue>
</template>
<style>
[v-cloak]{
  display: none !important;
}
</style>