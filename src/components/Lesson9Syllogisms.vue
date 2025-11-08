<template>
  <div class="lesson">
    <h2>Урок 9: Силлогизмы 🎓</h2>

    <section class="explanation">
      <h3>🎯 Что такое силлогизм?</h3>
      <p>
        Силлогизм — это особый вид умозаключения из двух посылок. Это как математическая формула для мыслей!
        Представь, что у тебя есть два факта, и ты можешь из них вывести третий.
      </p>
    </section>

    <!-- Классический пример -->
    <div class="interactive-box">
      <h4>📚 Классический силлогизм</h4>

      <div class="classic-syllogism">
        <div class="syllogism-visual">
          <div class="term-line">
            <div class="term major">Все люди (M)</div>
            <div class="connector">→</div>
            <div class="term predicate">смертны (P)</div>
            <div class="label-tag">Большая посылка</div>
          </div>

          <div class="term-line">
            <div class="term subject">Сократ (S)</div>
            <div class="connector">→</div>
            <div class="term major">человек (M)</div>
            <div class="label-tag">Малая посылка</div>
          </div>

          <div class="divider">────────</div>

          <div class="term-line conclusion-line">
            <div class="term subject">Сократ (S)</div>
            <div class="connector">→</div>
            <div class="term predicate">смертен (P)</div>
            <div class="label-tag conclusion-tag">Вывод</div>
          </div>
        </div>

        <div class="terms-explanation">
          <h5>Три термина силлогизма:</h5>
          <div class="terms-grid">
            <div class="term-card s-card">
              <div class="term-symbol">S</div>
              <h6>Субъект (меньший термин)</h6>
              <p>О чём говорится в выводе</p>
              <div class="example">Сократ</div>
            </div>

            <div class="term-card p-card">
              <div class="term-symbol">P</div>
              <h6>Предикат (больший термин)</h6>
              <p>Что говорится в выводе</p>
              <div class="example">смертен</div>
            </div>

            <div class="term-card m-card">
              <div class="term-symbol">M</div>
              <h6>Средний термин</h6>
              <p>Связывает S и P, в выводе не участвует</p>
              <div class="example">человек</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Фигуры силлогизма -->
    <section class="explanation">
      <h3>🔄 Фигуры силлогизма</h3>
      <p>В зависимости от расположения среднего термина (M) бывают 4 фигуры:</p>
    </section>

    <div class="figures-box">
      <div class="figures-grid">
        <div
          v-for="(figure, index) in figures"
          :key="index"
          class="figure-card"
          @click="selectedFigure = index"
          :class="{ active: selectedFigure === index }"
        >
          <h5>{{ figure.number }} фигура</h5>

          <div class="figure-schema">
            <div class="schema-row">
              <span :class="['term-pos', figure.schema.row1.pos1]">{{ figure.schema.row1.term1 }}</span>
              <span class="dash">—</span>
              <span :class="['term-pos', figure.schema.row1.pos2]">{{ figure.schema.row1.term2 }}</span>
            </div>
            <div class="schema-row">
              <span :class="['term-pos', figure.schema.row2.pos1]">{{ figure.schema.row2.term1 }}</span>
              <span class="dash">—</span>
              <span :class="['term-pos', figure.schema.row2.pos2]">{{ figure.schema.row2.term2 }}</span>
            </div>
            <div class="divider-line">───</div>
            <div class="schema-row">
              <span class="term-pos s-pos">S</span>
              <span class="dash">—</span>
              <span class="term-pos p-pos">P</span>
            </div>
          </div>

          <transition name="fade">
            <div v-if="selectedFigure === index" class="figure-example">
              <strong>Пример:</strong>
              <p>{{ figure.example }}</p>
            </div>
          </transition>
        </div>
      </div>
    </div>

    <!-- Правила силлогизма -->
    <div class="rules-box">
      <h3>📏 Правила силлогизма</h3>

      <div class="rules-tabs">
        <button
          v-for="(tab, index) in ruleTabs"
          :key="index"
          @click="activeTab = index"
          :class="['tab-btn', { active: activeTab === index }]"
        >
          {{ tab.name }}
        </button>
      </div>

      <div class="rules-content">
        <div
          v-for="(rule, rIndex) in ruleTabs[activeTab].rules"
          :key="rIndex"
          class="rule-item"
        >
          <div class="rule-icon">{{ rIndex + 1 }}</div>
          <div class="rule-body">
            <h6>{{ rule.title }}</h6>
            <p>{{ rule.description }}</p>
            <div class="rule-violations">
              <div class="violation-example">
                <span class="bad-icon">✗</span>
                <span>{{ rule.violation }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Интерактивная игра -->
    <div class="game-box">
      <h3>🎮 Проверь силлогизм!</h3>

      <div class="syllogism-checker">
        <div
          v-for="(task, index) in tasks"
          :key="index"
          class="task-card"
        >
          <div class="task-syllogism">
            <div class="task-premise">{{ task.premise1 }}</div>
            <div class="task-premise">{{ task.premise2 }}</div>
            <div class="task-divider">────────</div>
            <div class="task-conclusion">{{ task.conclusion }}</div>
          </div>

          <div class="task-question">
            <p>Правильно ли это рассуждение?</p>
            <div class="task-buttons">
              <button
                @click="answerTask(index, true)"
                :class="[
                  'answer-btn correct-btn',
                  {
                    selected: task.userAnswer === true,
                    right: task.checked && task.userAnswer === task.isValid,
                    wrong: task.checked && task.userAnswer !== task.isValid && task.userAnswer === true
                  }
                ]"
                :disabled="task.checked"
              >
                ✓ Да, правильно
              </button>
              <button
                @click="answerTask(index, false)"
                :class="[
                  'answer-btn wrong-btn',
                  {
                    selected: task.userAnswer === false,
                    right: task.checked && task.userAnswer === !task.isValid,
                    wrong: task.checked && task.userAnswer !== !task.isValid && task.userAnswer === false
                  }
                ]"
                :disabled="task.checked"
              >
                ✗ Нет, ошибка
              </button>
            </div>
          </div>

          <transition name="slide">
            <div v-if="task.checked" class="task-feedback">
              <p :class="task.userAnswer === task.isValid ? 'correct-text' : 'wrong-text'">
                {{ task.userAnswer === task.isValid ? '✅ Правильно!' : '❌ Неверно' }}
              </p>
              <p class="feedback-text">{{ task.explanation }}</p>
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

