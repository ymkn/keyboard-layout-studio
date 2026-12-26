<template>
  <div
    v-if="isOpen"
    class="fixed inset-0 z-50 flex items-center justify-center bg-overlay"
    @click.self="$emit('close')"
  >
    <div class="flex flex-col rounded-lg max-w-[95vw] max-h-[95vh]">
      <!-- ヘッダー -->
      <div class="flex items-center justify-between rounded-t-lg bg-layer-02 px-4 py-3">
        <span class="text-text-primary font-medium">{{ t('dialogs.screenshot.title') }}</span>
        <div class="flex items-center gap-4">
          <!-- タイトル表示トグル -->
          <label class="flex items-center gap-2 cursor-pointer">
            <input
              type="checkbox"
              v-model="showTitle"
              class="w-4 h-4 accent-interactive"
            />
            <span class="text-xs text-text-secondary">{{ t('dialogs.screenshot.showTitle') }}</span>
          </label>
          <button
            @click="$emit('close')"
            :aria-label="t('common.close')"
            class="text-text-secondary hover:text-text-primary transition-colors"
          >
            <X :size="20" class="inline-block" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- キーボードレイアウト -->
      <div class="bg-background p-6 overflow-auto">
        <template v-if="editorStore.layoutOptionPreview && editorStore.layoutOptionPreviewMode === 'compare'">
          <LayoutOptionsPreview :interactive="false" class="w-[85vw]" />
          <div v-if="showTitle" class="text-center text-text-primary mt-4">
            <p v-if="store.layout.name" class="text-base font-semibold">{{ store.layout.name }}</p>
            <p v-if="store.layout.metadata?.author" class="text-sm text-text-secondary">by {{ store.layout.metadata.author }}</p>
          </div>
        </template>
        <svg
          v-else
          :width="svgWidth"
          :height="svgHeight"
          :viewBox="`0 0 ${svgWidth} ${svgHeight}`"
          class="block"
        >
          <!-- 背景 -->
          <rect
            x="0"
            y="0"
            :width="svgWidth"
            :height="svgHeight"
            fill="#111827"
          />

          <!-- コンテンツグループ（パディング分オフセット） -->
          <g :transform="`translate(${paddingPixels}, ${paddingPixels})`">
            <!-- キーの描画 -->
            <g v-for="key in editorStore.visibleKeys" :key="key.id">
              <KeyComponent :key-data="key" :is-selected="false" />
            </g>
          </g>

          <!-- タイトル表示 -->
          <g v-if="showTitle && (store.layout.name || store.layout.metadata?.author)">
            <text
              v-if="store.layout.name"
              :x="svgWidth / 2"
              :y="keyboardBottomY + 32"
              text-anchor="middle"
              fill="#e5e7eb"
              font-size="18"
              font-weight="600"
            >
              {{ store.layout.name }}
            </text>
            <text
              v-if="store.layout.metadata?.author"
              :x="svgWidth / 2"
              :y="keyboardBottomY + (store.layout.name ? 54 : 32)"
              text-anchor="middle"
              fill="#9ca3af"
              font-size="14"
            >
              by {{ store.layout.metadata.author }}
            </text>
          </g>
        </svg>
      </div>

      <!-- フッター -->
      <div class="rounded-b-lg bg-layer-02 px-4 py-3 text-center text-sm text-text-secondary">
        {{ t('dialogs.screenshot.hint') }}
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { X } from 'lucide-vue-next'
import { computed, ref } from 'vue'
import { useI18n } from 'vue-i18n'
import { useKeyboardStore } from '../stores/keyboard'
import { useEditorStore } from '../stores/editor'
import KeyComponent from './KeyComponent.vue'
import LayoutOptionsPreview from './LayoutOptionsPreview.vue'

const { t } = useI18n()

interface Props {
  isOpen: boolean
}

defineProps<Props>()
defineEmits<{
  close: []
}>()

const store = useKeyboardStore()
const editorStore = useEditorStore()
const showTitle = ref(false)

const keyUnit = 54
const padding = 0.5 // パディング（u単位）
const titleAreaHeight = 70 // タイトル表示エリアの高さ（px）

// SVGサイズを計算
const contentWidth = computed(() => {
  if (editorStore.visibleKeys.length === 0) return 10
  return Math.max(...editorStore.visibleKeys.map(k => k.x + k.width))
})

const contentHeight = computed(() => {
  if (editorStore.visibleKeys.length === 0) return 6
  return Math.max(...editorStore.visibleKeys.map(k => k.y + k.height))
})

const keyboardBottomY = computed(() => (contentHeight.value + padding) * keyUnit)

const svgWidth = computed(() => (contentWidth.value + padding * 2) * keyUnit)
const svgHeight = computed(() => {
  const baseHeight = (contentHeight.value + padding * 2) * keyUnit
  if (showTitle.value && (store.layout.name || store.layout.metadata?.author)) {
    return baseHeight + titleAreaHeight
  }
  return baseHeight
})
const paddingPixels = computed(() => padding * keyUnit)
</script>
