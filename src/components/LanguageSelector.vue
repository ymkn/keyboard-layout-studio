<template>
  <select
    :value="currentLocale"
    @change="handleChange"
    class="shell-select"
  >
    <option v-for="locale in availableLocales" :key="locale" :value="locale">
      {{ getLocaleLabel(locale) }}
    </option>
  </select>
</template>

<script setup lang="ts">
import { useLocale } from '../composables/useLocale'
import type { SupportedLocale } from '../i18n'

const { currentLocale, availableLocales, setLocale } = useLocale()

function getLocaleLabel(locale: SupportedLocale): string {
  const labels: Record<SupportedLocale, string> = {
    ja: '🇯🇵 日本語',
    en: '🇺🇸 English',
  }
  return labels[locale]
}

function handleChange(event: Event) {
  const target = event.target as HTMLSelectElement
  setLocale(target.value as SupportedLocale)
}
</script>
