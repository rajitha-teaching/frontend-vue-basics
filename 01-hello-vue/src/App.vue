<script setup>
import { ref, onMounted } from "vue";

const todos = ref([]);
const loading = ref(true);

onMounted(async () => {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/todos?_limit=10"
    );
    todos.value = await response.json();
  } catch (error) {
    console.error("Error fetching todos:", error);
  } finally {
    loading.value = false;
  }
});
</script>

<template>
  <main>
    <h1>My To-Do App</h1>

    <div v-if="loading">Loading...</div>

    <ul v-else>
      <li v-for="todo in todos" :key="todo.id">
        {{ todo.title }}
        <span :class="todo.completed ? 'done' : 'pending'">
          {{ todo.completed ? "(Completed)" : "(Pending)" }}
        </span>
      </li>
    </ul>
  </main>
</template>

<style scoped>
/* 'scoped' means these styles ONLY apply to this component */
main {
  font-family: Arial, sans-serif;
  max-width: 600px;
  margin: 2em auto;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  padding: 0.5em;
  border-bottom: 1px solid #ccc;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.done {
  color: green;
  font-weight: bold;
}

.pending {
  color: orange;
}
</style>
