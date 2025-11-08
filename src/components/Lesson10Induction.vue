<template>
  <div class="lesson">
    <h2>Урок 10: Индуктивные умозаключения 🔬</h2>

    <section class="explanation">
      <h3>🌟 Что такое индукция?</h3>
      <p>
        Индукция — это когда мы идём от частных случаев к общему правилу.
        Представь: ты видел 10 лебедей, все белые, и думаешь "наверное, все лебеди белые".
        Это и есть индукция! Но осторожно — она может ошибаться!
      </p>
    </section>

    <!-- Дедукция vs Индукция -->
    <div class="interactive-box">
      <h4>⚖️ Дедукция против Индукции</h4>

      <div class="comparison-grid">
        <div class="method-card deduction-card" @click="toggleMethod('deduction')">
          <div class="method-icon">⬇️</div>
          <h5>Дедукция</h5>
          <p class="method-direction">От общего к частному</p>

          <div class="method-example">
            <div class="step">Все металлы проводят ток</div>
            <div class="arrow">↓</div>
            <div class="step">Железо — металл</div>
            <div class="arrow">↓</div>
            <div class="step result">Железо проводит ток</div>
          </div>

          <div class="method-badge certain">100% достоверно</div>
        </div>

        <div class="method-card induction-card" @click="toggleMethod('induction')">
          <div class="method-icon">⬆️</div>
          <h5>Индукция</h5>
          <p class="method-direction">От частного к общему</p>

          <div class="method-example">
            <div class="step">Железо проводит ток</div>
            <div class="arrow">↑</div>
            <div class="step">Медь проводит ток</div>
            <div class="arrow">↑</div>
            <div class="step result">Все металлы проводят ток</div>
          </div>

          <div class="method-badge probable">Вероятно</div>
        </div>
      </div>
    </div>

    <!-- Виды индукции -->
    <section class="explanation">
      <h3>📊 Виды индукции</h3>
    </section>

    <div class="types-box">
      <div class="induction-types">
        <div
          v-for="(type, index) in inductionTypes"
          :key="index"
          class="type-card"
          @mouseenter="type.expanded = true"
          @mouseleave="type.expanded = false"
        >
          <div class="type-header">
            <span class="type-emoji">{{ type.emoji }}</span>
            <h5>{{ type.name }}</h5>
          </div>

          <p class="type-description">{{ type.description }}</p>

          <div class="type-scheme">
            <div
              v-for="(line, i) in type.scheme"
              :key="i"
              class="scheme-line"
            >
              {{ line }}
            </div>
          </div>

          <transition name="expand">
            <div v-if="type.expanded" class="type-details">
              <div class="type-example">
                <strong>Пример:</strong>
                <p>{{ type.example }}</p>
              </div>
              <div class="type-reliability">
                <strong>Надёжность:</strong>
                <div class="reliability-bar">
                  <div
                    class="reliability-fill"
                    :style="{ width: type.reliability + '%' }"
                  ></div>
                </div>
                <span>{{ type.reliability }}%</span>
              </div>
            </div>
          </transition>
        </div>
      </div>
    </div>

    <!-- Ошибки индукции -->
    <div class="mistakes-box">
      <h3>⚠️ Типичные ошибки индукции</h3>

      <div class="mistakes-grid">
        <div
          v-for="(mistake, index) in mistakes"
          :key="index"
          class="mistake-card"
          @click="selectedMistake = selectedMistake === index ? null : index"
          :class="{ active: selectedMistake === index }"
        >
          <div class="mistake-header">
            <span class="mistake-icon">{{ mistake.icon }}</span>
            <h6>{{ mistake.name }}</h6>
          </div>

          <p class="mistake-desc">{{ mistake.description }}</p>

          <transition name="slide">
            <div v-if="selectedMistake === index" class="mistake-details">
              <div class="mistake-example bad">
                <span class="label-badge bad-badge">Ошибка</span>
                <p>{{ mistake.badExample }}</p>
              </div>
              <div class="mistake-example good">
                <span class="label-badge good-badge">Правильно</span>
                <p>{{ mistake.goodExample }}</p>
              </div>
            </div>
          </transition>
        </div>
      </div>
    </div>

    <!-- Интерактивная игра -->
    <div class="game-box">
      <h3>🎮 Оцени индуктивное заключение!</h3>

      <div class="evaluation-game">
        <div
          v-for="(scenario, index) in scenarios"
          :key="index"
          class="scenario-card"
        >
          <div class="scenario-story">
            <div class="story-icon">📖</div>
            <p>{{ scenario.story }}</p>
          </div>

          <div class="scenario-observations">
            <h6>Наблюдения:</h6>
            <ul>
              <li v-for="(obs, i) in scenario.observations" :key="i">{{ obs }}</li>
            </ul>
          </div>

          <div class="scenario-conclusion">
            <strong>Вывод:</strong> {{ scenario.conclusion }}
          </div>

          <div class="scenario-question">
            <p>Насколько надёжен этот вывод?</p>
            <div class="reliability-options">
              <button
                v-for="option in reliabilityOptions"
                :key="option.value"
                @click="rateScenario(index, option.value)"
                :class="[
                  'reliability-btn',
                  {
                    selected: scenario.userRating === option.value,
                    correct: scenario.checked && scenario.userRating === scenario.correctRating,
                    wrong: scenario.checked && scenario.userRating !== scenario.correctRating && scenario.userRating === option.value
                  }
                ]"
                :disabled="scenario.checked"
              >
                {{ option.label }}
              </button>
            </div>
          </div>

          <transition name="fade">
            <div v-if="scenario.checked" class="scenario-feedback">
              <p :class="scenario.userRating === scenario.correctRating ? 'correct-text' : 'wrong-text'">
                {{ scenario.userRating === scenario.correctRating ? '✅ Правильно!' : '❌ Не совсем' }}
              </p>
              <p class="feedback-explanation">{{ scenario.explanation }}</p>
            </div>
          </transition>
        </div>
      </div>
    </div>

    <!-- Применение индукции -->
    <div class="application-box">
      <h3>🌍 Где мы используем индукцию?</h3>

      <div class="applications-grid">
        <div
          v-for="(app, index) in applications"
          :key="index"
          class="app-card"
        >
          <div class="app-icon">{{ app.icon }}</div>
          <h5>{{ app.area }}</h5>
          <p class="app-description">{{ app.description }}</p>
          <div class="app-example">
            <strong>Пример:</strong>
            <p>{{ app.example }}</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Финальное напутствие -->
    <div class="final-message">
      <h3>🎉 Поздравляем!</h3>
      <p>
        Ты прошёл весь курс логики! Теперь ты знаешь, как правильно мыслить,
        строить умозаключения и находить ошибки в рассуждениях.
      </p>
      <p>
        Помни: логика — это инструмент. Используй её в учёбе, в жизни, в спорах.
        Думай ясно, рассуждай правильно, и успех не заставит себя ждать!
      </p>
      <div class="final-badge">
        <div class="badge-icon">🏆</div>
        <div class="badge-text">
          <strong>Мастер логики</strong>
          <p>Виноградов-Кузьмин</p>
        </div>
      </div>
    </div>

    <button @click="completeLesson" class="complete-btn">
      🎓 Завершить курс!
    </button>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'

