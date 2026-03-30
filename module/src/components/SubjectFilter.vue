<template>
  <div class="filter-box">
    <label>Пошук за назвою: </label>
    <input type="text" :value="modelValue" @input="onInput" placeholder="Фільтрувати..." />
  </div>
</template>

<script>
export default {
  name: 'SubjectFilter',
  props: {
    modelValue: String,
    modelModifiers: {
      default: () => ({}),
    },
  },
  emits: ['update:modelValue'],
  methods: {
    onInput(subject) {
      let value = subject.target.value
      if (this.modelModifiers) {
        value = value.replace(/[0-9]/g, '')
      }
      this.$emit('update:modelValue', value)
    },
  },
}
</script>
