<!-- ~/lisa/frontend/frontend/src/pages/role-builder/index.vue -->
<template>
  <v-container fluid class="pa-6">

    <!-- Page header -->
    <div class="d-flex align-center justify-space-between mb-6">
      <div>
        <div class="d-flex align-center gap-2">
          <v-icon size="20" :color="osType === 'windows' ? 'info' : 'success'">
            {{ osType === 'windows' ? 'mdi-microsoft-windows' : 'mdi-linux' }}
          </v-icon>
          <span class="text-h6 font-weight-medium">
            {{ osType === 'windows' ? 'Windows' : 'Linux' }} Custom Roles
          </span>
        </div>
        <div class="text-caption text-medium-emphasis mt-1">
          Manage custom roles for {{ osType }} agents
        </div>
      </div>
      <v-btn color="info" variant="outlined" prepend-icon="mdi-plus" @click="showBuilder = !showBuilder">
        Add new custom role
      </v-btn>
    </div>

    <!-- ── BUILDER FORM ── -->
    <v-expand-transition>
      <v-card v-if="showBuilder" rounded="lg" variant="outlined" class="mb-6 pa-5">
        <div class="d-flex align-center justify-space-between mb-4">
          <div class="text-overline text-medium-emphasis">{{ editingRole ? 'Edit role' : 'New role' }}</div>
          <v-btn size="small" variant="text" icon="mdi-close" @click="cancelBuilder" />
        </div>

        <!-- Role name + description -->
        <v-row dense class="mb-4">
          <v-col cols="12" md="4">
            <v-text-field v-model="roleName" label="Role name" placeholder="e.g. Sysadmin" variant="outlined" density="compact" hide-details />
          </v-col>
          <v-col cols="12" md="8">
            <v-text-field v-model="roleDescription" label="Description" placeholder="e.g. Simulates IT sysadmin behaviour" variant="outlined" density="compact" hide-details />
          </v-col>
        </v-row>

        <!-- Selected actions header -->
        <div class="d-flex align-center justify-space-between mb-3">
          <div class="text-caption text-medium-emphasis text-uppercase font-weight-medium">Selected actions</div>
          <v-chip size="small" variant="tonal" color="info">{{ selectedActions.length }} / {{ availableCatalogue.length }}</v-chip>
        </div>

        <!-- Empty state -->
        <div v-if="selectedActions.length === 0" class="text-center py-6 rounded-lg mb-3" style="border: 1px dashed rgba(var(--v-border-color), var(--v-border-opacity))">
          <v-icon size="32" color="medium-emphasis" class="mb-2">mdi-playlist-plus</v-icon>
          <div class="text-body-2 text-medium-emphasis">No actions added yet — click Add action below</div>
        </div>

        <!-- Action cards -->
        <div v-for="action in selectedActions" :key="action.key" class="action-card pa-4 rounded-lg mb-3">
          <div class="d-flex align-start justify-space-between gap-3">
            <div class="flex-grow-1">
              <div class="d-flex align-center gap-2 mb-1">
                <v-icon size="16" color="medium-emphasis">{{ action.icon }}</v-icon>
                <span class="text-body-2 font-weight-medium">{{ action.label }}</span>
                <v-chip size="x-small" variant="tonal" :color="osPillColor(action.os)">{{ action.os }}</v-chip>
              </div>
              <div class="text-caption text-medium-emphasis mb-2">{{ action.description }}</div>

              <!-- Generic params (URLs, commands, recipients, etc.) -->
              <div v-if="action.hasParams" class="d-flex flex-wrap align-center gap-1 mb-2">
                <v-chip
                  v-for="param in action.params" :key="param"
                  size="small" variant="outlined" closable class="font-mono"
                  @click:close="removeParam(action, param)"
                >{{ param }}</v-chip>
                <v-btn v-if="!action.addingParam" size="x-small" variant="tonal" prepend-icon="mdi-plus" @click="action.addingParam = true">add</v-btn>
                <div v-if="action.addingParam" class="d-flex align-center gap-1" style="min-width:220px">
                  <v-select
                    v-if="action.key === 'open_app'"
                    v-model="action.newParamValue"
                    :items="APP_NAMES"
                    variant="outlined" density="compact" hide-details
                    placeholder="Select app"
                    style="font-size:12px"
                    @update:modelValue="confirmParam(action)"
                  />
                  <v-text-field
                    v-else
                    v-model="action.newParamValue"
                    :placeholder="action.paramPlaceholder"
                    variant="outlined" density="compact" hide-details autofocus style="font-size:12px"
                    @keyup.enter="confirmParam(action)"
                    @keyup.escape="action.addingParam = false; action.newParamValue = ''"
                  />
                  <v-btn size="small" color="info" variant="tonal" icon="mdi-check" @click="confirmParam(action)" />
                  <v-btn size="small" variant="text" icon="mdi-close" @click="action.addingParam = false; action.newParamValue = ''" />
                </div>
              </div>

              <!-- RDP — per-entry credentials with agent picker -->
              <div v-if="action.key === 'rdp_connect'" class="mb-2">

                <!-- Existing entries -->
                <div v-if="action.rdpConnections.length > 0" class="mb-2">
                  <div
                    v-for="(conn, i) in action.rdpConnections" :key="i"
                    class="d-flex align-center gap-2 pa-2 rounded mb-1"
                    style="background: rgba(var(--v-border-color), 0.08); border: 0.5px solid rgba(var(--v-border-color), var(--v-border-opacity))"
                  >
                    <v-icon size="14" color="medium-emphasis">mdi-remote-desktop</v-icon>
                    <span class="text-caption font-mono font-weight-medium">{{ conn.target }}</span>
                    <span class="text-caption text-medium-emphasis">/ {{ conn.username }}</span>
                    <v-spacer />
                    <v-btn size="x-small" variant="text" color="error" icon="mdi-close" @click="action.rdpConnections.splice(i, 1)" />
                  </div>
                </div>

                <!-- Add new entry -->
                <div class="text-caption text-medium-emphasis mb-1">Add RDP target</div>

                <!-- Agent picker -->
                <v-select
                  v-model="action.rdpSelectedAgent"
                  :items="windowsAgentItems"
                  item-title="label"
                  item-value="name"
                  label="Select agent"
                  variant="outlined" density="compact" hide-details
                  no-data-text="No active agents found"
                  class="mb-1"
                  @update:modelValue="val => {
                    const agent = windowsAgents.find(a => a.name === val)
                    action.rdpNewTarget = agent?.injection_target || ''
                  }"
                />

                <!-- Target (editable — can override to IP) -->
                <v-text-field
                  v-model="action.rdpNewTarget"
                  label="Target IP or hostname"
                  placeholder="e.g. 192.168.100.30 or LISA-WINDOWS"
                  variant="outlined" density="compact" hide-details
                  class="mb-1"
                />

                <div class="d-flex gap-2 mb-2">
                  <v-text-field
                    v-model="action.rdpNewUsername"
                    label="Username"
                    placeholder="e.g. Administrator"
                    variant="outlined" density="compact" hide-details
                  />
                  <v-text-field
                    v-model="action.rdpNewPassword"
                    label="Password"
                    type="password"
                    placeholder="password"
                    variant="outlined" density="compact" hide-details
                  />
                </div>

                <v-btn
                  size="small" variant="tonal" color="info" prepend-icon="mdi-plus"
                  :disabled="!action.rdpNewTarget || !action.rdpNewUsername"
                  @click="addRdpConnection(action)"
                >Add</v-btn>
              </div>

              <!-- Scheduled Task config -->
              <div v-if="action.key === 'create_scheduled_task'" class="mb-2">
                <div v-if="action.tasks.length > 0" class="mb-2">
                  <div
                    v-for="(t, i) in action.tasks" :key="i"
                    class="d-flex align-center gap-2 pa-2 rounded mb-1"
                    style="background: rgba(var(--v-border-color), 0.08); border: 0.5px solid rgba(var(--v-border-color), var(--v-border-opacity))"
                  >
                    <v-icon size="14" color="medium-emphasis">mdi-calendar-clock</v-icon>
                    <span class="text-caption font-mono font-weight-medium">{{ t.name }}</span>
                    <span class="text-caption text-medium-emphasis">{{ t.execute }} — {{ t.trigger }}<span v-if="t.trigger === 'Daily' || t.trigger === 'Weekly'"> @ {{ t.at }}</span></span>
                    <v-spacer />
                    <v-select
                      :model-value="operationFor(action, t.name) || 'enable'"
                      :items="['enable','disable','delete','run']"
                      density="compact" hide-details variant="outlined"
                      style="min-width:140px"
                      @update:modelValue="val => setTaskOperation(action, t.name, val)"
                    />
                  </div>
                </div>
                <div class="text-caption text-medium-emphasis mb-2">Add scheduled task</div>
                <v-text-field v-model="action.newTask.name" label="Task name" placeholder="e.g. DailyCleanup" variant="outlined" density="compact" hide-details class="mb-1" />
                <v-select
                  v-model="action.newTask.preset"
                  :items="TASK_PRESETS.map(p => p.label)"
                  label="Select preset or use mine"
                  variant="outlined" density="compact" hide-details class="mb-1"
                  @update:modelValue="val => applyTaskPreset(action, val)"
                />
                <v-text-field
                  v-model="action.newTask.execute"
                  label="Executable path"
                  placeholder="e.g. ipconfig.exe or C:\Windows\System32\ipconfig.exe"
                  variant="outlined" density="compact" hide-details class="mb-1"
                  :readonly="action.newTask.preset && action.newTask.preset !== 'Use mine'"
                />
                <v-text-field
                  v-model="action.newTask.args"
                  label="Arguments (optional)"
                  placeholder="e.g. /flushdns"
                  variant="outlined" density="compact" hide-details class="mb-1"
                  :readonly="action.newTask.preset && action.newTask.preset !== 'Use mine'"
                />
                <div class="d-flex gap-2 mb-2 align-center">
                  <v-select
                    v-model="action.newTask.trigger"
                    :items="['Daily','Weekly','AtLogon','AtStartup']"
                    label="Trigger" variant="outlined" density="compact" hide-details
                    style="max-width:140px"
                  />
                  <v-text-field
                    v-if="action.newTask.trigger === 'Daily' || action.newTask.trigger === 'Weekly'"
                    v-model="action.newTask.at"
                    type="time" label="At" variant="outlined" density="compact" hide-details
                    style="max-width:120px"
                  />
                  <div v-if="action.newTask.trigger === 'Weekly'" class="d-flex flex-wrap gap-1">
                    <v-btn
                      v-for="d in ['Mon','Tue','Wed','Thu','Fri','Sat','Sun']" :key="d"
                      size="x-small"
                      :variant="action.newTask.days.includes(d) ? 'tonal' : 'outlined'"
                      :color="action.newTask.days.includes(d) ? 'info' : 'default'"
                      @click="action.newTask.days.includes(d) ? action.newTask.days.splice(action.newTask.days.indexOf(d),1) : action.newTask.days.push(d)"
                    >{{ d }}</v-btn>
                  </div>
                </div>
                <v-btn
                  size="small" variant="tonal" color="info" prepend-icon="mdi-plus"
                  :disabled="!action.newTask.name || !action.newTask.execute"
                  @click="addScheduledTask(action)"
                >Add task</v-btn>
              </div>

              <!-- SSH connect -->
              <div v-if="action.key === 'ssh_connect'" class="mb-2">
                <div v-if="action.sshConnections.length > 0" class="mb-2">
                  <div
                    v-for="(conn, i) in action.sshConnections" :key="i"
                    class="d-flex align-center gap-2 pa-2 rounded mb-1"
                    style="background: rgba(var(--v-border-color), 0.08); border: 0.5px solid rgba(var(--v-border-color), var(--v-border-opacity))"
                  >
                    <v-icon size="14" color="medium-emphasis">mdi-ssh</v-icon>
                    <span class="text-caption font-mono font-weight-medium">{{ conn.host }}</span>
                    <span class="text-caption text-medium-emphasis">/ {{ conn.username }}</span>
                    <v-spacer />
                    <v-btn size="x-small" variant="text" color="error" icon="mdi-close" @click="action.sshConnections.splice(i, 1)" />
                  </div>
                </div>
                <div class="text-caption text-medium-emphasis mb-1">Add SSH target</div>
                <v-select
                  v-model="action.sshSelectedAgent"
                  :items="windowsAgentItems"
                  item-title="label"
                  item-value="name"
                  label="Select agent"
                  variant="outlined" density="compact" hide-details
                  no-data-text="No active agents found"
                  class="mb-1"
                  @update:modelValue="val => {
                    const agent = windowsAgents.find(a => a.name === val)
                    action.sshNewHost = agent?.injection_target || ''
                  }"
                />
                <v-text-field v-model="action.sshNewHost" label="Host IP or hostname" placeholder="e.g. 192.168.100.20" variant="outlined" density="compact" hide-details class="mb-1" />
                <div class="d-flex gap-2 mb-2">
                  <v-text-field v-model="action.sshNewUsername" label="Username" placeholder="e.g. root" variant="outlined" density="compact" hide-details />
                  <v-text-field v-model="action.sshNewPassword" label="Password" type="password" placeholder="password" variant="outlined" density="compact" hide-details />
                </div>
                <v-btn size="small" variant="tonal" color="success" prepend-icon="mdi-plus" :disabled="!action.sshNewHost || !action.sshNewUsername" @click="addSshConnection(action)">Add</v-btn>
              </div>

              <!-- Manage cron -->
              <div v-if="action.key === 'manage_cron'" class="mb-2">
                <div v-if="action.jobs.length > 0" class="mb-2">
                  <div
                    v-for="(j, i) in action.jobs" :key="i"
                    class="d-flex align-center gap-2 pa-2 rounded mb-1"
                    style="background: rgba(var(--v-border-color), 0.08); border: 0.5px solid rgba(var(--v-border-color), var(--v-border-opacity))"
                  >
                    <v-icon size="14" color="medium-emphasis">mdi-timer-cog</v-icon>
                    <span class="text-caption font-mono font-weight-medium">{{ j.name }}</span>
                    <span class="text-caption text-medium-emphasis">{{ j.schedule }}</span>
                    <v-spacer />
                    <v-select
                      :model-value="operationFor(action, j.name) || 'enable'"
                      :items="['enable','disable','delete','run']"
                      density="compact" hide-details variant="outlined"
                      style="min-width:140px"
                      @update:modelValue="val => setCronOperation(action, j.name, val)"
                    />
                  </div>
                </div>
                <div class="text-caption text-medium-emphasis mb-2">Add cron job</div>
                <v-text-field v-model="action.newJob.name" label="Job name" placeholder="e.g. BackupLogs" variant="outlined" density="compact" hide-details class="mb-1" />
                <v-text-field v-model="action.newJob.command" label="Command" placeholder="e.g. /usr/bin/backup.sh" variant="outlined" density="compact" hide-details class="mb-1" />
                <v-text-field v-model="action.newJob.schedule" label="Cron schedule" placeholder="e.g. 0 2 * * *" variant="outlined" density="compact" hide-details class="mb-1" />
                <v-btn size="small" variant="tonal" color="success" prepend-icon="mdi-plus" :disabled="!action.newJob.name || !action.newJob.command" @click="addCronJob(action)">Add job</v-btn>
              </div>

              <!-- Sleep min/max seconds -->
              <div v-if="action.key === 'sleep'" class="d-flex align-center gap-2 mb-2">
                <v-text-field
                  v-model.number="action.min_seconds"
                  label="Min (seconds)"
                  type="number"
                  :min="1"
                  variant="outlined"
                  density="compact"
                  hide-details
                  style="max-width: 150px"
                />
                <v-text-field
                  v-model.number="action.max_seconds"
                  label="Max (seconds)"
                  type="number"
                  :min="1"
                  variant="outlined"
                  density="compact"
                  hide-details
                  style="max-width: 150px"
                />
              </div>

              <!-- Weight -->
              <div class="d-flex align-center gap-3">
                <span class="text-caption text-medium-emphasis" style="min-width:55px">Weight {{ action.weight }}</span>
                <v-slider v-model="action.weight" :min="1" :max="5" :step="1" density="compact" hide-details color="info" style="max-width:140px" />
                <span class="text-caption text-medium-emphasis">{{ weightLabel(action.weight) }}</span>
              </div>
            </div>
            <v-btn size="small" variant="text" color="error" icon="mdi-close" @click="removeAction(action.key)" />
          </div>
        </div>

        <!-- Add action button + picker -->
        <v-btn v-if="remainingActions.length > 0" variant="tonal" prepend-icon="mdi-plus" @click="showPicker = !showPicker" class="mb-2">
          Add action
        </v-btn>

        <v-card v-if="showPicker" variant="outlined" rounded="lg" class="mt-2 mb-4">
          <v-list density="compact">
            <v-list-subheader>Available — {{ osType }}</v-list-subheader>
            <v-list-item
              v-for="action in remainingActions" :key="action.key"
              :prepend-icon="action.icon"
              :title="action.label"
              :subtitle="action.description"
              rounded="lg"
              @click="addAction(action)"
            >
              <template #append>
                <v-chip size="x-small" variant="tonal" :color="osPillColor(action.os)">{{ action.os }}</v-chip>
              </template>
            </v-list-item>
          </v-list>
        </v-card>

        <!-- Save / Cancel -->
        <div class="d-flex justify-end gap-3 mt-2">
          <v-btn variant="text" @click="cancelBuilder">Cancel</v-btn>
          <v-btn
            color="info" variant="outlined" append-icon="mdi-content-save"
            :loading="saving"
            :disabled="!roleName || selectedActions.length === 0"
            @click="saveRole"
          >
            {{ editingRole ? 'Update role' : 'Save role' }}
          </v-btn>
        </div>
      </v-card>
    </v-expand-transition>

    <!-- ── EXISTING ROLES LIST ── -->
    <div v-if="loadingRoles" class="text-center py-8">
      <v-progress-circular indeterminate color="info" />
    </div>

    <div v-else-if="existingRoles.length === 0 && !showBuilder" class="text-center py-12">
      <v-icon size="48" color="medium-emphasis" class="mb-3">mdi-shield-off-outline</v-icon>
      <div class="text-body-1 text-medium-emphasis">No custom roles yet</div>
      <div class="text-caption text-medium-emphasis mt-1">Click "Add new custom role" to create one</div>
    </div>

    <v-expansion-panels v-else variant="accordion" class="mb-4">
      <v-expansion-panel v-for="role in existingRoles" :key="role.id" rounded="lg">
        <v-expansion-panel-title>
          <div class="d-flex align-center gap-3 flex-grow-1 mr-4">
            <div>
              <div class="text-body-2 font-weight-medium">{{ role.name }}</div>
              <div class="text-caption text-medium-emphasis">{{ role.description || 'No description' }}</div>
            </div>
            <v-spacer />
            <v-chip size="x-small" variant="tonal" :color="osType === 'windows' ? 'info' : 'success'">{{ role.os_type }}</v-chip>
            <v-chip size="x-small" variant="tonal" color="default">{{ Object.keys(role.actions).length }} actions</v-chip>
          </div>
        </v-expansion-panel-title>
        <v-expansion-panel-text>
          <div
            v-for="(config, actionKey) in role.actions" :key="actionKey"
            class="d-flex align-start gap-3 py-2"
            style="border-bottom: 1px solid rgba(var(--v-border-color), var(--v-border-opacity))"
          >
            <v-icon size="16" color="medium-emphasis" class="mt-1">{{ getActionIcon(actionKey) }}</v-icon>
            <div class="flex-grow-1">
              <div class="text-body-2 font-weight-medium font-mono">{{ actionKey }}</div>
              <div v-if="getActionParams(actionKey, config)" class="d-flex flex-wrap gap-1 mt-1">
                <v-chip v-for="(param, i) in getActionParams(actionKey, config)" :key="i" size="x-small" variant="outlined" class="font-mono">{{ param }}</v-chip>
              </div>
            </div>
            <v-chip size="x-small" variant="tonal" color="default">weight {{ config.weight || 1 }}</v-chip>
          </div>
          <div class="d-flex justify-end gap-2 mt-4">
            <v-btn size="small" variant="tonal" prepend-icon="mdi-pencil" @click="startEdit(role)">Edit</v-btn>
            <v-btn size="small" variant="tonal" color="error" prepend-icon="mdi-delete" :loading="deletingId === role.id" @click="deleteRole(role)">Delete</v-btn>
          </div>
        </v-expansion-panel-text>
      </v-expansion-panel>
    </v-expansion-panels>

    <v-snackbar v-model="snackSuccess" color="success" timeout="4000">{{ snackMsg }}</v-snackbar>
    <v-snackbar v-model="snackError"   color="error"   timeout="4000">{{ snackMsg }}</v-snackbar>

  </v-container>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import { useRoute } from 'vue-router'

