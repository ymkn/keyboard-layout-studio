<template>
  <div class="keyboard-canvas-container h-full flex flex-col">
    <div class="flex flex-wrap gap-2 items-center bg-layer-01 px-4 py-3 border-b border-border-subtle-01 [&_button]:whitespace-nowrap">
      <template v-if="!editorStore.layoutOptionPreview">
      <button
        @click="store.addKey()"
        :disabled="editorStore.layoutOptionPreview"
        class="px-2 py-2 btn-primary transition-colors text-sm disabled:opacity-40"
      >
        <Plus :size="20" class="inline-block" aria-hidden="true" /> {{ t('common.addKey') }}
      </button>
      <button
        @click="store.copySelectedKeys()"
        :disabled="store.selectedKeyIds.length === 0"
        :class="[
          'px-2 py-2 transition-colors text-sm',
          store.selectedKeyIds.length > 0
            ? 'btn-tertiary'
            : 'bg-layer-01 text-text-disabled cursor-not-allowed'
        ]"
        title="Ctrl+C"
      >
        <Copy :size="20" class="inline-block" aria-hidden="true" /> {{ t('common.copy') }}
      </button>
      <button
        @click="store.pasteKeys()"
        :disabled="store.copiedKeys.length === 0"
        :class="[
          'px-2 py-2 transition-colors text-sm',
          store.copiedKeys.length > 0
            ? 'btn-tertiary'
            : 'bg-layer-01 text-text-disabled cursor-not-allowed'
        ]"
        title="Ctrl+V"
      >
        <ClipboardPaste :size="20" class="inline-block" aria-hidden="true" /> {{ t('common.paste') }}
      </button>
      <button
        @click="store.deleteSelectedKeys()"
        :disabled="store.selectedKeyIds.length === 0"
        :class="[
          'px-2 py-2 transition-colors text-sm',
          store.selectedKeyIds.length > 0
            ? 'btn-danger'
            : 'bg-layer-01 text-text-disabled cursor-not-allowed'
        ]"
        title="Delete"
      >
        <Trash2 :size="20" class="inline-block" aria-hidden="true" /> {{ t('common.delete') }}
      </button>

      <div class="border-l border-border-subtle-01 h-8 mx-2"></div>

      <button
        @click="store.undo()"
        :disabled="!store.canUndo || editorStore.layoutOptionPreview"
        :class="[
          'px-2 py-2 transition-colors text-sm',
          store.canUndo
            ? 'btn-tertiary'
            : 'bg-layer-01 text-text-disabled cursor-not-allowed'
        ]"
        title="Ctrl+Z"
      >
        <Undo2 :size="20" class="inline-block" aria-hidden="true" /> {{ t('common.undo') }}
      </button>
      <button
        @click="store.redo()"
        :disabled="!store.canRedo || editorStore.layoutOptionPreview"
        :class="[
          'px-2 py-2 transition-colors text-sm',
          store.canRedo
            ? 'btn-tertiary'
            : 'bg-layer-01 text-text-disabled cursor-not-allowed'
        ]"
        title="Ctrl+Y"
      >
        <Redo2 :size="20" class="inline-block" aria-hidden="true" /> {{ t('common.redo') }}
      </button>

      </template>
      <div class="flex-1"></div>

      <!-- 撮影モードボタン -->
      <button
        @click="showScreenshotDialog = true"
        class="px-2 py-2 btn-tertiary transition-colors text-sm"
        :title="t('canvas.screenshotMode')"
      >
        <Camera :size="20" class="inline-block" aria-hidden="true" />
      </button>

      <!-- 表示モード切り替え -->
      <div class="flex gap-1 rounded-md bg-layer-02 p-1">
        <button
          @click="store.toggleDisplayMode()"
          :class="[
            'px-3 py-1 text-sm transition-colors',
            store.displayMode === 'legend'
              ? 'btn-primary'
              : 'bg-transparent text-text-secondary hover:text-text-primary'
          ]"
        >
          {{ t('canvas.legend') }}
        </button>
        <button
          @click="store.toggleDisplayMode()"
          :class="[
            'px-3 py-1 text-sm transition-colors',
            store.displayMode === 'matrix'
              ? 'btn-primary'
              : 'bg-transparent text-text-secondary hover:text-text-primary'
          ]"
        >
          {{ t('canvas.matrixKeycode') }}
        </button>
      </div>
    </div>

    <!-- レイヤー選択行 -->
    <div class="flex gap-2 items-center bg-background px-4 py-3">
      <span class="text-sm text-text-secondary">{{ t('canvas.layer') }}</span>

      <!-- レイヤーボタン（0, 1, 2, ...） -->
      <div class="flex gap-1">
        <button
          v-for="layer in store.layout.layerCount"
          :key="layer - 1"
          @click="store.setCurrentLayer(layer - 1)"
          :class="[
            'px-3 py-1 text-sm transition-colors',
            store.currentLayer === layer - 1
              ? 'btn-primary'
              : 'bg-layer-02 text-text-secondary hover:bg-layer-accent-02'
          ]"
        >
          {{ layer - 1 }}
        </button>
      </div>

      <template v-if="!editorStore.layoutOptionPreview">
      <div class="border-l border-border-subtle-01 h-8 mx-2"></div>

      <!-- レイヤー数調整ボタン -->
      <button
        @click="handleDecrementLayer"
        :disabled="store.layout.layerCount <= 1 || editorStore.layoutOptionPreview"
        :class="[
          'px-3 py-1 text-sm font-semibold transition-colors',
          store.layout.layerCount > 1
            ? 'btn-danger'
            : 'bg-layer-01 text-text-disabled cursor-not-allowed'
        ]"
        :title="t('canvas.deleteLayer')"
      >
        -
      </button>
      <button
        @click="store.incrementLayerCount()"
        :disabled="store.layout.layerCount >= 16 || editorStore.layoutOptionPreview"
        :class="[
          'px-3 py-1 text-sm font-semibold transition-colors',
          store.layout.layerCount < 16
            ? 'btn-primary'
            : 'bg-layer-01 text-text-disabled cursor-not-allowed'
        ]"
        :title="t('canvas.addLayer')"
      >
        +
      </button>
      </template>
    </div>

    <LayoutOptionsPreview
      v-if="editorStore.layoutOptionPreview && editorStore.layoutOptionPreviewMode === 'compare'"
      class="flex-1 min-h-0 overflow-auto"
    />
    <div
      v-else
      ref="containerRef"
      class="flex-1 bg-background overflow-auto p-4 border border-border-subtle-01 rounded-md m-4"
      tabindex="0"
    >
      <svg
        :style="{
          minWidth: svgWidth + 'px',
          minHeight: svgHeight + 'px',
          width: '100%',
          height: '100%'
        }"
        class="keyboard-svg"
        @click="handleCanvasClick"
        @mousedown="handleMouseDown"
        @mousemove="handleMouseMove"
        @mouseup="handleMouseUp"
      >
        <!-- コンテンツグループ（マージン分オフセット） -->
        <g :transform="`translate(${marginPixels}, ${marginPixels})`">
          <!-- グリッド線（0.25u単位） -->
          <g class="grid" opacity="0.2">
            <line
              v-for="i in Math.ceil((gridWidth - margin * 2) / gridSize)"
              :key="`v-${i}`"
              :x1="i * gridSize * keyUnit"
              :y1="0"
              :x2="i * gridSize * keyUnit"
              :y2="(gridHeight - margin * 2) * keyUnit"
              stroke="var(--border-strong-01)"
              stroke-width="0.5"
            />
            <line
              v-for="i in Math.ceil((gridHeight - margin * 2) / gridSize)"
              :key="`h-${i}`"
              :x1="0"
              :y1="i * gridSize * keyUnit"
              :x2="(gridWidth - margin * 2) * keyUnit"
              :y2="i * gridSize * keyUnit"
              stroke="var(--border-strong-01)"
              stroke-width="0.5"
            />
          </g>

          <!-- キーの描画 -->
          <g
            v-for="key in editorStore.renderedKeys"
            :key="key.id"
            :data-key-id="key.id"
            :data-editable="editorStore.editableKeyIds.has(key.id)"
            :opacity="editorStore.layoutOptionPreview || editorStore.editableKeyIds.has(key.id) ? 1 : key.layoutOption ? 0.25 : 0.65"
            :pointer-events="editorStore.editableKeyIds.has(key.id) ? 'auto' : 'none'"
            @mousedown="handleKeyMouseDown($event, key.id)"
            @click.stop="handleKeyClick"
            class="cursor-pointer"
          >
            <KeyComponent :key-data="key" :is-selected="store.selectedKeyIds.includes(key.id)" />
          </g>

          <!-- 共通の回転中心（キー選択・撮影画像には干渉しない） -->
          <g
            :transform="`translate(${layoutStore.rotationCenter.x * keyUnit}, ${layoutStore.rotationCenter.y * keyUnit})`"
            stroke="var(--support-warning)"
            fill="none"
            pointer-events="none"
            aria-hidden="true"
          >
            <circle :r="rotationCenterMarkerSize / 2" />
            <path :d="`M ${-rotationCenterMarkerSize} 0 H ${rotationCenterMarkerSize} M 0 ${-rotationCenterMarkerSize} V ${rotationCenterMarkerSize}`" />
          </g>
        </g>

        <!-- ドラッグ選択の矩形（マージン分オフセット） -->
        <rect
          v-if="selectionRect"
          :x="selectionRect.x + marginPixels"
          :y="selectionRect.y + marginPixels"
          :width="selectionRect.width"
          :height="selectionRect.height"
          fill="var(--interactive)" fill-opacity="0.2"
          stroke="var(--interactive)"
          stroke-width="2"
          pointer-events="none"
        />
      </svg>
    </div>

    <!-- 撮影モードダイアログ -->
    <ScreenshotDialog
      :is-open="showScreenshotDialog"
      @close="showScreenshotDialog = false"
    />
  </div>
