<template>
  <Teleport to="body">
    <div
      v-if="modelValue"
      class="fixed inset-0 bg-overlay flex items-center justify-center z-50"
      @click.self="close"
    >
      <div class="rounded-lg bg-layer-02 w-full max-w-4xl max-h-[80vh] flex flex-col">
        <!-- ヘッダー -->
        <div class="px-6 py-4 border-b border-border-subtle-02 flex items-center justify-between">
          <h2 class="text-xl font-bold text-text-primary">{{ t('dialogs.keycodePicker.title') }}</h2>
          <button
            @click="close"
            :aria-label="t('common.close')"
            class="text-text-secondary hover:text-text-primary transition-colors"
          >
            <X :size="20" aria-hidden="true" />
          </button>
        </div>

        <!-- 検索バー -->
        <div class="px-6 py-3 border-b border-border-subtle-02">
          <input
            v-model="searchQuery"
            type="text"
            :placeholder="t('dialogs.keycodePicker.searchPlaceholder')"
            class="w-full px-4 py-2 control"
          />
        </div>

        <!-- タブ -->
        <div class="px-6 pt-4 border-b border-border-subtle-02">
          <div class="flex gap-2 overflow-x-auto">
            <button
              v-for="category in keycodeCategories"
              :key="category.name"
              @click="activeTab = category.name"
              :class="[
                'px-4 py-2 rounded-none transition-colors whitespace-nowrap',
                activeTab === category.name
                  ? 'border-b-2 border-border-interactive text-text-primary font-semibold'
                  : 'bg-layer-03 text-text-secondary hover:bg-layer-accent-02'
              ]"
            >
              {{ category.label }}
            </button>
          </div>
        </div>

        <!-- キーコード一覧 -->
        <div class="flex-1 overflow-auto p-6">
          <div
            v-if="filteredKeycodes.length === 0"
            class="text-center text-text-secondary py-8"
          >
            {{ t('dialogs.keycodePicker.noResults') }}
          </div>
          <div v-else class="grid grid-cols-4 gap-2">
            <button
              v-for="keycode in filteredKeycodes"
              :key="keycode.code"
              @click="selectKeycode(keycode.code)"
              class="px-4 py-3 bg-layer-03 hover:bg-highlight text-text-primary transition-colors text-left"
              :title="keycode.description"
            >
              <div class="font-semibold">{{ getKeycodeLabel(keycode.code, store.keyboardLayout) }}</div>
              <div class="text-xs text-text-secondary truncate">{{ keycode.code }}</div>
            </button>
          </div>
        </div>

        <!-- フッター -->
        <div class="px-6 py-4 border-t border-border-subtle-02 flex justify-between items-center">
          <div class="text-sm text-text-secondary">
            {{ t('dialogs.keycodePicker.keycodeCount', { count: filteredKeycodes.length }) }}
          </div>
          <div class="flex gap-2">
            <button
              @click="selectKeycode('')"
              class="px-4 py-2 btn-tertiary transition-colors"
            >
              {{ t('common.clear') }}
            </button>
            <button
              @click="close"
              class="px-4 py-2 btn-primary transition-colors"
            >
              {{ t('common.close') }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<script setup lang="ts">
import { X } from 'lucide-vue-next'
import { ref, computed } from 'vue'
import { useI18n } from 'vue-i18n'
import { keycodeCategories, searchKeycodes } from '../data/keycodes'
import { getKeycodeLabel } from '../data/keycode-labels'
import { useKeyboardStore } from '../stores/keyboard'

const { t } = useI18n()

interface Props {
  modelValue: boolean
}

interface Emits {
  (e: 'update:modelValue', value: boolean): void
  (e: 'select', keycode: string): void
}

defineProps<Props>()
const emit = defineEmits<Emits>()

const store = useKeyboardStore()
const activeTab = ref(keycodeCategories[0].name)
const searchQuery = ref('')

const currentCategory = computed(() => {
  return keycodeCategories.find(c => c.name === activeTab.value) || keycodeCategories[0]
})

const filteredKeycodes = computed(() => {
  const query = searchQuery.value.trim()

  if (!query) {
    return currentCategory.value.keycodes
  }

  return searchKeycodes(query)
})

function selectKeycode(code: string) {
  emit('select', code)
  close()
}

function close() {
  emit('update:modelValue', false)
  searchQuery.value = ''
}
</script>
