<template>
  <div class="container-gradient" :style="containerStyle">
    <!-- Título -->
    <div class="title" :style="titleStyle">{{ props.titleGrafic }}</div>

    <!-- Container da máquina -->
    <div class="container-informations" :style="machineContainerStyle">
      <div class="machine-name" :style="machineNameStyle">{{ props.nameMachine }}</div>
      <div class="machine-row" :style="machineRowStyle">
        <q-icon :name="props.iconMachine" color="white" :size="heightScreen * 0.05 + 'px'" />
        <span :style="valueStyle">{{ props.valueMaquina <= 0 ? '---' : props.valueMaquina }}</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

// Props tipadas
const props = defineProps<{
  titleGrafic: string
  nameMachine: string
  valueMaquina: number
  iconMachine: string
}>()

// Reatividade da tela (simulando MediaQuery do Flutter)
const widthScreen = ref(window.innerWidth)
const heightScreen = ref(window.innerHeight)

const updateSize = () => {
  widthScreen.value = window.innerWidth
  heightScreen.value = window.innerHeight
}

onMounted(() => window.addEventListener('resize', updateSize))
onUnmounted(() => window.removeEventListener('resize', updateSize))

// Estilos dinâmicos
const containerStyle = computed(() => ({
  width: `${widthScreen.value * 0.9}px`,
  height: `${heightScreen.value * 0.25}px`,
  backgroundColor: 'rgba(33,149,243,0.38)',
  borderRadius: '12px',
  display: 'flex',
  flexDirection: 'column',
  alignItems: 'center',
  paddingTop: `${heightScreen.value * 0.02}px`,
  boxSizing: 'border-box' as const,
  margin: '10px'
}))

const titleStyle = computed(() => ({
  fontSize: `${heightScreen.value * 0.025}px`,
  fontWeight: 'bold',
  marginBottom: `${heightScreen.value * 0.01}px`,
}))

const machineContainerStyle = computed(() => ({
  width: `${widthScreen.value * 0.8}px`,
  height: `${heightScreen.value * 0.15}px`,
  backgroundColor: props.valueMaquina >= 50 ? 'red' : 'green',
  borderRadius: '12px',
  display: 'flex',
  flexDirection: 'column',
  padding: `${heightScreen.value * 0.01}px`,
  boxSizing: 'border-box' as const,
}))

const machineNameStyle = computed(() => ({
  fontSize: `${heightScreen.value * 0.02}px`,
  fontWeight: 'bold',
  color: 'white',
  marginBottom: `${heightScreen.value * 0.015}px`,
}))

const machineRowStyle = computed(() => ({
  display: 'flex',
  alignItems: 'center',
  justifyContent: 'space-between',
  paddingLeft: `${widthScreen.value * 0.03}px`,
  paddingRight: `${widthScreen.value * 0.03}px`,
}))

const valueStyle = computed(() => ({
  fontSize: `${heightScreen.value * 0.03}px`,
  fontWeight: 'bold',
  color: 'white',
}))
</script>

<style scoped>
/* Se quiser, aqui você pode colocar estilos estáticos */
.container-gradient {
  box-sizing: border-box; /* garante que padding e border não aumentem tamanho */
}

.container-informations {
  display: flex;
  flex-direction: column;
}
</style>
