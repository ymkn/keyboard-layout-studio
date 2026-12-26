<template>
  <div class="h-screen flex flex-col bg-background">
    <header class="h-12 shrink-0 bg-background text-text-primary border-b border-border-subtle-00 px-4 flex items-center justify-between gap-4 overflow-x-auto whitespace-nowrap">
      <div class="flex shrink-0 items-center gap-3">
        <img :src="logoSrc" alt="Keyboard Layout Studio" class="h-8 object-contain" />
        <button
          @click="showAboutDialog = true"
          class="text-xs text-text-secondary hover:text-text-primary transition-colors cursor-pointer"
        >
          v{{ appVersion }}
        </button>
      </div>

      <!-- 右側ボタングループ -->
      <div class="flex items-center gap-4">
        <button type="button" class="p-2 text-icon-primary hover:bg-layer-01" :aria-label="themeLabel" :title="themeLabel" @click="toggleTheme">
          <Sun v-if="theme === 'g100'" :size="20" aria-hidden="true" />
          <Moon v-else :size="20" aria-hidden="true" />
        </button>
        <!-- 言語切り替え -->
        <LanguageSelector />

        <!-- キーボードレイアウト設定 -->
        <div class="flex items-center gap-2">
          <label for="keyboard-layout" class="text-xs">{{ t('header.layoutType') }}</label>
          <select
            id="keyboard-layout"
            :value="store.keyboardLayout"
            @change="handleLayoutChange($event)"
            class="shell-select"
          >
            <option value="ANSI">ANSI</option>
            <option value="JIS">JIS</option>
          </select>
        </div>

        <button
          @click="showNewLayoutDialog = true"
          class="shell-ghost"
        >
          <FilePlus2 :size="20" class="inline-block" aria-hidden="true" /> {{ t('common.newLayout') }}
        </button>
        <button
          @click="handleOpenLayout"
          class="shell-ghost"
        >
          <FolderOpen :size="20" class="inline-block" aria-hidden="true" /> {{ t('common.open') }}
        </button>
        <!-- 保存ボタン + 保存先トグル -->
        <div class="flex items-center">
          <button
            @click="handleSaveLayout"
            class="px-4 h-8 rounded-r-none bg-background-brand text-text-on-color font-semibold hover:brightness-90"
          >
            <Save :size="20" class="inline-block" aria-hidden="true" /> {{ t('common.save') }}
          </button>
          <div class="flex">
            <button
              @click="store.setSaveDestination('local')"
              :class="[
                'px-3 h-8 rounded-none transition-colors',
                store.saveDestination === 'local'
                  ? 'bg-layer-accent-01 text-icon-primary border-b-2 border-current'
                  : 'shell-ghost'
              ]"
              :title="t('header.saveToLocal')"
            >
              <HardDrive :size="20" class="inline-block" aria-hidden="true" />
            </button>
            <button
              @click="store.isLoggedIn ? store.setSaveDestination('gist') : (showGitHubLoginDialog = true)"
              :class="[
                'px-3 h-8 rounded-l-none transition-colors',
                store.saveDestination === 'gist'
                  ? 'bg-layer-accent-01 text-icon-primary border-b-2 border-current'
                  : 'shell-ghost',
                !store.isLoggedIn && 'text-icon-secondary'
              ]"
              :title="store.isLoggedIn ? t('header.saveToGist') : t('header.pleaseLoginGitHub')"
            >
              <Github :size="20" class="inline-block" aria-hidden="true" />
            </button>
          </div>
        </div>

        <!-- GitHub関連 -->
        <div class="border-l border-border-strong-01 pl-4">
          <GitHubUserBadge
            v-if="store.isLoggedIn && store.githubAuth"
            :auth="store.githubAuth"
            @logout="handleGitHubLogout"
          />
          <button
            v-else
            @click="showGitHubLoginDialog = true"
            class="shell-ghost"
          >
            <Github :size="20" class="inline-block" aria-hidden="true" /> {{ t('header.loginWithGitHub') }}
          </button>
        </div>
      </div>
    </header>

    <div class="flex flex-1 overflow-hidden">
      <!-- メインエリア（タブ切り替え） -->
      <main class="flex-1 flex flex-col overflow-hidden bg-background">
        <!-- タブヘッダー -->
        <div class="flex px-4 bg-background border-b border-border-subtle-00">
          <button
            @click="activeTab = 'layout'"
            :class="[
              'px-4 py-2 rounded-none border-b-2 transition-colors',
              activeTab === 'layout'
                ? 'border-border-interactive text-text-primary font-semibold'
                : 'border-transparent text-text-secondary hover:bg-layer-01'
            ]"
          >
            {{ t('tabs.layout') }}
          </button>
          <button
            @click="switchToJsonTab"
            :class="[
              'px-4 py-2 rounded-none border-b-2 transition-colors',
              activeTab === 'json'
                ? 'border-border-interactive text-text-primary font-semibold'
                : 'border-transparent text-text-secondary hover:bg-layer-01'
            ]"
          >
            {{ t('tabs.json') }}
          </button>
        </div>

        <!-- タブコンテンツ -->
        <div class="flex-1 overflow-hidden">
          <!-- レイアウトタブ -->
          <div v-show="activeTab === 'layout'" class="h-full flex overflow-x-auto" @keydown="handleLayoutKeyDown">
            <!-- キャンバスエリア -->
            <div class="flex-1 min-w-full md:min-w-0 overflow-auto">
              <KeyboardCanvas />
            </div>
            <EditorSidebar />
          </div>

          <!-- JSONタブ -->
          <div v-show="activeTab === 'json'" class="h-full">
            <JsonEditor @switch-to-layout="handleJsonError" />
          </div>
        </div>
      </main>
    </div>

    <!-- 新規作成確認ダイアログ -->
    <ConfirmDialog
      :show="showNewLayoutDialog"
      :title="t('dialogs.newLayout.title')"
      :message="t('dialogs.newLayout.message')"
      :confirm-text="t('dialogs.newLayout.confirm')"
      @confirm="handleNewLayout"
      @cancel="showNewLayoutDialog = false"
    />

    <!-- レイアウト一覧ダイアログ -->
    <SavedListDialog
      :show="showLayoutListDialog"
      :items="layoutList"
      :loading="layoutListLoading"
      :error="layoutListError"
      :is-logged-in="store.isLoggedIn"
      @select="handleLayoutSelect"
      @select-preset="handlePresetSelect"
      @delete="handleDeleteRequest"
      @cancel="showLayoutListDialog = false"
      @login="showLayoutListDialog = false; showGitHubLoginDialog = true"
    />

    <!-- 削除確認ダイアログ -->
    <ConfirmDialog
      :show="showDeleteConfirmDialog"
      danger
      :title="t('dialogs.deleteLayout.title')"
      :message="t('dialogs.deleteLayout.message', { name: layoutToDelete?.filename })"
      :confirm-text="t('dialogs.deleteLayout.confirm')"
      @confirm="handleDeleteConfirm"
      @cancel="showDeleteConfirmDialog = false"
    />

    <!-- 開く確認ダイアログ -->
    <ConfirmDialog
      :show="showOpenConfirmDialog"
      :title="t('dialogs.openConfirm.title')"
      :message="t('dialogs.openConfirm.message')"
      :confirm-text="t('dialogs.openConfirm.confirm')"
      @confirm="handleOpenConfirm"
      @cancel="showOpenConfirmDialog = false"
    />

    <!-- バージョン情報ダイアログ -->
    <AboutDialog
      :show="showAboutDialog"
      :logo-src="logoSrc"
      :version="appVersion"
      @cancel="showAboutDialog = false"
    />

    <!-- GitHubログインダイアログ -->
    <GitHubLoginDialog
      :show="showGitHubLoginDialog"
      @cancel="showGitHubLoginDialog = false"
    />

    <!-- トースト通知 -->
    <div
      v-if="toast.isVisible.value"
      :class="[
        'fixed rounded-lg top-20 right-4 bg-dark-surface text-text-on-color border-l-4 px-6 py-3 z-50',
        toast.type.value === 'success' ? 'border-support-success' : 'border-support-error'
      ]"
    >
      {{ toast.message.value }}
    </div>
  </div>
