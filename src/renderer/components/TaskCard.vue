<script setup lang="ts">
import { formatLocalDateYmd, parseStoredTime } from '../../shared/datetime'
import type { Task } from '../../shared/types'

defineProps<{ task: Task; imageUrl?: string | null }>()
const emit = defineEmits<{ open: [id: number] }>()

const statusLabel: Record<string, string> = {
  todo: '未开始',
  doing: '进行中',
  done: '已完成'
}

const statusClass: Record<string, string> = {
  todo: 'bg-slate-600/40 text-slate-300',
  doing: 'bg-amber-500/20 text-amber-300',
  done: 'bg-emerald-500/20 text-emerald-300'
}

function formatTaskDate(iso: string) {
  return formatLocalDateYmd(parseStoredTime(iso))
}
</script>

<template>
  <article
    class="workspace-panel group relative flex flex-col overflow-hidden transition-colors hover:border-accent/60 focus-within:ring-2 focus-within:ring-blue-300"
  >
    <div v-if="imageUrl" class="aspect-video w-full overflow-hidden bg-black/30">
      <img :src="imageUrl" alt="" loading="lazy" class="h-full w-full object-cover" />
    </div>
    <div class="flex flex-1 flex-col p-4">
      <div class="mb-2 flex items-start justify-between gap-2">
        <h3 class="min-w-0 break-words font-medium leading-snug text-white">
          <button type="button" class="line-clamp-2 text-left after:absolute after:inset-0" @click="emit('open', task.id)">{{ task.title }}</button>
        </h3>
        <span
          class="shrink-0 rounded-full px-2 py-0.5 text-[11px] font-medium"
          :class="statusClass[task.status] ?? statusClass.todo"
        >
          {{ statusLabel[task.status] }}
        </span>
      </div>
      <p v-if="task.description" class="mb-4 line-clamp-2 break-words text-sm text-slate-400">
        {{ task.description }}
      </p>
      <div class="mt-auto flex items-center justify-between gap-2 pt-2 text-xs text-slate-400">
        <span v-if="task.category_name" class="truncate rounded bg-white/5 px-2 py-0.5">{{ task.category_name }}</span>
        <span v-else>未分类</span>
        <time :datetime="task.created_at">{{ formatTaskDate(task.created_at) }}</time>
      </div>
    </div>
  </article>
</template>
