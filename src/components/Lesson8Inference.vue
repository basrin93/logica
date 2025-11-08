<template>
  <div class="lesson">
    <h2>Урок 8: Умозаключения 🧩</h2>

    <section class="explanation">
      <h3>🎯 Что такое умозаключение?</h3>
      <p>
        Умозаключение — это когда из одних мыслей (посылок) мы получаем новую мысль (вывод).
        Это как собирать пазл: у нас есть кусочки информации, и мы складываем из них картину!
      </p>
    </section>

    <!-- Структура умозаключения -->
    <div class="interactive-box">
      <h4>🏗️ Как устроено умозаключение?</h4>

      <div class="inference-builder">
        <div
          v-for="(example, index) in inferenceExamples"
          :key="index"
          class="inference-example"
          @click="selectedExample = index"
          :class="{ active: selectedExample === index }"
        >
          <div class="premise-group">
            <div class="premise">
              <span class="label">Посылка 1:</span>
              <span class="text">{{ example.premise1 }}</span>
            </div>
            <div class="premise">
              <span class="label">Посылка 2:</span>
              <span class="text">{{ example.premise2 }}</span>
            </div>
          </div>

          <div class="arrow-down">⬇️</div>

          <div class="conclusion">
            <span class="label">Вывод:</span>
            <span class="text">{{ example.conclusion }}</span>
          </div>

          <transition name="fade">
            <div v-if="selectedExample === index" class="example-explanation">
              {{ example.explanation }}
            </div>
          </transition>
        </div>
      </div>
    </div>

    <!-- Виды умозаключений -->
    <section class="explanation">
      <h3>📊 Виды умозаключений</h3>
    </section>

    <div class="types-box">
      <div class="inference-types">
        <div
          v-for="(type, index) in inferenceTypes"
          :key="index"
          class="type-card"
          @mouseenter="type.hovered = true"
          @mouseleave="type.hovered = false"
        >
          <div class="type-icon">{{ type.icon }}</div>
          <h5>{{ type.name }}</h5>
          <p class="type-description">{{ type.description }}</p>

          <div class="type-schema">
            <div class="schema-box">
              <div v-for="(line, i) in type.schema" :key="i" class="schema-line">
                {{ line }}
              </div>
            </div>
          </div>

          <transition name="expand">
            <div v-if="type.hovered" class="type-example">
              <strong>Пример:</strong>
              <p>{{ type.example }}</p>
            </div>
          </transition>
        </div>
      </div>
    </div>

    <!-- Интерактивная игра: построй умозаключение -->
    <div class="game-box">
      <h3>🎮 Построй правильное умозаключение!</h3>

      <div class="construction-game">
        <div class="game-scenario">
          <h5>Задача:</h5>
          <p>{{ currentPuzzle.task }}</p>

          <div class="available-statements">
            <h6>Доступные утверждения:</h6>
            <div class="statements-grid">
              <button
                v-for="(statement, index) in currentPuzzle.statements"
                :key="index"
                @click="selectStatement(index)"
                :class="[
                  'statement-btn',
                  {
                    selected: selectedStatements.includes(index),
                    used: statement.used,
                    disabled: statement.used
                  }
                ]"
                :disabled="statement.used"
              >
                {{ statement.text }}
              </button>
            </div>
          </div>

          <div class="construction-area">
            <div class="slot premise1-slot">
              <span class="slot-label">Посылка 1:</span>
              <div class="slot-content">
                {{ getSlotText(0) || 'Нажми на утверждение выше' }}
              </div>
            </div>

            <div class="slot premise2-slot">
              <span class="slot-label">Посылка 2:</span>
              <div class="slot-content">
                {{ getSlotText(1) || 'Нажми на утверждение выше' }}
              </div>
            </div>

            <div class="arrow-divider">⬇️</div>

            <div class="slot conclusion-slot">
              <span class="slot-label">Вывод:</span>
              <div class="slot-content">
                {{ getSlotText(2) || 'Нажми на утверждение выше' }}
              </div>
            </div>
          </div>

          <button
            v-if="selectedStatements.length === 3"
            @click="checkConstruction"
            class="check-btn"
          >
            Проверить
          </button>

          <transition name="slide">
            <div v-if="puzzleResult" class="puzzle-feedback">
              <p :class="puzzleResult.correct ? 'correct-feedback' : 'wrong-feedback'">
                {{ puzzleResult.message }}
              </p>
              <button
                v-if="puzzleResult.correct && currentPuzzleIndex < puzzles.length - 1"
                @click="nextPuzzle"
                class="next-puzzle-btn"
              >
                Следующая задача →
              </button>
            </div>
          </transition>
        </div>
      </div>
    </div>

    <!-- Правила проверки -->
    <div class="rules-box">
      <h3>✅ Правила правильного умозаключения</h3>

      <div class="rules-list">
        <div
          v-for="(rule, index) in rules"
          :key="index"
          class="rule-item"
        >
          <div class="rule-number">{{ index + 1 }}</div>
          <div class="rule-content">
            <h5>{{ rule.title }}</h5>
            <p>{{ rule.description }}</p>
            <div class="rule-example">
              <span class="good">✓ {{ rule.goodExample }}</span>
              <span class="bad">✗ {{ rule.badExample }}</span>
            </div>
          </div>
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

