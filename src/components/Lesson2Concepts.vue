<template>
  <div class="lesson">
    <h2>Урок 2: Понятия 🎯</h2>

    <section class="explanation">
      <h3>🌈 Что такое понятие?</h3>
      <p>
        Понятие — это мысль, в которой обобщаются предметы по их общим признакам.
        Например, когда мы говорим "собака", мы думаем не об одной конкретной собаке,
        а обо всех собаках вместе!
      </p>
    </section>

    <!-- Интерактивная анимация: Объём и содержание понятия -->
    <div class="interactive-box">
      <h4>🎨 Объём и содержание понятия</h4>
      <div class="concept-demo">
        <div class="concept-selector">
          <button
            v-for="concept in concepts"
            :key="concept.id"
            @click="selectedConcept = concept"
            :class="['concept-btn', { active: selectedConcept?.id === concept.id }]"
          >
            {{ concept.icon }} {{ concept.name }}
          </button>
        </div>

        <transition name="fade" mode="out-in">
          <div v-if="selectedConcept" :key="selectedConcept.id" class="concept-display">
            <div class="concept-part">
              <h5>📦 Объём понятия</h5>
              <p class="definition">Все предметы, к которым относится это понятие</p>
              <div class="volume-animation">
                <div
                  v-for="(item, index) in selectedConcept.volume"
                  :key="index"
                  class="volume-item"
                  :style="{ animationDelay: index * 0.1 + 's' }"
                >
                  {{ item }}
                </div>
              </div>
            </div>

            <div class="concept-part">
              <h5>📋 Содержание понятия</h5>
              <p class="definition">Признаки, которые объединяют эти предметы</p>
              <div class="content-animation">
                <div
                  v-for="(feature, index) in selectedConcept.content"
                  :key="index"
                  class="content-item"
                  :style="{ animationDelay: index * 0.15 + 's' }"
                >
                  <span class="check">✓</span> {{ feature }}
                </div>
              </div>
            </div>
          </div>
        </transition>
      </div>
    </div>

    <!-- Виды понятий -->
    <section class="explanation">
      <h3>🔢 Виды понятий по объёму</h3>
    </section>

    <div class="types-grid">
      <div
        v-for="(type, index) in conceptTypes"
        :key="index"
        class="type-card"
        @mouseenter="type.expanded = true"
        @mouseleave="type.expanded = false"
      >
        <div class="type-header">
          <span class="type-icon">{{ type.icon }}</span>
          <h4>{{ type.name }}</h4>
        </div>
        <p class="type-description">{{ type.description }}</p>
        <transition name="expand">
          <div v-if="type.expanded" class="type-examples">
            <div
              v-for="(example, eIndex) in type.examples"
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

    <!-- Интерактивная игра: Сортировка понятий -->
    <div class="game-box">
      <h3>🎮 Игра: Определи вид понятия!</h3>
      <p>Перетащи понятия в правильные категории (или нажми на них)</p>

      <div class="game-area">
        <div class="concepts-to-sort">
          <h4>Понятия:</h4>
          <div class="concept-chips">
            <button
              v-for="item in gameConcepts"
              :key="item.id"
              v-show="!item.sorted"
              @click="sortConcept(item)"
              class="concept-chip"
              :class="{ selected: selectedGameItem?.id === item.id }"
            >
              {{ item.name }}
            </button>
          </div>
        </div>

        <div class="sort-categories">
          <div
            v-for="category in gameCategories"
            :key="category.type"
            class="category-box"
            @click="placeInCategory(category.type)"
          >
            <h5>{{ category.name }}</h5>
            <div class="category-items">
              <div
                v-for="item in getSortedItems(category.type)"
                :key="item.id"
                class="sorted-item"
                :class="{ correct: item.correct, wrong: !item.correct }"
              >
                {{ item.name }}
                <span v-if="item.placed">{{ item.correct ? '✅' : '❌' }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div v-if="gameCompleted" class="game-result">
        <h4>🎉 Игра завершена!</h4>
        <p>Правильных ответов: {{ correctAnswers }} из {{ gameConcepts.length }}</p>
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

const selectedConcept = ref(null)

const concepts = [
  {
    id: 1,
    name: 'Дерево',
    icon: '🌳',
    volume: ['🌲 Ель', '🌳 Дуб', '🌴 Пальма', '🍁 Клён', '🌺 Сакура'],
    content: [
      'Имеет корни',
      'Имеет ствол',
      'Имеет ветви',
      'Растёт из земли',
      'Многолетнее растение'
    ]
  },
  {
    id: 2,
    name: 'Геометрическая фигура',
    icon: '📐',
    volume: ['⬜ Квадрат', '🔺 Треугольник', '⭕ Круг', '🔷 Ромб', '⬡ Шестиугольник'],
    content: [
      'Имеет границы',
      'Занимает место на плоскости',
      'Имеет площадь',
      'Может быть измерена',
      'Абстрактный математический объект'
    ]
  },
  {
    id: 3,
    name: 'Планета',
    icon: '🪐',
    volume: ['🌍 Земля', '♂️ Марс', '♃ Юпитер', '♀ Венера', '♄ Сатурн'],
    content: [
      'Вращается вокруг звезды',
      'Имеет форму шара',
      'Имеет достаточную массу',
      'Очистила свою орбиту',
      'Космическое тело'
    ]
  }
]

const conceptTypes = reactive([
  {
    name: 'Единичное',
    icon: '1️⃣',
    description: 'Относится только к одному предмету',
    examples: ['Москва', 'Александр Пушкин', 'Эйфелева башня', 'Река Волга'],
    expanded: false
  },
  {
    name: 'Общее',
    icon: '👥',
    description: 'Относится ко многим предметам',
    examples: ['Город', 'Писатель', 'Башня', 'Река', 'Ученик', 'Звезда'],
    expanded: false
  },
  {
    name: 'Пустое',
    icon: '∅',
    description: 'Не относится ни к одному реальному предмету',
    examples: ['Вечный двигатель', 'Русалка', 'Круглый квадрат', 'Дракон'],
    expanded: false
  }
])

const selectedGameItem = ref(null)

const gameConcepts = reactive([
  { id: 1, name: 'Луна', type: 'единичное', sorted: false, placed: false, correct: false },
  { id: 2, name: 'Океан', type: 'общее', sorted: false, placed: false, correct: false },
  { id: 3, name: 'Кентавр', type: 'пустое', sorted: false, placed: false, correct: false },
  { id: 4, name: 'Учебник', type: 'общее', sorted: false, placed: false, correct: false },
  { id: 5, name: 'Антарктида', type: 'единичное', sorted: false, placed: false, correct: false },
  { id: 6, name: 'Снежный человек', type: 'пустое', sorted: false, placed: false, correct: false },
  { id: 7, name: 'Цветок', type: 'общее', sorted: false, placed: false, correct: false },
  { id: 8, name: 'Байкал', type: 'единичное', sorted: false, placed: false, correct: false }
])

const gameCategories = [
  { type: 'единичное', name: '1️⃣ Единичное' },
  { type: 'общее', name: '👥 Общее' },
  { type: 'пустое', name: '∅ Пустое' }
]

const sortConcept = (item) => {
  if (!item.placed) {
    selectedGameItem.value = item
  }
}

const placeInCategory = (categoryType) => {
  if (selectedGameItem.value && !selectedGameItem.value.placed) {
    const item = selectedGameItem.value
    item.sorted = true
    item.placed = true
    item.correct = item.type === categoryType
    item.placedCategory = categoryType
    selectedGameItem.value = null
  }
}

const getSortedItems = (categoryType) => {
  return gameConcepts.filter(item => item.sorted && item.placedCategory === categoryType)
}

const gameCompleted = computed(() =>
  gameConcepts.every(item => item.placed)
)

const correctAnswers = computed(() =>
  gameConcepts.filter(item => item.correct).length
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
  margin-bottom: 20px;
}

.concept-selector {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  margin-bottom: 30px;
}

.concept-btn {
  padding: 15px 25px;
  background: white;
  border: 3px solid #ddd;
  border-radius: 12px;
  font-size: 1.1em;
  cursor: pointer;
  transition: all 0.3s ease;
}

.concept-btn:hover {
  border-color: #667eea;
  transform: translateY(-2px);
  box-shadow: 0 3px 10px rgba(102, 126, 234, 0.2);
}

.concept-btn.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-color: #667eea;
}

