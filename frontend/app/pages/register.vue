<template>
  <div class="auth-container">
    <div class="auth-box">
      <h1>Register</h1>

      <div v-if="error" class="error">{{ error }}</div>

      <input v-model="form.name"                  type="text"     placeholder="Full Name" />
      <input v-model="form.email"                 type="email"    placeholder="Email" />
      <input v-model="form.password"              type="password" placeholder="Password" />
      <input v-model="form.password_confirmation" type="password" placeholder="Confirm Password" />

      <button @click="handleRegister" :disabled="loading">
        {{ loading ? 'Registering...' : 'Register' }}
      </button>

      <p>Already have an account? <NuxtLink to="/login">Login</NuxtLink></p>
    </div>
  </div>
</template>

<script setup>
const form = reactive({
  name: '',
  email: '',
  password: '',
  password_confirmation: '',
})
const error   = ref('')
const loading = ref(false)

async function handleRegister() {
  error.value   = ''
  loading.value = true
  try {
    const data = await $fetch('http://localhost:8000/api/register', {
      method: 'POST',
      headers: { 'Accept': 'application/json' },
      body: form,
    })

    // Save token and redirect
    const token = useCookie('sanctum.token.cookie')
    token.value = data.token
    localStorage.setItem('auth_token', data.token)
    await navigateTo('/dashboard')

  } catch (e) {
    const errors = e?.data?.errors
    if (errors) {
      error.value = Object.values(errors).flat().join(' ')
    } else {
      error.value = e?.data?.message || 'Registration failed. Please try again.'
    }
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.auth-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: #f3f4f6;
}
.auth-box {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.1);
  width: 100%;
  max-width: 400px;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
h1 { text-align: center; margin-bottom: 0.5rem; }
input {
  padding: 0.75rem 1rem;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  font-size: 1rem;
  outline: none;
}
button {
  padding: 0.75rem;
  background: #4f46e5;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  cursor: pointer;
}
button:disabled { opacity: 0.6; cursor: not-allowed; }
.error { color: red; font-size: 0.9rem; text-align: center; }
p { text-align: center; font-size: 0.9rem; }
a { color: #4f46e5; text-decoration: none; }
</style>