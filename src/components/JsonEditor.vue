<template>
  <div class="h-full flex bg-layer-01">
    <!-- 左側: JSON エディタ -->
    <div class="flex-1 flex flex-col border-r border-border-subtle-01">
      <!-- ツールバー -->
      <div class="px-4 py-3 border-b border-border-subtle-01 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <span v-if="hasChanges" class="text-xs text-text-primary border-l-4 border-support-warning pl-2">{{ t('common.unsaved') }}</span>
        </div>
        <div class="flex gap-2">
          <button
            @click="formatJson"
            class="px-3 py-1 btn-tertiary text-sm transition-colors"
          >
            {{ t('common.format') }}
          </button>
          <button
            @click="resetToLayout"
            :disabled="!hasChanges"
            :class="[
              'px-3 py-1 text-sm transition-colors',
              hasChanges
                ? 'btn-primary'
                : 'bg-layer-02 text-text-helper cursor-not-allowed'
            ]"
            :title="t('jsonEditor.resetTooltip')"
          >
            {{ t('common.reset') }}
          </button>
          <button
            @click="applyChanges"
            :disabled="!hasChanges"
            :class="[
              'px-3 py-1 text-sm transition-colors',
              hasChanges
                ? 'btn-primary'
                : 'bg-layer-02 text-text-helper cursor-not-allowed'
            ]"
          >
            {{ t('common.apply') }}
          </button>
        </div>
      </div>

      <!-- KLE インポート用の非表示input -->
      <input
        ref="kleFileInput"
        type="file"
        accept=".json,application/json"
        @change="handleKLEFileUpload"
        class="hidden"
      />

      <!-- エラー表示 -->
      <div v-if="error" class="px-4 py-3 bg-layer-02 border-b border-support-error">
        <div class="flex items-start gap-2">
          <CircleAlert :size="20" class="text-text-error shrink-0 mt-0.5" aria-hidden="true" />
          <div class="flex-1">
            <p class="text-sm font-semibold text-text-error">{{ t('jsonEditor.jsonError') }}</p>
            <p class="text-xs text-text-error mt-1">{{ error }}</p>
          </div>
          <button @click="error = null" class="text-text-error" :aria-label="t('common.close')">
            <X :size="20" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- JSON エディタ -->
      <div class="flex-1 overflow-hidden">
        <textarea
          v-model="jsonText"
          @input="onInput"
          class="w-full h-full p-4 control font-mono text-sm resize-none"
          spellcheck="false"
        ></textarea>
      </div>

      <!-- ステータスバー -->
      <div class="px-4 py-2 border-t border-border-subtle-01 flex items-center justify-between text-xs text-text-secondary">
        <div>
          {{ lineCount }} {{ t('jsonEditor.lines') }}, {{ charCount }} {{ t('jsonEditor.chars') }}
        </div>
        <div>
          {{ t('jsonEditor.keyCount') }} {{ keyCount }}
        </div>
      </div>
    </div>

    <!-- 右側: プロパティパネル -->
    <div class="w-80 flex flex-col bg-layer-01">
      <!-- スクロール可能なコンテンツ -->
      <div class="flex-1 overflow-auto">
        <!-- インポート -->
        <div class="border-b border-border-subtle-01">
          <div class="px-4 py-3">
            <h2 class="text-base font-semibold text-text-primary">{{ t('jsonEditor.import') }}</h2>
            <p class="text-sm text-text-secondary mt-1">{{ t('jsonEditor.importDescription') }}</p>
          </div>
          <div class="px-4 pb-4">
            <button
              @click="triggerKLEImport"
              class="w-full px-4 py-2 btn-tertiary font-medium transition-colors"
            >
              {{ t('jsonEditor.importKLE') }}
            </button>
          </div>
        </div>

        <!-- エクスポート -->
        <div class="border-b border-border-subtle-01">
          <div class="px-4 py-3">
            <h2 class="text-base font-semibold text-text-primary">{{ t('jsonEditor.export') }}</h2>
            <p class="text-sm text-text-secondary mt-1">{{ t('jsonEditor.exportDescription') }}</p>
          </div>
          <div class="px-4 pb-4">
            <div class="space-y-3">
              <button
                @click="handleExportQMK"
                class="w-full px-4 py-2 btn-tertiary font-medium transition-colors"
              >
                {{ t('jsonEditor.exportQMK') }}
              </button>
              <button
                @click="handleExportVial"
                class="w-full px-4 py-2 btn-tertiary font-medium transition-colors"
              >
                {{ t('jsonEditor.exportVial') }}
              </button>
              <button
                @click="handleExportKeymapC"
                class="w-full px-4 py-2 btn-tertiary font-medium transition-colors"
              >
                {{ t('jsonEditor.exportKeymapC') }}
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { CircleAlert, X } from 'lucide-vue-next'
import { ref, computed, watch, onMounted } from 'vue'
import { useI18n } from 'vue-i18n'
import { useKeyboardStore } from '../stores/keyboard'
import type { KeyboardLayout } from '../types/keyboard'
import { exportToQMK, exportToVial, exportToQMKKeymapC, downloadJSON, downloadText } from '../utils/export'
import { parseKLEJson } from '../utils/kle-import'
import { showToast } from '../composables/useToast'

const { t } = useI18n()

interface Emits {
  (e: 'switch-to-layout'): void
}

const emit = defineEmits<Emits>()
const store = useKeyboardStore()

const jsonText = ref('')
const hasChanges = ref(false)
const error = ref<string | null>(null)

// KLE インポート用
const kleFileInput = ref<HTMLInputElement | null>(null)

