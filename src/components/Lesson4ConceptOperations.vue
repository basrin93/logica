<template>
  <div class="lesson">
    <h2>Урок 4: Определение и деление понятий ✂️</h2>

    <section class="explanation">
      <h3>📖 Что такое определение?</h3>
      <p>
        Определение — это логическая операция, которая раскрывает содержание понятия.
        Правильное определение помогает точно понять, что мы имеем в виду!
      </p>
    </section>

    <!-- Структура определения -->
    <div class="interactive-box">
      <h4>🏗️ Структура определения</h4>

      <div class="definition-demo">
        <div class="definition-example" @click="showDefinitionParts = !showDefinitionParts">
          <div class="definition-text">
            <span class="definable">Квадрат</span>
            <span class="equals">=</span>
            <span class="genus">прямоугольник</span>
            <span class="plus">+</span>
            <span class="differentia">с равными сторонами</span>
          </div>
        </div>

        <transition name="expand">
          <div v-if="showDefinitionParts" class="parts-explanation">
            <div class="part-card" style="animation-delay: 0s">
              <div class="part-label definable-bg">Определяемое понятие</div>
              <p>То, что мы определяем</p>
              <div class="example">Квадрат</div>
            </div>

            <div class="part-card" style="animation-delay: 0.15s">
              <div class="part-label genus-bg">Род</div>
              <p>Более общее понятие</p>
              <div class="example">Прямоугольник</div>
            </div>

            <div class="part-card" style="animation-delay: 0.3s">
              <div class="part-label differentia-bg">Видовое отличие</div>
              <p>Что отличает от других видов</p>
              <div class="example">С равными сторонами</div>
            </div>
          </div>
        </transition>
      </div>

      <div class="definition-builder">
        <h5>🎨 Построй своё определение!</h5>
        <p>Выбери части определения для понятия "Треугольник"</p>

        <div class="builder-parts">
          <div class="builder-row">
            <span class="label">Определяемое:</span>
            <div class="fixed-part">Треугольник</div>
          </div>

          <div class="builder-row">
            <span class="label">Род:</span>
            <div class="options-group">
              <button
                v-for="option in genusOptions"
                :key="option.id"
                @click="selectedGenus = option"
                :class="['option', { selected: selectedGenus?.id === option.id, correct: selectedGenus?.id === option.id && option.correct }]"
              >
                {{ option.text }}
              </button>
            </div>
          </div>

          <div class="builder-row">
            <span class="label">Видовое отличие:</span>
            <div class="options-group">
              <button
                v-for="option in differentiaOptions"
                :key="option.id"
                @click="selectedDifferentia = option"
                :class="['option', { selected: selectedDifferentia?.id === option.id, correct: selectedDifferentia?.id === option.id && option.correct }]"
              >
                {{ option.text }}
              </button>
            </div>
          </div>
        </div>

        <transition name="fade">
          <div v-if="selectedGenus && selectedDifferentia" class="builder-result">
            <div v-if="selectedGenus.correct && selectedDifferentia.correct" class="correct-definition">
              ✅ Отлично! "Треугольник = {{ selectedGenus.text }} + {{ selectedDifferentia.text }}"
            </div>
            <div v-else class="wrong-definition">
              ❌ Попробуй ещё раз! Подумай, что общего у треугольника с другими фигурами?
            </div>
          </div>
        </transition>
      </div>
    </div>

    <!-- Деление понятий -->
    <section class="explanation">
      <h3>✂️ Что такое деление понятий?</h3>
      <p>
        Деление — это распределение объёма понятия на виды по определённому признаку.
        Это как разложить все предметы по группам!
      </p>
    </section>

    <div class="division-box">
      <h4>🌳 Схема деления</h4>

      <div class="division-examples">
        <div
          v-for="(division, index) in divisionExamples"
          :key="index"
          class="division-card"
          @mouseenter="division.hovered = true"
          @mouseleave="division.hovered = false"
        >
          <div class="parent-concept">{{ division.parent }}</div>

          <div class="division-basis">
            <span class="basis-label">По признаку:</span>
            {{ division.basis }}
          </div>

          <div class="children-concepts">
            <div
              v-for="(child, cIndex) in division.children"
              :key="cIndex"
              class="child-concept"
              :class="{ animate: division.hovered }"
              :style="{ animationDelay: cIndex * 0.1 + 's' }"
            >
              {{ child }}
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Правила деления -->
    <div class="rules-box">
      <h3>📏 Правила деления</h3>

      <div class="rules-grid">
        <div
          v-for="(rule, index) in divisionRules"
          :key="index"
          class="rule-card"
        >
          <div class="rule-number">{{ index + 1 }}</div>
          <h5>{{ rule.title }}</h5>
          <p>{{ rule.description }}</p>

          <button @click="toggleExample(index)" class="toggle-btn">
            {{ rule.showExample ? 'Скрыть пример' : 'Показать пример' }}
          </button>

          <transition name="slide">
            <div v-if="rule.showExample" class="rule-example">
              <div class="good-example">
                <span class="icon">✅</span>
                <div>
                  <strong>Правильно:</strong>
                  <p>{{ rule.goodExample }}</p>
                </div>
              </div>
              <div class="bad-example">
                <span class="icon">❌</span>
                <div>
                  <strong>Неправильно:</strong>
                  <p>{{ rule.badExample }}</p>
                </div>
              </div>
            </div>
          </transition>
        </div>
      </div>
    </div>

    <!-- Интерактивная задача -->
    <div class="game-box">
      <h3>🎮 Проверь себя!</h3>
      <p>Найди ошибки в делении понятий</p>

      <div class="tasks">
        <div
          v-for="(task, index) in tasks"
          :key="index"
          class="task-card"
        >
          <div class="task-content">
            <p class="task-text">{{ task.text }}</p>
            <div class="task-division">
              <strong>{{ task.parent }}</strong> делится на:
              <ul>
                <li v-for="(item, i) in task.items" :key="i">{{ item }}</li>
              </ul>
            </div>
          </div>

          <div class="task-answer">
            <button
              @click="answerTask(index, true)"
              :class="['answer-btn', { selected: task.userAnswer === true, correct: task.answered && task.userAnswer === task.hasError }]"
              :disabled="task.answered"
            >
              Есть ошибка
            </button>
            <button
              @click="answerTask(index, false)"
              :class="['answer-btn', { selected: task.userAnswer === false, correct: task.answered && task.userAnswer === !task.hasError }]"
              :disabled="task.answered"
            >
              Всё правильно
            </button>
          </div>

          <transition name="fade">
            <div v-if="task.answered" class="task-feedback">
              {{ task.feedback }}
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