</template>

<script setup lang="ts">
import { FilePlus2, FolderOpen, Github, HardDrive, Moon, Save, Sun } from 'lucide-vue-next'
import { computed, ref, onMounted } from 'vue'
import { useI18n } from 'vue-i18n'
import KeyboardCanvas from './components/KeyboardCanvas.vue'
import EditorSidebar from './components/EditorSidebar.vue'
import JsonEditor from './components/JsonEditor.vue'
import ConfirmDialog from './components/ConfirmDialog.vue'
import SavedListDialog from './components/SavedListDialog.vue'
import AboutDialog from './components/AboutDialog.vue'
import GitHubLoginDialog from './components/GitHubLoginDialog.vue'
import GitHubUserBadge from './components/GitHubUserBadge.vue'
import LanguageSelector from './components/LanguageSelector.vue'
import { useKeyboardStore } from './stores/keyboard'
import { useEditorStore } from './stores/editor'
import { useToast } from './composables/useToast'
import { useKeyboardShortcuts } from './composables/useKeyboardShortcuts'
import { GitHubService, filterKLSGists, getGitHubErrorMessage, exchangeCodeForToken, clearOAuthSession } from './services/github'
import { saveLayoutToGist } from './services/layout-save'
import { STORAGE_KEYS } from './constants/storage'
import type { PresetInfo } from './services/presets'
import type { KeyboardLayout } from './types/keyboard'
import type { SavedLayoutItem } from './types/github'

