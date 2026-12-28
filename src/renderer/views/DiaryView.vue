<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { onBeforeRouteLeave } from 'vue-router'
import { formatLocalDateYmd } from '../../shared/datetime'
import type { Diary, DiaryTaskHint } from '../../shared/types'
import {
  buildTaskExcerpt,
  parseDiaryContent,
  replaceTaskExcerpt,
  serializeVisibleDiaryContent,
  updateTaskExcerptRange,
  type TaskExcerptRange
} from '../../shared/diaryExcerpt'
import { showToast } from '../composables/toast'
import { msgFromCatch } from '../utils/error'
import { toPlain } from '../utils/ipcPayload'

const today = formatLocalDateYmd(new Date())

const diaries = ref<Diary[]>([])
const selectedDate = ref(today)
const title = ref('')
const content = ref('')
const taskExcerptRange = ref<TaskExcerptRange | null>(null)
const saving = ref(false)
const loadingDay = ref(true)
const switchingDay = ref(false)
const dayLoadFailed = ref(false)
const importing = ref(false)
const exporting = ref(false)
const saveFailed = ref(false)
const bodyEditor = ref<HTMLTextAreaElement | null>(null)
const persistedTitle = ref('')
const persistedContent = ref('')
const serializedContent = computed(() =>
  serializeVisibleDiaryContent(content.value, taskExcerptRange.value)
)
const dirty = computed(
  () => title.value !== persistedTitle.value || serializedContent.value !== persistedContent.value
)
const editorUnavailable = computed(() =>
  loadingDay.value || switchingDay.value || dayLoadFailed.value || exporting.value
)
const saveStatus = computed(() => {
  if (loadingDay.value) return '正在加载…'
  if (dayLoadFailed.value) return '加载失败'
  if (saving.value) return '正在保存…'
  if (saveFailed.value) return '保存失败，可重试'
  if (dirty.value) return '等待自动保存…'
  return diaries.value.some((diary) => diary.date === selectedDate.value) ? '已保存' : '新日记'
})
let autoSaveTimer: number | undefined
let importGeneration = 0
let saveInFlight: Promise<boolean> | null = null

async function loadList() {
  try {
    const entries = await window.api.diaries.list()
    const merged = new Map(entries.map((diary) => [diary.date, diary]))
    for (const diary of diaries.value) merged.set(diary.date, diary)
    diaries.value = [...merged.values()].sort((a, b) => b.date.localeCompare(a.date))
  } catch (e) {
    showToast(`加载日记列表失败：${msgFromCatch(e)}`, 'error')
  }
}

async function loadDay(date = selectedDate.value): Promise<boolean> {
  loadingDay.value = true
  try {
    const d = await window.api.diaries.getByDate(date)
    const storedContent = d?.content ?? ''
    const parsed = parseDiaryContent(storedContent)
    title.value = d?.title ?? ''
    content.value = parsed.content
    taskExcerptRange.value = parsed.taskExcerptRange
    persistedTitle.value = title.value
    persistedContent.value = serializeVisibleDiaryContent(parsed.content, parsed.taskExcerptRange)
    dayLoadFailed.value = false
    saveFailed.value = false
    return true
  } catch (e) {
    showToast(`加载日记失败：${msgFromCatch(e)}`, 'error')
    return false
  } finally {
    loadingDay.value = false
  }
}

async function reloadDay() {
  dayLoadFailed.value = !(await loadDay())
}

onMounted(() => {
  void loadList()
  void reloadDay()
})

async function persistCurrent(showSuccess: boolean): Promise<boolean> {
  if (autoSaveTimer !== undefined) window.clearTimeout(autoSaveTimer)
  autoSaveTimer = undefined
  if (saveInFlight) {
    const saved = await saveInFlight
    return saved && (!dirty.value || (await persistCurrent(showSuccess)))
  }
  if (!dirty.value) {
    if (showSuccess) showToast('当前内容已保存', 'info')
    return true
  }
  const snapshot = {
    date: selectedDate.value,
    title: title.value,
    content: serializedContent.value
  }
  saving.value = true
  saveFailed.value = false
  const operation = (async () => {
    try {
      const saved = await window.api.diaries.upsert(toPlain(snapshot))
      if (selectedDate.value === snapshot.date) {
        persistedTitle.value = snapshot.title
        persistedContent.value = snapshot.content
      }
      diaries.value = [saved, ...diaries.value.filter((diary) => diary.date !== saved.date)]
        .sort((a, b) => b.date.localeCompare(a.date))
      if (showSuccess) showToast('日记已保存', 'success')
      return true
    } catch (e) {
      saveFailed.value = true
      showToast(`保存失败：${msgFromCatch(e)}`, 'error')
      return false
    } finally {
      saving.value = false
    }
  })()
  saveInFlight = operation
  const saved = await operation
  if (saveInFlight === operation) saveInFlight = null
  return saved
}

