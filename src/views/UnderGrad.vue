<script setup>
import InnerLayout from "@/views/layouts/inner-layout.vue";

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
              src="@assets/files/undergradclass.png"
              alt="Undergraduate students in a classroom"
              class="classroom-image"
          >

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
  padding: 25px 30px;
  font-family: Arial, sans-serif;
  color: #333333;
}

.page-title {
  color: #B82025;
  font-size: clamp(28px, 5.8vw, 56px);
  font-weight: 700;
  line-height: 1;
  text-align: center;
  text-transform: uppercase;
  border-bottom: 14px solid #B82025;
  margin: 0 0 24px;
}

.undergraduate-layout {
  display: grid;
  grid-template-columns: 31% minmax(0, 1fr);
  min-height: 760px;
}

.undergraduate-sidebar {
  border-right: 2px dotted #777777;
  padding: 12px 20px 0 8px;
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
  font-size: 18px;
  text-decoration: none;
}

.undergraduate-sidebar a:hover {
  color: #B82025;
}

.undergraduate-content {
  padding: 6px 0 30px 30px;
}

.classroom-image {
  display: block;
  width: 100%;
  aspect-ratio: 3 / 2;
  object-fit: cover;
  border-radius: 22px;
  margin-bottom: 22px;
}

.undergraduate-content p {
  font-size: 20px;
  line-height: 1.18;
  text-align: justify;
  margin: 0 0 20px;
}

.more-link {
  color: #B82025;
  font-size: 16px;
  font-weight: bold;
  text-decoration: none;
  text-transform: uppercase;
}

.more-link:hover {
  text-decoration: underline;
}

@media (max-width: 650px) {
  .undergraduate-container {
    padding: 20px;
  }

  .undergraduate-layout {
    grid-template-columns: 1fr;
    min-height: auto;
  }

  .undergraduate-sidebar {
    border-right: none;
    border-bottom: 2px dotted #777777;
    padding: 0 0 20px;
  }

  .undergraduate-content {
    padding: 20px 0;
  }

  .undergraduate-content p {
    font-size: 18px;
  }
}
</style>