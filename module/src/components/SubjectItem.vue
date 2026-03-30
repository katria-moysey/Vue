<template>
  <div class="item">
    <div>Назва предмету: {{ subject.name }}</div>
    <div>Години: {{ subject.hours }}</div>
    <div>Викладач: {{ subject.teacher }}</div>
    <div>Рейтинг: {{ subject.rating }}</div>
    <button @click="onDelete">Вилучити</button>
  </div>
</template>

<script>
export default {
  name: 'Subject',
  props: {
    subject: {
      type: Object,
      default: () => ({}),
    },
  },
  methods: {
    onDelete() {
      this.$emit('delete', this.subject.id)
    },
  },
}
</script>

<style>
.item {
  width: 300px;
  border: 15px solid green;
  padding: 50px;
  margin: 20px;
}
</style>
