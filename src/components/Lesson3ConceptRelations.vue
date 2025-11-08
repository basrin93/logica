<template>
  <div class="lesson">
    <h2>Урок 3: Отношения между понятиями 🔗</h2>

    <section class="explanation">
      <h3>🎭 Как понятия связаны между собой?</h3>
      <p>
        Понятия могут быть связаны друг с другом разными способами.
        Представь, что понятия — это круги. Давай посмотрим, как они могут располагаться!
      </p>
    </section>

    <!-- Интерактивные диаграммы Эйлера -->
    <div class="interactive-box">
      <h4>⭕ Круги Эйлера</h4>
      <p class="hint">Нажми на каждый тип отношений, чтобы увидеть анимацию!</p>

      <div class="relations-grid">
        <div
          v-for="(relation, index) in relations"
          :key="index"
          class="relation-card"
          @click="selectRelation(index)"
          :class="{ active: selectedRelation === index }"
        >
          <h5>{{ relation.name }}</h5>
          <p class="relation-desc">{{ relation.description }}</p>

          <svg class="euler-diagram" viewBox="0 0 300 200">
            <!-- Тождественность -->
            <g v-if="relation.type === 'identical'">
              <circle
                cx="150"
                cy="100"
                r="60"
                :fill="selectedRelation === index ? '#667eea' : '#e0e0e0'"
                :class="{ pulse: selectedRelation === index }"
              />
              <text x="150" y="105" text-anchor="middle" fill="white" font-size="16">A = B</text>
            </g>

            <!-- Подчинение -->
            <g v-if="relation.type === 'subordination'">
              <circle
                cx="150"
                cy="100"
                r="70"
                fill="#764ba2"
                opacity="0.7"
                :class="{ pulse: selectedRelation === index }"
              />
              <circle
                cx="150"
                cy="100"
                r="40"
                :fill="selectedRelation === index ? '#667eea' : '#e0e0e0'"
                :class="{ pulse: selectedRelation === index }"
              />
              <text x="150" y="75" text-anchor="middle" fill="white" font-size="14">A</text>
              <text x="150" y="155" text-anchor="middle" fill="white" font-size="14">B</text>
            </g>

            <!-- Пересечение -->
            <g v-if="relation.type === 'intersection'">
              <circle
                cx="120"
                cy="100"
                r="50"
                :fill="selectedRelation === index ? '#667eea' : '#e0e0e0'"
                opacity="0.7"
                :class="{ pulse: selectedRelation === index }"
              />
              <circle
                cx="180"
                cy="100"
                r="50"
                :fill="selectedRelation === index ? '#764ba2' : '#e0e0e0'"
                opacity="0.7"
                :class="{ pulse: selectedRelation === index }"
              />
              <text x="100" y="105" text-anchor="middle" fill="white" font-size="16">A</text>
              <text x="200" y="105" text-anchor="middle" fill="white" font-size="16">B</text>
            </g>

            <!-- Исключение -->
            <g v-if="relation.type === 'exclusion'">
              <circle
                cx="100"
                cy="100"
                r="50"
                :fill="selectedRelation === index ? '#667eea' : '#e0e0e0'"
                :class="{ pulse: selectedRelation === index }"
              />
              <circle
                cx="200"
                cy="100"
                r="50"
                :fill="selectedRelation === index ? '#764ba2' : '#e0e0e0'"
                :class="{ pulse: selectedRelation === index }"
              />
              <text x="100" y="105" text-anchor="middle" fill="white" font-size="16">A</text>
              <text x="200" y="105" text-anchor="middle" fill="white" font-size="16">B</text>
            </g>

            <!-- Соподчинение -->
            <g v-if="relation.type === 'coordination'">
              <circle cx="150" cy="80" r="80" fill="#764ba2" opacity="0.5" />
              <circle
                cx="120"
                cy="120"
                r="35"
                :fill="selectedRelation === index ? '#667eea' : '#e0e0e0'"
                :class="{ pulse: selectedRelation === index }"
              />
              <circle
                cx="180"
                cy="120"
                r="35"
                :fill="selectedRelation === index ? '#4caf50' : '#e0e0e0'"
                :class="{ pulse: selectedRelation === index }"
              />
              <text x="150" y="45" text-anchor="middle" fill="white" font-size="14">C</text>
              <text x="120" y="125" text-anchor="middle" fill="white" font-size="14">A</text>
              <text x="180" y="125" text-anchor="middle" fill="white" font-size="14">B</text>
            </g>
          </svg>

          <transition name="fade">
            <div v-if="selectedRelation === index" class="examples">
              <p class="example-title">Примеры:</p>
              <div
                v-for="(example, eIndex) in relation.examples"
                :key="eIndex"
                class="example-item"
                :style="{ animationDelay: eIndex * 0.1 + 's' }"
              >
                {{ example }}
              </div>
            </div>
          </transition>
        </div>
      </div>
    </div>

    <!-- Интерактивная игра -->
    <div class="game-box">
      <h3>🎮 Определи отношение между понятиями!</h3>

      <div class="game-questions">
        <div
          v-for="(question, qIndex) in gameQuestions"
          :key="qIndex"
          class="game-question"
        >
          <div class="concept-pair">
            <div class="concept-bubble">{{ question.concept1 }}</div>
            <div class="vs">⟷</div>
            <div class="concept-bubble">{{ question.concept2 }}</div>
          </div>

          <div class="answer-options">
            <button
              v-for="(option, oIndex) in relationOptions"
              :key="oIndex"
              @click="answerQuestion(qIndex, option.type)"
              :class="[
                'option-btn',
                {
                  correct: question.answered && question.userAnswer === option.type && question.correct,
                  wrong: question.answered && question.userAnswer === option.type && !question.correct,
                  disabled: question.answered
                }
              ]"
              :disabled="question.answered"
            >
              {{ option.name }}
            </button>
          </div>

          <transition name="slide">
            <div v-if="question.answered" class="question-feedback">
              <p :class="question.correct ? 'correct-feedback' : 'wrong-feedback'">
                {{ question.correct ? '✅ Правильно!' : '❌ Неправильно' }}
              </p>
              <p class="explanation-text">{{ question.explanation }}</p>
            </div>
          </transition>
        </div>
      </div>

      <div v-if="allAnswered" class="game-score">
        <h4>🎉 Результат</h4>
        <p class="score-text">
          Правильных ответов: {{ correctCount }} из {{ gameQuestions.length }}
        </p>
        <div class="score-bar">
          <div
            class="score-fill"
            :style="{ width: (correctCount / gameQuestions.length) * 100 + '%' }"
          ></div>
        </div>
      </div>
    </div>

    <button @click="completeLesson" class="complete-btn">
      ✅ Завершить урок
    </button>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'

