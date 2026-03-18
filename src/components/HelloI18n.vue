<template>
  <div style="max-width: 600px; margin: 0 auto; text-align: left">
    <h2>{{ $t("title") }}</h2>

    <p>{{ $t("hello", { name }) }}</p>
    <p>{{ $t("email", { email }) }}</p>
    <p>{{ $t("goodbye") }}</p>

    <hr />

    <h3>{{ $t("plurals.title") }}</h3>
    <p>{{ $tc("car", 0) }}</p>
    <p>{{ $tc("car", 1) }}</p>
    <p>{{ $tc("car", 2) }}</p>
    <p>{{ $tc("person", 0) }}</p>
    <p>{{ $tc("person", 1) }}</p>
    <p>{{ $tc("person", 5) }}</p>
    <p>{{ $tc("apple", 0) }}</p>
    <p>{{ $tc("apple", 1) }}</p>
    <p>{{ $tc("apple", 3) }}</p>

    <hr />

    <h3>{{ $t("date.title") }}</h3>
    <p>{{ $d(new Date(), "long") }}</p>
    <p>{{ $d(new Date(), "short") }}</p>

    <hr />

    <h3>{{ $t("number.title") }}</h3>
    <p>{{ $n(1234.56, "currency") }}</p>
    <p>{{ product.name }}: {{ $n(product.price, "currency") }}</p>
    <p>{{ product.stock }} {{ $t("stockUnits") }}</p>

    <div>
      <i18n-n :value="4500.45" format="currency">
        <template #currency="{ currency }">
          <span style="color: red; font-weight: bold">{{ currency }}</span>
        </template>
        <template #integer="{ integer }">
          <span style="color: red">{{ integer }}</span>
        </template>
        <template #fraction="{ fraction }">
          <span style="color: blue">{{ fraction }}</span>
        </template>
      </i18n-n>
    </div>

    <hr />

    <i18n path="terms" tag="p">
      <template #termsURL>
        <a href="/terms" target="_blank">{{ $t("termsLink") }}</a>
      </template>
    </i18n>

    <hr />

    <div>
      <button @click="setLocale('en')" class="button">English</button>
      <button @click="setLocale('es')" class="button">Español</button>
      <button @click="setLocale('ru')" class="button">Русский</button>
    </div>
  </div>
</template>

<script>
const products = {
  en: { name: "Red Jeans", stock: 4, price: 89 },
  es: { name: "Vaqueros Rojos", stock: 9, price: 99 },
  ru: { name: "Красные джинсы", stock: 7, price: 7500 }
};

export default {
  name: "HelloI18n",
  data() {
    return {
      name: "amir",
      email: "amir@mail.ru"
    };
  },
  methods: {
    setLocale(locale) {
      this.$i18n.locale = locale;
      localStorage.setItem("locale", locale);
    }
  },
  computed: {
    product() {
      const lang = this.$i18n.locale.split("-")[0];
      return products[lang] || products.en;
    }
  }
};
</script>