const API   = 'http://localhost:8000/api'
const route = useRoute()

const osType = ref(route.query.os || 'windows')

watch(() => route.query.os, (newOs) => {
  if (newOs && newOs !== osType.value) {
    osType.value = newOs
    cancelBuilder()
    fetchRoles()
  }
})

const existingRoles = ref([])
const loadingRoles  = ref(false)
const showBuilder   = ref(false)
const showPicker    = ref(false)
const saving        = ref(false)
const deletingId    = ref(null)
const editingRole   = ref(null)
const snackSuccess  = ref(false)
const snackError    = ref(false)
const snackMsg      = ref('')

const roleName        = ref('')
const roleDescription = ref('')
const selectedActions = ref([])

// Active Windows agents for RDP target picker
const windowsAgents = ref([])
const windowsAgentItems = computed(() =>
  windowsAgents.value.map(a => ({ label: a.name, name: a.name, ip: a.ip || a.injection_target || '' }))
)

async function fetchWindowsAgents() {
  try {
    const res  = await fetch(`${API}/agents?limit=100`)
    const data = await res.json()
    windowsAgents.value = data || []
  } catch (err) {
    console.error('Failed to fetch Windows agents:', err)
  }
}

// Fetch agents whenever the builder opens
watch(showBuilder, (val) => { if (val) fetchWindowsAgents() })

