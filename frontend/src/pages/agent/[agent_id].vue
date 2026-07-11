<!-- ~/lisa/frontend/frontend/src/pages/agent/[agent_id].vue -->
<template>
  <v-container fluid class="pa-6" v-if="agent">

    <!-- Back -->
    <v-btn variant="text" prepend-icon="mdi-arrow-left" class="mb-4 pl-0" @click="router.push('/agents')">
      All agents
    </v-btn>

    <v-row>
      <!-- LEFT PANEL -->
      <v-col cols="12" md="7">
        <v-card rounded="lg" variant="outlined" class="pa-5">

          <!-- Agent header -->
          <div class="d-flex align-center gap-4 mb-5 pb-5" style="border-bottom: 1px solid rgba(var(--v-border-color), var(--v-border-opacity))">
            <v-avatar color="info" size="48">
              <span class="text-body-1 font-weight-medium">{{ initials }}</span>
            </v-avatar>
            <div class="flex-grow-1">
              <div class="text-h6 font-weight-medium">{{ agent.name }}</div>
              <div class="text-caption font-mono text-medium-emphasis">{{ agent.agent_id }}</div>
            </div>
            <v-chip :color="agent.status === 'active' ? 'success' : 'default'" variant="tonal" size="small">
              <v-icon v-if="agent.status === 'active'" start size="8">mdi-circle</v-icon>
              {{ agent.status }}
            </v-chip>
          </div>

          <!-- Metric cards -->
          <v-row dense class="mb-5">
            <v-col cols="6">
              <div class="metric-card pa-3 rounded-lg">
                <div class="text-h5 font-weight-medium">{{ totalActivities }}</div>
                <div class="text-caption text-medium-emphasis mt-1">total activities</div>
              </div>
            </v-col>
            <v-col cols="6">
              <div class="metric-card pa-3 rounded-lg">
                <div class="text-h5 font-weight-medium">5 min</div>
                <div class="text-caption text-medium-emphasis mt-1">heartbeat interval</div>
              </div>
            </v-col>
            <v-col cols="6">
              <div class="metric-card pa-3 rounded-lg">
                <div class="text-h5 font-weight-medium">{{ agentOS }}</div>
                <div class="text-caption text-medium-emphasis mt-1">OS type</div>
              </div>
            </v-col>
            <v-col cols="6">
              <div class="metric-card pa-3 rounded-lg">
                <div class="text-h5 font-weight-medium">{{ createdDaysAgo }}</div>
                <div class="text-caption text-medium-emphasis mt-1">created</div>
              </div>
            </v-col>
          </v-row>

          <!-- Agent info -->
          <div class="text-overline text-medium-emphasis mb-3">Agent info</div>
          <div class="info-row d-flex justify-space-between align-center py-2">
            <span class="text-caption text-medium-emphasis">Created at</span>
            <span class="text-body-2">{{ formatDate(agent.created_at) }}</span>
          </div>
          <div class="info-row d-flex justify-space-between align-center py-2">
            <span class="text-caption text-medium-emphasis">Last seen</span>
            <span class="text-body-2">{{ formatDate(agent.last_seen) }}</span>
          </div>
          <div class="info-row d-flex justify-space-between align-center py-2">
            <span class="text-caption text-medium-emphasis">Current role</span>
            <v-chip :color="roleColor(agent.agent_role)" size="small" variant="tonal">{{ agent.agent_role || 'user' }}</v-chip>
          </div>
          <div class="info-row d-flex justify-space-between align-center py-2" style="border-bottom: none">
            <span class="text-caption text-medium-emphasis">OS</span>
            <span class="text-body-2">{{ agent.os_type }}</span>
          </div>
          <!-- Recent activity -->
          <div class="text-overline text-medium-emphasis mt-5 mb-3">Recent activity</div>
          <div v-for="act in activities" :key="act.timestamp" class="activity-row d-flex align-center gap-3 py-2">
            <div :class="['activity-dot', act.activity_type === 'heartbeat' ? 'dot-muted' : 'dot-active']"></div>
            <span class="text-caption text-medium-emphasis" style="min-width:140px">{{ formatDateTime(act.timestamp) }}</span>
            <span class="text-body-2 font-mono">{{ act.activity_type }}</span>
          </div>
          <div v-if="activities.length === 0" class="text-caption text-medium-emphasis pa-2">No recent activity</div>

        </v-card>
      </v-col>

      <!-- RIGHT PANEL -->
      <v-col cols="12" md="5">

        <!-- Change role -->
        <v-card rounded="lg" variant="outlined" class="pa-5 mb-4">
          <div class="text-overline text-medium-emphasis mb-3">Change role</div>

          <div class="d-flex justify-space-between align-center pa-3 rounded-lg mb-3" style="background: rgba(var(--v-theme-surface-variant), 0.4)">
            <span class="text-body-2 text-medium-emphasis">Current role</span>
            <v-chip :color="roleColor(agent.agent_role)" size="small" variant="tonal">{{ agent.agent_role || 'user' }}</v-chip>
          </div>

          <v-select
            v-model="selectedRole"
            :items="roleOptions"
            item-title="label"
            item-value="value"
            variant="outlined"
            density="compact"
            hide-details
            :loading="loadingRoles"
            class="mb-3"
          >
            <template #item="{ item, props }">
              <v-list-item v-bind="props">
                <template #append>
                  <v-chip size="x-small" variant="tonal" :color="item.raw.is_builtin ? 'default' : 'success'">
                    {{ item.raw.is_builtin ? 'built-in' : 'custom' }}
                  </v-chip>
                </template>
              </v-list-item>
            </template>
          </v-select>

          <v-btn
            block color="info" variant="outlined"
            append-icon="mdi-arrow-top-right"
            :loading="updating"
            @click="applyRole"
            class="mb-3"
          >
            Apply role change
          </v-btn>

          <v-btn block color="default" variant="tonal" prepend-icon="mdi-plus" @click="goToRoleBuilder">
            Build new role
          </v-btn>

          <v-alert v-if="roleSuccess" type="success" variant="tonal" density="compact" class="mt-3" icon="mdi-check">
            Role updated — agent will switch within 5 min
          </v-alert>
          <v-alert v-if="roleError" type="error" variant="tonal" density="compact" class="mt-3">
            {{ roleError }}
          </v-alert>
        </v-card>

        <!-- Role behaviours -->
        <v-card rounded="lg" variant="outlined" class="pa-5 mb-4">
          <div class="text-overline text-medium-emphasis mb-3">Role behaviours</div>
          <div class="text-body-2 font-weight-medium mb-1">{{ selectedRole }}</div>
          <div class="text-body-2 text-medium-emphasis">{{ selectedRoleDescription }}</div>
        </v-card>

        <!-- Schedule -->
        <v-card rounded="lg" variant="outlined" class="pa-5 mb-4">
          <div class="text-overline text-medium-emphasis mb-3">Schedule</div>

          <div class="d-flex justify-space-between align-center pa-3 rounded-lg mb-3"
               style="background: rgba(var(--v-theme-surface-variant), 0.4)">
            <span class="text-body-2 text-medium-emphasis">Current schedule</span>
            <v-chip size="small" variant="tonal" color="info">
              {{ agent.schedule?.name || 'Default schedule' }}
            </v-chip>
          </div>

          <v-select
            v-model="selectedScheduleId"
            :items="scheduleOptions"
            item-title="label"
            item-value="value"
            variant="outlined"
            density="compact"
            hide-details
            :loading="loadingSchedules"
            class="mb-3"
          />

          <v-btn
            block color="info" variant="outlined"
            append-icon="mdi-arrow-top-right"
            :loading="updatingSchedule"
            @click="applySchedule"
          >
            Apply schedule
          </v-btn>

          <v-alert v-if="scheduleSuccess" type="success" variant="tonal" density="compact" class="mt-3" icon="mdi-check">
            Schedule updated — agent will switch within 5 min
          </v-alert>
        </v-card>

        <!-- Break Time -->
        <v-card rounded="lg" variant="outlined" class="pa-5 mb-4">
          <div class="text-overline text-medium-emphasis mb-3">Break Time</div>

          <div class="d-flex justify-space-between align-center pa-3 rounded-lg mb-3"
               style="background: rgba(var(--v-theme-surface-variant), 0.4)">
            <span class="text-body-2 text-medium-emphasis">Current break</span>
            <v-chip size="small" variant="tonal" color="warning">
              {{ agent.break_time?.name || 'None' }}
            </v-chip>
          </div>

          <v-select
            v-model="selectedBreakId"
            :items="breakOptions"
            item-title="label"
            item-value="value"
            variant="outlined"
            density="compact"
            hide-details
            :loading="loadingBreaks"
            class="mb-3"
          />

          <v-btn
            block color="info" variant="outlined"
            append-icon="mdi-arrow-top-right"
            :loading="updatingBreak"
            @click="applyBreak"
          >
            Apply break time
          </v-btn>

          <v-alert v-if="breakSuccess" type="success" variant="tonal" density="compact" class="mt-3" icon="mdi-check">
            Break time updated — agent will switch within 5 min
          </v-alert>
        </v-card>

        <!-- Activity Interval -->
        <v-card rounded="lg" variant="outlined" class="pa-5 mb-4">
          <div class="text-overline text-medium-emphasis mb-3">Activity Interval</div>

          <div class="d-flex justify-space-between align-center pa-3 rounded-lg mb-3"
               style="background: rgba(var(--v-theme-surface-variant), 0.4)">
            <span class="text-body-2 text-medium-emphasis">Current interval</span>
            <v-chip size="small" variant="tonal" color="info">
              {{ agent.activity_interval_min || 120 }}s – {{ agent.activity_interval_max || 300 }}s
            </v-chip>
          </div>

          <div class="d-flex gap-2 mb-3">
            <v-text-field
              v-model.number="selectedIntervalMin"
              label="Min (seconds)"
              type="number"
              :min="1"
              variant="outlined"
              density="compact"
              hide-details
            />
            <v-text-field
              v-model.number="selectedIntervalMax"
              label="Max (seconds)"
              type="number"
              :min="1"
              variant="outlined"
              density="compact"
              hide-details
            />
          </div>

          <v-btn
            block color="info" variant="outlined"
            append-icon="mdi-arrow-top-right"
            :loading="updatingInterval"
            @click="applyInterval"
          >
            Apply interval
          </v-btn>

          <v-alert v-if="intervalSuccess" type="success" variant="tonal" density="compact" class="mt-3" icon="mdi-check">
            Interval updated — agent will apply within 5 min
          </v-alert>
        </v-card>

        <!-- Activity breakdown -->
        <v-card rounded="lg" variant="outlined" class="pa-5">
          <div class="text-overline text-medium-emphasis mb-3">Activity breakdown</div>
          <div
            v-for="(count, type) in activityBreakdown" :key="type"
            class="d-flex justify-space-between align-center py-2"
            style="border-bottom: 1px solid rgba(var(--v-border-color), var(--v-border-opacity))"
          >
            <span class="text-body-2 font-mono">{{ type }}</span>
            <span class="text-body-2 text-medium-emphasis">{{ count }}</span>
          </div>
          <div v-if="Object.keys(activityBreakdown).length === 0" class="text-caption text-medium-emphasis">No activities yet</div>
        </v-card>

      </v-col>
    </v-row>
  </v-container>

  <v-container v-else class="pa-6 text-center">
    <v-progress-circular indeterminate color="info" class="ma-8" />
  </v-container>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const API    = 'http://localhost:8000/api'
