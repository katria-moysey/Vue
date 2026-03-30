<template>
  <div>
    <h2>Довідник студента</h2>
    <form-of-subject @add="addSubject" />
    <subject-filter v-model="filterTerm" />
    <div>Пошук за:{{ filterTerm }}</div>
    <div class="handbook">
      <subject
        v-for="subject in filteredList"
        :key="subject.id"
        :subject="subject"
        @delete="onDelete"
      />
    </div>

    />
  </div>
</template>

<script>
import FormOfSubject from './FormOfSubject.vue'
import Subject from './SubjectItem.vue'
import SubjectFilter from './SubjectFilter.vue'

export default {
  name: 'ListOfSubjects',
  components: {
    FormOfSubject,
    Subject,
    SubjectFilter,
  },

  data() {
    return {
      filterTerm: '',
      subjectList: [
        { id: 1, name: 'Vue', hours: 40, teacher: 'Брила', rating: 95 },
        { id: 2, name: 'Теорія імовірностей', hours: 60, teacher: 'Синявська', rating: 88 },
        { id: 3, name: 'Алгоритми', hours: 30, teacher: 'Антосяк', rating: 70 },
        { id: 4, name: 'Kotlin', hours: 30, teacher: 'Семчишин', rating: 78 },
        { id: 5, name: 'Антикорупція', hours: 30, teacher: 'Хохлова', rating: 98 },
      ],
    }
  },
  computed: {
    filteredList() {
      const query = this.filterTerm.toLowerCase()
      return this.subjectList.filter((subject) => subject.name.toLowerCase().includes(query))
    },
  },

  methods: {
    addSubject(subject) {
      this.subjectList.push(subject)
    },
    onDelete(subjectIdToRemove) {
      this.subjectList = this.subjectList.filter((subject) => subject.id !== subjectIdToRemove)
    },
  },
}
</script>

<style>
.handbook {
  display: flex;
}
</style>
