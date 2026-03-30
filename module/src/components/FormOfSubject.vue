<template>
  <div>
    <h4>Форма нового предмету</h4>
    <div>
      <input v-model="name" type="text" placeholder="Назва предмету" />
    </div>
    <div>
      <input v-model.number="hours" type="number" placeholder="Кількість годин" />
    </div>
    <div>
      <input v-model="teacher" type="text" placeholder="Прізвище викладача" />
    </div>
    <div>
      <input v-model.number="rating" type="number" placeholder="Рейтинг" />
    </div>
    <button @click="onCreate">Додати до бази</button>
  </div>
</template>

<script>
export default {
  name: 'FormOFSubject',
  data() {
    return {
      name: '',
      hours: null,
      teacher: '',
      rating: null,
    }
  },
  methods: {
    onCreate() {
      const newSubject = {
        id: Date.now(),
        name: this.name,
        hours: this.hours,
        teacher: this.teacher,
        rating: this.rating,
      }
      this.$emit('add', newSubject)
      this.name = ''
      this.hours = null
      this.teacher = ''
      this.rating = null
    },
  },
}
</script>

<style>
input {
  width: 50%;
  padding: 12px;
  margin: 10px 0;
  box-sizing: border-box;
}
</style>
