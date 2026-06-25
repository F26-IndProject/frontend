<template>
  <v-container fluid class="pa-6">

    <!-- Header -->
    <div class="d-flex align-center justify-space-between mb-6">
      <div>
        <h1 class="text-h5 font-weight-medium">{{ pageTitle }}</h1>
        <p class="text-body-2 text-medium-emphasis mt-1">{{ pageSubtitle }}</p>
      </div>
    </div>

    <!-- Metric cards -->
    <v-row class="mb-6" dense>
      <v-col cols="3">
        <v-card rounded="lg" variant="tonal" color="surface-variant" class="pa-4">
          <div class="text-h4 font-weight-medium">{{ filteredAgents.length }}</div>
          <div class="text-caption text-medium-emphasis mt-1">total agents</div>
        </v-card>
      </v-col>
      <v-col cols="3">
        <v-card rounded="lg" variant="tonal" color="success" class="pa-4">
          <div class="text-h4 font-weight-medium">{{ activeCount }}</div>
          <div class="text-caption text-medium-emphasis mt-1">active</div>
        </v-card>
      </v-col>
      <v-col cols="3">
        <v-card rounded="lg" variant="tonal" color="surface-variant" class="pa-4">
          <div class="text-h4 font-weight-medium">{{ inactiveCount }}</div>
          <div class="text-caption text-medium-emphasis mt-1">inactive</div>
        </v-card>
      </v-col>
      <v-col cols="3">
        <v-card rounded="lg" variant="tonal" color="info" class="pa-4">
          <div class="text-h4 font-weight-medium">5 min</div>
          <div class="text-caption text-medium-emphasis mt-1">heartbeat interval</div>
        </v-card>
      </v-col>
    </v-row>

    <!-- Search and filters -->
    <div class="d-flex gap-3 mb-4 align-center">
      <v-text-field
        v-model="search"
        prepend-inner-icon="mdi-magnify"
        placeholder="Search agents by name or ID..."
        variant="outlined"
        density="compact"
        hide-details
        style="max-width: 400px"
      />
      <v-btn-toggle v-model="statusFilter" mandatory variant="outlined" density="compact">
        <v-btn value="all">All</v-btn>
        <v-btn value="active">Active</v-btn>
        <v-btn value="inactive">Inactive</v-btn>
      </v-btn-toggle>
    </div>

    <!-- Agents table -->
    <v-card rounded="lg" variant="outlined">
      <v-table>
        <thead>
          <tr>
            <th class="text-overline text-medium-emphasis">Agent</th>
            <th class="text-overline text-medium-emphasis">OS</th>
            <th class="text-overline text-medium-emphasis">Status</th>
            <th class="text-overline text-medium-emphasis">Role</th>
            <th class="text-overline text-medium-emphasis">Last seen</th>
            <th></th>
          </tr>
        </thead>
        <tbody>
          <tr
            v-for="agent in filteredAgents"
            :key="agent.agent_id"
            @click="goToAgent(agent.agent_id)"
            style="cursor: pointer;"
            class="agent-row"
          >
            <td>
              <div class="font-weight-medium">{{ agent.name }}</div>
              <div class="text-caption text-medium-emphasis font-mono">{{ agent.agent_id }}</div>
            </td>
            <td>
              <div class="d-flex align-center gap-1">
                <v-icon
                  size="16"
                  :icon="isWindows(agent.os_type) ? 'mdi-microsoft-windows' : 'mdi-linux'"
                />
                <span class="text-body-2">{{ agent.os_type }}</span>
              </div>
            </td>
            <td>
              <v-chip
                :color="isActive(agent.status) ? 'success' : 'default'"
                size="small"
                variant="tonal"
              >
                <v-icon v-if="isActive(agent.status)" start size="8">mdi-circle</v-icon>
                {{ agent.status }}
              </v-chip>
            </td>
            <td>
              <v-chip
                :color="roleColor(agent.agent_role || agent.role)"
                size="small"
                variant="tonal"
              >
                {{ agent.agent_role || agent.role || 'user' }}
              </v-chip>
            </td>
            <td class="text-body-2 text-medium-emphasis">{{ formatLastSeen(agent.last_seen) }}</td>
            <td>
              <div class="d-flex gap-1">
                <v-btn
                  size="small"
                  variant="outlined"
                  append-icon="mdi-arrow-top-right"
                  @click.stop="goToAgent(agent.agent_id)"
                >
                  View
                </v-btn>
                <v-btn
                  size="small"
                  variant="text"
                  color="error"
                  icon="mdi-delete-outline"
                  :loading="deletingId === agent.agent_id"
                  @click.stop="confirmAgent = agent"
                />
              </div>
            </td>
          </tr>
          <tr v-if="filteredAgents.length === 0">
            <td colspan="6" class="text-center pa-8 text-medium-emphasis">
              No agents found
            </td>
          </tr>
        </tbody>
      </v-table>
    </v-card>


    <!-- Delete confirmation dialog -->
    <v-dialog v-model="confirmAgent" max-width="420" persistent>
      <v-card rounded="lg" v-if="confirmAgent">
        <v-card-title class="text-body-1 font-weight-medium pa-5 pb-2">
          Delete agent?
        </v-card-title>
        <v-card-text class="pa-5 pt-1 text-body-2 text-medium-emphasis">
          This will permanently remove <strong>{{ confirmAgent.name }}</strong>
          and all its activity history. The agent will re-register automatically
          if it connects again.
        </v-card-text>
        <v-card-actions class="pa-4 pt-0">
          <v-spacer />
          <v-btn variant="text" @click="confirmAgent = null">Cancel</v-btn>
          <v-btn
            color="error"
            variant="tonal"
            :loading="deletingId === confirmAgent.agent_id"
            @click="deleteAgent(confirmAgent)"
          >
            Delete
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

  </v-container>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue'
