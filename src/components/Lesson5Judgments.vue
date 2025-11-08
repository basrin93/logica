<template>
  <div class="lesson">
    <h2>Урок 5: Суждения 💭</h2>

    <section class="explanation">
      <h3>🎪 Что такое суждение?</h3>
      <p>
        Суждение — это мысль, в которой что-то утверждается или отрицается.
        Каждое суждение может быть либо истинным, либо ложным. Не бывает наполовину!
      </p>
    </section>

    <!-- Интерактивная игра: Истина или ложь -->
    <div class="interactive-box">
      <h4>🎯 Определи: истина или ложь?</h4>

      <div class="truth-game">
        <div
          v-for="(statement, index) in statements"
          :key="index"
          class="statement-card"
        >
          <p class="statement-text">{{ statement.text }}</p>

          <div class="truth-buttons">
            <button
              @click="checkTruth(index, true)"
              :class="['truth-btn true-btn', {
                selected: statement.answer === true,
                correct: statement.checked && statement.answer === statement.isTrue,
                wrong: statement.checked && statement.answer !== statement.isTrue && statement.answer === true
              }]"
              :disabled="statement.checked"
            >
              ✓ Истина
            </button>
            <button
              @click="checkTruth(index, false)"
              :class="['truth-btn false-btn', {
                selected: statement.answer === false,
                correct: statement.checked && statement.answer === !statement.isTrue,
                wrong: statement.checked && statement.answer !== !statement.isTrue && statement.answer === false
              }]"
              :disabled="statement.checked"
            >
              ✗ Ложь
            </button>
          </div>

          <transition name="slide">
            <div v-if="statement.checked" class="explanation-box">
              {{ statement.explanation }}
            </div>
          </transition>
        </div>
      </div>
    </div>

    <!-- Структура суждения -->
    <section class="explanation">
      <h3>🏗️ Из чего состоит суждение?</h3>
    </section>

    <div class="structure-box">
      <div class="structure-demo">
        <div
          v-for="(example, index) in structureExamples"
          :key="index"
          class="structure-example"
          @click="selectExample(index)"
          :class="{ active: selectedExample === index }"
        >
          <div class="sentence">{{ example.sentence }}</div>

          <transition name="expand">
            <div v-if="selectedExample === index" class="structure-parts">
              <div class="part subject-part">
                <span class="part-label">Субъект (S)</span>
                <p>О чём говорится?</p>
                <div class="part-value">{{ example.subject }}</div>
              </div>

              <div class="part predicate-part">
                <span class="part-label">Предикат (P)</span>
                <p>Что говорится?</p>
                <div class="part-value">{{ example.predicate }}</div>
              </div>

              <div class="part copula-part">
                <span class="part-label">Связка</span>
                <p>Соединяет S и P</p>
                <div class="part-value">{{ example.copula }}</div>
              </div>
            </div>
          </transition>
        </div>
      </div>
    </div>

    <!-- Виды суждений -->
    <section class="explanation">
      <h3>📊 Виды суждений</h3>
      <p>Суждения бывают разными по количеству и качеству. Давай разберём!</p>
    </section>

    <div class="types-box">
      <div class="quantity-section">
        <h5>По количеству:</h5>
        <div class="types-grid">
          <div
            v-for="(type, index) in quantityTypes"
            :key="index"
            class="type-card"
            @mouseenter="type.hovered = true"
            @mouseleave="type.hovered = false"
          >
            <div class="type-icon">{{ type.icon }}</div>
            <h6>{{ type.name }}</h6>
            <p class="type-desc">{{ type.description }}</p>

            <transition name="fade">
              <div v-if="type.hovered" class="type-examples">
                <div v-for="(ex, i) in type.examples" :key="i" class="example-bubble">
                  {{ ex }}
                </div>
              </div>
            </transition>

            <div class="type-symbol">{{ type.symbol }}</div>
          </div>
        </div>
      </div>

      <div class="quality-section">
        <h5>По качеству:</h5>
        <div class="quality-grid">
          <div class="quality-card affirmative">
            <h6>Утвердительные</h6>
            <p>Что-то утверждается</p>
            <div class="quality-examples">
              <div class="quality-example">Земля круглая</div>
              <div class="quality-example">Вода мокрая</div>
            </div>
          </div>

          <div class="quality-card negative">
            <h6>Отрицательные</h6>
            <p>Что-то отрицается</p>
            <div class="quality-examples">
              <div class="quality-example">Камень не живой</div>
              <div class="quality-example">2 + 2 ≠ 5</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Логический квадрат -->
    <div class="square-box">
      <h4>⬛ Логический квадрат</h4>
      <p class="hint">Объединяем количество и качество!</p>

      <div class="logical-square">
        <div class="square-item a-judgment" @click="selectJudgment('A')">
          <div class="judgment-label">A</div>
          <div class="judgment-name">Общеутвердительное</div>
          <div class="judgment-formula">Все S есть P</div>
          <div class="judgment-example">Все люди смертны</div>
        </div>

        <div class="square-item e-judgment" @click="selectJudgment('E')">
          <div class="judgment-label">E</div>
          <div class="judgment-name">Общеотрицательное</div>
          <div class="judgment-formula">Ни один S не есть P</div>
          <div class="judgment-example">Ни один камень не живой</div>
        </div>

        <div class="square-item i-judgment" @click="selectJudgment('I')">
          <div class="judgment-label">I</div>
          <div class="judgment-name">Частноутвердительное</div>
          <div class="judgment-formula">Некоторые S есть P</div>
          <div class="judgment-example">Некоторые люди — спортсмены</div>
        </div>

        <div class="square-item o-judgment" @click="selectJudgment('O')">
          <div class="judgment-label">O</div>
          <div class="judgment-name">Частноотрицательное</div>
          <div class="judgment-formula">Некоторые S не есть P</div>
          <div class="judgment-example">Некоторые птицы не летают</div>
        </div>

        <svg class="square-connections" viewBox="0 0 400 400">
          <line x1="100" y1="100" x2="300" y2="100" stroke="#667eea" stroke-width="2" stroke-dasharray="5,5"/>
          <line x1="100" y1="300" x2="300" y2="300" stroke="#667eea" stroke-width="2" stroke-dasharray="5,5"/>
          <line x1="100" y1="100" x2="100" y2="300" stroke="#667eea" stroke-width="2" stroke-dasharray="5,5"/>
          <line x1="300" y1="100" x2="300" y2="300" stroke="#667eea" stroke-width="2" stroke-dasharray="5,5"/>
          <line x1="100" y1="100" x2="300" y2="300" stroke="#4caf50" stroke-width="2" stroke-dasharray="5,5"/>
          <line x1="300" y1="100" x2="100" y2="300" stroke="#f44336" stroke-width="2" stroke-dasharray="5,5"/>
        </svg>
      </div>
    </div>

    <!-- Практическое задание -->
    <div class="game-box">
      <h3>🎮 Определи тип суждения!</h3>

      <div class="classification-game">
        <div
          v-for="(task, index) in classificationTasks"
          :key="index"
          class="classification-task"
        >
          <div class="task-statement">{{ task.statement }}</div>

          <div class="task-options">
            <button
              v-for="option in ['A', 'E', 'I', 'O']"
              :key="option"
              @click="classifyStatement(index, option)"
              :class="[
                'classify-btn',
                {
                  selected: task.userAnswer === option,
                  correct: task.checked && task.userAnswer === task.correctAnswer,
                  wrong: task.checked && task.userAnswer !== task.correctAnswer && task.userAnswer === option
                }
              ]"
              :disabled="task.checked"
            >
              {{ option }}
            </button>
          </div>

          <transition name="fade">
            <div v-if="task.checked" class="task-explanation">
              {{ task.explanation }}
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
import { ref, reactive } from 'vue'

