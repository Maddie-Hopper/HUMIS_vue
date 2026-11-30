<script setup>
import {useRouter} from 'vue-router'
</script>

<template>
  <nav class="left-nav">

    <router-link v-for="(route, index) in useRouter().options.routes
    .filter(route => route.meta.hideMe !== true)"
                 v-text="route.meta.prettyName"
                 :to="{ name: route.name }"/>


  </nav>
</template>

<style scoped>
nav {
  a {
    display: block;
    text-transform: uppercase;
    font-size: 11px;
    color: #505a2f;
    border-bottom: 2px solid #505a2f;
    text-decoration: none;
    padding: 10px 0 10px 10px;

    &:hover {
      background-color: #505a2f;
      color: white;
    }
  }
}

</style>