const emit = defineEmits(['complete'])

const selectedMistake = ref(null)

const inductionTypes = reactive([
  {
    emoji: '📋',
    name: 'Полная индукция',
    description: 'Исследуем ВСЕ случаи',
    scheme: [
      'S₁ имеет свойство P',
      'S₂ имеет свойство P',
      '...',
      'Sₙ имеет свойство P (все случаи!)',
      '───────',
      'Все S имеют свойство P'
    ],
    example: 'В классе 20 учеников. Проверили всех 20 — у всех есть учебник. Вывод: у всех в классе есть учебник.',
    reliability: 100,
    expanded: false
  },
  {
    emoji: '📊',
    name: 'Неполная индукция',
    description: 'Исследуем только ЧАСТЬ случаев',
    scheme: [
      'S₁ имеет свойство P',
      'S₂ имеет свойство P',
      '...',
      'Sₖ имеет свойство P (не все!)',
      '───────',
      'Вероятно, все S имеют P'
    ],
    example: 'Увидел 100 ворон — все чёрные. Вывод: все вороны чёрные (вероятно верно, но не 100%).',
    reliability: 70,
    expanded: false
  },
  {
    emoji: '🔬',
    name: 'Научная индукция',
    description: 'Основана на существенных связях',
    scheme: [
      'Найдена причинно-следственная связь',
      'Установлена необходимость связи',
      '───────',
      'Вывод распространяется на все случаи'
    ],
    example: 'Все металлы проводят электричество из-за наличия свободных электронов. Проверили несколько — вывод на все металлы.',
    reliability: 95,
    expanded: false
  },
  {
    emoji: '📈',
    name: 'Популярная индукция',
    description: 'Основана на повторении случаев',
    scheme: [
      'Много раз наблюдали A → B',
      'Не видели исключений',
      '───────',
      'Всегда A → B'
    ],
    example: 'Солнце вставало каждый день 10000 дней подряд → Солнце всегда встаёт (но без понимания причины).',
    reliability: 60,
    expanded: false
  }
])