const route  = useRoute()
const router = useRouter()

const agent        = ref(null)
const activities   = ref([])
const selectedRole = ref('user')
const updating     = ref(false)
const roleSuccess  = ref(false)
const roleError    = ref('')
const roleOptions  = ref([])
const allRoleDefs  = ref([])
const loadingRoles = ref(false)

const selectedScheduleId  = ref(null)
const scheduleOptions     = ref([])
const loadingSchedules    = ref(false)
const updatingSchedule    = ref(false)
const scheduleSuccess     = ref(false)

const selectedBreakId = ref(null)
const breakOptions    = ref([])
const loadingBreaks   = ref(false)
const updatingBreak   = ref(false)
const breakSuccess    = ref(false)

const selectedIntervalMin = ref(null)
const selectedIntervalMax = ref(null)
const updatingInterval    = ref(false)
const intervalSuccess     = ref(false)

let intervalId = null

const builtinDescriptions = {
  user:  'Email (read/send), Word documents, Excel spreadsheets, SMB file share access, web browsing, idle periods',
  dev:   'VS Code, PowerShell git/python commands, web browsing (GitHub, Stack Overflow), Word documentation, SMB access, email',
  admin: 'PowerShell commands, CMD commands, registry read/write, RDP connections, SMB access, scheduled tasks, web browsing',
}

