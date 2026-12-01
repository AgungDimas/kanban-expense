<script setup>
import { computed, ref, onMounted, onUnmounted } from 'vue'
import { useWalletStore } from '../stores/walletStore'
import { useBoardStore } from '../stores/boardStore'
import { formatRupiah, getDueDateUrgency } from '../utils/formatters'
import {
  Wallet,
  Plus,
  Layers,
  Settings2,
  Calendar,
  PieChart,
  Tag,
  Download,
  Eye,
  EyeOff,
  Bell,
  AlertCircle,
  Clock,
  CheckCircle2,
} from 'lucide-vue-next'

const props = defineProps({
  activeTab: {
    type: String,
    default: 'kanban',
  },
})

const emit = defineEmits([
  'openExpenseModal',
  'openWalletManageModal',
  'openCategoryManageModal',
  'changeTab',
  'cardClick',
])

const walletStore = useWalletStore()
const boardStore = useBoardStore()

const totalBalance = computed(() => walletStore.totalBalance)

// Notification Bell state & urgent bills computation
const isNotifOpen = ref(false)
const notifRef = ref(null)

const urgentBills = computed(() => {
  const list = []
  for (const col of boardStore.columns) {
    if (col.deducts_balance || !col.cards) continue
    for (const card of col.cards) {
      if (!card.due_date || card.paid_at) continue
      const urgency = getDueDateUrgency(card.due_date, false)
      if (urgency && (urgency.isOverdue || urgency.isToday || urgency.isSoon)) {
        list.push({
          card,
          urgency,
          columnName: col.name,
        })
      }
    }
  }
  return list.sort((a, b) => new Date(a.card.due_date) - new Date(b.card.due_date))
})

function handleSelectBill(card) {
  isNotifOpen.value = false
  emit('cardClick', card)
}

function handleClickOutside(e) {
  if (notifRef.value && !notifRef.value.contains(e.target)) {
    isNotifOpen.value = false
  }
}

onMounted(() => {
  document.addEventListener('click', handleClickOutside)
})

onUnmounted(() => {
  document.removeEventListener('click', handleClickOutside)
})
</script>