// ─── ACTION CATALOGUE ─────────────────────────────────────────────────────────
const APP_NAMES = ['vscode', 'gitbash', 'notepad', 'calc']

const TASK_PRESETS = [
  { label: 'Use mine',          execute: '',               args: '' },
  { label: 'Flush DNS Cache',   execute: 'ipconfig.exe',   args: '/flushdns' },
  { label: 'Empty Recycle Bin', execute: 'powershell.exe', args: '-Command "Clear-RecycleBin -Force -ErrorAction SilentlyContinue"' },
  { label: 'Clear Temp Files',  execute: 'powershell.exe', args: '-Command "Remove-Item -Path $env:TEMP\\* -Recurse -Force -ErrorAction SilentlyContinue"' },
]

const fullCatalogue = [
  { key: 'run_cmd',               label: 'CMD commands',         icon: 'mdi-console',                      os: 'windows', description: 'Runs commands in a CMD window',                             hasParams: true,  paramPlaceholder: 'e.g. whoami',             params: [], newParamValue: '', addingParam: false, weight: 2 },
  { key: 'run_powershell',        label: 'PowerShell commands',  icon: 'mdi-powershell',                   os: 'windows', description: 'Runs commands in a PowerShell window',                      hasParams: true,  paramPlaceholder: 'e.g. Get-Process',        params: [], newParamValue: '', addingParam: false, weight: 2 },
  { key: 'registry_read',         label: 'Registry read',        icon: 'mdi-database-search',              os: 'windows', description: 'Reads keys from the Windows registry',                      hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 1 },
  { key: 'registry_write',        label: 'Registry write',       icon: 'mdi-database-edit',                os: 'windows', description: 'Writes values to the Windows registry',                     hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 1 },
  { key: 'create_scheduled_task', label: 'Scheduled task',       icon: 'mdi-calendar-clock',               os: 'windows', description: 'Creates and manages Windows scheduled tasks',                hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 1, tasks: [], newTask: { name: '', preset: '', execute: '', args: '', trigger: 'Daily', at: '09:00', days: [] }, operations: [] },
  { key: 'word_document',         label: 'Word document',        icon: 'mdi-file-word',                    os: 'windows', description: 'Creates and saves a Word document via COM',                  hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 2 },
  { key: 'excel_spreadsheet',     label: 'Excel spreadsheet',    icon: 'mdi-file-excel',                   os: 'windows', description: 'Creates and saves an Excel spreadsheet via COM',             hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 2 },
  { key: 'outlook_read',          label: 'Outlook — read inbox', icon: 'mdi-email-open',                   os: 'windows', description: 'Reads unread emails, opens attachments, replies',            hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 2 },
  { key: 'outlook_email',         label: 'Outlook — send email', icon: 'mdi-email-arrow-right',            os: 'windows', description: 'Sends email to configured recipients',                       hasParams: true,  paramPlaceholder: 'e.g. admin@lisa.local',   params: [], newParamValue: '', addingParam: false, weight: 2 },
  { key: 'vscode',                label: 'VS Code',              icon: 'mdi-microsoft-visual-studio-code', os: 'windows', description: 'Opens VS Code with a random code snippet and runs it',       hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 1 },
  { key: 'open_text_editor',    label: 'VS Code',              icon: 'mdi-microsoft-visual-studio-code', os: 'linux',   description: 'Opens VS Code with a random code snippet and runs it',       hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 1 },
  { key: 'run_bash',              label: 'Bash commands',        icon: 'mdi-bash',                         os: 'linux',   description: 'Runs commands in a bash shell',                              hasParams: true,  paramPlaceholder: 'e.g. ifconfig',           params: [], newParamValue: '', addingParam: false, weight: 2 },
  { key: 'ssh_connect',           label: 'SSH connect',          icon: 'mdi-ssh',                          os: 'linux',   description: 'SSH into a target machine with configured credentials',     hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 1, sshConnections: [], sshSelectedAgent: null, sshNewHost: '', sshNewUsername: '', sshNewPassword: '' },
  { key: 'manage_cron',           label: 'Manage cron',          icon: 'mdi-timer-cog',                    os: 'linux',   description: 'Add, enable, disable or remove cron jobs',                    hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 1, jobs: [], newJob: { name: '', command: '', schedule: '* * * * *' }, operations: [] },
  { key: 'libreoffice_writer',    label: 'LibreOffice Writer',   icon: 'mdi-file-document',                os: 'linux',   description: 'Creates and saves a Writer document',                        hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 2 },
  { key: 'libreoffice_calc',      label: 'LibreOffice Calc',     icon: 'mdi-table',                        os: 'linux',   description: 'Creates and saves a Calc spreadsheet',                       hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 2 },
  { key: 'thunderbird_read',      label: 'Thunderbird — read',   icon: 'mdi-email-open',                   os: 'linux',   description: 'Opens Thunderbird, reads unread emails, replies',             hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 2 },
  { key: 'thunderbird_send',      label: 'Thunderbird — send',   icon: 'mdi-email-arrow-right',            os: 'linux',   description: 'Sends email via Thunderbird',                                 hasParams: true,  paramPlaceholder: 'e.g. admin@lisa.local',   params: [], newParamValue: '', addingParam: false, weight: 2 },
  { key: 'open_browser',          label: 'Browser',              icon: 'mdi-web',                          os: 'cross',   description: 'Opens URLs in the default browser',                           hasParams: true,  paramPlaceholder: 'e.g. https://github.com', params: [], newParamValue: '', addingParam: false, weight: 3 },
  { key: 'smb_access',            label: 'SMB share access',     icon: 'mdi-folder-network',               os: 'cross',   description: 'Maps network share, reads and edits files',                  hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 1 },
  { key: 'create_file',           label: 'Create file',          icon: 'mdi-file-plus',                    os: 'cross',   description: 'Creates a text file in the Documents folder',                hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 1 },
  { key: 'rdp_connect',           label: 'RDP connect',          icon: 'mdi-remote-desktop',               os: 'windows',   description: 'Configure RDP targets — each with its own credentials',      hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 1, rdpConnections: [], rdpSelectedAgent: null, rdpNewTarget: '', rdpNewUsername: '', rdpNewPassword: '' },
  { key: 'sleep',                 label: 'Sleep / idle',         icon: 'mdi-sleep',                        os: 'cross',   description: 'Agent stays idle for a random duration between min and max seconds', hasParams: false, paramPlaceholder: '',                        params: [], newParamValue: '', addingParam: false, weight: 1, min_seconds: 30, max_seconds: 120 },
]