</template>

<script setup lang="ts">
import { Camera, ClipboardPaste, Copy, Plus, Redo2, Trash2, Undo2 } from 'lucide-vue-next'
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'
import { useKeyboardStore } from '../stores/keyboard'
import { useLayoutStore } from '../stores/layout'
import { useEditorStore } from '../stores/editor'
import { RENDERING } from '../constants/rendering'
import { useDragSelection } from '../composables/useDragSelection'
import { beginKeyPress, resolveKeyPress, type KeyPressSession } from '../utils/mouse-selection'
import KeyComponent from './KeyComponent.vue'
import ScreenshotDialog from './ScreenshotDialog.vue'
import LayoutOptionsPreview from './LayoutOptionsPreview.vue'

const { t } = useI18n()
const store = useKeyboardStore()
const layoutStore = useLayoutStore()
const editorStore = useEditorStore()

const containerRef = ref<HTMLElement | null>(null)
const showScreenshotDialog = ref(false)

// 定数
const keyUnit = RENDERING.KEY_UNIT
const gridSize = RENDERING.GRID_SIZE
const margin = RENDERING.GRID_SIZE
const rotationCenterMarkerSize = RENDERING.ROTATION_CENTER_MARKER_SIZE

// ドラッグ選択機能
const {
  selectionRect,
  justFinishedDrag,
  handleMouseDown: onDragStart,
  handleMouseMove: onDragMove,
  handleMouseUp: onDragEnd
} = useDragSelection()

