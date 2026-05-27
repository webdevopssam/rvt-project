<template>
  <div class="dashboard">
    <div class="card">
      <h1>Welcome, {{ user?.name }}! 👋</h1>
      <p>Email: {{ user?.email }}</p>
      <button @click="handleLogout" :disabled="loading">
        {{ loading ? 'Logging out...' : 'Logout' }}
      </button>
    </div>
  </div>
</template>

<script setup>
const user    = ref(null)
const loading = ref(false)

onMounted(async () => {
  const token = localStorage.getItem('auth_token')
  if (!token) return navigateTo('/login')

  try {
    user.value = await $fetch('http://localhost:8000/api/user', {
      headers: {
        'Accept': 'application/json',
        'Authorization': `Bearer ${token}`,
      },
    })
  } catch {
    navigateTo('/login')
  }
})

async function handleLogout() {
  loading.value = true
  const token = localStorage.getItem('auth_token')
  try {
    await $fetch('http://localhost:8000/api/logout', {
      method: 'POST',
      headers: {
        'Accept': 'application/json',
        'Authorization': `Bearer ${token}`,
      },
    })
  } finally {
    localStorage.removeItem('auth_token')
    navigateTo('/login')
  }
}
</script>

<style scoped>
.dashboard {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: #f3f4f6;
}
.card {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  text-align: center;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  min-width: 300px;
}
h1 { margin-bottom: 0.5rem; }
button {
  padding: 0.75rem 2rem;
  background: #ef4444;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  cursor: pointer;
}
button:disabled { opacity: 0.6; }
</style>