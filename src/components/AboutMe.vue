<script setup lang="ts">
const stats = [
  {
    value: '2+',
    description: 'лет опыта\nв разработке'
  },
  {
    value: '10',
    description: 'готовых\nпроектов'
  },
  {
    value: '100',
    description: 'положительных\nотзывов'
  },
  {
    value: '1-3',
    description: 'среднее время\nсоздания дизайна\n(в днях)'
  }
]
</script>

<template>
<section id="about" class="about">

    <div class="about__corner about__corner--tl"></div>
    <div class="about__corner about__corner--tr"></div>
    <div class="about__corner about__corner--bl"></div>
    <div class="about__corner about__corner--br"></div>

    <h2 class="about__title" data-aos="fade-right">Обо Мне</h2>

    <div class="about__stats" data-aos="fade-up">
      <div
        v-for="item in stats"
        :key="item.value"
        class="about__item"
      >
        <h3>{{ item.value }}</h3>
        <p>{{ item.description }}</p>
      </div>
    </div>

  </section>
</template>


<style scoped>

/* ========================================
   ABOUT SECTION
======================================== */

.about {
  position: relative;

  width: 100%;
  min-height: 183px;

  padding: 18px 7% 25px;

  background: var(--color-white);
  color: var(--color-black);
}


/* ========================================
   SECTION TITLE
======================================== */

.about__title {
  margin-top: 20px;
  margin-left: 60px;
  font-family: var(--font-main);
  font-size: 17px;
  font-weight: 700;

  margin-bottom: 14px;
}


/* ========================================
   STATISTICS GRID
======================================== */

.about__stats {
  display: grid;
  grid-template-columns: repeat(4, 1fr);

  gap: 30px;

  max-width: 1050px;
  margin: 0 auto;
}


/* ========================================
   STATISTIC ITEM
======================================== */

.about__item {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.about__item h3 {
  font-family: var(--font-main);
  font-size: 43px;
  font-weight: 700;

  line-height: 0.95;
  letter-spacing: -2px;

  color: var(--color-black);
}

.about__item p {
  font-family: var(--font-main);
  font-size: 12px;
  font-weight: 400;

  line-height: 1.4;
  white-space: pre-line;

  color: #333333;
}


/* ========================================
   DECORATIVE CORNERS
======================================== */

.about__corner {
  position: absolute;

  width: 13px;
  height: 13px;

  border-color: var(--color-black);
  border-style: solid;
}

.about__corner--tl {
  top: 12px;
  left: 7%;

  border-width: 3px 0 0 3px;
}

.about__corner--tr {
  top: 12px;
  right: 7%;

  border-width: 3px 3px 0 0;
}

.about__corner--bl {
  bottom: 12px;
  left: 7%;

  border-width: 0 0 3px 3px;
}

.about__corner--br {
  bottom: 12px;
  right: 7%;

  border-width: 0 3px 3px 0;
}


/* ========================================
   TABLET
======================================== */

@media (max-width: 768px) {

  .about {
    padding: 20px 6%;
  }

  .about__stats {
    gap: 20px;
  }

  .about__item h3 {
    font-size: 35px;
  }

  .about__item p {
    font-size: 11px;
  }
}


/* ========================================
   MOBILE
======================================== */

@media (max-width: 480px) {

  .about {
    padding: 25px 25px;
  }

  .about__title {
    font-size: 15px;
  }

  .about__stats {
    grid-template-columns: repeat(2, 1fr);
    gap: 25px 15px;
  }

  .about__item h3 {
    font-size: 34px;
  }

  .about__item p {
    font-size: 10px;
  }

}

</style>
