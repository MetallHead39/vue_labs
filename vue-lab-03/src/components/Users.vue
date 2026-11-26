<script setup lang="ts">
import { computed, ref } from 'vue'
import { mockUsers } from '@/data/mockUsers'
import type { AgeFilter, GenderFilter, SortOption, User } from '@/types/user'

const users = ref<User[]>(mockUsers)

const genderFilter = ref<GenderFilter>('all')
const ageFilter = ref<AgeFilter>('all')
const sortBy = ref<SortOption>('none')

const expandedUserIds = ref<number[]>([])

const toggleDetails = (userId: number): void => {
  const index = expandedUserIds.value.indexOf(userId)
  if (index > -1) {
    expandedUserIds.value.splice(index, 1)
  } else {
    expandedUserIds.value.push(userId)
  }
}

const isDetailsVisible = (userId: number): boolean => {
  return expandedUserIds.value.includes(userId)
}

const resetFilters = (): void => {
  genderFilter.value = 'all'
  ageFilter.value = 'all'
  sortBy.value = 'none'
}

const getAgeCategoryClass = (age: number): Record<string, boolean> => {
  return {
    minor: age < 18,
    young: age >= 18 && age <= 30,
    adult: age >= 31 && age <= 50,
    senior: age > 50,
  }
}

const getAgeCategoryLabel = (age: number): string => {
  if (age < 18) return 'Minor (<18)'
  if (age <= 30) return 'Young (18–30)'
  if (age <= 50) return 'Adult (31–50)'
  return 'Senior (50+)'
}

const filteredAndSortedUsers = computed<User[]>(() => {
  let result = [...users.value]

  // Фільтр за статтю
  if (genderFilter.value !== 'all') {
    result = result.filter((user) => user.gender === genderFilter.value)
  }

  // Фільтр за віком (18+)
  if (ageFilter.value === 'adult') {
    result = result.filter((user) => user.dob.age >= 18)
  }

  // Сортування
  if (sortBy.value === 'name-asc') {
    result.sort((a, b) => a.name.first.localeCompare(b.name.first))
  } else if (sortBy.value === 'name-desc') {
    result.sort((a, b) => b.name.first.localeCompare(a.name.first))
  } else if (sortBy.value === 'age-asc') {
    result.sort((a, b) => a.dob.age - b.dob.age)
  } else if (sortBy.value === 'age-desc') {
    result.sort((a, b) => b.dob.age - a.dob.age)
  }

  return result
})
</script>

