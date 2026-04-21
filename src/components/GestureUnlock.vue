<template>
  <div class="gesture-unlock" ref="containerRef">
    <div class="header">
      <div class="status-indicator" :class="statusClass">
        <div class="mini-pattern" v-if="displayPattern.length > 0">
          <div
            v-for="index in 9"
            :key="index"
            class="mini-dot"
            :class="{
              'active': displayPattern.includes(index - 1),
              'last': displayPattern[displayPattern.length - 1] === index - 1,
              'error': status === 'error'
            }"
          ></div>
        </div>
      </div>
      <p class="status-text" :class="statusClass">{{ statusText }}</p>
    </div>
    
    <div class="pattern-container" ref="patternContainerRef">
      <canvas
        ref="canvasRef"
        @touchstart.prevent="onTouchStart"
        @touchmove.prevent="onTouchMove"
        @touchend.prevent="onTouchEnd"
        @mousedown="onMouseDown"
        @mousemove="onMouseMove"
        @mouseup="onMouseEnd"
        @mouseleave="onMouseEnd"
      ></canvas>
    </div>
    
    <div class="footer" v-if="mode === 'verify'">
      <button class="reset-btn" @click="emitReset">重新设置</button>
    </div>
    
    <div class="footer" v-else-if="mode === 'set' && firstPattern.length > 0">
      <button class="reset-btn" @click="resetSetMode">重新绘制</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, watch, computed, nextTick } from 'vue'

// Props
interface Props {
  mode?: 'set' | 'verify'
  savedPattern?: number[]
  minPoints?: number
}

const props = withDefaults(defineProps<Props>(), {
  mode: 'set',
  savedPattern: () => [],
  minPoints: 4
})

// Emits
const emit = defineEmits<{
  (e: 'success', pattern: number[]): void
  (e: 'error'): void
  (e: 'reset'): void
  (e: 'patternChange', pattern: number[]): void
  (e: 'firstPatternSet', pattern: number[]): void
}>()

// Refs
const containerRef = ref<HTMLElement | null>(null)
const patternContainerRef = ref<HTMLElement | null>(null)
const canvasRef = ref<HTMLCanvasElement | null>(null)
const canvasSize = ref(0)
const dotRadius = ref(20)
const dotCenters = ref<{ x: number; y: number }[]>([])

// State
const currentPattern = ref<number[]>([])
const firstPattern = ref<number[]>([])
const isDrawing = ref(false)
const currentTouchPos = ref<{ x: number; y: number } | null>(null)
const status = ref<'idle' | 'success' | 'error' | 'warning' | 'info'>('idle')
const statusText = ref('请绘制手势密码')
const displayPattern = ref<number[]>([])

// Computed
const statusClass = computed(() => {
  switch (status.value) {
    case 'success':
      return 'success'
    case 'error':
      return 'error'
    case 'warning':
      return 'warning'
    default:
      return 'info'
  }
})

// Functions
const initCanvas = () => {
  const container = patternContainerRef.value
  if (!container || !canvasRef.value) return

  const padding = 40
  const size = Math.min(container.clientWidth - padding * 2, 280)
  canvasSize.value = size
  dotRadius.value = size / 12

  const canvas = canvasRef.value
  canvas.width = size
  canvas.height = size

  // Calculate dot centers
  const gap = size / 3
  const centers: { x: number; y: number }[] = []
  for (let row = 0; row < 3; row++) {
    for (let col = 0; col < 3; col++) {
      centers.push({
        x: col * gap + gap / 2,
        y: row * gap + gap / 2
      })
    }
  }
  dotCenters.value = centers

  drawCanvas()
}

const getTouchedDot = (x: number, y: number): number => {
  const threshold = dotRadius.value * 1.5
  for (let i = 0; i < dotCenters.value.length; i++) {
    const dot = dotCenters.value[i]
    const distance = Math.sqrt((x - dot.x) ** 2 + (y - dot.y) ** 2)
    if (distance < threshold && !currentPattern.value.includes(i)) {
      // Check if there's a dot between current last dot and this one
      if (currentPattern.value.length > 0) {
        const lastDot = currentPattern.value[currentPattern.value.length - 1]
        const midDotIndex = getMiddleDot(lastDot, i)
        if (midDotIndex !== -1 && !currentPattern.value.includes(midDotIndex)) {
          currentPattern.value.push(midDotIndex)
        }
      }
      return i
    }
  }
  return -1
}

