<script setup lang="ts">
defineOptions({ name: 'AvatarPerson' })
const { name } = defineProps<{ name: string }>()
</script>

<template>
  <div class="avatar-block">
    <img src="../assets/images/1.jpg" alt="avatar person" loading="lazy" />
    <p>Hello ! <span>{{ name }}</span></p>
  </div>
</template>

<style scoped>
.avatar-block {
  display: flex;
  flex-direction: column;
  row-gap: 20px;
  align-self: flex-start;
}
img {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  object-fit: cover;
}
p {
  display: block;
  font-size: 18px;
  span {
    font-weight: 600;
  }
}
</style>
