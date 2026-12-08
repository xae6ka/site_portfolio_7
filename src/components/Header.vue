<script setup lang="ts">
</script>

<template>
  <header class="header" data-aos="fade-down">
    <div class="header__logo">
      Мамкин Дизайнер
    </div>

    <nav class="header__nav">
      <a href="#home">главная</a>
      <a href="#about">обо мне</a>
      <a href="#portfolio">мои работы</a>
      <a href="#contacts">контакты</a>
    </nav>
  </header>
</template>

<style scoped>
.header {
  position: absolute;
  top: 0;
  left: 0;

  width: 100%;
  height: 65px;
  padding: 0 7%;

  display: flex;
  align-items: center;
  justify-content: space-between;

  z-index: 100;
}

/* Логотип */

.header__logo {
  /* font-family: var(--font-main); */
  font-family: var(--font-secondary);
  font-size: 19px;
  font-weight: 700;
  letter-spacing: -0.8px;

  color: var(--color-white);
  white-space: nowrap;
}

/* Навигация */

.header__nav {
  display: flex;
  align-items: center;
  gap: 27px;
}

.header__nav a {
  position: relative;

  font-family: var(--font-secondary);
  font-size: 12px;
  font-weight: 400;

  color: #858585;
  transition: color 0.3s ease;
}

/* Эффект при наведении */

.header__nav a:hover {
  color: var(--color-white);
}

/* Адаптивность */

@media (max-width: 768px) {
  .header {
    padding: 0 25px;
  }

  .header__logo {
    font-size: 16px;
  }

  .header__nav {
    gap: 15px;
  }

  .header__nav a {
    font-size: 10px;
  }
}

@media (max-width: 480px) {
  .header {
    height: auto;
    padding: 20px;
    align-items: flex-start;
    gap: 15px;
  }

  .header__logo {
    font-size: 13px;
  }

  .header__nav {
    gap: 10px;
    flex-wrap: wrap;
    justify-content: flex-end;
  }

  .header__nav a {
    font-size: 9px;
  }
}
</style>