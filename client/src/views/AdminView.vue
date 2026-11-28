<script setup lang="ts">
import { ref, onMounted, onUnmounted, computed, watch, nextTick } from 'vue'
import { db, auth, messaging, VAPID_KEY } from '../lib/firebase'
import { collection, getDocs, setDoc, addDoc, updateDoc, deleteDoc, doc, query, orderBy, where, limit, Timestamp, onSnapshot, getDoc, type Unsubscribe } from 'firebase/firestore'
import { useRoute, useRouter } from 'vue-router'
import { useDialogStore } from '../stores/dialog'
// プッシュ通知機能（管理者専用・LINEブラウザでは動作しない）
import { getToken, onMessage } from 'firebase/messaging'
import ExcelJS from 'exceljs'
import {
  getBusinessHoursForDate,
  getDefaultShopConfig,
  getTimelineHourBounds,
  minutesToTimeString,
  normalizeShopConfig,
  timeStringToMinutes,
  type ShopConfigData
} from '../lib/businessHours'

const route = useRoute()
const router = useRouter()
const dialog = useDialogStore()

// LocalStorage キー
const NOTIFICATION_STATUS_KEY = 'admin_notification_enabled'
const NOTIFICATION_TOKEN_KEY = 'admin_notification_token'

const isNotifyEnabled = ref(false) // 現在通知ONかどうか

interface Staff { id: string; name: string; color?: string; auto_calc_end_time?: boolean }
interface Reservation {
  id: string; start_at: Timestamp; end_at: Timestamp; staff_id: string
  customer_id?: string; // 👈 追加
  customer_name?: string; customer_phone?: string; menu_items: { title: string; duration: number; price?: number }[]; status: string; source?: 'web' | 'phone'; note?: string; total_price?: number; total_duration_min?: number
  is_block?: boolean // 👈 業務外予定（時間枠確保）かどうかを明示するフラグ
}
interface Menu {
  id: string; title: string; duration_min: number; price: number
  price_with_tax?: number
  category?: string
  available_staff_ids?: string[]
  tags?: string[]
  description?: string
  order_priority?: number
}
interface MenuTag { id: string; name: string; order_priority?: number }
interface MenuCategoryItem { id: string; key: string; label: string; description?: string; order_priority?: number }

const staffs = ref<Staff[]>([])
// reservations for the left-side list (from selectedDate onward)
const listReservations = ref<Reservation[]>([])
// reservations for the right-side timeline (only the selectedDate)
const dayReservations = ref<Reservation[]>([])
// 履歴用（確定・キャンセル済み予約）
const historyReservations = ref<Reservation[]>([])
const showHistory = ref(false)
const historyDays = ref(30) // 履歴表示期間（日数）

// 着信履歴（タイムラインの選択日と連動、既定で開く）
interface IncomingCall {
  id: string
  phoneNumber: string
  createdAt: Timestamp
}
interface CustomerLite {
  id: string
  name_kanji?: string
  name_kana?: string
  phoneClean: string
}
const incomingCalls = ref<IncomingCall[]>([])
const showIncomingCalls = ref(true)
const allCustomers = ref<CustomerLite[]>([])

// 着信履歴リストの高さ（ドラッグで変更可・localStorageで次回表示時にも保持）
const INCOMING_CALLS_LIST_HEIGHT_KEY = 'admin_incoming_calls_list_height'
const DEFAULT_INCOMING_LIST_HEIGHT = 160 // 履歴が約3行表示できる高さ
const MIN_INCOMING_LIST_HEIGHT = 80
const MAX_INCOMING_LIST_HEIGHT = 600

const loadIncomingCallsListHeight = (): number => {
  try {
    const saved = localStorage.getItem(INCOMING_CALLS_LIST_HEIGHT_KEY)
    if (saved) {
      const h = parseInt(saved, 10)
      if (!Number.isNaN(h) && h >= MIN_INCOMING_LIST_HEIGHT && h <= MAX_INCOMING_LIST_HEIGHT) {
        return h
      }
    }
  } catch {
    // localStorage が使えない環境では既定値を使用
  }
  return DEFAULT_INCOMING_LIST_HEIGHT
}

const incomingCallsListHeight = ref(loadIncomingCallsListHeight())
const incomingListStyle = computed(() => ({ height: `${incomingCallsListHeight.value}px` }))

// 着信履歴の表示範囲トグル（デフォルト: 全件 / localStorageで保持）
const INCOMING_FILTER_KEY = 'admin_incoming_calls_filter'
const loadIncomingFilter = (): 'all' | 'day' => {
  try {
    return localStorage.getItem(INCOMING_FILTER_KEY) === 'day' ? 'day' : 'all'
  } catch {
    return 'all'
  }
}
const incomingFilterMode = ref<'all' | 'day'>(loadIncomingFilter())
const toggleIncomingFilter = (mode: 'all' | 'day') => {
  incomingFilterMode.value = mode
  try {
    localStorage.setItem(INCOMING_FILTER_KEY, mode)
  } catch { /* 保存失敗時は無視 */ }
  fetchIncomingCalls()
}

// ドラッグによる高さ変更（Pointer Events でマウス/タッチ両対応）
let incomingResizeStartY = 0
let incomingResizeStartHeight = 0

const onIncomingResizeMove = (e: PointerEvent) => {
  // ハンドルがセクション上部にあるため、上方向へドラッグで拡大・下方向へドラッグで縮小する方が直感的
  const delta = incomingResizeStartY - e.clientY
  incomingCallsListHeight.value = Math.min(
    MAX_INCOMING_LIST_HEIGHT,
    Math.max(MIN_INCOMING_LIST_HEIGHT, incomingResizeStartHeight + delta)
  )
}

const stopIncomingResize = () => {
  window.removeEventListener('pointermove', onIncomingResizeMove)
  window.removeEventListener('pointerup', stopIncomingResize)
  window.removeEventListener('pointercancel', stopIncomingResize)
  document.body.style.userSelect = ''
  try {
    localStorage.setItem(INCOMING_CALLS_LIST_HEIGHT_KEY, String(incomingCallsListHeight.value))
  } catch {
    // 保存に失敗しても動作は継続
  }
}

const startIncomingResize = (e: PointerEvent) => {
  incomingResizeStartY = e.clientY
  incomingResizeStartHeight = incomingCallsListHeight.value
  document.body.style.userSelect = 'none'
  window.addEventListener('pointermove', onIncomingResizeMove)
  window.addEventListener('pointerup', stopIncomingResize)
  window.addEventListener('pointercancel', stopIncomingResize)
}

const menus = ref<Menu[]>([])
const shopConfig = ref<ShopConfigData>(getDefaultShopConfig())
const loading = ref(true)
// how many days to include in left-list window (from selectedDate 00:00)
const listWindowDays = ref(30)

const isSidebarOpen = ref(true)
const selectedDate = ref(new Date())
const openHour = ref(9)
const closeHour = ref(19)

let unsubscribeList: Unsubscribe | null = null
let unsubscribeDay: Unsubscribe | null = null
let unsubscribeHistory: Unsubscribe | null = null

const isDragging = ref(false)
const dragStaffId = ref<string | null>(null)
const dragStartTime = ref<Date | null>(null)
const dragEndTime = ref<Date | null>(null)
const dragStartX = ref(0)

// --- モーダル管理 ---
const showModal = ref(false)
const showDetailModal = ref(false)
// 予約作成/編集フォームを閉じる（着信対応の枠選択モード中なら、オーバーレイ/吹き出しも解除する）
const closeReservationModal = () => {
  showModal.value = false
  if (pendingCallInfo.value) {
    pendingCallInfo.value = null
  }
}

const selectedReservation = ref<Reservation | null>(null)
const customerHistory = ref<Reservation[]>([]) // 👈 履歴用

const isEditing = ref(false)
const editingId = ref<string | null>(null)

const newReservation = ref({
  staff_id: '', start_time: '', end_time: '', customer_name: '', customer_phone: '', customer_id: '', record_number: '', selectedMenuIds: [] as string[], note: ''
})

// --- 業務外予定（時間枠確保）専用の編集モーダル ---
const showBlockEditModal = ref(false)
const blockEditForm = ref({
  id: '', staff_id: '', start_time: '', end_time: '', note: '', isAllDay: false
})
const closeBlockEditModal = () => {
  showBlockEditModal.value = false
}

// 「終日」チェック時、対象日の営業時間（openHour〜closeHour）を開始/終了に反映する
const applyAllDayToBlockForm = (baseDate: Date) => {
  const start = new Date(baseDate)
  start.setHours(openHour.value, 0, 0, 0)
  const end = new Date(baseDate)
  end.setHours(closeHour.value, 0, 0, 0)
  blockEditForm.value.start_time = toLocalISOString(start)
  blockEditForm.value.end_time = toLocalISOString(end)
}

// 終日チェックボックスの切り替え
const onToggleBlockAllDay = () => {
  if (blockEditForm.value.isAllDay) {
    const baseDate = blockEditForm.value.start_time ? new Date(blockEditForm.value.start_time) : selectedDate.value
    applyAllDayToBlockForm(baseDate)
  }
}

// 時間枠確保（顧客情報なしの空枠）の定数
const BLOCK_NOTE = '時間枠確保（予約情報未入力）'
// 着信からの予約作成: 枠選択モード用の保持情報
interface PendingCallInfo {
  phone: string
  customerId: string
  customerName: string
  recordNumber: string
}
const pendingCallInfo = ref<PendingCallInfo | null>(null)
// 時間枠確保（業務外予定）かどうかの判定
// 👉 is_block フラグを正とする。未設定の既存データは note が BLOCK_NOTE と一致する場合のみ後方互換でブロック扱いとする
// （「枠確保のみ」で作成しただけの空枠は is_block=false のため、ここでは業務外予定とみなさない）
const isBlockReservation = (res: Reservation) => {
  if (typeof res.is_block === 'boolean') return res.is_block
  return !res.customer_id && !(res.customer_name || '').trim() && res.note === BLOCK_NOTE
}
// タイムライン表示用の判定：顧客情報・メニューともに未入力の「空枠」かどうか
// 👉 is_block の true/false に関わらず、見た目のラベル・スタイルは従来どおり統一して表示する
//   （クリック時にどのダイアログを開くかの判定は isBlockReservation を使用し、ここでは分けない）
const isEmptySlotReservation = (res: Reservation) =>
  !res.customer_id && !(res.customer_name || '').trim() && (!res.menu_items || res.menu_items.length === 0)


// 顧客サジェスト用
const customerSuggestions = ref<Array<{ id: string, name: string, phone: string, record_number?: string }>>([])
const showSuggestions = ref(false)
const showNameSuggestions = ref(false)
const showRecordSuggestions = ref(false)

// 顧客登録モーダル用
const showCustomerModal = ref(false)

// 着信履歴からの顧客詳細モーダル用
const showCustomerDetailModal = ref(false)
const customerDetailData = ref<{
  id: string; name_kanji?: string; name_kana: string; phone_number?: string; memo?: string
} | null>(null)

const openCustomerDetailModal = async (customerId: string) => {
  try {
    const snap = await getDoc(doc(db, 'customers', customerId))
    if (snap.exists()) {
      const data = snap.data()
      customerDetailData.value = {
        id: snap.id,
        name_kanji: data.name_kanji || '',
        name_kana: data.name_kana || '',
        phone_number: data.phone_number || '',
        memo: data.memo || ''
      }
      showCustomerDetailModal.value = true
    } else {
      dialog.alert('顧客情報が見つかりませんでした')
    }
  } catch (e) {
    console.error('顧客詳細取得エラー:', e)
    dialog.alert('顧客情報の取得に失敗しました')
  }
}

// 専用モーダルから顧客管理画面の詳細（編集）モーダルへ遷移
const goToCustomerDetailFromModal = () => {
  if (customerDetailData.value?.id) {
    showCustomerDetailModal.value = false
    router.push(`/admin/customers?open_id=${customerDetailData.value.id}`)
  }
}

// 専用モーダルからの簡易保存（漢字名・カナ名・電話番号・メモ）
const isSavingCustomerDetail = ref(false)
const saveCustomerDetail = async () => {
  if (!customerDetailData.value?.id) return
  if (!customerDetailData.value.name_kana || !customerDetailData.value.name_kana.trim()) {
    dialog.alert('お名前（カナ）は必須です')
    return
  }
  isSavingCustomerDetail.value = true
  try {
    await updateDoc(doc(db, 'customers', customerDetailData.value.id), {
      name_kanji: (customerDetailData.value.name_kanji || '').trim(),
      name_kana: customerDetailData.value.name_kana.trim(),
      phone_number: (customerDetailData.value.phone_number || '').replace(/\D/g, ''),
      memo: (customerDetailData.value.memo || '').trim(),
      updated_at: Timestamp.now()
    })
    // 着信履歴照合用のキャッシュ（allCustomers）も更新して即座に画面反映
    const cached = allCustomers.value.find(c => c.id === customerDetailData.value!.id)
    if (cached) {
      cached.name_kanji = (customerDetailData.value.name_kanji || '').trim()
      cached.name_kana = customerDetailData.value.name_kana.trim()
      cached.phoneClean = cleanPhoneNumber(customerDetailData.value.phone_number || '')
    }
    dialog.alert('顧客情報を保存しました')
    showCustomerDetailModal.value = false
  } catch (e) {
    console.error('顧客詳細保存エラー:', e)
    dialog.alert('保存に失敗しました')
  } finally {
    isSavingCustomerDetail.value = false
  }
}

const newCustomer = ref({
  name_kana: '',
  phone_number: '',
  memo: '',
  preferred_category: 'barber' as 'barber' | 'beauty',
  is_existing_customer: true
})

// バリデーションエラー管理
const validationErrors = ref({
  staff: '',
  start_time: '',
  menus: '',
  customer_name: '',
  customer_phone: ''
})

const downloadWorkbook = async (workbook: ExcelJS.Workbook, fileName: string) => {
  const buffer = await workbook.xlsx.writeBuffer()
  const blob = new Blob([buffer], {
    type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
  })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = fileName
  link.click()
  URL.revokeObjectURL(url)
}

// --- メニュー選択フィルタ ---
const menuTags = ref<MenuTag[]>([])
const menuKeyword = ref('')
const menuCategoryFilter = ref('')
const menuTagFilter = ref('')
const menuStaffFilterEnabled = ref(true)

const menuCategories = ref<MenuCategoryItem[]>([])

const getTagName = (tagId: string): string => {
  return menuTags.value.find(t => t.id === tagId)?.name || ''
}

// フィルタ条件に一致するメニュー一覧
const filteredMenus = computed(() => {
  const keyword = menuKeyword.value.trim().toLowerCase()
  return menus.value.filter(m => {
    // キーワード（メニュー名・説明・タグ名の部分一致）
    if (keyword) {
      const tagNames = (m.tags ?? []).map(id => getTagName(id)).join(' ')
      const haystack = `${m.title} ${m.description ?? ''} ${tagNames}`.toLowerCase()
      if (!haystack.includes(keyword)) return false
    }
    // カテゴリ
    if (menuCategoryFilter.value && (m.category || menuCategories.value[0]?.key || 'barber') !== menuCategoryFilter.value) return false
    // タグ
    if (menuTagFilter.value && !(m.tags ?? []).includes(menuTagFilter.value)) return false
    // 担当者フィルタ（担当未設定のメニューは無条件で表示）
    if (menuStaffFilterEnabled.value && newReservation.value.staff_id) {
      const ids = m.available_staff_ids ?? []
      if (ids.length > 0 && !ids.includes(newReservation.value.staff_id)) return false
    }
    return true
  })
})

// カテゴリごとにグルーピング（プルダウンの optgroup 用）
const groupedFilteredMenus = computed(() => {
  return menuCategories.value
    .map(cat => ({
      ...cat,
      menus: filteredMenus.value.filter(m => (m.category || menuCategories.value[0]?.key || 'barber') === cat.key)
    }))
    .filter(g => g.menus.length > 0)
})

// 予約モーダルを開く際にフィルタをリセット
const resetMenuFilters = () => {
  menuKeyword.value = ''
  menuCategoryFilter.value = ''
  menuTagFilter.value = ''
  menuStaffFilterEnabled.value = true
}

// 選択済みメニューの管理
const selectedMenus = computed(() => {
  return newReservation.value.selectedMenuIds
    .map(id => menus.value.find(m => m.id === id))
    .filter(m => m !== undefined) as Menu[]
})

const totalMenuDuration = computed(() => {
  return selectedMenus.value.reduce((sum, menu) => sum + menu.duration_min, 0)
})

// 担当セクションの「所要時間」表示（開始・終了日時の差、無ければメニュー合計時間）
const computedDurationLabel = computed(() => {
  const { start_time, end_time } = newReservation.value
  if (start_time && end_time) {
    const diffMs = new Date(end_time).getTime() - new Date(start_time).getTime()
    if (diffMs > 0) {
      return `${Math.round(diffMs / 60000)}分`
    }
  }
  if (totalMenuDuration.value > 0) {
    return `${totalMenuDuration.value}分（メニューより自動計算）`
  }
  return '-'
})

// メニューを追加
const addMenu = (menuId: string) => {
  if (!newReservation.value.selectedMenuIds.includes(menuId)) {
    newReservation.value.selectedMenuIds.push(menuId)
    updateEndTime()
  }
}

// メニューを削除
const removeMenu = (menuId: string) => {
  const index = newReservation.value.selectedMenuIds.indexOf(menuId)
  if (index > -1) {
    newReservation.value.selectedMenuIds.splice(index, 1)
    updateEndTime()
  }
}

// 選択中担当者が「終了時間を自動計算」する設定かどうか（既定: true）
const isAutoCalcEndTimeEnabled = computed(() => {
  const staff = staffs.value.find(s => s.id === newReservation.value.staff_id)
  return staff?.auto_calc_end_time !== false
})

// 終了時間を更新（開始時間 + メニューの累計時間）
// 👉 担当者設定で自動計算がOFFの場合は、終了時間欄を一切書き換えない（既存の値・空欄をそのまま保持）
const updateEndTime = () => {
  if (!isAutoCalcEndTimeEnabled.value) return
  if (newReservation.value.start_time && totalMenuDuration.value > 0) {
    const startDate = new Date(newReservation.value.start_time)
    const endDate = new Date(startDate.getTime() + totalMenuDuration.value * 60000)
    newReservation.value.end_time = toLocalISOString(endDate)
  } else {
    newReservation.value.end_time = ''
  }
}

// 開始時間が変更されたときに終了時間も更新
watch(() => newReservation.value.start_time, () => {
  updateEndTime()
})

// 共有の Audio インスタンス（フォールバック用）
const notificationSound = new Audio('/sounds/Chime-Announce05-3.mp3');

// WebAudio を使ったプリロード（より低遅延での再生を狙う）
let audioCtx: (AudioContext | null) = null
let chimeBuffer: AudioBuffer | null = null

const ensureAudioContext = () => {
  if (!audioCtx) {
    const Ctx = (window as any).AudioContext || (window as any).webkitAudioContext
    if (Ctx) audioCtx = new Ctx()
  }
}

const preloadChime = async () => {
  try {
    ensureAudioContext()
    // fetch with cache and decode into buffer
    const r = await fetch('/sounds/Chime-Announce05-3.mp3', { cache: 'force-cache' })
    const buffer = await r.arrayBuffer()
    if (!audioCtx) return
    // decodeAudioData returns a promise in modern browsers
    chimeBuffer = await audioCtx.decodeAudioData(buffer.slice(0))
  } catch (e) {
    // この時点ではフォールバックを残しておく
    console.warn('chime preload failed', e)
    chimeBuffer = null
  }
}