const emit = defineEmits(['complete'])

const statements = reactive([
  {
    text: 'Москва — столица России',
    isTrue: true,
    answer: null,
    checked: false,
    explanation: '✅ Это истинное суждение. Москва действительно является столицей Российской Федерации.'
  },
  {
    text: 'Все птицы умеют летать',
    isTrue: false,
    answer: null,
    checked: false,
    explanation: '❌ Это ложное суждение. Пингвины и страусы — птицы, но они не умеют летать.'
  },
  {
    text: '2 + 2 = 4',
    isTrue: true,
    answer: null,
    checked: false,
    explanation: '✅ Это истинное суждение. Это математический факт.'
  },
  {
    text: 'Солнце вращается вокруг Земли',
    isTrue: false,
    answer: null,
    checked: false,
    explanation: '❌ Это ложное суждение. На самом деле Земля вращается вокруг Солнца.'
  }
])

const selectedExample = ref(null)

const structureExamples = [
  {
    sentence: 'Роза является цветком',
    subject: 'Роза',
    predicate: 'цветок',
    copula: 'является'
  },
  {
    sentence: 'Москва — столица России',
    subject: 'Москва',
    predicate: 'столица России',
    copula: 'есть (—)'
  },
  {
    sentence: 'Все металлы проводят электричество',
    subject: 'Все металлы',
    predicate: 'проводят электричество',
    copula: 'есть то, что'
  }
]

