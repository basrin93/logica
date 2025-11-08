<template>
  <div class="lesson">
    <h2>Урок 6: Отношения между суждениями 🔄</h2>

    <section class="explanation">
      <h3>🎭 Как суждения связаны?</h3>
      <p>
        Суждения могут быть совместимыми или несовместимыми.
        Представь двух друзей: они могут дружить (совместимы) или спорить (несовместимы)!
      </p>
    </section>

    <!-- Логический квадрат с отношениями -->
    <div class="interactive-box">
      <h4>⬛ Логический квадрат отношений</h4>
      <p class="hint">Нажми на линии, чтобы узнать об отношениях!</p>

      <div class="square-container">
        <div class="square-vertices">
          <div class="vertex a-vertex" :class="{ highlight: highlightA }">
            <div class="vertex-label">A</div>
            <div class="vertex-text">Все S есть P</div>
          </div>

          <div class="vertex e-vertex" :class="{ highlight: highlightE }">
            <div class="vertex-label">E</div>
            <div class="vertex-text">Ни один S не есть P</div>
          </div>

          <div class="vertex i-vertex" :class="{ highlight: highlightI }">
            <div class="vertex-label">I</div>
            <div class="vertex-text">Некоторые S есть P</div>
          </div>

          <div class="vertex o-vertex" :class="{ highlight: highlightO }">
            <div class="vertex-label">O</div>
            <div class="vertex-text">Некоторые S не есть P</div>
          </div>
        </div>

        <svg class="square-svg" viewBox="0 0 500 500">
          <!-- Противоположность (A-E) -->
          <g
            @click="selectRelation('contrary')"
            :class="{ active: selectedRelation === 'contrary' }"
            class="relation-line"
          >
            <line x1="100" y1="100" x2="400" y2="100" stroke="#f44336" stroke-width="4"/>
            <text x="250" y="85" text-anchor="middle" fill="#f44336" font-weight="bold">Противоположность</text>
          </g>

          <!-- Подпротивоположность (I-O) -->
          <g
            @click="selectRelation('subcontrary')"
            :class="{ active: selectedRelation === 'subcontrary' }"
            class="relation-line"
          >
            <line x1="100" y1="400" x2="400" y2="400" stroke="#4caf50" stroke-width="4"/>
            <text x="250" y="430" text-anchor="middle" fill="#4caf50" font-weight="bold">Подпротивоположность</text>
          </g>

          <!-- Подчинение (A-I) -->
          <g
            @click="selectRelation('subordinationAI')"
            :class="{ active: selectedRelation === 'subordinationAI' }"
            class="relation-line"
          >
            <line x1="100" y1="100" x2="100" y2="400" stroke="#2196f3" stroke-width="4"/>
            <text x="60" y="250" text-anchor="middle" fill="#2196f3" font-weight="bold" transform="rotate(-90, 60, 250)">Подчинение</text>
          </g>

          <!-- Подчинение (E-O) -->
          <g
            @click="selectRelation('subordinationEO')"
            :class="{ active: selectedRelation === 'subordinationEO' }"
            class="relation-line"
          >
            <line x1="400" y1="100" x2="400" y2="400" stroke="#2196f3" stroke-width="4"/>
            <text x="440" y="250" text-anchor="middle" fill="#2196f3" font-weight="bold" transform="rotate(90, 440, 250)">Подчинение</text>
          </g>

          <!-- Противоречие (A-O) -->
          <g
            @click="selectRelation('contradictionAO')"
            :class="{ active: selectedRelation === 'contradictionAO' }"
            class="relation-line"
          >
            <line x1="100" y1="100" x2="400" y2="400" stroke="#ff9800" stroke-width="4" stroke-dasharray="10,5"/>
            <text x="250" y="270" text-anchor="middle" fill="#ff9800" font-weight="bold">Противоречие</text>
          </g>

          <!-- Противоречие (E-I) -->
          <g
            @click="selectRelation('contradictionEI')"
            :class="{ active: selectedRelation === 'contradictionEI' }"
            class="relation-line"
          >
            <line x1="400" y1="100" x2="100" y2="400" stroke="#ff9800" stroke-width="4" stroke-dasharray="10,5"/>
            <text x="250" y="230" text-anchor="middle" fill="#ff9800" font-weight="bold">Противоречие</text>
          </g>
        </svg>
      </div>

      <transition name="fade" mode="out-in">
        <div v-if="selectedRelation" class="relation-info">
          <h5>{{ relations[selectedRelation].name }}</h5>
          <p class="relation-desc">{{ relations[selectedRelation].description }}</p>

          <div class="truth-table">
            <h6>Таблица истинности:</h6>
            <div class="table-grid">
              <div class="table-row header">
                <div>Если первое...</div>
                <div>То второе...</div>
              </div>
              <div
                v-for="(row, index) in relations[selectedRelation].truthTable"
                :key="index"
                class="table-row"
              >
                <div :class="['cell', row.first]">{{ row.first }}</div>
                <div :class="['cell', row.second]">{{ row.second }}</div>
              </div>
            </div>
          </div>

          <div class="relation-example">
            <strong>Пример:</strong>
            <div class="example-pair">
              <div class="example-item">{{ relations[selectedRelation].example1 }}</div>
              <div class="example-item">{{ relations[selectedRelation].example2 }}</div>
            </div>
          </div>
        </div>
      </transition>
    </div>

    <!-- Интерактивная игра -->
    <div class="game-box">
      <h3>🎮 Определи отношение между суждениями!</h3>

      <div class="game-tasks">
        <div
          v-for="(task, index) in gameTasks"
          :key="index"
          class="game-task"
        >
          <div class="task-pair">
            <div class="judgment-card j1">
              <div class="j-number">1</div>
              <p>{{ task.judgment1 }}</p>
            </div>

            <div class="vs-mark">⟷</div>

            <div class="judgment-card j2">
              <div class="j-number">2</div>
              <p>{{ task.judgment2 }}</p>
            </div>
          </div>

          <div class="task-question">
            <p>Какое отношение между этими суждениями?</p>
            <div class="task-options">
              <button
                v-for="option in relationOptions"
                :key="option.value"
                @click="answerTask(index, option.value)"
                :class="[
                  'option-btn',
                  {
                    selected: task.userAnswer === option.value,
                    correct: task.checked && task.userAnswer === task.correct,
                    wrong: task.checked && task.userAnswer !== task.correct && task.userAnswer === option.value
                  }
                ]"
                :disabled="task.checked"
              >
                {{ option.label }}
              </button>
            </div>
          </div>

          <transition name="slide">
            <div v-if="task.checked" class="task-feedback">
              <p :class="task.userAnswer === task.correct ? 'correct-text' : 'wrong-text'">
                {{ task.userAnswer === task.correct ? '✅ Правильно!' : '❌ Неправильно' }}
              </p>
              <p class="feedback-text">{{ task.explanation }}</p>
            </div>
          </transition>
        </div>
      </div>
    </div>

    <!-- Практическое применение -->
    <div class="practice-box">
      <h3>💡 Зачем это нужно?</h3>

      <div class="use-cases">
        <div
          v-for="(useCase, index) in useCases"
          :key="index"
          class="use-case-card"
          @click="useCase.expanded = !useCase.expanded"
        >
          <div class="use-case-header">
            <span class="use-case-icon">{{ useCase.icon }}</span>
            <h5>{{ useCase.title }}</h5>
          </div>

          <transition name="expand">
            <div v-if="useCase.expanded" class="use-case-content">
              <p>{{ useCase.description }}</p>
              <div class="use-case-example">
                <strong>Пример:</strong>
                <p>{{ useCase.example }}</p>
              </div>
            </div>
          </transition>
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

