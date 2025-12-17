<script setup>
import { ref, onMounted, watch } from 'vue'
import { crmService } from '../services/api'

const props = defineProps({
  companyId: {
    type: Number,
    default: null
  },
  contactId: {
    type: Number,
    default: null
  },
  dealId: {
    type: Number,
    default: null
  }
})

const activities = ref([])
const loading = ref(false)
const dialog = ref(false)
const activityForm = ref({
  activity_type: 'note',
  subject: '',
  description: '',
  company: props.companyId || null,
  contact: props.contactId || null,
  deal: props.dealId || null
})

const activityTypes = [
  { value: 'note', label: 'Note', icon: 'mdi-note-text' },
  { value: 'call', label: 'Call', icon: 'mdi-phone' },
  { value: 'email', label: 'Email', icon: 'mdi-email' },
  { value: 'meeting', label: 'Meeting', icon: 'mdi-calendar' },
  { value: 'task', label: 'Task', icon: 'mdi-check-circle' },
  { value: 'other', label: 'Other', icon: 'mdi-dots-horizontal' }
]

const loadActivities = async () => {
  loading.value = true
  try {
    const params = {}
    if (props.companyId) params.company = props.companyId
    if (props.contactId) params.contact = props.contactId
    if (props.dealId) params.deal = props.dealId
    
    activities.value = await crmService.getActivities(params)
  } catch (error) {
    console.error('Failed to load activities:', error)
  } finally {
    loading.value = false
  }
}

const openDialog = () => {
  activityForm.value = {
    activity_type: 'note',
    subject: '',
    description: '',
    company: props.companyId || null,
    contact: props.contactId || null,
    deal: props.dealId || null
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

onMounted(() => {
  loadActivities()
})

watch([() => props.companyId, () => props.contactId, () => props.dealId], () => {
  loadActivities()
})
</script>

<template>
  <div>
    <v-card elevation="2">
      <v-card-title class="d-flex align-center justify-space-between bg-grey-lighten-4">
        <div class="d-flex align-center">
          <v-icon class="mr-2" color="primary">mdi-history</v-icon>
          <span class="text-h6 font-weight-bold">Activity Timeline</span>
        </div>
        <v-btn
          color="primary"
          size="small"
          prepend-icon="mdi-plus"
          @click="openDialog"
        >
          Add Activity
        </v-btn>
      </v-card-title>
      <v-divider></v-divider>
      
      <v-card-text class="pa-0">
        <div v-if="loading" class="text-center py-8">
          <v-progress-circular indeterminate color="primary"></v-progress-circular>
        </div>
        
        <div v-else-if="activities.length === 0" class="text-center py-8 text-grey">
          <v-icon size="48" color="grey-lighten-1" class="mb-2">mdi-information-outline</v-icon>
          <p>No activities yet. Add your first activity to start tracking interactions.</p>
        </div>
        
        <v-timeline v-else density="compact" side="end" class="pa-4">
          <v-timeline-item
            v-for="activity in activities"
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
                    <div class="d-flex align-center mb-2">
                      <v-chip
                        :color="getActivityColor(activity.activity_type)"
                        size="small"
                        variant="flat"
                        class="mr-2"
                      >
                        {{ activity.activity_type_display }}
                      </v-chip>
                      <span class="text-caption text-grey">{{ formatDate(activity.created_at) }}</span>
                    </div>
                    <h4 class="text-subtitle-1 font-weight-bold mb-1">{{ activity.subject }}</h4>
                    <p class="text-body-2 text-grey-darken-1 mb-2">{{ activity.description }}</p>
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
            :items="activityTypes"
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
  </div>
</template>

<style scoped>
.v-timeline-item {
  padding-bottom: 16px;
}
</style>