const quantityTypes = reactive([
  {
    icon: '🌍',
    name: 'Общие',
    description: 'Говорят обо всех предметах',
    symbol: 'Все S..., Ни один S...',
    examples: ['Все люди смертны', 'Ни один треугольник не имеет 4 угла'],
    hovered: false
  },
  {
    icon: '👤',
    name: 'Частные',
    description: 'Говорят о части предметов',
    symbol: 'Некоторые S...',
    examples: ['Некоторые студенты отличники', 'Некоторые цветы красные'],
    hovered: false
  },
  {
    icon: '☝️',
    name: 'Единичные',
    description: 'Говорят об одном предмете',
    symbol: 'Этот S...',
    examples: ['Москва — столица', 'Пушкин — великий поэт'],
    hovered: false
  }
])

const selectedJudgment = ref(null)

const classificationTasks = reactive([
  {
    statement: 'Все планеты вращаются вокруг Солнца',
    correctAnswer: 'A',
    userAnswer: null,
    checked: false,
    explanation: 'Это общеутвердительное суждение (A): "Все S есть P"'
  },
  {
    statement: 'Ни одна рыба не дышит лёгкими',
    correctAnswer: 'E',
    userAnswer: null,
    checked: false,
    explanation: 'Это общеотрицательное суждение (E): "Ни один S не есть P"'
  },
  {
    statement: 'Некоторые учёные — лауреаты Нобелевской премии',
    correctAnswer: 'I',
    userAnswer: null,
    checked: false,
    explanation: 'Это частноутвердительное суждение (I): "Некоторые S есть P"'
  },
  {
    statement: 'Некоторые города не находятся на берегу моря',
    correctAnswer: 'O',
    userAnswer: null,
    checked: false,
    explanation: 'Это частноотрицательное суждение (O): "Некоторые S не есть P"'
  }
])

const checkTruth = (index, value) => {
  statements[index].answer = value
  statements[index].checked = true
}

const selectExample = (index) => {
  selectedExample.value = selectedExample.value === index ? null : index
}

const selectJudgment = (type) => {
  selectedJudgment.value = type
}

const classifyStatement = (index, answer) => {
  classificationTasks[index].userAnswer = answer
  classificationTasks[index].checked = true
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

h3, h4 {
  color: #764ba2;
  font-size: 1.6em;
  margin: 30px 0 15px;
}

h5 {
  color: #667eea;
  font-size: 1.3em;
  margin: 20px 0 15px;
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

.interactive-box, .structure-box, .types-box, .square-box, .game-box {
  background: linear-gradient(135deg, #e8f5ff 0%, #f0e8ff 100%);
  padding: 30px;
  border-radius: 20px;
  margin: 30px 0;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.truth-game {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.statement-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
}

.statement-text {
  font-size: 1.2em;
  font-weight: bold;
  color: #333;
  margin-bottom: 15px;
}

.truth-buttons {
  display: flex;
  gap: 15px;
}

.truth-btn {
  flex: 1;
  padding: 15px;
  border: 3px solid #ddd;
  border-radius: 10px;
  font-size: 1.1em;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.true-btn {
  background: #f0f7ff;
}

.false-btn {
  background: #fff5f5;
}

.truth-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
}

.truth-btn.selected {
  border-color: #667eea;
}

.truth-btn.correct {
  background: #4caf50;
  color: white;
  border-color: #4caf50;
}

.truth-btn.wrong {
  background: #f44336;
  color: white;
  border-color: #f44336;
}

.truth-btn:disabled {
  cursor: not-allowed;
}

.explanation-box {
  margin-top: 15px;
  padding: 15px;
  background: #f8f9ff;
  border-radius: 10px;
  border-left: 4px solid #667eea;
}

.structure-demo {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.structure-example {
  background: white;
  padding: 20px;
  border-radius: 15px;
  cursor: pointer;
  border: 3px solid transparent;
  transition: all 0.3s ease;
}

.structure-example:hover {
  border-color: #667eea;
  transform: translateY(-2px);
}

.structure-example.active {
  border-color: #667eea;
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.2);
}

.sentence {
  font-size: 1.3em;
  font-weight: bold;
  color: #333;
  text-align: center;
  padding: 15px;
}

.structure-parts {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
  margin-top: 20px;
  padding-top: 20px;
  border-top: 2px solid #f0f0f0;
}

.part {
  padding: 15px;
  border-radius: 10px;
  text-align: center;
}

.subject-part {
  background: #e3f2fd;
  border-left: 4px solid #2196f3;
}

.predicate-part {
  background: #f3e5f5;
  border-left: 4px solid #9c27b0;
}

.copula-part {
  background: #fff3e0;
  border-left: 4px solid #ff9800;
}

.part-label {
  display: block;
  font-weight: bold;
  color: #667eea;
  margin-bottom: 5px;
}

.part-value {
  margin-top: 10px;
  font-weight: bold;
  font-size: 1.1em;
}

.types-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
  margin: 20px 0;
}

.type-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
  text-align: center;
  transition: all 0.3s ease;
  position: relative;
  min-height: 250px;
}

.type-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
}

.type-icon {
  font-size: 3em;
  margin-bottom: 10px;
}

.type-card h6 {
  color: #667eea;
  font-size: 1.2em;
  margin: 10px 0;
}

.type-desc {
  color: #666;
  margin: 10px 0;
}

.type-symbol {
  margin-top: 15px;
  padding: 10px;
  background: #f8f9ff;
  border-radius: 8px;
  font-family: monospace;
  font-size: 0.95em;
  color: #667eea;
}

.type-examples {
  margin-top: 15px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.example-bubble {
  background: #f0f7ff;
  padding: 10px;
  border-radius: 8px;
  font-size: 0.9em;
  animation: fadeIn 0.3s ease;
}

.quality-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin: 20px 0;
}

.quality-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
}