const getMiddleDot = (dot1: number, dot2: number): number => {
  const row1 = Math.floor(dot1 / 3)
  const col1 = dot1 % 3
  const row2 = Math.floor(dot2 / 3)
  const col2 = dot2 % 3

  // Same row, columns differ by 2
  if (row1 === row2 && Math.abs(col1 - col2) === 2) {
    return row1 * 3 + 1
  }

  // Same column, rows differ by 2
  if (col1 === col2 && Math.abs(row1 - row2) === 2) {
    return 1 * 3 + col1
  }

  // Diagonal, both differ by 2
  if (Math.abs(row1 - row2) === 2 && Math.abs(col1 - col2) === 2) {
    return 1 * 3 + 1
  }

  return -1
}

const getCanvasPosition = (e: TouchEvent | MouseEvent): { x: number; y: number } | null => {
  const canvas = canvasRef.value
  if (!canvas) return null

  const rect = canvas.getBoundingClientRect()
  let clientX: number
  let clientY: number

  if ('touches' in e) {
    if (e.touches.length === 0) return null
    clientX = e.touches[0].clientX
    clientY = e.touches[0].clientY
  } else {
    clientX = e.clientX
    clientY = e.clientY
  }

  const scaleX = canvas.width / rect.width
  const scaleY = canvas.height / rect.height

  return {
    x: (clientX - rect.left) * scaleX,
    y: (clientY - rect.top) * scaleY
  }
}

const onTouchStart = (e: TouchEvent) => {
  if (status.value === 'error') {
    resetCurrentPattern()
  }
  
  const pos = getCanvasPosition(e)
  if (!pos) return

  isDrawing.value = true
  const dotIndex = getTouchedDot(pos.x, pos.y)
  if (dotIndex !== -1) {
    currentPattern.value = [dotIndex]
  }
  currentTouchPos.value = pos
  emit('patternChange', [...currentPattern.value])
  displayPattern.value = [...currentPattern.value]
  drawCanvas()
}

const onTouchMove = (e: TouchEvent) => {
  if (!isDrawing.value) return

  const pos = getCanvasPosition(e)
  if (!pos) return

  currentTouchPos.value = pos
  const dotIndex = getTouchedDot(pos.x, pos.y)
  if (dotIndex !== -1) {
    currentPattern.value.push(dotIndex)
    emit('patternChange', [...currentPattern.value])
    displayPattern.value = [...currentPattern.value]
  }
  drawCanvas()
}

const onTouchEnd = () => {
  if (!isDrawing.value) return
  isDrawing.value = false
  currentTouchPos.value = null
  handlePatternComplete()
}

const onMouseDown = (e: MouseEvent) => {
  if (status.value === 'error') {
    resetCurrentPattern()
  }
  
  const pos = getCanvasPosition(e)
  if (!pos) return

  isDrawing.value = true
  const dotIndex = getTouchedDot(pos.x, pos.y)
  if (dotIndex !== -1) {
    currentPattern.value = [dotIndex]
  }
  currentTouchPos.value = pos
  emit('patternChange', [...currentPattern.value])
  displayPattern.value = [...currentPattern.value]
  drawCanvas()
}

const onMouseMove = (e: MouseEvent) => {
  if (!isDrawing.value) return

  const pos = getCanvasPosition(e)
  if (!pos) return

  currentTouchPos.value = pos
  const dotIndex = getTouchedDot(pos.x, pos.y)
  if (dotIndex !== -1) {
    currentPattern.value.push(dotIndex)
    emit('patternChange', [...currentPattern.value])
    displayPattern.value = [...currentPattern.value]
  }
  drawCanvas()
}

const onMouseEnd = () => {
  if (!isDrawing.value) return
  isDrawing.value = false
  currentTouchPos.value = null
  handlePatternComplete()
}

