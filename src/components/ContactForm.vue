<script setup lang="ts">
import { reactive } from 'vue'

const form = reactive({
  name: '',
  surname: '',
  telegram: '',
  phone: ''
})

function submitForm() {
  console.log('Данные формы:', { ...form })
}
</script>


<template>
  <form class="contact-form" @submit.prevent="submitForm">

    <h2 class="contact-form__title">Форма обратной связи</h2>

    <div class="contact-form__fields">

      <input
        class="contact-form__input"
        v-model="form.name"
        type="text"
        placeholder="Имя"
        required
      />

      <input
        class="contact-form__input"
        v-model="form.surname"
        type="text"
        placeholder="Фамилия"
        required
      />

      <input
        class="contact-form__input"
        v-model="form.telegram"
        type="text"
        placeholder="Telegram"
        required
      />

      <input
        class="contact-form__input"
        v-model="form.phone"
        type="tel"
        placeholder="Телефон (необязательно)"
      />

    </div>

    <button class="contact-form__submit" type="submit">
      Отправить
    </button>

  </form>
</template>

<style scoped>
/* ========================================
   CONTACT FORM
======================================== */

.contact-form {
  width: 100%;
  max-width: 450px;

  padding: 25px 26px 30px;

  display: flex;
  flex-direction: column;

  background: #191919;
}


/* TITLE */

.contact-form__title {
  margin-bottom: 40px;

  font-family: var(--font-main);
  font-size: 22px;
  font-weight: 700;

  color: var(--color-white);
}


/* FIELDS */

.contact-form__fields {
  display: flex;
  flex-direction: column;
  gap: 42px;
}

.contact-form__fields {
  width: 100%;
}

.contact-form__fields input {
  width: 100%;
  padding: 8px 3px;

  background: transparent;
  border: none;
  border-bottom: 1px solid #444;
  border-radius: 0;
  outline: none;

  font-family: var(--font-main);
  font-size: 13px;

  color: var(--color-white);

  transition: border-color 0.3s ease;
}

.contact-form__fields input::placeholder {
  color: #777;
  opacity: 1;
}

.contact-form__fields input:focus {
  border-color: var(--color-white);
}


/* SUBMIT */

.contact-form__submit {
  align-self: flex-end;

  margin-top: 40px;
  min-width: 120px;
  padding: 7px 18px;

  background: #ccc;
  border: none;

  font-family: var(--font-main);
  font-size: 12px;
  font-weight: 700;

  color: var(--color-black);

  cursor: pointer;

  transition: background 0.3s ease;
}

.contact-form__submit:hover {
  background: var(--color-white);
}


/* MOBILE */

@media (max-width: 600px) {
  .contact-form {
    max-width: 100%;
    padding: 22px 18px 25px;
  }

  .contact-form__title {
    font-size: 19px;
    margin-bottom: 35px;
  }

  .contact-form__fields {
    gap: 32px;
  }

  .contact-form__submit {
    margin-top: 30px;
  }
}
</style>