<template>
  <section class="users-container">
    <header class="header">
      <h1 class="title">Каталог користувачів</h1>
      <p class="subtitle">Практична робота №3: Директиви Vue 3, композиція та типізація</p>
    </header>

    <!-- 1. Toolbar над списком -->
    <div class="toolbar">
      <div class="filter-group">
        <span class="group-label">Стать:</span>
        <div class="button-row">
          <button
            type="button"
            class="control-btn"
            :class="{ active: genderFilter === 'all' }"
            @click="genderFilter = 'all'"
          >
            Всі
          </button>
          <button
            type="button"
            class="control-btn"
            :class="{ active: genderFilter === 'male' }"
            @click="genderFilter = 'male'"
          >
            Чоловіки
          </button>
          <button
            type="button"
            class="control-btn"
            :class="{ active: genderFilter === 'female' }"
            @click="genderFilter = 'female'"
          >
            Жінки
          </button>
        </div>
      </div>

      <div class="filter-group">
        <span class="group-label">Вік:</span>
        <div class="button-row">
          <button
            type="button"
            class="control-btn"
            :class="{ active: ageFilter === 'all' }"
            @click="ageFilter = 'all'"
          >
            Всі
          </button>
          <button
            type="button"
            class="control-btn"
            :class="{ active: ageFilter === 'adult' }"
            @click="ageFilter = 'adult'"
          >
            18+
          </button>
        </div>
      </div>

      <div class="filter-group">
        <span class="group-label">Сортування:</span>
        <div class="button-row">
          <button
            type="button"
            class="control-btn"
            :class="{ active: sortBy === 'name-asc' }"
            @click="sortBy = 'name-asc'"
          >
            Ім'я ↑
          </button>
          <button
            type="button"
            class="control-btn"
            :class="{ active: sortBy === 'name-desc' }"
            @click="sortBy = 'name-desc'"
          >
            Ім'я ↓
          </button>
          <button
            type="button"
            class="control-btn"
            :class="{ active: sortBy === 'age-asc' }"
            @click="sortBy = 'age-asc'"
          >
            Вік ↑
          </button>
          <button
            type="button"
            class="control-btn"
            :class="{ active: sortBy === 'age-desc' }"
            @click="sortBy = 'age-desc'"
          >
            Вік ↓
          </button>
        </div>
      </div>

      <div class="filter-actions">
        <button type="button" class="reset-btn" @click="resetFilters">
          Очистити все
        </button>
      </div>
    </div>

    <!-- 2. Відображення списку -->
    <div v-if="filteredAndSortedUsers.length === 0" class="empty-state">
      <div class="empty-icon">🔍</div>
      <p class="empty-message">Список юзерів пустий</p>
      <button type="button" class="control-btn" @click="resetFilters">Скинути фільтри</button>
    </div>

    <div v-else class="cards-grid">
      <article
        v-for="user in filteredAndSortedUsers"
        :key="user.id"
        class="user-card"
        :class="getAgeCategoryClass(user.dob.age)"
      >
        <div class="card-badge">
          {{ getAgeCategoryLabel(user.dob.age) }}
        </div>

        <div class="card-header">
          <img
            :src="user.picture"
            :alt="`${user.name.first} ${user.name.last}`"
            class="user-avatar"
            loading="lazy"
          />
          <div class="user-main-info">
            <h2 class="user-fullname">
              {{ user.name.title }} {{ user.name.first }} {{ user.name.last }}
            </h2>
            <div class="meta-tags">
              <span class="gender-tag" :class="user.gender">
                {{ user.gender === 'male' ? '♂ Чоловік' : '♀ Жінка' }}
              </span>
              <!-- Вік: тільки якщо вік > 18 за допомогою v-if -->
              <span v-if="user.dob.age > 18" class="age-tag">
                Вік: {{ user.dob.age }}
              </span>
            </div>
          </div>
        </div>

        <div class="card-body">
          <div class="info-row">
            <span class="info-label">📍 Локація:</span>
            <span class="info-value">
              {{ user.location.country }}, м. {{ user.location.city }}, {{ user.location.street.name }} {{ user.location.street.number }}
            </span>
          </div>

          <div class="info-row">
            <span class="info-label">✉️ Email:</span>
            <a :href="`mailto:${user.email}`" class="info-link">{{ user.email }}</a>
          </div>

          <div class="info-row">
            <span class="info-label">📞 Телефон:</span>
            <a :href="`tel:${user.phone}`" class="info-link">{{ user.phone }}</a>
          </div>

          <!-- Список хобі через v-for -->
          <div class="hobbies-section">
            <span class="info-label">🎯 Хобі:</span>
            <div class="hobbies-list">
              <span
                v-for="(hobby, idx) in user.hobbies"
                :key="`${user.id}-hobby-${idx}`"
                class="hobby-pill"
              >
                {{ hobby }}
              </span>
            </div>
          </div>
        </div>

        <div class="card-footer">
          <button
            type="button"
            class="details-toggle-btn"
            @click="toggleDetails(user.id)"
          >
            {{ isDetailsVisible(user.id) ? 'Приховати' : 'Детальніше' }}
          </button>

          <!-- Додаткова інформація через v-show -->
          <div v-show="isDetailsVisible(user.id)" class="details-content">
            <p>{{ user.details }}</p>
            <div class="details-meta">
              <small>Мобільний: {{ user.cell }}</small>
              <small>Часовий пояс: {{ user.location.timezone.offset }} ({{ user.location.timezone.description }})</small>
            </div>
          </div>
        </div>
      </article>
    </div>
  </section>
</template>

<style scoped>
.users-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  color: #1f2937;
}

.header {
  text-align: center;
  margin-bottom: 2rem;
}

.title {
  font-size: 2.25rem;
  font-weight: 800;
  color: #111827;
  margin-bottom: 0.5rem;
}

.subtitle {
  color: #6b7280;
  font-size: 1.05rem;
}

/* Toolbar */
.toolbar {
  background-color: #ffffff;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  padding: 1.25rem;
  margin-bottom: 2rem;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05), 0 2px 4px -2px rgba(0, 0, 0, 0.05);
  display: flex;
  flex-wrap: wrap;
  gap: 1.25rem;
  align-items: center;
}

.filter-group {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.group-label {
  font-weight: 600;
  font-size: 0.9rem;
  color: #4b5563;
}

.button-row {
  display: flex;
  gap: 0.35rem;
  background-color: #f3f4f6;
  padding: 0.25rem;
  border-radius: 10px;
}

.control-btn {
  background: transparent;
  border: none;
  padding: 0.4rem 0.85rem;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 500;
  color: #4b5563;
  cursor: pointer;
  transition: all 0.2s ease;
}

.control-btn:hover {
  color: #111827;
  background-color: #e5e7eb;
}

.control-btn.active {
  background-color: #3b82f6;
  color: #ffffff;
  box-shadow: 0 2px 4px rgba(59, 130, 246, 0.3);
}

.filter-actions {
  margin-left: auto;
}

.reset-btn {
  background-color: #fee2e2;
  color: #b91c1c;
  border: 1px solid #fecaca;
  padding: 0.45rem 1rem;
  border-radius: 8px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.reset-btn:hover {
  background-color: #fca5a5;
  color: #991b1b;
}

/* Empty State */
.empty-state {
  text-align: center;
  padding: 4rem 2rem;
  background: #ffffff;
  border: 2px dashed #d1d5db;
  border-radius: 16px;
  margin-top: 1rem;
}

.empty-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.empty-message {
  font-size: 1.25rem;
  font-weight: 600;
  color: #6b7280;
  margin-bottom: 1.5rem;
}

/* Cards Grid */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 1.5rem;
}

/* Card item */
.user-card {
  position: relative;
  background: #ffffff;
  border-radius: 16px;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
}

.user-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 20px -5px rgba(0, 0, 0, 0.1);
}