const handlePatternComplete = () => {
  const pattern = [...currentPattern.value]
  
  if (pattern.length < props.minPoints) {
    status.value = 'warning'
    statusText.value = `至少连接${props.minPoints}个点，请重新绘制`
    displayPattern.value = pattern
    drawCanvas()
    setTimeout(() => {
      resetCurrentPattern()
    }, 1000)
    return
  }

  if (props.mode === 'set') {
    if (firstPattern.value.length === 0) {
      // First draw in set mode
      firstPattern.value = [...pattern]
      emit('firstPatternSet', [...pattern])
      status.value = 'info'
      statusText.value = '请再次绘制手势密码'
      displayPattern.value = []
      resetCurrentPattern()
    } else {
      // Second draw - verify
      if (arraysEqual(firstPattern.value, pattern)) {
        status.value = 'success'
        statusText.value = '手势密码设置成功'
        displayPattern.value = pattern
        drawCanvas()
        emit('success', [...firstPattern.value])
      } else {
        status.value = 'error'
        statusText.value = '两次绘制不一致，请重新设置'
        displayPattern.value = pattern
        drawCanvas()
        emit('error')
        setTimeout(() => {
          resetSetMode()
        }, 1500)
      }
    }
  } else {
    // Verify mode
    if (arraysEqual(props.savedPattern, pattern)) {
      status.value = 'success'
      statusText.value = '解锁成功'
      displayPattern.value = pattern
      drawCanvas()
      emit('success', [...pattern])
    } else {
      status.value = 'error'
      statusText.value = '密码错误，请重试'
      displayPattern.value = pattern
      drawCanvas()
      emit('error')
      setTimeout(() => {
        resetCurrentPattern()
      }, 1000)
    }
  }
}

const arraysEqual = (arr1: number[], arr2: number[]): boolean => {
  if (arr1.length !== arr2.length) return false
  return arr1.every((val, index) => val === arr2[index])
}

const resetCurrentPattern = () => {
  currentPattern.value = []
  currentTouchPos.value = null
  if (status.value !== 'success') {
    status.value = 'idle'
    if (props.mode === 'set' && firstPattern.value.length > 0) {
      statusText.value = '请再次绘制手势密码'
    } else {
      statusText.value = props.mode === 'set' ? '请绘制手势密码' : '请绘制手势密码'
    }
  }
  displayPattern.value = []
  drawCanvas()
}

const resetSetMode = () => {
  firstPattern.value = []
  status.value = 'idle'
  statusText.value = '请绘制手势密码'
  resetCurrentPattern()
}

const emitReset = () => {
  emit('reset')
}

const getLineColor = () => {
  switch (status.value) {
    case 'success':
      return '#34C759'
    case 'error':
      return '#FF3B30'
    default:
      return '#007AFF'
  }
}

const drawCanvas = () => {
  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')
  if (!ctx) return

  ctx.clearRect(0, 0, canvas.width, canvas.height)
  const lineColor = getLineColor()

  // Draw lines
  if (currentPattern.value.length > 0 || displayPattern.value.length > 0) {
    const patternToDraw = displayPattern.value.length > 0 && !isDrawing.value 
      ? displayPattern.value 
      : currentPattern.value
    
    ctx.beginPath()
    ctx.strokeStyle = lineColor
    ctx.lineWidth = 3
    ctx.lineCap = 'round'
    ctx.lineJoin = 'round'

    for (let i = 0; i < patternToDraw.length; i++) {
      const dotIndex = patternToDraw[i]
      const dot = dotCenters.value[dotIndex]
      if (i === 0) {
        ctx.moveTo(dot.x, dot.y)
      } else {
        ctx.lineTo(dot.x, dot.y)
      }
    }

    // Draw line to current touch position
    if (isDrawing.value && currentTouchPos.value) {
      ctx.lineTo(currentTouchPos.value.x, currentTouchPos.value.y)
    }

    ctx.stroke()
  }

  // Draw dots
  for (let i = 0; i < dotCenters.value.length; i++) {
    const dot = dotCenters.value[i]
    const isActive = currentPattern.value.includes(i) || displayPattern.value.includes(i)
    const isLast = currentPattern.value[currentPattern.value.length - 1] === i || 
                   displayPattern.value[displayPattern.value.length - 1] === i

    // Outer circle background
    ctx.beginPath()
    ctx.arc(dot.x, dot.y, dotRadius.value * 1.2, 0, Math.PI * 2)
    if (isActive) {
      if (status.value === 'error') {
        ctx.fillStyle = 'rgba(255, 59, 48, 0.15)'
      } else if (status.value === 'success') {
        ctx.fillStyle = 'rgba(52, 199, 89, 0.15)'
      } else {
        ctx.fillStyle = 'rgba(0, 122, 255, 0.15)'
      }
    } else {
      ctx.fillStyle = 'rgba(255, 255, 255, 0.1)'
    }
    ctx.fill()

    // Inner circle
    ctx.beginPath()
    ctx.arc(dot.x, dot.y, isActive ? dotRadius.value * 0.6 : dotRadius.value * 0.4, 0, Math.PI * 2)
    if (isActive) {
      if (status.value === 'error') {
        ctx.fillStyle = '#FF3B30'
      } else if (status.value === 'success') {
        ctx.fillStyle = '#34C759'
      } else {
        ctx.fillStyle = '#007AFF'
      }
    } else {
      ctx.fillStyle = 'rgba(255, 255, 255, 0.6)'
    }
    ctx.fill()

    // Outer ring for active dots
    if (isActive) {
      ctx.beginPath()
      ctx.arc(dot.x, dot.y, dotRadius.value * 1.2, 0, Math.PI * 2)
      ctx.lineWidth = 2
      if (status.value === 'error') {
        ctx.strokeStyle = '#FF3B30'
      } else if (status.value === 'success') {
        ctx.strokeStyle = '#34C759'
      } else {
        ctx.strokeStyle = '#007AFF'
      }
      ctx.stroke()
    }
  }
}