const { t } = useI18n()

// アプリケーションバージョン（package.jsonから自動取得）
const appVersion = __APP_VERSION__

const theme = ref<'g100' | 'white'>('g100')
try {
  if (localStorage.getItem(STORAGE_KEYS.THEME) === 'white') theme.value = 'white'
} catch {
  // ストレージを利用できない環境では既定のテーマを使う
}
document.documentElement.dataset.theme = theme.value
const themeLabel = computed(() => t(theme.value === 'g100' ? 'header.useWhite' : 'header.useDark'))
const logoSrc = computed(() =>
  import.meta.env.BASE_URL + (theme.value === 'g100' ? 'kls-logo-dark.png' : 'kls-logo-light.png')
)

function toggleTheme() {
  theme.value = theme.value === 'g100' ? 'white' : 'g100'
  document.documentElement.dataset.theme = theme.value
  try {
    localStorage.setItem(STORAGE_KEYS.THEME, theme.value)
  } catch {
    // 保存できない場合も表示は切り替える
  }
}

const store = useKeyboardStore()
const editorStore = useEditorStore()
const toast = useToast()

const activeTab = ref<'layout' | 'json'>('layout')
const showNewLayoutDialog = ref(false)
const showAboutDialog = ref(false)

// レイアウト一覧関連
const showLayoutListDialog = ref(false)
const layoutList = ref<SavedLayoutItem[]>([])
const layoutListLoading = ref(false)
const layoutListError = ref<string | null>(null)

// 削除関連
const showDeleteConfirmDialog = ref(false)
const layoutToDelete = ref<SavedLayoutItem | null>(null)

// 開く確認関連
const showOpenConfirmDialog = ref(false)
const pendingLayoutToOpen = ref<SavedLayoutItem | null>(null)

// GitHub認証関連
const showGitHubLoginDialog = ref(false)

const { handleKeyDown } = useKeyboardShortcuts({
  undo: () => store.undo(),
  redo: () => store.redo(),
  moveSelectedKeys: (dx, dy) => store.moveSelectedKeys(dx, dy),
  resizeSelectedKeys: (dw, dh) => store.resizeSelectedKeys(dw, dh),
  deleteSelectedKeys: () => store.deleteSelectedKeys(),
  copySelectedKeys: () => store.copySelectedKeys(),
  pasteKeys: () => store.pasteKeys(),
  rotateSelectedKeys: angle => store.rotateSelectedKeys(angle),
  rotateSelectedKeysAroundCenter: angle => {
    if (!store.rotateSelectedKeysAroundCenter(angle)) toast.showToast(t('canvas.rotationOutOfBounds'), 'error')
  }
}, () => store.selectedKeyIds.length > 0)

function handleLayoutKeyDown(event: KeyboardEvent) {
  if (editorStore.layoutOptionPreview || event.isComposing || event.defaultPrevented) return
  const target = event.target
  if (target instanceof Element && target.closest(
    'input, textarea, select, [contenteditable]:not([contenteditable="false"]), [role="textbox"], [role="dialog"], [aria-modal="true"], .fixed.inset-0'
  )) return
  handleKeyDown(event)
}

function switchToJsonTab() {
  activeTab.value = 'json'
}

function handleJsonError() {
  // JSONエラーがあった場合、JSONタブに戻す
  activeTab.value = 'json'
}

function handleLayoutChange(event: Event) {
  const target = event.target as HTMLSelectElement
  const value = target.value as 'ANSI' | 'JIS'
  store.setKeyboardLayout(value)
}