const availableCatalogue = computed(() =>
  fullCatalogue.filter(a => a.os === osType.value || a.os === 'cross')
)

const remainingActions = computed(() => {
  const selected = selectedActions.value.map(a => a.key)
  return availableCatalogue.value.filter(a => !selected.includes(a.key))
})

// ─── FETCH ROLES ──────────────────────────────────────────────────────────────
async function fetchRoles() {
  loadingRoles.value = true
  try {
    const res  = await fetch(`${API}/role-definitions?os_type=${osType.value}`)
    const data = await res.json()
    existingRoles.value = data.filter(r => !r.is_builtin)
  } catch (err) {
    console.error('Failed to fetch roles:', err)
  } finally {
    loadingRoles.value = false
  }
}

// ─── BUILDER HELPERS ──────────────────────────────────────────────────────────
function addAction(action) {
  selectedActions.value.push(JSON.parse(JSON.stringify(action)))
  showPicker.value = false
}

function removeAction(key) {
  selectedActions.value = selectedActions.value.filter(a => a.key !== key)
}

function removeParam(action, paramValue) {
  const idx = action.params.indexOf(paramValue)
  if (idx !== -1) action.params.splice(idx, 1)
}

function confirmParam(action) {
  const val = (action.newParamValue || '').trim()
  if (val) action.params.push(val)
  action.newParamValue = ''
  action.addingParam   = false
}

