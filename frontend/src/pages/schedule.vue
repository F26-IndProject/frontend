<template>
  <v-container fluid class="pa-6">

    <!-- Header -->
    <div class="d-flex align-center justify-space-between mb-6">
      <div>
        <h1 class="text-h5 font-weight-medium">Schedule</h1>
        <p class="text-body-2 text-medium-emphasis mt-1">
          Create work schedules and assign them to agents — or use public holidays to pause all activity
        </p>
      </div>
      <v-btn color="info" variant="outlined" prepend-icon="mdi-plus" @click="openBuilder()">
        New schedule
      </v-btn>
    </div>

    <v-row>
      <!-- Left: Schedules list -->
      <v-col cols="12" md="7">
        <div class="text-overline text-medium-emphasis mb-3">Work Schedules</div>

        <div v-if="loading" class="text-center py-8">
          <v-progress-circular indeterminate color="info" />
        </div>

        <div v-else-if="schedules.length === 0" class="text-center py-10 text-medium-emphasis">
          <v-icon size="40" class="mb-2">mdi-calendar-clock</v-icon>
          <div class="text-body-2">No schedules yet — create one to assign to agents</div>
        </div>

        <v-card
          v-for="s in schedules" :key="s.id"
          rounded="lg" variant="outlined" class="mb-3 pa-4"
        >
          <div class="d-flex align-start justify-space-between gap-3">
            <div class="flex-grow-1">
              <div class="text-body-1 font-weight-medium mb-2">{{ s.name }}</div>

              <!-- Day chips -->
              <div class="d-flex flex-wrap gap-1 mb-2">
                <v-chip
                  v-for="d in allDays" :key="d.num"
                  size="x-small"
                  :variant="parseDays(s.work_days).includes(d.num) ? 'tonal' : 'outlined'"
                  :color="parseDays(s.work_days).includes(d.num) ? 'info' : 'default'"
                >{{ d.label }}</v-chip>
              </div>

              <!-- Hours -->
              <div class="d-flex align-center gap-1 text-body-2 text-medium-emphasis">
                <v-icon size="14">mdi-clock-outline</v-icon>
                {{ s.work_start }} – {{ s.work_end }}
              </div>
            </div>

            <div class="d-flex gap-1 flex-shrink-0">
              <v-btn size="small" variant="text" icon="mdi-pencil" @click="openBuilder(s)" />
              <v-btn
                v-if="!s.is_default"
                size="small" variant="text" color="error" icon="mdi-delete-outline"
                :loading="deletingId === s.id"
                @click="deleteSchedule(s)"
              />
            </div>
          </div>
        </v-card>
      </v-col>

      <!-- Right: Public Holidays -->
      <v-col cols="12" md="5">
        <div class="text-overline text-medium-emphasis mb-3">Public Holidays</div>
        <v-card rounded="lg" variant="outlined" class="pa-4">

          <div class="text-caption text-medium-emphasis mb-3">
            Agents stay idle on these dates regardless of their assigned schedule
          </div>

          <!-- Add row -->
          <div class="d-flex gap-2 mb-4 align-start">
            <v-text-field
              v-model="newDate"
              type="date"
              label="Date"
              variant="outlined" density="compact" hide-details
              style="max-width:155px"
            />
            <v-text-field
              v-model="newName"
              label="Name (optional)"
              placeholder="e.g. New Year"
              variant="outlined" density="compact" hide-details
            />
            <v-btn
              color="info" variant="tonal" icon="mdi-plus"
              :disabled="!newDate" :loading="addingHoliday"
              @click="addHoliday"
            />
          </div>

          <!-- List -->
          <div v-if="holidays.length === 0" class="text-center py-4 text-body-2 text-medium-emphasis">
            No holidays added
          </div>

          <div
            v-for="h in holidays" :key="h.id"
            class="d-flex align-center justify-space-between py-2"
            style="border-bottom: 1px solid rgba(var(--v-border-color), var(--v-border-opacity))"
          >
            <div class="d-flex align-center gap-2">
              <span class="text-body-2 font-mono">{{ h.date }}</span>
              <span v-if="h.name" class="text-caption text-medium-emphasis">{{ h.name }}</span>
              <v-chip v-if="isToday(h.date)" size="x-small" color="warning" variant="tonal">today</v-chip>
            </div>
            <v-btn size="x-small" variant="text" color="error" icon="mdi-close" @click="deleteHoliday(h)" />
          </div>

        </v-card>
      </v-col>
    </v-row>

    <!-- Break Times -->
    <div class="text-overline text-medium-emphasis mb-3 mt-6">Break Times</div>
    <v-row>
      <v-col cols="12" md="7">
        <v-card rounded="lg" variant="outlined" class="pa-4">
          <div class="text-caption text-medium-emphasis mb-4">
            Agents pause activity during break hours — assign a break time per agent on the agent page
          </div>

          <div v-if="breakTimes.length === 0" class="text-center py-4 text-body-2 text-medium-emphasis">
            No break times yet
          </div>

          <div
            v-for="b in breakTimes" :key="b.id"
            class="d-flex align-center justify-space-between py-2"
            style="border-bottom: 1px solid rgba(var(--v-border-color), var(--v-border-opacity))"
          >
            <div class="d-flex align-center gap-3">
              <v-icon size="14">mdi-coffee-outline</v-icon>
              <span class="text-body-2 font-weight-medium">{{ b.name }}</span>
              <span class="text-body-2 text-medium-emphasis">{{ b.break_start }} – {{ b.break_end }}</span>
              <v-chip v-if="b.is_default" size="x-small" variant="tonal" color="default">default</v-chip>
            </div>
            <div class="d-flex gap-1">
              <v-btn size="x-small" variant="text" icon="mdi-pencil" @click="openBreakBuilder(b)" />
              <v-btn
                v-if="!b.is_default"
                size="x-small" variant="text" color="error" icon="mdi-close"
                :loading="deletingBreakId === b.id"
                @click="deleteBreakTime(b)"
              />
            </div>
          </div>

          <!-- Add new break time -->
          <div class="d-flex gap-2 mt-4 align-center">
            <v-text-field
              v-model="newBreak.name"
              label="Name"
              placeholder="e.g. Lunch Break"
              variant="outlined" density="compact" hide-details
            />
            <v-text-field
              v-model="newBreak.break_start"
              type="time" label="Start"
              variant="outlined" density="compact" hide-details
              style="max-width:130px"
            />
            <v-text-field
              v-model="newBreak.break_end"
              type="time" label="End"
              variant="outlined" density="compact" hide-details
              style="max-width:130px"
            />
            <v-btn
              color="info" variant="tonal" icon="mdi-plus"
              :disabled="!newBreak.name || !newBreak.break_start || !newBreak.break_end"
              :loading="addingBreak"
              @click="addBreakTime"
            />
          </div>
        </v-card>
      </v-col>
    </v-row>

    <!-- Break time edit dialog -->
    <v-dialog v-model="showBreakBuilder" max-width="400" persistent>
      <v-card rounded="lg">
        <v-card-title class="pa-5 pb-3 text-body-1 font-weight-medium">Edit break time</v-card-title>
        <v-card-text class="pa-5 pt-0">
          <v-text-field v-model="breakForm.name" label="Name" variant="outlined" density="compact" class="mb-3" />
          <div class="d-flex gap-3 align-center">
            <v-text-field v-model="breakForm.break_start" type="time" label="Start" variant="outlined" density="compact" hide-details />
            <span class="text-body-2 text-medium-emphasis">to</span>
            <v-text-field v-model="breakForm.break_end" type="time" label="End" variant="outlined" density="compact" hide-details />
          </div>
        </v-card-text>
        <v-card-actions class="pa-5 pt-0">
          <v-spacer />
          <v-btn variant="text" @click="showBreakBuilder = false">Cancel</v-btn>
          <v-btn color="info" variant="outlined" :loading="savingBreak" @click="saveBreakTime">Update</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Schedule builder dialog -->
    <v-dialog v-model="showBuilder" max-width="500" persistent>
      <v-card rounded="lg">
        <v-card-title class="pa-5 pb-3 text-body-1 font-weight-medium">
          {{ editing ? 'Edit schedule' : 'New schedule' }}
        </v-card-title>
        <v-card-text class="pa-5 pt-0">

          <v-text-field
            v-model="form.name"
            label="Schedule name"
            placeholder="e.g. Standard Office Hours"
            variant="outlined" density="compact"
            class="mb-4"
          />

          <div class="text-caption text-medium-emphasis mb-2">Working days</div>
          <div class="d-flex gap-1 flex-wrap mb-4">
            <v-btn
              v-for="d in allDays" :key="d.num"
              size="small"
              :variant="form.work_days.includes(d.num) ? 'tonal' : 'outlined'"
              :color="form.work_days.includes(d.num) ? 'info' : 'default'"
              @click="toggleDay(d.num)"
            >{{ d.label }}</v-btn>
          </div>

          <div class="text-caption text-medium-emphasis mb-2">Working hours</div>
          <div class="d-flex gap-3 align-center">
            <v-text-field
              v-model="form.work_start"
              type="time" label="Start"
              variant="outlined" density="compact" hide-details
            />
            <span class="text-body-2 text-medium-emphasis">to</span>
            <v-text-field
              v-model="form.work_end"
              type="time" label="End"
              variant="outlined" density="compact" hide-details
            />
          </div>

        </v-card-text>
        <v-card-actions class="pa-5 pt-0">
          <v-spacer />
          <v-btn variant="text" @click="showBuilder = false">Cancel</v-btn>
          <v-btn
            color="info" variant="outlined" :loading="saving"
            :disabled="!form.name || form.work_days.length === 0"
            @click="saveSchedule"
          >{{ editing ? 'Update' : 'Save' }}</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <v-snackbar v-model="snackOk"  color="success" timeout="3000">{{ snackMsg }}</v-snackbar>
    <v-snackbar v-model="snackErr" color="error"   timeout="3000">{{ snackMsg }}</v-snackbar>

  </v-container>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const API = 'http://localhost:8000/api'

