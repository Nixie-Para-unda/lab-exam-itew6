<template>
  <div>
    <div class="hero">
      <h1 class="hero-title">Student Information<br/>Management System</h1>
      <p class="hero-description">
        Welcome to our comprehensive student management platform. 
        Track, manage, and organize student information efficiently.
      </p>
      <div class="hero-buttons">
        <router-link to="/students" class="btn btn-primary hero-btn">
          View All Students
        </router-link>
      </div>
    </div>

    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-number">{{ totalStudents }}</div>
        <div class="stat-label">Total Students</div>
      </div>
      <div class="stat-card">
        <div class="stat-number">{{ totalCourses }}</div>
        <div class="stat-label">Active Courses</div>
      </div>
      <div class="stat-card">
        <div class="stat-number">{{ averageYear }}</div>
        <div class="stat-label">Average Year Level</div>
      </div>
    </div>
  </div>
</template>

<script>
import { computed } from 'vue'

export default {
  name: 'HomePage',
  props: {
    students: {
      type: Array,
      default: () => []
    }
  },
  setup(props) {
    const totalStudents = computed(() => {
      return props.students.length
    })

    const totalCourses = computed(() => {
      return new Set(props.students.map(s => s.course)).size
    })

    const averageYear = computed(() => {
      if (!props.students.length) return 0
      const years = props.students.map(s => parseInt(s.year))
      return Math.round(years.reduce((a, b) => a + b, 0) / years.length)
    })

    return {
      totalStudents,
      totalCourses,
      averageYear
    }
  }
}
</script>

<style scoped>
.hero {
  text-align: center;
  padding: 4rem 2rem;
}

.hero-title {
  font-family: 'Playfair Display', serif;
  font-size: 4.5rem;
  font-weight: 900;
  color: white;
  margin-bottom: 1.5rem;
  line-height: 1.1;
  animation: slideUp 0.6s ease-out;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero-description {
  font-size: 1.4rem;
  color: rgba(255, 255, 255, 0.9);
  margin-bottom: 2.5rem;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
  animation: slideUp 0.6s ease-out 0.1s backwards;
}

.hero-buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
  animation: slideUp 0.6s ease-out 0.2s backwards;
}

.hero-btn {
  padding: 1rem 2.5rem;
  font-size: 1.1rem;
  text-decoration: none;
  display: inline-block;
}

.btn {
  padding: 0.75rem 2rem;
  border: none;
  border-radius: 50px;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: 'DM Sans', sans-serif;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-bottom: 3rem;
}

.stat-card {
  background: white;
  border-radius: 20px;
  padding: 2rem;
  text-align: center;
  box-shadow: var(--shadow);
  transition: all 0.3s ease;
  animation: cardFadeIn 0.5s ease-out backwards;
}

@keyframes cardFadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.stat-card:nth-child(1) { animation-delay: 0.1s; }
.stat-card:nth-child(2) { animation-delay: 0.2s; }
.stat-card:nth-child(3) { animation-delay: 0.3s; }

.stat-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--shadow-hover);
}

.stat-number {
  font-family: 'Playfair Display', serif;
  font-size: 3rem;
  font-weight: 900;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 0.5rem;
}

.stat-label {
  font-size: 1.1rem;
  color: var(--text-light);
  font-weight: 500;
}

@media (max-width: 768px) {
  .hero-title {
    font-size: 3rem;
  }

  .hero-buttons {
    flex-direction: column;
    align-items: stretch;
  }
}
</style>