const mistakes = [
  {
    icon: '🎯',
    name: 'Поспешное обобщение',
    description: 'Слишком мало примеров для вывода',
    badExample: 'Встретил двух грубых москвичей → Все москвичи грубые',
    goodExample: 'Провёл опрос 1000 москвичей, изучил статистику → Вывод о типичных чертах'
  },
  {
    icon: '🔍',
    name: 'Необъективная выборка',
    description: 'Примеры не представительны',
    badExample: 'Опросил только студентов своего вуза → Вывод о всех студентах России',
    goodExample: 'Опросил студентов разных вузов, городов, специальностей → Объективный вывод'
  },
  {
    icon: '❌',
    name: 'Игнорирование исключений',
    description: 'Не учитываются противоречащие случаи',
    badExample: 'Видел 100 белых лебедей (игнорируя чёрных) → Все лебеди белые',
    goodExample: 'Видел 100 белых и 2 чёрных лебедя → Большинство лебедей белые, но бывают чёрные'
  },
  {
    icon: '🔗',
    name: 'Ложная причинность',
    description: 'Путаем корреляцию и причину',
    badExample: 'После того, как петух пропел, взошло солнце → Петух вызывает восход',
    goodExample: 'И петух, и восход связаны с временем суток, но не друг с другом'
  }
]

const reliabilityOptions = [
  { value: 'very-high', label: 'Очень надёжно' },
  { value: 'high', label: 'Надёжно' },
  { value: 'medium', label: 'Средне' },
  { value: 'low', label: 'Ненадёжно' }
]

const scenarios = reactive([
  {
    story: 'Учёные исследовали свойства воды',
    observations: [
      'При 0°C вода замерзает (проверено 1000 раз)',
      'При 100°C вода кипит (проверено 1000 раз)',
      'Объяснено строением молекул воды'
    ],
    conclusion: 'Вода всегда замерзает при 0°C и кипит при 100°C',
    correctRating: 'very-high',
    userRating: null,
    checked: false,
    explanation: 'Это научная индукция с пониманием причин. Очень надёжно! (но есть нюанс: давление влияет на температуру кипения)'
  },
  {
    story: 'Петя встретил трёх рыжих людей',
    observations: [
      'Все трое были вспыльчивыми',
      'Петя больше рыжих не знает'
    ],
    conclusion: 'Все рыжие люди вспыльчивые',
    correctRating: 'low',
    userRating: null,
    checked: false,
    explanation: 'Ненадёжно! Поспешное обобщение по 3 случаям. Цвет волос не определяет характер.'
  },
  {
    story: 'Биологи изучили 50 видов млекопитающих',
    observations: [
      'Все имеют позвоночник',
      'Все дышат лёгкими',
      'Известно около 5000 видов млекопитающих'
    ],
    conclusion: 'Все млекопитающие имеют позвоночник и дышат лёгкими',
    correctRating: 'high',
    userRating: null,
    checked: false,
    explanation: 'Надёжно! Хотя проверили только 1%, но это существенные признаки класса млекопитающих.'
  }
])

