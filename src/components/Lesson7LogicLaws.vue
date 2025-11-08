<template>
  <div class="lesson">
    <h2>Урок 7: Законы логики ⚖️</h2>

    <section class="explanation">
      <h3>📜 Основные законы мышления</h3>
      <p>
        Законы логики — это правила, которым подчиняется наше правильное мышление.
        Их всего четыре, и они очень просты. Представь, что это правила игры в логику!
      </p>
    </section>

    <!-- Четыре закона логики -->
    <div class="laws-container">
      <div
        v-for="(law, index) in laws"
        :key="index"
        class="law-card"
        :class="{ expanded: expandedLaw === index }"
        @click="toggleLaw(index)"
      >
        <div class="law-header">
          <div class="law-number">{{ index + 1 }}</div>
          <div class="law-title">
            <h4>{{ law.icon }} {{ law.name }}</h4>
            <p class="law-formula">{{ law.formula }}</p>
          </div>
        </div>

        <transition name="expand">
          <div v-if="expandedLaw === index" class="law-content">
            <div class="law-explanation">
              <h5>Простыми словами:</h5>
              <p>{{ law.simpleExplanation }}</p>
            </div>

            <div class="law-demo">
              <component :is="law.component" />
            </div>

            <div class="law-examples">
              <h5>Примеры:</h5>
              <div class="examples-grid">
                <div class="example-box correct">
                  <span class="icon">✅</span>
                  <div>
                    <strong>Правильно:</strong>
                    <p>{{ law.correctExample }}</p>
                  </div>
                </div>
                <div class="example-box wrong">
                  <span class="icon">❌</span>
                  <div>
                    <strong>Нарушение закона:</strong>
                    <p>{{ law.wrongExample }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </transition>
      </div>
    </div>

    <!-- Интерактивная игра -->
    <div class="game-box">
      <h3>🎮 Найди нарушение законов логики!</h3>

      <div class="violations-game">
        <div
          v-for="(scenario, index) in scenarios"
          :key="index"
          class="scenario-card"
        >
          <div class="scenario-content">
            <h5>Ситуация {{ index + 1 }}:</h5>
            <p class="scenario-text">{{ scenario.text }}</p>
          </div>

          <div class="scenario-question">
            <p>Какой закон логики нарушен?</p>
            <div class="law-options">
              <button
                v-for="option in lawOptions"
                :key="option.value"
                @click="answerScenario(index, option.value)"
                :class="[
                  'law-option',
                  {
                    selected: scenario.userAnswer === option.value,
                    correct: scenario.checked && scenario.userAnswer === scenario.violation,
                    wrong: scenario.checked && scenario.userAnswer !== scenario.violation && scenario.userAnswer === option.value
                  }
                ]"
                :disabled="scenario.checked"
              >
                {{ option.label }}
              </button>
            </div>
          </div>

          <transition name="slide">
            <div v-if="scenario.checked" class="scenario-feedback">
              <p :class="scenario.userAnswer === scenario.violation ? 'correct-text' : 'wrong-text'">
                {{ scenario.userAnswer === scenario.violation ? '✅ Правильно!' : '❌ Попробуй ещё раз подумать' }}
              </p>
              <p class="feedback-explanation">{{ scenario.explanation }}</p>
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
import { ref, reactive, defineComponent, h } from 'vue'

const emit = defineEmits(['complete'])

const expandedLaw = ref(0)

// Интерактивные компоненты для каждого закона
const IdentityDemo = defineComponent({
  setup() {
    const value = ref('Кошка')
    return () => h('div', { class: 'interactive-demo' }, [
      h('div', { class: 'demo-statement' }, [
        h('span', { class: 'highlight' }, value.value),
        h('span', ' = '),
        h('span', { class: 'highlight' }, value.value)
      ]),
      h('p', { class: 'demo-text' }, 'Кошка всегда остаётся кошкой в нашем рассуждении!')
    ])
  }
})

