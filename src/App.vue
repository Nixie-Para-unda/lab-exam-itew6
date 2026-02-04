<template>
  <div id="app">
    <HeaderComponent 
      :title="appTitle"
      :current-page="currentRoute"
    />
    
    <main class="container">
      <router-view 
        :students="students"
        :loading="loading"
        :error="error"
      />
    </main>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import HeaderComponent from './components/HeaderComponent.vue'

export default {
  name: 'App',
  components: {
    HeaderComponent
  },
  setup() {
    const route = useRoute()
    const appTitle = ref('EduHub')
    const students = ref([])
    const loading = ref(true)
    const error = ref(null)

    const currentRoute = computed(() => {
      return route.name || 'home'
    })

    const fetchStudents = async () => {
      loading.value = true
      error.value = null

      try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users')
        
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`)
        }
        
        const users = await response.json()

        const courses = [
          'Computer Science',
          'Information Technology',
          'Business Administration',
          'Engineering',
          'Psychology',
          'Nursing'
        ] 

        students.value = users.map((user, index) => ({
          id: user.id,
          name: user.name,
          email: user.email,
          course: courses[index % courses.length],
          year: String((index % 4) + 1)
        }))

        await new Promise(resolve => setTimeout(resolve, 800))

      } catch (err) {
        error.value = `Failed to load students: ${err.message}. Please check your internet connection and try again.`
        console.error('Error fetching students:', err)
      } finally {
        loading.value = false
      }
    }

    onMounted(() => {
      fetchStudents()
    })

    return {
      appTitle,
      students,
      loading,
      error,
      currentRoute
    }
  }
}
</script>

<style scoped>
#app {
  min-height: 100vh;
  animation: fadeIn 0.6s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 3rem 2rem;
}
</style>