/* Age classes styling */
.user-card.minor {
  border: 2px solid #a78bfa;
  background: linear-gradient(180deg, #f5f3ff 0%, #ffffff 100px);
}

.user-card.young {
  border: 2px solid #34d399;
  background: linear-gradient(180deg, #ecfdf5 0%, #ffffff 100px);
}

.user-card.adult {
  border: 2px solid #60a5fa;
  background: linear-gradient(180deg, #eff6ff 0%, #ffffff 100px);
}

.user-card.senior {
  border: 2px solid #fbbf24;
  background: linear-gradient(180deg, #fffbeb 0%, #ffffff 100px);
}

.card-badge {
  position: absolute;
  top: 1rem;
  right: 1rem;
  font-size: 0.75rem;
  font-weight: 700;
  padding: 0.25rem 0.6rem;
  border-radius: 9999px;
  background-color: rgba(255, 255, 255, 0.9);
  border: 1px solid currentColor;
}

.user-card.minor .card-badge {
  color: #7c3aed;
  border-color: #c4b5fd;
}

.user-card.young .card-badge {
  color: #059669;
  border-color: #a7f3d0;
}

.user-card.adult .card-badge {
  color: #2563eb;
  border-color: #bfdbfe;
}

.user-card.senior .card-badge {
  color: #d97706;
  border-color: #fde68a;
}

/* Card Header */
.card-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.25rem;
  padding-right: 4rem;
}

.user-avatar {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  object-fit: cover;
  flex-shrink: 0;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.user-fullname {
  font-size: 1.15rem;
  font-weight: 700;
  color: #111827;
  margin: 0 0 0.4rem 0;
  line-height: 1.3;
}

.meta-tags {
  display: flex;
  gap: 0.4rem;
  flex-wrap: wrap;
}

.gender-tag,
.age-tag {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 0.2rem 0.5rem;
  border-radius: 6px;
}

.gender-tag.male {
  background-color: #dbeafe;
  color: #1e40af;
}

.gender-tag.female {
  background-color: #fce7f3;
  color: #9d174d;
}

.age-tag {
  background-color: #f3f4f6;
  color: #374151;
}

/* Card Body */
.card-body {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  font-size: 0.875rem;
  margin-bottom: 1.25rem;
}

.info-row {
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}

.info-label {
  font-weight: 600;
  color: #6b7280;
  font-size: 0.8rem;
}

.info-value {
  color: #1f2937;
  line-height: 1.4;
}

.info-link {
  color: #2563eb;
  text-decoration: none;
  word-break: break-all;
}

.info-link:hover {
  text-decoration: underline;
}

.hobbies-section {
  margin-top: 0.4rem;
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.hobbies-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
}

.hobby-pill {
  background-color: #f3f4f6;
  color: #4b5563;
  padding: 0.2rem 0.6rem;
  border-radius: 9999px;
  font-size: 0.75rem;
  font-weight: 500;
}

/* Card Footer & Details */
.card-footer {
  margin-top: auto;
  border-top: 1px solid #f3f4f6;
  padding-top: 1rem;
}

.details-toggle-btn {
  width: 100%;
  background-color: #f9fafb;
  border: 1px solid #e5e7eb;
  color: #374151;
  padding: 0.5rem;
  border-radius: 8px;
  font-size: 0.85rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.details-toggle-btn:hover {
  background-color: #f3f4f6;
  border-color: #d1d5db;
}

.details-content {
  margin-top: 0.75rem;
  padding: 0.75rem;
  background-color: #f9fafb;
  border-radius: 8px;
  border-left: 3px solid #3b82f6;
  font-size: 0.85rem;
  line-height: 1.5;
  color: #4b5563;
}

.details-content p {
  margin: 0 0 0.5rem 0;
}

.details-meta {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  color: #6b7280;
  font-size: 0.75rem;
  border-top: 1px dashed #e5e7eb;
  padding-top: 0.4rem;
}

@media (max-width: 640px) {
  .toolbar {
    flex-direction: column;
    align-items: stretch;
  }
  .filter-actions {
    margin-left: 0;
  }
}
</style>
