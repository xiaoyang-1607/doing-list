<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import type { Task } from '../../shared/types'
import { taskFilterId, taskStatusFilter } from '../composables/taskFilter'
import { categoriesRevision } from '../composables/categoriesSync'
import { isTaskDrawerOpen } from '../composables/taskDrawer'
import { showToast } from '../composables/toast'
import { msgFromCatch } from '../utils/error'
import TaskCard from '../components/TaskCard.vue'
import TaskDrawer from '../components/TaskDrawer.vue'

const tasks = ref<Task[]>([])
const drawerOpen = ref(false)
const drawerTaskId = ref<number | null>(null)
const thumbUrls = ref<Record<number, string | null>>({})
const query = ref('')
const loading = ref(true)
const loadFailed = ref(false)
let loadRequest = 0

const visibleTasks = computed(() => {
  const keyword = query.value.trim().toLocaleLowerCase()
  if (!keyword) return tasks.value
  return tasks.value.filter((task) =>
    [task.title, task.description, task.category_name].some((value) =>
      value?.toLocaleLowerCase().includes(keyword)
    )
  )
})
const hasFilters = computed(() =>
  Boolean(query.value.trim()) || taskFilterId.value !== 'all' || taskStatusFilter.value !== 'all'
)

async function loadTasks() {
  const request = ++loadRequest
  loading.value = true
  loadFailed.value = false
  let entries: Task[]
  try {
    entries = await window.api.tasks.list(taskFilterId.value, taskStatusFilter.value)
  } catch (e) {
    if (request !== loadRequest) return
    loading.value = false
    loadFailed.value = true
    showToast(`加载任务失败：${msgFromCatch(e)}`, 'error')
    return
  }
  if (request !== loadRequest) return
  tasks.value = entries
  thumbUrls.value = {}
  loading.value = false

  const thumbnails = await Promise.all(entries.map(async (task) => {
    const first = task.attachment_paths[0]
    const url = first ? await window.api.attachments.resolveUrl(first).catch(() => null) : null
    return [task.id, url] as const
  }))
  if (request === loadRequest) thumbUrls.value = Object.fromEntries(thumbnails)
}

onMounted(loadTasks)
watch([taskFilterId, taskStatusFilter, categoriesRevision], loadTasks)

watch(drawerOpen, (v) => {
  isTaskDrawerOpen.value = v
})
onUnmounted(() => {
  loadRequest++
  isTaskDrawerOpen.value = false
})

function clearFilters() {
  query.value = ''
  taskFilterId.value = 'all'
  taskStatusFilter.value = 'all'
}

function openNew() {
  drawerTaskId.value = null
  drawerOpen.value = true
}

function openTask(id: number) {
  drawerTaskId.value = id
  drawerOpen.value = true
}

function closeDrawer() {
  drawerOpen.value = false
}

async function onSaved() {
  await loadTasks()
}
</script>

<template>
  <div class="flex h-full flex-col">
    <header class="workspace-header">
      <h2 class="workspace-title">任务</h2>
      <button type="button" class="ui-button ui-button-primary" @click="openNew">＋ 新建任务</button>
    </header>

    <div class="flex min-h-0 flex-1 flex-col px-4 xl:px-6">
      <div class="flex shrink-0 flex-wrap items-center gap-3 py-4">
        <label class="sr-only" for="task-search">搜索任务</label>
        <input id="task-search" v-model="query" type="search" class="ui-field w-full max-w-sm" placeholder="搜索标题、描述或分类…" />
        <button v-if="hasFilters" type="button" class="ui-button" @click="clearFilters">清除筛选</button>
        <p v-if="!loading && !loadFailed" role="status" class="ml-auto text-sm tabular-nums text-slate-400">{{ visibleTasks.length }} 项任务</p>
      </div>
      <div class="min-h-0 flex-1 overflow-y-auto pb-6" :aria-busy="loading">
        <div v-if="loading || loadFailed || !visibleTasks.length" class="workspace-panel flex flex-col items-center gap-4 px-6 py-16 text-slate-300">
          <p v-if="loading" role="status">正在加载任务…</p>
          <template v-else-if="loadFailed">
            <p>无法加载任务</p>
            <button type="button" class="ui-button" @click="loadTasks">重新加载</button>
          </template>
          <template v-else>
            <p>{{ hasFilters ? '没有符合条件的任务' : '暂无任务' }}</p>
            <button v-if="!hasFilters" type="button" class="ui-button" @click="openNew">创建第一个任务</button>
          </template>
        </div>
        <div v-else class="grid gap-4 pt-1 sm:grid-cols-2 xl:grid-cols-3 2xl:grid-cols-4">
          <TaskCard v-for="task in visibleTasks" :key="task.id" :task="task" :image-url="thumbUrls[task.id]" @open="openTask" />
        </div>
      </div>
    </div>

    <TaskDrawer
      :open="drawerOpen"
      :task-id="drawerTaskId"
      @close="closeDrawer"
      @saved="onSaved"
    />
  </div>
</template>