// 再生関数: Buffer があれば WebAudio を使い、なければ Audio element を使う
const playChime = async () => {
  try {
    if (audioCtx && chimeBuffer) {
      if (audioCtx.state === 'suspended') {
        // resume してから再生
        try { await audioCtx.resume() } catch (_) { /* ignore */ }
      }
      const src = audioCtx.createBufferSource()
      src.buffer = chimeBuffer
      src.connect(audioCtx.destination)
      src.start()
      return
    }

    // フォールバック：Audio element を使う
    try {
      await notificationSound.play()
      // すぐ止めないで自然に鳴らす（短い音なのでOK）。
    } catch (e) {
      console.warn('Audio element play failed', e)
      playFallbackBeep()
    }
  } catch (e) {
    console.error('playChime failed', e)
    playFallbackBeep()
  }
}
// onMessage の解除関数を保持する（initData が複数回呼ばれても一度だけ登録する）
let unregisterFcmOnMessage: (() => void) | null = null

// 最近通知済み ID を一時的に記録して重複通知を抑止する
const recentNotified = new Map<string, number>()
const NOTIFY_TTL_MS = 60 * 1000
const addRecentlyNotified = (id: string) => {
  try {
    recentNotified.set(id, Date.now() + NOTIFY_TTL_MS)
    // schedule cleanup
    setTimeout(() => { if ((recentNotified.get(id) || 0) <= Date.now()) recentNotified.delete(id) }, NOTIFY_TTL_MS + 500)
  } catch (_) { /* ignore */ }
}
const isRecentlyNotified = (id?: string) => { if (!id) return false; const t = recentNotified.get(id); return !!t && t > Date.now() }

// フォールバック: WebAudio を使って短いビープを鳴らす（mp3 が取得できない or 再生がブロックされた場合）
const playFallbackBeep = () => {
  try {
    const AudioCtx = (window as any).AudioContext || (window as any).webkitAudioContext
    if (!AudioCtx) {
      console.warn('WebAudio not supported in this browser')
      return
    }
    const ctx = new AudioCtx()
    const o = ctx.createOscillator()
    const g = ctx.createGain()
    o.type = 'sine'
    o.frequency.value = 880 // A5
    g.gain.value = 0
    o.connect(g)
    g.connect(ctx.destination)
    const now = ctx.currentTime
    g.gain.setValueAtTime(0.0001, now)
    g.gain.exponentialRampToValueAtTime(0.2, now + 0.02)
    o.start(now)
    // 200ms 程度でフェードアウトして停止
    g.gain.exponentialRampToValueAtTime(0.0001, now + 0.18)
    setTimeout(() => {
      try { o.stop(); ctx.close() } catch (_) { /* ignore */ }
    }, 220)
    return
  } catch (e) {
    console.warn('WebAudio fallback failed', e)
  }
}

const timeLabels = computed(() => {
  const labels = []
  for (let i = openHour.value; i < closeHour.value; i++) labels.push(`${i}:00`)
  return labels
})

const updateTimelineHours = () => {
  const { startHour, endHour } = getTimelineHourBounds(shopConfig.value, selectedDate.value)
  openHour.value = startHour
  closeHour.value = Math.max(startHour + 1, endHour)
}

const changeDate = (diff: number) => {
  const d = new Date(selectedDate.value)
  d.setDate(d.getDate() + diff)
  selectedDate.value = d
}

watch(selectedDate, () => { initData(false) })

const getTaxPrice = (price: number) => Math.ceil(price * (1 + shopConfig.value.tax_rate / 100))

const initData = async (fetchMaster = true) => {
  if (auth.currentUser?.phoneNumber) { dialog.alert('権限がありません'); router.push('/'); return }
  loading.value = true
  if (Notification.permission === 'default') Notification.requestPermission()

  try {
    if (fetchMaster) {
      const staffSnap = await getDocs(collection(db, 'staffs'))
      staffs.value = staffSnap.docs.map(doc => ({ id: doc.id, ...doc.data(), auto_calc_end_time: (doc.data() as any).auto_calc_end_time ?? true })).filter((s: any) => s.is_working !== false).sort((a: any, b: any) => a.order_priority - b.order_priority) as Staff[]
      const menuSnap = await getDocs(collection(db, 'menus'))
      menus.value = menuSnap.docs
        .map(doc => ({ id: doc.id, ...doc.data() }))
        .sort((a: any, b: any) => (a.order_priority ?? 999) - (b.order_priority ?? 999)) as Menu[]
      const tagSnap = await getDocs(collection(db, 'menu_tags'))
      menuTags.value = tagSnap.docs
        .map(doc => ({ id: doc.id, ...doc.data() }))
        .sort((a: any, b: any) => (a.order_priority ?? 999) - (b.order_priority ?? 999)) as MenuTag[]
      const categorySnap = await getDocs(collection(db, 'menu_categories'))
      menuCategories.value = categorySnap.docs
        .map(doc => ({ id: doc.id, ...doc.data() }))
        .sort((a: any, b: any) => (a.order_priority ?? 999) - (b.order_priority ?? 999)) as MenuCategoryItem[]
      const configSnap = await getDoc(doc(db, 'shop_config', 'default_config'))
      if (configSnap.exists()) {
        shopConfig.value = normalizeShopConfig(configSnap.data())
      }
    }

    updateTimelineHours()

    const startOfDay = new Date(selectedDate.value); startOfDay.setHours(0, 0, 0, 0)
    const endOfDay = new Date(selectedDate.value); endOfDay.setDate(endOfDay.getDate() + 1); endOfDay.setHours(0, 0, 0, 0)

    // 1) timeline query: only reservations for selected date (existing behaviour)
    if (unsubscribeDay) unsubscribeDay()
    const qDay = query(collection(db, 'reservations'), where('start_at', '>=', Timestamp.fromDate(startOfDay)), where('start_at', '<', Timestamp.fromDate(endOfDay)), orderBy('start_at', 'asc'))
    unsubscribeDay = onSnapshot(qDay, (snapshot) => {
      // キャンセル済みを除外
      const allDayReservations = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() })) as Reservation[]
      dayReservations.value = allDayReservations.filter(res => res.status !== 'cancelled')
      snapshot.docChanges().forEach((change) => {
        if (change.type === 'added') {
          const data = change.doc.data();
          const createdAt = data.created_at?.toDate().getTime() || 0;
          const now = new Date().getTime();

          // 1分以内に作成された予約（＝過去データ取得時ではなく、今の新規予約）なら
          if ((now - createdAt) < 60000 && !loading.value) {

            if (isNotifyEnabled.value && data.source === 'web') {
              // avoid duplicates when FCM also delivers the same reservation
              const rId = change.doc.id
              if (isRecentlyNotified(rId)) {
                console.log('Skip snapshot notification (already recently notified):', rId)
                return
              }

              // 音を鳴らす（可能なら WebAudio バッファを使用）
              playChime().then(() => console.log('チャイム再生成功')).catch(e => {
                console.warn('チャイム再生ブロック', e)
                playFallbackBeep()
              })

              // ダイアログ表示
              const timeStr = `${formatTime(data.start_at)} - ${formatTime(data.end_at)}`;
              const staffName = getStaffName(data.staff_id);
              const menuName = data.menu_items?.[0]?.title || 'メニュー不明';

              dialog.alert(
                `${data.customer_name}様から新規予約があります！\n\n担当: ${staffName}\n時間: ${timeStr}\nメニュー: ${menuName}`,
                '🎉 新着予約'
              );
              // mark as notified so a following FCM message won't duplicate
              addRecentlyNotified(rId)
            }
          }
        }
      })
      loading.value = false
    })

    // 2) list query: show reservations from selectedDate (00:00) up to listWindowDays
    if (unsubscribeList) unsubscribeList()
    const windowEnd = new Date(startOfDay);
    windowEnd.setDate(windowEnd.getDate() + listWindowDays.value)
    const qList = query(collection(db, 'reservations'), where('start_at', '>=', Timestamp.fromDate(startOfDay)), where('start_at', '<', Timestamp.fromDate(windowEnd)), orderBy('start_at', 'asc'))
    unsubscribeList = onSnapshot(qList, (snapshot) => {
      // キャンセル済みを除外
      const allListReservations = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() })) as Reservation[]
      listReservations.value = allListReservations.filter(res => res.status !== 'cancelled')
    })

    // 3) 履歴データの取得（確定・キャンセル済み）
    fetchHistoryReservations()

    // 4) 着信履歴の取得（選択日と連動）
    fetchIncomingCalls()

    // Note: Foreground FCM handler is registered once in onMounted lifecycle
  } catch (e) { console.error(e); loading.value = false }
}

// 履歴（確定・キャンセル済み）を取得する関数
const fetchHistoryReservations = () => {
  if (unsubscribeHistory) unsubscribeHistory()

  // 指定日数前から現在までの予約を取得
  const endDate = new Date()
  const startDate = new Date(endDate)
  startDate.setDate(startDate.getDate() - historyDays.value)
  startDate.setHours(0, 0, 0, 0)

  // 過去N日間の予約を取得
  const qHistory = query(
    collection(db, 'reservations'),
    where('start_at', '>=', Timestamp.fromDate(startDate)),
    orderBy('start_at', 'desc')
  )

  unsubscribeHistory = onSnapshot(qHistory, (snapshot) => {
    const allReservations = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() })) as Reservation[]

    // デバッグ：全予約のステータスを確認
    console.log('[履歴デバッグ] 全予約:', allReservations.map(r => ({
      id: r.id.slice(0, 8),
      status: r.status,
      date: r.start_at.toDate().toLocaleDateString(),
      customer: r.customer_name
    })))

    // 確定またはキャンセル済みのみを表示
    historyReservations.value = allReservations.filter(res =>
      res.status === 'confirmed' || res.status === 'cancelled'
    )
    console.log('[履歴] 取得件数:', allReservations.length, 'フィルタ後:', historyReservations.value.length)
  })
}

// --- 着信履歴セクション用 ---
// 電話番号の正規化（数字のみ）
const cleanPhoneNumber = (num: string) => (num || '').replace(/\D/g, '')

// 顧客を一度だけ取得してメモリ上に保持（サジェスト用の個別取得とは別管理）
const fetchCustomersOnce = async () => {
  try {
    const snap = await getDocs(collection(db, 'customers'))
    allCustomers.value = snap.docs.map(doc => {
      const data = doc.data()
      return {
        id: doc.id,
        name_kanji: data.name_kanji || '',
        name_kana: data.name_kana || '',
        phoneClean: cleanPhoneNumber(data.phone_number || data.phoneNumber || '')
      }
    })
  } catch (e) {
    console.error('[着信履歴] 顧客取得エラー:', e)
  }
}

// 着信履歴を取得（デフォルト: 全件・着信日時降順 / トグルで当日のみに切替可）
const INCOMING_ALL_LIMIT = 100 // 全件表示時の上限
const fetchIncomingCalls = async () => {
  try {
    let qCalls
    if (incomingFilterMode.value === 'day') {
      // 当日のみ（タイムラインと同じ日付範囲: 当日0:00〜翌日0:00）
      const startOfDay = new Date(selectedDate.value); startOfDay.setHours(0, 0, 0, 0)
      const endOfDay = new Date(selectedDate.value); endOfDay.setDate(endOfDay.getDate() + 1); endOfDay.setHours(0, 0, 0, 0)
      qCalls = query(
        collection(db, 'incoming_calls'),
        where('createdAt', '>=', Timestamp.fromDate(startOfDay)),
        where('createdAt', '<', Timestamp.fromDate(endOfDay)),
        orderBy('createdAt', 'desc')
      )
    } else {
      // 全件（着信日時の降順: 最新が一番上、上限あり）
      qCalls = query(
        collection(db, 'incoming_calls'),
        orderBy('createdAt', 'desc'),
        limit(INCOMING_ALL_LIMIT)
      )
    }

    const snap = await getDocs(qCalls)
    incomingCalls.value = snap.docs.map(doc => {
      const data = doc.data()
      return {
        id: doc.id,
        phoneNumber: data.phoneNumber || '',
        createdAt: data.createdAt as Timestamp
      }
    })
  } catch (e) {
    console.error('[着信履歴] 取得エラー:', e)
  }
}

// 電話番号から顧客を照合
const findCustomerForCall = (rawPhone: string): CustomerLite | null => {
  const target = cleanPhoneNumber(rawPhone)
  if (!target) return null
  return allCustomers.value.find(c => c.phoneClean === target) || null
}

// タイムライン表示用: 顧客マスタの漢字名を優先し、なければカナ、それも無ければ予約に保存された名称を使用
const getReservationDisplayName = (res: Reservation): string => {
  if (res.customer_id) {
    const c = allCustomers.value.find(c => c.id === res.customer_id)
    if (c) return c.name_kanji || c.name_kana || res.customer_name || ''
  }
  return res.customer_name || ''
}

const formatCallTime = (ts: Timestamp) => {
  if (!ts) return ''
  const d = ts.toDate()
  return `${d.getHours()}:${String(d.getMinutes()).padStart(2, '0')}`
}

// 全件表示時の日付表示（例: 9/11）
const formatCallDate = (ts: Timestamp) => {
  if (!ts) return ''
  const d = ts.toDate()
  return `${d.getMonth() + 1}/${d.getDate()}`
}

// 着信から予約作成（既存の着信クエリ導線を流用）
const createReservationFromCall = (call: IncomingCall) => {
  const customer = findCustomerForCall(call.phoneNumber)
  router.push({
    path: '/admin',
    query: {
      phone: call.phoneNumber,
      ...(customer ? { customerId: customer.id, customerName: customer.name_kanji || customer.name_kana || '' } : {})
    }
  })
}

// 🔔 1. 画面ロード時に現在の通知設定を確認する
const checkNotificationStatus = async () => {
  try {
    // messagingがサポートされていない環境（LINEブラウザなど）では無効化
    if (!messaging) {
      isNotifyEnabled.value = false
      return
    }

    // まずブラウザの許可状態を確認
    if (Notification.permission !== 'granted') {
      isNotifyEnabled.value = false
      localStorage.removeItem(NOTIFICATION_STATUS_KEY)
      localStorage.removeItem(NOTIFICATION_TOKEN_KEY)
      return
    }

    // トークンを取得
    const token = await getToken(messaging, { vapidKey: VAPID_KEY })
    if (token) {
      // localStorageに保存されたトークンと比較
      const savedToken = localStorage.getItem(NOTIFICATION_TOKEN_KEY)
      const savedStatus = localStorage.getItem(NOTIFICATION_STATUS_KEY)

      // トークンが変わった場合は、古いトークンを削除して新しいトークンで再登録
      if (savedToken && savedToken !== token) {
        console.log('Token changed, cleaning up old token:', savedToken)
        try {
          await deleteDoc(doc(db, 'admin_tokens', savedToken))
        } catch (e) {
          console.warn('Failed to delete old token', e)
        }
      }

      // DBにトークンが存在するかチェック
      const docSnap = await getDoc(doc(db, 'admin_tokens', token))
      const isEnabled = docSnap.exists()

      // 状態を更新
      isNotifyEnabled.value = isEnabled
      if (isEnabled) {
        localStorage.setItem(NOTIFICATION_STATUS_KEY, 'true')
        localStorage.setItem(NOTIFICATION_TOKEN_KEY, token)
      } else {
        // DBにない場合は、localStorageもクリア
        localStorage.removeItem(NOTIFICATION_STATUS_KEY)
        localStorage.removeItem(NOTIFICATION_TOKEN_KEY)
      }

      console.log('Notification status checked:', { isEnabled, token: token.substring(0, 20) + '...' })
    }
  } catch (e) {
    console.error('通知ステータス確認エラー', e)
    isNotifyEnabled.value = false
    localStorage.removeItem(NOTIFICATION_STATUS_KEY)
    localStorage.removeItem(NOTIFICATION_TOKEN_KEY)
  }
}

// 🔔 2. トグル切り替え処理
const toggleNotification = async () => {
  if (isNotifyEnabled.value) {
    // ONならOFFにする（削除処理）
    await turnOffNotification()
  } else {
    // OFFならONにする（登録処理）
    await requestNotificationPermission()
  }
}


// 🔔 3. 通知ON処理 (既存の requestNotificationPermission を少し修正)
const requestNotificationPermission = async () => {
  try {
    // messagingがサポートされていない環境では通知を有効化できない
    if (!messaging) {
      await dialog.alert('この環境ではプッシュ通知がサポートされていません')
      return
    }

    const permission = await Notification.requestPermission()
    console.log('requestNotificationPermission - Notification.permission:', permission)
    if (permission === 'granted') {
      console.log('Getting FCM token...')
      const token = await getToken(messaging, { vapidKey: VAPID_KEY })
      console.log('FCM token obtained:', token ? token.substring(0, 20) + '...' : 'null')
      if (token) {
        // 既にDBに存在するかチェック（重複登録防止）
        const docSnap = await getDoc(doc(db, 'admin_tokens', token))
        if (!docSnap.exists()) {
          // 新規登録
          await setDoc(doc(db, 'admin_tokens', token), {
            token: token,
            uid: auth.currentUser?.uid || 'unknown_admin',
            device_agent: navigator.userAgent,
            created_at: Timestamp.now()
          })
          console.log('requestNotificationPermission - saved new token to admin_tokens')
        } else {
          console.log('requestNotificationPermission - token already exists in DB')
        }

        // 状態を更新してlocalStorageに保存
        isNotifyEnabled.value = true
        localStorage.setItem(NOTIFICATION_STATUS_KEY, 'true')
        localStorage.setItem(NOTIFICATION_TOKEN_KEY, token)

        dialog.alert('この端末での通知を【ON】にしました！')
        // ユーザーが通知を有効にした直後は「ユーザー操作」とみなされるため
        // このタイミングで一度音を再生しておくと、今後の非同期通知再生で
        // ブラウザの自動再生制限に引っかかりにくくなります。
        try {
          // ユーザー操作の文脈なので WebAudio の resume とプリロード済みバッファの短再生を試みる
          ensureAudioContext()
          if (audioCtx) {
            try { await audioCtx.resume() } catch (_) { } // ignore
            if (!chimeBuffer) await preloadChime()
            if (chimeBuffer) {
              try {
                // ごく短い・ほぼ無音レベルで再生して「ユーザー操作」を満たす
                const src = audioCtx.createBufferSource()
                const g = audioCtx.createGain()
                g.gain.value = 0.0001
                src.buffer = chimeBuffer
                src.connect(g)
                g.connect(audioCtx.destination)
                src.start()
                setTimeout(() => { try { src.stop() } catch (_) { } }, 120) // ignore errors
                console.log('通知用サウンドをWebAudioでプリロード/プライムしました')
              } catch (e) {
                console.warn('WebAudio test playback failed', e)
              }
            } else {
              // バッファがない場合は Audio element を使って短く鳴らす
              try {
                await notificationSound.play()
                notificationSound.pause()
                notificationSound.currentTime = 0
                console.log('通知用サウンド（Audio element）でプリロードに成功')
              } catch (e) {
                console.warn('通知サウンドのプリロードがブロックされました', e)
                try { playFallbackBeep() } catch (_) { } // ignore
              }
            }
          }
        } catch (e) {
          console.warn('notification prime failed', e)
        }
      }
    } else {
      console.log('Notification permission denied:', permission)
      dialog.alert('ブラウザの設定で通知がブロックされています。')
    }
  } catch (e: any) {
    console.error('Notification setup error:', e)
    const errorMsg = e?.message || e?.code || '不明なエラー'
    dialog.alert(`設定に失敗しました: ${errorMsg}`)
  }
}

// 🔔 4. 通知OFF処理 (新規)
const turnOffNotification = async () => {
  try {
    // messagingがサポートされていない環境では何もしない
    if (!messaging) {
      return
    }

    const token = await getToken(messaging, { vapidKey: VAPID_KEY })
    if (token) {
      // DBから削除
      await deleteDoc(doc(db, 'admin_tokens', token))

      // 状態を更新してlocalStorageからも削除
      isNotifyEnabled.value = false
      localStorage.removeItem(NOTIFICATION_STATUS_KEY)
      localStorage.removeItem(NOTIFICATION_TOKEN_KEY)

      console.log('Notification turned off and localStorage cleared')
      dialog.alert('この端末での通知を【OFF】にしました。')
    } else {
      console.warn('No token found for turning off notification')
    }
  } catch (e: any) {
    console.error('Notification turn-off error:', e)
    const errorMsg = e?.message || e?.code || '不明なエラー'
    dialog.alert(`解除に失敗しました: ${errorMsg}`)
  }
}


