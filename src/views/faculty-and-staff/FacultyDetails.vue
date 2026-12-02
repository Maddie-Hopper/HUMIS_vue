<script setup>
import {useRoute} from 'vue-router'

const route = useRoute()


import newFacultyData from "@/data/new-faculty-data.js";

const facultyMember = newFacultyData.find(person => person.id == route.params.facultyId)

</script>

<template>
  <h1>Details for a faculty member:</h1>

  <div class="container" v-if="facultyMember">
    <h4 v-text="`${facultyMember.first_name} ${facultyMember.last_name}`"></h4>


    <img :src="facultyMember.photo"/>

    <p v-text="facultyMember.profile"/>

  </div>

  <p v-else>Sorry, no faculty member found at this id: {{ route.params.facultyId }} </p>


</template>

<style scoped>

div.container {
  border: 1px dotted red;

 img {
   float: left;
   margin: 0 10px 10px 0;
 }
}

</style>