function applyTaskPreset(action, label) {
  const preset = TASK_PRESETS.find(p => p.label === label)
  if (!preset || preset.label === 'Use mine') {
    action.newTask.execute = ''
    action.newTask.args    = ''
    return
  }
  action.newTask.execute = preset.execute
  action.newTask.args    = preset.args
}

function operationFor(action, name) {
  const op = action.operations.find(o => o.name === name)
  return op ? op.operation : null
}

function setTaskOperation(action, taskName, operation) {
  const idx = action.operations.findIndex(o => o.name === taskName)
  if (idx !== -1) {
    action.operations[idx].operation = operation
  } else {
    action.operations.push({ name: taskName, operation })
  }
  if (operation === 'delete') {
    const taskIdx = action.tasks.findIndex(t => t.name === taskName)
    if (taskIdx !== -1) action.tasks.splice(taskIdx, 1)
  }
}

function addScheduledTask(action) {
  if (!action.newTask.name || !action.newTask.execute) return
  action.tasks.push({ ...action.newTask, days: [...action.newTask.days] })
  action.newTask = { name: '', preset: '', execute: '', args: '', trigger: 'Daily', at: '09:00', days: [] }
}

function addSshConnection(action) {
  if (!action.sshNewHost || !action.sshNewUsername) return
  action.sshConnections.push({
    host:     action.sshNewHost,
    username: action.sshNewUsername,
    password: action.sshNewPassword
  })
  action.sshSelectedAgent = null
  action.sshNewHost       = ''
  action.sshNewUsername   = ''
  action.sshNewPassword   = ''
}