// 統計情報
const lineCount = computed(() => jsonText.value.split('\n').length)
const charCount = computed(() => jsonText.value.length)
const keyCount = computed(() => {
  try {
    const data = JSON.parse(jsonText.value)
    return data.keys?.length || 0
  } catch {
    return 0
  }
})

// 初期化時にJSONテキストをストアから読み込む
onMounted(() => {
  loadFromStore()
})

// ストアが変更されたら自動的にJSONを更新（レイアウトタブでの変更を反映）
watch(
  () => store.layout,
  () => {
    if (!hasChanges.value) {
      loadFromStore()
    }
  },
  { deep: true }
)

function loadFromStore() {
  jsonText.value = JSON.stringify(store.layout, null, 2)
  hasChanges.value = false
  error.value = null
}

function onInput() {
  hasChanges.value = true
  error.value = null
}

function formatJson() {
  try {
    const parsed = JSON.parse(jsonText.value)
    jsonText.value = JSON.stringify(parsed, null, 2)
    hasChanges.value = true
  } catch (e) {
    error.value = e instanceof Error ? e.message : t('jsonEditor.invalidJson')
  }
}

function resetToLayout() {
  // 編集内容を破棄してレイアウト画面の状態に戻す
  loadFromStore()
}

function applyChanges() {
  try {
    // JSONをパース
    const parsed = JSON.parse(jsonText.value)

    // 基本的なバリデーション
    if (!parsed || typeof parsed !== 'object') {
      throw new Error(t('jsonEditor.rootObjectRequired'))
    }

    if (!Array.isArray(parsed.keys)) {
      throw new Error(t('jsonEditor.keysArrayRequired'))
    }

    // 各キーの検証
    for (let i = 0; i < parsed.keys.length; i++) {
      const key = parsed.keys[i]
      if (!key.id) {
        throw new Error(t('jsonEditor.keyIdRequired', { index: i }))
      }
      if (typeof key.x !== 'number') {
        throw new Error(t('jsonEditor.keyXNumber', { index: i }))
      }
      if (typeof key.y !== 'number') {
        throw new Error(t('jsonEditor.keyYNumber', { index: i }))
      }
      if (typeof key.width !== 'number') {
        throw new Error(t('jsonEditor.keyWidthNumber', { index: i }))
      }
      if (typeof key.height !== 'number') {
        throw new Error(t('jsonEditor.keyHeightNumber', { index: i }))
      }
      if (!key.legend || typeof key.legend !== 'object') {
        throw new Error(t('jsonEditor.keyLegendObject', { index: i }))
      }
      if (!key.matrix || typeof key.matrix !== 'object') {
        throw new Error(t('jsonEditor.keyMatrixObject', { index: i }))
      }
      // keycodeまたはkeycodesがあればバリデーション（どちらも任意）
      if (key.keycode && typeof key.keycode !== 'string') {
        throw new Error(t('jsonEditor.keyKeycodeString', { index: i }))
      }
      if (key.keycodes && typeof key.keycodes !== 'object') {
        throw new Error(t('jsonEditor.keyKeycodesObject', { index: i }))
      }
    }

    // 検証成功 - ストアに適用
    // サニタイズはloadLayout内で実行されるが、JSONテキストは更新しない
    // （編集中は一時的な値を保持するため、レイアウトビューで反映）
    const hasCorrectedValues = store.loadLayout(parsed as KeyboardLayout)
    hasChanges.value = false
    error.value = null

    if (hasCorrectedValues) {
      showToast(t('toast.valuesCorrected'), 'success')
    }

  } catch (e) {
    error.value = e instanceof Error ? e.message : t('jsonEditor.applyFailed')
    emit('switch-to-layout')
  }
}

// KLE インポート
function triggerKLEImport() {
  kleFileInput.value?.click()
}

function handleKLEFileUpload(event: Event) {
  const target = event.target as HTMLInputElement
  const file = target.files?.[0]

  if (!file) return

  const reader = new FileReader()
  reader.onload = (e) => {
    try {
      const jsonString = e.target?.result as string
      const importedLayout = parseKLEJson(jsonString)

      // ストアにロード
      const hasCorrectedValues = store.loadLayout(importedLayout)

      // エディタ表示更新
      loadFromStore()

      // エラークリア
      error.value = null

      if (hasCorrectedValues) {
        showToast(t('toast.valuesCorrected'), 'success')
      }
    } catch (err) {
      error.value = t('jsonEditor.kleImportError', { message: err instanceof Error ? err.message : t('jsonEditor.kleReadFailed') })
    }
  }

  reader.onerror = () => {
    error.value = t('jsonEditor.fileReadFailed')
  }

  reader.readAsText(file)

  // 同じファイルを再選択可能にする
  target.value = ''
}

// エクスポート機能
function handleExportQMK() {
  try {
    const qmkJson = exportToQMK(store.layout)
    const filename = 'keyboard.json'
    downloadJSON(qmkJson, filename)
  } catch (err) {
    console.error('QMK export error:', err)
    alert(t('jsonEditor.qmkExportError'))
  }
}

function handleExportVial() {
  try {
    const vialJson = exportToVial(store.layout)
    const filename = `vial.json`
    downloadJSON(vialJson, filename)
  } catch (err) {
    console.error('Vial export error:', err)
    alert(t('jsonEditor.vialExportError'))
  }
}

function handleExportKeymapC() {
  try {
    const keymapC = exportToQMKKeymapC(store.layout)
    const filename = 'keymap.c'
    downloadText(keymapC, filename)
  } catch (err) {
    console.error('keymap.c export error:', err)
    const errorMessage = err instanceof Error ? err.message : t('jsonEditor.keymapExportError')
    alert(errorMessage)
  }
}
</script>

<style scoped>
textarea {
  tab-size: 2;
  -moz-tab-size: 2;
}
</style>