const agentOS = computed(() => {
  if (!agent.value) return '—'
  const os = (agent.value.os_type || '').toLowerCase()
  if (os.includes('windows')) return 'Windows'
  if (os.includes('linux'))   return 'Linux'
  return agent.value.os_type
})

const osTypeParam = computed(() =>
  agentOS.value === 'Windows' ? 'windows' : 'linux'
)

const selectedRoleDescription = computed(() => {
  const found = allRoleDefs.value.find(r => r.name === selectedRole.value)
  if (found?.description) return found.description
  return builtinDescriptions[selectedRole.value] || ''
})

const initials = computed(() => {
  if (!agent.value) return ''
  return agent.value.name.split('-').map(w => w[0]).join('').slice(0, 2).toUpperCase()
})

const totalActivities = computed(() => activities.value.length)

const createdDaysAgo = computed(() => {
  if (!agent.value?.created_at) return '—'
  const days = Math.floor((Date.now() - new Date(agent.value.created_at)) / 86400000)
  return days === 0 ? 'today' : `${days} days`
})

const activityBreakdown = computed(() => {
  const counts = {}
  activities.value.forEach(a => {
    counts[a.activity_type] = (counts[a.activity_type] || 0) + 1
  })
  return Object.fromEntries(Object.entries(counts).sort((a, b) => b[1] - a[1]))
})