function addCronJob(action) {
  if (!action.newJob.name || !action.newJob.command) return
  action.jobs.push({ ...action.newJob })
  action.newJob = { name: '', command: '', schedule: '* * * * *' }
}

function setCronOperation(action, jobName, operation) {
  const idx = action.operations.findIndex(o => o.name === jobName)
  if (idx !== -1) {
    action.operations[idx].operation = operation
  } else {
    action.operations.push({ name: jobName, operation })
  }
  if (operation === 'delete') {
    const jobIdx = action.jobs.findIndex(j => j.name === jobName)
    if (jobIdx !== -1) action.jobs.splice(jobIdx, 1)
  }
}

function addRdpConnection(action) {
  if (!action.rdpNewTarget || !action.rdpNewUsername) return
  action.rdpConnections.push({
    target:   action.rdpNewTarget,
    username: action.rdpNewUsername,
    password: action.rdpNewPassword
  })
  action.rdpSelectedAgent = null
  action.rdpNewTarget     = ''
  action.rdpNewUsername   = ''
  action.rdpNewPassword   = ''
}

function weightLabel(w) {
  return ['', 'rarely', 'sometimes', 'often', 'frequently', 'always'][w] || ''
}

function osPillColor(os) {
  if (os === 'windows') return 'info'
  if (os === 'linux')   return 'success'
  return 'default'
}

