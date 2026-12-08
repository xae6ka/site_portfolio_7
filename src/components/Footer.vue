
<template>
  <footer class="footer">

    <div class="footer__container">

      <!-- MENU -->
      <div class="footer__column" data-aos="fade-right">
        <h3 class="footer__title">Меню</h3>

        <nav class="footer__nav">
          <a href="#home">Главная</a>
          <a href="#about">Обо мне</a>
          <a href="#portfolio">Мои работы</a>
          <a href="#contacts">Контакты</a>
        </nav>
      </div>


      <!-- CHANNELS -->
      <div class="footer__column footer__column--channels" data-aos="fade-up">
        <h3 class="footer__title">Мои каналы</h3>

        <a href="#" target="_blank">
          @xae6ka_room
        </a>

        <a href="#" target="_blank">
          @xae6kaa_room
        </a>
      </div>


      <!-- CONTACTS -->
      <div class="footer__column footer__column--contacts" data-aos="fade-left">
        <h3 class="footer__title">Контакты</h3>

        <a href="tel:+79147940219">
          +7 914 794 02 19
        </a>

        <a href="mailto:хаебка@gmail.com">
          xae6kacode@gmail.com
        </a>

        <a href="https://t.me/хаебка" target="_blank">
          tg: @xae6ka
        </a>
      </div>

    </div>

  </footer>
</template>


<style scoped>

/* ========================================
   FOOTER
======================================== */

.footer {
  width: 100%;

  padding: 35px 7% 30px;

  background: var(--color-white);
  color: var(--color-black);
}


/* ========================================
   CONTAINER
======================================== */

.footer__container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);

  max-width: 1440px;
  margin: 0 auto;
}


/* ========================================
   COLUMNS
======================================== */

.footer__column, .footer__nav {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.footer__column--channels {
  align-items: center;
}

.footer__column--contacts {
  align-items: flex-end;
}


/* ========================================
   TITLES
======================================== */

.footer__title {
  margin-bottom: 5px;

  font-family: var(--font-main);
  font-size: 14px;
  font-weight: 700;

  color: var(--color-black);
}


/* ========================================
   LINKS
======================================== */

.footer__column a {
  font-family: var(--font-main);
  font-size: 11px;
  font-weight: 400;

  line-height: 1.45;

  color: var(--color-black);
  text-decoration: none;

  transition: opacity 0.3s ease;
}

.footer__column a:hover {
  opacity: 0.55;
}


/* ========================================
   RESPONSIVE
======================================== */

@media (max-width: 600px) {

  .footer {
    padding: 30px 25px;
  }

  .footer__container {
    grid-template-columns: 1fr 1fr;
    gap: 30px 20px;
  }

  .footer__column--channels {
    align-items: flex-end;
  }

  .footer__column--contacts {
    grid-column: 1 / -1;
    align-items: flex-start;
  }

}

</style>