const schedules    = ref([])
const holidays     = ref([])
const loading      = ref(false)
const showBuilder  = ref(false)
const editing      = ref(null)
const saving       = ref(false)
const deletingId   = ref(null)
const addingHoliday = ref(false)
const snackOk      = ref(false)
const snackErr     = ref(false)
const snackMsg     = ref('')

const newDate = ref('')
const newName = ref('')

const form = ref({ name: '', work_days: [1,2,3,4,5], work_start: '09:00', work_end: '18:00' })

const allDays = [
  { num: 1, label: 'Mon' }, { num: 2, label: 'Tue' }, { num: 3, label: 'Wed' },
  { num: 4, label: 'Thu' }, { num: 5, label: 'Fri' }, { num: 6, label: 'Sat' },
  { num: 7, label: 'Sun' }
]

function parseDays(d) {
  if (Array.isArray(d)) return d
  try { return JSON.parse(d) } catch { return [] }
}

function toggleDay(n) {
  const i = form.value.work_days.indexOf(n)
  if (i >= 0) form.value.work_days.splice(i, 1)
  else        form.value.work_days.push(n)
  form.value.work_days.sort((a, b) => a - b)
}

function isToday(d) {
  return d === new Date().toISOString().slice(0, 10)
}

function notify(msg, ok = true) {
  snackMsg.value = msg
  if (ok) snackOk.value = true
  else    snackErr.value = true
}