const emit = defineEmits(['complete'])

const selectedRelation = ref(null)

const relations = [
  {
    name: 'Тождественность',
    type: 'identical',
    description: 'Понятия полностью совпадают по объёму',
    examples: [
      'Квадрат ⟷ Равносторонний прямоугольник',
      'Столица России ⟷ Москва',
      'H₂O ⟷ Вода'
    ]
  },
  {
    name: 'Подчинение',
    type: 'subordination',
    description: 'Объём одного понятия полностью входит в объём другого',
    examples: [
      'Роза ⊂ Цветок',
      'Москва ⊂ Город',
      'Треугольник ⊂ Геометрическая фигура'
    ]
  },
  {
    name: 'Пересечение',
    type: 'intersection',
    description: 'Понятия частично совпадают',
    examples: [
      'Школьник ∩ Спортсмен',
      'Писатель ∩ Учёный',
      'Красный предмет ∩ Круглый предмет'
    ]
  },
  {
    name: 'Исключение',
    type: 'exclusion',
    description: 'Понятия не имеют общих элементов',
    examples: [
      'Кошка ∦ Собака',
      'Чётное число ∦ Нечётное число',
      'День ∦ Ночь'
    ]
  },
  {
    name: 'Соподчинение',
    type: 'coordination',
    description: 'Понятия подчинены общему понятию, но не пересекаются',
    examples: [
      'Яблоко, Груша ⊂ Фрукт',
      'Физика, Химия ⊂ Наука',
      'Красный, Синий ⊂ Цвет'
    ]
  }
]

const relationOptions = [
  { name: 'Тождественность', type: 'identical' },
  { name: 'Подчинение', type: 'subordination' },
  { name: 'Пересечение', type: 'intersection' },
  { name: 'Исключение', type: 'exclusion' },
  { name: 'Соподчинение', type: 'coordination' }
]

const gameQuestions = reactive([
  {
    concept1: 'Берёза',
    concept2: 'Дерево',
    correctAnswer: 'subordination',
    explanation: 'Берёза — это один из видов дерева, поэтому здесь отношение подчинения',
    answered: false,
    userAnswer: null,
    correct: false
  },
  {
    concept1: 'Студент',
    concept2: 'Музыкант',
    correctAnswer: 'intersection',
    explanation: 'Студент может быть музыкантом, и музыкант может быть студентом — понятия пересекаются',
    answered: false,
    userAnswer: null,
    correct: false
  },
  {
    concept1: 'Планета',
    concept2: 'Звезда',
    correctAnswer: 'exclusion',
    explanation: 'Планета и звезда — разные космические объекты, они не пересекаются',
    answered: false,
    userAnswer: null,
    correct: false
  },
  {
    concept1: 'Дуб',
    concept2: 'Клён',
    correctAnswer: 'coordination',
    explanation: 'И дуб, и клён — виды деревьев, но они не пересекаются (соподчинение)',
    answered: false,
    userAnswer: null,
    correct: false
  }
])

