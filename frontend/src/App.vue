<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useBoardStore } from './stores/boardStore'
import { useWalletStore } from './stores/walletStore'
import Header from './components/Header.vue'
import StatsBar from './components/StatsBar.vue'
import KanbanBoard from './components/KanbanBoard.vue'
import CalendarView from './views/CalendarView.vue'
import AnalyticsView from './views/AnalyticsView.vue'
import ExpenseModal from './components/ExpenseModal.vue'
import WalletManageModal from './components/WalletManageModal.vue'
import CategoryManageModal from './components/CategoryManageModal.vue'
import CardDetailModal from './components/CardDetailModal.vue'
import Toast from './components/Toast.vue'
import { Loader2 } from 'lucide-vue-next'

const boardStore = useBoardStore()
const walletStore = useWalletStore()

const activeTab = ref('kanban')

const isExpenseModalOpen = ref(false)
const selectedColumnIdForModal = ref(null)
const selectedDueDateForModal = ref('')
const isWalletManageModalOpen = ref(false)
const isCategoryManageModalOpen = ref(false)

// Card detail state
const isCardDetailOpen = ref(false)
const selectedCard = ref(null)

function openExpenseModal(columnId = null, dueDate = '') {
  selectedColumnIdForModal.value = typeof columnId === 'number' ? columnId : null
  selectedDueDateForModal.value = typeof dueDate === 'string' ? dueDate : ''
  isExpenseModalOpen.value = true
}

function openWalletManageModal() {
  isWalletManageModalOpen.value = true
}

function openCategoryManageModal() {
  isCategoryManageModalOpen.value = true
}

function handleCardClick(card) {
  selectedCard.value = card
  isCardDetailOpen.value = true
}

function handleGlobalKeydown(e) {
  if (e.key === 'Escape') {
    isExpenseModalOpen.value = false
    isWalletManageModalOpen.value = false
    isCategoryManageModalOpen.value = false
    isCardDetailOpen.value = false
    return
  }

  const tag = e.target?.tagName
  if (tag === 'INPUT' || tag === 'TEXTAREA' || tag === 'SELECT' || e.target?.isContentEditable) {
    return
  }

  const anyModalOpen =
    isExpenseModalOpen.value ||
    isWalletManageModalOpen.value ||
    isCategoryManageModalOpen.value ||
    isCardDetailOpen.value

  if (!anyModalOpen && (e.key === 'n' || e.key === 'N') && !e.ctrlKey && !e.metaKey && !e.altKey) {
    e.preventDefault()
    openExpenseModal()
  }
}

onMounted(async () => {
  window.addEventListener('keydown', handleGlobalKeydown)
  await Promise.all([
    boardStore.fetchBoard(),
    boardStore.fetchCategories(),
    walletStore.fetchWallets(),
  ])
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleGlobalKeydown)
})
</script>

<template>
  <div class="min-h-screen bg-slate-50 flex flex-col font-sans text-slate-800 antialiased">
    <!-- Header with Tabs -->
    <Header
      :active-tab="activeTab"
      @change-tab="(tab) => activeTab = tab"
      @open-expense-modal="() => openExpenseModal()"
      @open-wallet-manage-modal="openWalletManageModal"
      @open-category-manage-modal="openCategoryManageModal"
      @card-click="handleCardClick"
    />

    <!-- Quick Stats Bar (shown on Kanban) -->
    <StatsBar v-if="activeTab === 'kanban'" />

    <!-- Main Content Area with Smooth Page Transition -->
    <main class="flex-1 flex flex-col relative overflow-hidden">
      <!-- Loading State -->
      <div
        v-if="boardStore.loading && boardStore.columns.length === 0"
        class="flex-1 flex flex-col items-center justify-center p-8 gap-3 text-slate-400"
      >
        <Loader2 class="w-8 h-8 animate-spin text-indigo-600" />
        <span class="text-sm font-medium">Memuat data papan Kanban...</span>
      </div>

      <!-- Tab View with Smooth Out-In Transition -->
      <Transition v-else name="page-fade" mode="out-in">
        <!-- Tab 1: Kanban Board View -->
        <KanbanBoard
          v-if="activeTab === 'kanban'"
          key="kanban"
          @open-expense-modal-with-column="openExpenseModal"
          @card-click="handleCardClick"
        />

        <!-- Tab 2: Calendar Schedule View -->
        <div v-else-if="activeTab === 'calendar'" key="calendar" class="flex-1 overflow-y-auto">
          <CalendarView
            @card-click="handleCardClick"
            @open-expense-modal="(dueDate) => openExpenseModal(null, dueDate)"
          />
        </div>

        <!-- Tab 3: Analytics & Budget Breakdown View -->
        <div v-else-if="activeTab === 'analytics'" key="analytics" class="flex-1 overflow-y-auto">
          <AnalyticsView />
        </div>
      </Transition>
    </main>

    <!-- Modals & Toasts with Smooth Transitions -->
    <ExpenseModal
      :is-open="isExpenseModalOpen"
      :default-column-id="selectedColumnIdForModal"
      :default-due-date="selectedDueDateForModal"
      @close="isExpenseModalOpen = false"
    />

    <WalletManageModal
      :is-open="isWalletManageModalOpen"
      @close="isWalletManageModalOpen = false"
    />

    <CategoryManageModal
      :is-open="isCategoryManageModalOpen"
      @close="isCategoryManageModalOpen = false"
    />

    <CardDetailModal
      :is-open="isCardDetailOpen"
      :card="selectedCard"
      @close="isCardDetailOpen = false"
    />

    <Toast />
  </div>
</template>
