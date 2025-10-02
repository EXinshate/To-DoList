<script setup>
import { ref } from 'vue'

// 使用 ref 创建响应式数据
const todos = ref([
  { id: 1, text: '学习 Vue 3', completed: false },
  { id: 2, text: '做一个项目', completed: true },
  { id: 3, text: '早点睡觉', completed: false }
])
const newTodo = ref('')

let nextId = 4

function addTodo() {
  if (newTodo.value.trim() !== '') {
    todos.value.push({
      id: nextId++,
      text: newTodo.value,
      completed: false
    })
    newTodo.value = ''
  }
}

function removeTodo(id) {
  todos.value = todos.value.filter(todo => todo.id !== id)
}

function toggleComplete(todo) {
  todo.completed = !todo.completed
}
</script>

<template>
  <main class="app">
    <h1>我的待办事项列表</h1>

    <div class="input-container">
      <input
        type="text"
        v-model="newTodo"
        placeholder="添加一个新的任务..."
        @keyup.enter="addTodo"
      />
      <button @click="addTodo">添加</button>
    </div>

    <ul>
      <li v-for="todo in todos" :key="todo.id" :class="{ completed: todo.completed }">
        <span @click="toggleComplete(todo)">{{ todo.text }}</span>
        <button @click="removeTodo(todo.id)" class="remove-btn">删除</button>
      </li>
    </ul>
  </main>
</template>

<style scoped>
.app {
  max-width: 600px;
  margin: 50px auto;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  font-family: sans-serif;
  background-color: #f9f9f9;
}

h1 {
  text-align: center;
  color: #2c3e50;
}

.input-container {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

input[type="text"] {
  flex-grow: 1;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

button {
  padding: 10px 15px;
  border: none;
  background-color: #42b983;
  color: white;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #36a374;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  border-bottom: 1px solid #eee;
}

li:last-child {
  border-bottom: none;
}

li span {
  cursor: pointer;
}

li.completed span {
  text-decoration: line-through;
  color: #999;
}

.remove-btn {
  background-color: #e74c3c;
}

.remove-btn:hover {
  background-color: #c0392b;
}
</style>