import { useRouter, useRoute } from 'vue-router'

const API    = 'http://localhost:8000/api'
const router = useRouter()
const route  = useRoute()

const allAgents    = ref([])
const search       = ref('')
const statusFilter = ref('all')
const deletingId   = ref(null)
const confirmAgent = ref(null)   // agent object pending delete confirmation
let intervalId = null

const osFilter = computed(() => route.query.os || null)

const pageTitle = computed(() => {
  if (osFilter.value === 'windows') return 'Windows Agents'
  if (osFilter.value === 'linux')   return 'Linux Agents'
  return 'Agents'
})

const pageSubtitle = computed(() => {
  if (osFilter.value === 'windows') return 'All Windows agents across the cyber range'
  if (osFilter.value === 'linux')   return 'All Linux agents across the cyber range'
  return 'All registered LISA agents across the cyber range'
})

function isWindows(os_type) {
  return (os_type || '').toLowerCase().includes('windows')
}

function isActive(status) {
  return (status || '').toLowerCase() === 'active'
}

const filteredAgents = computed(() => {
  return allAgents.value.filter(agent => {
    const matchesSearch = !search.value ||
      agent.name.toLowerCase().includes(search.value.toLowerCase()) ||
      agent.agent_id.toLowerCase().includes(search.value.toLowerCase())
    const matchesStatus = statusFilter.value === 'all' ||
      (statusFilter.value === 'active'   &&  isActive(agent.status)) ||
      (statusFilter.value === 'inactive' && !isActive(agent.status))
    const matchesOS = !osFilter.value ||
      (osFilter.value === 'windows' &&  isWindows(agent.os_type)) ||
      (osFilter.value === 'linux'   && !isWindows(agent.os_type))
    return matchesSearch && matchesStatus && matchesOS
  })
})

const activeCount   = computed(() => filteredAgents.value.filter(a => isActive(a.status)).length)
const inactiveCount = computed(() => filteredAgents.value.filter(a => !isActive(a.status)).length)

async function fetchAgents() {
  try {
    // /api/agents/active has role + active status but NO os_type
    // /api/agents has os_type but no agent_role
    // Merge both to get complete agent data
    const [activeRes, listRes] = await Promise.all([
      fetch(`${API}/agents/active?threshold_minutes=30`),
      fetch(`${API}/agents?limit=100`)
    ])
    const activeData = await activeRes.json()
    const listData   = await listRes.json()

    // Build os_type lookup from /api/agents
    const osTypeMap = {}
    for (const a of (listData || [])) {
      osTypeMap[a.agent_id] = a.os_type
    }

    const combined = {}

    // Active agents — add os_type from /api/agents
    for (const a of (activeData.agents || [])) {
      combined[a.agent_id] = {
        ...a,
        os_type:    osTypeMap[a.agent_id] || '',
        agent_role: a.role || 'user',
        status:     'active'
      }
    }

    // Inactive agents — those in /api/agents but not active
    for (const a of (listData || [])) {
      if (!combined[a.agent_id]) {
        combined[a.agent_id] = {
          ...a,
          agent_role: 'user',
          status:     'inactive'
        }
      }
    }

    allAgents.value = Object.values(combined)
  } catch (err) {
    console.error('Failed to fetch agents:', err)
  }
}

watch(() => route.query.os, () => {
  search.value = ''
  statusFilter.value = 'all'
})

async function deleteAgent(agent) {
  deletingId.value = agent.agent_id
  try {
    const res = await fetch(`${API}/agents/${agent.agent_id}`, { method: 'DELETE' })
    if (!res.ok) throw new Error('Delete failed')
    allAgents.value = allAgents.value.filter(a => a.agent_id !== agent.agent_id)
  } catch (err) {
    console.error('Delete failed:', err)
  } finally {
    deletingId.value  = null
    confirmAgent.value = null
  }
}

function goToAgent(id) {
  router.push(`/agent/${id}`)
}

function roleColor(role) {
  const colors = { user: 'info', dev: 'success', admin: 'warning' }
  return colors[role] || 'info'
}

function formatLastSeen(ts) {
  if (!ts) return 'never'
  const diff = Math.floor((Date.now() - new Date(ts + 'Z')) / 1000)
  if (diff < 60) return `${diff}s ago`
  if (diff < 3600) return `${Math.floor(diff / 60)} min ago`
  if (diff < 86400) return `${Math.floor(diff / 3600)} hr ago`
  return new Date(ts + 'Z').toLocaleDateString()
}

onMounted(() => {
  fetchAgents()
  intervalId = setInterval(fetchAgents, 30_000)
})

onUnmounted(() => clearInterval(intervalId))
</script>

<style scoped>
.agent-row:hover { background: rgba(var(--v-theme-surface-variant), 0.3); }
.font-mono { font-family: monospace; }
</style>