// SVGのサイズを計算（マージンを含む）
const gridWidth = computed(() => {
  const maxX = Math.max(...store.keys.map(k => k.x + k.width), layoutStore.rotationCenter.x, 10)
  return maxX + margin * 2 // 左右のマージン
})

const gridHeight = computed(() => {
  const maxY = Math.max(...store.keys.map(k => k.y + k.height), layoutStore.rotationCenter.y, 6)
  return maxY + margin * 2 // 上下のマージン
})

const svgWidth = computed(() => gridWidth.value * keyUnit)
const svgHeight = computed(() => gridHeight.value * keyUnit)

// マージンのピクセル値
const marginPixels = computed(() => margin * keyUnit)

// キーのマウスダウンで開始した選択セッション（マウスアップで確定する）
const pendingKeyPress = ref<KeyPressSession | null>(null)

// キーのマウスダウン（選択はこの時点で即時に行う）
// 伝播は止めない。SVG側のマウスダウンで矩形選択の追跡も開始し、
// 閾値を超えてドラッグした場合はそちらの結果で置き換える。
function handleKeyMouseDown(event: MouseEvent, keyId: string) {
  if (!editorStore.editableKeyIds.has(keyId)) return
  if (event.button !== 0) {
    pendingKeyPress.value = null
    return
  }

  const session = beginKeyPress(store.selectedKeyIds, keyId, event.shiftKey)
  pendingKeyPress.value = session

  // 暫定選択を即時適用する（マウスを離す前のカーソルキー入力に効かせるため）
  if (session.immediateSelectedIds) {
    store.selectMultipleKeys(session.immediateSelectedIds)
  }
}