async function saveDiary() {
  if (editorUnavailable.value || saving.value) return
  await persistCurrent(true)
}

function scheduleAutoSave() {
  if (loadingDay.value || !dirty.value) return
  if (autoSaveTimer !== undefined) window.clearTimeout(autoSaveTimer)
  autoSaveTimer = window.setTimeout(() => {
    void persistCurrent(false)
  }, 1_000)
}

watch(title, scheduleAutoSave, { flush: 'sync' })
const editableContent = computed({
  get: () => content.value,
  set(nextContent: string) {
    if (editorUnavailable.value) return
    taskExcerptRange.value = updateTaskExcerptRange(content.value, nextContent, taskExcerptRange.value)
    content.value = nextContent
    scheduleAutoSave()
  }
})

async function switchDate(date: string) {
  if (!date || date === selectedDate.value || loadingDay.value || switchingDay.value || exporting.value) return
  switchingDay.value = true
  importGeneration++
  importing.value = false
  try {
    const saved = await persistCurrent(false)
    if (!saved && dirty.value && !confirm('当前日记保存失败，仍要切换日期吗？')) return
    if (await loadDay(date)) selectedDate.value = date
  } finally {
    switchingDay.value = false
  }
}

function onDateInput(event: Event) {
  const input = event.target as HTMLInputElement
  const date = input.value
  input.value = selectedDate.value
  void switchDate(date)
}

onBeforeRouteLeave(async () => {
  if (switchingDay.value || exporting.value) return false
  switchingDay.value = true
  try {
    const saved = await persistCurrent(false)
    const leaving = saved || !dirty.value || confirm('当前日记保存失败，仍要离开吗？')
    if (leaving) importGeneration++
    return leaving
  } finally {
    switchingDay.value = false
  }
})

onBeforeUnmount(() => {
  importGeneration++
  if (autoSaveTimer !== undefined) window.clearTimeout(autoSaveTimer)
})

async function importTasks() {
  if (editorUnavailable.value || importing.value) return
  const date = selectedDate.value
  const request = ++importGeneration
  importing.value = true
  let hints: DiaryTaskHint[]
  try {
    hints = await window.api.diaries.tasksForDay(date)
  } catch (e) {
    if (request === importGeneration) showToast(`读取任务失败：${msgFromCatch(e)}`, 'error')
    return
  } finally {
    if (request === importGeneration) importing.value = false
  }
  if (request !== importGeneration || editorUnavailable.value) return
  if (!hints.length) {
    showToast('该日暂无可引入的任务', 'info')
    return
  }
  const hasUnboundedLegacyBlock =
    !taskExcerptRange.value && /—— (?:.+ 任务摘录|今日任务摘录) ——/.test(content.value)
  const updated = replaceTaskExcerpt(
    content.value,
    taskExcerptRange.value,
    buildTaskExcerpt(date, hints)
  )
  content.value = updated.content
  taskExcerptRange.value = updated.taskExcerptRange
  scheduleAutoSave()
  bodyEditor.value?.focus()
  if (hasUnboundedLegacyBlock) {
    showToast('检测到无结束边界的旧版摘录；为保护正文已保留，请手动删除旧块一次', 'info', 7_000)
  } else {
    showToast(`已引入 ${hints.length} 条任务摘要`, 'success')
  }
}

async function exportDiary(mode: 'one' | 'all') {
  if (editorUnavailable.value || exporting.value) return
  exporting.value = true
  try {
    if (mode === 'all' && !(await persistCurrent(false))) return
    const result = await window.api.diaries.exportToFile(
      mode === 'one'
        ? { mode, date: selectedDate.value, title: title.value, content: serializedContent.value }
        : { mode }
    )
    if ('ok' in result) showToast(mode === 'one' ? '本篇日记已导出' : '全部日记已导出', 'success')
  } catch (e) {
    showToast(`导出失败：${msgFromCatch(e)}`, 'error')
  } finally {
    exporting.value = false
  }
}
</script>