function buildActionsPayload() {
  const actions = {}
  const paramKeyMap = {
    run_cmd: 'commands', run_powershell: 'commands', run_bash: 'commands',
    open_browser: 'urls',
    outlook_email: 'recipients', thunderbird_send: 'recipients', open_app: 'apps',
  }
  for (const action of selectedActions.value) {
    const config = { weight: action.weight }
    if (action.hasParams && action.params.length > 0) {
      config[paramKeyMap[action.key] || 'values'] = action.params
    }
    if (action.key === 'rdp_connect' && action.rdpConnections.length > 0) {
      config.rdp_connections = action.rdpConnections
    }
    if (action.key === 'ssh_connect' && action.sshConnections.length > 0) {
      config.ssh_connections = action.sshConnections
    }
    if (action.key === 'manage_cron') {
      if (action.jobs.length > 0) config.jobs = action.jobs
      if (action.operations.length > 0) config.operations = action.operations
    }
    if (action.key === 'create_scheduled_task') {
      if (action.tasks.length > 0) config.tasks = action.tasks
      const taskOps = action.operations.filter(o => o.operation !== 'delete')
      if (taskOps.length > 0) config.operations = taskOps
    }
    if (action.key === 'sleep') {
      config.min_seconds = action.min_seconds || 30
      config.max_seconds = action.max_seconds || 120
    }
    actions[action.key] = config
  }
  return actions
}

function cancelBuilder() {
  showBuilder.value     = false
  showPicker.value      = false
  editingRole.value     = null
  roleName.value        = ''
  roleDescription.value = ''
  selectedActions.value = []
}