const ContradictionDemo = defineComponent({
  setup() {
    const statement = ref(true)
    return () => h('div', { class: 'interactive-demo' }, [
      h('div', { class: 'demo-controls' }, [
        h('button', {
          onClick: () => statement.value = !statement.value,
          class: 'toggle-btn'
        }, 'Переключить')
      ]),
      h('div', { class: 'demo-statements' }, [
        h('div', { class: statement.value ? 'active-statement' : 'inactive-statement' }, '☀️ Сейчас день'),
        h('div', { class: !statement.value ? 'active-statement' : 'inactive-statement' }, '🌙 Сейчас НЕ день')
      ]),
      h('p', { class: 'demo-text' }, 'Не может быть одновременно день И не день!')
    ])
  }
})

const ExcludedMiddleDemo = defineComponent({
  setup() {
    const number = ref(5)
    return () => h('div', { class: 'interactive-demo' }, [
      h('div', { class: 'demo-statement' }, [
        h('span', 'Число '),
        h('span', { class: 'highlight' }, number.value),
        h('span', ' либо '),
        h('span', { class: number.value % 2 === 0 ? 'active-option' : 'inactive-option' }, 'чётное'),
        h('span', ', либо '),
        h('span', { class: number.value % 2 !== 0 ? 'active-option' : 'inactive-option' }, 'нечётное')
      ]),
      h('div', { class: 'demo-controls' }, [
        h('input', {
          type: 'number',
          value: number.value,
          onInput: (e) => number.value = parseInt(e.target.value) || 0,
          class: 'number-input'
        })
      ]),
      h('p', { class: 'demo-text' }, 'Третьего не дано!')
    ])
  }
})

const SufficientReasonDemo = defineComponent({
  setup() {
    const statements = reactive([
      { text: 'Земля круглая', hasReason: true, reason: 'Доказано наукой и космическими снимками' },
      { text: 'Я так думаю', hasReason: false, reason: 'Это не обоснование!' }
    ])
    const selected = ref(0)
    return () => h('div', { class: 'interactive-demo' }, [
      h('div', { class: 'demo-options' }, statements.map((s, i) =>
        h('button', {
          onClick: () => selected.value = i,
          class: selected.value === i ? 'active-option-btn' : 'option-btn'
        }, s.text)
      )),
      h('div', { class: 'demo-result' }, [
        h('p', { class: statements[selected.value].hasReason ? 'valid-reason' : 'invalid-reason' },
          statements[selected.value].reason
        )
      ])
    ])
  }
})

const laws = [
  {
    icon: '🎯',
    name: 'Закон тождества',
    formula: 'A есть A',
    simpleExplanation: 'Каждая мысль должна оставаться неизменной в процессе рассуждения. Если начали говорить о яблоке, то говорим именно о яблоке, а не подменяем его грушей!',
    component: IdentityDemo,
    correctExample: 'Говоря "студент", я имею в виду именно студента, а не школьника',
    wrongExample: 'Начали обсуждать "экономику страны", а закончили обсуждением "моего кошелька" (подмена понятий!)'
  },
  {
    icon: '⚡',
    name: 'Закон противоречия',
    formula: 'Не (A и не-A)',
    simpleExplanation: 'Два противоположных суждения не могут быть одновременно истинными. Не может идти дождь и одновременно не идти дождь!',
    component: ContradictionDemo,
    correctExample: 'Если Москва столица России, то неверно, что Москва НЕ столица России',
    wrongExample: 'Я утверждаю: "Все ученики пришли" и "Некоторые ученики не пришли" — противоречие!'
  },
  {
    icon: '🔀',
    name: 'Закон исключённого третьего',
    formula: 'A или не-A',
    simpleExplanation: 'Из двух противоречащих суждений одно истинно, другое ложно, третьего не дано. Свет либо включён, либо выключен — "немного включён" не бывает!',
    component: ExcludedMiddleDemo,
    correctExample: 'Число либо чётное, либо нечётное — другого варианта нет',
    wrongExample: 'Сказать "Ну, в общем, он вроде как и пришёл, и не пришёл" (неопределённость!)'
  },
  {
    icon: '💡',
    name: 'Закон достаточного основания',
    formula: 'Для A должно быть основание B',
    simpleExplanation: 'Всякая истинная мысль должна быть обоснована. Нельзя просто сказать "потому что так" — нужны доказательства!',
    component: SufficientReasonDemo,
    correctExample: 'Вода замерзает при 0°C, потому что это доказано экспериментально',
    wrongExample: 'Этот ответ правильный, потому что мне так кажется (нет обоснования!)'
  }
]

