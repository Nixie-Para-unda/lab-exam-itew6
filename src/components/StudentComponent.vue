<template>
  <div class="student-card">
    <div class="student-header">
      <div class="student-main-info">
        <div class="student-avatar">
          <span class="avatar-text">{{ initials }}</span>
          <div class="avatar-ring"></div>
        </div>
        <div class="student-info">
          <h3 class="student-name">{{ name }}</h3>
          <div class="student-meta">
            <span class="meta-badge course-badge">
              <svg class="icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
              </svg>
              {{ course }}
            </span>
            <span class="meta-badge year-badge">
              <svg class="icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />
              </svg>
              Year {{ year }}
            </span>
          </div>
          <div class="student-contact">
            <svg class="icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z" />
            </svg>
            {{ email }}
          </div>
        </div>
      </div>
      <button 
        class="btn btn-primary" 
        @click="toggleExpanded"
        :class="{ 'btn-active': expanded }">
        <svg v-if="!expanded" class="icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
        </svg>
        <svg v-else class="icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-3.029m5.858.908a3 3 0 114.243 4.243M9.878 9.878l4.242 4.242M9.88 9.88l-3.29-3.29m7.532 7.532l3.29 3.29M3 3l3.59 3.59m0 0A9.953 9.953 0 0112 5c4.478 0 8.268 2.943 9.543 7a10.025 10.025 0 01-4.132 5.411m0 0L21 21" />
        </svg>
        {{ expanded ? 'Hide Schedule' : 'View Schedule' }}
      </button>
    </div>
    
    <transition name="expand">
      <div v-if="expanded" class="expanded-section">
        <div class="section-header">
          <svg class="section-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
          </svg>
          <h4>Weekly Schedule</h4>
          <span class="student-id-badge">Student ID: #{{ id }}</span>
        </div>
        
        <div class="schedule-grid">
          <div 
            v-for="(daySchedule, day) in schedule" 
            :key="day"
            class="day-schedule">
            <div class="day-header">
              <span class="day-name">{{ day }}</span>
              <span class="class-count">{{ daySchedule.length }} {{ daySchedule.length === 1 ? 'class' : 'classes' }}</span>
            </div>
            <div class="classes-list">
              <div 
                v-for="(classItem, index) in daySchedule" 
                :key="index"
                class="class-item"
                :style="{ '--delay': index * 0.1 + 's' }">
                <div class="class-time">
                  <svg class="time-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
                  </svg>
                  {{ classItem.time }}
                </div>
                <div class="class-details">
                  <div class="class-name">{{ classItem.subject }}</div>
                  <div class="class-room">
                    <svg class="room-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />
                    </svg>
                    {{ classItem.room }}
                  </div>
                </div>
              </div>
              <div v-if="daySchedule.length === 0" class="no-classes">
                <svg class="empty-icon" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 13V6a2 2 0 00-2-2H6a2 2 0 00-2 2v7m16 0v5a2 2 0 01-2 2H6a2 2 0 01-2-2v-5m16 0h-2.586a1 1 0 00-.707.293l-2.414 2.414a1 1 0 01-.707.293h-3.172a1 1 0 01-.707-.293l-2.414-2.414A1 1 0 006.586 13H4" />
                </svg>
                No classes
              </div>
            </div>
          </div>
        </div>
      </div>
    </transition>
  </div>
</template>

<script>
import { ref, computed } from 'vue'