async function fetchAgent() {
  try {
    const res  = await fetch(`${API}/agents/${route.params.agent_id}/activities?limit=20`)
    const data = await res.json()
    agent.value           = data
    activities.value      = data.activities || []
    selectedRole.value    = data.agent_role || 'user'
    selectedScheduleId.value = data.schedule?.id || null
    selectedBreakId.value    = data.break_time?.id || null
    selectedIntervalMin.value = data.activity_interval_min || null
    selectedIntervalMax.value = data.activity_interval_max || null
    await fetchRoles()
    await fetchSchedules()
    await fetchBreaks()
  } catch (err) {
    console.error('Failed to fetch agent:', err)
  }
}

async function fetchRoles() {
  loadingRoles.value = true
  try {
    const res  = await fetch(`${API}/role-definitions?os_type=${osTypeParam.value}`)
    const data = await res.json()
    allRoleDefs.value = data

    const builtin = data.filter(r => r.is_builtin)
    const custom  = data.filter(r => !r.is_builtin)

    const builtinNames     = builtin.map(r => r.name)
    const fallbackBuiltins = ['user', 'dev', 'admin']
      .filter(n => !builtinNames.includes(n))
      .map(n => ({ label: `${n} — built-in`, value: n, is_builtin: true }))

    roleOptions.value = [
      ...builtin.map(r => ({ label: `${r.name} — built-in`, value: r.name, is_builtin: true })),
      ...fallbackBuiltins,
      ...custom.map(r => ({ label: `${r.name} — custom`, value: r.name, is_builtin: false })),
    ]
  } catch {
    roleOptions.value = [
      { label: 'user — built-in',  value: 'user',  is_builtin: true },
      { label: 'dev — built-in',   value: 'dev',   is_builtin: true },
      { label: 'admin — built-in', value: 'admin', is_builtin: true },
    ]
  } finally {
    loadingRoles.value = false
  }
}

async function fetchSchedules() {
  loadingSchedules.value = true
  try {
    const res  = await fetch(`${API}/schedules`)
    const data = await res.json()
    scheduleOptions.value = [
      { label: 'None — use default schedule', value: null },
      ...data.map(s => ({ label: s.name, value: s.id }))
    ]
  } catch (err) {
    console.error('Failed to fetch schedules:', err)
  } finally {
    loadingSchedules.value = false
  }
}

async function fetchBreaks() {
  loadingBreaks.value = true
  try {
    const res  = await fetch(`${API}/break-times`)
    const data = await res.json()
    breakOptions.value = [
      { label: 'None', value: null },
      ...data.map(b => ({ label: `${b.name} (${b.break_start}–${b.break_end})`, value: b.id }))
    ]
  } catch (err) {
    console.error('Failed to fetch break times:', err)
  } finally {
    loadingBreaks.value = false
  }
}

async function applyBreak() {
  updatingBreak.value = true
  breakSuccess.value  = false
  try {
    const res = await fetch(`${API}/agents/${route.params.agent_id}/break`, {
      method:  'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body:    JSON.stringify({ break_id: selectedBreakId.value })
    })
    if (!res.ok) throw new Error()
    const assigned = breakOptions.value.find(b => b.value === selectedBreakId.value)
    if (agent.value) {
      agent.value.break_time = selectedBreakId.value
        ? { id: selectedBreakId.value, name: assigned?.label }
        : null
    }
    breakSuccess.value = true
    setTimeout(() => { breakSuccess.value = false }, 5000)
  } catch {
    console.error('Failed to update break time')
  } finally {
    updatingBreak.value = false
  }
}

