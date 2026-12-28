<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { showToast } from '../composables/toast'
import { msgFromCatch } from '../utils/error'

const baseUrl = ref('https://api.openai.com/v1')
const apiKey = ref('')
const model = ref('gpt-4o-mini')
const hasApiKey = ref(false)
const clearApiKey = ref(false)
const saving = ref(false)
const updateChecking = ref(false)
const updateHint = ref('')

async function load() {
  try {
    const config = await window.api.aiConfig.get()
    baseUrl.value = config.baseUrl
    model.value = config.model
    hasApiKey.value = config.hasApiKey
  } catch (e) {
    showToast(`加载设置失败：${msgFromCatch(e)}`, 'error')
  }
}

onMounted(load)

async function save() {
  if (saving.value) return
  saving.value = true
  try {
    const config = await window.api.aiConfig.save({
      baseUrl: baseUrl.value.trim(),
      model: model.value.trim(),
      apiKey: apiKey.value || undefined,
      clearApiKey: clearApiKey.value
    })
    hasApiKey.value = config.hasApiKey
    apiKey.value = ''
    clearApiKey.value = false
    showToast('AI 设置已保存', 'success')
  } catch (e) {
    showToast(`保存失败：${msgFromCatch(e)}`, 'error')
  } finally {
    saving.value = false
  }
}

async function checkUpdate() {
  updateHint.value = ''
  updateChecking.value = true
  try {
    const r = await window.api.checkUpdates()
    if ('skipped' in r && r.skipped) {
      updateHint.value = r.message
      showToast(r.message, 'info')
      return
    }
    if ('ok' in r && r.ok) {
      const remote = r.remoteVersion
      updateHint.value = remote
        ? `当前 ${r.current} · 远端 ${remote}`
        : `当前 ${r.current}（已是最新或尚未发布更高版本）`
      showToast('检查完成', 'success')
    } else if ('message' in r) {
      updateHint.value = r.message
      showToast(`检查失败：${r.message}`, 'error')
    }
  } catch (e) {
    const m = msgFromCatch(e)
    updateHint.value = m
    showToast(`检查失败：${m}`, 'error')
  } finally {
    updateChecking.value = false
  }
}
</script>

<template>
  <div class="flex h-full flex-col">
    <header class="workspace-header">
      <h2 class="workspace-title">设置</h2>
    </header>

    <div class="flex-1 overflow-y-auto p-4 xl:p-6">
      <div class="mx-auto max-w-2xl space-y-4">
        <form class="workspace-panel space-y-4 p-5" @submit.prevent="save">
          <h3 class="font-semibold text-white">AI 任务分析</h3>
          <div>
            <label class="mb-1 block text-sm text-slate-300" for="ai-base-url">接口地址</label>
            <input id="ai-base-url" v-model="baseUrl" type="url" autocomplete="off" class="ui-field w-full" placeholder="https://api.openai.com/v1" />
          </div>
          <div>
            <label class="mb-1 block text-sm text-slate-300" for="ai-api-key">API Key</label>
            <input
              id="ai-api-key"
              v-model="apiKey"
              type="password"
              autocomplete="off"
              class="ui-field w-full"
              :disabled="clearApiKey"
              :placeholder="hasApiKey ? '已安全保存，留空则保留现有密钥' : '填写 API Key'"
            />
            <label v-if="hasApiKey" class="mt-2 flex items-center gap-2 text-sm text-slate-400">
              <input v-model="clearApiKey" type="checkbox" />
              清除已保存的 API Key
            </label>
          </div>
          <div>
            <label class="mb-1 block text-sm text-slate-300" for="ai-model">模型名称</label>
            <input id="ai-model" v-model="model" type="text" class="ui-field w-full" placeholder="gpt-4o-mini" />
          </div>
          <button type="submit" class="ui-button ui-button-primary" :disabled="saving">
            {{ saving ? '保存中…' : '保存 AI 设置' }}
          </button>
        </form>

        <section class="workspace-panel space-y-4 p-5">
          <h3 class="font-semibold text-white">应用更新</h3>
          <div class="flex flex-wrap items-center gap-3">
            <button type="button" class="ui-button" :disabled="updateChecking" @click="checkUpdate">
              {{ updateChecking ? '检查中…' : '检查更新' }}
            </button>
            <a
              class="text-sm text-blue-300 hover:underline"
              href="https://github.com/xiaoyang-1607/doing-list/releases"
              target="_blank"
              rel="noopener noreferrer"
            >查看 GitHub 发布</a>
          </div>
          <p v-if="updateHint" role="status" class="text-sm text-slate-400">{{ updateHint }}</p>
        </section>
      </div>
    </div>
  </div>
</template>