// ─── EDIT ROLE ────────────────────────────────────────────────────────────────
function startEdit(role) {
  editingRole.value     = role
  roleName.value        = role.name
  roleDescription.value = role.description || ''
  showBuilder.value     = true
  showPicker.value      = false
  selectedActions.value = []

  const paramKeyMap = {
    run_cmd: 'commands', run_powershell: 'commands', run_bash: 'commands',
    open_browser: 'urls',
    outlook_email: 'recipients', thunderbird_send: 'recipients', open_app: 'apps',
  }
  for (const [key, config] of Object.entries(role.actions)) {
    const template = fullCatalogue.find(a => a.key === key)
    if (!template) continue
    const clone  = JSON.parse(JSON.stringify(template))
    clone.weight = config.weight || 1
    const pKey   = paramKeyMap[key]
    clone.params = pKey && config[pKey] ? [...config[pKey]] : []
    if (key === 'rdp_connect') {
      clone.rdpConnections  = config.rdp_connections ? [...config.rdp_connections] : []
      clone.rdpSelectedAgent = null
      clone.rdpNewTarget    = ''
      clone.rdpNewUsername  = ''
      clone.rdpNewPassword  = ''
    }
    if (key === 'ssh_connect') {
      clone.sshConnections   = config.ssh_connections ? [...config.ssh_connections] : []
      clone.sshSelectedAgent = null
      clone.sshNewHost       = ''
      clone.sshNewUsername   = ''
      clone.sshNewPassword   = ''
    }
    if (key === 'manage_cron') {
      clone.jobs       = config.jobs ? [...config.jobs] : []
      clone.newJob     = { name: '', command: '', schedule: '* * * * *' }
      clone.operations = config.operations ? config.operations.filter(o => o.operation !== 'delete') : []
    }
    if (key === 'create_scheduled_task') {
      clone.tasks      = config.tasks ? [...config.tasks] : []
      clone.newTask    = { name: '', preset: '', execute: '', args: '', trigger: 'Daily', at: '09:00', days: [] }
      clone.operations = config.operations ? config.operations.filter(o => o.operation !== 'delete') : []
    }
    if (key === 'sleep') {
      clone.min_seconds = config.min_seconds || 30
      clone.max_seconds = config.max_seconds || 120
    }
    selectedActions.value.push(clone)
  }
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

// ─── SAVE / UPDATE ────────────────────────────────────────────────────────────
async function saveRole() {
  if (!roleName.value.trim() || selectedActions.value.length === 0) return
  saving.value = true
  try {
    let res
    if (editingRole.value) {
      res = await fetch(`${API}/role-definitions/${editingRole.value.id}`, {
        method:  'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          name:        roleName.value.trim(),
          description: roleDescription.value.trim(),
          actions:     buildActionsPayload()
        })
      })
    } else {
      res = await fetch(`${API}/role-definitions`, {
        method:  'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          name:        roleName.value.trim(),
          description: roleDescription.value.trim(),
          os_type:     osType.value,
          actions:     buildActionsPayload()
        })
      })
    }
    if (!res.ok) {
      const err = await res.json()
      throw new Error(err.detail || 'Save failed')
    }
    snackMsg.value     = editingRole.value ? `Role "${roleName.value}" updated` : `Role "${roleName.value}" saved`
    snackSuccess.value = true
    cancelBuilder()
    await fetchRoles()
  } catch (err) {
    snackMsg.value   = err.message || 'Failed to save role'
    snackError.value = true
  } finally {
    saving.value = false
  }
}

// ─── DELETE ───────────────────────────────────────────────────────────────────
async function deleteRole(role) {
  deletingId.value = role.id
  try {
    const res = await fetch(`${API}/role-definitions/${role.id}`, { method: 'DELETE' })
    if (!res.ok) throw new Error('Delete failed')
    snackMsg.value     = `Role "${role.name}" deleted`
    snackSuccess.value = true
    await fetchRoles()
  } catch (err) {
    snackMsg.value   = err.message || 'Failed to delete role'
    snackError.value = true
  } finally {
    deletingId.value = null
  }
}

// ─── DISPLAY HELPERS ──────────────────────────────────────────────────────────
function getActionIcon(key) {
  return fullCatalogue.find(a => a.key === key)?.icon || 'mdi-cog'
}

function getActionParams(key, config) {
  if (key === 'rdp_connect') {
    return config.rdp_connections
      ? config.rdp_connections.map(c => `${c.target} / ${c.username}`)
      : null
  }
  if (key === 'ssh_connect') {
    return config.ssh_connections
      ? config.ssh_connections.map(c => `${c.host} / ${c.username}`)
      : null
  }
  if (key === 'manage_cron') {
    const items = []
    if (config.jobs) items.push(...config.jobs.map(j => `${j.name} — ${j.schedule}`))
    if (config.operations) items.push(...config.operations.filter(o => o.operation !== 'delete').map(o => `${o.name} → ${o.operation}`))
    return items.length > 0 ? items : null
  }
  if (key === 'create_scheduled_task') {
    const items = []
    if (config.tasks) items.push(...config.tasks.map(t => `${t.name} — ${t.trigger}${t.at ? ' @ ' + t.at : ''}`))
    if (config.operations) items.push(...config.operations.filter(o => o.operation !== 'delete').map(o => `${o.name} → ${o.operation}`))
    return items.length > 0 ? items : null
  }
  if (key === 'sleep' && (config.min_seconds || config.max_seconds)) {
    return [`${config.min_seconds || 30}s – ${config.max_seconds || 120}s`]
  }
  const keys = ['commands', 'urls', 'recipients', 'apps', 'values']
  for (const k of keys) {
    if (config[k] && config[k].length > 0) return config[k]
  }
  return null
}

onMounted(fetchRoles)
</script>

<style scoped>
.font-mono { font-family: monospace; font-size: 12px; }
.action-card {
  background: rgba(var(--v-theme-surface-variant), 0.3);
  border: 1px solid rgba(var(--v-border-color), var(--v-border-opacity));
}
</style>