export default {
  name: 'StudentComponent',
  props: {
    name: {
      type: String,
      required: true
    },
    course: {
      type: String,
      required: true
    },
    year: {
      type: String,
      required: true
    },
    email: {
      type: String,
      default: ''
    },
    id: {
      type: Number,
      required: true
    }
  },
  setup(props) {
    const expanded = ref(false)

    const initials = computed(() => {
      return props.name
        .split(' ')
        .map(n => n[0])
        .join('')
        .toUpperCase()
        .slice(0, 2)
    })

    // Generate a realistic weekly schedule based on the course
    const schedule = computed(() => {
      const subjects = getSubjectsForCourse(props.course)
      const rooms = ['Room 101', 'Room 205', 'Lab 3A', 'Room 302', 'Auditorium', 'Lab 1B']
      const times = [
        '8:00 AM - 9:30 AM',
        '9:45 AM - 11:15 AM',
        '11:30 AM - 1:00 PM',
        '2:00 PM - 3:30 PM',
        '3:45 PM - 5:15 PM'
      ]

      const weekSchedule = {
        Monday: [],
        Tuesday: [],
        Wednesday: [],
        Thursday: [],
        Friday: []
      }

      // Distribute subjects across the week (3-4 classes per day)
      const days = Object.keys(weekSchedule)
      let subjectIndex = 0
      
      days.forEach((day, dayIndex) => {
        const classesPerDay = dayIndex === 2 ? 2 : 3 // Wednesday has fewer classes
        
        for (let i = 0; i < classesPerDay && subjectIndex < subjects.length; i++) {
          weekSchedule[day].push({
            subject: subjects[subjectIndex],
            time: times[i],
            room: rooms[(subjectIndex + dayIndex) % rooms.length]
          })
          subjectIndex++
        }
        
        // Reset if we run out of subjects
        if (subjectIndex >= subjects.length) {
          subjectIndex = 0
        }
      })

      return weekSchedule
    })

    const getSubjectsForCourse = (course) => {
      const courseSubjects = {
        'Computer Science': [
          'Data Structures & Algorithms',
          'Database Management',
          'Web Development',
          'Software Engineering',
          'Operating Systems',
          'Computer Networks',
          'Artificial Intelligence'
        ],
        'Information Technology': [
          'IT Fundamentals',
          'Network Administration',
          'Cybersecurity',
          'Cloud Computing',
          'IT Project Management',
          'Systems Analysis',
          'Mobile App Development'
        ],
        'Business Administration': [
          'Principles of Management',
          'Marketing Management',
          'Financial Accounting',
          'Business Statistics',
          'Organizational Behavior',
          'Strategic Management',
          'Business Ethics'
        ],
        'Engineering': [
          'Engineering Mathematics',
          'Physics for Engineers',
          'Engineering Drawing',
          'Materials Science',
          'Thermodynamics',
          'Electrical Circuits',
          'Engineering Design'
        ],
        'Psychology': [
          'Introduction to Psychology',
          'Cognitive Psychology',
          'Social Psychology',
          'Developmental Psychology',
          'Research Methods',
          'Abnormal Psychology',
          'Counseling Psychology'
        ],
        'Nursing': [
          'Fundamentals of Nursing',
          'Anatomy & Physiology',
          'Medical-Surgical Nursing',
          'Pharmacology',
          'Community Health Nursing',
          'Psychiatric Nursing',
          'Pediatric Nursing'
        ]
      }

      return courseSubjects[course] || [
        'Subject 1',
        'Subject 2',
        'Subject 3',
        'Subject 4',
        'Subject 5'
      ]
    }

    const toggleExpanded = () => {
      expanded.value = !expanded.value
    }

    return {
      expanded,
      initials,
      schedule,
      toggleExpanded
    }
  }
}
</script>

<style scoped>
.student-card {
  background: var(--card-bg);
  border-radius: var(--radius-xl);
  padding: 2rem;
  margin-bottom: 1.5rem;
  box-shadow: var(--shadow);
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  position: relative;
  overflow: hidden;
  border: 1px solid rgba(99, 102, 241, 0.1);
}

.student-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 4px;
  height: 100%;
  background: linear-gradient(180deg, var(--primary) 0%, var(--secondary) 100%);
  transform: scaleY(0);
  transition: transform 0.3s ease;
}

.student-card:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow-hover);
  border-color: rgba(99, 102, 241, 0.3);
}

.student-card:hover::before {
  transform: scaleY(1);
}

.student-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 2rem;
  margin-bottom: 1rem;
}

.student-main-info {
  display: flex;
  gap: 1.5rem;
  flex: 1;
  align-items: flex-start;
}

.student-avatar {
  position: relative;
  width: 80px;
  height: 80px;
  flex-shrink: 0;
}

.avatar-text {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.75rem;
  font-weight: 700;
  color: white;
  z-index: 1;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.avatar-ring {
  position: absolute;
  inset: -4px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary-light) 0%, var(--secondary) 100%);
  opacity: 0.3;
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
    opacity: 0.3;
  }
  50% {
    transform: scale(1.1);
    opacity: 0.5;
  }
}

.student-info {
  flex: 1;
}

.student-name {
  font-family: 'Playfair Display', serif;
  font-size: 1.75rem;
  font-weight: 700;
  color: var(--text-dark);
  margin-bottom: 0.75rem;
  line-height: 1.2;
}

.student-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-bottom: 0.75rem;
}

.meta-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  border-radius: var(--radius);
  font-size: 0.9rem;
  font-weight: 600;
  transition: all 0.2s ease;
}