const lawOptions = [
  { label: 'Тождества', value: 'identity' },
  { label: 'Противоречия', value: 'contradiction' },
  { label: 'Исключённого третьего', value: 'excluded-middle' },
  { label: 'Достаточного основания', value: 'sufficient-reason' }
]

const scenarios = reactive([
  {
    text: 'Учитель спросил: "Ты сделал домашнее задание?" Ученик ответил: "Да... то есть нет... ну в смысле частично..."',
    violation: 'excluded-middle',
    userAnswer: null,
    checked: false,
    explanation: 'Нарушен закон исключённого третьего. Задание либо сделано, либо не сделано — третьего не дано!'
  },
  {
    text: 'Петя говорит: "Все птицы летают. Пингвин — птица, значит пингвин летает". Когда ему указали на ошибку, он сказал: "Я имел в виду не всех птиц, а обычных птиц".',
    violation: 'identity',
    userAnswer: null,
    checked: false,
    explanation: 'Нарушен закон тождества. Петя подменил понятие "все птицы" на "обычные птицы".'
  },
  {
    text: 'Маша утверждает: "Я всегда говорю правду" и одновременно "Я иногда лгу"',
    violation: 'contradiction',
    userAnswer: null,
    checked: false,
    explanation: 'Нарушен закон противоречия. Два утверждения противоречат друг другу и не могут быть одновременно истинными.'
  },
  {
    text: 'На вопрос "Почему ты считаешь, что завтра будет дождь?" Вася ответил: "Просто чувствую"',
    violation: 'sufficient-reason',
    userAnswer: null,
    checked: false,
    explanation: 'Нарушен закон достаточного основания. "Чувствую" — не является достаточным обоснованием.'
  }
])

const toggleLaw = (index) => {
  expandedLaw.value = expandedLaw.value === index ? null : index
}

const answerScenario = (index, answer) => {
  scenarios[index].userAnswer = answer
  scenarios[index].checked = true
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

.laws-container {
  display: flex;
  flex-direction: column;
  gap: 20px;
  margin: 30px 0;
}

.law-card {
  background: white;
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
  cursor: pointer;
  transition: all 0.3s ease;
  border: 3px solid transparent;
}

.law-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
}

.law-card.expanded {
  border-color: #667eea;
}

