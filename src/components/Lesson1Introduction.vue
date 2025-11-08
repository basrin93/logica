<template>
  <div class="lesson">
    <h2>Урок 1: Что такое логика? 🤔</h2>

    <section class="explanation">
      <h3>🌟 Представь, что ты детектив!</h3>
      <p>
        Логика — это наука о том, как правильно мыслить и делать выводы.
        Она помогает нам отличать правду от выдумки, находить ошибки в рассуждениях
        и доказывать свою точку зрения.
      </p>
    </section>

    <!-- Интерактивная анимация: Детектив -->
    <div class="interactive-box">
      <h4>🔍 Попробуй сам!</h4>
      <div class="detective-game">
        <div class="clue-box" :class="{ active: showClue1 }">
          <button @click="showClue1 = !showClue1" class="clue-btn">
            Улика 1: Все кошки мяукают
          </button>
          <transition name="fade">
            <div v-if="showClue1" class="clue-content">
              <div class="cat-animation">
                🐱 → Мяу! 🗣️
              </div>
            </div>
          </transition>
        </div>

        <div class="clue-box" :class="{ active: showClue2 }">
          <button @click="showClue2 = !showClue2" class="clue-btn">
            Улика 2: Мурзик — это кошка
          </button>
          <transition name="fade">
            <div v-if="showClue2" class="clue-content">
              <div class="cat-animation">
                🏷️ Мурзик = 🐱
              </div>
            </div>
          </transition>
        </div>

        <div class="conclusion-box">
          <button
            @click="showConclusion = !showConclusion"
            class="conclusion-btn"
            :class="{ correct: showConclusion }"
          >
            ❓ Что можно сказать про Мурзика?
          </button>
          <transition name="slide">
            <div v-if="showConclusion" class="conclusion-content">
              <div class="conclusion-animation">
                <div class="logic-flow">
                  <span>Все кошки мяукают</span>
                  <span class="arrow">↓</span>
                  <span>Мурзик — кошка</span>
                  <span class="arrow">↓</span>
                  <span class="result">✅ Мурзик мяукает!</span>
                </div>
              </div>
              <p class="explanation-text">
                Это называется <strong>дедуктивное умозаключение</strong> —
                мы делаем вывод от общего к частному!
              </p>
            </div>
          </transition>
        </div>
      </div>
    </div>

    <section class="explanation">
      <h3>🎯 Зачем нужна логика?</h3>
      <div class="benefits-grid">
        <div
          v-for="(benefit, index) in benefits"
          :key="index"
          class="benefit-card"
          :style="{ animationDelay: index * 0.2 + 's' }"
          @mouseenter="benefit.hovered = true"
          @mouseleave="benefit.hovered = false"
        >
          <div class="benefit-icon" :class="{ bounce: benefit.hovered }">
            {{ benefit.icon }}
          </div>
          <h4>{{ benefit.title }}</h4>
          <p>{{ benefit.description }}</p>
        </div>
      </div>
    </section>

    <!-- Интерактивный тест -->
    <div class="quiz-box">
      <h3>🎮 Мини-тест: Логично ли это?</h3>
      <div v-for="(question, qIndex) in questions" :key="qIndex" class="question">
        <p class="question-text">{{ question.text }}</p>
        <div class="answers">
          <button
            v-for="(answer, aIndex) in question.answers"
            :key="aIndex"
            @click="checkAnswer(qIndex, aIndex)"
            :class="[
              'answer-btn',
              {
                correct: question.selected === aIndex && answer.correct,
                wrong: question.selected === aIndex && !answer.correct,
                disabled: question.selected !== null
              }
            ]"
            :disabled="question.selected !== null"
          >
            {{ answer.text }}
          </button>
        </div>
        <transition name="fade">
          <div v-if="question.selected !== null" class="feedback">
            {{ question.answers[question.selected].feedback }}
          </div>
        </transition>
      </div>
    </div>

    <button @click="completeLesson" class="complete-btn" :disabled="!allQuestionsAnswered">
      {{ allQuestionsAnswered ? '✅ Завершить урок' : '❓ Ответь на все вопросы' }}
    </button>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'

const emit = defineEmits(['complete'])

const showClue1 = ref(false)
const showClue2 = ref(false)
const showConclusion = ref(false)

const benefits = reactive([
  {
    icon: '🧠',
    title: 'Развивает мышление',
    description: 'Учит думать ясно и последовательно',
    hovered: false
  },
  {
    icon: '🎯',
    title: 'Помогает в учёбе',
    description: 'Решать задачи по математике, физике, программированию',
    hovered: false
  },
  {
    icon: '🗣️',
    title: 'Улучшает общение',
    description: 'Убедительно доказывать свою точку зрения',
    hovered: false
  },
  {
    icon: '🔍',
    title: 'Находит ошибки',
    description: 'Видеть ошибки в рассуждениях других людей',
    hovered: false
  }
])

