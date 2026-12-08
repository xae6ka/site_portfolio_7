
<template>
  <section id="portfolio" class="portfolio">

    <div class="portfolio__works">
      <a
        v-for="work in works"
        :key="work.id"
        :href="work.link"
        class="portfolio__card"
      >
        <img
          :src="work.image"
          :alt="work.title"
        />
      </a>
    </div>

    <div class="portfolio__content" data-aos="fade-up">
      <h2>Мои работы</h2>

      <p>
        Здесь представлена пара моих работ,<br />
        часть из них — на заказ
      </p>

      <a href="#portfolio" class="portfolio__button">
        больше работ <span>→</span>
      </a>
    </div>

  </section>
</template>

<script setup lang="ts">
interface Work {
  id: number
  title: string
  image: string
  link: string
}

import work1 from '../assets/Images/social_poster 1.jpg'
import work2 from '../assets/Images/afisha_huzzy_2_semibold 1.jpg'
import work3 from '../assets/Images/kislak_white_lite_a4 1.jpg'

const works: Work[] = [
  {
    id: 1,
    title: 'Первая работа',
    image: work1,
    link: '#'


  },
  {
    id: 2,
    title: 'Афиша Huzzy B',
    image: work2,
    link: '#'
  },
  {
    id: 3,
    title: 'Афиша концерта',
    image: work3,
    link: '#'
  }
]

</script>


<style scoped>

/* ========================================
   PORTFOLIO SECTION
======================================== */

.portfolio {
  width: 100%;
  padding: 75px 7% 90px;

  display: flex;
  flex-direction: column;
  align-items: center;

  background: var(--color-black);
  color: var(--color-white);
}


/* ========================================
   WORKS GRID
======================================== */

.portfolio__works {
  width: 100%;
  max-width: 1000px;

  display: flex;
  justify-content: center;
  align-items: center;
  gap: 35px;

  margin: 0 auto 30px;
}


/* ========================================
   WORK CARD
======================================== */

.portfolio__card {
  display: block;

  width: 25%;
  max-width: 230px;

  overflow: hidden;

  transition: transform 0.4s ease;
}

.portfolio__card:nth-child(2) {
  width: 30%;
  max-width: 260px;
}

.portfolio__card:hover {
  transform: translateY(-8px);
}

.portfolio__card img {
  width: 100%;
  height: auto;

  object-fit: cover;

  transition: transform 0.5s ease;
}

.portfolio__card:hover img {
  transform: scale(1.04);
}


/* ========================================
   PORTFOLIO CONTENT
======================================== */

.portfolio__content {
  display: flex;
  flex-direction: column;
  align-items: center;

  text-align: center;
}

.portfolio__content h2 {
  font-family: var(--font-main);
  font-size: 28px;
  font-weight: 700;

  line-height: 1.2;
  margin-bottom: 5px;
}

.portfolio__content p {
  font-family: var(--font-main);
  font-size: 16px;
  font-weight: 400;

  line-height: 1.5;
  color: #c5c5c5;
}


/* ========================================
   MORE WORKS BUTTON
======================================== */

.portfolio__button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 15px;

  margin-top: 20px;
  padding: 7px 16px;

  background: #222222;
  border: 1px solid transparent;
  border-radius: 2px;

  font-family: var(--font-main);
  font-size: 11px;

  color: var(--color-white);

  transition:
    background 0.3s ease,
    border-color 0.3s ease;
}

.portfolio__button:hover {
  background: #333333;
  border-color: #555555;
}

.portfolio__button span {
  font-size: 16px;
}


/* ========================================
   TABLET
======================================== */

@media (max-width: 768px) {

  .portfolio {
    padding: 65px 5% 75px;
  }

  .portfolio__works {
    gap: 20px;
  }

  .portfolio__card {
    width: 28%;
  }

  .portfolio__card:nth-child(2) {
    width: 34%;
  }

  .portfolio__content h2 {
    font-size: 25px;
  }

  .portfolio__content p {
    font-size: 14px;
  }
}


/* ========================================
   MOBILE
======================================== */

@media (max-width: 480px) {

  .portfolio {
    padding: 50px 20px 60px;
  }

  .portfolio__works {
    gap: 12px;
    margin-bottom: 25px;
  }

  .portfolio__card {
    width: 28%;
  }

  .portfolio__card:nth-child(2) {
    width: 36%;
  }

  .portfolio__content h2 {
    font-size: 22px;
  }

  .portfolio__content p {
    font-size: 11px;
  }

  .portfolio__button {
    margin-top: 15px;
    font-size: 10px;
  }
}

</style>