// OAuthコールバックを処理
async function handleOAuthCallback(): Promise<void> {
  const urlParams = new URLSearchParams(window.location.search)
  if (!urlParams.has('code') && !urlParams.has('error')) return

  // 通信を待たずにURLから認証情報を除く
  window.history.replaceState({}, '', window.location.pathname)

  try {
    if (!import.meta.env.VITE_GITHUB_CLIENT_ID) {
      clearOAuthSession()
      toast.showToast(t('toast.clientIdNotSet'), 'error')
      return
    }
    const { access_token } = await exchangeCodeForToken(urlParams)
    const service = new GitHubService(access_token)
    const user = await service.validateToken()

    store.setGitHubAuth({
      token: access_token,
      username: user.login,
      avatarUrl: user.avatar_url
    })

    toast.showToast(t('toast.authenticatedAs', { username: user.login }), 'success')
  } catch (error) {
    toast.showToast(t('toast.authError', { error: getGitHubErrorMessage(error) }), 'error')
  }
}

// ページロード時に認証情報を復元し、OAuthコールバックを処理
onMounted(async () => {
  store.loadGitHubAuth()
  await handleOAuthCallback()
})

function handleGitHubLogout() {
  store.logoutGitHub()
}

function handleNewLayout() {
  store.createNewLayout()
  showNewLayoutDialog.value = false
  // レイアウトタブに切り替え
  activeTab.value = 'layout'
}

// ローカルストレージからレイアウト一覧を取得
function getLocalLayouts(): SavedLayoutItem[] {
  const layouts: SavedLayoutItem[] = []

  for (let i = 0; i < localStorage.length; i++) {
    const key = localStorage.key(i)
    if (key && key.startsWith(STORAGE_KEYS.LAYOUT_PREFIX)) {
      const content = localStorage.getItem(key)
      if (content) {
        try {
          const layout: KeyboardLayout = JSON.parse(content)
          layouts.push({
            id: key,
            filename: `${layout.name || 'Untitled'}.kls.json`,
            description: layout.metadata?.description || '',
            updatedAt: layout.metadata?.modified || layout.metadata?.created || new Date().toISOString(),
            source: 'local'
          })
        } catch (e) {
          console.error('レイアウト読み込みエラー:', e)
        }
      }
    }
  }

  return layouts
}

// LocalStorage + Gistから開く
async function handleOpenLayout() {
  showLayoutListDialog.value = true
  layoutListLoading.value = true
  layoutListError.value = null
  layoutList.value = [] // 古いデータをクリアして最新状態を取得

  try {
    // ローカルレイアウトを取得
    const localLayouts = getLocalLayouts()

    // Gistからレイアウトを取得（認証済みの場合のみ）
    let gistLayouts: SavedLayoutItem[] = []
    if (store.githubAuth) {
      try {
        const service = new GitHubService(store.githubAuth.token)
        const gists = await service.listGists()
        gistLayouts = filterKLSGists(gists)
      } catch (e) {
        // Gist取得エラーは警告として表示し、ローカルのみ表示
        console.warn('Gist取得エラー:', e)
        layoutListError.value = t('dialogs.openLayout.gistFetchError')
      }
    }

    // マージして更新日時でソート（新しい順）
    const allLayouts = [...localLayouts, ...gistLayouts]
    allLayouts.sort((a, b) => new Date(b.updatedAt).getTime() - new Date(a.updatedAt).getTime())

    layoutList.value = allLayouts
  } catch (error) {
    layoutListError.value = error instanceof Error ? error.message : t('toast.listFetchFailed')
  } finally {
    layoutListLoading.value = false
  }
}

function handleLayoutSelect(item: SavedLayoutItem) {
  // 編集中の内容がある場合は確認ダイアログを表示
  if (store.canUndo) {
    pendingLayoutToOpen.value = item
    showOpenConfirmDialog.value = true
    return
  }

  // 履歴がない場合は直接ロード
  loadLayoutFromSource(item)
}

function handlePresetSelect(preset: PresetInfo) {
  const hasCorrectedValues = store.loadLayout(preset.layout)
  store.clearLayoutSource()
  showLayoutListDialog.value = false
  activeTab.value = 'layout'
  if (hasCorrectedValues) {
    toast.showToast(t('toast.valuesCorrected'), 'success')
  }
}

