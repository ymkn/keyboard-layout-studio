<template>
  <div
    v-if="show"
    class="fixed inset-0 flex items-center justify-center bg-overlay z-[60]"
    @click.self="onCancel"
  >
    <div class="rounded-lg bg-layer-02 p-6 max-w-md w-full mx-4">
      <h2 class="text-xl font-bold text-text-primary mb-4">
        <Github :size="16" class="inline-block mr-2" aria-hidden="true" />{{ t('dialogs.githubLogin.title') }}
      </h2>

      <p class="text-text-secondary mb-6">
        {{ t('dialogs.githubLogin.description') }}
      </p>

      <!-- OAuth Login Button -->
      <div class="mb-4">
        <button
          @click="onOAuthLogin"
          :disabled="loading"
          class="w-full px-4 py-3 btn-primary transition-colors font-semibold flex items-center justify-center disabled:opacity-50 disabled:cursor-not-allowed"
        >
          <LoaderCircle v-if="loading" :size="16" class="inline-block animate-spin mr-2" aria-hidden="true" />
          <Github v-else :size="16" class="inline-block mr-2" aria-hidden="true" />
          {{ loading ? t('dialogs.githubLogin.authenticating') : t('dialogs.githubLogin.loginButton') }}
        </button>
      </div>

      <!-- OAuth Error -->
      <div v-if="error" class="mb-4 p-3 rounded-md bg-layer-03 border border-support-error text-text-error text-sm">
        <CircleAlert :size="16" class="inline-block mr-2" aria-hidden="true" />{{ error }}
      </div>

      <!-- Note -->
      <p class="text-text-helper text-xs mb-4">
        <Lock :size="16" class="inline-block mr-1" aria-hidden="true" />
        {{ t('dialogs.githubLogin.oauthNote') }}
      </p>

      <!-- Actions -->
      <div class="flex justify-end">
        <button
          @click="onCancel"
          class="px-4 py-2 btn-tertiary transition-colors"
          :disabled="loading"
        >
          {{ t('common.cancel') }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { CircleAlert, Github, LoaderCircle, Lock } from 'lucide-vue-next'
import { ref } from 'vue'
import { useI18n } from 'vue-i18n'
import { startOAuthFlow, isGitHubIntegrationConfigured } from '../services/github'

const { t } = useI18n()

defineProps<{
  show: boolean
}>()

const emit = defineEmits<{
  cancel: []
}>()

const loading = ref(false)
const error = ref<string | null>(null)

async function onOAuthLogin() {
  if (!isGitHubIntegrationConfigured()) {
    error.value = t('github.notConfigured')
    return
  }
  const clientId = import.meta.env.VITE_GITHUB_CLIENT_ID

  // GitHub Pagesはルート以外のパスを処理できないため、ベースパスにリダイレクト
  const basePath = window.location.pathname.replace(/\/$/, '')
  const redirectUri = `${window.location.origin}${basePath}/`

  try {
    loading.value = true
    const authUrl = await startOAuthFlow(clientId, redirectUri)
    window.location.href = authUrl
  } catch (err) {
    error.value = err instanceof Error ? err.message : t('dialogs.githubLogin.oauthError')
    setTimeout(() => error.value = null, 5000)
  } finally {
    loading.value = false
  }
}

function onCancel() {
  error.value = null
  emit('cancel')
}
</script>