const showDefinitionParts = ref(false)
const selectedGenus = ref(null)
const selectedDifferentia = ref(null)

const genusOptions = [
  { id: 1, text: 'многоугольник', correct: true },
  { id: 2, text: 'фигура', correct: false },
  { id: 3, text: 'предмет', correct: false }
]

const differentiaOptions = [
  { id: 1, text: 'с тремя углами', correct: true },
  { id: 2, text: 'красивый', correct: false },
  { id: 3, text: 'большой', correct: false }
]

const divisionExamples = reactive([
  {
    parent: 'Треугольники',
    basis: 'величина углов',
    children: ['Остроугольные', 'Прямоугольные', 'Тупоугольные'],
    hovered: false
  },
  {
    parent: 'Времена года',
    basis: 'порядок следования',
    children: ['Весна', 'Лето', 'Осень', 'Зима'],
    hovered: false
  },
  {
    parent: 'Числа',
    basis: 'чётность',
    children: ['Чётные', 'Нечётные'],
    hovered: false
  }
])

const divisionRules = reactive([
  {
    title: 'Соразмерность',
    description: 'Сумма объёмов членов деления должна равняться объёму делимого понятия',
    goodExample: 'Люди делятся на мужчин и женщин',
    badExample: 'Люди делятся на мужчин, женщин и детей (дети уже включены в первые две группы!)',
    showExample: false
  },
  {
    title: 'Один признак',
    description: 'Деление должно производиться по одному основанию',
    goodExample: 'Дома делятся на деревянные и каменные',
    badExample: 'Дома делятся на деревянные, каменные и красивые (смешали материал и внешний вид)',
    showExample: false
  },
  {
    title: 'Исключение членов',
    description: 'Члены деления должны исключать друг друга',
    goodExample: 'Оценки: отличные, хорошие, удовлетворительные, неудовлетворительные',
    badExample: 'Оценки: отличные, хорошие, положительные (хорошие входят в положительные)',
    showExample: false
  },
  {
    title: 'Непрерывность',
    description: 'Деление должно быть непрерывным, без скачков',
    goodExample: 'Вещество → Органическое/Неорганическое → далее детализация',
    badExample: 'Вещество → Белки (пропущен промежуточный уровень - органическое вещество)',
    showExample: false
  }
])

