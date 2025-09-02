<template>
  <div class="min-h-screen bg-gray-50 text-gray-900">
    <div class="max-w-xl mx-auto p-6">
      <h1 class="text-2xl font-semibold mb-4">Tareas</h1>

      <form @submit.prevent="createTask" class="flex gap-2 mb-6">
        <input v-model="newTitle" type="text" placeholder="Nueva tarea" class="flex-1 px-3 py-2 border rounded focus:outline-none focus:ring" />
        <button type="submit" @click.prevent="createTask" class="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">Crear</button>
      </form>

      <div v-if="loading" class="text-sm text-gray-500">Cargando...</div>
      <ul v-else class="space-y-2">
        <li v-for="task in tasks" :key="task.id" class="p-3 bg-white rounded border">
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-3">
              <input type="checkbox" :checked="task.completed" @change="completeTask(task.id)" :disabled="task.completed" />
              <template v-if="editId === task.id">
                <input v-model="editTitle" @keyup.enter="saveEdit(task.id)" @keyup.esc="cancelEdit" class="px-2 py-1 border rounded" />
                <button @click="saveEdit(task.id)" class="px-2 py-1 text-sm bg-green-600 text-white rounded">Guardar</button>
                <button @click="cancelEdit" class="px-2 py-1 text-sm bg-gray-200 rounded">Cancelar</button>
              </template>
              <template v-else>
                <span :class="{ 'line-through text-gray-400': task.completed }">{{ task.title }}</span>
              </template>
            </div>
            <div class="flex items-center gap-2">
              <span class="text-xs text-gray-400">{{ formatDate(task.createdAt) }}</span>
              <button @click="startEdit(task)" class="px-2 py-1 text-sm bg-yellow-500 text-white rounded">Editar</button>
              <button @click="deleteTask(task.id)" class="px-2 py-1 text-sm bg-red-600 text-white rounded">Eliminar</button>
            </div>
          </div>
        </li>
      </ul>
    </div>
  </div>
  
</template>

<script setup>
import axios from 'axios'
import { onMounted, ref } from 'vue'

const API_BASE = import.meta.env.VITE_API_BASE || 'http://localhost:3000'
const tasks = ref([])
const loading = ref(false)
const newTitle = ref('')
const editId = ref(null)
const editTitle = ref('')

const loadTasks = async () => {
  loading.value = true
  try {
    const { data } = await axios.get(`${API_BASE}/tasks`)
    tasks.value = data
  } finally {
    loading.value = false
  }
}

const createTask = async () => {
  const title = newTitle.value.trim()
  if (!title) return
  await axios.post(`${API_BASE}/tasks`, { title })
  newTitle.value = ''
  await loadTasks()
}

const completeTask = async (id) => {
  await axios.put(`${API_BASE}/tasks/${id}/complete`)
  await loadTasks()
}

const startEdit = (task) => {
  editId.value = task.id
  editTitle.value = task.title
}

const cancelEdit = () => {
  editId.value = null
  editTitle.value = ''
}

const saveEdit = async (id) => {
  const title = editTitle.value.trim()
  if (!title) return
  await axios.put(`${API_BASE}/tasks/${id}`, { title })
  cancelEdit()
  await loadTasks()
}

const deleteTask = async (id) => {
  await axios.delete(`${API_BASE}/tasks/${id}`)
  await loadTasks()
}

const formatDate = (iso) => new Date(iso).toLocaleString()

onMounted(loadTasks)
</script>

<style scoped>
</style>


