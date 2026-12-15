<template>
  <AppLayout>
    <div class="create-fuzzer-container">
      <GlassCard title="Nueva Prueba de Fuzzer">
        <div class="form-wrapper">
          <form @submit.prevent="submitForm" class="fuzzer-form">
            
            <div class="form-group">
              <label for="fuzz-profile">Perfil de Fuzzing (FuzzProfile)</label>
              <div class="select-with-action">
                <select
                  id="fuzz-profile"
                  v-model="formData.fuzzProfile"
                  required
                  class="glass-select"
                  :disabled="fuzzerStore.loadingFuzzProfiles || profileOptions.length === 0"
                >
                  <option v-if="fuzzerStore.loadingFuzzProfiles" value="" disabled>
                    Cargando perfiles de fuzzing...
                  </option>
                  <option v-else-if="profileOptions.length === 0" value="" disabled>
                    No hay perfiles disponibles
                  </option>
                  <option v-else value="" disabled>
                    Selecciona un perfil de intensidad...
                  </option>
                  <option
                    v-for="profile in profileOptions"
                    :key="profile.key"
                    :value="profile.value"
                  >
                    {{ formatProfileLabel(profile) }}
                  </option>
                </select>

                <button
                  type="button"
                  class="btn-refresh-profiles"
                  @click="loadFuzzProfiles"
                  :disabled="fuzzerStore.loadingFuzzProfiles"
                  title="Recargar perfiles de fuzzing"
                >
                  <RefreshCw :class="['icon-sm', { spinning: fuzzerStore.loadingFuzzProfiles }]" />
                </button>
              </div>

              <span v-if="fuzzerStore.fuzzProfilesError" class="field-error">
                {{ fuzzerStore.fuzzProfilesError }}
              </span>
              <span v-else class="field-hint">
                Determina la cantidad de casos de prueba, fases de carga, peso de escenarios y duración total de la campaña.
              </span>
            </div>

            <div class="form-group">
              <label for="contract">Contrato OpenAPI (YAML / JSON)</label>
              <div class="file-upload-wrapper" :class="{ 'has-file': formData.file }">
                <input 
                  id="contract" 
                  type="file" 
                  accept=".yaml,.yml,.json" 
                  @change="handleFileUpload" 
                  required
                  class="file-input"
                />
                <div class="file-upload-visual">
                  <UploadCloud class="upload-icon" />
                  <span v-if="!formData.file">Haz clic o arrastra para subir tu contrato</span>
                  <span v-else class="file-name">{{ formData.file.name }}</span>
                </div>
              </div>
            </div>

            <div v-if="submitMessage" :class="['response-message', submitStatus]">
              {{ submitMessage }}
            </div>

            <div class="form-actions">
              <button
                type="submit"
                class="btn-primary"
                :disabled="isSubmitting || !formData.file || !formData.fuzzProfile"
              >
                <span v-if="isSubmitting" class="spinner"></span>
                <span v-else>
                  <Play class="icon-sm" />
                  Iniciar Fuzzing
                </span>
              </button>
            </div>
          </form>
        </div>
      </GlassCard>
    </div>
  </AppLayout>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { UploadCloud, Play, RefreshCw } from 'lucide-vue-next'
import AppLayout from '../components/layout/AppLayout.vue'
import GlassCard from '../components/ui/GlassCard.vue'
import { useFuzzerStore } from '../store/fuzzerStore.js'
import { useSocketStore } from '../store/socketStore.js'

const PROFILE_DESCRIPTIONS = {
  QUICK: 'Intensidad baja (perfil rápido)',
  STANDARD: 'Intensidad media (perfil estándar)',
  INTENSIVE: 'Intensidad alta (perfil intensivo)'
}

const fuzzerStore = useFuzzerStore()
const socketStore = useSocketStore()
const router = useRouter()

const formData = ref({
  file: null,
  fuzzProfile: ''
})

const isSubmitting = ref(false)
const submitMessage = ref('')
const submitStatus = ref('') // 'success' or 'error'

const profileOptions = computed(() => fuzzerStore.fuzzProfiles)

const formatProfileLabel = (profile) => {
  const desc = PROFILE_DESCRIPTIONS[profile.key]
  return desc ? `${profile.key} — ${desc}` : `${profile.key} (${profile.ordinal})`
}

const selectDefaultProfile = (profiles) => {
  if (!profiles || profiles.length === 0) return
  if (formData.value.fuzzProfile && profiles.some(p => p.value === formData.value.fuzzProfile)) {
    return
  }
  const standardProfile = profiles.find(p => p.key === 'STANDARD')
  formData.value.fuzzProfile = (standardProfile || profiles[0]).value
}

const loadFuzzProfiles = async () => {
  try {
    const profiles = await fuzzerStore.fetchFuzzProfiles()
    selectDefaultProfile(profiles)
  } catch {
    // Error handled in store state (fuzzProfilesError)
  }
}

onMounted(() => {
  if (fuzzerStore.fuzzProfiles.length > 0) {
    selectDefaultProfile(fuzzerStore.fuzzProfiles)
  } else {
    loadFuzzProfiles()
  }
})