const selectedFigure = ref(0)
const activeTab = ref(0)

const figures = [
  {
    number: 'I',
    schema: {
      row1: { term1: 'M', term2: 'P', pos1: 'm-pos', pos2: 'p-pos' },
      row2: { term1: 'S', term2: 'M', pos1: 's-pos', pos2: 'm-pos' }
    },
    example: 'Все металлы (M) проводят ток (P). Железо (S) — металл (M). → Железо (S) проводит ток (P).'
  },
  {
    number: 'II',
    schema: {
      row1: { term1: 'P', term2: 'M', pos1: 'p-pos', pos2: 'm-pos' },
      row2: { term1: 'S', term2: 'M', pos1: 's-pos', pos2: 'm-pos' }
    },
    example: 'Проводники (P) — металлы (M). Железо (S) — металл (M). → Железо (S) — проводник (P).'
  },
  {
    number: 'III',
    schema: {
      row1: { term1: 'M', term2: 'P', pos1: 'm-pos', pos2: 'p-pos' },
      row2: { term1: 'M', term2: 'S', pos1: 'm-pos', pos2: 's-pos' }
    },
    example: 'Некоторые ученики (M) отличники (P). Эти ученики (M) — спортсмены (S). → Некоторые спортсмены (S) — отличники (P).'
  },
  {
    number: 'IV',
    schema: {
      row1: { term1: 'P', term2: 'M', pos1: 'p-pos', pos2: 'm-pos' },
      row2: { term1: 'M', term2: 'S', pos1: 'm-pos', pos2: 's-pos' }
    },
    example: 'Отличники (P) — ученики (M). Ученики (M) — дети (S). → Некоторые дети (S) — отличники (P).'
  }
]