.course-badge {
  background: rgba(99, 102, 241, 0.1);
  color: var(--primary-dark);
  border: 1px solid rgba(99, 102, 241, 0.2);
}

.year-badge {
  background: rgba(236, 72, 153, 0.1);
  color: var(--secondary);
  border: 1px solid rgba(236, 72, 153, 0.2);
}

.student-contact {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: var(--text-light);
  font-size: 0.95rem;
}

.icon {
  width: 18px;
  height: 18px;
  stroke-width: 2;
}

.btn {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.875rem 1.75rem;
  border: none;
  border-radius: var(--radius-lg);
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: 'DM Sans', sans-serif;
  white-space: nowrap;
}

.btn-primary {
  background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
  color: white;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(99, 102, 241, 0.4);
}

.btn-primary.btn-active {
  background: linear-gradient(135deg, var(--secondary) 0%, var(--primary-dark) 100%);
}

.btn-primary:active {
  transform: translateY(0);
}

/* Expanded Section */
.expanded-section {
  margin-top: 2rem;
  padding-top: 2rem;
  border-top: 2px solid rgba(99, 102, 241, 0.1);
}

.section-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid rgba(99, 102, 241, 0.1);
}

.section-icon {
  width: 28px;
  height: 28px;
  color: var(--primary);
  stroke-width: 2;
}

.section-header h4 {
  font-family: 'Playfair Display', serif;
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--text-dark);
  flex: 1;
}

.student-id-badge {
  padding: 0.5rem 1.25rem;
  border-radius: var(--radius-lg);
  font-size: 0.85rem;
  font-weight: 600;
  background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
  color: white;
  box-shadow: 0 2px 8px rgba(99, 102, 241, 0.3);
}

.schedule-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
}

.day-schedule {
  background: linear-gradient(135deg, rgba(99, 102, 241, 0.03) 0%, rgba(236, 72, 153, 0.03) 100%);
  border-radius: var(--radius-lg);
  padding: 1.25rem;
  border: 1px solid rgba(99, 102, 241, 0.1);
  transition: all 0.3s ease;
}

.day-schedule:hover {
  border-color: rgba(99, 102, 241, 0.3);
  box-shadow: var(--shadow);
  transform: translateY(-2px);
}

.day-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.75rem;
  border-bottom: 2px solid rgba(99, 102, 241, 0.2);
}

.day-name {
  font-weight: 700;
  font-size: 1.1rem;
  color: var(--primary-dark);
  font-family: 'Playfair Display', serif;
}

.class-count {
  font-size: 0.85rem;
  color: var(--text-light);
  font-weight: 600;
}

.classes-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.class-item {
  background: white;
  border-radius: var(--radius);
  padding: 1rem;
  border-left: 3px solid var(--primary);
  box-shadow: var(--shadow-sm);
  transition: all 0.2s ease;
  animation: slideIn 0.4s ease-out backwards;
  animation-delay: var(--delay);
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateX(-20px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.class-item:hover {
  transform: translateX(4px);
  box-shadow: var(--shadow);
  border-left-color: var(--secondary);
}

.class-time {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.85rem;
  color: var(--text-light);
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.time-icon {
  width: 16px;
  height: 16px;
  color: var(--primary);
}

.class-details {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.class-name {
  font-weight: 600;
  color: var(--text-dark);
  font-size: 0.95rem;
}

.class-room {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.85rem;
  color: var(--text-medium);
}

.room-icon {
  width: 14px;
  height: 14px;
  color: var(--accent);
}

.no-classes {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 2rem 1rem;
  color: var(--text-light);
  font-style: italic;
  gap: 0.5rem;
}

.empty-icon {
  width: 32px;
  height: 32px;
  opacity: 0.5;
}

/* Expand Transition */
.expand-enter-active,
.expand-leave-active {
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  transform-origin: top;
}

.expand-enter-from,
.expand-leave-to {
  opacity: 0;
  transform: scaleY(0.8);
  max-height: 0;
}

.expand-enter-to,
.expand-leave-from {
  opacity: 1;
  transform: scaleY(1);
  max-height: 2000px;
}

@media (max-width: 768px) {
  .student-header {
    flex-direction: column;
  }

  .btn {
    width: 100%;
    justify-content: center;
  }

  .student-main-info {
    flex-direction: column;
    align-items: center;
    text-align: center;
  }

  .student-meta {
    justify-content: center;
  }

  .student-contact {
    justify-content: center;
  }

  .schedule-grid {
    grid-template-columns: 1fr;
  }
}
</style>