const highlightA = computed(() => selectedRelation.value?.includes('A'))
const highlightE = computed(() => selectedRelation.value?.includes('E'))
const highlightI = computed(() => selectedRelation.value?.includes('I'))
const highlightO = computed(() => selectedRelation.value?.includes('O'))

const relations = {
  contrary: {
    name: 'Противоположность (A ⟷ E)',
    description: 'Не могут быть вместе истинными, но могут быть вместе ложными',
    truthTable: [
      { first: 'Истина', second: 'Ложь' },
      { first: 'Ложь', second: 'Может быть истинным или ложным' }
    ],
    example1: 'Все люди добрые',
    example2: 'Ни один человек не добрый'
  },
  subcontrary: {
    name: 'Подпротивоположность (I ⟷ O)',
    description: 'Не могут быть вместе ложными, но могут быть вместе истинными',
    truthTable: [
      { first: 'Ложь', second: 'Истина' },
      { first: 'Истина', second: 'Может быть истинным или ложным' }
    ],
    example1: 'Некоторые птицы летают',
    example2: 'Некоторые птицы не летают'
  },
  subordinationAI: {
    name: 'Подчинение (A → I)',
    description: 'Если общее истинно, то частное истинно. Если частное ложно, то общее ложно',
    truthTable: [
      { first: 'Истина (A)', second: 'Истина (I)' },
      { first: 'Ложь (A)', second: 'Неопределённо (I)' }
    ],
    example1: 'Все металлы проводят ток',
    example2: 'Некоторые металлы проводят ток'
  },
  subordinationEO: {
    name: 'Подчинение (E → O)',
    description: 'Если общее истинно, то частное истинно. Если частное ложно, то общее ложно',
    truthTable: [
      { first: 'Истина (E)', second: 'Истина (O)' },
      { first: 'Ложь (E)', second: 'Неопределённо (O)' }
    ],
    example1: 'Ни один камень не живой',
    example2: 'Некоторые камни не живые'
  },
  contradictionAO: {
    name: 'Противоречие (A ⟷ O)',
    description: 'Не могут быть вместе истинными и не могут быть вместе ложными',
    truthTable: [
      { first: 'Истина', second: 'Ложь' },
      { first: 'Ложь', second: 'Истина' }
    ],
    example1: 'Все студенты сдали экзамен',
    example2: 'Некоторые студенты не сдали экзамен'
  },
  contradictionEI: {
    name: 'Противоречие (E ⟷ I)',
    description: 'Не могут быть вместе истинными и не могут быть вместе ложными',
    truthTable: [
      { first: 'Истина', second: 'Ложь' },
      { first: 'Ложь', second: 'Истина' }
    ],
    example1: 'Ни один цветок не красный',
    example2: 'Некоторые цветы красные'
  }
}

