<!-- resources/js/App.vue -->
<script setup>
import { ref, computed, watch } from 'vue'
import TaskItem from './components/TaskItem.vue'   // Components

// ---------- ref() / Reactive Data ----------
const title = ref('')
const priority = ref('Medium')
const hours = ref(1)
const error = ref('')            // used for Form Validation
const showStats = ref(true)      // used for v-show
const message = ref('')          // updated by the watcher
const tasks = ref(loadTasks())   // Array of Objects
let nextId = Math.max(0, ...tasks.value.map(t => t.id)) + 1

// ---------- Load saved tasks ----------
function loadTasks() {
  try {
    return JSON.parse(localStorage.getItem('tasks')) || []
  } catch {
    return []
  }
}

// ---------- computed() / Reactive Calculations ----------
const totalTasks = computed(() => tasks.value.length)
const doneTasks = computed(() => tasks.value.filter(t => t.done).length)
const totalHours = computed(() => tasks.value.reduce((sum, t) => sum + t.hours, 0))
const progress = computed(() =>
  totalTasks.value ? Math.round((doneTasks.value / totalTasks.value) * 100) : 0
)

const remainingHours = computed(() =>
  tasks.value.filter(t => !t.done).reduce((sum, t) => sum + t.hours, 0)
)

// ---------- Filter ----------
const filter = ref('All')
const search = ref('')
const visibleTasks = computed(() =>
  tasks.value.filter(t =>
    (filter.value === 'All' || (filter.value === 'Done' ? t.done : !t.done)) &&
    t.title.toLowerCase().includes(search.value.trim().toLowerCase())
  )
)

// ---------- Watcher ----------
watch(progress, (newVal) => {
  message.value = newVal === 100 ? '🎉 All tasks completed!' : ''
}, { immediate: true })

// Save tasks every time the list changes
watch(tasks, (list) => {
  localStorage.setItem('tasks', JSON.stringify(list))
}, { deep: true })

// ---------- Event Methods / Event Handling ----------
function addTask() {
  // Form Validation
  if (title.value.trim() === '') {
    error.value = 'Task title is required.'
    return
  }
  if (hours.value <= 0) {
    error.value = 'Hours must be greater than 0.'
    return
  }
  error.value = ''
  tasks.value.push({
    id: nextId++,
    title: title.value.trim(),
    priority: priority.value,
    hours: Number(hours.value),
    done: false,
  })
  title.value = ''
  hours.value = 1
}

function toggleTask(id) {
  const t = tasks.value.find(t => t.id === id)
  if (t) t.done = !t.done
}

function deleteTask(id) {
  if (!confirm('Delete this task?')) return
  tasks.value = tasks.value.filter(t => t.id !== id)
}

function clearCompleted() {
  if (!confirm('Remove all completed tasks?')) return
  tasks.value = tasks.value.filter(t => !t.done)
}
</script>

<template>
  <main class="page">
    <header class="top">
      <h1>Student Task Manager</h1>
      <p>Plan your study hours and check off each task.</p>
    </header>

    <!-- 1. DATA ENTRY FORM (v-model, @submit, validation) -->
    <form class="panel form" novalidate @submit.prevent="addTask">
      <label class="field wide">
        <span>Task title</span>
        <input v-model="title" type="text" placeholder="e.g. Review for Web Dev quiz" />
      </label>
      <label class="field">
        <span>Priority</span>
        <select v-model="priority">
          <option>Low</option>
          <option>Medium</option>
          <option>High</option>
        </select>
      </label>
      <label class="field">
        <span>Hours</span>
        <input v-model.number="hours" type="number" min="1" />
      </label>
      <button class="add" type="submit">Add task</button>

      <!-- Form Validation message (v-if) + Dynamic Style Binding -->
      <p v-if="error" class="error" role="alert" :style="{ fontWeight: 'bold' }">{{ error }}</p>
    </form>

    <!-- 7. COMPUTED RESULTS (v-show toggled with @click) -->
    <div class="section-head">
      <h2>Summary</h2>
      <button type="button" class="link" :aria-expanded="showStats" @click="showStats = !showStats">
        {{ showStats ? 'Hide' : 'Show' }} summary
      </button>
    </div>
    <section v-show="showStats" class="summary">
      <div class="headline">
        <strong>{{ remainingHours }}</strong>
        <span>{{ remainingHours === 1 ? 'hour' : 'hours' }} left to study</span>
      </div>
      <dl>
        <div><dt>Total tasks</dt><dd>{{ totalTasks }}</dd></div>
        <div><dt>Completed</dt><dd>{{ doneTasks }}</dd></div>
        <div><dt>Total hours</dt><dd>{{ totalHours }}</dd></div>
      </dl>
      <div class="progress">
        <div class="bar" role="progressbar" aria-label="Tasks completed" :aria-valuenow="progress" aria-valuemin="0" aria-valuemax="100">
          <!-- Dynamic Style Binding -->
          <div class="fill" :style="{ width: progress + '%' }"></div>
        </div>
        <span>{{ progress }}%</span>
      </div>
      <p v-if="message" class="message">{{ message }}</p>
    </section>

    <button v-if="doneTasks" type="button" class="clear" @click="clearCompleted">Clear completed</button>

    <!-- 2/4/5. DATA DISPLAY + CONDITIONAL + LIST RENDERING -->
    <div class="section-head">
      <h2>Task list</h2>
      <div class="filters">
        <button v-for="f in ['All', 'Pending', 'Done']" :key="f" type="button"
          :class="{ active: filter === f }" :aria-pressed="filter === f" @click="filter = f">{{ f }}</button>
      </div>
    </div>
    <input v-if="tasks.length" v-model="search" class="search" type="search"
      placeholder="Search tasks" aria-label="Search tasks" />
    <p v-if="tasks.length === 0" class="empty">No tasks yet. Add your first one using the form above.</p>
    <p v-else-if="visibleTasks.length === 0" class="empty">No matching tasks.</p>
    <ul v-else class="list">
      <TaskItem
        v-for="task in visibleTasks"
        :key="task.id"
        :task="task"
        @toggle="toggleTask"
        @remove="deleteTask"
      />
    </ul>
  </main>
