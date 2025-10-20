<template>
  <div id="app">
    <h1>To-Do List App</h1>
    <div class="input-area">
      <input 
      type="text"
      v-model="newTodo"
      @keyup.enter="addTodo"
      placeholer="Ketik Tugas Baru..."
      />

      <button @click="addTodo">Tambah Tugas</button>
    </div>

    <ul class="todo-list">
      <li v-for="todo in todos" :key="todo.id">

        <input type="checkbox" v-model="todo.done" />

        <span :class="{done: todo.done}">
          {{ todo.text }}
        </span>

        <button @click="removeTodo(todo)">❌</button>

      </li>
    </ul>
  </div>
</template>

<script setup>
  import { ref } from 'vue';

  // 1. Data daftar tugas yang sudah ada
  const todos =ref([
    {id: 1, text: 'Pelajari Data Reaktif (ref)', done: true},
    {id: 2, text: 'Buat Komponen input', done: false},
    {id: 3, text: 'Integrasikan Penghapusan Tugas', done: false}
  ]);

  // 2. Data input untuk tugas baru
  const newTodo = ref('');

  // 3. Fungsi untuk menambahkan tugas baru
  function addTodo() {

    // Cek apakah input tidak kosong
    if (newTodo.value.trim() === '') return;

    // menambahkan objek baru ke array todos
    todos.value.push({
      id: Date.now(),
      text:newTodo.value.trim(),
      done: false
    });

    // Mengosongkan input setelah ditambahkan
    newTodo.value = '';
  }

  // 4. Fungsi untuk menghapus tugas
  function removeTodo(todo) {
    // filter array, hanya pertahankan item yang id nya tidak sama dengan item yang dihapus
    todos.value = todos.value.filter((t) => t.id !== todo.id)
  }
</script>

<style scoped>
  #app {
    font-family: Arial, Helvetica, sans-serif;
    padding: 20px;
    max-width: 600px;
    margin: 0 auto;
    background-color: #f8f8f8;
    border-radius: 8px;
  }

  .input-area {
    margin-bottom: 20px;
    display: flex;
    gap: 10px;
  }

  .input-area input {
    padding: 10px;
    flex-grow: 1;
    border: 1px solid #ccc;
    border-radius: 4px;
  }

  .input-area button {
    padding: 10px 15px;
    background-color: #4CAF50;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
  }

  .todo-list {
    list-style: none;
    padding: 0;
  }

  .todo-list li {
    display: flex;
    align-items: center;
    padding: 10px;
    background-color: white;
    margin-bottom: 8px;
    border-radius: 4px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
  }

  .todo-list li span {
    flex-grow: 1;
    margin-left: 10px;
  }

  .done {
    text-decoration: line-through;
    color: #a0a0a0;
  }

  .todo-list button {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 16px;
    color: #d9534f;
  }
</style>
