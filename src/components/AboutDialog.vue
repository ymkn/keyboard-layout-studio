<template>
  <div
    v-if="show"
    class="fixed inset-0 bg-overlay flex items-center justify-center z-50"
    @click.self="$emit('cancel')"
  >
    <div class="rounded-lg bg-layer-02 p-6 max-w-md w-full mx-4 border border-border-subtle-02">
      <div class="flex flex-col items-center gap-4">
        <!-- ロゴ -->
        <img src="/kls-logo.png" alt="Keyboard Layout Studio" class="h-24 max-w-full object-contain bg-dark-surface" />

        <!-- バージョン -->
        <div class="text-text-secondary">
          <span class="text-sm">{{ t('dialogs.about.version') }}</span>
          <span class="ml-2 font-mono">{{ version }}</span>
        </div>

        <!-- GitHubリンク -->
        <a
          href="https://github.com/ymkn/keyboard-layout-studio/"
          target="_blank"
          rel="noopener noreferrer"
          class="text-link-primary hover:text-link-primary-hover underline text-sm"
        >
          <Github :size="16" class="inline-block" aria-hidden="true" /> GitHub
        </a>
      </div>

      <!-- 閉じるボタン -->
      <div class="mt-6 flex justify-end">
        <button
          @click="$emit('cancel')"
          class="px-4 py-2 btn-tertiary transition-colors"
        >
          {{ t('common.close') }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { Github } from 'lucide-vue-next'
import { useI18n } from 'vue-i18n'

const { t } = useI18n()

interface Props {
  show: boolean
  version: string
}

defineProps<Props>()
defineEmits<{
  cancel: []
}>()
</script>