const ruleTabs = [
  {
    name: 'Правила терминов',
    rules: [
      {
        title: 'Три термина',
        description: 'В силлогизме должно быть ровно три термина (S, P, M)',
        violation: 'Все кошки мяукают. Барсик мяукает. → Барсик кошка (ошибка: "мяукает" = разные понятия)'
      },
      {
        title: 'Распределённость',
        description: 'Средний термин должен быть распределён хотя бы в одной посылке',
        violation: 'Некоторые люди умные. Петя человек. → ? (M не распределён)'
      },
      {
        title: 'Термины в выводе',
        description: 'Термин не может быть распределён в выводе, если он не распределён в посылке',
        violation: 'Некоторые S есть M. M есть P. → Все S есть P (расширение S)'
      }
    ]
  },
  {
    name: 'Правила посылок',
    rules: [
      {
        title: 'Хотя бы одна утвердительная',
        description: 'Из двух отрицательных посылок нельзя сделать вывод',
        violation: 'Ни одна рыба не летает. Камень не рыба. → ? (нет связи)'
      },
      {
        title: 'Одна общая',
        description: 'Хотя бы одна посылка должна быть общей (А или Е)',
        violation: 'Некоторые люди спортсмены. Некоторые спортсмены сильные. → ? (обе частные)'
      },
      {
        title: 'Вывод следует за слабейшей',
        description: 'Если одна посылка отрицательная, то и вывод отрицательный',
        violation: 'Все S есть M. Ни один M не есть P. → Все S есть P (должно быть отрицание)'
      }
    ]
  }
]

const tasks = reactive([
  {
    premise1: 'Все планеты вращаются вокруг звезды',
    premise2: 'Земля — планета',
    conclusion: 'Земля вращается вокруг звезды',
    isValid: true,
    userAnswer: null,
    checked: false,
    explanation: 'Это правильный силлогизм I фигуры. Все термины на своих местах, средний термин распределён.'
  },
  {
    premise1: 'Некоторые студенты спортсмены',
    premise2: 'Некоторые спортсмены высокие',
    conclusion: 'Некоторые студенты высокие',
    isValid: false,
    userAnswer: null,
    checked: false,
    explanation: 'Ошибка! Обе посылки частные — нарушено правило силлогизма. Нельзя сделать достоверный вывод.'
  },
  {
    premise1: 'Ни один камень не живой',
    premise2: 'Ни одно растение не камень',
    conclusion: 'Ни одно растение не живое',
    isValid: false,
    userAnswer: null,
    checked: false,
    explanation: 'Ошибка! Из двух отрицательных посылок нельзя сделать вывод. К тому же вывод противоречит реальности.'
  },
  {
    premise1: 'Все металлы проводят электричество',
    premise2: 'Дерево не проводит электричество',
    conclusion: 'Дерево не металл',
    isValid: true,
    userAnswer: null,
    checked: false,
    explanation: 'Правильно! Это корректное умозаключение. Одна посылка отрицательная, вывод тоже отрицательный.'
  }
])