const relationOptions = [
  { label: 'Противоположность', value: 'contrary' },
  { label: 'Подпротивоположность', value: 'subcontrary' },
  { label: 'Подчинение', value: 'subordination' },
  { label: 'Противоречие', value: 'contradiction' }
]

const gameTasks = reactive([
  {
    judgment1: 'Все планеты Солнечной системы имеют спутники',
    judgment2: 'Ни одна планета Солнечной системы не имеет спутников',
    correct: 'contrary',
    userAnswer: null,
    checked: false,
    explanation: 'Это противоположность (A-E). Оба суждения не могут быть вместе истинными.'
  },
  {
    judgment1: 'Некоторые студенты отличники',
    judgment2: 'Некоторые студенты не отличники',
    correct: 'subcontrary',
    userAnswer: null,
    checked: false,
    explanation: 'Это подпротивоположность (I-O). Оба суждения могут быть истинными одновременно.'
  },
  {
    judgment1: 'Все розы — цветы',
    judgment2: 'Некоторые розы не цветы',
    correct: 'contradiction',
    userAnswer: null,
    checked: false,
    explanation: 'Это противоречие (A-O). Если первое истинно, второе обязательно ложно, и наоборот.'
  },
  {
    judgment1: 'Все люди смертны',
    judgment2: 'Некоторые люди смертны',
    correct: 'subordination',
    userAnswer: null,
    checked: false,
    explanation: 'Это подчинение (A-I). Если общее суждение истинно, то и частное обязательно истинно.'
  }
])

const useCases = reactive([
  {
    icon: '🎯',
    title: 'Проверка логичности',
    description: 'Помогает найти противоречия в рассуждениях',
    example: 'Если кто-то говорит "Все ученики сдали экзамен" и "Некоторые ученики не сдали", то это противоречие!',
    expanded: false
  },
  {
    icon: '🔍',
    title: 'Поиск ошибок',
    description: 'Выявляет несовместимые утверждения',
    example: 'В детективах часто ищут противоречия в показаниях свидетелей',
    expanded: false
  },
  {
    icon: '💡',
    title: 'Построение доказательств',
    description: 'Используется в математике и науке',
    example: 'Метод "от противного": предполагаем противоположное и ищем противоречие',
    expanded: false
  }
])

const selectRelation = (relation) => {
  selectedRelation.value = selectedRelation.value === relation ? null : relation
}

const answerTask = (index, answer) => {
  gameTasks[index].userAnswer = answer
  gameTasks[index].checked = true
}

const completeLesson = () => {
  emit('complete')
}
</script>