// キーのクリックは伝播を止める専用（選択はマウスダウン/アップ側で完結する。
// ここで選択すると二重にトグルされるため何もしない）
function handleKeyClick() {
  // キャンバスのクリック（選択解除）に伝播させない
}

// キャンバスクリック（選択解除）
function handleCanvasClick(_event: MouseEvent) {
  // ドラッグ直後のclickイベントはスキップ
  if (justFinishedDrag.value) {
    justFinishedDrag.value = false
    return
  }

  // 通常のクリックの場合は選択解除
  store.clearSelection()
}

// ドラッグ選択開始（左ボタンのみ）
function handleMouseDown(event: MouseEvent) {
  if (event.button !== 0 || editorStore.layoutOptionPreview) return
  onDragStart(event, marginPixels.value)
}

// ドラッグ中
function handleMouseMove(event: MouseEvent) {
  onDragMove(event, marginPixels.value)
}

// ドラッグ終了（キーのマウスダウンで始めた選択もここで確定する）
function handleMouseUp(_event: MouseEvent) {
  // キーの境界情報を渡す
  const keyBounds = editorStore.editableKeys.map(key => ({
    id: key.id,
    x: key.x,
    y: key.y,
    width: key.width,
    height: key.height
  }))

  const { selectedIds, dragged } = onDragEnd(keyBounds)
  const session = pendingKeyPress.value
  pendingKeyPress.value = null

  if (session) {
    // キー上で始めた操作はセッションの解決結果に従う
    const resolution = resolveKeyPress(session, dragged, selectedIds)
    switch (resolution.type) {
      case 'marquee':
        store.selectMultipleKeys(resolution.selectedIds)
        break
      case 'toggle':
        store.toggleKeySelection(resolution.keyId)
        break
      case 'collapse':
        store.selectKey(resolution.keyId)
        break
      case 'keep':
        break
    }
    return
  }

  // キャンバス上で始めたドラッグは矩形選択の結果をそのまま適用する
  if (dragged) {
    store.selectMultipleKeys(selectedIds)
  }
}

// レイヤー削除の確認ダイアログ
function handleDecrementLayer() {
  if (store.layout.layerCount <= 1) return

  store.decrementLayerCount(store.currentLayer)
}

</script>

<style scoped>
.keyboard-canvas-container {
  @apply w-full h-full;
}

.keyboard-svg {
  @apply select-none;
}
</style>