const answerTask = (index, answer) => {
  tasks[index].userAnswer = answer
  tasks[index].checked = true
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

.interactive-box, .figures-box, .rules-box, .game-box {
  background: linear-gradient(135deg, #e8f5ff 0%, #f0e8ff 100%);
  padding: 30px;
  border-radius: 20px;
  margin: 30px 0;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.interactive-box h4 {
  color: #667eea;
  font-size: 1.4em;
  margin-bottom: 25px;
}

.classic-syllogism {
  background: white;
  padding: 30px;
  border-radius: 15px;
}

.syllogism-visual {
  margin-bottom: 30px;
}

.term-line {
  display: flex;
  align-items: center;
  gap: 15px;
  margin: 20px 0;
  position: relative;
  padding: 15px;
  background: #f8f9ff;
  border-radius: 10px;
}

.conclusion-line {
  background: #e8f5e9;
  border-left: 5px solid #4caf50;
}

.term {
  padding: 12px 20px;
  border-radius: 8px;
  font-weight: bold;
  font-size: 1.1em;
}

.major {
  background: #fff3e0;
  color: #e65100;
}

.subject {
  background: #e3f2fd;
  color: #0d47a1;
}

.predicate {
  background: #f3e5f5;
  color: #4a148c;
}

.connector {
  font-size: 1.5em;
  color: #667eea;
}

.label-tag {
  position: absolute;
  right: 15px;
  top: -10px;
  background: #667eea;
  color: white;
  padding: 5px 12px;
  border-radius: 12px;
  font-size: 0.85em;
}

.conclusion-tag {
  background: #4caf50;
}

.divider {
  text-align: center;
  color: #667eea;
  font-size: 1.2em;
  margin: 15px 0;
}

.terms-explanation h5 {
  color: #667eea;
  margin: 25px 0 15px;
}

.terms-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
}

.term-card {
  padding: 20px;
  border-radius: 12px;
  text-align: center;
}

.s-card {
  background: #e3f2fd;
  border: 3px solid #2196f3;
}

.p-card {
  background: #f3e5f5;
  border: 3px solid #9c27b0;
}

.m-card {
  background: #fff3e0;
  border: 3px solid #ff9800;
}

.term-symbol {
  width: 50px;
  height: 50px;
  background: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.8em;
  font-weight: bold;
  color: #667eea;
  margin: 0 auto 15px;
}

.term-card h6 {
  color: #667eea;
  margin: 10px 0;
}

.term-card .example {
  margin-top: 10px;
  padding: 8px;
  background: white;
  border-radius: 6px;
  font-weight: bold;
}

.figures-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.figure-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
  cursor: pointer;
  border: 3px solid transparent;
  transition: all 0.3s ease;
}

.figure-card:hover, .figure-card.active {
  border-color: #667eea;
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
}

.figure-card h5 {
  color: #667eea;
  text-align: center;
  margin-bottom: 20px;
  font-size: 1.3em;
}

.figure-schema {
  background: #f8f9ff;
  padding: 20px;
  border-radius: 10px;
  font-family: monospace;
  font-size: 1.2em;
}

.schema-row {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 10px;
  margin: 10px 0;
}

.term-pos {
  padding: 8px 15px;
  border-radius: 6px;
  font-weight: bold;
}

.s-pos { background: #e3f2fd; color: #0d47a1; }
.p-pos { background: #f3e5f5; color: #4a148c; }
.m-pos { background: #fff3e0; color: #e65100; }

.dash {
  color: #999;
}

.divider-line {
  text-align: center;
  color: #667eea;
  margin: 10px 0;
}

.figure-example {
  margin-top: 20px;
  padding: 15px;
  background: #f0f7ff;
  border-radius: 8px;
  font-size: 0.95em;
  animation: fadeIn 0.3s ease;
}

.rules-tabs {
  display: flex;
  gap: 10px;
  margin-bottom: 25px;
}

.tab-btn {
  padding: 12px 24px;
  background: white;
  border: 2px solid #ddd;
  border-radius: 10px 10px 0 0;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1em;
}

.tab-btn:hover {
  background: #f8f9ff;
  border-color: #667eea;
}

.tab-btn.active {
  background: white;
  border-color: #667eea;
  border-bottom-color: white;
  color: #667eea;
  font-weight: bold;
}

.rules-content {
  background: white;
  padding: 25px;
  border-radius: 0 15px 15px 15px;
}

.rule-item {
  display: flex;
  gap: 20px;
  margin: 20px 0;
  padding: 20px;
  background: #f8f9ff;
  border-radius: 12px;
}

.rule-icon {
  width: 40px;
  height: 40px;
  background: #667eea;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  flex-shrink: 0;
}

.rule-body h6 {
  color: #667eea;
  margin-bottom: 8px;
}

.rule-violations {
  margin-top: 15px;
}

.violation-example {
  display: flex;
  gap: 10px;
  align-items: flex-start;
  padding: 12px;
  background: #ffebee;
  border-radius: 8px;
  border-left: 4px solid #f44336;
}

.bad-icon {
  color: #f44336;
  font-size: 1.3em;
}

.syllogism-checker {
  display: flex;
  flex-direction: column;
  gap: 25px;
}

.task-card {
  background: white;
  padding: 30px;
  border-radius: 15px;
}

.task-syllogism {
  background: #f8f9ff;
  padding: 25px;
  border-radius: 12px;
  margin-bottom: 20px;
}

.task-premise, .task-conclusion {
  padding: 15px;
  margin: 10px 0;
  border-radius: 8px;
  font-size: 1.1em;
}

.task-premise {
  background: white;
  border-left: 4px solid #2196f3;
}

.task-conclusion {
  background: white;
  border-left: 4px solid #4caf50;
}

.task-divider {
  text-align: center;
  color: #667eea;
  margin: 15px 0;
  font-size: 1.2em;
}

.task-question > p {
  font-weight: bold;
  color: #667eea;
  margin-bottom: 15px;
}

.task-buttons {
  display: flex;
  gap: 15px;
}

.answer-btn {
  flex: 1;
  padding: 15px;
  border: 3px solid #ddd;
  border-radius: 10px;
  font-size: 1.1em;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.3s ease;
}

.correct-btn {
  background: #f0f7ff;
}

.wrong-btn {
  background: #fff5f5;
}

.answer-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
}

.answer-btn.selected {
  border-color: #667eea;
}

.answer-btn.right {
  background: #4caf50;
  color: white;
  border-color: #4caf50;
}

.answer-btn.wrong {
  background: #f44336;
  color: white;
  border-color: #f44336;
}

.answer-btn:disabled {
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
</style>
