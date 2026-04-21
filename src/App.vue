<script setup lang="ts">
import { ref, onMounted } from 'vue'
import GestureUnlock from './components/GestureUnlock.vue'

// Mode: 'set' | 'verify' | 'success'
const mode = ref<'set' | 'verify' | 'success'>('set')
const savedPattern = ref<number[]>([])
const hasPattern = ref(false)
const showSuccessScreen = ref(false)

// Check if there's a saved pattern in localStorage
onMounted(() => {
  const stored = localStorage.getItem('gesturePattern')
  if (stored) {
    try {
      savedPattern.value = JSON.parse(stored)
      hasPattern.value = true
      mode.value = 'verify'
    } catch (e) {
      // Invalid stored data, start fresh
      hasPattern.value = false
      mode.value = 'set'
    }
  } else {
    // First time, no pattern saved
    hasPattern.value = false
    mode.value = 'set'
  }
})

const handleSuccess = (pattern: number[]) => {
  if (mode.value === 'set') {
    // Save the pattern
    savedPattern.value = [...pattern]
    localStorage.setItem('gesturePattern', JSON.stringify(pattern))
    hasPattern.value = true
    
    // Show success screen briefly, then switch to verify
    showSuccessScreen.value = true
    setTimeout(() => {
      showSuccessScreen.value = false
      mode.value = 'verify'
    }, 2000)
  } else if (mode.value === 'verify') {
    // Verify success
    showSuccessScreen.value = true
  }
}

const handleError = () => {
  // Error is handled within the component
  console.log('Pattern error')
}

const handleReset = () => {
  // User wants to reset the pattern
  savedPattern.value = []
  hasPattern.value = false
  localStorage.removeItem('gesturePattern')
  mode.value = 'set'
  showSuccessScreen.value = false
}

const handleUnlockAgain = () => {
  showSuccessScreen.value = false
  // Reset to verify mode
  mode.value = 'verify'
}
</script>

<template>
  <div class="app-container">
    <!-- Success Screen -->
    <div v-if="showSuccessScreen" class="success-screen">
      <div class="success-icon">
        <svg viewBox="0 0 80 80" fill="none" xmlns="http://www.w3.org/2000/svg">
          <circle cx="40" cy="40" r="38" stroke="#34C759" stroke-width="3" fill="none"/>
          <path d="M24 41L35 52L56 30" stroke="#34C759" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
      <h2 class="success-title">
        {{ mode === 'set' ? '设置成功' : '解锁成功' }}
      </h2>
      <p class="success-message">
        {{ mode === 'set' ? '您的手势密码已保存' : '欢迎回来' }}
      </p>
      <button v-if="mode === 'verify'" class="unlock-again-btn" @click="handleUnlockAgain">
        重新验证
      </button>
      <button class="reset-btn-large" @click="handleReset">
        重新设置手势密码
      </button>
    </div>

    <!-- Gesture Unlock Component -->
    <div v-else class="unlock-container">
      <div class="header-bar">
        <h1 class="app-title">手势密码</h1>
        <button v-if="mode === 'verify'" class="reset-link" @click="handleReset">
          重置密码
        </button>
      </div>
      
      <GestureUnlock
        :mode="mode"
        :savedPattern="savedPattern"
        @success="handleSuccess"
        @error="handleError"
        @reset="handleReset"
      />
    </div>
  </div>
</template>

<style scoped>
.app-container {
  width: 100vw;
  height: 100vh;
  min-height: 500px;
  margin: 0;
  padding: 0;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background: linear-gradient(135deg, #1a1a1a 0%, #2c2c2c 100%);
  overflow: hidden;
}

.unlock-container {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
}

.header-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  padding-top: max(20px, env(safe-area-inset-top));
}

.app-title {
  font-size: 18px;
  font-weight: 600;
  color: #fff;
  margin: 0;
}

.reset-link {
  background: none;
  border: none;
  color: #007AFF;
  font-size: 14px;
  cursor: pointer;
  padding: 8px 12px;
  border-radius: 8px;
  transition: background 0.2s ease;
}

.reset-link:hover {
  background: rgba(0, 122, 255, 0.1);
}

/* Success Screen */
.success-screen {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px;
  box-sizing: border-box;
}

.success-icon {
  width: 120px;
  height: 120px;
  margin-bottom: 32px;
  animation: scaleIn 0.5s ease-out;
}

@keyframes scaleIn {
  0% {
    transform: scale(0);
    opacity: 0;
  }
  60% {
    transform: scale(1.1);
  }
  100% {
    transform: scale(1);
    opacity: 1;
  }
}

.success-title {
  font-size: 28px;
  font-weight: 600;
  color: #fff;
  margin: 0 0 12px 0;
  text-align: center;
}

.success-message {
  font-size: 16px;
  color: #999;
  margin: 0 0 48px 0;
  text-align: center;
}

.unlock-again-btn,
.reset-btn-large {
  width: 100%;
  max-width: 280px;
  padding: 16px 32px;
  border-radius: 12px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-bottom: 16px;
}

.unlock-again-btn {
  background: #007AFF;
  border: none;
  color: #fff;
}

.unlock-again-btn:hover {
  background: #0066CC;
}

.reset-btn-large {
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: #fff;
}

.reset-btn-large:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: rgba(255, 255, 255, 0.3);
}

/* Mobile Responsive */
@media (max-width: 480px) {
  .header-bar {
    padding: 16px;
    padding-top: max(16px, env(safe-area-inset-top));
  }

  .app-title {
    font-size: 16px;
  }

  .success-title {
    font-size: 24px;
  }

  .success-message {
    font-size: 14px;
  }

  .unlock-again-btn,
  .reset-btn-large {
    max-width: 100%;
    padding: 14px 24px;
    font-size: 15px;
  }
}
</style>