const selectedExample = ref(0)

const inferenceExamples = [
  {
    premise1: 'Все металлы проводят электричество',
    premise2: 'Медь — это металл',
    conclusion: 'Медь проводит электричество',
    explanation: 'От общего (все металлы) переходим к частному (медь)'
  },
  {
    premise1: 'Если идёт дождь, то земля мокрая',
    premise2: 'Идёт дождь',
    conclusion: 'Земля мокрая',
    explanation: 'Условное умозаключение: если... то...'
  },
  {
    premise1: 'Все люди смертны',
    premise2: 'Сократ — человек',
    conclusion: 'Сократ смертен',
    explanation: 'Классический пример силлогизма'
  }
]

const inferenceTypes = reactive([
  {
    icon: '⬇️',
    name: 'Дедукция',
    description: 'От общего к частному',
    schema: [
      'Все S есть P',
      'x — это S',
      '────────',
      'x есть P'
    ],
    example: 'Все птицы имеют перья → Воробей птица → Воробей имеет перья',
    hovered: false
  },
  {
    icon: '⬆️',
    name: 'Индукция',
    description: 'От частного к общему',
    schema: [
      'S₁ есть P',
      'S₂ есть P',
      '────────',
      'Все S есть P'
    ],
    example: 'Лебедь 1 белый, Лебедь 2 белый... → Все лебеди белые (может быть ошибочно!)',
    hovered: false
  },
  {
    icon: '↔️',
    name: 'Аналогия',
    description: 'От частного к частному',
    schema: [
      'A похоже на B',
      'A имеет свойство P',
      '────────',
      'B вероятно имеет P'
    ],
    example: 'Земля и Марс похожи → На Земле есть вода → Возможно, на Марсе тоже есть вода',
    hovered: false
  }
])

const currentPuzzleIndex = ref(0)
const selectedStatements = ref([])
const puzzleResult = ref(null)

const puzzles = [
  {
    task: 'Докажи, что роза — растение',
    statements: [
      { text: 'Все цветы — растения', used: false, role: 'premise1' },
      { text: 'Роза — цветок', used: false, role: 'premise2' },
      { text: 'Роза — растение', used: false, role: 'conclusion' },
      { text: 'Роза красная', used: false, role: 'wrong' },
      { text: 'Растения зелёные', used: false, role: 'wrong' }
    ],
    correctOrder: [0, 1, 2]
  },
  {
    task: 'Докажи, что Сократ смертен',
    statements: [
      { text: 'Все люди смертны', used: false, role: 'premise1' },
      { text: 'Сократ — человек', used: false, role: 'premise2' },
      { text: 'Сократ смертен', used: false, role: 'conclusion' },
      { text: 'Сократ мудрый', used: false, role: 'wrong' },
      { text: 'Философы умные', used: false, role: 'wrong' }
    ],
    correctOrder: [0, 1, 2]
  }
]

