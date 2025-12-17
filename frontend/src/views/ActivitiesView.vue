<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { crmService } from '../services/api'

const router = useRouter()
const activities = ref([])
const companies = ref([])
const contacts = ref([])
const deals = ref([])
const loading = ref(true)
const dialog = ref(false)
const search = ref('')
const filterType = ref('all')
const filterEntity = ref({ type: 'all', id: null })
const viewMode = ref('timeline')

const activityForm = ref({
  activity_type: 'note',
  subject: '',
  description: '',
  company: null,
  contact: null,
  deal: null
})

const activityTypes = [
  { value: 'all', label: 'All Types', icon: 'mdi-filter' },
  { value: 'note', label: 'Note', icon: 'mdi-note-text' },
  { value: 'call', label: 'Call', icon: 'mdi-phone' },
  { value: 'email', label: 'Email', icon: 'mdi-email' },
  { value: 'meeting', label: 'Meeting', icon: 'mdi-calendar' },
  { value: 'task', label: 'Task', icon: 'mdi-check-circle' },
  { value: 'other', label: 'Other', icon: 'mdi-dots-horizontal' }
]

onMounted(async () => {
  await Promise.all([
    loadActivities(),
    loadCompanies(),
    loadContacts(),
    loadDeals()
  ])
})

const loadActivities = async () => {
  loading.value = true
  try {
    const params = {}
    if (filterEntity.value.type === 'company' && filterEntity.value.id) {
      params.company = filterEntity.value.id
    } else if (filterEntity.value.type === 'contact' && filterEntity.value.id) {
      params.contact = filterEntity.value.id
    } else if (filterEntity.value.type === 'deal' && filterEntity.value.id) {
      params.deal = filterEntity.value.id
    }
    
    activities.value = await crmService.getActivities(params)
  } catch (error) {
    console.error('Failed to load activities:', error)
  } finally {
    loading.value = false
  }
}

const loadCompanies = async () => {
  try {
    companies.value = await crmService.getCompanies()
  } catch (error) {
    console.error('Failed to load companies:', error)
  }
}

const loadContacts = async () => {
  try {
    contacts.value = await crmService.getContacts()
  } catch (error) {
    console.error('Failed to load contacts:', error)
  }
}

const loadDeals = async () => {
  try {
    deals.value = await crmService.getDeals()
  } catch (error) {
    console.error('Failed to load deals', error)
  }
}

const filteredActivities = computed(() => {
  let filtered = activities.value

  // Filter by type
  if (filterType.value !== 'all') {
    filtered = filtered.filter(a => a.activity_type === filterType.value)
  }

  // Filter by search
  if (search.value) {
    const searchLower = search.value.toLowerCase()
    filtered = filtered.filter(a =>
      a.subject?.toLowerCase().includes(searchLower) ||
      a.description?.toLowerCase().includes(searchLower) ||
      a.company_name?.toLowerCase().includes(searchLower) ||
      a.contact_name?.toLowerCase().includes(searchLower) ||
      a.deal_title?.toLowerCase().includes(searchLower)
    )
  }

  return filtered
})

const openDialog = () => {
  activityForm.value = {
    activity_type: 'note',
    subject: '',
    description: '',
    company: null,
    contact: null,
    deal: null
  }
  dialog.value = true
}

const saveActivity = async () => {
  try {
    await crmService.createActivity(activityForm.value)
    dialog.value = false
    await loadActivities()
  } catch (error) {
    console.error('Failed to create activity:', error)
    alert('Failed to create activity. Please try again.')
  }
}

const deleteActivity = async (activity) => {
  if (confirm('Are you sure you want to delete this activity?')) {
    try {
      await crmService.deleteActivity(activity.id)
      await loadActivities()
    } catch (error) {
      console.error('Failed to delete activity:', error)
    }
  }
}

const formatDate = (date) => {
  if (!date) return ''
  const d = new Date(date)
  return new Intl.DateTimeFormat('en-US', {
    month: 'short',
    day: 'numeric',
    year: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  }).format(d)
}

const getActivityIcon = (type) => {
  const activity = activityTypes.find(a => a.value === type)
  return activity ? activity.icon : 'mdi-note-text'
}

const getActivityColor = (type) => {
  const colors = {
    note: 'blue',
    call: 'green',
    email: 'purple',
    meeting: 'orange',
    task: 'teal',
    other: 'grey'
  }
  return colors[type] || 'grey'
}

const navigateToEntity = (activity) => {
  if (activity.company) {
    router.push(`/companies`)
  } else if (activity.contact) {
    router.push(`/contacts`)
  } else if (activity.deal) {
    router.push(`/deals`)
  }
}

const clearEntityFilter = () => {
  filterEntity.value = { type: 'all', id: null }
  loadActivities()
}
</script>

