<script>
export default {
  data() {
    return {
      name: "antonio",
      surname: "antonov",
      message: "Привіт з Vue!",
    };
  },
  methods: {
    changeMessage(word = 'new text') {
      this.message = word;
    },
  },
};
</script>

<template>
  <h1>{{ name }} {{ surname }}</h1>
  <h2>{{ message }}</h2>
  <input v-model="message" placeholder="Введи щось" />
  <button @click="changeMessage('Something new')">send</button>
</template>

<style scoped></style>