</template>

<style>
:root { --ink: #1b2340; --muted: #5a6385; --bg: #eef1f8; --surface: #fff; --line: #d5daea;
        --blue: #3443c7; --blue-dark: #27339c; --mint: #7ee2b8; --red: #c4314b; }
* { box-sizing: border-box; }
body { margin: 0; background: var(--bg); color: var(--ink); line-height: 1.5;
       font-family: 'Segoe UI Variable Text', 'Segoe UI', system-ui, sans-serif; }
.page { max-width: 720px; margin: 0 auto; padding: 48px 16px 64px; }
.top { margin-bottom: 24px; }
h1 { margin: 0; font-size: clamp(28px, 6vw, 40px); line-height: 1.15; letter-spacing: -.02em;
     font-family: 'Segoe UI Variable Display', 'Segoe UI', system-ui, sans-serif; }
.top p { margin: 6px 0 0; color: var(--muted); }
h2 { margin: 0; font-size: 20px; }
input, select, button { font: inherit; }
button { cursor: pointer; border: 0; border-radius: 8px; }
:focus-visible { outline: 3px solid #f0a82e; outline-offset: 2px; }
.panel { background: var(--surface); border: 1px solid var(--line); border-radius: 14px; padding: 20px; }
.form { display: grid; grid-template-columns: minmax(0, 1fr) 130px 90px auto; gap: 12px; align-items: end; }
.field { display: grid; gap: 4px; font-size: 14px; font-weight: 600; }
.field input, .field select { width: 100%; height: 44px; padding: 0 12px; border: 1px solid #aab2cf;
        border-radius: 8px; background: #fff; color: var(--ink); font-size: 16px; font-weight: 400; }
.add { height: 44px; padding: 0 20px; background: var(--blue); color: #fff; font-weight: 600; }
.add:hover { background: var(--blue-dark); }
.error { grid-column: 1 / -1; margin: 0; color: var(--red); font-size: 14px; }
.section-head { display: flex; justify-content: space-between; align-items: center; margin: 32px 0 12px; }
.link { background: none; color: var(--blue); padding: 4px; text-decoration: underline; }
.summary { background: var(--ink); color: #fff; border-radius: 20px; padding: 24px; }
.headline { display: flex; align-items: baseline; gap: 12px; flex-wrap: wrap; }
.headline strong { font-size: 64px; line-height: 1; color: var(--mint); font-variant-numeric: tabular-nums; }
.headline span { font-size: 18px; }
.summary dl { display: flex; gap: 32px; flex-wrap: wrap; margin: 20px 0; }
.summary dt { font-size: 14px; color: #bfc6e6; }
.summary dd { margin: 0; font-size: 22px; font-weight: 700; }
.progress { display: flex; align-items: center; gap: 12px; }
.bar { flex: 1; height: 10px; border-radius: 99px; background: #384264; overflow: hidden; }
.fill { height: 100%; background: var(--mint); transition: width .3s; }
.message { margin: 14px 0 0; color: var(--mint); font-weight: 600; }
.empty { margin: 0; padding: 32px 16px; text-align: center; color: var(--muted);
         border: 2px dashed #bcc4de; border-radius: 14px; }
.filters { display: flex; gap: 6px; }
.filters button { padding: 6px 12px; background: #fff; border: 1px solid var(--line); color: var(--ink); }
.filters button.active { background: var(--blue); border-color: var(--blue); color: #fff; }
.search { width: 100%; height: 44px; padding: 0 12px; margin-bottom: 12px; border: 1px solid #aab2cf; border-radius: 8px; }
.clear { margin-top: 12px; padding: 8px 14px; background: #fff; color: var(--red); border: 1px solid var(--red); }
.list { list-style: none; margin: 0; padding: 0; display: grid; gap: 10px; }
@media (max-width: 600px) {
  .page { padding-top: 24px; }
  .form { grid-template-columns: 1fr 1fr; }
  .wide, .add { grid-column: 1 / -1; }
}
@media (prefers-reduced-motion: reduce) { .fill { transition: none; } }
</style>
