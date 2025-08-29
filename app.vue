<template>
  <Navbar v-if="!isLoginPage" />
  <div>
    <PageTransition />
    <NuxtPage />  <!-- Auto-injects route-matched pages -->
    <NuxtLayout />
  </div>
  <Footer />
</template>

<script setup>

</script>