// 電話番号フォーマット（ハイフン自動補完）
const formatPhoneNumber = (value: string) => {
  // 数字のみ抽出
  const numbers = value.replace(/[^0-9]/g, '')

  // 桁数に応じてフォーマット（早期リターン）
  if (numbers.length <= 3) return numbers

  if (numbers.length <= 6) {
    // 3-3 or 3-4
    return `${numbers.slice(0, 3)}-${numbers.slice(3)}`
  }

  if (numbers.length === 7) {
    // 7桁: 000-0000 (固定電話)
    return `${numbers.slice(0, 3)}-${numbers.slice(3)}`
  }

  if (numbers.length === 8) {
    // 8桁: 0000-0000 (4-4形式)
    return `${numbers.slice(0, 4)}-${numbers.slice(4)}`
  }

  if (numbers.length === 9) {
    // 9桁: 000-000-000 または 0000-0-0000 → 一般的なのは 000-000-000
    return `${numbers.slice(0, 3)}-${numbers.slice(3, 6)}-${numbers.slice(6)}`
  }

  if (numbers.length === 10) {
    // 10桁: 000-000-0000 (携帯/固定)
    // 先頭が090,080,070などなら携帯形式
    if (['090', '080', '070', '050'].includes(numbers.slice(0, 3))) {
      return `${numbers.slice(0, 3)}-${numbers.slice(3, 7)}-${numbers.slice(7)}`
    }
    // 固定電話の場合 (0X-XXXX-XXXX または 0XX-XXX-XXXX)
    return `${numbers.slice(0, 3)}-${numbers.slice(3, 6)}-${numbers.slice(6)}`
  }

  if (numbers.length >= 11) {
    // 11桁: 000-0000-0000 (携帯)
    return `${numbers.slice(0, 3)}-${numbers.slice(3, 7)}-${numbers.slice(7, 11)}`
  }

  return numbers
}

const handlePhoneInput = async (event: Event) => {
  const input = event.target as HTMLInputElement
  newReservation.value.customer_phone = formatPhoneNumber(input.value)
  showNameSuggestions.value = false
  showRecordSuggestions.value = false

  // 顧客サジェスト検索
  const phoneDigits = input.value.replace(/\D/g, '')
  if (phoneDigits.length >= 10) {
    try {
      const customersSnap = await getDocs(collection(db, 'customers'))
      const matches = customersSnap.docs
        .map(doc => ({ id: doc.id, ...doc.data() }))
        .filter((c: any) => {
          const cPhone = (c.phone_number || '').replace(/\D/g, '')
          return cPhone.includes(phoneDigits) && !c.deleted_at
        })
        .slice(0, 5)

      customerSuggestions.value = matches.map((c: any) => ({
        id: c.id,
        name: c.name_kana || '名前なし',
        phone: c.phone_number || '',
        record_number: c.record_number || ''
      }))
      showSuggestions.value = customerSuggestions.value.length > 0
      showNameSuggestions.value = false
    } catch (e) {
      console.error('顧客検索エラー:', e)
    }
  } else {
    customerSuggestions.value = []
    showSuggestions.value = false
    showNameSuggestions.value = false
  }
}

const handleNameInput = async (event: Event) => {
  const input = event.target as HTMLInputElement
  const queryText = input.value.trim().replace(/\s/g, '')

  if (queryText.length < 2) {
    customerSuggestions.value = []
    showNameSuggestions.value = false
    return
  }

  try {
    const customersSnap = await getDocs(collection(db, 'customers'))
    const matches = customersSnap.docs
      .map(doc => ({ id: doc.id, ...doc.data() }))
      .filter((c: any) => !c.deleted_at)
      .filter((c: any) => {
        const nameKana = (c.name_kana || '').replace(/\s/g, '')
        const nameKanji = (c.name_kanji || '').replace(/\s/g, '')
        return nameKana.includes(queryText) || nameKanji.includes(queryText)
      })
      .slice(0, 5)

    customerSuggestions.value = matches.map((c: any) => ({
      id: c.id,
      name: c.name_kana || '名前なし',
      phone: c.phone_number || '',
      record_number: c.record_number || ''
    }))
    showNameSuggestions.value = customerSuggestions.value.length > 0
    showSuggestions.value = false
    showRecordSuggestions.value = false
  } catch (e) {
    console.error('顧客検索エラー:', e)
    customerSuggestions.value = []
    showNameSuggestions.value = false
  }
}

const handleRecordNumberInput = async (event: Event) => {
  const input = event.target as HTMLInputElement
  const queryText = input.value.trim()

  if (queryText.length < 1) {
    customerSuggestions.value = []
    showRecordSuggestions.value = false
    return
  }

  try {
    const customersSnap = await getDocs(collection(db, 'customers'))
    const matches = customersSnap.docs
      .map(doc => ({ id: doc.id, ...doc.data() }))
      .filter((c: any) => !c.deleted_at)
      .filter((c: any) => {
        const recordNumber = c.record_number || ''
        return recordNumber.includes(queryText)
      })
      .slice(0, 5)

    customerSuggestions.value = matches.map((c: any) => ({
      id: c.id,
      name: c.name_kana || '名前なし',
      phone: c.phone_number || '',
      record_number: c.record_number || ''
    }))
    showRecordSuggestions.value = customerSuggestions.value.length > 0
    showSuggestions.value = false
    showNameSuggestions.value = false
  } catch (e) {
    console.error('顧客検索エラー:', e)
    customerSuggestions.value = []
    showRecordSuggestions.value = false
  }
}

// --- CTI着信からの予約登録ハンドラ ---
// 着信情報を保持して「枠選択モード」に入る（フォームは直接開かない）
const handleIncomingCallReservation = async () => {
  const phone = route.query.phone as string | undefined
  const customerId = route.query.customerId as string | undefined
  const customerName = route.query.customerName as string | undefined

  if (phone) {
    // 顧客情報を取得（カルテ番号＋名前。クエリに名前が無い場合の補完も兼ねる）
    let recordNumber = ''
    let resolvedName = customerName || ''
    if (customerId) {
      try {
        const customerDoc = await getDoc(doc(db, 'customers', customerId))
        if (customerDoc.exists()) {
          const data = customerDoc.data()
          recordNumber = data.record_number || ''
          if (!resolvedName) {
            resolvedName = data.name_kanji || data.name_kana || ''
          }
        }
      } catch (e) {
        console.error('顧客情報取得エラー:', e)
      }
    }

    // 着信情報を保持し、タイムラインから確保済み枠を選択するモードに入る
    pendingCallInfo.value = {
      phone,
      customerId: customerId || '',
      customerName: resolvedName,
      recordNumber
    }

    // URLからクエリパラメータを除去（画面リロード時の重複展開防止）
    router.replace({ path: '/admin', query: {} })
  }
}

// URLクエリの変化（着信からの遷移）を監視
watch(
  () => route.query,
  () => {
    handleIncomingCallReservation()
  }
)

const selectCustomer = (customer: { id: string, name: string, phone: string, record_number?: string }) => {
  newReservation.value.customer_id = customer.id
  newReservation.value.customer_name = customer.name
  newReservation.value.customer_phone = customer.phone ? formatPhoneNumber(customer.phone) : ''
  newReservation.value.record_number = customer.record_number || ''
  customerSuggestions.value = []
  showSuggestions.value = false
  showNameSuggestions.value = false
  showRecordSuggestions.value = false
}

// 顧客登録モーダルを開く
const openCustomerModal = () => {
  newCustomer.value = {
    name_kana: '',
    phone_number: '',
    memo: '',
    preferred_category: 'barber',
    is_existing_customer: true
  }
  showCustomerModal.value = true
}

// 顧客を保存
const saveCustomer = async () => {
  if (!newCustomer.value.name_kana) {
    dialog.alert('名前(カナ)は必須です')
    return
  }

  try {
    // 電話番号からハイフンを除去して保存
    const phoneNumberToSave = newCustomer.value.phone_number.replace(/[^0-9]/g, '')

    const customerData = {
      name_kana: newCustomer.value.name_kana,
      phone_number: phoneNumberToSave,
      memo: newCustomer.value.memo || '',
      preferred_category: newCustomer.value.preferred_category,
      is_existing_customer: newCustomer.value.is_existing_customer,
      created_at: Timestamp.now(),
      deleted_at: null
    }

    const docRef = await addDoc(collection(db, 'customers'), customerData)

    // 予約入力モーダルに反映（フォーマット済み）
    newReservation.value.customer_id = docRef.id
    newReservation.value.customer_name = newCustomer.value.name_kana
    newReservation.value.customer_phone = formatPhoneNumber(phoneNumberToSave)
    dialog.alert('顧客を登録しました')
    showCustomerModal.value = false
  } catch (e) {
    console.error('顧客登録エラー:', e)
    dialog.alert('保存に失敗しました')
  }
}

const submitReservation = async () => {
  // バリデーションエラーをリセット
  validationErrors.value = {
    staff: '',
    start_time: '',
    menus: '',
    customer_name: '',
    customer_phone: ''
  }
  showSuggestions.value = false

  // バリデーションチェック
  let hasError = false

  if (!newReservation.value.staff_id) {
    validationErrors.value.staff = '担当スタッフを選択してください'
    hasError = true
  }

  if (!newReservation.value.start_time) {
    validationErrors.value.start_time = '開始日時を入力してください'
    hasError = true
  }

  if (newReservation.value.selectedMenuIds.length === 0) {
    validationErrors.value.menus = 'メニューを選択してください'
    hasError = true
  }

  if (!newReservation.value.customer_name || newReservation.value.customer_name.trim() === '') {
    validationErrors.value.customer_name = '顧客名を入力してください'
    hasError = true
  }

  if (!newReservation.value.customer_phone || newReservation.value.customer_phone.trim() === '') {
    validationErrors.value.customer_phone = '電話番号を入力してください'
    hasError = true
  }

  if (hasError) return

  const startDate = new Date(newReservation.value.start_time)
  const endDate = newReservation.value.end_time ? new Date(newReservation.value.end_time) : new Date(startDate.getTime() + totalMenuDuration.value * 60000)

  // 電話番号からハイフンを除去して保存
  const phoneNumberToSave = newReservation.value.customer_phone.replace(/[^0-9]/g, '')

  const menuItems = selectedMenus.value.map(menu => ({
    title: menu.title,
    duration: menu.duration_min,
    price: getTaxPrice(menu.price)
  }))

  const totalPrice = menuItems.reduce((sum, item) => sum + item.price, 0)
  const totalDuration = menuItems.reduce((sum, item) => sum + item.duration, 0)

  const payload: any = {
    staff_id: newReservation.value.staff_id,
    start_at: Timestamp.fromDate(startDate),
    end_at: Timestamp.fromDate(endDate),
    customer_name: newReservation.value.customer_name,
    customer_phone: phoneNumberToSave,
    menu_items: menuItems,
    total_price: totalPrice,
    total_duration_min: totalDuration,
    source: 'phone', note: newReservation.value.note || '', status: 'confirmed',
    is_block: false // 👈 通常予約として確定保存するため、業務外予定フラグは明示的に解除する
  }

  // customer_idがあれば追加
  if (newReservation.value.customer_id) {
    payload.customer_id = newReservation.value.customer_id
  }
  try {
    if (isEditing.value && editingId.value) {
      await updateDoc(doc(db, 'reservations', editingId.value), payload)
      await dialog.alert('予約を更新しました')
    } else {
      await addDoc(collection(db, 'reservations'), { ...payload, created_at: Timestamp.now() })
      await dialog.alert('予約を追加しました')

      // 🟢 予約登録後、顧客の新規登録確認処理
      if (!newReservation.value.customer_id) {
        try {
          console.log('📝 顧客の重複チェックを実行...')
          // 電話番号と顧客名の組み合わせで重複チェック
          const customersSnap = await getDocs(collection(db, 'customers'))
          const isDuplicate = customersSnap.docs.some(doc => {
            const data = doc.data()
            return data.phone_number === phoneNumberToSave &&
              data.name_kana === newReservation.value.customer_name &&
              !data.deleted_at
          })

          if (!isDuplicate) {
            // 電話番号のみ重複している顧客を検索
            const phoneOnlyDuplicates = customersSnap.docs
              .map(doc => ({ id: doc.id, ...doc.data() }))
              .filter((c: any) => {
                return c.phone_number === phoneNumberToSave &&
                  c.name_kana !== newReservation.value.customer_name &&
                  !c.deleted_at
              })

            // ダイアログメッセージを構築
            let confirmMessage = `以下の顧客情報を登録しますか？\n\n` +
              `お名前: ${newReservation.value.customer_name}\n` +
              `電話番号: ${formatPhoneNumber(phoneNumberToSave)}\n`

            // 電話番号が重複する既存顧客がいる場合は警告を追加
            if (phoneOnlyDuplicates.length > 0) {
              confirmMessage += `\n⚠️ 警告: この電話番号は既に登録されています\n`
              phoneOnlyDuplicates.forEach((customer: any) => {
                confirmMessage += `  既存顧客: ${customer.name_kana} (${formatPhoneNumber(customer.phone_number)})\n`
              })
            }

            confirmMessage += `\n※「OK」で顧客管理に登録、「キャンセル」で予約のみ登録します`

            const shouldRegister = await dialog.confirm(
              confirmMessage,
              '顧客情報の登録確認'
            )

            if (shouldRegister) {
              // 顧客を新規登録
              const customerRef = await addDoc(collection(db, 'customers'), {
                name_kana: newReservation.value.customer_name,
                phone_number: phoneNumberToSave,
                memo: '電話予約にて登録',
                preferred_category: 'barber',
                is_existing_customer: true,
                created_at: Timestamp.now(),
                deleted_at: null
              })
              console.log('✅ 新規顧客を登録しました (ID:', customerRef.id, ')')
            } else {
              console.log('ℹ️ 顧客登録をスキップしました')
            }
          } else {
            console.log('ℹ️ 同じ電話番号と名前の顧客が既に存在します')
          }
        } catch (err) {
          console.error('顧客登録処理エラー:', err)
          // エラーが発生しても予約は完了している
        }
      }
    }
    closeReservationModal()
  } catch (e) { console.error(e); dialog.alert('処理失敗') }
}

const deleteReservation = async (id: string) => {
  const ok = await dialog.confirm('この予約をキャンセルしますか？\n（履歴に残ります）', 'キャンセル確認', 'danger')
  if (!ok) return

  try {
    // 1. 予約データを論理削除（status='cancelled'に変更）
    await updateDoc(doc(db, 'reservations', id), {
      status: 'cancelled',
      cancelled_at: Timestamp.now()
    })

    // 2. 関連するメッセージを「キャンセル扱い」に更新
    const msgQ = query(collection(db, 'messages'), where('reservation_id', '==', id))
    const msgSnap = await getDocs(msgQ)

    msgSnap.forEach(async (d) => {
      await updateDoc(d.ref, {
        is_cancelled: true,
        title: '【キャンセル済】' + d.data().title
      })
    })

    showDetailModal.value = false
    await dialog.alert('予約をキャンセルしました\n履歴からご確認いただけます')

  } catch (e) {
    console.error(e)
    dialog.alert('削除に失敗しました')
  }
}

const restoreReservation = async (res: Reservation) => {
  const ok = await dialog.confirm('この予約を復元しますか？\n（仮予約として復元されます）', '復元確認', 'warning')
  if (!ok) return

  try {
    const startTime = res.start_at.toDate()
    const endTime = res.end_at.toDate()

    const conflictQuery = query(
      collection(db, 'reservations'),
      where('staff_id', '==', res.staff_id),
      where('start_at', '>=', Timestamp.fromDate(new Date(startTime.getTime() - 24 * 60 * 60 * 1000))),
      where('start_at', '<=', Timestamp.fromDate(new Date(endTime.getTime() + 24 * 60 * 60 * 1000)))
    )

    const conflictSnap = await getDocs(conflictQuery)
    const conflicts = conflictSnap.docs
      .map(doc => ({ id: doc.id, ...doc.data() } as Reservation))
      .filter(r => {
        if (r.id === res.id || r.status === 'cancelled') return false
        const rStart = r.start_at.toDate().getTime()
        const rEnd = r.end_at.toDate().getTime()
        const targetStart = startTime.getTime()
        const targetEnd = endTime.getTime()
        return (rStart < targetEnd && rEnd > targetStart)
      })

    if (conflicts.length > 0) {
      const conflict = conflicts[0]!
      const conflictTime = formatTime(conflict.start_at)
      await dialog.alert(
        `指定の時間帯に既に予約が入っています\n\n予約時間: ${conflictTime}\n顧客: ${conflict.customer_name || '不明'}\n\n先に既存の予約を調整してから復元してください`,
        '復元できません'
      )
      return
    }

    await updateDoc(doc(db, 'reservations', res.id), {
      status: 'pending',
      cancelled_at: null
    })

    showDetailModal.value = false
    await dialog.alert('予約を復元しました\n仮予約として登録されました')

  } catch (e) {
    console.error(e)
    dialog.alert('復元に失敗しました')
  }
}

// 🟢 予約確定 (メッセージ作成機能付き)
const approveReservation = async (res: Reservation) => {
  // 🟢 予約内容の確認ダイアログ
  const startDate = res.start_at.toDate()
  const dateStr = startDate.toLocaleString('ja-JP', {
    year: 'numeric',
    month: 'numeric',
    day: 'numeric',
    hour: 'numeric',
    minute: '2-digit',
    weekday: 'short'
  })
  const staffName = getStaffName(res.staff_id)
  const menuList = res.menu_items.map(m => `  ${m.title} (${m.duration}分)${m.price ? ` - ¥${m.price.toLocaleString()}` : ''}`).join('\n')
  const totalPrice = res.total_price ? `¥${res.total_price.toLocaleString()}` : '未設定'
  const totalDuration = res.total_duration_min ? `${res.total_duration_min}分` : '未設定'
  const confirmMessage = `この内容で予約を確定します。\nよろしいでしょうか？\n\n【予約内容】\n日時: ${dateStr}\nお客様: ${res.customer_name}\n担当: ${staffName}\nメニュー:\n${menuList}\n\n合計: ${totalPrice} (${totalDuration})`

  const confirmed = await dialog.open(confirmMessage, { title: '予約確認', type: 'normal', cancelText: 'いいえ', confirmText: 'はい' })
  if (!confirmed) return

  try {
    // 1. ステータス更新
    await updateDoc(doc(db, 'reservations', res.id), { status: 'confirmed' })

    // 2. 顧客へのメッセージ作成 (customer_idがある場合のみ)
    if (res.customer_id) {
      const dateStr = res.start_at.toDate().toLocaleString('ja-JP', { month: 'numeric', day: 'numeric', hour: 'numeric', minute: '2-digit' })

      await addDoc(collection(db, 'messages'), {
        customer_id: res.customer_id,
        reservation_id: res.id,
        title: '予約が確定しました',
        body: `以下のご予約が確定いたしました。\n\n日時: ${dateStr}\nメニュー: ${res.menu_items[0]?.title}\n担当: ${getStaffName(res.staff_id)}\n\nご来店を心よりお待ちしております。`,
        is_read: false,
        created_at: Timestamp.now()
      })
    }

    await dialog.alert('予約を確定し、お客様にお知らせを送りました')
    showDetailModal.value = false
  } catch (e) {
    console.error(e)
    dialog.alert('承認処理に失敗しました')
  }
}

