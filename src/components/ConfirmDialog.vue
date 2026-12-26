<template>
  <div
    v-if="show"
    class="fixed inset-0 flex items-center justify-center bg-overlay z-[60]"
    @click.self="onCancel"
  >
    <div class="rounded-lg bg-layer-02 p-6 max-w-md w-full mx-4">
      <h2 class="text-xl font-bold text-text-primary mb-4">{{ title }}</h2>
      <p class="text-text-secondary mb-6">{{ message }}</p>
      <div class="flex gap-3 justify-end">
        <button
          @click="onCancel"
          class="px-4 py-2 btn-tertiary transition-colors"
        >
          {{ t('common.cancel') }}
        </button>
        <button
          @click="onConfirm"
          class="px-4 py-2 transition-colors"
          :class="danger ? 'btn-danger' : 'btn-primary'"
        >
          {{ confirmText }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

defineProps<{
  show: boolean
  title: string
  message: string
  confirmText?: string
  danger?: boolean
}>()

const emit = defineEmits<{
  confirm: []
  cancel: []
}>()

function onConfirm() {
  emit('confirm')
}

function onCancel() {
  emit('cancel')
}
</script>
