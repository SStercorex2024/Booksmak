<script setup lang="ts">
import AvatarPerson from '@/components/AvatarPerson.vue'
import { onMounted, ref } from 'vue'
import { API_PROFILE } from '@/api.ts'
import type { Profile } from '@/interfaces/profile.ts'

defineOptions({
  name: 'App',
})

const profile = ref<Profile>()

async function getProfile() {
  const data = await fetch(API_PROFILE.profile)
  const res = (await data.json()) as Profile
  profile.value = res
}

onMounted(() => {
  getProfile()
})
</script>

<template>
  <div class="app">
    <nav class="nav">
      <AvatarPerson v-if="profile" :name="profile.name" />
    </nav>
    <main>CONTENT</main>
  </div>
</template>

<style scoped>
.app {
  display: flex;
  gap: 200px;
  max-width: 1440px;
  min-height: calc(100vh - 140px);
  margin: 140px 0;
  padding-inline: 10px;
}

.nav {
  min-width: 300px;
}
</style>