async function fetchSchedules() {
  loading.value = true
  try {
    const res = await fetch(`${API}/schedules`)
    schedules.value = await res.json()
  } catch { notify('Failed to load schedules', false) }
  finally { loading.value = false }
}

async function fetchHolidays() {
  const res = await fetch(`${API}/holidays`)
  holidays.value = await res.json()
}

function openBuilder(s = null) {
  editing.value = s
  form.value = s
    ? { name: s.name, work_days: [...parseDays(s.work_days)], work_start: s.work_start, work_end: s.work_end }
    : { name: '', work_days: [1,2,3,4,5], work_start: '09:00', work_end: '18:00' }
  showBuilder.value = true
}

async function saveSchedule() {
  saving.value = true
  try {
    const url    = editing.value ? `${API}/schedules/${editing.value.id}` : `${API}/schedules`
    const method = editing.value ? 'PUT' : 'POST'
    const res    = await fetch(url, {
      method, headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form.value)
    })
    if (!res.ok) throw new Error()
    notify(editing.value ? 'Schedule updated' : 'Schedule created')
    showBuilder.value = false
    await fetchSchedules()
  } catch { notify('Failed to save schedule', false) }
  finally { saving.value = false }
}

async function deleteSchedule(s) {
  deletingId.value = s.id
  try {
    const res = await fetch(`${API}/schedules/${s.id}`, { method: 'DELETE' })
    if (!res.ok) {
      const err = await res.json()
      notify(err.detail || 'Failed to delete', false)
      return
    }
    notify(`"${s.name}" deleted`)
    await fetchSchedules()
  } catch { notify('Failed to delete', false) }
  finally { deletingId.value = null }
}