.quality-card.affirmative {
  border-left: 5px solid #4caf50;
}

.quality-card.negative {
  border-left: 5px solid #f44336;
}

.quality-card h6 {
  color: #667eea;
  font-size: 1.2em;
  margin-bottom: 10px;
}

.quality-examples {
  margin-top: 15px;
}

.quality-example {
  background: #f8f9ff;
  padding: 12px;
  border-radius: 8px;
  margin: 10px 0;
}

.logical-square {
  position: relative;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  max-width: 700px;
  margin: 30px auto;
}

.square-item {
  background: white;
  padding: 25px;
  border-radius: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  z-index: 2;
}

.square-item:hover {
  transform: scale(1.05);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.3);
}

.a-judgment { border: 3px solid #4caf50; }
.e-judgment { border: 3px solid #f44336; }
.i-judgment { border: 3px solid #2196f3; }
.o-judgment { border: 3px solid #ff9800; }

.judgment-label {
  width: 50px;
  height: 50px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.5em;
  font-weight: bold;
  margin-bottom: 15px;
}

.judgment-name {
  font-weight: bold;
  color: #667eea;
  margin: 10px 0;
}

.judgment-formula {
  background: #f8f9ff;
  padding: 10px;
  border-radius: 8px;
  margin: 10px 0;
  font-family: monospace;
}

.judgment-example {
  margin-top: 10px;
  font-style: italic;
  color: #666;
}

.square-connections {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
  pointer-events: none;
}

.classification-game {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.classification-task {
  background: white;
  padding: 25px;
  border-radius: 15px;
}

.task-statement {
  font-size: 1.2em;
  font-weight: bold;
  color: #333;
  margin-bottom: 15px;
}

.task-options {
  display: flex;
  gap: 10px;
  justify-content: center;
}

.classify-btn {
  width: 60px;
  height: 60px;
  border: 3px solid #ddd;
  border-radius: 12px;
  font-size: 1.5em;
  font-weight: bold;
  cursor: pointer;
  background: white;
  transition: all 0.3s ease;
}

.classify-btn:hover:not(:disabled) {
  transform: scale(1.1);
  border-color: #667eea;
}

.classify-btn.selected {
  border-color: #667eea;
  background: #e8f0fe;
}

.classify-btn.correct {
  background: #4caf50;
  color: white;
  border-color: #4caf50;
}

.classify-btn.wrong {
  background: #f44336;
  color: white;
  border-color: #f44336;
}

.classify-btn:disabled {
  cursor: not-allowed;
}

.task-explanation {
  margin-top: 15px;
  padding: 15px;
  background: #e8f5e9;
  border-radius: 10px;
  border-left: 4px solid #4caf50;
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