.concept-display {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 25px;
}

.concept-part {
  background: white;
  padding: 25px;
  border-radius: 15px;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
}

.concept-part h5 {
  color: #667eea;
  font-size: 1.3em;
  margin-bottom: 10px;
}

.definition {
  color: #666;
  font-style: italic;
  margin-bottom: 20px;
  font-size: 0.95em;
}

.volume-animation {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.volume-item {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 12px 18px;
  border-radius: 20px;
  font-size: 1.05em;
  animation: popIn 0.4s ease both;
}

@keyframes popIn {
  0% {
    opacity: 0;
    transform: scale(0);
  }
  50% {
    transform: scale(1.1);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

.content-animation {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.content-item {
  background: #f0f7ff;
  padding: 12px 15px;
  border-radius: 10px;
  border-left: 4px solid #4caf50;
  animation: slideInRight 0.4s ease both;
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(-20px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.content-item .check {
  color: #4caf50;
  font-weight: bold;
  margin-right: 8px;
}

.types-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
  margin: 20px 0;
}

.type-card {
  background: white;
  padding: 25px;
  border-radius: 15px;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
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
  gap: 12px;
  margin-bottom: 15px;
}

.type-icon {
  font-size: 2.5em;
}

.type-header h4 {
  color: #667eea;
  font-size: 1.3em;
  margin: 0;
}

.type-description {
  color: #666;
  line-height: 1.6;
  margin-bottom: 15px;
}

.type-examples {
  margin-top: 15px;
  padding-top: 15px;
  border-top: 2px solid #f0f0f0;
}

.example-item {
  background: #f8f9ff;
  padding: 10px 15px;
  border-radius: 8px;
  margin: 8px 0;
  animation: fadeInUp 0.3s ease both;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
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

.game-area {
  margin: 25px 0;
}

.concepts-to-sort {
  background: white;
  padding: 20px;
  border-radius: 15px;
  margin-bottom: 25px;
}

.concepts-to-sort h4 {
  color: #667eea;
  margin-bottom: 15px;
}

.concept-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

.concept-chip {
  padding: 12px 20px;
  background: #f5f5f5;
  border: 2px solid #ddd;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 1em;
}

.concept-chip:hover {
  background: #e8e8e8;
  border-color: #667eea;
}

.concept-chip.selected {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-color: #667eea;
}

.sort-categories {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
}

.category-box {
  background: white;
  padding: 20px;
  border-radius: 15px;
  border: 3px dashed #ddd;
  min-height: 150px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.category-box:hover {
  border-color: #667eea;
  background: #f8f9ff;
}

.category-box h5 {
  color: #667eea;
  margin-bottom: 15px;
  font-size: 1.1em;
}

.category-items {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.sorted-item {
  padding: 10px 15px;
  border-radius: 8px;
  animation: dropIn 0.4s ease;
}

@keyframes dropIn {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.sorted-item.correct {
  background: #c8e6c9;
  border-left: 4px solid #4caf50;
}

.sorted-item.wrong {
  background: #ffcdd2;
  border-left: 4px solid #f44336;
}

.game-result {
  background: white;
  padding: 25px;
  border-radius: 15px;
  text-align: center;
  margin-top: 25px;
  animation: celebrate 0.6s ease;
}

@keyframes celebrate {
  0%, 100% {
    transform: scale(1);
  }
  25% {
    transform: scale(1.05) rotate(2deg);
  }
  75% {
    transform: scale(1.05) rotate(-2deg);
  }
}

.game-result h4 {
  color: #4caf50;
  font-size: 1.5em;
  margin-bottom: 10px;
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

.expand-enter-active,
.expand-leave-active {
  transition: all 0.3s ease;
}

.expand-enter-from,
.expand-leave-to {
  opacity: 0;
  max-height: 0;
}
</style>