async function addHoliday() {
  if (!newDate.value) return
  addingHoliday.value = true
  try {
    const res = await fetch(`${API}/holidays`, {
      method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ date: newDate.value, name: newName.value || null })
    })
    if (!res.ok) throw new Error((await res.json()).detail)
    newDate.value = ''; newName.value = ''
    notify('Holiday added')
    await fetchHolidays()
  } catch (e) { notify(e.message || 'Failed to add holiday', false) }
  finally { addingHoliday.value = false }
}

async function deleteHoliday(h) {
  await fetch(`${API}/holidays/${h.id}`, { method: 'DELETE' })
  await fetchHolidays()
}

// ── Break times ──────────────────────────────────────────────────────────────
const breakTimes      = ref([])
const newBreak        = ref({ name: '', break_start: '', break_end: '' })
const addingBreak     = ref(false)
const deletingBreakId = ref(null)
const showBreakBuilder = ref(false)
const editingBreak    = ref(null)
const savingBreak     = ref(false)
const breakForm       = ref({ name: '', break_start: '', break_end: '' })

async function fetchBreakTimes() {
  const res = await fetch(`${API}/break-times`)
  breakTimes.value = await res.json()
}

async function addBreakTime() {
  addingBreak.value = true
  try {
    const res = await fetch(`${API}/break-times`, {
      method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(newBreak.value)
    })
    if (!res.ok) throw new Error()
    newBreak.value = { name: '', break_start: '', break_end: '' }
    notify('Break time added')
    await fetchBreakTimes()
  } catch { notify('Failed to add break time', false) }
  finally { addingBreak.value = false }
}

function openBreakBuilder(b) {
  editingBreak.value = b
  breakForm.value = { name: b.name, break_start: b.break_start, break_end: b.break_end }
  showBreakBuilder.value = true
}

async function saveBreakTime() {
  savingBreak.value = true
  try {
    const res = await fetch(`${API}/break-times/${editingBreak.value.id}`, {
      method: 'PUT', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(breakForm.value)
    })
    if (!res.ok) throw new Error()
    notify('Break time updated')
    showBreakBuilder.value = false
    await fetchBreakTimes()
  } catch { notify('Failed to update break time', false) }
  finally { savingBreak.value = false }
}

async function deleteBreakTime(b) {
  deletingBreakId.value = b.id
  try {
    const res = await fetch(`${API}/break-times/${b.id}`, { method: 'DELETE' })
    if (!res.ok) {
      const err = await res.json()
      notify(err.detail || 'Failed to delete', false)
      return
    }
    notify(`"${b.name}" deleted`)
    await fetchBreakTimes()
  } catch { notify('Failed to delete', false) }
  finally { deletingBreakId.value = null }
}

onMounted(() => { fetchSchedules(); fetchHolidays(); fetchBreakTimes() })
</script>

<style scoped>
.font-mono { font-family: monospace; font-size: 12px; }
</style>