const applications = [
  {
    icon: '🔬',
    area: 'Наука',
    description: 'Открытие законов природы',
    example: 'Ньютон наблюдал падение тел → Закон всемирного тяготения'
  },
  {
    icon: '👨‍⚕️',
    area: 'Медицина',
    description: 'Диагностика заболеваний',
    example: 'У 90% пациентов с такими симптомами — грипп → Вероятно, грипп'
  },
  {
    icon: '📊',
    area: 'Статистика',
    description: 'Анализ данных и прогнозы',
    example: 'Опрос 1000 человек → Вывод о мнении всего населения'
  },
  {
    icon: '🎓',
    area: 'Обучение',
    description: 'Изучение правил и закономерностей',
    example: 'Решил 10 задач на теорему Пифагора → Понял общий принцип'
  },
  {
    icon: '🌤️',
    area: 'Прогноз погоды',
    description: 'Предсказание на основе данных',
    example: 'Такие облака обычно приносят дождь → Вероятно, будет дождь'
  },
  {
    icon: '💼',
    area: 'Бизнес',
    description: 'Анализ рынка и трендов',
    example: 'Продажи росли 3 месяца → Вероятно, тренд продолжится'
  }
]

const toggleMethod = (method) => {
  console.log('Toggled:', method)
}

const rateScenario = (index, rating) => {
  scenarios[index].userRating = rating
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

.interactive-box, .types-box, .mistakes-box, .game-box, .application-box {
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

.comparison-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 25px;
}

.method-card {
  background: white;
  padding: 30px;
  border-radius: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 3px solid transparent;
}

.method-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
}

.deduction-card {
  border-color: #2196f3;
}

.induction-card {
  border-color: #ff9800;
}

.method-icon {
  font-size: 3em;
  text-align: center;
  margin-bottom: 15px;
}

.method-card h5 {
  color: #667eea;
  text-align: center;
  font-size: 1.4em;
  margin-bottom: 10px;
}

.method-direction {
  text-align: center;
  color: #666;
  font-style: italic;
  margin-bottom: 25px;
}

.method-example {
  background: #f8f9ff;
  padding: 20px;
  border-radius: 10px;
  margin: 20px 0;
}

.step {
  background: white;
  padding: 12px;
  border-radius: 8px;
  margin: 10px 0;
  text-align: center;
  border-left: 4px solid #667eea;
}

.step.result {
  background: #e8f5e9;
  border-left-color: #4caf50;
  font-weight: bold;
}

.arrow {
  text-align: center;
  font-size: 1.5em;
  color: #667eea;
  margin: 5px 0;
}

.method-badge {
  text-align: center;
  padding: 10px;
  border-radius: 20px;
  font-weight: bold;
  margin-top: 15px;
}

.certain {
  background: #4caf50;
  color: white;
}

.probable {
  background: #ff9800;
  color: white;
}

.induction-types {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
}

.type-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
  transition: all 0.3s ease;
  cursor: pointer;
}

.type-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
}

.type-header {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 15px;
}

.type-emoji {
  font-size: 2.5em;
}

.type-card h5 {
  color: #667eea;
  margin: 0;
}

.type-description {
  color: #666;
  margin-bottom: 15px;
}

.type-scheme {
  background: #f8f9ff;
  padding: 15px;
  border-radius: 10px;
  font-family: monospace;
  font-size: 0.95em;
}

.scheme-line {
  padding: 5px 0;
  color: #333;
}

.type-details {
  margin-top: 20px;
  padding-top: 20px;
  border-top: 2px solid #f0f0f0;
  animation: slideDown 0.3s ease;
}

@keyframes slideDown {
  from {
    opacity: 0;
    max-height: 0;
  }
  to {
    opacity: 1;
    max-height: 300px;
  }
}

.type-example {
  background: #f0f7ff;
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 15px;
}

.reliability-bar {
  width: 100%;
  height: 20px;
  background: #e0e0e0;
  border-radius: 10px;
  overflow: hidden;
  margin: 10px 0;
}

.reliability-fill {
  height: 100%;
  background: linear-gradient(90deg, #ff9800 0%, #4caf50 100%);
  transition: width 1s ease;
}

.mistakes-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}

.mistake-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 3px solid transparent;
}

.mistake-card:hover, .mistake-card.active {
  border-color: #f44336;
  box-shadow: 0 5px 15px rgba(244, 67, 54, 0.2);
}

.mistake-header {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 15px;
}

.mistake-icon {
  font-size: 2.5em;
}