.law-header {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 25px;
  background: linear-gradient(135deg, #f8f9ff 0%, #fff 100%);
}

.law-number {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2em;
  font-weight: bold;
  flex-shrink: 0;
}

.law-title h4 {
  color: #667eea;
  font-size: 1.4em;
  margin-bottom: 8px;
}

.law-formula {
  font-family: monospace;
  background: #e8f0fe;
  padding: 8px 15px;
  border-radius: 8px;
  color: #1976d2;
  font-weight: bold;
  display: inline-block;
}

.law-content {
  padding: 0 25px 25px;
  animation: expandDown 0.3s ease;
}

@keyframes expandDown {
  from {
    opacity: 0;
    max-height: 0;
  }
  to {
    opacity: 1;
    max-height: 2000px;
  }
}

.law-explanation {
  background: #f8f9ff;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 20px;
}

.law-explanation h5 {
  color: #667eea;
  margin-bottom: 10px;
}

.law-explanation p {
  color: #666;
  line-height: 1.8;
}

.law-demo {
  background: linear-gradient(135deg, #e8f5ff 0%, #f0e8ff 100%);
  padding: 25px;
  border-radius: 15px;
  margin: 20px 0;
}

.interactive-demo {
  min-height: 150px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 20px;
}

.demo-statement {
  font-size: 1.4em;
  font-weight: bold;
  text-align: center;
}

.highlight {
  background: #667eea;
  color: white;
  padding: 5px 15px;
  border-radius: 8px;
}

.demo-text {
  color: #666;
  font-style: italic;
  text-align: center;
}

.demo-controls {
  display: flex;
  gap: 10px;
}

.toggle-btn, .option-btn, .active-option-btn {
  padding: 12px 24px;
  border: 2px solid #ddd;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  background: white;
}

.toggle-btn:hover, .option-btn:hover {
  background: #667eea;
  color: white;
  border-color: #667eea;
}

.active-option-btn {
  background: #667eea;
  color: white;
  border-color: #667eea;
}

.demo-statements {
  display: flex;
  gap: 20px;
}

.active-statement {
  background: #4caf50;
  color: white;
  padding: 15px 25px;
  border-radius: 12px;
  font-weight: bold;
  animation: pulse 1s ease;
}

.inactive-statement {
  background: #e0e0e0;
  color: #999;
  padding: 15px 25px;
  border-radius: 12px;
  opacity: 0.5;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

.active-option {
  background: #4caf50;
  color: white;
  padding: 5px 12px;
  border-radius: 6px;
  font-weight: bold;
}

.inactive-option {
  color: #999;
  opacity: 0.5;
}

.number-input {
  padding: 10px 20px;
  font-size: 1.2em;
  border: 2px solid #667eea;
  border-radius: 8px;
  text-align: center;
  width: 100px;
}

.demo-options {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

.demo-result {
  padding: 15px;
  background: white;
  border-radius: 10px;
  min-height: 60px;
}

.valid-reason {
  color: #4caf50;
  font-weight: bold;
}

.invalid-reason {
  color: #f44336;
  font-weight: bold;
}

.law-examples {
  margin-top: 25px;
}

.law-examples h5 {
  color: #667eea;
  margin-bottom: 15px;
}

.examples-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 15px;
}

.example-box {
  display: flex;
  gap: 15px;
  padding: 20px;
  border-radius: 12px;
}

.example-box.correct {
  background: #e8f5e9;
  border-left: 5px solid #4caf50;
}

.example-box.wrong {
  background: #ffebee;
  border-left: 5px solid #f44336;
}

.example-box .icon {
  font-size: 2em;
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

.violations-game {
  display: flex;
  flex-direction: column;
  gap: 25px;
}

.scenario-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
}

.scenario-content h5 {
  color: #667eea;
  margin-bottom: 10px;
}

.scenario-text {
  background: #f8f9ff;
  padding: 20px;
  border-radius: 10px;
  line-height: 1.8;
  font-size: 1.1em;
  margin-bottom: 20px;
}

.scenario-question > p {
  font-weight: bold;
  color: #667eea;
  margin-bottom: 15px;
}

.law-options {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.law-option {
  padding: 12px 20px;
  background: #f5f5f5;
  border: 2px solid #ddd;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1em;
}

.law-option:hover:not(:disabled) {
  background: #e8e8e8;
  border-color: #667eea;
  transform: translateY(-2px);
}

.law-option.selected {
  border-color: #667eea;
  background: #e8f0fe;
}

.law-option.correct {
  background: #4caf50;
  color: white;
  border-color: #4caf50;
}

.law-option.wrong {
  background: #f44336;
  color: white;
  border-color: #f44336;
}

.law-option:disabled {
  cursor: not-allowed;
}

.scenario-feedback {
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

.feedback-explanation {
  color: #666;
  line-height: 1.8;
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

.expand-enter-active, .expand-leave-active {
  transition: all 0.3s ease;
}

.expand-enter-from, .expand-leave-to {
  opacity: 0;
  max-height: 0;
  overflow: hidden;
}

.slide-enter-active {
  transition: all 0.4s ease;
}

.slide-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