const handleFileUpload = (event) => {
  const file = event.target.files[0]
  if (file) {
    formData.value.file = file
  }
}

const submitForm = async () => {
  if (!formData.value.file || !formData.value.fuzzProfile) {
    submitStatus.value = 'error'
    submitMessage.value = 'Debes seleccionar un perfil de fuzzing y un contrato OpenAPI.'
    return
  }

  isSubmitting.value = true
  submitMessage.value = ''
  
  try {
    socketStore.clearMetrics()
    const result = await fuzzerStore.createFuzzer({
      file: formData.value.file,
      fuzzProfile: formData.value.fuzzProfile
    })
    
    submitStatus.value = 'success'
    submitMessage.value = `¡Prueba iniciada con éxito! Fuzzer ID: ${result.id}`
    
    // Reset form
    formData.value.file = null
    formData.value.fuzzProfile = ''
    selectDefaultProfile(profileOptions.value)
    document.getElementById('contract').value = ''
    
    // Redirigir al monitor inmediatamente para ver los eventos en vivo
    router.push('/fuzzers/monitor')
    
  } catch (error) {
    submitStatus.value = 'error'
    submitMessage.value = `Error: ${error.message}`
  } finally {
    isSubmitting.value = false
  }
}
</script>

<style scoped>
.create-fuzzer-container {
  max-width: 800px;
  margin: 0 auto;
}

.form-wrapper {
  margin-top: 20px;
}

.fuzzer-form {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-group label {
  font-weight: 500;
  color: var(--text-primary);
  font-size: 14px;
}

.glass-input {
  background: rgba(0, 0, 0, 0.2);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  padding: 12px 16px;
  color: var(--text-primary);
  font-family: var(--font-body);
  font-size: 15px;
  transition: all var(--transition-fast);
}

.glass-input:focus {
  outline: none;
  border-color: var(--accent-secondary);
  box-shadow: 0 0 0 2px rgba(96, 165, 250, 0.2);
}

.select-with-action {
  display: flex;
  align-items: center;
  gap: 10px;
}

.glass-select {
  flex: 1;
  background: rgba(0, 0, 0, 0.25);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  padding: 12px 16px;
  color: var(--text-primary);
  font-family: var(--font-body);
  font-size: 15px;
  outline: none;
  cursor: pointer;
  transition: all var(--transition-fast);
}

.glass-select option {
  background: #1c1c28;
  color: #f0f0f5;
}

.glass-select:focus {
  border-color: var(--accent-secondary);
  box-shadow: 0 0 0 2px rgba(96, 165, 250, 0.2);
}

.glass-select:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-refresh-profiles {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  padding: 12px;
  border-radius: var(--radius-sm);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all var(--transition-fast);
}

.btn-refresh-profiles:hover:not(:disabled) {
  border-color: var(--accent-secondary);
  background: rgba(96, 165, 250, 0.1);
}

.btn-refresh-profiles:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.field-hint {
  font-size: 12px;
  color: var(--text-secondary);
}

.field-error {
  font-size: 12px;
  color: var(--accent-danger);
}

.spinning {
  animation: spin 1s linear infinite;
}

/* File Upload Styles */
.file-upload-wrapper {
  position: relative;
  height: 120px;
  border: 2px dashed var(--border-color);
  border-radius: var(--radius-md);
  background: rgba(0, 0, 0, 0.1);
  transition: all var(--transition-fast);
  cursor: pointer;
}

.file-upload-wrapper:hover, .file-upload-wrapper.has-file {
  border-color: var(--accent-secondary);
  background: rgba(96, 165, 250, 0.05);
}

.file-input {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  opacity: 0;
  cursor: pointer;
  z-index: 2;
}

.file-upload-visual {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  color: var(--text-secondary);
  pointer-events: none;
  z-index: 1;
}

.upload-icon {
  width: 32px;
  height: 32px;
  color: var(--accent-secondary);
}

.file-name {
  color: var(--accent-primary);
  font-weight: 500;
  font-size: 16px;
}

/* Buttons and Messages */
.form-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 16px;
}

.btn-primary {
  display: flex;
  align-items: center;
  gap: 8px;
  background: var(--accent-primary);
  color: var(--bg-primary);
  border: none;
  padding: 12px 24px;
  border-radius: var(--radius-sm);
  font-weight: 600;
  font-size: 15px;
  cursor: pointer;
  transition: all var(--transition-fast);
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px var(--accent-primary-glow);
}

.btn-primary:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.icon-sm {
  width: 18px;
  height: 18px;
}

.response-message {
  padding: 16px;
  border-radius: var(--radius-sm);
  font-weight: 500;
  text-align: center;
}

.response-message.success {
  background: var(--accent-primary-glow);
  color: var(--accent-primary);
  border: 1px solid rgba(74, 222, 128, 0.2);
}

.response-message.error {
  background: rgba(248, 113, 113, 0.1);
  color: var(--accent-danger);
  border: 1px solid rgba(248, 113, 113, 0.2);
}

/* Spinner */
.spinner {
  width: 20px;
  height: 20px;
  border: 3px solid rgba(0,0,0,0.3);
  border-radius: 50%;
  border-top-color: var(--bg-primary);
  animation: spin 1s ease-in-out infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
</style>
