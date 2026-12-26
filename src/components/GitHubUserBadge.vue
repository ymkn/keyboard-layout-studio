<template>
  <div class="flex items-center gap-2">
    <img
      v-if="auth.avatarUrl"
      :src="auth.avatarUrl"
      :alt="auth.username"
      class="w-6 h-6 rounded-full"
    />
    <span class="text-sm">{{ auth.username }}</span>
    <button
      @click="$emit('logout')"
      class="opacity-80 hover:opacity-100 transition-colors"
      title="ログアウト"
    >
      <LogOut :size="16" class="inline-block" aria-hidden="true" />
    </button>
  </div>
</template>

<script setup lang="ts">
import { LogOut } from 'lucide-vue-next'
import type { GitHubAuth } from '../types/github'

defineProps<{
  auth: GitHubAuth
}>()

defineEmits<{
  logout: []
}>()
</script>
