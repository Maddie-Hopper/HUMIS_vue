<script setup>
import InnerLayout from "@/views/layouts/inner-layout.vue";

</script>

<template>
  <inner-layout>
    <div class="courses-container">

      <div class="courses-sidebar">
        <h1>Courses & Syllabi</h1>

        <ul>
          <li><a href="#" class="active">New Courses</a></li>
          <li><a href="#">Current Syllabi</a></li>
          <li><a href="#">Archived Syllabi</a></li>
          <li><a href="#">Course Descriptions</a></li>
        </ul>
      </div>

      <div class="courses-content">
        <h2>New Courses</h2>

        <h3>Course Name</h3>

        <div class="course-info">
          Course Number<br>
          Date/Time<br>
          Credits
        </div>

        <p>
          Lorem ipsum dolor sit amet, consectetur adipiscing elit.
        </p>

        <p>
          Lorem ipsum dolor sit amet, consectetur adipiscing elit.
          Sed do eiusmod tempor incididunt ut labore et dolore
          magna aliqua.
        </p>
      </div>

    </div>
  </inner-layout>
</template>

<style scoped>
.courses-container {
  display: grid;
  grid-template-columns: 28% 1fr;
  min-height: 600px;
  padding: 25px 30px;
  font-family: Arial, sans-serif;
  color: #333333;
}

.courses-sidebar {
  border-right: 2px dotted #777777;
  padding-right: 20px;
}

.courses-sidebar h1 {
  color: #B82025;
  font-size: 28px;
  line-height: 34px;
  margin: 0 0 5px;
  text-transform: uppercase;
}

.courses-sidebar ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.courses-sidebar li {
  margin-bottom: 8px;
}

.courses-sidebar a {
  color: #333333;
  font-size: 16px;
  text-decoration: none;
}

.courses-content {
  padding-left: 35px;
}

.courses-content h2 {
  color: #B82025;
  font-size: 25px;
  margin: 0 0 20px;
}

.courses-content h3 {
  font-size: 21px;
  margin: 0;
}

.course-info {
  font-size: 16px;
  font-weight: bold;
  line-height: 19px;
  margin: 0 0 20px;
}

.courses-content p {
  font-size: 16px;
  line-height: 21px;
  margin: 0 0 20px;
}
</style>