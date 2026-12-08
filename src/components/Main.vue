<script setup lang="ts">
</script>

<template>
  <section id="home" class="hero">

    <div class="hero__content">
      <h1 class="hero__title">
        DEZIGN
      </h1>

      <p class="hero__subtitle" data-aos="fade-right">
        особый взгляд<br />
        на дизайн
      </p>

      <p class="hero__author" data-aos="fade-left">
        by @xae6ka
      </p>

      <img
        src="../assets/Images/Hero.png"
        alt="Портрет дизайнера"
        class="hero__portrait"
      />

      <div class="hero__description" data-aos="fade-right">
        Лабораторная работа №7<br />
        Основы цифровой грамотности
      </div>

      <a href="#contacts" class="hero__button" data-aos="fade-left">
        заказать <span>→</span>
      </a>
    </div>

  </section>
</template>


<style scoped>

@font-face {
  font-family: 'TD Mars', sans-serif;
  src: url('../assets/Fonts/TD Mars.otf') format('opentype');
  font-weight: 900;
  font-style: normal;
  font-display: swap;
}

/* ========================================
   HERO — MAIN SECTION
======================================== */

.hero {
  position: relative;

  width: 100%;
  height: 100vh;
  min-height: 700px;

  background: var(--color-black);
  overflow: hidden;
}

.hero__content {
  position: relative;

  width: 100%;
  max-width: 1800px;
  height: 100%;

  margin: 0 auto;
}


/* ========================================
   TITLE
======================================== */

.hero__title {
  position: absolute;
  top: 15%;
  left: 50%;

  transform: translateX(-50%);

  width: 100%;
  white-space: nowrap;

  font-family: 'TD Mars', sans-serif;
  font-weight: 400;
  font-synthesis: none;

  font-size: clamp(110px, 15.5vw, 190px);
  letter-spacing: normal;

  line-height: 0.9;
  letter-spacing: -0.065em;

  text-align: center;
  color: var(--color-white);

  z-index: 1;
}


/* ========================================
   PORTRAIT
======================================== */

.hero__portrait {
  position: absolute;

  bottom: 0;
  left: 50%;

  transform: translateX(-50%);

  height: 90%;
  width: auto;
  max-width: 85%;

  object-fit: contain;
  object-position: bottom;

  z-index: 2;
}


/* ========================================
   DECORATIVE SVG LINES
======================================== */

.hero__decoration {
  position: absolute;

  top: 43%;
  left: 0;

  width: 100%;
  height: 400px;

  overflow: visible;
  pointer-events: none;

  fill: none;
  stroke: var(--color-white);
  stroke-width: 4;
  stroke-linecap: round;

  z-index: 3;
}

.hero__decoration--back {
  z-index: 1;
}

.hero__decoration--front {
  z-index: 3;
}


/* ========================================
   SIDE TEXT
======================================== */

.hero__subtitle {
  position: absolute;

  top: 35%;
  left: 7%;

  font-family: var(--font-secondary);
  font-size: 17px;
  font-weight: 400;

  line-height: 1.5;
  color: var(--color-white);

  z-index: 4;
}

.hero__author {
  position: absolute;

  top: 35%;
  right: 7%;

  font-family: var(--font-main);
  font-size: 15px;

  color: var(--color-white);

  z-index: 4;
}


/* ========================================
   DESCRIPTION
======================================== */

.hero__description {
  position: absolute;

  left: 7%;
  bottom: 7%;

  font-family: var(--font-main);
  font-size: 10px;
  font-weight: 700;

  line-height: 1.6;
  color: var(--color-white);

  z-index: 5;
}


/* ========================================
   ORDER BUTTON
======================================== */

.hero__button {
  position: absolute;

  right: 7%;
  bottom: 7%;

  display: flex;
  align-items: center;
  gap: 20px;

  padding: 7px 17px;

  border: 1px solid var(--color-white);
  border-radius: 30px;

  font-family: var(--font-main);
  font-size: 17px;

  color: var(--color-white);



  z-index: 5;
}

.hero__button span {
  font-size: 20px;
}

.hero__button:hover {
  transition: all 0.5s ease;
  background: var(--color-white);
  color: var(--color-black);
}


/* ========================================
   TABLET
======================================== */

@media (max-width: 900px) {

  .hero {
    min-height: 650px;
  }

  .hero__title {
    top: 12%;
    font-size: 16vw;
  }

  .hero__portrait {
    height: 82%;
  }

  .hero__subtitle,
  .hero__author {
    top: 38%;
    font-size: 13px;
  }

  .hero__decoration {
    top: 48%;
    height: 300px;
  }
}


/* ========================================
   MOBILE
======================================== */

@media (max-width: 600px) {

  .hero {
    height: 750px;
    min-height: 650px;
  }

  .hero__title {
    top: 22%;
    font-size: 16vw;
  }

  .hero__portrait {
    height: 68%;
    max-width: 100%;
  }

  .hero__subtitle {
    top: 42%;
    left: 20px;
    font-size: 11px;
  }

  .hero__author {
    top: 42%;
    right: 20px;
    font-size: 11px;
  }

  .hero__decoration {
    top: 48%;
    height: 230px;
    stroke-width: 3;
  }

  .hero__description {
    left: 20px;
    bottom: 35px;
    font-size: 8px;
  }

  .hero__button {
    right: 20px;
    bottom: 35px;

    padding: 5px 12px;
    gap: 10px;

    font-size: 12px;
  }
}

</style>