<template>
  <v-container fluid class="pa-6">
    <!-- Header -->
    <v-row>
      <v-col cols="12">
        <div class="d-flex justify-space-between align-center mb-6 flex-wrap gap-3">
          <div>
            <h1 class="text-h3 font-weight-bold text-navy mb-2">Activities</h1>
            <p class="text-h6 text-grey-darken-1">Track all your interactions and notes</p>
          </div>
          <v-btn
            color="primary"
            size="large"
            prepend-icon="mdi-plus"
            @click="openDialog"
            elevation="2"
          >
            Add Activity
          </v-btn>
        </div>
      </v-col>
    </v-row>

    <!-- Filters -->
    <v-row>
      <v-col cols="12">
        <v-card elevation="2" class="mb-4">
          <v-card-text class="pa-4">
            <div class="d-flex align-center gap-3 flex-wrap">
              <v-text-field
                v-model="search"
                prepend-inner-icon="mdi-magnify"
                label="Search activities..."
                variant="outlined"
                density="compact"
                hide-details
                clearable
                class="flex-grow-1"
                style="max-width: 400px;"
              ></v-text-field>
              
              <v-select
                v-model="filterType"
                :items="activityTypes"
                item-title="label"
                item-value="value"
                label="Activity Type"
                variant="outlined"
                density="compact"
                hide-details
                prepend-inner-icon="mdi-filter"
                style="max-width: 200px;"
                @update:model-value="loadActivities"
              ></v-select>

              <v-select
                v-model="filterEntity.type"
                :items="[
                  { title: 'All Entities', value: 'all' },
                  { title: 'Company', value: 'company' },
                  { title: 'Contact', value: 'contact' },
                  { title: 'Deal', value: 'deal' }
                ]"
                label="Filter By"
                variant="outlined"
                density="compact"
                hide-details
                style="max-width: 150px;"
                @update:model-value="filterEntity.id = null; loadActivities()"
              ></v-select>

              <v-select
                v-if="filterEntity.type !== 'all'"
                v-model="filterEntity.id"
                :items="filterEntity.type === 'company' ? companies : filterEntity.type === 'contact' ? contacts : deals"
                :item-title="filterEntity.type === 'company' ? 'name' : filterEntity.type === 'contact' ? 'full_name' : 'title'"
                item-value="id"
                :label="filterEntity.type === 'company' ? 'Select Company' : filterEntity.type === 'contact' ? 'Select Contact' : 'Select Deal'"
                variant="outlined"
                density="compact"
                hide-details
                clearable
                style="max-width: 250px;"
                @update:model-value="loadActivities"
              ></v-select>

              <v-btn
                v-if="filterEntity.type !== 'all' || filterType !== 'all' || search"
                icon="mdi-close"
                variant="text"
                @click="filterType = 'all'; filterEntity = { type: 'all', id: null }; search = ''; loadActivities()"
              >
                Clear Filters
              </v-btn>
            </div>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>

    <!-- Activities List -->
    <v-row v-if="loading">
      <v-col cols="12" class="text-center py-12">
        <v-progress-circular indeterminate color="primary" size="64"></v-progress-circular>
      </v-col>
    </v-row>

    <v-row v-else-if="filteredActivities.length === 0">
      <v-col cols="12">
        <v-card elevation="2" class="pa-12">
          <div class="text-center">
            <v-icon size="64" color="grey-lighten-1" class="mb-4">mdi-history</v-icon>
            <h3 class="text-h5 mb-2 text-grey-darken-1">No activities found</h3>
            <p class="text-body-2 text-grey mb-4">
              {{ search || filterType !== 'all' || filterEntity.type !== 'all' 
                ? 'Try adjusting your filters' 
                : 'Get started by adding your first activity' }}
            </p>
            <v-btn v-if="!search && filterType === 'all' && filterEntity.type === 'all'" 
                   color="primary" 
                   @click="openDialog" 
                   prepend-icon="mdi-plus">
              Add Activity
            </v-btn>
          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-row v-else>
      <v-col cols="12">
        <v-card elevation="3">
          <v-card-title class="pa-4 bg-grey-lighten-4">
            <div class="d-flex align-center justify-space-between w-100">
              <div class="d-flex align-center">
                <v-icon class="mr-2" color="primary">mdi-history</v-icon>
                <span class="text-h6 font-weight-bold">Activity Timeline</span>
                <v-chip size="small" class="ml-3">{{ filteredActivities.length }}</v-chip>
              </div>
            </div>
          </v-card-title>
          <v-divider></v-divider>
          <v-card-text class="pa-0">
            <v-timeline density="compact" side="end" class="pa-4">
              <v-timeline-item
                v-for="activity in filteredActivities"
                :key="activity.id"
                :dot-color="getActivityColor(activity.activity_type)"
                size="small"
              >
                <template v-slot:icon>
                  <v-icon :color="getActivityColor(activity.activity_type)" size="20">
                    {{ getActivityIcon(activity.activity_type) }}
                  </v-icon>
                </template>
                
                <v-card elevation="1" class="mb-2">
                  <v-card-text class="pa-3">
                    <div class="d-flex align-start justify-space-between">
                      <div class="flex-grow-1">
                        <div class="d-flex align-center mb-2 flex-wrap gap-2">
                          <v-chip
                            :color="getActivityColor(activity.activity_type)"
                            size="small"
                            variant="flat"
                          >
                            {{ activity.activity_type_display }}
                          </v-chip>
                          <span class="text-caption text-grey">{{ formatDate(activity.created_at) }}</span>
                        </div>
                        <h4 class="text-subtitle-1 font-weight-bold mb-1">{{ activity.subject }}</h4>
                        <p class="text-body-2 text-grey-darken-1 mb-2">{{ activity.description }}</p>
                        
                        <div class="d-flex flex-wrap gap-2 mb-2">
                          <v-chip
                            v-if="activity.company_name"
                            size="x-small"
                            variant="outlined"
                            prepend-icon="mdi-office-building"
                            @click="router.push('/companies')"
                            class="cursor-pointer"
                          >
                            {{ activity.company_name }}
                          </v-chip>
                          <v-chip
                            v-if="activity.contact_name"
                            size="x-small"
                            variant="outlined"
                            prepend-icon="mdi-account"
                            @click="router.push('/contacts')"
                            class="cursor-pointer"
                          >
                            {{ activity.contact_name }}
                          </v-chip>
                          <v-chip
                            v-if="activity.deal_title"
                            size="x-small"
                            variant="outlined"
                            prepend-icon="mdi-handshake"
                            @click="router.push('/deals')"
                            class="cursor-pointer"
                          >
                            {{ activity.deal_title }}
                          </v-chip>
                        </div>
                        
                        <div class="text-caption text-grey">
                          <v-icon size="x-small" class="mr-1">mdi-account</v-icon>
                          {{ activity.created_by_name }}
                        </div>
                      </div>
                      <v-btn
                        icon="mdi-delete"
                        size="x-small"
                        variant="text"
                        color="error"
                        @click="deleteActivity(activity)"
                      ></v-btn>
                    </div>
                  </v-card-text>
                </v-card>
              </v-timeline-item>
            </v-timeline>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>

    <!-- Add Activity Dialog -->
    <v-dialog v-model="dialog" max-width="600">
      <v-card>
        <v-card-title class="bg-primary text-white">
          <span class="text-h6">Add New Activity</span>
          <v-spacer></v-spacer>
          <v-btn icon="mdi-close" variant="text" @click="dialog = false"></v-btn>
        </v-card-title>
        
        <v-card-text class="pa-4">
          <v-select
            v-model="activityForm.activity_type"
            :items="activityTypes.filter(t => t.value !== 'all')"
            item-title="label"
            item-value="value"
            label="Activity Type"
            prepend-inner-icon="mdi-format-list-bulleted-type"
            variant="outlined"
            class="mb-4"
          ></v-select>
          
          <v-text-field
            v-model="activityForm.subject"
            label="Subject"
            prepend-inner-icon="mdi-format-title"
            variant="outlined"
            class="mb-4"
            required
          ></v-text-field>
          
          <v-textarea
            v-model="activityForm.description"
            label="Description"
            prepend-inner-icon="mdi-text"
            variant="outlined"
            rows="4"
            required
          ></v-textarea>

          <v-select
            v-model="activityForm.company"
            :items="companies"
            item-title="name"
            item-value="id"
            label="Link to Company (Optional)"
            prepend-inner-icon="mdi-office-building"
            variant="outlined"
            class="mb-4"
            clearable
          ></v-select>

          <v-select
            v-model="activityForm.contact"
            :items="contacts"
            item-title="full_name"
            item-value="id"
            label="Link to Contact (Optional)"
            prepend-inner-icon="mdi-account"
            variant="outlined"
            class="mb-4"
            clearable
          ></v-select>

          <v-select
            v-model="activityForm.deal"
            :items="deals"
            item-title="title"
            item-value="id"
            label="Link to Deal (Optional)"
            prepend-inner-icon="mdi-handshake"
            variant="outlined"
            clearable
          ></v-select>
        </v-card-text>
        
        <v-card-actions class="pa-4">
          <v-spacer></v-spacer>
          <v-btn variant="text" @click="dialog = false">Cancel</v-btn>
          <v-btn
            color="primary"
            variant="flat"
            @click="saveActivity"
            :disabled="!activityForm.subject || !activityForm.description"
          >
            Save Activity
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<style scoped>
.cursor-pointer {
  cursor: pointer;
}

.text-navy {
  color: #1a237e;
}

.v-timeline-item {
  padding-bottom: 16px;
}
</style>