async function loadLayoutFromSource(item: SavedLayoutItem) {
  try {
    let hasCorrectedValues = false

    if (item.source === 'local') {
      // ローカルストレージから読み込み
      const content = localStorage.getItem(item.id)
      if (!content) {
        alert(t('toast.layoutNotFound'))
        return
      }

      const layout = JSON.parse(content) as KeyboardLayout
      hasCorrectedValues = store.loadLayout(layout)
      store.setLayoutSource('local')
    } else {
      // Gistから読み込み
      if (!store.githubAuth) {
        alert(t('header.pleaseLoginGitHub'))
        return
      }

      const service = new GitHubService(store.githubAuth.token)
      const gist = await service.getGist(item.id)
      const fileKey = item.gistFileKey || Object.keys(gist.files).find(k => k.endsWith('.kls.json'))
      if (!fileKey || !gist.files[fileKey]) {
        alert(t('toast.fileNotFound'))
        return
      }

      const content = gist.files[fileKey].content
      if (!content) {
        alert(t('toast.fileContentEmpty'))
        return
      }

      const layout = JSON.parse(content) as KeyboardLayout
      hasCorrectedValues = store.loadLayout(layout)
      store.setLayoutSource('gist', item.id, fileKey)
    }

    showLayoutListDialog.value = false
    activeTab.value = 'layout'

    if (hasCorrectedValues) {
      toast.showToast(t('toast.valuesCorrected'), 'success')
    }
  } catch (error) {
    alert(t('toast.loadFailed'))
    console.error(error)
  }
}

function handleOpenConfirm() {
  if (!pendingLayoutToOpen.value) {
    return
  }

  loadLayoutFromSource(pendingLayoutToOpen.value)
  showOpenConfirmDialog.value = false
  pendingLayoutToOpen.value = null
}

function handleDeleteRequest(item: SavedLayoutItem) {
  layoutToDelete.value = item
  showDeleteConfirmDialog.value = true
}

async function handleDeleteConfirm() {
  if (!layoutToDelete.value) {
    return
  }

  const itemToDelete = layoutToDelete.value

  try {
    if (itemToDelete.source === 'local') {
      // ローカルストレージから削除
      localStorage.removeItem(itemToDelete.id)
    } else {
      // Gistから削除
      if (!store.githubAuth) {
        alert(t('header.pleaseLoginGitHub'))
        return
      }
      const service = new GitHubService(store.githubAuth.token)
      await service.deleteGist(itemToDelete.id)
    }

    // リストから即座に削除（APIキャッシュを待たずに反映）
    layoutList.value = layoutList.value.filter(item => {
      if (item.source !== itemToDelete.source) return true
      if (item.source === 'local') return item.id !== itemToDelete.id
      // Gistの場合はgistIdとfileKeyで比較
      return !(item.id === itemToDelete.id && item.gistFileKey === itemToDelete.gistFileKey)
    })

    showDeleteConfirmDialog.value = false
    layoutToDelete.value = null
  } catch (error) {
    alert(t('toast.deleteFailed', { error: getGitHubErrorMessage(error) }))
    console.error(error)
  }
}

// 保存処理（saveDestinationに応じてローカルまたはGistに保存）
async function handleSaveLayout() {
  const content = JSON.stringify(store.layout, null, 2)

  if (store.saveDestination === 'gist') {
    // Gistに保存
    try {
      if (!store.githubAuth) {
        showGitHubLoginDialog.value = true
        return
      }

      const service = new GitHubService(store.githubAuth.token)

      const target = store.layoutSource === 'gist' && store.layoutGistId
        ? { gistId: store.layoutGistId, fileKey: store.layoutGistFileKey }
        : undefined
      const saved = await saveLayoutToGist(service, store.layout, target)
      store.setLayoutSource('gist', saved.gistId, saved.fileKey)
      toast.showToast(t('toast.savedToGist'))
    } catch (error) {
      alert(t('toast.saveFailed', { error: getGitHubErrorMessage(error) }))
      console.error(error)
    }
  } else {
    // ローカルストレージに保存
    try {
      const key = STORAGE_KEYS.LAYOUT_PREFIX + (store.layout.name || 'untitled')
      localStorage.setItem(key, content)
      store.setLayoutSource('local')
      toast.showToast(t('toast.saved'))
    } catch (error) {
      alert(t('toast.localStorageError'))
      console.error(error)
    }
  }
}
</script>
