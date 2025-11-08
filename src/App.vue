<template>
  <div class="app">
    <!-- Шапка -->
    <header class="header">
      <h1>📚 Логика - Учебник для средней школы</h1>
      <p class="subtitle">По учебнику С.Н. Виноградова и А.Ф. Кузьмина</p>
      <div class="progress-bar">
        <div class="progress" :style="{ width: progress + '%' }"></div>
      </div>
      <p class="progress-text">Прогресс: {{ completedLessons }}/{{ lessons.length }} уроков</p>
    </header>

    <!-- Навигация -->
    <nav class="navigation">
      <button
        v-for="(lesson, index) in lessons"
        :key="index"
        @click="currentLesson = index"
        :class="['nav-btn', { active: currentLesson === index, completed: lesson.completed }]"
      >
        {{ index + 1 }}. {{ lesson.title }}
        <span v-if="lesson.completed" class="checkmark">✓</span>
      </button>
    </nav>

    <!-- Основной контент -->
    <main class="content">
      <component
        :is="lessons[currentLesson].component"
        @complete="markComplete"
      />

      <div class="lesson-navigation">
        <button
          @click="prevLesson"
          :disabled="currentLesson === 0"
          class="nav-control"
        >
          ← Предыдущий урок
        </button>
        <button
          @click="nextLesson"
          :disabled="currentLesson === lessons.length - 1"
          class="nav-control"
        >
          Следующий урок →
        </button>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import Lesson1Introduction from './components/Lesson1Introduction.vue'
import Lesson2Concepts from './components/Lesson2Concepts.vue'
import Lesson3ConceptRelations from './components/Lesson3ConceptRelations.vue'
import Lesson4ConceptOperations from './components/Lesson4ConceptOperations.vue'
import Lesson5Judgments from './components/Lesson5Judgments.vue'
import Lesson6JudgmentRelations from './components/Lesson6JudgmentRelations.vue'
import Lesson7LogicLaws from './components/Lesson7LogicLaws.vue'
import Lesson8Inference from './components/Lesson8Inference.vue'
import Lesson9Syllogisms from './components/Lesson9Syllogisms.vue'
import Lesson10Induction from './components/Lesson10Induction.vue'

const currentLesson = ref(0)

const lessons = ref([
  { title: 'Что такое логика?', component: Lesson1Introduction, completed: false },
  { title: 'Понятия', component: Lesson2Concepts, completed: false },
  { title: 'Отношения между понятиями', component: Lesson3ConceptRelations, completed: false },
  { title: 'Определение и деление понятий', component: Lesson4ConceptOperations, completed: false },
  { title: 'Суждения', component: Lesson5Judgments, completed: false },
  { title: 'Отношения между суждениями', component: Lesson6JudgmentRelations, completed: false },
  { title: 'Законы логики', component: Lesson7LogicLaws, completed: false },
  { title: 'Умозаключения', component: Lesson8Inference, completed: false },
  { title: 'Силлогизмы', component: Lesson9Syllogisms, completed: false },
  { title: 'Индуктивные умозаключения', component: Lesson10Induction, completed: false }
])

const completedLessons = computed(() =>
  lessons.value.filter(l => l.completed).length
)

const progress = computed(() =>
  (completedLessons.value / lessons.value.length) * 100
)

const markComplete = () => {
  lessons.value[currentLesson.value].completed = true
}

const nextLesson = () => {
  if (currentLesson.value < lessons.value.length - 1) {
    currentLesson.value++
  }
}

const prevLesson = () => {
  if (currentLesson.value > 0) {
    currentLesson.value--
  }
}
</script>

<style scoped>
.app {
  min-height: 100vh;
  padding: 20px;
}

.header {
  background: white;
  padding: 30px;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  text-align: center;
  margin-bottom: 30px;
}

.header h1 {
  color: #667eea;
  font-size: 2.5em;
  margin-bottom: 10px;
}

.subtitle {
  color: #666;
  font-size: 1.1em;
  margin-bottom: 20px;
}

.progress-bar {
  width: 100%;
  height: 10px;
  background: #e0e0e0;
  border-radius: 10px;
  overflow: hidden;
  margin: 20px 0 10px;
}

.progress {
  height: 100%;
  background: linear-gradient(90deg, #667eea 0%, #764ba2 100%);
  transition: width 0.5s ease;
}

.progress-text {
  color: #666;
  font-weight: bold;
}

.navigation {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 15px;
  margin-bottom: 30px;
}

.nav-btn {
  padding: 15px 20px;
  background: white;
  border: 3px solid #667eea;
  border-radius: 15px;
  font-size: 1em;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  font-weight: 600;
  color: #333;
}

.nav-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.3);
}

.nav-btn.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-color: #764ba2;
}

.nav-btn.completed {
  border-color: #4caf50;
}

.checkmark {
  position: absolute;
  top: 5px;
  right: 10px;
  color: #4caf50;
  font-size: 1.2em;
}

.content {
  background: white;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  min-height: 600px;
}

.lesson-navigation {
  display: flex;
  justify-content: space-between;
  margin-top: 40px;
  padding-top: 30px;
  border-top: 2px solid #e0e0e0;
}

.nav-control {
  padding: 15px 30px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 1em;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.nav-control:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.3);
}

.nav-control:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}
</style>
