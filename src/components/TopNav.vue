<script setup>

</script>

<template>
  <nav>
    <a href="#">Campus director</a>

    <a href="#">Department calendar</a>

    <router-link :to="{ name:'contact-us' }">
      Contact Us
    </router-link>

    <a href="#">
      <img src="@/assets/files/u_small.gif" alt="U of U logo"/>
    </a>
  </nav>
</template>

<style scoped>
@import "@/assets/TopAndBottomNav.css";
</style>