<style scoped>
.lesson {
  animation: fadeIn 0.5s ease;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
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

.interactive-box, .game-box, .practice-box {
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

.square-container {
  position: relative;
  max-width: 600px;
  margin: 30px auto;
}

.square-vertices {
  position: relative;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 300px 300px;
}

.vertex {
  background: white;
  padding: 20px;
  border-radius: 15px;
  text-align: center;
  border: 3px solid;
  transition: all 0.3s ease;
  z-index: 10;
  position: relative;
}

.vertex.highlight {
  transform: scale(1.1);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.4);
}

.a-vertex { border-color: #4caf50; }
.e-vertex { border-color: #f44336; }
.i-vertex { border-color: #2196f3; }
.o-vertex { border-color: #ff9800; }

.vertex-label {
  font-size: 2em;
  font-weight: bold;
  color: #667eea;
  margin-bottom: 10px;
}

.vertex-text {
  font-size: 0.9em;
  color: #666;
}

.square-svg {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.relation-line {
  cursor: pointer;
  pointer-events: all;
  transition: all 0.3s ease;
}

.relation-line:hover line,
.relation-line.active line {
  stroke-width: 6;
  filter: drop-shadow(0 0 5px currentColor);
}

.relation-line:hover text,
.relation-line.active text {
  font-size: 16px;
}

.relation-info {
  background: white;
  padding: 25px;
  border-radius: 15px;
  margin-top: 30px;
  animation: slideIn 0.4s ease;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.relation-info h5 {
  color: #667eea;
  font-size: 1.4em;
  margin-bottom: 10px;
}

.relation-desc {
  color: #666;
  font-size: 1.1em;
  line-height: 1.6;
  margin-bottom: 20px;
}

.truth-table {
  margin: 20px 0;
}

.truth-table h6 {
  color: #667eea;
  margin-bottom: 15px;
}

.table-grid {
  border-radius: 10px;
  overflow: hidden;
  border: 2px solid #e0e0e0;
}

.table-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
}

.table-row.header {
  background: #667eea;
  color: white;
  font-weight: bold;
  padding: 12px;
}

.table-row.header div {
  padding: 10px;
}

.table-row:not(.header) {
  border-top: 1px solid #e0e0e0;
}

.cell {
  padding: 15px;
  text-align: center;
}

.cell.Истина {
  background: #c8e6c9;
  color: #2e7d32;
  font-weight: bold;
}

.cell.Ложь {
  background: #ffcdd2;
  color: #c62828;
  font-weight: bold;
}

.relation-example {
  background: #f8f9ff;
  padding: 20px;
  border-radius: 10px;
  margin-top: 20px;
}

.example-pair {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 15px;
}

.example-item {
  background: white;
  padding: 15px;
  border-radius: 8px;
  border-left: 4px solid #667eea;
}

.game-tasks {
  display: flex;
  flex-direction: column;
  gap: 30px;
}

.game-task {
  background: white;
  padding: 25px;
  border-radius: 15px;
}

.task-pair {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 25px;
  flex-wrap: wrap;
  justify-content: center;
}

.judgment-card {
  flex: 1;
  min-width: 200px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 20px;
  border-radius: 12px;
  position: relative;
}

.j-number {
  position: absolute;
  top: -10px;
  left: -10px;
  width: 35px;
  height: 35px;
  background: #ff9800;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
}

.vs-mark {
  font-size: 2em;
  color: #667eea;
  font-weight: bold;
}

.task-question {
  margin-top: 20px;
}

.task-question > p {
  font-weight: bold;
  color: #667eea;
  margin-bottom: 15px;
}

.task-options {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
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

.option-btn.selected {
  border-color: #667eea;
  background: #e8f0fe;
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

.option-btn:disabled {
  cursor: not-allowed;
}

.task-feedback {
  margin-top: 20px;
  padding: 20px;
  border-radius: 10px;
  background: #f8f9ff;
}

.correct-text {
  color: #4caf50;
  font-weight: bold;
  font-size: 1.2em;
  margin-bottom: 10px;
}

.wrong-text {
  color: #f44336;
  font-weight: bold;
  font-size: 1.2em;
  margin-bottom: 10px;
}

.feedback-text {
  color: #666;
  line-height: 1.6;
}

.use-cases {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.use-case-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.use-case-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
}

.use-case-header {
  display: flex;
  align-items: center;
  gap: 15px;
}

.use-case-icon {
  font-size: 2.5em;
}

.use-case-header h5 {
  color: #667eea;
  margin: 0;
}

.use-case-content {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 2px solid #f0f0f0;
  animation: expandDown 0.3s ease;
}

@keyframes expandDown {
  from {
    opacity: 0;
    max-height: 0;
  }
  to {
    opacity: 1;
    max-height: 500px;
  }
}

.use-case-example {
  margin-top: 15px;
  padding: 15px;
  background: #f8f9ff;
  border-radius: 8px;
  border-left: 4px solid #667eea;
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

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

.slide-enter-active {
  transition: all 0.4s ease;
}

.slide-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}

.expand-enter-active, .expand-leave-active {
  transition: all 0.4s ease;
}

.expand-enter-from {
  opacity: 0;
  max-height: 0;
}
</style>
