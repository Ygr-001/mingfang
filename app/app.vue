<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>

<script setup>
// 让 favicon 路径随 baseURL 自适应(GitHub Pages 项目站点子路径)
useHead({
  link: [{ rel: 'icon', type: 'image/x-icon', href: import.meta.env.BASE_URL + 'favicon.ico' }],
})
</script>
