<template>
  <div v-if="agentInformation.agent">
    <p><strong>ID:</strong> {{ agentInformation.agent.agent_id }}</p>
    <p><strong>Name:</strong> {{ agentInformation.agent.name }}</p>
    <p><strong>OS:</strong> {{ agentInformation.agent.os_type }}</p>
    <p><strong>Status:</strong> {{ agentInformation.agent.status }}</p>
    <p><strong>Template:</strong> {{ agentInformation.agent.template }}</p>
    <p><strong>Created at:</strong> {{ agentInformation.agent.created_at }}</p>
    <p><strong>Last seen:</strong> {{ agentInformation.agent.last_seen || 'NA' }}</p>
    <v-divider/>
    <div>
      <strong>Recent activity:</strong>
      <div v-if="recentActivities.length !== 0">
        <div v-for="activity in recentActivities" :key="activity.id">
          {{ activity.timestamp }} — {{ activity.type }} — {{ activity.data.application || activity.data.command || '' }}
        </div>
      </div>
      <div v-else>no activity detected</div>
    </div>
  </div>
  <div v-else>
    Loading agent information...
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const agentInformation = ref({})
const recentActivities = ref([])
let intervalId = null

async function fetchAgentStatus() {
  try {
    const res = await fetch(`http://localhost:8000/api/agents/${route.params.agent_id}/status`)
    if (!res.ok) {
      console.error('Failed to fetch agent status')
      return
    }
    const data = await res.json()
    agentInformation.value = data
    recentActivities.value = data.recent_activities || []
  } catch (error) {
    console.error(error)
  }
}

onMounted(() => {
  fetchAgentStatus()
  intervalId = setInterval(fetchAgentStatus, 30_000)
})

onUnmounted(() => {
  clearInterval(intervalId)
})
</script>
