<template>
  <div class="container">
    <!-- ...logo dan judul... -->
    <div class="form-title">Log in</div>
    <form @submit.prevent="onLogin">
      <input v-model="username" placeholder="Username" required autocomplete="username" />
      <input v-model="password" type="password" placeholder="Password" required autocomplete="current-password" />
      <!-- RADIO BUTTON MODE -->
      <div style="margin:12px 0 24px 0">
        <label style="font-weight:600;">Mode Wawancara:</label><br>
        <label>
          <input type="radio" value="manual" v-model="mode" /> Manual
        </label>
        <label style="margin-left:16px;">
          <input type="radio" value="ai" v-model="mode" /> Asistensi AI
        </label>
      </div>
      <button type="submit" :disabled="loading">{{ loading ? 'Loading...' : 'Log in' }}</button>
      <div v-if="error" style="color:#e11d48;">{{ error }}</div>
      <div class="form-footer">
        <span>
          Belum punya akun? <span class="link" @click="goRegister">daftar</span>
        </span>
        <span>
          Lupa password? <a class="link">sini</a>
        </span>
      </div>
    </form>
  </div>
</template>
<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '../store/auth'

const router = useRouter()
const username = ref('')
const password = ref('')
const mode = ref('ai') // default Asistensi AI
const loading = ref(false)
const error = ref('')
const auth = useAuthStore()

function goRegister() { router.push('/register') }

async function onLogin() {
  loading.value = true
  error.value = ''
  try {
    await auth.login(username.value, password.value, mode.value)
    router.push('/interview')
  } catch(e) {
    error.value = e.message || "Login gagal"
  } finally {
    loading.value = false
  }
}
</script>