const selectRelation = (index) => {
  selectedRelation.value = selectedRelation.value === index ? null : index
}

const answerQuestion = (questionIndex, answer) => {
  const question = gameQuestions[questionIndex]
  question.answered = true
  question.userAnswer = answer
  question.correct = answer === question.correctAnswer
}

const allAnswered = computed(() =>
  gameQuestions.every(q => q.answered)
)

const correctCount = computed(() =>
  gameQuestions.filter(q => q.correct).length
)

const completeLesson = () => {
  emit('complete')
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
  background: linear-gradient(135deg, #e8f5ff 0%, #f0e8ff 100%);
  padding: 30px;
  border-radius: 20px;
  margin: 30px 0;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.interactive-box h4 {
  color: #667eea;
  font-size: 1.4em;
  margin-bottom: 10px;
}

.hint {
  color: #666;
  font-style: italic;
  margin-bottom: 20px;
}

.relations-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.relation-card {
  background: white;
  padding: 20px;
  border-radius: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 3px solid transparent;
}

.relation-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
}

.relation-card.active {
  border-color: #667eea;
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.3);
}

.relation-card h5 {
  color: #667eea;
  font-size: 1.2em;
  margin-bottom: 8px;
}

.relation-desc {
  color: #666;
  font-size: 0.95em;
  margin-bottom: 15px;
}

.euler-diagram {
  width: 100%;
  height: 200px;
  margin: 15px 0;
}

.pulse {
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% {
    opacity: 1;
  }
  50% {
    opacity: 0.6;
  }
}

.examples {
  margin-top: 15px;
  padding-top: 15px;
  border-top: 2px solid #f0f0f0;
}

.example-title {
  font-weight: bold;
  color: #667eea;
  margin-bottom: 10px;
}

.example-item {
  background: #f8f9ff;
  padding: 10px 15px;
  border-radius: 8px;
  margin: 8px 0;
  animation: slideIn 0.3s ease both;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateX(-10px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.game-box {
  background: linear-gradient(135deg, #fff8e6 0%, #ffe8f0 100%);
  padding: 30px;
  border-radius: 20px;
  margin: 30px 0;
}

.game-box h3 {
  color: #ff6b6b;
  margin-top: 0;
}

.game-questions {
  display: flex;
  flex-direction: column;
  gap: 25px;
}

.game-question {
  background: white;
  padding: 25px;
  border-radius: 15px;
}

.concept-pair {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  margin-bottom: 20px;
}

.concept-bubble {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 15px 25px;
  border-radius: 30px;
  font-size: 1.1em;
  font-weight: bold;
  min-width: 120px;
  text-align: center;
}

.vs {
  font-size: 2em;
  color: #667eea;
  font-weight: bold;
}

.answer-options {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  justify-content: center;
}

.option-btn {
  padding: 12px 20px;
  background: #f5f5f5;
  border: 2px solid #ddd;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1em;
}

.option-btn:hover:not(:disabled) {
  background: #e8e8e8;
  border-color: #667eea;
  transform: translateY(-2px);
}

.option-btn.correct {
  background: #4caf50;
  color: white;
  border-color: #4caf50;
}

.option-btn.wrong {
  background: #f44336;
  color: white;
  border-color: #f44336;
}

.option-btn.disabled {
  cursor: not-allowed;
  opacity: 0.7;
}

.question-feedback {
  margin-top: 20px;
  padding: 20px;
  border-radius: 10px;
  background: #f8f9ff;
}

.correct-feedback {
  color: #4caf50;
  font-weight: bold;
  font-size: 1.2em;
  margin-bottom: 10px;
}

.wrong-feedback {
  color: #f44336;
  font-weight: bold;
  font-size: 1.2em;
  margin-bottom: 10px;
}

.explanation-text {
  color: #333;
  line-height: 1.6;
}

.game-score {
  background: white;
  padding: 25px;
  border-radius: 15px;
  text-align: center;
  margin-top: 25px;
}

.game-score h4 {
  color: #4caf50;
  font-size: 1.5em;
  margin-bottom: 15px;
}

.score-text {
  font-size: 1.2em;
  font-weight: bold;
  margin-bottom: 15px;
}

.score-bar {
  width: 100%;
  height: 30px;
  background: #e0e0e0;
  border-radius: 15px;
  overflow: hidden;
}

.score-fill {
  height: 100%;
  background: linear-gradient(90deg, #4caf50 0%, #45a049 100%);
  transition: width 1s ease;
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

.complete-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(76, 175, 80, 0.3);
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
  transition: all 0.4s ease;
}

.slide-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