const tasks = reactive([
  {
    text: 'Проверь правильность деления:',
    parent: 'Транспорт',
    items: ['Наземный', 'Водный', 'Воздушный'],
    hasError: false,
    userAnswer: null,
    answered: false,
    feedback: '✅ Правильно! Деление соразмерно и проведено по одному признаку (среда передвижения)'
  },
  {
    text: 'Есть ли здесь ошибка?',
    parent: 'Книги',
    items: ['Художественные', 'Научные', 'Интересные'],
    hasError: true,
    userAnswer: null,
    answered: false,
    feedback: '✅ Верно! Ошибка: смешаны разные основания деления (жанр и субъективная оценка)'
  },
  {
    text: 'Проверь это деление:',
    parent: 'Студенты',
    items: ['Отличники', 'Спортсмены'],
    hasError: true,
    userAnswer: null,
    answered: false,
    feedback: '✅ Правильно! Ошибка несоразмерности: деление неполное и члены могут пересекаться'
  }
])

const toggleExample = (index) => {
  divisionRules[index].showExample = !divisionRules[index].showExample
}

const answerTask = (index, answer) => {
  tasks[index].userAnswer = answer
  tasks[index].answered = true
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

.interactive-box, .division-box, .rules-box, .game-box {
  background: linear-gradient(135deg, #e8f5ff 0%, #f0e8ff 100%);
  padding: 30px;
  border-radius: 20px;
  margin: 30px 0;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.interactive-box h4, .division-box h4 {
  color: #667eea;
  font-size: 1.4em;
  margin-bottom: 20px;
}

.definition-demo {
  margin-bottom: 30px;
}

.definition-example {
  background: white;
  padding: 30px;
  border-radius: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.definition-example:hover {
  transform: scale(1.02);
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.2);
}

.definition-text {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
  font-size: 1.3em;
  flex-wrap: wrap;
}

.definable {
  background: #667eea;
  color: white;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: bold;
}

.genus {
  background: #4caf50;
  color: white;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: bold;
}

.differentia {
  background: #ff9800;
  color: white;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: bold;
}

.equals, .plus {
  font-size: 1.5em;
  color: #667eea;
  font-weight: bold;
}

.parts-explanation {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
  margin-top: 25px;
}

.part-card {
  background: white;
  padding: 20px;
  border-radius: 12px;
  animation: popIn 0.4s ease both;
}

@keyframes popIn {
  from { opacity: 0; transform: scale(0.8); }
  to { opacity: 1; transform: scale(1); }
}

.part-label {
  color: white;
  padding: 8px 15px;
  border-radius: 6px;
  font-weight: bold;
  margin-bottom: 10px;
  display: inline-block;
}

.definable-bg { background: #667eea; }
.genus-bg { background: #4caf50; }
.differentia-bg { background: #ff9800; }

.definition-builder {
  background: white;
  padding: 25px;
  border-radius: 15px;
}

.definition-builder h5 {
  color: #667eea;
  margin-bottom: 10px;
}

.builder-parts {
  margin: 20px 0;
}

.builder-row {
  margin: 20px 0;
  display: flex;
  align-items: flex-start;
  gap: 15px;
}

.label {
  min-width: 150px;
  font-weight: bold;
  color: #666;
  padding-top: 10px;
}

.fixed-part {
  background: #667eea;
  color: white;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: bold;
}

.options-group {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.option {
  padding: 10px 18px;
  background: #f5f5f5;
  border: 2px solid #ddd;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.option:hover {
  background: #e8e8e8;
  border-color: #667eea;
}

.option.selected {
  border-color: #667eea;
  background: #e8f0fe;
}

.option.correct {
  background: #4caf50;
  color: white;
  border-color: #4caf50;
}

.builder-result {
  margin-top: 20px;
  padding: 20px;
  border-radius: 10px;
  font-weight: bold;
}

.correct-definition {
  background: #c8e6c9;
  color: #2e7d32;
  padding: 15px;
  border-radius: 8px;
  border-left: 4px solid #4caf50;
}

.wrong-definition {
  background: #ffcdd2;
  color: #c62828;
  padding: 15px;
  border-radius: 8px;
  border-left: 4px solid #f44336;
}

.division-examples {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 25px;
}

.division-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
  transition: all 0.3s ease;
}

.division-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
}

.parent-concept {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 15px;
  border-radius: 10px;
  text-align: center;
  font-weight: bold;
  font-size: 1.2em;
  margin-bottom: 15px;
}

.division-basis {
  background: #fff8e6;
  padding: 10px;
  border-radius: 8px;
  text-align: center;
  margin-bottom: 20px;
  font-style: italic;
  color: #666;
}

.basis-label {
  font-weight: bold;
  color: #ff9800;
}

.children-concepts {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.child-concept {
  background: #f0f7ff;
  padding: 12px;
  border-radius: 8px;
  border-left: 4px solid #4caf50;
  transition: all 0.3s ease;
}

.child-concept.animate {
  animation: bounce 0.5s ease both;
}

@keyframes bounce {
  0%, 100% { transform: translateX(0); }
  50% { transform: translateX(10px); }
}

.rules-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
}

.rule-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
}

.rule-number {
  width: 40px;
  height: 40px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 1.2em;
  margin-bottom: 15px;
}

.rule-card h5 {
  color: #667eea;
  margin-bottom: 10px;
}

.toggle-btn {
  margin-top: 15px;
  padding: 10px 20px;
  background: #f5f5f5;
  border: 2px solid #ddd;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.toggle-btn:hover {
  background: #667eea;
  color: white;
  border-color: #667eea;
}

.rule-example {
  margin-top: 15px;
  padding: 15px;
  background: #f8f9ff;
  border-radius: 10px;
}

.good-example, .bad-example {
  display: flex;
  gap: 12px;
  padding: 12px;
  margin: 10px 0;
  border-radius: 8px;
}

.good-example {
  background: #e8f5e9;
  border-left: 4px solid #4caf50;
}

.bad-example {
  background: #ffebee;
  border-left: 4px solid #f44336;
}

.icon {
  font-size: 1.5em;
}

.game-box {
  background: linear-gradient(135deg, #fff8e6 0%, #ffe8f0 100%);
}

.game-box h3 {
  color: #ff6b6b;
  margin-top: 0;
}

.tasks {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.task-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
}

.task-text {
  font-weight: bold;
  color: #667eea;
  margin-bottom: 10px;
}

.task-division {
  background: #f8f9ff;
  padding: 15px;
  border-radius: 10px;
  margin: 15px 0;
}

.task-division ul {
  margin: 10px 0 0 25px;
}

.task-answer {
  display: flex;
  gap: 10px;
  margin-top: 15px;
}

.answer-btn {
  flex: 1;
  padding: 12px;
  background: #f5f5f5;
  border: 2px solid #ddd;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.answer-btn:hover:not(:disabled) {
  background: #e8e8e8;
  border-color: #667eea;
}

.answer-btn.selected {
  border-color: #667eea;
  background: #e8f0fe;
}

.answer-btn.correct {
  background: #4caf50;
  color: white;
  border-color: #4caf50;
}

.answer-btn:disabled {
  cursor: not-allowed;
}

.task-feedback {
  margin-top: 15px;
  padding: 15px;
  background: #e8f5e9;
  border-radius: 8px;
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
  max-height: 0;
  overflow: hidden;
}

.expand-enter-active, .expand-leave-active {
  transition: all 0.4s ease;
}

.expand-enter-from {
  opacity: 0;
  transform: scaleY(0);
}
</style>