<template>
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-2xs backdrop-blur-md bg-white/95">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2.5">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
        <!-- Brand & Total Saldo -->
        <div class="flex items-center gap-3.5 flex-wrap">
          <div class="flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center shadow-md shadow-indigo-100">
              <Layers class="w-5 h-5" />
            </div>
            <div>
              <h1 class="text-base font-bold text-slate-900 leading-tight">Expense Kanban</h1>
              <p class="text-[10px] text-slate-500 font-medium">Smart Bill & Budget Tracker</p>
            </div>
          </div>

          <div class="h-6 w-px bg-slate-200 hidden sm:block"></div>

          <!-- Total Balance Widget (Clickable to manage wallets) -->
          <div class="flex items-center gap-1 bg-slate-50 border border-slate-200/90 rounded-xl px-2.5 py-1">
            <button
              @click="emit('openWalletManageModal')"
              title="Klik untuk kelola dompet"
              class="group flex items-center gap-2 transition-all cursor-pointer text-left"
            >
              <div class="w-6 h-6 rounded-lg bg-emerald-100 text-emerald-700 flex items-center justify-center group-hover:scale-105 transition-transform">
                <Wallet class="w-3.5 h-3.5" />
              </div>
              <div>
                <span class="text-[9px] font-semibold text-slate-400 uppercase tracking-wider block">Total Saldo</span>
                <span class="text-xs font-extrabold text-slate-900 tracking-tight">
                  {{ formatRupiah(totalBalance, walletStore.isPrivacyMode) }}
                </span>
              </div>
            </button>
            <button
              @click.stop="walletStore.togglePrivacyMode"
              :title="walletStore.isPrivacyMode ? 'Tampilkan Saldo' : 'Sembunyikan Saldo (Mode Privasi)'"
              class="p-1 text-slate-400 hover:text-slate-700 rounded-lg hover:bg-slate-200/60 transition-colors ml-1 cursor-pointer"
            >
              <EyeOff v-if="walletStore.isPrivacyMode" class="w-3.5 h-3.5 text-amber-600" />
              <Eye v-else class="w-3.5 h-3.5" />
            </button>
          </div>
        </div>

        <!-- Navigation Tabs: Kanban / Kalender / Analitik -->
        <div class="flex items-center bg-slate-100/90 p-1 rounded-xl self-start md:self-auto border border-slate-200/60 text-xs">
          <button
            @click="emit('changeTab', 'kanban')"
            class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg font-bold transition-all cursor-pointer"
            :class="[
              activeTab === 'kanban'
                ? 'bg-white text-indigo-700 shadow-2xs'
                : 'text-slate-600 hover:text-slate-900',
            ]"
          >
            <Layers class="w-3.5 h-3.5" />
            <span>Papan Kanban</span>
          </button>

          <button
            @click="emit('changeTab', 'calendar')"
            class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg font-bold transition-all cursor-pointer"
            :class="[
              activeTab === 'calendar'
                ? 'bg-white text-indigo-700 shadow-2xs'
                : 'text-slate-600 hover:text-slate-900',
            ]"
          >
            <Calendar class="w-3.5 h-3.5" />
            <span>Jadwal Tagihan</span>
          </button>

          <button
            @click="emit('changeTab', 'analytics')"
            class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg font-bold transition-all cursor-pointer"
            :class="[
              activeTab === 'analytics'
                ? 'bg-white text-indigo-700 shadow-2xs'
                : 'text-slate-600 hover:text-slate-900',
            ]"
          >
            <PieChart class="w-3.5 h-3.5" />
            <span>Analitik Budget</span>
          </button>
        </div>

        <!-- Action Buttons -->
        <div class="flex items-center gap-2 flex-wrap">
          <!-- Notification Bell Popover -->
          <div ref="notifRef" class="relative">
            <button
              @click.stop="isNotifOpen = !isNotifOpen"
              title="Pengingat tagihan jatuh tempo"
              class="relative p-2 text-slate-600 hover:text-indigo-700 bg-white hover:bg-slate-50 border border-slate-300 rounded-xl shadow-2xs transition-all cursor-pointer"
            >
              <Bell class="w-4 h-4" :class="urgentBills.length > 0 ? 'text-amber-600' : 'text-slate-500'" />
              <span
                v-if="urgentBills.length > 0"
                class="absolute -top-1.5 -right-1.5 min-w-[18px] h-[18px] px-1 rounded-full bg-rose-600 text-white text-[10px] font-extrabold flex items-center justify-center shadow-xs animate-pulse"
              >
                {{ urgentBills.length }}
              </span>
            </button>

            <Transition
              enter-active-class="transition duration-150 ease-out"
              enter-from-class="opacity-0 scale-95 -translate-y-1"
              enter-to-class="opacity-100 scale-100 translate-y-0"
              leave-active-class="transition duration-100 ease-in"
              leave-from-class="opacity-100 scale-100 translate-y-0"
              leave-to-class="opacity-0 scale-95 -translate-y-1"
            >
              <div
                v-if="isNotifOpen"
                class="absolute right-0 mt-2 w-80 bg-white rounded-2xl border border-slate-200 shadow-2xl z-50 overflow-hidden"
              >
                <div class="px-4 py-3 border-b border-slate-100 bg-slate-50/80 flex items-center justify-between">
                  <div class="flex items-center gap-2">
                    <Bell class="w-4 h-4 text-indigo-600" />
                    <span class="text-xs font-bold text-slate-800">Pengingat Jatuh Tempo</span>
                  </div>
                  <span
                    v-if="urgentBills.length > 0"
                    class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-rose-100 text-rose-700"
                  >
                    {{ urgentBills.length }} mendesak
                  </span>
                </div>

                <div class="max-h-72 overflow-y-auto divide-y divide-slate-100">
                  <button
                    v-for="item in urgentBills"
                    :key="item.card.id"
                    @click="handleSelectBill(item.card)"
                    class="w-full text-left px-4 py-3 hover:bg-indigo-50/50 transition-colors flex items-start justify-between gap-2 cursor-pointer"
                  >
                    <div class="min-w-0 flex-1">
                      <p class="text-xs font-bold text-slate-800 truncate">{{ item.card.title }}</p>
                      <div class="flex items-center gap-1.5 mt-1">
                        <span
                          class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded text-[10px] border"
                          :class="item.urgency.badgeClass"
                        >
                          <AlertCircle v-if="item.urgency.isOverdue || item.urgency.isToday" class="w-2.5 h-2.5" />
                          <Clock v-else class="w-2.5 h-2.5" />
                          {{ item.urgency.label }}
                        </span>
                        <span class="text-[10px] text-slate-400 truncate">{{ item.card.wallet_name }}</span>
                      </div>
                    </div>
                    <span class="text-xs font-extrabold text-slate-900 shrink-0">
                      {{ formatRupiah(item.card.amount, walletStore.isPrivacyMode) }}
                    </span>
                  </button>

                  <div v-if="urgentBills.length === 0" class="p-6 text-center text-xs text-slate-400 space-y-1.5">
                    <CheckCircle2 class="w-7 h-7 mx-auto text-emerald-400" />
                    <p class="font-semibold text-slate-600">Semua aman terkendali!</p>
                    <p class="text-[11px]">Tidak ada tagihan yang jatuh tempo dalam 3 hari ke depan.</p>
                  </div>
                </div>
              </div>
            </Transition>
          </div>

          <button
            @click="emit('openCategoryManageModal')"
            title="Kelola kategori pengeluaran dan batas budget"
            class="inline-flex items-center gap-1.5 px-3 py-1.5 text-xs font-semibold text-slate-700 bg-white hover:bg-slate-50 border border-slate-300 rounded-xl shadow-2xs transition-all cursor-pointer"
          >
            <Tag class="w-3.5 h-3.5 text-purple-600" />
            <span>Kategori</span>
          </button>

          <button
            @click="emit('openWalletManageModal')"
            title="Kelola rekening dan dompet digital"
            class="inline-flex items-center gap-1.5 px-3 py-1.5 text-xs font-semibold text-slate-700 bg-white hover:bg-slate-50 border border-slate-300 rounded-xl shadow-2xs transition-all cursor-pointer"
          >
            <Settings2 class="w-3.5 h-3.5 text-emerald-600" />
            <span>Dompet</span>
          </button>

          <button
            @click="boardStore.downloadExportCsv"
            title="Download rekapan semua pengeluaran ke Excel / CSV"
            class="inline-flex items-center gap-1.5 px-3 py-1.5 text-xs font-semibold text-slate-700 bg-white hover:bg-slate-50 border border-slate-300 rounded-xl shadow-2xs transition-all cursor-pointer"
          >
            <Download class="w-3.5 h-3.5 text-slate-500" />
            <span class="hidden sm:inline">Ekspor CSV</span>
          </button>

          <button
            @click="emit('openExpenseModal')"
            class="inline-flex items-center gap-1.5 px-3.5 py-1.5 text-xs font-semibold text-white bg-indigo-600 hover:bg-indigo-700 rounded-xl shadow-sm hover:shadow-md hover:shadow-indigo-200 transition-all cursor-pointer"
          >
            <Plus class="w-4 h-4 stroke-[2.5]" />
            <span>Tambah</span>
          </button>
        </div>
      </div>
    </div>
  </header>
</template>