const currentPuzzle = computed(() => puzzles[currentPuzzleIndex.value])

const rules = [
  {
    title: 'Истинность посылок',
    description: 'Посылки должны быть истинными',
    goodExample: 'Все люди дышат → Иван человек → Иван дышит',
    badExample: 'Все люди летают → Иван человек → Иван летает'
  },
  {
    title: 'Логическая связь',
    description: 'Вывод должен логически следовать из посылок',
    goodExample: 'Металлы проводят ток → Железо металл → Железо проводит ток',
    badExample: 'Кошки мяукают → Собака животное → Собака мяукает'
  },
  {
    title: 'Непротиворечивость',
    description: 'Посылки не должны противоречить друг другу',
    goodExample: 'Все ученики пришли → Петя ученик → Петя пришёл',
    badExample: 'Все пришли + Некоторые не пришли → ?'
  }
]

const selectStatement = (index) => {
  if (selectedStatements.value.length < 3 && !currentPuzzle.value.statements[index].used) {
    selectedStatements.value.push(index)
    if (selectedStatements.value.length === 3) {
      currentPuzzle.value.statements.forEach((s, i) => {
        if (selectedStatements.value.includes(i)) {
          s.used = true
        }
      })
    }
  }
}

const getSlotText = (slotIndex) => {
  const statementIndex = selectedStatements.value[slotIndex]
  return statementIndex !== undefined ? currentPuzzle.value.statements[statementIndex].text : ''
}

const checkConstruction = () => {
  const correct = JSON.stringify(selectedStatements.value) === JSON.stringify(currentPuzzle.value.correctOrder)

  puzzleResult.value = {
    correct,
    message: correct
      ? '🎉 Отлично! Ты построил правильное умозаключение!'
      : '❌ Попробуй ещё раз! Подумай, какое утверждение должно быть общим правилом.'
  }

  if (!correct) {
    selectedStatements.value = []
    currentPuzzle.value.statements.forEach(s => s.used = false)
  }
}