async function applyRole() {
  updating.value    = true
  roleSuccess.value = false
  roleError.value   = ''
  try {
    const res = await fetch(`${API}/agents/${route.params.agent_id}/role`, {
      method:  'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body:    JSON.stringify({ agent_role: selectedRole.value })
    })
    if (!res.ok) throw new Error(await res.text())
    agent.value.agent_role = selectedRole.value
    roleSuccess.value = true
    setTimeout(() => { roleSuccess.value = false }, 5000)
  } catch {
    roleError.value = 'Failed to update role. Try again.'
    setTimeout(() => { roleError.value = '' }, 5000)
  } finally {
    updating.value = false
  }
}

async function applySchedule() {
  updatingSchedule.value = true
  scheduleSuccess.value  = false
  try {
    const res = await fetch(`${API}/agents/${route.params.agent_id}/schedule`, {
      method:  'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body:    JSON.stringify({ schedule_id: selectedScheduleId.value })
    })
    if (!res.ok) throw new Error()
    const assigned = scheduleOptions.value.find(s => s.value === selectedScheduleId.value)
    if (agent.value) {
      agent.value.schedule = selectedScheduleId.value
        ? { id: selectedScheduleId.value, name: assigned?.label }
        : null
    }
    scheduleSuccess.value = true
    setTimeout(() => { scheduleSuccess.value = false }, 5000)
  } catch {
    console.error('Failed to update schedule')
  } finally {
    updatingSchedule.value = false
  }
}

async function applyInterval() {
  updatingInterval.value = true
  intervalSuccess.value  = false
  try {
    const res = await fetch(`${API}/agents/${route.params.agent_id}/interval`, {
      method:  'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body:    JSON.stringify({
        activity_interval_min: selectedIntervalMin.value,
        activity_interval_max: selectedIntervalMax.value
      })
    })
    if (!res.ok) throw new Error()
    if (agent.value) {
      agent.value.activity_interval_min = selectedIntervalMin.value
      agent.value.activity_interval_max = selectedIntervalMax.value
    }
    intervalSuccess.value = true
    setTimeout(() => { intervalSuccess.value = false }, 5000)
  } catch {
    console.error('Failed to update interval')
  } finally {
    updatingInterval.value = false
  }
}

function goToRoleBuilder() {
  router.push(`/roles/new?os=${osTypeParam.value}&from=${route.params.agent_id}`)
}

function roleColor(role) {
  return { user: 'info', dev: 'success', admin: 'warning' }[role] || 'success'
}

function formatDate(ts) {
  if (!ts) return '—'
  return new Date(ts + 'Z').toLocaleString('sv-SE').slice(0, 16).replace('T', ' ')
}

function formatDateTime(ts) {
  if (!ts) return '—'
  return new Date(ts + 'Z').toLocaleString('sv-SE').slice(0, 19).replace('T', ' ')
}

watch(() => route.params.agent_id, () => {
  agent.value           = null
  activities.value      = []
  roleOptions.value     = []
  allRoleDefs.value     = []
  selectedRole.value    = 'user'
  selectedScheduleId.value = null
  scheduleOptions.value = []
  selectedBreakId.value = null
  breakOptions.value    = []
  selectedIntervalMin.value = null
  selectedIntervalMax.value = null
  fetchAgent()
})

onMounted(() => {
  fetchAgent()
  intervalId = setInterval(fetchAgent, 30_000)
})

onUnmounted(() => clearInterval(intervalId))
</script>

<style scoped>
.font-mono { font-family: monospace; font-size: 12px; }
.metric-card { background: rgba(var(--v-theme-surface-variant), 0.4); }
.info-row { border-bottom: 1px solid rgba(var(--v-border-color), var(--v-border-opacity)); }
.activity-row { border-bottom: 1px solid rgba(var(--v-border-color), var(--v-border-opacity)); }
.activity-dot { width: 6px; height: 6px; border-radius: 50%; flex-shrink: 0; }
.dot-active { background: rgb(var(--v-theme-info)); }
.dot-muted { background: rgba(var(--v-border-color), 0.5); border: 1px solid rgba(var(--v-border-color), var(--v-border-opacity)); }
</style>
