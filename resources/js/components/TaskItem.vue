<!-- resources/js/components/TaskItem.vue -->
<script setup>
defineProps({ task: Object })
defineEmits(['toggle', 'remove'])
</script>

<template>
  <!-- Dynamic Class Binding: class changes based on data -->
  <li class="item" :class="[task.priority.toLowerCase(), { done: task.done }]">
    <div class="info">
      <b>{{ task.title }}</b>
      <div class="meta">
        <span class="tag">{{ task.priority }} priority</span>
        <span>{{ task.hours }} {{ task.hours === 1 ? 'hour' : 'hours' }}</span>
      </div>
    </div>
    <div class="actions">
      <button type="button" class="toggle" @click="$emit('toggle', task.id)">
        {{ task.done ? 'Undo' : 'Done' }}
      </button>
      <button type="button" class="del" @click="$emit('remove', task.id)">Delete</button>
    </div>
  </li>
</template>

<style scoped>
.item { --tone: #8a5a00; --wash: #fdf0d2; display: flex; justify-content: space-between; align-items: center;
        gap: 12px; flex-wrap: wrap; padding: 14px 16px; background: #fff; border: 1px solid #d5daea;
        border-left: 6px solid var(--tone); border-radius: 10px; }
.item.high { --tone: #c4314b; --wash: #fde5e9; }
.item.low { --tone: #1f7a5c; --wash: #def4eb; }
.info { flex: 1; min-width: 180px; overflow-wrap: anywhere; }
.meta { display: flex; gap: 10px; align-items: center; flex-wrap: wrap; margin-top: 4px; font-size: 14px; color: #5a6385; }
.tag { padding: 1px 10px; border-radius: 99px; background: var(--wash); color: var(--tone); font-weight: 600; }
.done { background: #f6f7fb; }
.done b { text-decoration: line-through; color: #5a6385; }
.actions { display: flex; gap: 8px; }
button { padding: 7px 14px; border-radius: 8px; font: inherit; font-size: 14px; font-weight: 600; cursor: pointer; }
.toggle { border: 1px solid #3443c7; background: #3443c7; color: #fff; }
.done .toggle { background: #fff; color: #3443c7; }
.del { border: 1px solid #d5daea; background: #fff; color: #c4314b; }
.del:hover { border-color: #c4314b; }
</style>
