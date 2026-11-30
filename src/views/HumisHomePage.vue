<script setup>

import BottomNav from "@/components/BottomNav.vue";
import TopNav from "@/components/TopNav.vue";
import LeftNav from "@/components/LeftNav.vue";
</script>

<template>
  <div class="container">
    <header>
      <img src="@/assets/files/historyHome.gif" alt="U of U hist department"/>
      <img src="@/assets/files/histHomepic.jpg" alt="shelf of books"/>
    </header>

    <section class="middle">

      <top-nav></top-nav>

      <nav class="drop-down-menu">
        <label for="cars">
          <select name="cars" id="cars">
            <option value="about-us.html">About us</option>
            <option value="">Faculty &amp; staff</option>
            <option value="">Undergrad students</option>
            <option value="">Grad students</option>
          </select>
        </label>
      </nav>


      <div class="green-box">
        <aside class="left-side">

          <left-nav/>

        </aside>

        <main>
          <img src="@/assets/files/women_w_pottery.jpg" alt="women w pottery"/>

          <p>The history of women in Mexico spans from pre-Columbian societies through Spanish colonization and
            into the modern era. In indigenous civilizations like the Aztecs and Maya, women managed households,
            arranged marriages, and held vital economic roles in local markets, though they generally lacked
            land ownership. The 16th-century Spanish conquest introduced a rigid casta system and Catholic
            traditions that restricted female independence. Despite these constraints, figures like the
            interpreter La Malinche shaped the colonial encounter, while intellectuals like the 17th-century nun
            Sor Juana Inés de la Cruz carved out profound spaces for female scholarship, writing, and early
            education.</p>
          <p>During the 1910 Mexican Revolution, women stepped onto the national stage as soldaderas, serving as
            nurses, logisticians, and armed combatants who fought alongside male soldiers. This period of
            upheaval catalyzed an organized feminist movement, leading to landmark gatherings like the First
            Feminist Congress in Yucatán in 1916, which demanded legal and educational equality. Decades of
            grassroots activism eventually secured major legal milestones, including divorce and property
            reforms and, crucially, national women's suffrage in 1953. Cultural icons like Frida Kahlo further
            challenged traditional gender norms through art and politics during the mid-20th century.</p>
        </main>

        <div style="clear: both;"></div>
      </div>


      <bottom-nav></bottom-nav>

    </section>

    <footer>
      380 south 1400 east | 211 C Hall | Salt lake city, Utah
    </footer>
  </div>
</template>

<style scoped>
div.container {
  min-width: 390px;
  max-width: 780px;
  margin: 0 auto;
  background-color: #FFF;

  header {
    img {
      display: block;
      width: 100%;
    }
  }

  section.middle {
    min-height: 500px;
    padding: 10px;
    background-image: url('@/assets/files/uofu_medallion_rt.gif');
    background-repeat: no-repeat;
    background-position: bottom right;

    div.green-box {
      background-color: #c8caaf;
      padding: 10px;
      margin: 10px 0 100px 0;
      border-radius: 10px;
      min-height: 400px;

      aside {
        &.left-side {
          display: none;
        }
      }

      main {
        background-color: white;
        padding: 10px;

        img {
          width: 100%;
        }
      }

    }
  }

  footer {
    background-color: #292827;
    color: #fff;
    text-align: center;
    padding: 10px;
    font-size: 10px;
  }


  /* tablet and up overrides */
  @media screen and (width >= 600px) {


    section.middle {
      > nav { /* nav child */

        &.drop-down-menu {
          display: none;
        }
      }

      div.green-box {
        padding: 20px 30px;

        aside {
          &.left-side {
            display: block;
            float: left;
            width: 30%;
          }
        }

        main {
          float: right;
          width: 60%;
        }
      }
    }
  }
}
</style>