// 予約詳細を開く（履歴取得も行う）
// ※着信からの予約作成モード中は、確保済みの空枠を選択して編集フォームを開く
// ※通常モードでは、業務外予定（時間枠確保）の場合は専用の編集モーダルを開く
const openReservationDetail = async (res: Reservation) => {
  if (pendingCallInfo.value) {
    if (isBlockReservation(res)) {
      await openEditModal(res)
      // 着信情報をフォームにプリセット
      newReservation.value.customer_phone = formatPhoneNumber(pendingCallInfo.value.phone)
      newReservation.value.customer_id = pendingCallInfo.value.customerId
      newReservation.value.customer_name = pendingCallInfo.value.customerName
      newReservation.value.record_number = pendingCallInfo.value.recordNumber
      if (!newReservation.value.note) {
        newReservation.value.note = '【電話受付】'
      }
      pendingCallInfo.value = null
    } else {
      await dialog.alert('この予約枠は既に顧客情報が登録されています。\n【枠】と表示された空の時間枠を選択してください。', '枠の選択')
    }
    return
  }

  // 業務外予定（顧客情報なしの時間枠）は専用の編集モーダルを開く
  if (isBlockReservation(res)) {
    openBlockEditModal(res)
    return
  }

  selectedReservation.value = res
  showDetailModal.value = true
  customerHistory.value = []

  // 顧客IDがある場合のみ履歴を取得
  if (res.customer_id) {
    try {
      // インデックスエラー回避のため単純クエリで取得し、JS側でソート
      const q = query(collection(db, 'reservations'), where('customer_id', '==', res.customer_id))
      const snap = await getDocs(q)
      const list = snap.docs.map(doc => ({ id: doc.id, ...doc.data() })) as Reservation[]
      // 新しい順にソート
      customerHistory.value = list.sort((a, b) => b.start_at.seconds - a.start_at.seconds)
    } catch (e) {
      console.error('履歴取得エラー:', e)
    }
  }
}

// 顧客詳細画面へ遷移
const goToCustomerDetail = () => {
  if (selectedReservation.value?.customer_id) {
    // open_id パラメータを付与して遷移
    router.push(`/admin/customers?open_id=${selectedReservation.value.customer_id}`)
  } else {
    router.push('/admin/customers')
  }
}

// カルテ画面へ遷移
const goToRecords = (customerId: string) => {
  router.push(`/admin/customers/${customerId}/records`)
}

const openEditModal = async (res: Reservation) => {
  // 既存のメニューをマッチング
  const matchedMenuIds = res.menu_items
    .map(item => menus.value.find(m => m.title === item.title)?.id)
    .filter((id): id is string => id !== undefined)

  // カルテ番号を取得（customer_idがある場合）
  let recordNumber = ''
  if (res.customer_id) {
    try {
      const customerDoc = await getDoc(doc(db, 'customers', res.customer_id))
      if (customerDoc.exists()) {
        recordNumber = customerDoc.data().record_number || ''
      }
    } catch (e) {
      console.error('カルテ番号取得エラー:', e)
    }
  }

  newReservation.value = {
    staff_id: res.staff_id,
    start_time: toLocalISOString(res.start_at.toDate()),
    end_time: toLocalISOString(res.end_at.toDate()),
    customer_name: res.customer_name || '',
    customer_phone: formatPhoneNumber(res.customer_phone || ''),
    customer_id: res.customer_id || '',
    record_number: recordNumber,
    selectedMenuIds: matchedMenuIds,
    note: res.note || ''
  }
  isEditing.value = true; editingId.value = res.id; showDetailModal.value = false
  resetMenuFilters()
  showModal.value = true
  customerSuggestions.value = []
  showSuggestions.value = false

  // start_time を監視している watch(updateEndTime) が、メニュー未選択（selectedMenuIds が空）の場合に
  // end_time を空文字でクリアしてしまうため、反映後に確保済みの終了時刻へ再設定する
  await nextTick()
  if (matchedMenuIds.length === 0) {
    newReservation.value.end_time = toLocalISOString(res.end_at.toDate())
  }
}

// --- 業務外予定（時間枠確保）専用の編集処理 ---
// 通常予約フォームと異なり、メニューや顧客情報の入力を必須としない
const openBlockEditModal = (res: Reservation) => {
  const startDate = res.start_at.toDate()
  const endDate = res.end_at.toDate()
  // 既存の時間帯が、その日の営業時間（openHour〜closeHour）と一致するかで「終日」判定
  const isAllDay = startDate.getHours() === openHour.value && startDate.getMinutes() === 0 &&
    endDate.getHours() === closeHour.value && endDate.getMinutes() === 0

  blockEditForm.value = {
    id: res.id,
    staff_id: res.staff_id,
    start_time: toLocalISOString(startDate),
    end_time: toLocalISOString(endDate),
    note: (res.note && res.note !== BLOCK_NOTE) ? res.note : '',
    isAllDay
  }
  showBlockEditModal.value = true
}


const submitBlockEdit = async () => {
  const form = blockEditForm.value
  if (!form.id) return

  if (!form.staff_id) {
    dialog.alert('担当スタッフを選択してください')
    return
  }
  if (!form.start_time || !form.end_time) {
    dialog.alert('開始・終了日時を入力してください')
    return
  }

  // 終日チェック時は、念のため保存直前にも営業時間へ再計算しておく（日付のズレ防止）
  if (form.isAllDay) {
    applyAllDayToBlockForm(new Date(form.start_time))
  }

  const startDate = new Date(form.start_time)
  const endDate = new Date(form.end_time)
  if (endDate <= startDate) {
    dialog.alert('終了日時は開始日時より後に設定してください')
    return
  }

  try {
    await updateDoc(doc(db, 'reservations', form.id), {
      staff_id: form.staff_id,
      start_at: Timestamp.fromDate(startDate),
      end_at: Timestamp.fromDate(endDate),
      note: form.note.trim() || BLOCK_NOTE,
      is_block: true // 👈 業務外予定として確定保存するため、フラグを明示的に立てる
    })
    await dialog.alert('業務外予定を更新しました')
    closeBlockEditModal()
  } catch (e) {
    console.error('業務外予定の更新エラー:', e)
    dialog.alert('更新に失敗しました')
  }
}

const deleteBlockReservation = async () => {
  const form = blockEditForm.value
  if (!form.id) return

  const ok = await dialog.confirm('この業務外予定を削除しますか？', '削除確認', 'danger')
  if (!ok) return

  try {
    await deleteDoc(doc(db, 'reservations', form.id))
    await dialog.alert('業務外予定を削除しました')
    closeBlockEditModal()
  } catch (e) {
    console.error('業務外予定の削除エラー:', e)
    dialog.alert('削除に失敗しました')
  }
}

const getLeftPosition = (startTs: Timestamp) => {
  const date = startTs.toDate()
  let minutesFromOpen = (date.getHours() - openHour.value) * 60 + date.getMinutes()
  if (minutesFromOpen < 0) minutesFromOpen = 0
  const totalOpenMinutes = (closeHour.value - openHour.value) * 60
  return (minutesFromOpen / totalOpenMinutes) * 100
}
const getWidth = (startTs: Timestamp, endTs: Timestamp) => {
  let start = startTs.toDate().getTime(); const end = endTs.toDate().getTime()
  const openTime = new Date(startTs.toDate()); openTime.setHours(openHour.value, 0, 0, 0)
  if (start < openTime.getTime()) start = openTime.getTime()
  const durationMinutes = (end - start) / 60000
  const totalOpenMinutes = (closeHour.value - openHour.value) * 60
  return (durationMinutes / totalOpenMinutes) * 100
}
const onMouseDown = (e: MouseEvent, staffId: string) => {
  isDragging.value = true; dragStaffId.value = staffId
  const rect = (e.currentTarget as HTMLElement).getBoundingClientRect()
  const x = e.clientX - rect.left; dragStartX.value = (x / rect.width) * 100
  const totalMinutes = (closeHour.value - openHour.value) * 60
  const minutes = Math.floor(totalMinutes * (x / rect.width)); const roundedMinutes = Math.floor(minutes / 15) * 15
  const date = new Date(selectedDate.value); date.setHours(openHour.value, roundedMinutes, 0, 0)
  dragStartTime.value = date; dragEndTime.value = new Date(date.getTime() + 15 * 60000)
}
const onMouseMove = (e: MouseEvent) => {
  if (!isDragging.value || !dragStartTime.value) return
  const rect = (e.currentTarget as HTMLElement).getBoundingClientRect()
  const x = e.clientX - rect.left
  const minutes = Math.floor(((closeHour.value - openHour.value) * 60) * (x / rect.width))
  const date = new Date(selectedDate.value); date.setHours(openHour.value, minutes, 0, 0)
  const roundedDate = new Date(Math.ceil(date.getTime() / (900000)) * 900000)
  if (roundedDate > dragStartTime.value) dragEndTime.value = roundedDate
}
const onMouseUp = async () => {
  if (!isDragging.value || !dragStaffId.value || !dragStartTime.value || !dragEndTime.value) { isDragging.value = false; return }
  const staffId = dragStaffId.value
  const startTime = new Date(dragStartTime.value)
  const endTime = new Date(dragEndTime.value)
  isDragging.value = false; dragStaffId.value = null

  // 1. まず時間枠確保をコミット（顧客名は空。後から予約情報を入力できる。is_block=false で「未確定の空枠」として保存）
  let blockId = ''
  try {
    const docRef = await addDoc(collection(db, 'reservations'), {
      staff_id: staffId,
      start_at: Timestamp.fromDate(startTime),
      end_at: Timestamp.fromDate(endTime),
      customer_name: '',
      customer_phone: '',
      menu_items: [],
      total_price: 0,
      total_duration_min: 0,
      source: 'phone',
      note: BLOCK_NOTE,
      status: 'confirmed',
      is_block: false,
      created_at: Timestamp.now()
    })
    blockId = docRef.id
  } catch (e) {
    console.error('時間枠確保エラー:', e)
    dialog.alert('時間枠の確保に失敗しました', 'エラー')
    return
  }

  // 2. 入力フォームを表示するか確認
  if (pendingCallInfo.value) {
    // 着信対応中（枠選択モード）は、従来どおりのダイアログ・分岐を維持する（破壊しない）
    const openForm = await dialog.confirm(
      '時間枠を確保しました。\n続けて予約情報の入力フォームを表示しますか？\n（キャンセルした場合は枠確保のみで、あとから編集できます）',
      '予約情報の入力'
    )
    if (openForm && blockId) {
      const block = dayReservations.value.find(r => r.id === blockId)
      if (block) {
        await openEditModal(block)
      } else {
        // リアルタイム反映前でも開けるようフォールバック
        await openEditModal({
          id: blockId,
          staff_id: staffId,
          start_at: Timestamp.fromDate(startTime),
          end_at: Timestamp.fromDate(endTime),
          menu_items: [],
          status: 'confirmed',
          customer_name: '',
          customer_phone: '',
          note: BLOCK_NOTE
        })
      }
      // 着信対応中であれば、確保した枠に着信の顧客情報をプリセットする
      newReservation.value.customer_phone = formatPhoneNumber(pendingCallInfo.value.phone)
      newReservation.value.customer_id = pendingCallInfo.value.customerId
      newReservation.value.customer_name = pendingCallInfo.value.customerName
      newReservation.value.record_number = pendingCallInfo.value.recordNumber
      if (!newReservation.value.note) {
        newReservation.value.note = '【電話受付】'
      }
      pendingCallInfo.value = null
    } else if (!openForm) {
      // 着信対応の枠選択モード中にキャンセルした場合は、オーバーレイ/吹き出しを解除する
      pendingCallInfo.value = null
    }
    return
  }

  // 通常のドラッグ操作（着信対応中ではない）の場合は、
  // 「予約を登録する」か「業務外予定にする」か「予約枠の確保のみ」かを選択させる（業務外予定選択時はメモも同時入力可能）
  const registerAsReservation = await dialog.open(
    '時間枠を確保しました。\nこの枠をどちらで使用しますか？\n（業務外予定の場合は、下の欄に予定内容を入力できます）\n（ダイアログ外をクリックした場合は、予約枠の確保のみを行います）',
    {
      title: '枠の利用方法を選択',
      type: 'normal',
      cancelText: '業務外予定にする',
      confirmText: '予約を登録する',
      thirdText: '予約枠の確保のみ',
      showMemoInput: true,
      memoPlaceholder: '例：会議、休憩、来客対応 など'
    }
  )
  if (registerAsReservation === 'skip') {
    // 予約枠の確保のみ（ダイアログ外クリックも同様）：これ以上の処理は不要
    return
  }
  if (registerAsReservation && blockId) {
    const block = dayReservations.value.find(r => r.id === blockId)
    if (block) {
      await openEditModal(block)
    } else {
      // リアルタイム反映前でも開けるようフォールバック
      await openEditModal({
        id: blockId,
        staff_id: staffId,
        start_at: Timestamp.fromDate(startTime),
        end_at: Timestamp.fromDate(endTime),
        menu_items: [],
        status: 'confirmed',
        customer_name: '',
        customer_phone: '',
        note: BLOCK_NOTE
      })
    }
  } else if (!registerAsReservation && blockId) {
    // 業務外予定にする場合、ダイアログで入力されたメモを時間枠の note として保存し、is_block フラグを立てる
    const memo = dialog.memoInput.trim()
    try {
      await updateDoc(doc(db, 'reservations', blockId), {
        is_block: true,
        ...(memo ? { note: memo } : {})
      })
    } catch (e) {
      console.error('業務外予定の保存に失敗しました:', e)
    }
  }
}

const formatTime = (ts: Timestamp) => { const d = ts.toDate(); return `${d.getHours()}:${String(d.getMinutes()).padStart(2, '0')}` }
const formatDate = (ts: Timestamp) => { const d = ts.toDate(); return `${d.getMonth() + 1}/${d.getDate()}` }
const getStaffName = (id: string) => staffs.value.find(s => s.id === id)?.name || '未定'
const getStaffColor = (id: string) => staffs.value.find(s => s.id === id)?.color || '#3498db'
const getContrastTextColor = (hex: string) => {
  const m = hex.replace('#', '')
  const full = m.length === 3 ? m.split('').map(c => c + c).join('') : m
  const r = parseInt(full.substring(0, 2), 16) || 0
  const g = parseInt(full.substring(2, 4), 16) || 0
  const b = parseInt(full.substring(4, 6), 16) || 0
  const luminance = (0.299 * r + 0.587 * g + 0.114 * b) / 255
  return luminance > 0.6 ? '#333333' : '#ffffff'
}
const getStaffBadgeStyle = (id: string) => {
  const color = getStaffColor(id)
  return { backgroundColor: color, color: getContrastTextColor(color), border: `1px solid ${color}` }
}
const toLocalISOString = (date: Date) => {
  const pad = (n: number) => n < 10 ? '0' + n : n
  return date.getFullYear() + '-' + pad(date.getMonth() + 1) + '-' + pad(date.getDate()) + 'T' + pad(date.getHours()) + ':' + pad(date.getMinutes())
}
const formatDateJP = (d: Date) => { const days = ['日', '月', '火', '水', '木', '金', '土']; return `${d.getFullYear()}年 ${d.getMonth() + 1}月 ${d.getDate()}日 (${days[d.getDay()]})` }
const formatDateShort = (d: Date) => { const days = ['日', '月', '火', '水', '木', '金', '土']; const y = d.getFullYear(); const m = String(d.getMonth() + 1).padStart(2, '0'); const day = String(d.getDate()).padStart(2, '0'); return `${y}/${m}/${day} (${days[d.getDay()]})`; }
const getDragBarStyle = computed(() => {
  if (!dragStartTime.value || !dragEndTime.value) return {}
  const start = dragStartTime.value.getTime(); const end = dragEndTime.value.getTime()
  const totalOpenMinutes = (closeHour.value - openHour.value) * 60 * 60000
  const openTime = new Date(dragStartTime.value); openTime.setHours(openHour.value, 0, 0, 0)
  const left = ((start - openTime.getTime()) / totalOpenMinutes) * 100
  const width = ((end - start) / totalOpenMinutes) * 100
  return { left: `${left}%`, width: `${width}%` }
})
const getTooltipText = (res: Reservation) => {
  if (isEmptySlotReservation(res)) {
    let text = `【時間枠確保】\n${formatTime(res.start_at)} - ${formatTime(res.end_at)}\n（予約情報は未入力です。クリックして編集できます）`
    if (res.note) text += `\n📝 ${res.note}`
    return text
  }
  const sourceType = res.source === 'phone' ? '【電話】' : '【WEB】'
  const statusText = res.status === 'pending' ? '【仮予約】' : ''
  let text = `${statusText}${sourceType}\n${formatTime(res.start_at)} - ${formatTime(res.end_at)}\n${res.menu_items[0]?.title}\n${res.customer_name || '名称未設定'}`
  if (res.note) text += `\n📝 ${res.note}`
  return text
}
const getReservationClass = (res: Reservation) => {
  if (isEmptySlotReservation(res)) return 'res-block'
  if (res.status === 'pending') return 'res-pending'
  return res.source === 'phone' ? 'res-phone' : 'res-web'
}
const getReservationStyle = (res: Reservation) => {
  const baseColor = getStaffColor(res.staff_id)
  if (isEmptySlotReservation(res)) {

    return {
      backgroundColor: '#9aa5ad',
      backgroundImage: 'repeating-linear-gradient(45deg, transparent, transparent 5px, rgba(255, 255, 255, 0.25) 5px, rgba(255, 255, 255, 0.25) 10px)',
      border: '1px dashed #6c7a83'
    }
  }
  if (res.status === 'pending') {
    return {
      backgroundColor: baseColor,
      backgroundImage: 'repeating-linear-gradient(45deg, transparent, transparent 5px, rgba(255, 255, 255, 0.2) 5px, rgba(255, 255, 255, 0.2) 10px)',
      border: `1px solid ${baseColor}`
    }
  }
  return {
    backgroundColor: baseColor
  }
}
// ミニカレンダーに表示中の年月（selectedDateの日とは独立して月送り・年送りできるようにする）
const calendarViewDate = ref(new Date(selectedDate.value.getFullYear(), selectedDate.value.getMonth(), 1))

// selectedDateが（日送りや「今日」ボタンなどで）変わったら、表示中の月もそれに追従させる
watch(selectedDate, (nv) => {
  if (nv.getFullYear() !== calendarViewDate.value.getFullYear() || nv.getMonth() !== calendarViewDate.value.getMonth()) {
    calendarViewDate.value = new Date(nv.getFullYear(), nv.getMonth(), 1)
  }
})

const calendarViewLabel = computed(() => `${calendarViewDate.value.getFullYear()}年 ${calendarViewDate.value.getMonth() + 1}月`)

// helper: compare two Date objects by date only (ignore time)
const isSameDateOnly = (a: Date, b: Date) => a.getFullYear() === b.getFullYear() && a.getMonth() === b.getMonth() && a.getDate() === b.getDate()

const changeCalendarMonth = (diff: number) => {
  const d = new Date(calendarViewDate.value)
  d.setMonth(d.getMonth() + diff)
  calendarViewDate.value = d
}
const changeCalendarYear = (diff: number) => {
  const d = new Date(calendarViewDate.value)
  d.setFullYear(d.getFullYear() + diff)
  calendarViewDate.value = d
}

const calendarDays = computed(() => {
  const year = calendarViewDate.value.getFullYear(); const month = calendarViewDate.value.getMonth()
  const firstDay = new Date(year, month, 1); const lastDay = new Date(year, month + 1, 0)
  const days = []
  for (let i = 0; i < firstDay.getDay(); i++) days.push({ day: '', isCurrentMonth: false })
  for (let d = 1; d <= lastDay.getDate(); d++) {
    const dateStr = `${year}-${String(month + 1).padStart(2, '0')}-${String(d).padStart(2, '0')}`
    const dateObj = new Date(year, month, d)
    const isHoliday = shopConfig.value.holiday_weekdays?.includes(dateObj.getDay()) || shopConfig.value.closed_dates?.includes(dateStr)
    const isSelected = isSameDateOnly(dateObj, selectedDate.value)
    days.push({ day: d, dateStr, isCurrentMonth: true, isHoliday, isSelected })
  }
  return days
})