.mistake-card h6 {
  color: #f44336;
  margin: 0;
}

.mistake-desc {
  color: #666;
}

.mistake-details {
  margin-top: 20px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.mistake-example {
  padding: 15px;
  border-radius: 10px;
  position: relative;
  padding-top: 35px;
}

.mistake-example.bad {
  background: #ffebee;
  border-left: 4px solid #f44336;
}

.mistake-example.good {
  background: #e8f5e9;
  border-left: 4px solid #4caf50;
}

.label-badge {
  position: absolute;
  top: 10px;
  left: 15px;
  padding: 5px 12px;
  border-radius: 12px;
  font-size: 0.85em;
  font-weight: bold;
  color: white;
}

.bad-badge {
  background: #f44336;
}

.good-badge {
  background: #4caf50;
}

.evaluation-game {
  display: flex;
  flex-direction: column;
  gap: 25px;
}

.scenario-card {
  background: white;
  padding: 30px;
  border-radius: 15px;
}

.scenario-story {
  display: flex;
  gap: 15px;
  align-items: flex-start;
  background: #f8f9ff;
  padding: 20px;
  border-radius: 12px;
  margin-bottom: 20px;
}

.story-icon {
  font-size: 2em;
}

.scenario-observations {
  background: #f0f7ff;
  padding: 20px;
  border-radius: 10px;
  margin: 20px 0;
}

.scenario-observations h6 {
  color: #667eea;
  margin-bottom: 10px;
}

.scenario-observations ul {
  margin-left: 25px;
}

.scenario-observations li {
  margin: 8px 0;
  line-height: 1.6;
}

.scenario-conclusion {
  background: #fff8e6;
  padding: 15px;
  border-radius: 10px;
  border-left: 4px solid #ff9800;
  margin-bottom: 20px;
}

.scenario-question > p {
  font-weight: bold;
  color: #667eea;
  margin-bottom: 15px;
}

.reliability-options {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.reliability-btn {
  flex: 1;
  min-width: 120px;
  padding: 12px 20px;
  background: #f5f5f5;
  border: 2px solid #ddd;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1em;
}

.reliability-btn:hover:not(:disabled) {
  background: #e8e8e8;
  border-color: #667eea;
  transform: translateY(-2px);
}

.reliability-btn.selected {
  border-color: #667eea;
  background: #e8f0fe;
}

.reliability-btn.correct {
  background: #4caf50;
  color: white;
  border-color: #4caf50;
}

.reliability-btn.wrong {
  background: #f44336;
  color: white;
  border-color: #f44336;
}

.reliability-btn:disabled {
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

.applications-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.app-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
  transition: all 0.3s ease;
}

.app-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.2);
}

.app-icon {
  font-size: 3em;
  text-align: center;
  margin-bottom: 15px;
}

.app-card h5 {
  color: #667eea;
  text-align: center;
  margin-bottom: 10px;
}

.app-description {
  color: #666;
  text-align: center;
  margin-bottom: 15px;
}

.app-example {
  background: #f8f9ff;
  padding: 15px;
  border-radius: 8px;
  font-size: 0.95em;
}

.final-message {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 40px;
  border-radius: 20px;
  text-align: center;
  margin: 40px 0;
}

.final-message h3 {
  color: white;
  font-size: 2em;
  margin-bottom: 20px;
}

.final-message p {
  font-size: 1.2em;
  line-height: 1.8;
  margin: 15px 0;
}

.final-badge {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  margin-top: 30px;
  background: rgba(255, 255, 255, 0.2);
  padding: 25px;
  border-radius: 15px;
}

.badge-icon {
  font-size: 4em;
}

.badge-text strong {
  font-size: 1.5em;
  display: block;
  margin-bottom: 5px;
}

.complete-btn {
  width: 100%;
  padding: 25px;
  background: linear-gradient(135deg, #4caf50 0%, #45a049 100%);
  color: white;
  border: none;
  border-radius: 15px;
  font-size: 1.5em;
  font-weight: bold;
  cursor: pointer;
  margin-top: 30px;
  transition: all 0.3s ease;
  box-shadow: 0 10px 30px rgba(76, 175, 80, 0.3);
}

.complete-btn:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 40px rgba(76, 175, 80, 0.4);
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