const questions = reactive([
  {
    text: 'Все птицы летают. Пингвин — это птица. Значит, пингвин летает?',
    selected: null,
    answers: [
      {
        text: 'Да, логично!',
        correct: false,
        feedback: '❌ Не совсем! Хотя рассуждение построено логично, первая посылка неверна — не все птицы летают. Пингвины и страусы не умеют летать!'
      },
      {
        text: 'Нет, это ошибка!',
        correct: true,
        feedback: '✅ Правильно! Это пример того, что логика должна опираться на правильные факты. Не все птицы летают!'
      }
    ]
  },
  {
    text: 'Если идёт дождь, то земля мокрая. Земля мокрая. Значит, идёт дождь?',
    selected: null,
    answers: [
      {
        text: 'Да, обязательно!',
        correct: false,
        feedback: '❌ Это логическая ошибка! Земля может быть мокрой по другим причинам: её полили из шланга, растаял снег и т.д.'
      },
      {
        text: 'Не обязательно',
        correct: true,
        feedback: '✅ Отлично! Земля может быть мокрой по разным причинам. Это называется "ошибка обратного следствия".'
      }
    ]
  }
])

const allQuestionsAnswered = computed(() =>
  questions.every(q => q.selected !== null)
)

const checkAnswer = (questionIndex, answerIndex) => {
  questions[questionIndex].selected = answerIndex
}

const completeLesson = () => {
  if (allQuestionsAnswered.value) {
    emit('complete')
  }
}
</script>

<style scoped>
.lesson {
  animation: fadeIn 0.5s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

h2 {
  color: #667eea;
  font-size: 2.2em;
  margin-bottom: 20px;
  text-align: center;
}

h3 {
  color: #764ba2;
  font-size: 1.6em;
  margin: 30px 0 15px;
}

.explanation {
  background: #f8f9ff;
  padding: 25px;
  border-radius: 15px;
  margin: 20px 0;
  border-left: 5px solid #667eea;
}

.explanation p {
  font-size: 1.15em;
  line-height: 1.8;
  color: #333;
}

.interactive-box {
  background: linear-gradient(135deg, #fff5e6 0%, #ffe6f0 100%);
  padding: 30px;
  border-radius: 20px;
  margin: 30px 0;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.interactive-box h4 {
  color: #ff6b6b;
  font-size: 1.4em;
  margin-bottom: 20px;
}

.detective-game {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.clue-box,
.conclusion-box {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
}

.clue-btn,
.conclusion-btn {
  width: 100%;
  padding: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  font-size: 1.1em;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.clue-btn:hover,
.conclusion-btn:hover {
  transform: scale(1.02);
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.3);
}

.conclusion-btn.correct {
  background: linear-gradient(135deg, #4caf50 0%, #45a049 100%);
}

.clue-content,
.conclusion-content {
  padding: 20px;
  background: white;
}

.cat-animation {
  font-size: 2em;
  text-align: center;
  padding: 20px;
  animation: bounce 1s infinite;
}

@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}

.logic-flow {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  font-size: 1.2em;
  padding: 20px;
}

.logic-flow .arrow {
  font-size: 2em;
  color: #667eea;
  animation: pulse 1s infinite;
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

.logic-flow .result {
  background: #4caf50;
  color: white;
  padding: 15px 30px;
  border-radius: 10px;
  font-weight: bold;
  animation: celebrate 0.5s ease;
}

@keyframes celebrate {
  0% {
    transform: scale(0);
  }
  50% {
    transform: scale(1.2);
  }
  100% {
    transform: scale(1);
  }
}

.explanation-text {
  margin-top: 15px;
  padding: 15px;
  background: #e8f5e9;
  border-radius: 10px;
  border-left: 4px solid #4caf50;
}

.benefits-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.benefit-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
  text-align: center;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  animation: slideIn 0.5s ease both;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.benefit-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
}

.benefit-icon {
  font-size: 3em;
  margin-bottom: 15px;
  transition: transform 0.3s ease;
}

.benefit-icon.bounce {
  animation: bounce 0.5s ease;
}

.quiz-box {
  background: #f0f7ff;
  padding: 30px;
  border-radius: 20px;
  margin: 30px 0;
}

.quiz-box h3 {
  color: #667eea;
  margin-top: 0;
}

.question {
  background: white;
  padding: 25px;
  border-radius: 15px;
  margin: 20px 0;
}

.question-text {
  font-size: 1.2em;
  font-weight: bold;
  margin-bottom: 15px;
  color: #333;
}

.answers {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.answer-btn {
  padding: 15px;
  background: #f5f5f5;
  border: 2px solid #ddd;
  border-radius: 10px;
  font-size: 1em;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: left;
}

.answer-btn:hover:not(:disabled) {
  background: #e8e8e8;
  border-color: #667eea;
  transform: translateX(5px);
}

.answer-btn.correct {
  background: #4caf50;
  color: white;
  border-color: #4caf50;
}

.answer-btn.wrong {
  background: #f44336;
  color: white;
  border-color: #f44336;
}

.answer-btn.disabled {
  cursor: not-allowed;
  opacity: 0.6;
}

.feedback {
  margin-top: 15px;
  padding: 15px;
  background: #fff8e1;
  border-radius: 10px;
  border-left: 4px solid #ffc107;
  font-size: 1.05em;
  line-height: 1.6;
}

.complete-btn {
  width: 100%;
  padding: 20px;
  background: linear-gradient(135deg, #4caf50 0%, #45a049 100%);
  color: white;
  border: none;
  border-radius: 15px;
  font-size: 1.3em;
  font-weight: bold;
  cursor: pointer;
  margin-top: 30px;
  transition: all 0.3s ease;
}

.complete-btn:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(76, 175, 80, 0.3);
}

.complete-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.slide-enter-active {
  transition: all 0.3s ease;
}

.slide-enter-from {
  opacity: 0;
  transform: translateY(-20px);
}
</style>