// group left-side list by date and put selectedDate group first
const groupedByDate = computed(() => {
  const groups: Record<string, Reservation[]> = {}
  listReservations.value.forEach(r => {
    const d = r.start_at.toDate()
    const key = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`
    if (!groups[key]) groups[key] = []
    groups[key].push(r)
  })

  // sort reservations in each group by start time
  for (const k in groups) {
    groups[k]!.sort((a, b) => a.start_at.seconds - b.start_at.seconds)
  }

  // order keys ascending (parse YYYY-MM-DD to local Date safely)
  const parseKeyToDate = (k: string) => {
    const parts = k.split('-')
    const y = Number(parts[0] || 0)
    const m = Number(parts[1] || 1)
    const d = Number(parts[2] || 1)
    return new Date(y, m - 1, d)
  }
  const keys = Object.keys(groups).sort((a, b) => parseKeyToDate(a).getTime() - parseKeyToDate(b).getTime())

  // ensure selectedDate group always shows at top (even if empty)
  const sel = new Date(selectedDate.value); sel.setHours(0, 0, 0, 0)
  const selKey = `${sel.getFullYear()}-${String(sel.getMonth() + 1).padStart(2, '0')}-${String(sel.getDate()).padStart(2, '0')}`
  if (!groups[selKey]) groups[selKey] = []
  const result: { key: string; date: Date; items: Reservation[] }[] = []
  // push selected date (now guaranteed to exist) first
  result.push({ key: selKey, date: parseKeyToDate(selKey), items: groups[selKey] })
  keys.forEach(k => {
    if (k === selKey) return
    result.push({ key: k, date: parseKeyToDate(k), items: groups[k] || [] })
  })

  return result
})
const selectCalendarDate = (day: any) => {
  if (!day.isCurrentMonth) return
  const parts = String(day.dateStr).split('-').map(Number)
  const y = parts[0] ?? 1970
  const m = parts[1] ?? 1
  const d = parts[2] ?? 1
  selectedDate.value = new Date(y, m - 1, d)
}

// load more days into the left-list window (incrementally)
const loadMoreDays = (days = 30) => {
  listWindowDays.value += days
  initData(false)
}

// 履歴表示期間を延長
const loadMoreHistoryDays = (days = 30) => {
  historyDays.value += days
  fetchHistoryReservations()
}

onMounted(async () => {
  initData()
  // 着信履歴の顧客照合用に顧客一覧を一度だけ取得
  fetchCustomersOnce()
  // try to preload the chime buffer for lower-latency playback
  preloadChime()
  // 通知状態を確認・復元
  await checkNotificationStatus()

  // 着信クエリパラメータがあるかチェックしてモーダル起動
  handleIncomingCallReservation()

  // Register a single foreground onMessage handler for FCM so admin sees alerts
  // even when they're viewing a different date. Keep unregister function in module scope.
  if (!unregisterFcmOnMessage) {
    const fcmHandler = (payload: any) => {
      console.log('Foreground FCM message received', payload)
      try {
        const title = payload.notification?.title || payload.data?.title
        const body = payload.notification?.body || payload.data?.body
        // dedupe: if payload contains reservationId and it's recently handled, skip
        const reservationId = payload?.data?.reservationId || payload?.data?.reservation_id
        if (reservationId && isRecentlyNotified(reservationId)) {
          console.log('Skipping duplicate notification for', reservationId)
          return
        }

        if (title || body) {
          playChime().then(() => console.log('チャイム再生成功 (fcm)')).catch(e => {
            console.warn('チャイム再生失敗 (fcm)', e)
            playFallbackBeep()
          })

          dialog.alert(body || '', title || 'お知らせ')
          if (reservationId) addRecentlyNotified(reservationId)
        }
      } catch (e) {
        console.error('Foreground message processing failed', e)
      }
    }

    try {
      // messagingがサポートされている環境のみでonMessageを登録
      if (messaging) {
        unregisterFcmOnMessage = onMessage(messaging, fcmHandler) as unknown as () => void
      }
    } catch (e) {
      console.warn('onMessage registration failed', e)
    }
  }
})

onUnmounted(() => {
  try { if (unsubscribeDay) unsubscribeDay() } catch (_) { }
  try { if (unsubscribeList) unsubscribeList() } catch (_) { }
  try { if (unsubscribeHistory) unsubscribeHistory() } catch (_) { }
  try { if (unregisterFcmOnMessage) unregisterFcmOnMessage() } catch (_) { }
})

// Excel出力関数
const exportReservationsToExcel = async () => {
  try {
    // 左パネルと同じ表示期間の予約を取得（selectedDateから30日分）
    const startDate = new Date(selectedDate.value)
    startDate.setHours(0, 0, 0, 0)

    const endDate = new Date(startDate)
    endDate.setDate(endDate.getDate() + listWindowDays.value)
    endDate.setHours(23, 59, 59, 999)

    const reservationsRef = collection(db, 'reservations')
    const q = query(
      reservationsRef,
      where('start_at', '>=', Timestamp.fromDate(startDate)),
      where('start_at', '<=', Timestamp.fromDate(endDate)),
      orderBy('start_at', 'asc')
    )
    const snapshot = await getDocs(q)

    if (snapshot.empty) {
      dialog.alert('出力する予約がありません', '予約データなし')
      return
    }

    const reservations: Reservation[] = []
    snapshot.forEach((doc) => {
      reservations.push({ id: doc.id, ...doc.data() } as Reservation)
    })

    // 日付ごとにグループ化
    const groupedByDate = new Map<string, Reservation[]>()
    reservations.forEach((res) => {
      const date = res.start_at.toDate()
      const dateKey = `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}-${String(date.getDate()).padStart(2, '0')}`
      if (!groupedByDate.has(dateKey)) {
        groupedByDate.set(dateKey, [])
      }
      groupedByDate.get(dateKey)!.push(res)
    })

    // 営業時間の取得
    const businessHours = getBusinessHoursForDate(shopConfig.value, startDate) ?? shopConfig.value.business_hours
    const startMinutes = timeStringToMinutes(businessHours.start)
    const endMinutes = timeStringToMinutes(businessHours.end)

    // 15分単位の時間枠を生成 (例: 09:00, 09:15, 09:30...)
    const timeSlots: string[] = []
    for (let minutes = startMinutes; minutes < endMinutes; minutes += 15) {
      timeSlots.push(minutesToTimeString(minutes))
    }
    timeSlots.push(minutesToTimeString(endMinutes))

    // Excelデータ作成（横軸=時間、縦軸=項目）
    const worksheetData: any[] = []
    const cellStyles: { row: number; col: number; style: any }[] = []
    let currentRow = 0

    // 日付ごとに処理
    const sortedDates = Array.from(groupedByDate.keys()).sort()
    sortedDates.forEach((dateKey, dateIndex) => {
      const dateReservations = groupedByDate.get(dateKey)!
      const dateObj = new Date(dateKey)
      const days = ['日', '月', '火', '水', '木', '金', '土']
      const dateHeader = `${dateObj.getFullYear()}年${dateObj.getMonth() + 1}月${dateObj.getDate()}日(${days[dateObj.getDay()]})`

      // 日付ヘッダー行を追加
      if (dateIndex > 0) {
        worksheetData.push([]) // 前の日付との間に空行
        currentRow++
      }
      worksheetData.push([dateHeader])
      currentRow++

      // ヘッダー行：項目名 + 各時間枠
      const headerRow = ['時間', ...timeSlots]
      worksheetData.push(headerRow)
      const headerRowIndex = currentRow
      currentRow++

      // 各時間枠の予約データを収集（開始時間のみ記録）
      const timeSlotData = new Map<string, {
        reservation: Reservation | null;
        isStart: boolean;
        customerName: string;
        phone: string;
        staff: string;
        menu: string;
        note: string
      }>()

      // 予約ごとに開始時間と終了時間を特定
      dateReservations.forEach((res) => {
        const resStart = res.start_at.toDate()
        const resEnd = res.end_at.toDate()

        // 開始時間に最も近い時間枠を見つける
        let startSlotIndex = -1
        let endSlotIndex = -1

        timeSlots.forEach((slot, index) => {
          const [slotHour, slotMinute] = slot.split(':').map(Number) as [number, number]
          const slotTime = new Date(dateObj)
          slotTime.setHours(slotHour, slotMinute, 0, 0)

          // 開始時間の時間枠を特定
          if (resStart.getHours() === slotHour && resStart.getMinutes() === slotMinute) {
            startSlotIndex = index
          }

          // 終了時間の時間枠を特定
          if (resEnd <= new Date(slotTime.getTime() + 15 * 60 * 1000)) {
            if (endSlotIndex === -1) {
              endSlotIndex = index
            }
          }
        })

        // 各時間枠に対してデータを設定
        timeSlots.forEach((slot, index) => {
          const isStartSlot = index === startSlotIndex
          const isInRange = index >= startSlotIndex && index <= endSlotIndex && startSlotIndex !== -1

          if (isInRange && !timeSlotData.has(slot)) {
            timeSlotData.set(slot, {
              reservation: res,
              isStart: isStartSlot,
              customerName: isStartSlot ? (res.customer_name || '名称未設定') : '',
              phone: isStartSlot ? (res.customer_phone || '') : '',
              staff: isStartSlot ? getStaffName(res.staff_id) : '',
              menu: isStartSlot ? res.menu_items.map(m => m.title).join(', ') : '',
              note: isStartSlot ? (res.note || '') : ''
            })
          }
        })
      })

      // 各項目行を作成
      const customerNameRow = ['顧客名', ...timeSlots.map(slot => timeSlotData.get(slot)?.customerName || '')]
      const phoneRow = ['電話番号', ...timeSlots.map(slot => timeSlotData.get(slot)?.phone || '')]
      const staffRow = ['スタッフ', ...timeSlots.map(slot => timeSlotData.get(slot)?.staff || '')]
      const menuRow = ['メニュー', ...timeSlots.map(slot => timeSlotData.get(slot)?.menu || '')]
      const noteRow = ['備考', ...timeSlots.map(slot => timeSlotData.get(slot)?.note || '')]

      const customerNameRowIndex = currentRow
      worksheetData.push(customerNameRow)
      currentRow++
      worksheetData.push(phoneRow)
      currentRow++
      worksheetData.push(staffRow)
      currentRow++
      worksheetData.push(menuRow)
      currentRow++
      worksheetData.push(noteRow)
      currentRow++

      // セルのスタイルを設定
      timeSlots.forEach((slot, colIndex) => {
        const slotData = timeSlotData.get(slot)
        const excelCol = colIndex + 1 // 0列目は項目名なので+1

        // 奇数・偶数列の色分け（薄いストライプ）
        const isOddColumn = (colIndex + 1) % 2 === 1
        const stripeBgColor = isOddColumn ? 'F9F9F9' : 'FFFFFF'

        // 予約がある場合は薄いグレーで塗りつぶし
        const bgColor = slotData?.reservation ? 'E8E8E8' : stripeBgColor

        // 各項目行のセルにスタイルを適用
        for (let rowOffset = 0; rowOffset < 5; rowOffset++) {
          cellStyles.push({
            row: customerNameRowIndex + rowOffset,
            col: excelCol,
            style: {
              fill: {
                fgColor: { rgb: bgColor }
              }
            }
          })
        }
      })
    })

    const workbook = new ExcelJS.Workbook()
    const worksheet = workbook.addWorksheet('予約一覧')
    worksheet.addRows(worksheetData)

    // 列幅の設定（時間枠の数に応じて）
    const colWidths = [{ width: 12 }] // 最初の列（項目名）
    timeSlots.forEach(() => {
      colWidths.push({ width: 15 }) // 各時間枠の列
    })
    worksheet.columns = colWidths

    // セルスタイルを適用
    cellStyles.forEach(({ row, col, style }) => {
      const cell = worksheet.getCell(row + 1, col + 1)
      cell.fill = {
        type: 'pattern',
        pattern: 'solid',
        fgColor: { argb: `FF${style.fill.fgColor.rgb}` }
      }
    })

    // ファイル名を生成（表示期間の開始日）
    const fileName = `予約一覧_${startDate.getFullYear()}${String(startDate.getMonth() + 1).padStart(2, '0')}${String(startDate.getDate()).padStart(2, '0')}.xlsx`

    // ファイルをダウンロード
    await downloadWorkbook(workbook, fileName)

    dialog.alert(`${reservations.length}件の予約をExcelに出力しました`, '出力完了')
  } catch (error) {
    console.error('Excel出力エラー:', error)
    dialog.alert('Excelの出力中にエラーが発生しました', 'エラー')
  }
}
</script>

<template>
  <div class="admin-container">
    <!-- 着信からの予約作成: 枠選択モード中、タイムライン以外を暗くするオーバーレイ -->
    <div v-if="pendingCallInfo" class="page-dim-overlay"></div>

    <header class="admin-header">
      <div class="header-left">
        <h2>予約管理ダッシュボード</h2>
      </div>
      <div class="header-right">
        <button @click="toggleNotification" class="notify-btn" :class="{ 'active': isNotifyEnabled }">
          {{ isNotifyEnabled ? '🔕 通知OFFにする' : '🔔 通知ONにする' }}
        </button>
        <button @click="exportReservationsToExcel" class="export-btn" title="当日から未来の予約をExcelに出力">📥 Excel出力</button>
        <button @click="router.push('/admin/customers')" class="nav-link-btn">👥 顧客管理</button>
        <button @click="router.push('/admin/incoming-calls')" class="nav-link-btn">📞 着信履歴</button>
        <button @click="router.push('/admin/sales')" class="nav-link-btn">📊 売上分析</button>
        <div class="status-badge">🟢 リアルタイム接続中</div>
        <button @click="$router.push('/admin/settings')" class="settings-link-btn">⚙ 設定</button>
      </div>
    </header>

    <div v-if="loading" class="loading">Loading...</div>

    <div v-else class="admin-body">

      <div class="panel-left" :class="{ collapsed: !isSidebarOpen }">
        <div class="panel-header">
          <template v-if="isSidebarOpen">
            <div style="display:flex;align-items:center;gap:8px;">
              <h3 style="margin:0">予約リスト</h3>
              <button class="today-btn" style="padding:0.25rem 0.6rem;font-size:0.8rem;height:auto;"
                @click="selectedDate = new Date()">📅 本日の予約</button>
            </div>
            <button class="toggle-btn" @click="isSidebarOpen = false" title="閉じる">◀</button>
          </template>
          <div v-else class="collapsed-content" @click="isSidebarOpen = true">
            <button class="toggle-btn open">▶</button>
            <span class="vertical-text">予約リスト</span>
          </div>
        </div>
        <div v-if="isSidebarOpen" class="kanban-list-container">
          <div class="kanban-list">
            <div v-for="group in groupedByDate" :key="group.key" class="date-group">
              <div class="date-group-header" :class="{ 'selected-group': isSameDateOnly(group.date, selectedDate) }">{{
                formatDateJP(group.date) }}</div>
              <transition-group name="list">
                <div v-for="res in group.items" :key="res.id" class="kanban-card" :class="getReservationClass(res)"
                  @click="openReservationDetail(res)">
                  <div class="card-left">
                    <div class="time-box">
                      <span class="time">{{ formatTime(res.start_at) }}<span
                          v-if="!isSameDateOnly(res.start_at.toDate(), selectedDate)"
                          style="font-size:0.7rem;color:#666;margin-left:6px">{{ formatDate(res.start_at)
                          }}</span></span>
                      <span v-if="res.status === 'pending'" class="status-icon-pending">未</span>
                      <span v-else class="source-icon">{{ res.source === 'phone' ? '📞' : '🌐' }}</span>
                    </div>
                  </div>
                  <div class="details">
                    <div class="menu-title">{{ res.menu_items[0]?.title }}</div>
                    <div class="customer-info">
                      <div v-if="res.customer_name" class="c-row"><span class="icon">👤</span> <span class="customer-name-text">{{ res.customer_name }}</span>
                      </div>
                    </div>
                    <div class="staff-badge" :style="getStaffBadgeStyle(res.staff_id)">担当: {{ getStaffName(res.staff_id) }}</div>
                  </div>
                </div>
              </transition-group>
              <p v-if="group.items.length === 0" style="margin-left:8px;color:#777;font-size:0.85rem">この日の予約はありません</p>
            </div>
            <div class="list-footer"
              style="display:flex;align-items:center;justify-content:space-between;margin-top:0.5rem">
              <div style="font-size:0.85rem;color:#666">表示期間: {{ formatDateShort(selectedDate) }} 〜
                {{ formatDateShort(new Date(new Date(selectedDate).getTime() + (listWindowDays * 24 * 3600 * 1000))) }}
              </div>
              <div>
                <button class="load-more-btn" @click="loadMoreDays(30)">さらに30日を読み込む</button>
              </div>
            </div>
            <p v-if="groupedByDate.length === 0" class="no-data">予約はありません</p>
          </div>
        </div>
      </div>

      <div class="panel-right">
        <div class="calendar-bar">
          <button class="date-nav-btn" @click="changeDate(-1)">◀ 前日</button>
          <div class="calendar-dropdown-wrapper">
            <div class="current-date"><span class="date-text">{{ formatDateJP(selectedDate) }}</span></div>
            <div class="mini-calendar-popup" @click.stop>
              <div class="calendar-nav">
                <!-- <button type="button" class="calendar-nav-btn" title="前年" @click="changeCalendarYear(-1)">«</button> -->
                <button type="button" class="calendar-nav-btn-month" title="前の月" @click="changeCalendarMonth(-1)">◀ 前月</button>
                <span class="calendar-nav-label">{{ calendarViewLabel }}</span>
                <button type="button" class="calendar-nav-btn-month" title="次の月" @click="changeCalendarMonth(1)">翌月 ▶</button>
                <!-- <button type="button" class="calendar-nav-btn" title="翌年" @click="changeCalendarYear(1)">»</button> -->
              </div>
              <div class="calendar-grid">
                <div class="day-label" v-for="d in ['日', '月', '火', '水', '木', '金', '土']" :key="d">{{ d }}</div>
                <div v-for="(day, idx) in calendarDays" :key="idx" class="day-cell"
                :class="{ 'is-holiday': day.isHoliday, 'is-selected': day.isSelected, 'empty': !day.isCurrentMonth }"
                @click="selectCalendarDate(day)">{{ day.day }}</div>
              </div>
            </div>
            <button class="today-btn-cal" @click="selectedDate = new Date()">今日に戻る</button>
          </div>
          <button class="date-nav-btn" @click="changeDate(1)">翌日 ▶</button>
        </div>

        <!-- 着信からの予約作成: 枠選択モードの案内（通常フロー内に配置し、overflowでクリップされないようにする） -->
        <div v-if="pendingCallInfo" class="call-select-bubble">
          <span>
            📞 タイムライン上の <strong>【枠】</strong>（時間枠確保）を選択してください
            <template v-if="pendingCallInfo.customerName">（{{ pendingCallInfo.customerName }} 様）</template>
          </span>
          <button class="banner-cancel-btn" @click="pendingCallInfo = null">キャンセル</button>
        </div>

        <div class="timeline-container" :class="{ 'is-slot-selecting': pendingCallInfo }">
          <div class="timeline-header">
            <div class="staff-header-cell"></div>
            <div class="time-scale">
              <div v-for="label in timeLabels" :key="label" class="time-label-cell">{{ label }}</div>
            </div>
          </div>
          <div class="timeline-body" @mouseleave="isDragging = false">
            <div v-for="staff in staffs" :key="staff.id" class="staff-row">
              <div class="staff-cell">{{ staff.name }}</div>
              <div class="timeline-cell" @mousedown="onMouseDown($event, staff.id)" @mousemove="onMouseMove"
                @mouseup="onMouseUp">
                <div class="grid-lines">
                  <div v-for="label in timeLabels" :key="label" class="grid-line"></div>
                </div>
                <transition-group name="fade">
                  <template v-for="res in dayReservations" :key="res.id">
                    <div v-if="res.staff_id === staff.id" class="reservation-bar" :class="getReservationClass(res)"
                      :style="{ ...getReservationStyle(res), left: `${getLeftPosition(res.start_at)}%`, width: `${getWidth(res.start_at, res.end_at)}%` }"
                      :title="getTooltipText(res)" @mousedown.stop @click.stop="openReservationDetail(res)">
                      <span class="bar-text">
                        <span v-if="res.status === 'pending'">【未】</span>
                        <span v-else-if="isEmptySlotReservation(res) && !(res.note && res.note !== BLOCK_NOTE)">【枠】</span>
                        <span v-else-if="isEmptySlotReservation(res) && res.note && res.note !== BLOCK_NOTE">【予定あり】</span>
                        <template v-if="isEmptySlotReservation(res)">
                          <template v-if="res.note && res.note !== BLOCK_NOTE">
                            <span class="bar-memo-text">📝 {{ res.note }}</span>
                          </template>
                          <template v-else>
                            時間枠確保
                          </template>
                        </template>
                        <template v-else>
                          {{ res.menu_items[0]?.title }}
                          <span class="bar-customer-name">{{ getReservationDisplayName(res) }}</span>
                        </template>
                      </span>
                    </div>
                  </template>
                </transition-group>
                <div v-if="isDragging && dragStaffId === staff.id" class="drag-preview-bar" :style="getDragBarStyle">
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- 着信履歴セクション（デフォルト全件・トグルで当日のみに切替可、既定で開く） -->
        <div class="history-section">
          <div class="history-header incoming-header">
            <button @click="showIncomingCalls = !showIncomingCalls" class="history-toggle-btn">
              <span class="toggle-icon">{{ showIncomingCalls ? '▼' : '▶' }}</span>
              <h3 style="margin: 0;">📞 着信履歴（{{ incomingFilterMode === 'day' ? formatDateJP(selectedDate) : '全件' }}）</h3>
              <span class="history-count">{{ incomingCalls.length }}件</span>
            </button>
            <div class="incoming-filter-toggle">
              <button :class="['filter-toggle-btn', { active: incomingFilterMode === 'all' }]"
                @click="toggleIncomingFilter('all')">全件</button>
              <button :class="['filter-toggle-btn', { active: incomingFilterMode === 'day' }]"
                @click="toggleIncomingFilter('day')">当日のみ</button>
            </div>
            <button @click="router.push('/admin/incoming-calls')" class="incoming-calls-link-btn">
              着信履歴画面へ →
            </button>
          </div>

          <div
            v-if="showIncomingCalls"
            class="incoming-list-resize-handle"
            title="ドラッグして高さを変更"
            @pointerdown.prevent="startIncomingResize"
          >
            <span class="resize-grip"></span>
          </div>

          <transition name="slide-down">
            <div v-if="showIncomingCalls" class="history-content">
              <div v-if="incomingCalls.length === 0" class="no-data">
                {{ incomingFilterMode === 'day' ? 'この日の着信はありません' : '着信履歴がありません' }}
              </div>

              <template v-else>
                <div class="incoming-call-list" :style="incomingListStyle">
                  <div v-for="call in incomingCalls" :key="call.id" class="incoming-call-card">
                    <div class="call-info">
                      <span v-if="incomingFilterMode === 'all'" class="call-date">{{ formatCallDate(call.createdAt) }}</span>
                      <span class="call-time">{{ formatCallTime(call.createdAt) }}</span>
                      <span class="call-phone">{{ call.phoneNumber || '(番号なし)' }}</span>
                      <template v-if="findCustomerForCall(call.phoneNumber)">
                        <span class="call-customer clickable" @click="openCustomerDetailModal(findCustomerForCall(call.phoneNumber)!.id)">
                          {{ findCustomerForCall(call.phoneNumber)?.name_kanji || '-' }}
                          <span class="call-kana">{{ findCustomerForCall(call.phoneNumber)?.name_kana }}</span>
                        </span>
                      </template>
                      <span v-else class="call-unknown">未登録</span>
                    </div>
                    <button class="reserve-btn" @click="createReservationFromCall(call)">📝 予約作成</button>
                  </div>
                </div>
              </template>
            </div>
          </transition>
        </div>

        <!-- 予約履歴セクション -->
        <div class="history-section">
          <div class="history-header">
            <button @click="showHistory = !showHistory" class="history-toggle-btn">
              <span class="toggle-icon">{{ showHistory ? '▼' : '▶' }}</span>
              <h3 style="margin: 0;">📋 予約履歴（確定・キャンセル済み）</h3>
              <span class="history-count">{{ historyReservations.length }}件</span>
            </button>
          </div>

          <transition name="slide-down">
            <div v-if="showHistory" class="history-content">
              <div class="history-info">
                <p>過去{{ historyDays }}日間の確定・キャンセル済み予約を表示しています</p>
                <button class="load-more-btn" @click="loadMoreHistoryDays(30)">さらに30日を読み込む</button>
              </div>

              <div v-if="historyReservations.length === 0" class="no-data">
                履歴はありません
              </div>

              <div v-else class="history-list-scroll">
                <div class="history-list">
                  <div v-for="res in historyReservations" :key="res.id" class="history-card"
                    :class="{ 'cancelled': res.status === 'cancelled' }" @click="openReservationDetail(res)">
                    <div class="history-card-header">
                      <span class="history-date">{{ formatDateJP(res.start_at.toDate()) }}</span>
                      <span class="history-time">{{ formatTime(res.start_at) }} - {{ formatTime(res.end_at) }}</span>
                      <span class="history-status" :class="res.status">
                        {{ res.status === 'confirmed' ? '✓ 確定' : '✕ キャンセル' }}
                      </span>
                    </div>
                    <div class="history-card-body">
                      <div class="history-info-row">
                        <span class="label">担当:</span>
                        <span class="value">{{ getStaffName(res.staff_id) }}</span>
                      </div>
                      <div class="history-info-row">
                        <span class="label">顧客:</span>
                        <span class="value">{{ res.customer_name || '不明' }}</span>
                      </div>
                      <div class="history-info-row">
                        <span class="label">メニュー:</span>
                        <span class="value">{{res.menu_items?.map(m => m.title).join(', ') || '-'}}</span>
                      </div>
                      <div v-if="res.total_price" class="history-info-row">
                        <span class="label">金額:</span>
                        <span class="value price">¥{{ res.total_price?.toLocaleString() }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </transition>
        </div>
      </div>
    </div>

    <div v-if="showModal" class="modal-overlay" @click.self="closeReservationModal">
      <div class="modal-content reservation-modal">
        <div class="modal-header-row">
          <h3>{{ isEditing ? '予約の編集' : '新規予約 (電話受付)' }}</h3>
          <button class="close-x-btn" @click="closeReservationModal" aria-label="閉じる">×</button>
        </div>

        <!-- 担当セクション -->
        <section class="modal-section staff-section">
          <h4 class="section-title">担当</h4>
          <div class="section-row three-col">
            <div class="form-group staff-select-group">
              <label>担当スタッフ <span style="color: #e74c3c;">*</span></label>
              <select v-model="newReservation.staff_id" :class="{ 'input-error': validationErrors.staff }">
                <option value="" disabled>担当スタッフを選択してください</option>
                <option v-for="s in staffs" :key="s.id" :value="s.id">{{ s.name }}</option>
              </select>
              <span v-if="validationErrors.staff" class="error-message">{{ validationErrors.staff }}</span>
              <p v-if="!newReservation.staff_id" class="hint">※ 担当スタッフを選択すると、メニュー候補が担当者で絞り込まれます</p>
            </div>
            <div class="form-group">
              <label>開始日時 <span style="color: #e74c3c;">*</span></label>
              <input type="datetime-local" v-model="newReservation.start_time"
                :class="{ 'input-error': validationErrors.start_time }">
              <span v-if="validationErrors.start_time" class="error-message">{{ validationErrors.start_time }}</span>
            </div>
            <div class="form-group">
              <label>終了日時
                <span v-if="isAutoCalcEndTimeEnabled" class="hint hint-inline">※ 未入力の場合、自動計算されます</span>
              </label>
              <input type="datetime-local" v-model="newReservation.end_time" placeholder="自動計算されます">
            </div>
          </div>
          <div class="section-row">
            <div class="duration-summary">
              所要時間: <strong>{{ computedDurationLabel }}</strong>
            </div>
          </div>
        </section>

        <!-- メニューセクション -->
        <section class="modal-section menu-section">
          <h4 class="section-title">メニュー <span style="color: #e74c3c;">*</span></h4>
          <div class="section-row">
            <input type="text" v-model="menuKeyword" class="menu-keyword-input"
              placeholder="🔍 キーワード検索（メニュー名・説明・タグ）">
          </div>
          <div class="section-row menu-filter-row">
            <select v-model="menuCategoryFilter" class="menu-filter-select">
              <option value="">カテゴリ: 全て</option>
              <option v-for="cat in menuCategories" :key="cat.id" :value="cat.key">{{ cat.label }}</option>
            </select>
            <select v-model="menuTagFilter" class="menu-filter-select">
              <option value="">タグ: 全て</option>
              <option v-for="tag in menuTags" :key="tag.id" :value="tag.id">{{ tag.name }}</option>
            </select>
          </div>
          <div class="section-row">
            <label class="staff-filter-toggle" :class="{ disabled: !newReservation.staff_id }">
              <input type="checkbox" v-model="menuStaffFilterEnabled" :disabled="!newReservation.staff_id">
              担当者で絞り込む
            </label>
          </div>

          <!-- モバイル: プルダウンでメニュー追加 -->
          <div class="section-row menu-picker-mobile">
            <select
              @change="(e) => { const target = e.target as HTMLSelectElement; if (target.value) { addMenu(target.value); target.value = '' } }"
              :class="{ 'input-error': validationErrors.menus }">
              <option value="">メニューを追加...（{{ filteredMenus.length }}件）</option>
              <optgroup v-for="group in groupedFilteredMenus" :key="group.id" :label="group.label">
                <option v-for="m in group.menus" :key="m.id" :value="m.id">{{ m.title }} ({{ m.duration_min }}分)</option>
              </optgroup>
            </select>
            <p v-if="filteredMenus.length === 0" class="hint">条件に一致するメニューがありません。フィルタを変更してください。</p>
          </div>

          <!-- PC: 一覧テーブルでメニュー追加 -->
          <div class="section-row menu-picker-desktop">
            <div class="menu-table-wrapper">
              <table class="menu-table">
                <thead>
                  <tr>
                    <th class="col-check"></th>
                    <th class="col-title">メニュー名</th>
                    <th class="col-category">カテゴリ</th>
                    <th class="col-duration">時間</th>
                    <th class="col-price">価格</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="m in filteredMenus" :key="m.id" class="menu-row"
                    :class="{ selected: newReservation.selectedMenuIds.includes(m.id) }"
                    @click="newReservation.selectedMenuIds.includes(m.id) ? removeMenu(m.id) : addMenu(m.id)">
                    <td class="col-check">
                      <input type="checkbox" :checked="newReservation.selectedMenuIds.includes(m.id)" @click.stop
                        @change="newReservation.selectedMenuIds.includes(m.id) ? removeMenu(m.id) : addMenu(m.id)">
                    </td>
                    <td class="col-title">{{ m.title }}</td>
                    <td class="col-category">{{ menuCategories.find(c => c.key === m.category)?.label || m.category }}</td>
                    <td class="col-duration">{{ m.duration_min }}分</td>
                    <td class="col-price">¥{{ (m.price_with_tax ?? m.price).toLocaleString() }}</td>
                  </tr>
                  <tr v-if="filteredMenus.length === 0">
                    <td colspan="5" class="no-menu-row">条件に一致するメニューがありません。フィルタを変更してください。</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div v-if="selectedMenus.length > 0" class="selected-menus">
            <span v-for="menu in selectedMenus" :key="menu.id" class="menu-chip">
              {{ menu.title }} ({{ menu.duration_min }}分)
              <button type="button" class="remove-menu-btn" @click="removeMenu(menu.id)">×</button>
            </span>
          </div>
          <div v-if="totalMenuDuration > 0" class="menu-summary">
            合計所要時間: <strong>{{ totalMenuDuration }}分</strong>
          </div>
          <span v-if="validationErrors.menus" class="error-message">{{ validationErrors.menus }}</span>
        </section>

        <!-- 顧客情報セクション -->
        <section class="modal-section customer-section">
          <div class="section-title-row">
            <h4 class="section-title">顧客情報</h4>
            <button type="button" class="add-customer-btn" @click="openCustomerModal">➕ 顧客を新規登録</button>
          </div>
          <div class="section-row customer-fields-row">
            <div class="form-group customer-field">
              <label>電話番号 <span style="color: #e74c3c;">*</span></label>
              <div class="suggest-wrapper">
                <input type="tel" v-model="newReservation.customer_phone" @input="handlePhoneInput"
                  :class="{ 'input-error': validationErrors.customer_phone }" placeholder="例: 090-1234-5678">
                <div v-if="showSuggestions" class="suggestions-dropdown">
                  <div v-for="customer in customerSuggestions" :key="customer.id" class="suggestion-item"
                    @click="selectCustomer(customer)">
                    <span class="customer-name">{{ customer.name }}</span>
                    <span class="customer-phone">{{ formatPhoneNumber(customer.phone) }}</span>
                  </div>
                </div>
              </div>
              <span v-if="validationErrors.customer_phone" class="error-message">{{ validationErrors.customer_phone
              }}</span>
            </div>
            <div class="form-group customer-field">
              <label>顧客名 <span style="color: #e74c3c;">*</span></label>
              <div class="suggest-wrapper">
                <input type="text" v-model="newReservation.customer_name" @input="handleNameInput"
                  :class="{ 'input-error': validationErrors.customer_name }" placeholder="例: 山田様">
                <div v-if="showNameSuggestions" class="suggestions-dropdown">
                  <div v-for="customer in customerSuggestions" :key="customer.id" class="suggestion-item"
                    @click="selectCustomer(customer)">
                    <span class="customer-name">{{ customer.name }}</span>
                    <span class="customer-phone">{{ formatPhoneNumber(customer.phone) }}</span>
                  </div>
                </div>
              </div>
              <span v-if="validationErrors.customer_name" class="error-message">{{ validationErrors.customer_name }}</span>
            </div>
            <div class="form-group customer-field">
              <label>カルテ番号</label>
              <div class="suggest-wrapper">
                <input type="text" v-model="newReservation.record_number" @input="handleRecordNumberInput"
                  placeholder="例: K-000123">
                <div v-if="showRecordSuggestions" class="suggestions-dropdown">
                  <div v-for="customer in customerSuggestions" :key="customer.id" class="suggestion-item"
                    @click="selectCustomer(customer)">
                    <span class="customer-name">{{ customer.record_number }} - {{ customer.name }}</span>
                    <span class="customer-phone">{{ formatPhoneNumber(customer.phone) }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div class="form-group"><label>メモ</label><textarea v-model="newReservation.note"
              placeholder="特記事項..."></textarea>
          </div>
        </section>
        <div class="modal-actions split sticky-actions">
          <button class="cancel-btn" @click="closeReservationModal">キャンセル</button>
          <button class="save-btn" @click="submitReservation">{{ isEditing ? '更新する' : '登録する' }}</button>
        </div>
      </div>
    </div>

    <!-- 業務外予定（時間枠確保）専用の編集モーダル -->
    <div v-if="showBlockEditModal" class="modal-overlay" @click.self="closeBlockEditModal">
      <div class="modal-content">
        <div class="modal-header-row">
          <h3>業務外予定の編集</h3>
          <button class="close-x-btn" @click="closeBlockEditModal">×</button>
        </div>
        <div class="form-group staff-select-group">
          <label>担当スタッフ <span style="color: #e74c3c;">*</span></label>
          <select v-model="blockEditForm.staff_id">
            <option value="" disabled>担当スタッフを選択してください</option>
            <option v-for="s in staffs" :key="s.id" :value="s.id">{{ s.name }}</option>
          </select>
        </div>
        <div class="form-group">
          <label class="all-day-toggle">
            <input type="checkbox" v-model="blockEditForm.isAllDay" @change="onToggleBlockAllDay">
            終日（営業時間 {{ openHour }}:00〜{{ closeHour }}:00 を確保）
          </label>
        </div>
        <div class="form-group">
          <label>開始日時 <span style="color: #e74c3c;">*</span></label>
          <input type="datetime-local" v-model="blockEditForm.start_time" :disabled="blockEditForm.isAllDay">
        </div>
        <div class="form-group">
          <label>終了日時 <span style="color: #e74c3c;">*</span></label>
          <input type="datetime-local" v-model="blockEditForm.end_time" :disabled="blockEditForm.isAllDay">
        </div>
        <div class="form-group">
          <label>メモ（予定内容）</label>
          <textarea v-model="blockEditForm.note" placeholder="例：会議、休憩、来客対応 など"></textarea>
        </div>
        <div class="modal-actions right-align">
          <button class="delete-btn" @click="deleteBlockReservation">削除する</button>
          <button class="save-btn" @click="submitBlockEdit">更新する</button>
        </div>
      </div>
    </div>

    <div v-if="showDetailModal && selectedReservation" class="modal-overlay" @click.self="showDetailModal = false">
      <div class="modal-content detail-modal">
        <div class="modal-header-row">
          <h3>予約詳細</h3>
          <button class="close-x-btn" @click="showDetailModal = false">×</button>
        </div>

        <div v-if="selectedReservation.status === 'pending'" class="pending-alert">
          <p>⚠️ <strong>WEBからの仮予約です</strong></p>
          <button class="approve-btn" @click="approveReservation(selectedReservation)">✅ 予約を確定する</button>
        </div>

        <div class="detail-body">
          <div class="detail-row"><span class="label">日時:</span> {{ formatTime(selectedReservation.start_at) }} - {{
            formatTime(selectedReservation.end_at) }}</div>
          <div class="detail-row"><span class="label">メニュー:</span> {{ selectedReservation.menu_items[0]?.title }}</div>
          <div class="detail-row"><span class="label">顧客名:</span> {{ selectedReservation.customer_name || '名称未設定' }}
            <button v-if="selectedReservation.customer_id" class="link-text-btn" @click="goToCustomerDetail">➡
              顧客詳細へ</button>
            <button v-if="selectedReservation.customer_id" class="link-text-btn"
              @click="goToRecords(selectedReservation.customer_id)">➡ カルテを見る</button>
          </div>
          <div class="detail-row"><span class="label">電話:</span> {{ selectedReservation.customer_phone ?
            formatPhoneNumber(selectedReservation.customer_phone) : 'なし' }}</div>
          <div class="detail-row"><span class="label">担当:</span> {{ getStaffName(selectedReservation.staff_id) }}</div>
          <div class="detail-row"><span class="label">受付:</span> <span
              :class="selectedReservation.status === 'pending' ? 'tag-pending' : (selectedReservation.source === 'phone' ? 'tag-phone' : 'tag-web')">{{
                selectedReservation.status === 'pending' ? '仮予約' : (selectedReservation.source === 'phone' ? '電話予約' :
                  'WEB予約')
              }}</span></div>
          <div class="detail-note">
            <div class="label">メモ:</div>
            <div class="note-content">{{ selectedReservation.note || '（なし）' }}</div>
          </div>
        </div>

        <div class="history-area">
          <h4>📋 この顧客の予約履歴</h4>
          <div v-if="customerHistory.length > 0" class="customer-history-scroll">
            <ul class="customer-history-list">
              <li v-for="h in customerHistory" :key="h.id" class="history-item"
                :class="{ 'current': h.id === selectedReservation.id }">
                <span class="h-date">{{ formatDate(h.start_at) }}</span>
                <span class="h-menu">{{ h.menu_items[0]?.title }}</span>
                <span class="h-status" :class="h.status">{{ h.status === 'confirmed' ? '済' : '未' }}</span>
              </li>
            </ul>
          </div>
          <p v-else class="no-history">履歴はありません</p>
        </div>

        <div class="modal-actions split">
          <button v-if="selectedReservation.status === 'cancelled'" class="restore-btn"
            @click="restoreReservation(selectedReservation)">🔄 復元</button>
          <button v-else class="delete-confirm-btn" @click="deleteReservation(selectedReservation.id)">🗑️
            キャンセル</button>
          <button class="edit-btn" @click="openEditModal(selectedReservation)">✏️ 編集</button>
        </div>
      </div>
    </div>

    <!-- 顧客登録モーダル -->
    <div v-if="showCustomerModal" class="modal-overlay" @click.self="showCustomerModal = false">
      <div class="modal-content">
        <div class="modal-header-row">
          <h3>顧客を新規登録</h3>
          <button class="close-x-btn" @click="showCustomerModal = false">×</button>
        </div>
        <div class="form-group">
          <label>名前（カナ） <span style="color: #e74c3c;">*</span></label>
          <input type="text" v-model="newCustomer.name_kana" placeholder="例: ヤマダタロウ">
        </div>
        <div class="form-group">
          <label>電話番号</label>
          <input type="tel" v-model="newCustomer.phone_number"
            @input="(e) => newCustomer.phone_number = formatPhoneNumber((e.target as HTMLInputElement).value)"
            placeholder="例: 090-1234-5678">
        </div>
        <div class="form-group">
          <label>よく利用するメニュー</label>
          <div class="radio-group">
            <label><input type="radio" value="barber" v-model="newCustomer.preferred_category"> 理容</label>
            <label><input type="radio" value="beauty" v-model="newCustomer.preferred_category"> 美容</label>
            <label><input type="radio" value="student" v-model="newCustomer.preferred_category"> 学生（中学まで）</label>
            <label><input type="radio" value="chiro" v-model="newCustomer.preferred_category"> カイロ</label>
          </div>
        </div>
        <div class="form-group">
          <label>顧客タイプ</label>
          <div class="radio-group">
            <label><input type="radio" :value="true" v-model="newCustomer.is_existing_customer"> 既存顧客</label>
            <label><input type="radio" :value="false" v-model="newCustomer.is_existing_customer"> 新規顧客</label>
          </div>
        </div>
        <div class="form-group">
          <label>顧客メモ</label>
          <textarea v-model="newCustomer.memo" placeholder="特記事項など"></textarea>
        </div>
        <div class="modal-actions right-align">
          <button class="save-btn" @click="saveCustomer">保存する</button>
        </div>
      </div>
    </div>

    <!-- 着信履歴からの顧客詳細モーダル（編集可能） -->
    <div v-if="showCustomerDetailModal" class="modal-overlay" @click.self="showCustomerDetailModal = false">
      <div class="modal-content">
        <div class="modal-header-row">
          <h3>顧客詳細</h3>
          <button class="close-x-btn" @click="showCustomerDetailModal = false">×</button>
        </div>
        <div v-if="customerDetailData" class="customer-detail-body">
          <div class="form-group">
            <label>お名前（漢字）</label>
            <input type="text" v-model="customerDetailData.name_kanji" placeholder="例: 山田太郎">
          </div>
          <div class="form-group">
            <label>お名前（カナ） <span style="color: #e74c3c;">*</span></label>
            <input type="text" v-model="customerDetailData.name_kana" placeholder="例: ヤマダタロウ">
          </div>
          <div class="form-group">
            <label>電話番号</label>
            <input type="tel" v-model="customerDetailData.phone_number"
              @input="(e) => customerDetailData!.phone_number = formatPhoneNumber((e.target as HTMLInputElement).value)"
              placeholder="例: 090-1234-5678">
          </div>
          <div class="form-group">
            <label>顧客メモ</label>
            <textarea v-model="customerDetailData.memo" placeholder="特記事項など"></textarea>
          </div>
        </div>
        <div class="modal-actions split">
          <button class="edit-btn" @click="goToCustomerDetailFromModal">顧客管理画面で詳細を見る →</button>
          <button class="save-btn" :disabled="isSavingCustomerDetail" @click="saveCustomerDetail">
            {{ isSavingCustomerDetail ? '保存中...' : '保存する' }}
          </button>
        </div>
      </div>
    </div>

  </div>
</template>

<style scoped>
/* --- 全体レイアウト --- */
/* 画面いっぱいに広げる */
.admin-container {
  height: 100%;
  /* 親のmainタグの高さに合わせる */
  width: 100%;
  display: flex;
  flex-direction: column;
  background-color: #f4f5f7;
  overflow: hidden;
  /* 外側へのスクロールを禁止 */
}

/* ヘッダー */
.admin-header {
  background: #2c3e50;
  color: white;
  padding: 0 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 50px;
  flex-shrink: 0;
  /* 縮まない */
}

.header-right {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.status-badge {
  background: #27ae60;
  color: white;
  font-size: 0.7rem;
  padding: 0.2rem 0.6rem;
  border-radius: 12px;
  font-weight: bold;
  white-space: nowrap;
}

.settings-link-btn {
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: none;
  padding: 0.25rem 0.6rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.85rem;
  white-space: nowrap;
}

.settings-link-btn:hover {
  background: rgba(255, 255, 255, 0.3);
}

.notify-btn {
  /* デフォルト(通知OFFの状態)はオレンジや緑で「押してね」感を出す */
  background: #e67e22;
  color: white;
  border: none;
  padding: 0.25rem 0.6rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.85rem;
  font-weight: bold;
  margin-right: 0.5rem;
  transition: all 0.2s;
}

.notify-btn:hover {
  opacity: 0.9;
}

/* 通知がONの状態（＝OFFにするボタン） */
.notify-btn.active {
  background: #139933;
  /* グレーにして「今は有効だよ」感を出す */
  /* または #34495e (ダークブルー) などお好みで */
}

.notify-btn.active:hover {
  background: #95a5a6;
}

.export-btn {
  background: #3498db;
  color: white;
  border: none;
  padding: 0.25rem 0.6rem;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.85rem;
  font-weight: bold;
  margin-right: 0.5rem;
  transition: all 0.2s;
}

.export-btn:hover {
  background: #2980b9;
}

/* ボディエリア (ここより下で横並び) */
.admin-body {
  flex: 1;
  /* 残りの高さを埋める */
  display: flex;
  overflow: hidden;
  /* 内部ではみ出した分は隠す(子要素でスクロール) */
  width: 100%;
  position: relative;
}

/* --- 左パネル (予約リスト) --- */
.panel-left {
  width: 350px;
  /* 固定幅に変更(または35%) */
  min-width: 300px;
  background: #ebecf0;
  border-right: 1px solid #ddd;
  display: flex;
  flex-direction: column;
  flex-shrink: 0;
  transition: width 0.3s ease, min-width 0.3s ease;
}

.panel-left.collapsed {
  width: 40px;
  min-width: 40px;
  align-items: center;
  cursor: pointer;
  background: #dcdde1;
}

.panel-left.collapsed:hover {
  background: #d0d1d6;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  height: 40px;
  /* 固定高さ */
  padding: 0 1rem;
  box-sizing: border-box;
  flex-shrink: 0;
  background-color: #ebecf0;
  border-bottom: 1px solid #ddd;
}

.panel-header h3 {
  margin: 0;
  font-size: 1rem;
  color: #333;
  white-space: nowrap;
}

.toggle-btn {
  background: transparent;
  border: none;
  font-size: 1rem;
  color: #666;
  cursor: pointer;
  padding: 0 5px;
}

.collapsed-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  height: 100%;
  width: 100%;
  padding-top: 0.5rem;
}

.vertical-text {
  writing-mode: vertical-rl;
  text-orientation: upright;
  font-weight: bold;
  color: #555;
  letter-spacing: 3px;
  margin-top: 0.5rem;
  white-space: nowrap;
  font-size: 0.9rem;
}

/* リスト部分のスクロールエリア */
.kanban-list-container {
  flex: 1;
  overflow-y: auto;
  /* 縦スクロール */
  padding: 1rem;
  box-sizing: border-box;
}

.kanban-list {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  width: 100%;
}

.date-group {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.date-group-header {
  font-size: 0.85rem;
  font-weight: bold;
  color: #2c3e50;
  background: linear-gradient(90deg, rgba(255, 255, 255, 0.6), rgba(255, 255, 255, 0.8));
  padding: 6px 8px;
  border-radius: 6px;
  border-left: 3px solid #3498db;
  box-shadow: 0 1px 0 rgba(0, 0, 0, 0.03);
}

.date-group-header.selected-group {
  background: linear-gradient(90deg, #eaf6ff, #ffffff);
  border-left-color: #2f86d7;
}

.load-more-btn {
  padding: 0.3rem 0.6rem;
  border-radius: 6px;
  background: #3498db;
  color: white;
  border: none;
  cursor: pointer;
  font-size: 0.85rem;
}

.load-more-btn:hover {
  opacity: 0.95
}

.no-data {
  text-align: center;
  color: #999;
  margin-top: 2rem;
  font-size: 0.9rem;
}

/* --- カード --- */
.kanban-card {
  background: white;
  padding: 0.6rem;
  border-radius: 4px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
  display: flex;
  gap: 0.8rem;
  align-items: flex-start;
  border-left: 4px solid #ccc;
  transition: all 0.3s ease;
  width: 100%;
  position: relative;
  cursor: pointer;
  box-sizing: border-box;
}

.kanban-card:hover {
  transform: translateX(2px);
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.15);
}

.kanban-card.res-web {
  border-left-color: #3498db;
}

.kanban-card.res-phone {
  border-left-color: #e67e22;
}

.kanban-card.res-pending {
  border-left-color: #9b59b6;
  background-color: #fbfaff;
}

.status-icon-pending {
  color: #fff;
  background-color: #9b59b6;
  font-weight: bold;
  font-size: 0.7rem;
  padding: 2px 6px;
  border-radius: 4px;
  margin-top: 4px;
  display: inline-block;
}

.time-box {
  min-width: 45px;
  border-right: 1px solid #eee;
  padding-right: 0.6rem;
  text-align: center;
  font-weight: bold;
  color: #333;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.time {
  font-size: 1rem;
}

.source-icon {
  font-size: 1rem;
  margin-top: 3px;
}

.details {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
  overflow: hidden;
}

.menu-title {
  font-weight: bold;
  font-size: 0.9rem;
  line-height: 1.2;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.customer-info {
  font-size: 0.8rem;
  color: #444;
  line-height: 1.2;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.c-row {
  display: flex;
  align-items: center;
  gap: 4px;
}

.customer-name-text {
  font-size: 0.9875rem;
  font-weight: 600;
}

.icon {
  font-size: 0.7rem;
}

.staff-badge {
  font-size: 0.8125rem;
  font-weight: 700;
  padding: 1px 6px;
  border-radius: 10px;
  display: inline-block;
  align-self: flex-start;
  margin-top: 2px;
}

.note-preview {
  font-size: 0.75rem;
  color: #e67e22;
  font-weight: bold;
}

/* --- 右パネル --- */
.panel-right {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  /* 内部スクロールのみ許可 */
  background: white;
  position: relative;
}

/* カレンダーバー */
.calendar-bar {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
  padding: 0.5rem;
  background: #f9f9f9;
  border-bottom: 1px solid #eee;
  flex-shrink: 0;
  z-index: 20;
}

.current-date .date-text {
  font-size: 1.3rem;
  font-weight: bold;
  color: #333;
}

.date-nav-btn,
.today-btn-cal,
.today-btn {
  padding: 0.3rem 0.8rem;
  font-size: 0.85rem;
  border-radius: 4px;
  cursor: pointer;
}

.date-nav-btn {
  background: white;
  border: 1px solid #ccc;
}

.date-nav-btn:hover {
  background: #ffcfcf;
}

.today-btn {
  background: #34495e;
  color: white;
  border: none;
}

.today-btn-cal {
  font-size: 0.8rem;
  margin: 0 0 0.2rem;
  padding: 0.1rem;
  width: 100%;
  background: #498859;
  color: white;
  border: none;
  border: 1px solid #34495e;
}

.calendar-dropdown-wrapper {
  position: relative;
  cursor: pointer;
  padding: 0 1rem;
}

.mini-calendar-popup {
  display: none;
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
  padding: 10px;
  z-index: 30;
  width: 240px;
}

.calendar-dropdown-wrapper:hover .mini-calendar-popup {
  display: block;
}

.calendar-nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 4px; /* テキストボタンになるため、間隔を少し広げる */
  margin-bottom: 8px;
}

.calendar-nav-btn {
  background: #f0f0f0;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.8rem;
  line-height: 1;
  padding: 4px 6px;
  color: #333;
}

.calendar-nav-btn:hover {
  background: #e0e0e0;
}

.calendar-nav-btn-month {
  background: #f0f0f0;
  border: 1px solid #ddd;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.8rem;   /* テキスト量が増えるため、わずかに小さくしてバランスを取る */
  line-height: 1.2;
  padding: 5px 8px;     /* 左右の余白を広げてクリックしやすくする */
  color: #333;
  white-space: nowrap;  /* 「前月」「翌月」が改行されるのを防ぐ */
  flex-shrink: 0;       /* 横幅が狭いときにボタンが潰れるのを防ぐ */
  transition: background-color 0.15s ease; /* ホバー時の変化を滑らかに */
}

.calendar-nav-btn-month:hover {
  background: #ffcfcf;
}

.calendar-nav-label {
  flex: 1;
  text-align: center;
  font-size: 0.9rem;
  font-weight: bold;
  white-space: nowrap;
}

.calendar-grid {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 2px;
}

.day-label {
  text-align: center;
  font-size: 0.7rem;
  color: #666;
}

.day-cell {
  text-align: center;
  font-size: 0.85rem;
  padding: 4px;
  border-radius: 4px;
  cursor: pointer;
}

.day-cell:hover {
  background: #eee;
}

.day-cell.is-holiday {
  background-color: #ffebee;
  color: #c0392b;
}

.day-cell.is-selected {
  background-color: #3498db;
  color: white;
  font-weight: bold;
}

.day-cell.empty {
  visibility: hidden;
}

/* サジェスト機能 */
.suggest-wrapper {
  position: relative;
}

.suggestions-dropdown {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: white;
  border: 1px solid #ddd;
  border-radius: 4px;
  max-height: 200px;
  overflow-y: auto;
  z-index: 1000;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
}

.suggestion-item {
  padding: 10px;
  cursor: pointer;
  border-bottom: 1px solid #f0f0f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.suggestion-item:hover {
  background-color: #f5f5f5;
}

.suggestion-item:last-child {
  border-bottom: none;
}

.customer-name {
  font-weight: 500;
  color: #333;
}

.customer-phone {
  font-size: 0.9em;
  color: #666;
}

/* 顧客登録ボタン */
.add-customer-btn {
  margin-top: 8px;
  padding: 8px 12px;
  background-color: #27ae60;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.9em;
  transition: background-color 0.2s;
}

.add-customer-btn:hover {
  background-color: #229954;
}

/* 選択済みメニューチップ */
.selected-menus {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 8px;
}

.menu-chip {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: #3498db;
  color: white;
  padding: 6px 10px;
  border-radius: 16px;
  font-size: 0.85rem;
  font-weight: 500;
}

.remove-menu-btn {
  background: rgba(255, 255, 255, 0.3);
  border: none;
  color: white;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 0.9rem;
  line-height: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s;
}

.remove-menu-btn:hover {
  background: rgba(255, 255, 255, 0.5);
}

.menu-summary {
  margin-top: 8px;
  padding: 8px;
  background: #e8f5e9;
  border-radius: 4px;
  color: #2e7d32;
  font-size: 0.9rem;
}

.menu-filters {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}

.menu-keyword-input {
  width: 100%;
  padding: 0.5rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 0.95rem;
  box-sizing: border-box;
}

.menu-filter-row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.menu-filter-select {
  padding: 0.4rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 0.85rem;
  flex: 1;
  min-width: 120px;
}

.staff-filter-toggle {
  display: flex;
  align-items: center;
  gap: 0.3rem;
  font-size: 0.85rem;
  color: #2c3e50;
  cursor: pointer;
  white-space: nowrap;
}

.staff-filter-toggle.disabled {
  color: #aaa;
  cursor: not-allowed;
}

.hint {
  font-size: 0.8rem;
  color: #666;
  margin-top: 4px;
}

.hint-inline {
  display: inline;
  margin-top: 0;
  margin-left: 0.4rem;
  font-size: 0.65rem;
  font-weight: normal;
  white-space: nowrap;
}

/* リンクテキストボタン */
.link-text-btn {
  margin-left: 8px;
  padding: 4px 8px;
  background-color: transparent;
  color: #3498db;
  border: 1px solid #3498db;
  border-radius: 4px;
  cursor: pointer;
  font-size: 0.85em;
  transition: all 0.2s;
}

.link-text-btn:hover {
  background-color: #3498db;
  color: white;
}

/* ラジオボタングループ */
.radio-group {
  display: flex;
  gap: 16px;
  margin-top: 8px;
}

.radio-group label {
  display: flex;
  align-items: center;
  gap: 6px;
  cursor: pointer;
  font-weight: normal;
}

.radio-group input[type="radio"] {
  cursor: pointer;
}

/* タイムライン */
.timeline-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow-x: auto;
  /* 横スクロール */
  overflow-y: hidden;
  /* 縦は中身でスクロール */
  position: relative;
}

.timeline-header {
  display: flex;
  height: 30px;
  background: #f9f9f9;
  border-bottom: 1px solid #ddd;
  flex-shrink: 0;
  min-width: 100%;
}

.staff-header-cell {
  width: 80px;
  flex-shrink: 0;
  border-right: 1px solid #ddd;
  position: sticky;
  left: 0;
  background: #f9f9f9;
  z-index: 10;
}

.time-scale {
  flex: 1;
  display: flex;
  min-width: 800px;
}

/* 最低幅確保 */
.time-label-cell {
  flex: 1;
  border-right: 1px solid transparent;
  font-size: 0.85rem;
  font-weight: bold;
  color: #333;
  padding-left: 2px;
  display: flex;
  align-items: center;
}

.timeline-body {
  flex: 1;
  overflow-y: auto;
  /* 縦スクロール */
  min-width: 100%;
}

.staff-row {
  display: flex;
  height: 60px;
  border-bottom: 2px solid #ccc;
  min-width: 800px;
}

.staff-cell {
  width: 80px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  background: #f9f9f9;
  border-right: 2px solid #bbb;
  font-size: 0.85rem;
  position: sticky;
  left: 0;
  z-index: 5;
}

.timeline-cell {
  flex: 1;
  position: relative;
  background: #fff;
  cursor: crosshair;
  box-sizing: border-box;
}

.grid-lines {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  pointer-events: none;
  box-sizing: border-box;
}

.grid-line {
  flex: 1;
  border-right: 1px solid #ddd;
  height: 100%;
  box-sizing: border-box;
}

.reservation-bar {
  position: absolute;
  top: 6px;
  bottom: 6px;
  border-radius: 3px;
  color: white;
  font-size: 0.7rem;
  padding: 2px 6px;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  box-sizing: border-box;
  border: 1px solid rgba(0, 0, 0, 0.35);
  box-shadow:
    inset 0 0 0 1px rgba(255, 255, 255, 0.55),
    0 1px 4px rgba(0, 0, 0, 0.35);
  cursor: pointer;
  transition: all 0.2s;
  z-index: 1;
  opacity: 0.95;
}

.bar-text {
  display: flex;
  flex-direction: column;
  line-height: 1.15;
  overflow: hidden;
}

.bar-customer-name {
  display: block;
  font-size: 1.05rem;
  font-weight: 700;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.bar-memo-text {
  display: block;
  font-size: 0.85rem;
  font-weight: 400;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  opacity: 0.9;
}

.reservation-bar:hover {
  z-index: 10;
  opacity: 1;
  transform: scale(1.01);
}

.drag-preview-bar {
  position: absolute;
  top: 6px;
  bottom: 6px;
  background-color: rgba(52, 152, 219, 0.5);
  border: 2px dashed #3498db;
  border-radius: 3px;
  pointer-events: none;
  z-index: 5;
}

/* アニメーション */
.list-enter-active,
.list-leave-active {
  transition: all 0.5s ease;
}

.list-enter-from,
.list-leave-to {
  opacity: 0;
  transform: translateX(-10px);
  background-color: #fff3cd;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.5s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* モーダル共通 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
  overflow-y: auto;
  padding: 1rem 0;
}

.modal-content {
  background: white;
  padding: 1.5rem;
  border-radius: 8px;
  width: 90%;
  max-width: 400px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
}

.modal-header-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 1rem;
}

.reservation-modal .modal-header-row {
  margin-bottom: 0.5rem;
}

.modal-header-row h3 {
  margin: 0;
  font-size: 1.1rem;
}

.close-x-btn {
  background: #f1f2f6;
  border: 1px solid #dcdde1;
  border-radius: 50%;
  width: 32px;
  height: 32px;
  font-size: 1.2rem;
  color: #636e72;
  cursor: pointer;
  line-height: 1;
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: background 0.15s, color 0.15s;
}

.close-x-btn:hover {
  background: #e74c3c;
  border-color: #e74c3c;
  color: #fff;
}

/* ===== 予約登録モーダル：PC向けレイアウト ===== */
.reservation-modal {
  max-width: 400px;
}

.modal-section {
  margin-bottom: 0.8rem;
  padding: 0.7rem 1rem 0.8rem;
  background: #fafbfc;
  border: 1px solid #e3e7eb;
  border-radius: 8px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.04);
}

.modal-section.staff-section {
  background: #fbfdff;
}

.modal-section.menu-section {
  background: #fdfcfa;
}

.modal-section.customer-section {
  background: #fafcfb;
}

.modal-section .section-title {
  margin: 0 0 0.5rem;
  padding-bottom: 0.3rem;
  font-size: 0.95rem;
  font-weight: bold;
  color: #2c3e50;
  border-left: 4px solid #3498db;
  border-bottom: 1px solid #e3e7eb;
  padding-left: 0.5rem;
}

.section-title-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
  padding-bottom: 0.3rem;
  border-bottom: 1px solid #e3e7eb;
}

.section-title-row .section-title {
  margin: 0;
  padding-bottom: 0;
  border-bottom: none;
}

.section-title-row .add-customer-btn {
  flex-shrink: 0;
  margin-top: 0;
}

.section-row {
  margin-bottom: 0.4rem;
}

.section-row:last-child {
  margin-bottom: 0;
}

.duration-summary {
  padding: 0.35rem 0.8rem;
  background: #eef6fc;
  border-radius: 4px;
  color: #2c3e50;
  font-size: 0.9rem;
}

/* メニューテーブル（PC向け）はデフォルト非表示、768px以上で表示 */
.menu-picker-desktop {
  display: none;
}

.menu-table-wrapper {
  max-height: 150px;
  overflow-y: auto;
  border: 1px solid #ddd;
  border-radius: 4px;
}


.menu-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.85rem;
}

.menu-table thead th {
  position: sticky;
  top: 0;
  background: #f5f6fa;
  text-align: left;
  padding: 0.5rem;
  border-bottom: 1px solid #ddd;
  z-index: 1;
}

.menu-table .col-check {
  width: 36px;
  text-align: center;
}

.menu-table .col-duration,
.menu-table .col-price {
  white-space: nowrap;
  width: 70px;
}

.menu-row {
  cursor: pointer;
}

.menu-row td {
  padding: 0.45rem 0.5rem;
  border-bottom: 1px solid #eee;
}

.menu-row:hover {
  background: #f0f8ff;
}

.menu-row.selected {
  background: #e3f2fd;
}

.no-menu-row {
  text-align: center;
  color: #999;
  padding: 1rem;
}

/* 顧客情報セクション：電話番号・顧客名・カルテ番号を横並び1行に */
.customer-fields-row {
  display: flex;
  gap: 0.6rem;
  align-items: flex-start;
}

.customer-fields-row .customer-field {
  flex: 1;
  min-width: 0;
  margin-bottom: 0;
}

.customer-fields-row .customer-field label {
  display: block;
  margin-bottom: 0.2rem;
  white-space: nowrap;
  font-size: 0.85rem;
}

.customer-fields-row .customer-field .suggest-wrapper {
  width: 100%;
}

.customer-fields-row .customer-field input {
  width: 100%;
  box-sizing: border-box;
}

.customer-fields-row .customer-field .error-message {
  display: block;
  margin-top: 0.15rem;
}

@media (max-width: 600px) {
  .customer-fields-row {
    flex-wrap: wrap;
  }

  .customer-fields-row .customer-field {
    flex: 1 1 100%;
    margin-bottom: 0.5rem;
  }
}

@media (min-width: 769px) {
  .reservation-modal {
    max-width: 920px;
    width: 95%;
  }

  .reservation-modal .section-row.two-col {
    display: flex;
    gap: 1rem;
  }

  .reservation-modal .section-row.two-col .form-group {
    flex: 1;
    margin-bottom: 0;
  }

  .reservation-modal .section-row.three-col {
    display: flex;
    gap: 1rem;
    align-items: flex-start;
  }

  .reservation-modal .section-row.three-col .form-group {
    flex: 1;
    margin-bottom: 0;
    min-width: 0;
  }

  .reservation-modal .section-row.three-col .form-group.staff-select-group {
    flex: 1.3;
  }

  .reservation-modal .menu-filter-row {
    display: flex;
    gap: 0.5rem;
  }

  .reservation-modal .menu-filter-row .menu-filter-select {
    flex: 1;
  }

  /* PCではテーブル表示を優先し、プルダウンは隠す */
  .menu-picker-mobile {
    display: none;
  }

  .menu-picker-desktop {
    display: block;
  }
}

.modal-body {
  display: flex;
  flex-direction: column;
  gap: 0.8rem;
}

.form-group {
  margin-bottom: 0.35rem;
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.form-row {
  display: flex;
  gap: 0.8rem;
}

.form-row .form-group {
  flex: 1;
}

input,
select {
  padding: 0.4rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 0.95rem;
}

textarea {
  padding: 0.4rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 0.95rem;
  resize: none;
  min-height: 80px;
}

.reservation-modal textarea {
  min-height: 55px;
}

.sticky-actions {
  position: sticky;
  bottom: -1.5rem;
  margin-left: -1.5rem;
  margin-right: -1.5rem;
  margin-bottom: -1.5rem;
  padding: 0.75rem 1.5rem;
  background: #fff;
  border-top: 1px solid #e3e7eb;
  border-bottom-left-radius: 8px;
  border-bottom-right-radius: 8px;
  box-shadow: 0 -2px 6px rgba(0, 0, 0, 0.06);
  z-index: 5;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  margin-top: 1.5rem;
}

.modal-actions.right-align {
  justify-content: flex-end;
}

.modal-actions.split {
  justify-content: space-between;
}

.save-btn {
  background: #42b883;
  color: white;
  border: none;
  padding: 0.5rem 1.5rem;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
}

.delete-btn {
  background: #e74c3c;
  color: white;
  border: none;
  padding: 0.5rem 1.5rem;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
  margin-right: auto;
}

.all-day-toggle {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-weight: normal;
  cursor: pointer;
}

.all-day-toggle input[type="checkbox"] {
  width: auto;
}

.cancel-btn {
  background: #eee;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  cursor: pointer;
}

/* 詳細モーダル */
.detail-modal {
  max-width: 450px;
}

.history-area {
  margin-top: 1rem;
  border-top: 1px solid #eee;
  padding-top: 0.75rem;
}

.history-area h4 {
  margin: 0 0 0.5rem;
  font-size: 0.95rem;
  color: #333;
}

.customer-history-scroll {
  max-height: 200px;
  overflow-y: auto;
  border: 1px solid #eee;
  border-radius: 6px;
  background: #fafafa;
}

.customer-history-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

.history-item {
  display: grid;
  grid-template-columns: 84px 1fr auto;
  gap: 0.5rem;
  align-items: center;
  padding: 0.55rem 0.7rem;
  border-bottom: 1px solid #eee;
  font-size: 0.85rem;
}

.history-item:last-child {
  border-bottom: none;
}

.history-item.current {
  background: #eef6ff;
}

.h-date {
  color: #666;
  font-variant-numeric: tabular-nums;
}

.h-menu {
  color: #333;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.h-status {
  font-weight: bold;
  font-size: 0.78rem;
  padding: 0.15rem 0.4rem;
  border-radius: 10px;
}

.h-status.confirmed {
  background: #d4edda;
  color: #155724;
}

.h-status.pending {
  background: #fff3cd;
  color: #856404;
}

.h-status.cancelled {
  background: #f8d7da;
  color: #721c24;
}

.no-history {
  margin: 0;
  color: #777;
  font-size: 0.85rem;
}

.detail-body {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.detail-row {
  border-bottom: 1px solid #f0f0f0;
  padding-bottom: 0.3rem;
  font-size: 0.9rem;
}

.detail-row .label {
  font-weight: bold;
  color: #666;
  display: inline-block;
  width: 70px;
}

.detail-note {
  background: #fff9e6;
  padding: 0.8rem;
  border-radius: 4px;
  border-left: 3px solid #f39c12;
  margin-top: 0.5rem;
}

.detail-note .label {
  font-weight: bold;
  color: #d35400;
  margin-bottom: 0.2rem;
  display: block;
  font-size: 0.8rem;
}

.note-content {
  white-space: pre-wrap;
  color: #333;
  font-size: 0.9rem;
}

.pending-alert {
  background: #f3e5f5;
  border: 1px solid #e1bee7;
  border-radius: 4px;
  padding: 0.8rem;
  margin-bottom: 0.8rem;
  text-align: center;
}

.approve-btn {
  background: #8e44ad;
  color: white;
  border: none;
  padding: 0.4rem 1.2rem;
  border-radius: 20px;
  font-weight: bold;
  cursor: pointer;
  margin-top: 0.5rem;
  display: inline-block;
  font-size: 0.9rem;
}

.delete-confirm-btn {
  background: #e74c3c;
  color: white;
  border: none;
  padding: 0.5rem 1.2rem;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
  font-size: 0.9rem;
}

.delete-confirm-btn:hover {
  background: #c0392b;
}

.edit-btn {
  background: #f39c12;
  color: white;
  border: none;
  padding: 0.5rem 1.2rem;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
  font-size: 0.9rem;
}

.edit-btn:hover {
  background: #e67e22;
}

.restore-btn {
  background: #27ae60;
  color: white;
  border: none;
  padding: 0.5rem 1.2rem;
  border-radius: 4px;
  font-weight: bold;
  cursor: pointer;
  font-size: 0.9rem;
}

.restore-btn:hover {
  background: #229954;
}

.tag-phone {
  color: #e67e22;
  font-weight: bold;
}

.tag-web {
  color: #3498db;
  font-weight: bold;
}

.delete-modal {
  max-width: 350px;
  text-align: center;
}

.delete-msg {
  margin: 1.5rem 0;
  line-height: 1.5;
  color: #555;
  font-size: 0.9rem;
}

.delete-modal .modal-actions {
  gap: 0.5rem;
  justify-content: center;
}

.input-error {
  border-color: #e74c3c !important;
  background-color: #ffebee !important;
}

.error-message {
  color: #e74c3c;
  font-size: 0.85rem;
  margin-top: 0.3rem;
  display: block;
}

/* 予約履歴セクション */
.history-section {
  margin-top: 2rem;
  background: #f8f9fa;
  border-radius: 8px;
  overflow: hidden;
}

.history-header {
  background: white;
  border-bottom: 2px solid #e0e0e0;
}

.history-toggle-btn {
  width: 100%;
  padding: 1rem 1.5rem;
  background: white;
  border: none;
  display: flex;
  align-items: center;
  gap: 1rem;
  cursor: pointer;
  transition: background 0.2s;
}

.history-toggle-btn:hover {
  background: #f8f9fa;
}

.toggle-icon {
  font-size: 1rem;
  color: #666;
  transition: transform 0.3s;
}

.history-count {
  margin-left: auto;
  background: #3498db;
  color: white;
  padding: 0.25rem 0.75rem;
  border-radius: 12px;
  font-size: 0.85rem;
  font-weight: bold;
}

.history-content {
  padding: 1.5rem;
}

.history-list-scroll {
  max-height: 420px;
  overflow-y: auto;
}

.history-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding: 0.75rem;
  background: white;
  border-radius: 4px;
}

.history-info p {
  margin: 0;
  color: #666;
  font-size: 0.9rem;
}

.history-list {
  display: grid;
  gap: 0.75rem;
}

.history-card {
  background: white;
  border-radius: 6px;
  padding: 1rem;
  cursor: pointer;
  transition: all 0.2s;
  border-left: 4px solid #27ae60;
}

.history-card.cancelled {
  border-left-color: #e74c3c;
  opacity: 0.8;
}

.history-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.history-card-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 0.75rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid #eee;
}

.history-date {
  font-weight: bold;
  color: #333;
}

.history-time {
  color: #666;
  font-size: 0.9rem;
}

.history-status {
  margin-left: auto;
  padding: 0.25rem 0.75rem;
  border-radius: 4px;
  font-size: 0.85rem;
  font-weight: bold;
}

.history-status.confirmed {
  background: #d4edda;
  color: #155724;
}

.history-status.cancelled {
  background: #f8d7da;
  color: #721c24;
}

.history-card-body {
  display: grid;
  gap: 0.5rem;
}

.history-info-row {
  display: flex;
  gap: 0.5rem;
  font-size: 0.9rem;
}

.history-info-row .label {
  color: #666;
  min-width: 80px;
}

.history-info-row .value {
  color: #333;
  font-weight: 500;
}

.history-info-row .value.price {
  color: #27ae60;
  font-weight: bold;
}

/* 着信履歴セクション */
.incoming-header {
  display: flex;
  align-items: center;
}

.incoming-header .history-toggle-btn {
  flex: 1;
}

.incoming-calls-link-btn {
  margin-right: 1rem;
  padding: 0.4rem 0.9rem;
  background: transparent;
  border: 1px solid #3498db;
  color: #3498db;
  border-radius: 4px;
  font-size: 0.85rem;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.2s;
}

.incoming-calls-link-btn:hover {
  background: #3498db;
  color: white;
}

/* 着信履歴 全件/当日 トグル */
.incoming-filter-toggle {
  display: flex;
  gap: 0;
  margin-right: 0.5rem;
  border: 1px solid #3498db;
  border-radius: 4px;
  overflow: hidden;
}

.filter-toggle-btn {
  padding: 0.35rem 0.8rem;
  background: transparent;
  border: none;
  color: #3498db;
  font-size: 0.85rem;
  cursor: pointer;
  white-space: nowrap;
  transition: all 0.2s;
}

.filter-toggle-btn + .filter-toggle-btn {
  border-left: 1px solid #3498db;
}

.filter-toggle-btn.active {
  background: #3498db;
  color: #fff;
  font-weight: bold;
}

.filter-toggle-btn:not(.active):hover {
  background: #eaf4fb;
}

/* 着信履歴 全件表示時の日付 */
.call-date {
  font-size: 0.8rem;
  color: #888;
  min-width: 36px;
  white-space: nowrap;
}

/* 着信からの予約作成: ページ全体の暗いオーバーレイ（タイムライン以外を覆う） */
.page-dim-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.55);
  z-index: 500;
  pointer-events: none;
  /* タイムラインをクリックできるよう、下のクリックは通す（timeline-container側でz-indexを上げて視覚的に浮かせる） */
}

/* 枠選択モード中はタイムラインをオーバーレイより手前に浮かせて強調表示 */
.timeline-container.is-slot-selecting {
  position: relative;
  z-index: 501;
  background: #fff;
  box-shadow: 0 0 0 3px #f0c36d, 0 8px 24px rgba(0, 0, 0, 0.35);
  border-radius: 6px;
}

/* 枠選択モードの案内バナー（timeline-containerの外・通常フロー内に配置し、overflowでクリップされないようにする） */
.call-select-bubble {
  position: relative;
  z-index: 502;
  margin: 0.5rem 0.5rem 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  padding: 0.5rem 0.9rem;
  background: #fff8e1;
  border: 1px solid #f0c36d;
  border-radius: 8px;
  font-size: 0.85rem;
  color: #7a5b00;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
  flex-shrink: 0;
}

.banner-cancel-btn {
  background: transparent;
  border: 1px solid #c9a13b;
  color: #7a5b00;
  padding: 0.25rem 0.75rem;
  border-radius: 4px;
  font-size: 0.8rem;
  cursor: pointer;
  white-space: nowrap;
}

.banner-cancel-btn:hover {
  background: #f0c36d;
  color: #fff;
}

.incoming-call-list {
  display: grid;
  gap: 0.5rem;
  align-content: start;
  height: 160px; /* 既定値（:style のバインドで上書きされる） */
  min-height: 80px;
  max-height: 600px;
  overflow-y: auto;
}

/* 高さ変更用のドラッグハンドル */
.incoming-list-resize-handle {
  margin-top: 0.25rem;
  height: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: ns-resize;
  border-radius: 4px;
  background: #eef1f3;
  border: 1px solid #dde3e7;
  touch-action: none;
}

.incoming-list-resize-handle:hover {
  background: #e2e8ec;
  border-color: #c8d2d9;
}

.resize-grip {
  width: 48px;
  height: 4px;
  border-radius: 2px;
  background: #b0bac2;
  pointer-events: none;
}

.incoming-list-resize-handle:hover .resize-grip {
  background: #8fa0ac;
}

.incoming-call-card {
  background: white;
  border-radius: 6px;
  padding: 0.75rem 1rem;
  border-left: 4px solid #3498db;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.call-info {
  display: flex;
  align-items: center;
  gap: 1rem;
  flex-wrap: wrap;
  min-width: 0;
}

.call-time {
  font-weight: bold;
  color: #333;
  min-width: 48px;
}

.call-phone {
  color: #555;
  font-family: monospace;
  font-size: 0.95rem;
}

.call-customer {
  font-weight: bold;
  color: #2c3e50;
}

.call-kana {
  font-weight: normal;
  color: #888;
  font-size: 0.85rem;
  margin-left: 0.5rem;
}

.clickable {
  cursor: pointer;
}

.clickable:hover {
  text-decoration: underline;
  color: #2980b9;
}

.customer-detail-body .detail-value {
  margin: 0 0 0.5rem 0;
  padding: 0.4rem 0.6rem;
  background: #f9f9f9;
  border-radius: 4px;
  font-size: 0.95rem;
  white-space: pre-wrap;
  word-break: break-word;
}

.customer-detail-body .detail-value.memo {
  min-height: 2.5rem;
}

.call-unknown {
  color: #e67e22;
  font-size: 0.85rem;
  background: #fdf2e4;
  padding: 0.15rem 0.5rem;
  border-radius: 4px;
}

.incoming-call-card .reserve-btn {
  background: #27ae60;
  color: #fff;
  border: none;
  padding: 0.4rem 0.8rem;
  border-radius: 4px;
  cursor: pointer;
  white-space: nowrap;
  font-size: 0.85rem;
}

.incoming-call-card .reserve-btn:hover {
  background: #229954;
}

/* スライドダウンアニメーション */
.slide-down-enter-active,
.slide-down-leave-active {
  transition: all 0.3s ease;
  max-height: 2000px;
  overflow: hidden;
}

.slide-down-enter-from,
.slide-down-leave-to {
  max-height: 0;
  opacity: 0;
}

@media (max-width: 768px) {
  .modal-body {
    flex-direction: column;
    gap: 0.5rem;
  }

  .customer-history-scroll {
    max-height: 160px;
  }

  .history-list-scroll {
    max-height: 52vh;
  }

  .history-item {
    grid-template-columns: 76px 1fr auto;
  }

  .history-card-header {
    flex-wrap: wrap;
  }

  .history-info {
    flex-direction: column;
    gap: 0.5rem;
    align-items: flex-start;
  }
}
</style>