<script setup>
import InnerLayout from "@/views/layouts/inner-layout.vue";
import classroomImage from "@/assets/files/undergradclass.png";

</script>

<template>
  <inner-layout>
    <div class="undergraduate-container">

      <h1 class="page-title">Undergraduate Students</h1>

      <div class="undergraduate-layout">

        <div class="undergraduate-sidebar">
          <ul>
            <li><a href="#">Advising</a></li>
            <li><a href="#">Requirements</a></li>
            <li><a href="#">Scholarships</a></li>
            <li><a href="#">Graduation</a></li>
            <li><a href="#">Handbook</a></li>
            <li><a href="#">Student Advisory Committee</a></li>
            <li><a href="#">Phi Alpha Theta</a></li>
          </ul>
        </div>

        <div class="undergraduate-content">

          <img
              :src="classroomImage"
              alt="Undergraduate students in a classroom"
              class="classroom-image"
          />

          <p>
            History lies at the center of a liberal arts education.
            History courses convey our collective knowledge of the
            human past and emphasize written and oral skills, analysis
            and critical thinking, and the ability to assess conflicting
            interpretations. These skills prepare students for the
            responsibilities of citizenship and cultivate an awareness
            of the complexities of life. History provides valuable
            preparation for careers in university and college teaching
            and research, primary and secondary education, law,
            government, public service, journalism, libraries and museums,
            international business, and medicine.
          </p>

          <a href="#" class="more-link">
            &gt;&gt; More Reasons to Study History
          </a>

        </div>

      </div>
    </div>
  </inner-layout>
</template>

<style scoped>
.undergraduate-container {
  padding: 20px 25px;
  font-family: Arial, sans-serif;
  color: #333333;
  container-type: inline-size;
  min-width: 0;
}

.page-title {
  color: #B82025;
  font-size: clamp(18px, 6cqi, 56px);
  font-weight: 700;
  line-height: 1.05;
  text-align: center;
  text-transform: uppercase;
  border-bottom: 12px solid #B82025;
  margin: 0 0 20px;
}

.undergraduate-layout {
  display: grid;
  grid-template-columns: 31% minmax(0, 1fr);
  min-height: 600px;
}

.undergraduate-sidebar {
  border-right: 2px dotted #777777;
  padding: 12px 12px 0 6px;
}

.undergraduate-sidebar ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.undergraduate-sidebar li {
  margin-bottom: 8px;
}

.undergraduate-sidebar a {
  color: #333333;
  font-size: clamp(12px, 2cqi, 18px);
  text-decoration: none;
}

.undergraduate-sidebar a:hover {
  color: #B82025;
}

.undergraduate-content {
  padding: 6px 0 25px 20px;
  min-width: 0;
}

.classroom-image {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 20px;
  margin-bottom: 18px;
}

.undergraduate-content p {
  font-size: clamp(13px, 2.2cqi, 20px);
  line-height: 1.2;
  text-align: justify;
  margin: 0 0 20px;
}

.more-link {
  color: #B82025;
  font-size: clamp(11px, 1.8cqi, 16px);
  font-weight: bold;
  text-decoration: none;
  text-transform: uppercase;
}

.more-link:hover {
  text-decoration: underline;
}

@container (max-width: 420px) {
  .undergraduate-layout {
    grid-template-columns: 1fr;
    min-height: auto;
  }

  .undergraduate-sidebar {
    border-right: none;
    border-bottom: 2px dotted #777777;
    padding-bottom: 15px;
  }

  .undergraduate-content {
    padding: 20px 0;
  }

  .undergraduate-content p {
    text-align: left;
  }
}
</style>