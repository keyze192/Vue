<template>
  <div class="app">
    <h1>Список задач</h1>
    
    <form @submit.prevent="addTask">
      <input 
        type="text" 
        v-model="newTaskText" 
        placeholder="Что нужно сделать?"
      />
      <button type="submit">Добавить</button>
    </form>
    
    <div class="toolbar">
      <button @click="hideCompleted = !hideCompleted" class="filter-btn">
        {{ hideCompleted ? 'Показать все' : 'Скрыть выполненные' }}
      </button>
    </div>
    
    <ul>
      <li v-for="task in filteredTasks" :key="task.id">
        <input type="checkbox" v-model="task.completed" />
        
        <span :class="{ completed: task.completed }">{{ task.text }}</span>
        
        <button @click="deleteTask(task)" class="delete-btn">✗</button>
      </li>
    </ul>
    
    <div class="footer">
  <p>Активных задач: {{ activeTasksCount }}</p>
  <button 
    @click="clearCompleted" 
    :disabled="activeTasksCount === tasks.length"
    class="clear-btn"
  >
    Очистить выполненные
  </button>
</div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

let nextId = ref(4)

const newTaskText = ref('')

const tasks = ref([
  { id: 1, text: 'Купить мандарины', completed: false },
  { id: 2, text: 'Встретиться с руководителем', completed: false },
  { id: 3, text: 'Записаться на обучение', completed: true }
])

const hideCompleted = ref(false)

const filteredTasks = computed(() => {
  if (hideCompleted.value) {
    return tasks.value.filter(task => !task.completed)
  }
  return tasks.value
})

const activeTasksCount = computed(() => {
  return tasks.value.filter(task => !task.completed).length
})

const addTask = () => {
  if (newTaskText.value.trim() === '') {
    alert('Введите текст задачи')
    return
  }
  
  tasks.value.push({
    id: nextId.value++,
    text: newTaskText.value,
    completed: false
  })
  
  newTaskText.value = ''
}

const deleteTask = (taskToDelete) => {
  tasks.value = tasks.value.filter(task => task.id !== taskToDelete.id)
}

const clearCompleted = () => {
  tasks.value = tasks.value.filter(task => !task.completed)
}
</script>

<style scoped>
* {
  box-sizing: border-box;
}

.app {
  max-width: 550px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Segoe UI', Arial, sans-serif;
  background: #eee9e6;
  min-height: 100vh;
}

h1 {
  text-align: center;
  color: #695707;
  margin-bottom: 25px;
}

form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

input[type="text"] {
  flex: 1;
  padding: 12px 15px;
  border: 2px solid #ff0000;
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.3s;
}

input[type="text"]:focus {
  outline: none;
  border-color: #8f650b;
}

form button {
  padding: 12px 20px;
  background-color: #85450a;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
  transition: background-color 0.3s;
}

form button:hover {
  background-color: #ecb588;
}

.toolbar {
  margin-bottom: 20px;
  text-align: right;
}

.filter-btn {
  padding: 8px 15px;
  background-color: #d28cee;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.filter-btn:hover {
  background-color: #f300cb;
}

ul {
  list-style: none;
  padding: 0;
  margin: 0 0 20px 0;
}

li {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 15px;
  background-color: white;
  border-radius: 8px;
  margin-bottom: 8px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}

li:hover {
  transform: translateX(3px);
}

.completed {
  text-decoration: line-through;
  color: #95a5a6;
}

input[type="checkbox"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

li span {
  flex: 1;
  font-size: 16px;
}

.delete-btn {
  background-color: #e74c3c;
  color: white;
  border: none;
  border-radius: 6px;
  width: 30px;
  height: 30px;
  cursor: pointer;
  font-size: 16px;
  transition: background-color 0.3s;
}

.delete-btn:hover {
  background-color: #c0392b;
}

.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 15px;
  border-top: 1px solid #e0e0e0;
  margin-top: 10px;
}

.footer p {
  margin: 0;
  color: #7f8c8d;
  font-size: 14px;
}

.clear-btn {
  padding: 8px 15px;
  background-color: #95a5a6;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.clear-btn:hover:not(:disabled) {
  background-color: #7f8c8d;
}

.clear-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>