<template>
  <section class="flex h-full flex-col" @keydown.ctrl.s.prevent="saveDiary" @keydown.meta.s.prevent="saveDiary">
    <header class="workspace-header">
      <h2 class="workspace-title">日记</h2>
      <div class="flex flex-wrap items-center gap-2">
        <button type="button" class="ui-button" :disabled="editorUnavailable || exporting" @click="exportDiary('one')">导出本篇</button>
        <button type="button" class="ui-button" :disabled="editorUnavailable || exporting || (!diaries.length && !dirty)" @click="exportDiary('all')">导出全部</button>
      </div>
    </header>

    <div class="flex min-h-0 flex-1">
      <aside class="w-40 shrink-0 overflow-y-auto border-r border-surface-border bg-surface/50 p-3 xl:w-56" aria-label="日记时间线">
        <h3 class="px-2 pb-3 pt-2 text-sm font-semibold text-slate-300">时间线</h3>
        <p v-if="!diaries.length" class="px-2 text-sm text-slate-400">暂无日记</p>
        <button
          v-for="diary in diaries"
          :key="diary.id"
          type="button"
          class="mb-1 flex w-full min-w-0 flex-col rounded-lg border border-transparent px-3 py-2.5 text-left transition hover:bg-white/5 disabled:opacity-60"
          :class="selectedDate === diary.date ? 'border-accent/30 bg-accent/15 text-white' : 'text-slate-300'"
          :aria-current="selectedDate === diary.date ? 'date' : undefined"
          :disabled="loadingDay || switchingDay || exporting"
          @click="switchDate(diary.date)"
        >
          <time class="text-xs tabular-nums text-slate-400" :datetime="diary.date">{{ diary.date }}</time>
          <span class="w-full truncate text-sm font-medium" :title="diary.title">{{ diary.title || '无标题' }}</span>
        </button>
      </aside>

      <div class="flex min-w-0 flex-1 flex-col overflow-y-auto p-4 xl:p-6">
        <div class="workspace-panel mx-auto flex min-h-[400px] w-full max-w-5xl flex-1 flex-col">
          <div class="flex flex-wrap items-center gap-2 border-b border-surface-border px-4 py-3 xl:px-5">
            <label class="sr-only" for="diary-date">日记日期</label>
            <input id="diary-date" :value="selectedDate" type="date" class="ui-field" :disabled="loadingDay || switchingDay || exporting" @change="onDateInput" />
            <button type="button" class="ui-button" :disabled="selectedDate === today || loadingDay || switchingDay || exporting" @click="switchDate(today)">今天</button>
            <button type="button" class="ui-button ml-auto" :disabled="editorUnavailable || importing" @click="importTasks">
              {{ importing ? '正在引入…' : '引入任务摘录' }}
            </button>
          </div>

          <div v-if="dayLoadFailed && !loadingDay" class="flex flex-1 flex-col items-center justify-center gap-3 p-5 text-slate-300">
            <p>无法加载这篇日记</p>
            <button type="button" class="ui-button" :disabled="switchingDay" @click="reloadDay">重新加载</button>
          </div>
          <div v-else class="flex min-h-0 flex-1 flex-col px-4 pt-4 xl:px-5" :aria-busy="loadingDay">
            <label class="sr-only" for="diary-title">标题</label>
            <input id="diary-title" v-model="title" class="w-full rounded-md bg-transparent px-2 py-2 text-xl font-semibold text-white placeholder:text-slate-400" :disabled="editorUnavailable" placeholder="日记标题（可选）" />
            <label class="sr-only" for="diary-body">正文</label>
            <textarea id="diary-body" ref="bodyEditor" v-model="editableContent" class="mt-2 min-h-48 w-full flex-1 resize-none rounded-md bg-transparent px-2 py-3 text-base leading-8 text-slate-100 placeholder:text-slate-400" :disabled="editorUnavailable" placeholder="写下今天的经历或想法…" />
          </div>

          <footer class="flex flex-wrap items-center justify-between gap-2 border-t border-surface-border px-4 py-3 xl:px-5">
            <span role="status" class="text-sm" :class="saveFailed || dayLoadFailed ? 'text-rose-300' : dirty ? 'text-amber-300' : 'text-slate-400'">{{ saveStatus }}</span>
            <button type="button" class="ui-button ui-button-primary" :disabled="editorUnavailable || saving || !dirty" aria-keyshortcuts="Control+S Meta+S" title="保存日记（Ctrl+S）" @click="saveDiary">保存日记</button>
          </footer>
        </div>
      </div>
    </div>
  </section>
</template>