// Watch for mode changes
watch(() => props.mode, (newMode) => {
  if (newMode === 'set') {
    resetSetMode()
  } else {
    firstPattern.value = []
    status.value = 'idle'
    statusText.value = '请绘制手势密码'
    resetCurrentPattern()
  }
})

watch(() => props.savedPattern, () => {
  if (props.mode === 'verify') {
    resetCurrentPattern()
  }
}, { deep: true })

// Lifecycle
onMounted(() => {
  nextTick(() => {
    initCanvas()
  })

  window.addEventListener('resize', initCanvas)
})

// Expose methods
defineExpose({
  reset: resetCurrentPattern,
  resetSetMode,
  getCurrentPattern: () => [...currentPattern.value]
})
</script>

<style scoped>
.gesture-unlock {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #1a1a1a 0%, #2c2c2c 100%);
  padding: 20px;
  box-sizing: border-box;
  min-height: 400px;
}

.header {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 40px;
}

.status-indicator {
  width: 80px;
  height: 80px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 20px;
}

.mini-pattern {
  width: 60px;
  height: 60px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(3, 1fr);
  gap: 8px;
  padding: 8px;
}

.mini-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.3);
  transition: all 0.2s ease;
}

.mini-dot.active {
  background: #007AFF;
  transform: scale(1.2);
}

.mini-dot.last {
  background: #007AFF;
  transform: scale(1.4);
  box-shadow: 0 0 8px rgba(0, 122, 255, 0.5);
}

.mini-dot.error {
  background: #FF3B30;
}

.status-text {
  font-size: 16px;
  font-weight: 400;
  color: #999;
  text-align: center;
  margin: 0;
  min-height: 24px;
  transition: color 0.3s ease;
}

.status-text.success {
  color: #34C759;
}

.status-text.error {
  color: #FF3B30;
}

.status-text.warning {
  color: #FF9500;
}

.status-text.info {
  color: #007AFF;
}

.pattern-container {
  width: 100%;
  max-width: 320px;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  box-sizing: border-box;
}

canvas {
  touch-action: none;
  cursor: pointer;
  border-radius: 20px;
  background: rgba(255, 255, 255, 0.05);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
}

.footer {
  margin-top: 40px;
}

.reset-btn {
  background: transparent;
  border: 1px solid rgba(0, 122, 255, 0.3);
  color: #007AFF;
  font-size: 15px;
  font-weight: 400;
  padding: 12px 32px;
  border-radius: 25px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.reset-btn:hover {
  background: rgba(0, 122, 255, 0.1);
  border-color: rgba(0, 122, 255, 0.5);
}

.reset-btn:active {
  transform: scale(0.98);
}
</style>
