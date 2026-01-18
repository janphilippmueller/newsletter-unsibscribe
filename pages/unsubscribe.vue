<template>
  <div class="container">
    <div class="card">
      <h1>Newsletter Abmeldung</h1>
      <p class="subtitle">{{ email }}</p>

      <div v-if="loading" class="loading">
        Lade Newsletter...
      </div>

      <div v-if="error" class="error">
        {{ error }}
      </div>

      <div v-if="success" class="success">
        {{ success }}
      </div>

      <div v-if="!loading && !success && newsletters.length === 0" class="empty-state">
        <svg viewBox="0 0 24 24" fill="currentColor">
          <path d="M20 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z"/>
        </svg>
        <p>Keine Newsletter-Abonnements gefunden.</p>
      </div>

      <div v-if="!loading && !success && newsletters.length > 0">
        <div class="newsletter-list">
          <div 
            v-for="newsletter in newsletters" 
            :key="newsletter.id"
            :class="['newsletter-item', { disabled: unsubscribeAll }]"
          >
            <div class="newsletter-header" @click="toggleNewsletter(newsletter.id)">
              <input 
                type="checkbox" 
                :checked="selectedNewsletters.includes(newsletter.id)"
                :disabled="unsubscribeAll"
                @click.stop
                @change="toggleNewsletter(newsletter.id)"
              >
              <div class="newsletter-info">
                <div class="newsletter-title">{{ newsletter.title }}</div>
                <div class="newsletter-description">{{ newsletter.description }}</div>
              </div>
            </div>
          </div>
        </div>

        <div class="unsubscribe-all">
          <label>
            <input 
              type="checkbox" 
              v-model="unsubscribeAll"
              @change="onUnsubscribeAllChange"
            >
            <span>Von allen zukünftigen Newslettern abmelden</span>
          </label>
          <div class="unsubscribe-all-note">
            Sie werden von allen aktuellen und zukünftigen Newslettern abgemeldet.
          </div>
        </div>

        <div class="button-group">
          <button class="btn-cancel" @click="cancel">
            Abbrechen
          </button>
          <button 
            class="btn-unsubscribe" 
            @click="unsubscribe"
            :disabled="!canUnsubscribe"
          >
            Abmelden
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
const email = ref(route.query.email as string || '')
const groupId = ref(route.query.groupId as string || '')
const newsletters = ref<Array<{ id: number; title: string; description: string }>>([])
const selectedNewsletters = ref<number[]>([])
const unsubscribeAll = ref(false)
const loading = ref(true)
const error = ref<string | null>(null)
const success = ref<string | null>(null)

const API_BASE = 'https://lecmoqjxqccfwjvtfajr.supabase.co/functions/v1/newsletterUnsubscribe'

const canUnsubscribe = computed(() => {
  return unsubscribeAll.value || selectedNewsletters.value.length > 0
})

onMounted(async () => {
  await loadNewsletters()
})

async function loadNewsletters() {
  try {
    loading.value = true
    error.value = null

    const response = await $fetch(`${API_BASE}/api/newsletters?email=${encodeURIComponent(email.value)}`)
    const newsletterIds = response as Array<{ groupId: number }>

    const detailsPromises = newsletterIds.map(async (item) => {
      return await $fetch(`${API_BASE}/api/newsletter-details?groupId=${item.groupId}`)
    })
    newsletters.value = await Promise.all(detailsPromises) as Array<{ id: number; title: string; description: string }>

    if (groupId.value) {
      const groupIdNum = parseInt(groupId.value)
      if (newsletters.value.some(n => n.id === groupIdNum)) {
        selectedNewsletters.value = [groupIdNum]
      }
    }
  } catch (err: any) {
    error.value = err.message || 'Fehler beim Laden der Newsletter'
  } finally {
    loading.value = false
  }
}

function toggleNewsletter(id: number) {
  if (unsubscribeAll.value) return
  
  const index = selectedNewsletters.value.indexOf(id)
  if (index > -1) {
    selectedNewsletters.value.splice(index, 1)
  } else {
    selectedNewsletters.value.push(id)
  }
}

function onUnsubscribeAllChange() {
  if (unsubscribeAll.value) {
    selectedNewsletters.value = []
  }
}

function cancel() {
  window.close()
}

async function unsubscribe() {
  try {
    loading.value = true
    error.value = null

    const response = await $fetch(`${API_BASE}/api/unsubscribe`, {
      method: 'POST',
      body: {
        email: email.value,
        groupIds: unsubscribeAll.value ? newsletters.value.map(n => n.id) : selectedNewsletters.value,
        unsubscribeFromAll: unsubscribeAll.value
      }
    })

    success.value = (response as any).message

    setTimeout(() => {
      window.close()
    }, 3000)
  } catch (err: any) {
    error.value = err.message || 'Fehler beim Abmelden'
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.container {
  margin: 0;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.1);
  max-width: 600px;
  width: 100%;
  padding: 40px;
}

h1 {
  color: #333;
  margin-bottom: 10px;
  font-size: 28px;
}

.subtitle {
  color: #666;
  margin-bottom: 30px;
  font-size: 14px;
}

.loading {
  text-align: center;
  padding: 40px;
  color: #666;
}

.error {
  background: #fee;
  border: 1px solid #fcc;
  color: #c33;
  padding: 15px;
  border-radius: 6px;
  margin-bottom: 20px;
}

.success {
  background: #efe;
  border: 1px solid #cfc;
  color: #363;
  padding: 15px;
  border-radius: 6px;
  margin-bottom: 20px;
}

.newsletter-list {
  margin-bottom: 30px;
}

.newsletter-item {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 15px;
  margin-bottom: 12px;
  transition: all 0.2s;
}

.newsletter-item:hover {
  border-color: #667eea;
  background: #f9f9ff;
}

.newsletter-item.disabled {
  opacity: 0.6;
  pointer-events: none;
}

.newsletter-header {
  display: flex;
  align-items: center;
  cursor: pointer;
}

.newsletter-header input[type="checkbox"] {
  margin-right: 12px;
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.newsletter-info {
  flex: 1;
}

.newsletter-title {
  font-weight: 600;
  color: #333;
  margin-bottom: 4px;
}

.newsletter-description {
  color: #666;
  font-size: 14px;
}

.unsubscribe-all {
  background: #fff9e6;
  border: 2px solid #ffd700;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 30px;
}

.unsubscribe-all label {
  display: flex;
  align-items: center;
  cursor: pointer;
  font-weight: 500;
  color: #333;
}

.unsubscribe-all input[type="checkbox"] {
  margin-right: 12px;
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.unsubscribe-all-note {
  margin-top: 10px;
  font-size: 13px;
  color: #666;
  padding-left: 32px;
}

.button-group {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
}

button {
  padding: 12px 24px;
  border-radius: 6px;
  border: none;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-cancel {
  background: #f5f5f5;
  color: #666;
}

.btn-cancel:hover:not(:disabled) {
  background: #e0e0e0;
}

.btn-unsubscribe {
  background: #667eea;
  color: white;
}

.btn-unsubscribe:hover:not(:disabled) {
  background: #5568d3;
}

.empty-state {
  text-align: center;
  padding: 40px;
  color: #666;
}

.empty-state svg {
  width: 80px;
  height: 80px;
  margin-bottom: 20px;
  opacity: 0.3;
}
</style>