const nextPuzzle = () => {
  currentPuzzleIndex.value++
  selectedStatements.value = []
  puzzleResult.value = null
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

.interactive-box, .types-box, .game-box, .rules-box {
  background: linear-gradient(135deg, #e8f5ff 0%, #f0e8ff 100%);
  padding: 30px;
  border-radius: 20px;
  margin: 30px 0;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.interactive-box h4 {
  color: #667eea;
  font-size: 1.4em;
  margin-bottom: 20px;
}

.inference-builder {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.inference-example {
  background: white;
  padding: 30px;
  border-radius: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 3px solid transparent;
}

.inference-example:hover, .inference-example.active {
  border-color: #667eea;
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.2);
}

.premise-group {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-bottom: 20px;
}

.premise, .conclusion {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 15px;
  border-radius: 10px;
}

.premise {
  background: #f0f7ff;
  border-left: 4px solid #2196f3;
}

.conclusion {
  background: #e8f5e9;
  border-left: 4px solid #4caf50;
}

.label {
  font-weight: bold;
  color: #667eea;
  min-width: 100px;
}

.text {
  flex: 1;
  font-size: 1.1em;
}

.arrow-down {
  text-align: center;
  font-size: 2em;
  margin: 10px 0;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.example-explanation {
  margin-top: 20px;
  padding: 15px;
  background: #fff8e6;
  border-radius: 10px;
  border-left: 4px solid #ff9800;
  font-style: italic;
  animation: fadeIn 0.3s ease;
}

.inference-types {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.type-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
  text-align: center;
  transition: all 0.3s ease;
}

.type-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
}

.type-icon {
  font-size: 3em;
  margin-bottom: 15px;
}

.type-card h5 {
  color: #667eea;
  font-size: 1.3em;
  margin-bottom: 10px;
}

.type-description {
  color: #666;
  margin-bottom: 20px;
}

.type-schema {
  background: #f8f9ff;
  padding: 20px;
  border-radius: 10px;
  margin: 15px 0;
}

.schema-box {
  font-family: monospace;
  font-size: 1.1em;
}

.schema-line {
  padding: 8px;
  color: #333;
}

.type-example {
  margin-top: 15px;
  padding: 15px;
  background: #f0f7ff;
  border-radius: 8px;
  text-align: left;
  animation: slideDown 0.3s ease;
}

@keyframes slideDown {
  from {
    opacity: 0;
    max-height: 0;
  }
  to {
    opacity: 1;
    max-height: 200px;
  }
}

.game-scenario {
  background: white;
  padding: 30px;
  border-radius: 15px;
}

.game-scenario h5 {
  color: #667eea;
  margin-bottom: 10px;
}

.available-statements {
  margin: 25px 0;
}

.available-statements h6 {
  color: #667eea;
  margin-bottom: 15px;
}

.statements-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 10px;
}

.statement-btn {
  padding: 15px;
  background: #f5f5f5;
  border: 2px solid #ddd;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: left;
}

.statement-btn:hover:not(:disabled) {
  background: #e8e8e8;
  border-color: #667eea;
  transform: translateY(-2px);
}

.statement-btn.selected {
  background: #e8f0fe;
  border-color: #667eea;
}

.statement-btn.used {
  background: #c8e6c9;
  border-color: #4caf50;
}

.statement-btn:disabled {
  cursor: not-allowed;
  opacity: 0.7;
}

.construction-area {
  margin: 30px 0;
  padding: 25px;
  background: #f8f9ff;
  border-radius: 15px;
}

.slot {
  margin: 15px 0;
  padding: 20px;
  background: white;
  border-radius: 10px;
  border: 2px dashed #ddd;
  min-height: 60px;
}

.premise1-slot { border-color: #2196f3; }
.premise2-slot { border-color: #2196f3; }
.conclusion-slot { border-color: #4caf50; }

.slot-label {
  display: block;
  font-weight: bold;
  color: #667eea;
  margin-bottom: 10px;
}

.slot-content {
  font-size: 1.1em;
  color: #333;
}

.arrow-divider {
  text-align: center;
  font-size: 2em;
  margin: 15px 0;
}

.check-btn {
  width: 100%;
  padding: 15px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 1.2em;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.check-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.3);
}

.puzzle-feedback {
  margin-top: 20px;
  padding: 20px;
  border-radius: 10px;
  background: #f8f9ff;
}

.correct-feedback {
  color: #4caf50;
  font-weight: bold;
  font-size: 1.3em;
  margin-bottom: 15px;
}

.wrong-feedback {
  color: #f44336;
  font-weight: bold;
  font-size: 1.3em;
  margin-bottom: 15px;
}

.next-puzzle-btn {
  padding: 12px 24px;
  background: #4caf50;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1.1em;
  margin-top: 15px;
}

.rules-list {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.rule-item {
  display: flex;
  gap: 20px;
  background: white;
  padding: 25px;
  border-radius: 15px;
}

.rule-number {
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
  flex-shrink: 0;
}

.rule-content h5 {
  color: #667eea;
  margin-bottom: 10px;
}

.rule-example {
  margin-top: 15px;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.good {
  color: #4caf50;
  padding: 10px;
  background: #e8f5e9;
  border-radius: 8px;
  border-left: 4px solid #4caf50;
}

.bad {
  color: #f44336;
  padding: 10px;
  background: #ffebee;
  border-radius: 8px;
  border-left: 4px solid #f44336;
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
  transition: all 0.3s ease;
}

.expand-enter-from {
  opacity: 0;
  max-height: 0;
}
</style>
