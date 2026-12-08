
<template>
  <section id="contacts" class="contacts">

    <div class="contacts__info" data-aos="fade-right">

      <div class="contacts__item">
        <h2>Мои контакты</h2>

        <p class="contacts__description">
          Ниже представлены контакты для связи.
          Сразу отвечу на несколько вопросов.
          Писать можно не только с целью узнать
          стоимость реального проекта.

          Я создаю проекты без конкретного ТЗ.
          Сроки для создания постера/афиши около
          1-3 дней (зависит от технического задания).
        </p>
      </div>

      <div class="contacts__item">
        <h3>Telegram</h3>
        <a href="https://t.me/xae6ka">
          @xae6ka
        </a>
      </div>

      <div class="contacts__item">
        <h3>Телефон</h3>
        <a href="tel:+79147940219">
          +7 (914) 794 02-19
        </a>
      </div>

    </div>

    <ContactForm data-aos="fade-left" />

  </section>
</template>

<script setup>
import ContactForm from './ContactForm.vue'
</script>


<style scoped>

/* ========================================
   CONTACT SECTION
======================================== */

.contacts {
  width: 100%;
  padding: 70px 7% 85px;

  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 70px;

  background: var(--color-black);
  color: var(--color-white);
}


/* ========================================
   CONTACT INFORMATION
======================================== */

.contacts__info {
  display: flex;
  justify-content: space-around;
  flex-direction: column;

  max-width: 430px;
  height: 320px;
  margin-left: auto;
}

.contacts__title {
  margin-bottom: 20px;

  font-family: var(--font-main);
  font-size: 19px;
  font-weight: 700;

  color: var(--color-white);
}

.contacts__description {
  max-width: 370px;

  font-family: var(--font-main);
  font-size: 13px;
  font-weight: 400;

  line-height: 1.55;
  color: #cccccc;
}


/* ========================================
   CONTACT LINKS
======================================== */

.contacts__links {
  display: flex;
  flex-direction: column;
  align-items: center;

  gap: 30px;
  margin-top: 35px;
}

.contacts__item {
  display: flex;
  flex-direction: column;
  align-items: center;

  gap: 5px;
  text-align: center;
}



.contacts__item h3 {
  font-family: var(--font-main);
  font-size: 17px;
  font-weight: 700;
}

.contacts__item a {
  font-family: var(--font-main);
  font-size: 13px;

  color: #cccccc;

  transition: color 0.3s ease;
}

.contacts__item a:hover {
  color: var(--color-white);
}


/* ========================================
   CONTACT FORM
======================================== */

.contacts__form {
  width: 100%;
  max-width: 450px;

  padding: 25px 26px 30px;

  background: #191919;

  display: flex;
  flex-direction: column;
  gap: 25px;
}

.contacts__form-title {
  margin-bottom: 25px;

  font-family: var(--font-main);
  font-size: 22px;
  font-weight: 700;

  color: var(--color-white);
}


/* ========================================
   FORM FIELDS
======================================== */

.contacts__field {
  width: 100%;

  display: flex;
  flex-direction: column;
}

.contacts__field input {
  width: 100%;
  padding: 8px 3px;

  background: transparent;
  border: none;
  border-bottom: 1px solid #444444;
  border-radius: 0;
  outline: none;

  font-family: var(--font-main);
  font-size: 13px;

  color: var(--color-white);

  transition: border-color 0.3s ease;
}

.contacts__field input::placeholder {
  color: #777777;
  opacity: 1;
}

.contacts__field input:focus {
  border-color: var(--color-white);
}


/* ========================================
   SUBMIT BUTTON
======================================== */

.contacts__submit {
  align-self: flex-end;

  min-width: 120px;
  padding: 7px 18px;

  background: #cccccc;
  border: none;

  font-family: var(--font-main);
  font-size: 12px;
  font-weight: 700;

  color: var(--color-black);

  cursor: pointer;

  transition:
    background 0.3s ease,
    color 0.3s ease;
}

.contacts__submit:hover {
  background: var(--color-white);
}


/* ========================================
   TABLET
======================================== */

@media (max-width: 900px) {

  .contacts {
    gap: 35px;
    padding: 60px 5%;
  }

  .contacts__form {
    padding: 22px;
  }

}


/* ========================================
   MOBILE
======================================== */

@media (max-width: 600px) {

  .contacts {
    grid-template-columns: 1fr;
    gap: 45px;

    padding: 50px 25px 60px;
  }

  .contacts__info {
    max-width: 100%;
    margin: 0 auto;
  }

  .contacts__description {
    max-width: 100%;
  }

  .contacts__links {
    margin-top: 30px;
  }

  .contacts__form {
    max-width: 100%;
    padding: 22px 18px 25px;
  }

  .contacts__form-title {
    font-size: 20px;
  }

}

</style>
