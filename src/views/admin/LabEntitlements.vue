<script setup lang="ts">
import { onMounted, reactive, ref } from 'vue'
import { adminAPI } from '@/api/admin'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Dialog, DialogContent, DialogFooter, DialogHeader, DialogTitle } from '@/components/ui/dialog'
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '@/components/ui/table'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'
import TableSkeleton from '@/components/TableSkeleton.vue'
import ListPagination from '@/components/ListPagination.vue'
import { formatDate } from '@/utils/format'
import { confirmAction } from '@/utils/confirm'

interface BoundDevice {
  device_id: string
  bound_at: string
  last_seen_at: string
}

interface LabEntitlementRow {
  id: number
  code: string
  order_id?: number
  order_no: string
  email: string
  plan_slug: string
  plan_title: string
  scope?: Record<string, any>
  expires_at?: string
  is_permanent: boolean
  is_expired: boolean
  max_devices: number
  bound_device_count: number
  bound_devices: BoundDevice[]
  has_wechat_bound: boolean
  source: string
  note: string
  status: string
  created_at: string
  updated_at: string
}

interface LabPlanRuleRow {
  sku_code: string
  title: string
  subtitle: string
  badge: string
  original_price: string
  validity_mode: 'permanent' | 'fixed_date' | 'duration_days'
  fixed_expires_at?: string
  duration_days?: number
  max_devices: number
  scope: {
    all_lessons?: boolean
    grade_terms?: string[]
    lesson_ids?: string[]
    features?: string[]
    pdf_pack?: boolean
  }
  highlights?: string[]
  enabled: boolean
  sort_order: number
  expires_label?: string
  sku_exists?: boolean
  product_id?: number
  sku_id?: number
  live_price?: string
  product_active?: boolean
}

interface LabClassTaskRow {
  id: number
  task_code: string
  lesson_id: string
  lesson_title: string
  class_label: string
  status: 'active' | 'expired' | 'closed' | string
  completed_count: number
  total_attempts: number
  avg_accuracy: number
  full_score_count: number
  reward_coupon_code?: string
  reward_issued_at?: string
  expires_at: string
  created_at: string
}

interface LabFeatureFlagsState {
  teacher_reward_coupon_enabled: boolean
  teacher_annual_pass_enabled: boolean
  physical_kit_redeem_enabled: boolean
  school_license_enabled: boolean
}

interface LabTeacherRewardRuleState {
  enabled: boolean
  threshold: number
  coupon_type: 'fixed' | 'percent'
  coupon_value: number
  min_amount: number
  max_discount: number
  valid_days: number
  scope_type: 'all' | 'product'
  scope_ref_ids_text: string
  daily_issue_limit: number
  min_correct_required: number
  display_title: string
  display_desc: string
  shop_cta_url: string
}

const activeTab = ref<'codes' | 'plans' | 'tasks' | 'growth' | 'kits'>('codes')
const loading = ref(true)
const notice = ref('')
const errorMsg = ref('')

interface LabKitBatchRow {
  id: number
  batch_no: string
  title: string
  kit_sku: string
  grade_term: string
  plan_slug: string
  validity_days: number
  max_devices: number
  total_count: number
  redeemed_count: number
  status: string
  note: string
  created_at: string
}

const kitsLoading = ref(false)
const kitCreating = ref(false)
const kitBatches = ref<LabKitBatchRow[]>([])
const kitForm = reactive({
  title: '',
  kit_sku: 'KIT-4UP-CIRCUIT',
  grade_term: '全年级上册',
  plan_slug: 'xiaobei_year_all',
  validity_days: 365,
  max_devices: 3,
  total_count: 100,
  note: '',
})

// 班级任务码统计（只读）
const tasksLoading = ref(false)
const taskRows = ref<LabClassTaskRow[]>([])
const taskPagination = ref({
  page: 1,
  page_size: 20,
  total: 0,
  total_page: 1,
})
const taskFilters = reactive({
  keyword: '',
  status: '__all__',
})

const rows = ref<LabEntitlementRow[]>([])
const pagination = ref({
  page: 1,
  page_size: 20,
  total: 0,
  total_page: 1,
})

const filters = reactive({
  keyword: '',
  plan_slug: '__all__',
  status: '__all__',
})

const plansLoading = ref(false)
const plansSaving = ref(false)
const planRules = ref<LabPlanRuleRow[]>([])

// 全局功能灰度开关 & 教师可配置发券规则
const growthLoading = ref(false)
const flagsSaving = ref(false)
const rewardSaving = ref(false)
const annualPassSaving = ref(false)
const annualPassConfig = reactive({
  term_ttl_days: 180,
  max_tasks_per_class: 60,
  sku_code: 'xiaobei_teacher_annual',
  shop_discount_note: '支持整学期 180 天班级任务留存与一键导出班级学情评价 CSV 报表。',
})
const featureFlags = reactive<LabFeatureFlagsState>({
  teacher_reward_coupon_enabled: true,
  teacher_annual_pass_enabled: false,
  physical_kit_redeem_enabled: false,
  school_license_enabled: false,
})
const rewardRule = reactive<LabTeacherRewardRuleState>({
  enabled: true,
  threshold: 15,
  coupon_type: 'fixed',
  coupon_value: 5,
  min_amount: 0,
  max_discount: 0,
  valid_days: 30,
  scope_type: 'all',
  scope_ref_ids_text: '',
  daily_issue_limit: 50,
  min_correct_required: 1,
  display_title: '本班满 {{threshold}} 位同学完成复习，自动解锁教师专属课件券',
  display_desc: '达标后系统自动生成一张一次性商城优惠码，可用于备课箱商城抵扣配套课件与逐字稿。',
  shop_cta_url: 'https://shop.beikevip.site/',
})

// 手动发码弹窗
const grantOpen = ref(false)
const grantSubmitting = ref(false)
const grantError = ref('')
const grantForm = reactive({
  plan_slug: 'xiaobei_term_2026f',
  license_type: 'family' as 'family' | 'school',
  school_name: '',
  email: '',
  validity_mode: '__plan__',
  fixed_expires_at: '2027-02-28',
  duration_days: 365,
  max_devices: 3,
  note: '',
  send_email: true,
})

// 编辑/改期弹窗
const editOpen = ref(false)
const editSubmitting = ref(false)
const editError = ref('')
const editingRow = ref<LabEntitlementRow | null>(null)
const editForm = reactive({
  status: 'active',
  is_permanent: false,
  expires_date: '',
  max_devices: 3,
  email: '',
  note: '',
  clear_wechat_bind: false,
})

// 重发邮件弹窗
const resendOpen = ref(false)
const resendSubmitting = ref(false)
const resendError = ref('')
const resendTarget = ref<LabEntitlementRow | null>(null)
const resendEmail = ref('')

const FEATURE_OPTIONS = [
  { key: 'preview', label: '课前预习' },
  { key: 'review', label: '动手实验复习' },
  { key: 'quiz', label: '高频变形真题' },
  { key: 'mock_exam', label: '期末仿真模拟考' },
  { key: 'pdf_pack', label: '可打印通关手卡' },
]

function showNotice(msg: string) {
  notice.value = msg
  errorMsg.value = ''
  setTimeout(() => {
    if (notice.value === msg) notice.value = ''
  }, 4000)
}

function showError(msg: string) {
  errorMsg.value = msg
  notice.value = ''
}

function extractApiError(err: any, fallback: string): string {
  return err?.response?.data?.msg || err?.message || fallback
}

async function fetchEntitlements(page = pagination.value.page) {
  loading.value = true
  errorMsg.value = ''
  try {
    const res = await adminAPI.getLabEntitlements({
      page,
      page_size: pagination.value.page_size,
      keyword: filters.keyword.trim() || undefined,
      plan_slug: filters.plan_slug === '__all__' ? undefined : filters.plan_slug,
      status: filters.status === '__all__' ? undefined : filters.status,
    })
    const payload = res.data?.data
    rows.value = Array.isArray(payload) ? payload : []
    const pg = res.data?.pagination
    if (pg) {
      pagination.value = {
        page: pg.page || page,
        page_size: pg.page_size || 20,
        total: pg.total || 0,
        total_page: pg.total_page || 1,
      }
    }
  } catch (err) {
    showError(extractApiError(err, '加载实验室会员列表失败'))
  } finally {
    loading.value = false
  }
}

async function fetchPlanRules() {
  plansLoading.value = true
  try {
    const res = await adminAPI.getLabPlanRules()
    const list = res.data?.data?.rules
    planRules.value = Array.isArray(list)
      ? list.map((item: any) => ({
          ...item,
          highlights: Array.isArray(item.highlights) ? item.highlights : [],
          scope: {
            all_lessons: item.scope?.all_lessons !== false,
            grade_terms: Array.isArray(item.scope?.grade_terms) ? item.scope.grade_terms : [],
            lesson_ids: Array.isArray(item.scope?.lesson_ids) ? item.scope.lesson_ids : [],
            features: Array.isArray(item.scope?.features)
              ? item.scope.features
              : ['preview', 'review', 'quiz', 'mock_exam', 'pdf_pack'],
            pdf_pack: item.scope?.pdf_pack !== false,
          },
        }))
      : []
  } catch (err) {
    showError(extractApiError(err, '读取套餐规则失败'))
  } finally {
    plansLoading.value = false
  }
}

function handleSearch() {
  pagination.value.page = 1
  fetchEntitlements(1)
}

function copyText(text: string, label: string) {
  if (!navigator.clipboard) {
    showNotice(`${label}：${text}`)
    return
  }
  navigator.clipboard.writeText(text).then(
    () => showNotice(`已复制${label}：${text}`),
    () => showNotice(`${label}：${text}`),
  )
}

function openGrantModal() {
  grantError.value = ''
  grantForm.plan_slug = planRules.value[0]?.sku_code || 'xiaobei_term_2026f'
  grantForm.email = ''
  grantForm.validity_mode = '__plan__'
  grantForm.fixed_expires_at = '2027-02-28'
  grantForm.duration_days = 365
  grantForm.max_devices = planRules.value[0]?.max_devices || 3
  grantForm.note = ''
  grantForm.send_email = true
  grantOpen.value = true
}

async function submitGrant() {
  grantSubmitting.value = true
  grantError.value = ''
  try {
    const payload: Record<string, unknown> = {
      plan_slug: grantForm.plan_slug,
      license_type: grantForm.license_type,
      school_name: grantForm.license_type === 'school' ? grantForm.school_name.trim() : '',
      email: grantForm.email.trim(),
      max_devices: Number(grantForm.max_devices) || (grantForm.license_type === 'school' ? 100 : 3),
      note: grantForm.note.trim(),
      send_email: grantForm.send_email,
    }
    if (grantForm.validity_mode !== '__plan__') {
      payload.validity_mode = grantForm.validity_mode
      if (grantForm.validity_mode === 'fixed_date') {
        payload.fixed_expires_at = grantForm.fixed_expires_at.trim()
      } else if (grantForm.validity_mode === 'duration_days') {
        payload.duration_days = Number(grantForm.duration_days) || 365
      }
    }
    const res = await adminAPI.createLabEntitlement(payload)
    const createdCode = res.data?.data?.code || ''
    grantOpen.value = false
    showNotice(`手动发码成功：${createdCode}`)
    await fetchEntitlements(1)
  } catch (err) {
    grantError.value = extractApiError(err, '手动发码失败')
  } finally {
    grantSubmitting.value = false
  }
}

function openEditModal(row: LabEntitlementRow) {
  editingRow.value = row
  editError.value = ''
  editForm.status = row.status || 'active'
  editForm.is_permanent = row.is_permanent
  editForm.expires_date = row.expires_at ? row.expires_at.slice(0, 10) : ''
  editForm.max_devices = row.max_devices || 3
  editForm.email = row.email || ''
  editForm.note = row.note || ''
  editForm.clear_wechat_bind = false
  editOpen.value = true
}

async function submitEdit() {
  if (!editingRow.value) return
  editSubmitting.value = true
  editError.value = ''
  try {
    const payload: Record<string, unknown> = {
      status: editForm.status,
      max_devices: Number(editForm.max_devices) || 3,
      email: editForm.email.trim(),
      note: editForm.note.trim(),
      clear_wechat_bind: editForm.clear_wechat_bind,
    }
    if (editForm.is_permanent) {
      payload.set_permanent = true
    } else if (editForm.expires_date.trim()) {
      payload.expires_at = editForm.expires_date.trim()
    }
    await adminAPI.updateLabEntitlement(editingRow.value.id, payload)
    editOpen.value = false
    showNotice(`已更新激活码 ${editingRow.value.code}`)
    await fetchEntitlements()
  } catch (err) {
    editError.value = extractApiError(err, '更新激活码失败')
  } finally {
    editSubmitting.value = false
  }
}

async function quickExtend(row: LabEntitlementRow, days: number) {
  const ok = await confirmAction(`确定为激活码 ${row.code} 顺延 ${days} 天有效期吗？`)
  if (!ok) return
  try {
    await adminAPI.updateLabEntitlement(row.id, { extend_days: days })
    showNotice(`已为 ${row.code} 顺延 ${days} 天`)
    await fetchEntitlements()
  } catch (err) {
    showError(extractApiError(err, '延期失败'))
  }
}

async function toggleStatus(row: LabEntitlementRow) {
  const nextStatus = row.status === 'active' ? 'revoked' : 'active'
  const label = nextStatus === 'revoked' ? '停用' : '恢复启用'
  const ok = await confirmAction(`确定要${label}激活码 ${row.code} 吗？`)
  if (!ok) return
  try {
    await adminAPI.updateLabEntitlement(row.id, { status: nextStatus })
    showNotice(`已${label} ${row.code}`)
    await fetchEntitlements()
  } catch (err) {
    showError(extractApiError(err, '更新状态失败'))
  }
}

async function handleUnbindDevices(row: LabEntitlementRow) {
  const ok = await confirmAction(`确定清空激活码 ${row.code} 当前已绑定的 ${row.bound_device_count} 台设备吗？清空后原设备需重新输入激活码或微信找回。`)
  if (!ok) return
  try {
    await adminAPI.unbindLabEntitlementDevices(row.id)
    showNotice(`已清空 ${row.code} 的已绑定设备`)
    await fetchEntitlements()
  } catch (err) {
    showError(extractApiError(err, '清空绑定设备失败'))
  }
}

function openResendModal(row: LabEntitlementRow) {
  resendTarget.value = row
  resendEmail.value = row.email || ''
  resendError.value = ''
  resendOpen.value = true
}

async function submitResendEmail() {
  if (!resendTarget.value) return
  resendSubmitting.value = true
  resendError.value = ''
  try {
    await adminAPI.resendLabEntitlementEmail(resendTarget.value.id, {
      email: resendEmail.value.trim() || undefined,
    })
    resendOpen.value = false
    showNotice(`已向 ${resendEmail.value.trim() || resendTarget.value.email} 发送激活码邮件`)
  } catch (err) {
    resendError.value = extractApiError(err, '发送邮件失败')
  } finally {
    resendSubmitting.value = false
  }
}

function addPlanRule() {
  planRules.value.push({
    sku_code: `xiaobei_plan_${planRules.value.length + 1}`,
    title: '新实验套餐',
    subtitle: '家庭 3 台设备共享',
    badge: '',
    original_price: '39.90',
    validity_mode: 'duration_days',
    fixed_expires_at: '2027-02-28',
    duration_days: 365,
    max_devices: 3,
    scope: {
      all_lessons: true,
      grade_terms: [],
      lesson_ids: [],
      features: ['preview', 'review', 'quiz', 'mock_exam', 'pdf_pack'],
      pdf_pack: true,
    },
    highlights: ['解锁对应同步实验课与高频变形真题'],
    enabled: true,
    sort_order: (planRules.value.length + 1) * 10,
  })
}

function removePlanRule(index: number) {
  if (planRules.value.length <= 1) {
    showError('至少需要保留 1 条套餐规则')
    return
  }
  planRules.value.splice(index, 1)
}

function toggleRuleFeature(rule: LabPlanRuleRow, featureKey: string) {
  const list = rule.scope.features || []
  if (list.includes(featureKey)) {
    rule.scope.features = list.filter((k) => k !== featureKey)
  } else {
    rule.scope.features = [...list, featureKey]
  }
  rule.scope.pdf_pack = rule.scope.features.includes('pdf_pack')
}

async function saveAllPlanRules() {
  plansSaving.value = true
  errorMsg.value = ''
  try {
    const payload = planRules.value.map((r, idx) => ({
      sku_code: r.sku_code.trim().toLowerCase(),
      title: r.title.trim(),
      subtitle: r.subtitle.trim(),
      badge: r.badge.trim(),
      original_price: r.original_price.trim(),
      validity_mode: r.validity_mode,
      fixed_expires_at: r.validity_mode === 'fixed_date' ? (r.fixed_expires_at || '').trim() : '',
      duration_days: r.validity_mode === 'duration_days' ? Number(r.duration_days) || 365 : 0,
      max_devices: Number(r.max_devices) || 3,
      scope: {
        all_lessons: Boolean(r.scope.all_lessons),
        grade_terms: r.scope.all_lessons ? [] : (r.scope.grade_terms || []).filter(Boolean),
        lesson_ids: r.scope.all_lessons ? [] : (r.scope.lesson_ids || []).filter(Boolean),
        features: r.scope.features || [],
        pdf_pack: (r.scope.features || []).includes('pdf_pack'),
      },
      highlights: (r.highlights || []).map((line) => line.trim()).filter(Boolean),
      enabled: Boolean(r.enabled),
      sort_order: Number(r.sort_order) || (idx + 1) * 10,
    }))
    const res = await adminAPI.updateLabPlanRules({ rules: payload })
    const updated = res.data?.data?.rules
    if (Array.isArray(updated)) {
      planRules.value = updated
    }
    showNotice('套餐规则已保存并即时生效（前端 /play/ 刷新即可看到最新档位）')
  } catch (err) {
    showError(extractApiError(err, '保存套餐规则失败'))
  } finally {
    plansSaving.value = false
  }
}

async function fetchClassTasks(page = taskPagination.value.page) {
  tasksLoading.value = true
  errorMsg.value = ''
  try {
    const res = await adminAPI.getLabClassTasks({
      page,
      page_size: taskPagination.value.page_size,
      keyword: taskFilters.keyword.trim() || undefined,
      status: taskFilters.status !== '__all__' ? taskFilters.status : undefined,
    })
    taskRows.value = res.data?.data || []
    if (res.data?.pagination) {
      taskPagination.value = res.data.pagination
    }
  } catch (err) {
    showError(extractApiError(err, '加载班级任务码统计失败'))
  } finally {
    tasksLoading.value = false
  }
}

async function fetchGrowthSettings() {
  growthLoading.value = true
  errorMsg.value = ''
  try {
    const [flagRes, ruleRes, annualRes] = await Promise.all([
      adminAPI.getLabFeatureFlags(),
      adminAPI.getLabTeacherRewardRule(),
      adminAPI.getLabTeacherAnnualPassConfig(),
    ])
    const ap = annualRes.data?.data
    if (ap) {
      annualPassConfig.term_ttl_days = Number(ap.term_ttl_days) || 180
      annualPassConfig.max_tasks_per_class = Number(ap.max_tasks_per_class) || 60
      annualPassConfig.sku_code = String(ap.sku_code || '')
      annualPassConfig.shop_discount_note = String(ap.shop_discount_note || '')
    }
    const f = flagRes.data?.data
    if (f) {
      featureFlags.teacher_reward_coupon_enabled = Boolean(f.teacher_reward_coupon_enabled)
      featureFlags.teacher_annual_pass_enabled = Boolean(f.teacher_annual_pass_enabled)
      featureFlags.physical_kit_redeem_enabled = Boolean(f.physical_kit_redeem_enabled)
      featureFlags.school_license_enabled = Boolean(f.school_license_enabled)
    }
    const r = ruleRes.data?.data
    if (r) {
      rewardRule.enabled = Boolean(r.enabled)
      rewardRule.threshold = Number(r.threshold) || 15
      rewardRule.coupon_type = r.coupon_type === 'percent' ? 'percent' : 'fixed'
      rewardRule.coupon_value = Number(r.coupon_value) || 5
      rewardRule.min_amount = Number(r.min_amount) || 0
      rewardRule.max_discount = Number(r.max_discount) || 0
      rewardRule.valid_days = Number(r.valid_days) || 30
      rewardRule.scope_type = r.scope_type === 'product' ? 'product' : 'all'
      rewardRule.scope_ref_ids_text = Array.isArray(r.scope_ref_ids) ? r.scope_ref_ids.join(',') : ''
      rewardRule.daily_issue_limit = Number(r.daily_issue_limit) || 0
      rewardRule.min_correct_required = Number(r.min_correct_required) || 0
      rewardRule.display_title = String(r.display_title || '')
      rewardRule.display_desc = String(r.display_desc || '')
      rewardRule.shop_cta_url = String(r.shop_cta_url || 'https://shop.beikevip.site/')
    }
  } catch (err) {
    showError(extractApiError(err, '加载商业开关与发券规则失败'))
  } finally {
    growthLoading.value = false
  }
}

async function saveFeatureFlags() {
  flagsSaving.value = true
  errorMsg.value = ''
  try {
    await adminAPI.updateLabFeatureFlags({ ...featureFlags })
    showNotice('商业功能灰度总控开关已保存并实时生效')
  } catch (err) {
    showError(extractApiError(err, '保存商业功能开关失败'))
  } finally {
    flagsSaving.value = false
  }
}

async function saveTeacherRewardRule() {
  rewardSaving.value = true
  errorMsg.value = ''
  try {
    const scopeIds = rewardRule.scope_ref_ids_text
      .split(/[,，\s]+/)
      .map((s) => Number(s.trim()))
      .filter((n) => Number.isInteger(n) && n > 0)
    await adminAPI.updateLabTeacherRewardRule({
      enabled: rewardRule.enabled,
      threshold: Number(rewardRule.threshold) || 15,
      coupon_type: rewardRule.coupon_type,
      coupon_value: Number(rewardRule.coupon_value) || 5,
      min_amount: Number(rewardRule.min_amount) || 0,
      max_discount: Number(rewardRule.max_discount) || 0,
      valid_days: Number(rewardRule.valid_days) || 30,
      scope_type: rewardRule.scope_type,
      scope_ref_ids: scopeIds,
      daily_issue_limit: Number(rewardRule.daily_issue_limit) || 0,
      min_correct_required: Number(rewardRule.min_correct_required) || 0,
      display_title: rewardRule.display_title.trim(),
      display_desc: rewardRule.display_desc.trim(),
      shop_cta_url: rewardRule.shop_cta_url.trim(),
    })
    showNotice('教师 72h 班级任务码发券规则已保存并即时生效')
  } catch (err) {
    showError(extractApiError(err, '保存教师发券规则失败'))
  } finally {
    rewardSaving.value = false
  }
}

async function saveTeacherAnnualPassConfig() {
  annualPassSaving.value = true
  errorMsg.value = ''
  try {
    await adminAPI.updateLabTeacherAnnualPassConfig({
      term_ttl_days: Number(annualPassConfig.term_ttl_days) || 180,
      max_tasks_per_class: Number(annualPassConfig.max_tasks_per_class) || 60,
      sku_code: annualPassConfig.sku_code.trim(),
      shop_discount_note: annualPassConfig.shop_discount_note.trim(),
    })
    showNotice('教师省心年卡预埋配置已保存（仍受总控开关控制）')
  } catch (err) {
    showError(extractApiError(err, '保存教师年卡配置失败'))
  } finally {
    annualPassSaving.value = false
  }
}

function switchTab(tab: 'codes' | 'plans' | 'tasks' | 'growth' | 'kits') {
  activeTab.value = tab
  if (tab === 'tasks' && taskRows.value.length === 0 && !tasksLoading.value) {
    void fetchClassTasks(1)
  }
  if (tab === 'growth' && !growthLoading.value) {
    void fetchGrowthSettings()
  }
  if (tab === 'kits' && !kitsLoading.value) {
    void fetchKitBatches()
  }
}

async function fetchKitBatches() {
  kitsLoading.value = true
  errorMsg.value = ''
  try {
    const res = await adminAPI.getLabKitBatches({ page: 1, page_size: 50 })
    kitBatches.value = res.data?.data || []
  } catch (err) {
    showError(extractApiError(err, '加载实验盒一物一码批次失败'))
  } finally {
    kitsLoading.value = false
  }
}

async function createKitBatch() {
  if (!kitForm.title.trim()) {
    showError('请填写实验盒批次名称')
    return
  }
  kitCreating.value = true
  errorMsg.value = ''
  try {
    await adminAPI.createLabKitBatch({
      title: kitForm.title.trim(),
      kit_sku: kitForm.kit_sku.trim(),
      grade_term: kitForm.grade_term.trim(),
      plan_slug: kitForm.plan_slug,
      validity_days: Number(kitForm.validity_days) || 365,
      max_devices: Number(kitForm.max_devices) || 3,
      total_count: Number(kitForm.total_count) || 100,
      note: kitForm.note.trim(),
    })
    kitForm.title = ''
    kitForm.note = ''
    showNotice('已批量生成实体实验盒一物一码，可立即导出印刷 CSV')
    await fetchKitBatches()
  } catch (err) {
    showError(extractApiError(err, '批量生成实验盒一物一码失败'))
  } finally {
    kitCreating.value = false
  }
}

async function downloadKitBatchCSV(batch: LabKitBatchRow) {
  try {
    const res = await adminAPI.exportLabKitBatchCSV(batch.id)
    const blob = res.data instanceof Blob ? res.data : new Blob([res.data], { type: 'text/csv;charset=utf-8' })
    const url = URL.createObjectURL(blob)
    const a = document.createElement('a')
    a.href = url
    a.download = `beikexiang-kit-${batch.batch_no}.csv`
    a.click()
    URL.revokeObjectURL(url)
    showNotice(`已导出批次 ${batch.batch_no} 印刷 CSV`)
  } catch (err) {
    showError(extractApiError(err, '导出实验盒 CSV 失败'))
  }
}

async function handleVoidKitBatch(batch: LabKitBatchRow) {
  const ok = await confirmAction(`确定作废批次 ${batch.batch_no} 内所有尚未核销的实验盒码吗？作废后不可恢复。`)
  if (!ok) return
  try {
    await adminAPI.voidLabKitBatch(batch.id)
    showNotice(`已作废批次 ${batch.batch_no}`)
    await fetchKitBatches()
  } catch (err) {
    showError(extractApiError(err, '作废批次失败'))
  }
}

onMounted(async () => {
  await Promise.all([fetchPlanRules(), fetchEntitlements(1)])
})
</script>

<template>
  <div class="space-y-5">
    <div class="flex flex-wrap items-center justify-between gap-3">
      <div>
        <h1 class="text-2xl font-bold tracking-tight">小备科学实验室会员管理</h1>
        <p class="mt-1 text-sm text-muted-foreground">
          管理所有已签发激活码（改期 / 延期 / 设永久 / 清设备 / 手动发码 / 重发邮件），以及按 SKU 映射的多档套餐与内容范围规则。
        </p>
      </div>
      <div class="flex items-center gap-2">
        <Button :variant="activeTab === 'codes' ? 'default' : 'outline'" size="sm" @click="switchTab('codes')">
          激活码台账
        </Button>
        <Button :variant="activeTab === 'plans' ? 'default' : 'outline'" size="sm" @click="switchTab('plans')">
          SKU 套餐规则配置
        </Button>
        <Button :variant="activeTab === 'tasks' ? 'default' : 'outline'" size="sm" @click="switchTab('tasks')">
          班级任务码统计
        </Button>
        <Button :variant="activeTab === 'growth' ? 'default' : 'outline'" size="sm" @click="switchTab('growth')">
          激励券与功能开关
        </Button>
        <Button :variant="activeTab === 'kits' ? 'default' : 'outline'" size="sm" @click="switchTab('kits')">
          实体盒一物一码（预埋）
        </Button>
      </div>
    </div>

    <div v-if="notice" class="rounded-lg border border-emerald-200 bg-emerald-50 px-4 py-2.5 text-sm text-emerald-800">
      {{ notice }}
    </div>
    <div v-if="errorMsg" class="rounded-lg border border-red-200 bg-red-50 px-4 py-2.5 text-sm text-red-700">
      {{ errorMsg }}
    </div>

    <!-- Tab 1: 激活码台账 -->
    <div v-if="activeTab === 'codes'" class="space-y-4">
      <div class="flex flex-wrap items-center gap-3 rounded-xl border bg-card p-4">
        <Input
          v-model="filters.keyword"
          placeholder="搜索激活码 / 订单号 / 邮箱 / 备注"
          class="w-64"
          @keyup.enter="handleSearch"
        />
        <Select v-model="filters.plan_slug" @update:model-value="handleSearch">
          <SelectTrigger class="w-48">
            <SelectValue placeholder="全部套餐" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="__all__">全部套餐</SelectItem>
            <SelectItem v-for="rule in planRules" :key="rule.sku_code" :value="rule.sku_code">
              {{ rule.title }} ({{ rule.sku_code }})
            </SelectItem>
          </SelectContent>
        </Select>
        <Select v-model="filters.status" @update:model-value="handleSearch">
          <SelectTrigger class="w-36">
            <SelectValue placeholder="全部状态" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="__all__">全部状态</SelectItem>
            <SelectItem value="active">正常有效</SelectItem>
            <SelectItem value="revoked">已停用</SelectItem>
          </SelectContent>
        </Select>
        <Button variant="outline" size="sm" @click="handleSearch">查询</Button>
        <div class="ml-auto">
          <Button size="sm" @click="openGrantModal">+ 手动发码</Button>
        </div>
      </div>

      <div class="rounded-xl border bg-card">
        <TableSkeleton v-if="loading" :rows="6" :columns="8" />
        <Table v-else>
          <TableHeader>
            <TableRow>
              <TableHead>激活码</TableHead>
              <TableHead>套餐与来源</TableHead>
              <TableHead>绑定邮箱 / 微信</TableHead>
              <TableHead>有效期</TableHead>
              <TableHead>已绑设备</TableHead>
              <TableHead>状态</TableHead>
              <TableHead>创建时间</TableHead>
              <TableHead class="text-right">操作</TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            <TableRow v-if="rows.length === 0">
              <TableCell colspan="8" class="py-10 text-center text-muted-foreground">
                暂无匹配的实验室会员记录
              </TableCell>
            </TableRow>
            <TableRow v-for="row in rows" :key="row.id">
              <TableCell>
                <div class="font-mono font-semibold text-foreground">{{ row.code }}</div>
                <div class="mt-1 flex gap-2 text-xs">
                  <button
                    type="button"
                    class="text-emerald-700 hover:underline"
                    @click="copyText(row.code, '激活码')"
                  >
                    复制码
                  </button>
                  <button
                    type="button"
                    class="text-blue-600 hover:underline"
                    @click="copyText(`https://beikevip.site/play/?code=${row.code}`, '直达链接')"
                  >
                    复制直达链接
                  </button>
                </div>
              </TableCell>
              <TableCell>
                <div class="font-medium">{{ row.plan_title }}</div>
                <div class="mt-0.5 text-xs text-muted-foreground">
                  <span class="rounded bg-muted px-1.5 py-0.5">
                    {{ row.source === 'manual' ? '后台手动' : row.source === 'kit' ? '实体盒核销' : '商城订单' }}
                  </span>
                  <span
                    v-if="(row as any).license_type === 'school'"
                    class="ml-1.5 rounded bg-indigo-100 px-1.5 py-0.5 font-medium text-indigo-800"
                  >
                    校级授权{{ (row as any).school_name ? ` · ${(row as any).school_name}` : '' }}
                  </span>
                  <span v-if="row.order_no" class="ml-1.5 font-mono">{{ row.order_no }}</span>
                </div>
                <div v-if="row.note" class="mt-0.5 text-xs text-amber-700">备注：{{ row.note }}</div>
              </TableCell>
              <TableCell>
                <div class="text-sm">{{ row.email || '未填邮箱' }}</div>
                <div class="mt-0.5 text-xs">
                  <span
                    v-if="row.has_wechat_bound"
                    class="rounded bg-emerald-100 px-1.5 py-0.5 font-medium text-emerald-800"
                  >
                    微信已绑定（支持一键找回）
                  </span>
                  <span v-else class="text-muted-foreground">微信未绑定</span>
                </div>
              </TableCell>
              <TableCell>
                <span v-if="row.is_permanent" class="rounded bg-amber-100 px-2 py-0.5 text-xs font-semibold text-amber-800">
                  永久有效
                </span>
                <div v-else class="text-sm">
                  <div>{{ row.expires_at ? row.expires_at.slice(0, 10) : '-' }}</div>
                  <span v-if="row.is_expired" class="text-xs font-medium text-red-600">已过期</span>
                </div>
              </TableCell>
              <TableCell>
                <span class="font-mono text-sm">{{ row.bound_device_count }} / {{ row.max_devices }}</span>
              </TableCell>
              <TableCell>
                <span
                  v-if="row.status === 'active' && !row.is_expired"
                  class="rounded-full bg-emerald-100 px-2.5 py-0.5 text-xs font-medium text-emerald-800"
                >
                  有效
                </span>
                <span
                  v-else-if="row.status === 'revoked'"
                  class="rounded-full bg-red-100 px-2.5 py-0.5 text-xs font-medium text-red-700"
                >
                  已停用
                </span>
                <span
                  v-else
                  class="rounded-full bg-gray-100 px-2.5 py-0.5 text-xs font-medium text-gray-700"
                >
                  已过期
                </span>
              </TableCell>
              <TableCell class="text-xs text-muted-foreground">
                {{ formatDate(row.created_at) }}
              </TableCell>
              <TableCell class="text-right">
                <div class="flex flex-wrap justify-end gap-1.5">
                  <Button variant="outline" size="sm" @click="openEditModal(row)">编辑/改期</Button>
                  <Button v-if="!row.is_permanent" variant="outline" size="sm" @click="quickExtend(row, 30)">+30天</Button>
                  <Button variant="outline" size="sm" @click="openResendModal(row)">发邮件</Button>
                  <Button
                    v-if="row.bound_device_count > 0"
                    variant="outline"
                    size="sm"
                    @click="handleUnbindDevices(row)"
                  >
                    清设备
                  </Button>
                  <Button
                    :variant="row.status === 'active' ? 'destructive' : 'secondary'"
                    size="sm"
                    @click="toggleStatus(row)"
                  >
                    {{ row.status === 'active' ? '停用' : '恢复' }}
                  </Button>
                </div>
              </TableCell>
            </TableRow>
          </TableBody>
        </Table>
      </div>

      <ListPagination
        :page="pagination.page"
        :total-page="pagination.total_page"
        :total="pagination.total"
        @change="(p: number) => fetchEntitlements(p)"
      />
    </div>

    <!-- Tab 2: SKU 套餐规则配置 -->
    <div v-else-if="activeTab === 'plans'" class="space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-3 rounded-xl border bg-card p-4">
        <div class="text-sm text-muted-foreground">
          每条规则通过 <code class="rounded bg-muted px-1 py-0.5 font-mono">sku_code</code>（须以 <code class="font-mono">xiaobei_</code> 开头）自动对接商城里的商品 SKU 价格与库存；保存后前台 <code class="font-mono">/play/</code> 弹窗即时更新多档价格锚点。
        </div>
        <div class="flex gap-2">
          <Button variant="outline" size="sm" @click="addPlanRule">+ 新增套餐规则</Button>
          <Button size="sm" :disabled="plansSaving" @click="saveAllPlanRules">
            {{ plansSaving ? '正在保存…' : '保存全部规则' }}
          </Button>
        </div>
      </div>

      <div v-if="plansLoading" class="py-10 text-center text-sm text-muted-foreground">正在加载套餐规则…</div>

      <div v-else class="space-y-4">
        <div v-for="(rule, idx) in planRules" :key="idx" class="rounded-xl border bg-card p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2 border-b pb-3">
            <div class="flex flex-wrap items-center gap-2">
              <span class="font-mono text-sm font-bold text-emerald-700">{{ rule.sku_code || '未命名 SKU' }}</span>
              <span
                v-if="rule.sku_exists && rule.product_active"
                class="rounded-full bg-emerald-100 px-2.5 py-0.5 text-xs font-medium text-emerald-800"
              >
                商城已上架 · 现价 ¥{{ rule.live_price }}
              </span>
              <span
                v-else
                class="rounded-full bg-amber-100 px-2.5 py-0.5 text-xs font-medium text-amber-800"
              >
                商城未创建/未上架该 SKU（前台将自动隐藏此档）
              </span>
            </div>
            <div class="flex items-center gap-3">
              <label class="flex items-center gap-1.5 text-sm">
                <input v-model="rule.enabled" type="checkbox" class="h-4 w-4" />
                启用该规则
              </label>
              <Button variant="ghost" size="sm" class="text-red-600" @click="removePlanRule(idx)">删除</Button>
            </div>
          </div>

          <div class="grid gap-3 md:grid-cols-3">
            <div>
              <label class="mb-1 block text-xs font-medium text-muted-foreground">关联商城 SKU 编码（xiaobei_*）</label>
              <Input v-model="rule.sku_code" placeholder="例如 xiaobei_term_2026f" />
            </div>
            <div>
              <label class="mb-1 block text-xs font-medium text-muted-foreground">前台展示套餐标题</label>
              <Input v-model="rule.title" placeholder="本学期上册必考实验冲刺包" />
            </div>
            <div>
              <label class="mb-1 block text-xs font-medium text-muted-foreground">营销角标（选填）</label>
              <Input v-model="rule.badge" placeholder="例如 期末主力推荐 / 寒假预习超值" />
            </div>
            <div>
              <label class="mb-1 block text-xs font-medium text-muted-foreground">副标题</label>
              <Input v-model="rule.subtitle" placeholder="简短描述覆盖范围与设备数" />
            </div>
            <div>
              <label class="mb-1 block text-xs font-medium text-muted-foreground">划线原价（价格锚点，元）</label>
              <Input v-model="rule.original_price" placeholder="例如 39.90 或 128.00" />
            </div>
            <div class="grid grid-cols-2 gap-2">
              <div>
                <label class="mb-1 block text-xs font-medium text-muted-foreground">家庭设备上限</label>
                <Input v-model.number="rule.max_devices" type="number" min="1" max="20" />
              </div>
              <div>
                <label class="mb-1 block text-xs font-medium text-muted-foreground">展示排序</label>
                <Input v-model.number="rule.sort_order" type="number" />
              </div>
            </div>
          </div>

          <div class="grid gap-3 md:grid-cols-3">
            <div>
              <label class="mb-1 block text-xs font-medium text-muted-foreground">有效期模式</label>
              <Select v-model="rule.validity_mode">
                <SelectTrigger>
                  <SelectValue />
                </SelectTrigger>
                <SelectContent>
                  <SelectItem value="fixed_date">固定截止日（按学期）</SelectItem>
                  <SelectItem value="duration_days">购买后 N 天有效（按年/半年）</SelectItem>
                  <SelectItem value="permanent">永久有效（按册买断）</SelectItem>
                </SelectContent>
              </Select>
            </div>
            <div v-if="rule.validity_mode === 'fixed_date'">
              <label class="mb-1 block text-xs font-medium text-muted-foreground">固定截止日期（YYYY-MM-DD）</label>
              <Input v-model="rule.fixed_expires_at" type="date" />
            </div>
            <div v-if="rule.validity_mode === 'duration_days'">
              <label class="mb-1 block text-xs font-medium text-muted-foreground">有效天数（天）</label>
              <Input v-model.number="rule.duration_days" type="number" min="1" max="3650" />
            </div>
          </div>

          <div class="rounded-lg bg-muted/40 p-3 space-y-3">
            <div class="flex flex-wrap items-center gap-4">
              <label class="flex items-center gap-1.5 text-sm font-medium">
                <input v-model="rule.scope.all_lessons" type="checkbox" class="h-4 w-4" />
                解锁全站全部实验课（关闭后可按册次/单课限定范围）
              </label>
            </div>
            <div v-if="!rule.scope.all_lessons" class="grid gap-3 md:grid-cols-2">
              <div>
                <label class="mb-1 block text-xs font-medium text-muted-foreground">限定年级册次（英文逗号分隔，如 三年级上册,四年级上册）</label>
                <Input
                  :model-value="(rule.scope.grade_terms || []).join(',')"
                  @update:model-value="(v: string | number) => (rule.scope.grade_terms = String(v).split(',').map((s) => s.trim()).filter(Boolean))"
                />
              </div>
              <div>
                <label class="mb-1 block text-xs font-medium text-muted-foreground">限定单课 ID（英文逗号分隔，如 elastic-car,gravity-car）</label>
                <Input
                  :model-value="(rule.scope.lesson_ids || []).join(',')"
                  @update:model-value="(v: string | number) => (rule.scope.lesson_ids = String(v).split(',').map((s) => s.trim()).filter(Boolean))"
                />
              </div>
            </div>
            <div>
              <div class="mb-1.5 text-xs font-medium text-muted-foreground">开放功能模块</div>
              <div class="flex flex-wrap gap-3">
                <label v-for="feat in FEATURE_OPTIONS" :key="feat.key" class="flex items-center gap-1.5 text-xs">
                  <input
                    type="checkbox"
                    class="h-3.5 w-3.5"
                    :checked="(rule.scope.features || []).includes(feat.key)"
                    @change="toggleRuleFeature(rule, feat.key)"
                  />
                  {{ feat.label }}
                </label>
              </div>
            </div>
            <div>
              <label class="mb-1 block text-xs font-medium text-muted-foreground">前台卡片卖点列表（每行 1 条，建议 3 条）</label>
              <textarea
                class="w-full rounded-md border bg-background px-3 py-2 text-sm"
                rows="3"
                :value="(rule.highlights || []).join('\n')"
                @input="(e: Event) => (rule.highlights = (e.target as HTMLTextAreaElement).value.split('\n'))"
              />
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Tab 3: 班级任务码统计（只读） -->
    <div v-else-if="activeTab === 'tasks'" class="space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-3 rounded-xl border bg-card p-4">
        <div class="flex flex-wrap items-center gap-2.5">
          <Input
            v-model="taskFilters.keyword"
            placeholder="搜索任务码 / 课例 / 班级名"
            class="w-64"
            @keyup.enter="fetchClassTasks(1)"
          />
          <Select v-model="taskFilters.status" @update:model-value="fetchClassTasks(1)">
            <SelectTrigger class="w-36"><SelectValue placeholder="任务状态" /></SelectTrigger>
            <SelectContent>
              <SelectItem value="__all__">全部状态</SelectItem>
              <SelectItem value="active">进行中 (72h)</SelectItem>
              <SelectItem value="expired">已过期</SelectItem>
              <SelectItem value="closed">已关闭</SelectItem>
            </SelectContent>
          </Select>
          <Button variant="secondary" size="sm" @click="fetchClassTasks(1)">查询</Button>
        </div>
        <Button variant="outline" size="sm" :disabled="tasksLoading" @click="fetchClassTasks(taskPagination.page)">
          {{ tasksLoading ? '刷新中…' : '刷新统计' }}
        </Button>
      </div>

      <div class="rounded-xl border bg-card overflow-x-auto">
        <TableSkeleton v-if="tasksLoading" :columns="8" :rows="6" />
        <Table v-else>
          <TableHeader>
            <TableRow>
              <TableHead>任务码</TableHead>
              <TableHead>课例</TableHead>
              <TableHead>班级标签</TableHead>
              <TableHead>状态</TableHead>
              <TableHead>已交学号 / 人次</TableHead>
              <TableHead>平均正确率</TableHead>
              <TableHead>满星人数</TableHead>
              <TableHead>已发奖励券</TableHead>
              <TableHead>创建 / 截止时间</TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            <TableRow v-if="taskRows.length === 0">
              <TableCell colspan="9" class="py-10 text-center text-muted-foreground">暂无班级任务码记录</TableCell>
            </TableRow>
            <TableRow v-for="task in taskRows" :key="task.id">
              <TableCell>
                <span class="font-mono text-sm font-bold text-emerald-700">{{ task.task_code }}</span>
              </TableCell>
              <TableCell>
                <div class="text-sm font-medium">{{ task.lesson_title || task.lesson_id }}</div>
                <div class="font-mono text-xs text-muted-foreground">{{ task.lesson_id }}</div>
              </TableCell>
              <TableCell>
                <span class="text-sm">{{ task.class_label || '未填班级' }}</span>
              </TableCell>
              <TableCell>
                <span
                  v-if="task.status === 'active'"
                  class="rounded-full bg-emerald-100 px-2.5 py-0.5 text-xs font-medium text-emerald-800"
                >
                  进行中
                </span>
                <span
                  v-else-if="task.status === 'expired'"
                  class="rounded-full bg-gray-100 px-2.5 py-0.5 text-xs font-medium text-gray-700"
                >
                  已过期
                </span>
                <span
                  v-else
                  class="rounded-full bg-red-100 px-2.5 py-0.5 text-xs font-medium text-red-700"
                >
                  已关闭
                </span>
              </TableCell>
              <TableCell>
                <span class="font-mono text-sm font-semibold">{{ task.completed_count }}</span>
                <span class="text-xs text-muted-foreground"> 人（{{ task.total_attempts }} 次）</span>
              </TableCell>
              <TableCell>
                <span class="font-mono text-sm">{{ task.completed_count > 0 ? `${task.avg_accuracy}%` : '-' }}</span>
              </TableCell>
              <TableCell>
                <span class="font-mono text-sm">{{ task.full_score_count }}</span>
              </TableCell>
              <TableCell>
                <div v-if="task.reward_coupon_code" class="space-y-0.5">
                  <button
                    type="button"
                    class="font-mono text-xs font-bold text-amber-700 hover:underline"
                    @click="copyText(task.reward_coupon_code, '奖励优惠码')"
                  >
                    {{ task.reward_coupon_code }}
                  </button>
                  <div v-if="task.reward_issued_at" class="text-[11px] text-muted-foreground">
                    {{ formatDate(task.reward_issued_at) }}
                  </div>
                </div>
                <span v-else class="text-xs text-muted-foreground">未触发</span>
              </TableCell>
              <TableCell class="text-xs text-muted-foreground">
                <div>建：{{ formatDate(task.created_at) }}</div>
                <div>止：{{ formatDate(task.expires_at) }}</div>
              </TableCell>
            </TableRow>
          </TableBody>
        </Table>
      </div>

      <ListPagination
        :page="taskPagination.page"
        :total-page="taskPagination.total_page"
        :total="taskPagination.total"
        @change="(p: number) => fetchClassTasks(p)"
      />
    </div>

    <!-- Tab 4: 激励券与商业功能灰度开关 -->
    <div v-else-if="activeTab === 'growth'" class="space-y-5">
      <div class="rounded-xl border bg-card p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="text-lg font-semibold">商业功能灰度总控开关（Feature Flags）</h2>
            <p class="text-xs text-muted-foreground mt-0.5">
              控制尚未正式上线的商业模块（如教师省心年卡、实体实验盒一物一码、校级授权），关闭时前端完全隐藏不外露。
            </p>
          </div>
          <Button size="sm" :disabled="flagsSaving || growthLoading" @click="saveFeatureFlags">
            {{ flagsSaving ? '保存中…' : '保存开关配置' }}
          </Button>
        </div>

        <div class="grid gap-3 md:grid-cols-2">
          <label class="flex items-start justify-between gap-3 rounded-lg border p-3.5 cursor-pointer">
            <div>
              <div class="text-sm font-medium">教师任务码达标自动发券</div>
              <div class="text-xs text-muted-foreground mt-0.5">开启后，72h 班级任务达标时自动向老师发放可配置商城优惠码。</div>
            </div>
            <input v-model="featureFlags.teacher_reward_coupon_enabled" type="checkbox" class="mt-1 h-4 w-4 accent-emerald-600" />
          </label>
          <label class="flex items-start justify-between gap-3 rounded-lg border p-3.5 cursor-pointer">
            <div>
              <div class="text-sm font-medium">教师省心年卡入口（暂缓上线）</div>
              <div class="text-xs text-muted-foreground mt-0.5">默认关闭；待全册配套课件与年卡 SKU 备齐后一键放量。</div>
            </div>
            <input v-model="featureFlags.teacher_annual_pass_enabled" type="checkbox" class="mt-1 h-4 w-4 accent-emerald-600" />
          </label>
          <label class="flex items-start justify-between gap-3 rounded-lg border p-3.5 cursor-pointer">
            <div>
              <div class="text-sm font-medium">实体实验盒一物一码兑换（暂缓上线）</div>
              <div class="text-xs text-muted-foreground mt-0.5">默认关闭；待实体实验盒供应链确定后再开启兑换入口。</div>
            </div>
            <input v-model="featureFlags.physical_kit_redeem_enabled" type="checkbox" class="mt-1 h-4 w-4 accent-emerald-600" />
          </label>
          <label class="flex items-start justify-between gap-3 rounded-lg border p-3.5 cursor-pointer">
            <div>
              <div class="text-sm font-medium">学校 / 教研组授权入口（暂缓上线）</div>
              <div class="text-xs text-muted-foreground mt-0.5">默认关闭；个体工商户阶段先不对外展示对公发票与校采入口。</div>
            </div>
            <input v-model="featureFlags.school_license_enabled" type="checkbox" class="mt-1 h-4 w-4 accent-emerald-600" />
          </label>
        </div>
      </div>

      <div class="rounded-xl border bg-card p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="text-lg font-semibold">教师 72h 班级任务码奖励券规则（全参数可配置）</h2>
            <p class="text-xs text-muted-foreground mt-0.5">
              无任何硬编码金额：可随时调整达标人数、固定立减/百分比折扣、满减门槛、有效天数、适用范围与每日防刷上限。
            </p>
          </div>
          <Button size="sm" :disabled="rewardSaving || growthLoading" @click="saveTeacherRewardRule">
            {{ rewardSaving ? '保存中…' : '保存发券规则' }}
          </Button>
        </div>

        <div class="grid gap-4 md:grid-cols-3">
          <label class="flex items-center gap-2 text-sm font-medium md:col-span-3">
            <input v-model="rewardRule.enabled" type="checkbox" class="h-4 w-4 accent-emerald-600" />
            <span>启用本发券规则（关闭后新任务不显示激励进度条，已发历史券仍可查看）</span>
          </label>

          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">达标有效学号数（1~60）</label>
            <Input v-model.number="rewardRule.threshold" type="number" min="1" max="60" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">优惠券类型</label>
            <Select v-model="rewardRule.coupon_type">
              <SelectTrigger><SelectValue /></SelectTrigger>
              <SelectContent>
                <SelectItem value="fixed">固定立减金额（元）</SelectItem>
                <SelectItem value="percent">百分比立减（如 15 = 减 15%）</SelectItem>
              </SelectContent>
            </Select>
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">
              {{ rewardRule.coupon_type === 'percent' ? '立减百分比（1~99）' : '立减金额（元）' }}
            </label>
            <Input v-model.number="rewardRule.coupon_value" type="number" step="0.1" min="0.1" />
          </div>

          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">满减门槛（元，0=无门槛）</label>
            <Input v-model.number="rewardRule.min_amount" type="number" step="0.1" min="0" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">封顶优惠（元，百分比券可选，0=不封顶）</label>
            <Input v-model.number="rewardRule.max_discount" type="number" step="0.1" min="0" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">优惠券有效天数（1~365）</label>
            <Input v-model.number="rewardRule.valid_days" type="number" min="1" max="365" />
          </div>

          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">适用商品范围</label>
            <Select v-model="rewardRule.scope_type">
              <SelectTrigger><SelectValue /></SelectTrigger>
              <SelectContent>
                <SelectItem value="all">全场商品通用</SelectItem>
                <SelectItem value="product">指定商品 ID</SelectItem>
              </SelectContent>
            </Select>
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">指定商品 ID（逗号分隔，范围选指定时生效）</label>
            <Input v-model="rewardRule.scope_ref_ids_text" placeholder="例如：12,15,28" :disabled="rewardRule.scope_type !== 'product'" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">全站每日发券上限（0=不限制）</label>
            <Input v-model.number="rewardRule.daily_issue_limit" type="number" min="0" max="10000" />
          </div>

          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">有效提交至少答对题数（防刷）</label>
            <Input v-model.number="rewardRule.min_correct_required" type="number" min="0" max="20" />
          </div>
          <div class="space-y-1 md:col-span-2">
            <label class="text-xs font-medium text-muted-foreground">去商城用券跳转链接</label>
            <Input v-model="rewardRule.shop_cta_url" placeholder="https://shop.beikevip.site/" />
          </div>

          <div class="space-y-1 md:col-span-3">
            <label class="text-xs font-medium text-muted-foreground">前端展示标题（支持 {{ '\{\{threshold\}\}' }} 占位符）</label>
            <Input v-model="rewardRule.display_title" />
          </div>
          <div class="space-y-1 md:col-span-3">
            <label class="text-xs font-medium text-muted-foreground">前端展示说明</label>
            <Input v-model="rewardRule.display_desc" />
          </div>
        </div>
      </div>

      <div class="rounded-xl border bg-card p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <div class="flex items-center gap-2">
              <h2 class="text-lg font-semibold">教师省心年卡预埋配置</h2>
              <span
                class="rounded-full px-2.5 py-0.5 text-xs font-medium"
                :class="featureFlags.teacher_annual_pass_enabled ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800'"
              >
                {{ featureFlags.teacher_annual_pass_enabled ? '已开启' : '默认关闭 · 暂缓上线' }}
              </span>
            </div>
            <p class="text-xs text-muted-foreground mt-0.5">
              开启总控开关「教师省心年卡入口」后生效：放开整学期任务码保留时长（最长 365 天）与班级学情评价 CSV 一键导出。
            </p>
          </div>
          <Button size="sm" :disabled="annualPassSaving || growthLoading" @click="saveTeacherAnnualPassConfig">
            {{ annualPassSaving ? '保存中…' : '保存年卡配置' }}
          </Button>
        </div>

        <div class="grid gap-4 md:grid-cols-3">
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">学期长效任务保留天数（30~365）</label>
            <Input v-model.number="annualPassConfig.term_ttl_days" type="number" min="30" max="365" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">单学期任务配额参考</label>
            <Input v-model.number="annualPassConfig.max_tasks_per_class" type="number" min="1" max="500" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">关联商城年卡 SKU 编码</label>
            <Input v-model="annualPassConfig.sku_code" placeholder="xiaobei_teacher_annual" />
          </div>
          <div class="space-y-1 md:col-span-3">
            <label class="text-xs font-medium text-muted-foreground">年卡权益说明文案</label>
            <Input v-model="annualPassConfig.shop_discount_note" />
          </div>
        </div>
      </div>
    </div>

    <!-- Tab 5: 实体实验盒一物一码制码与导出（受 physical_kit_redeem_enabled 总控开关约束） -->
    <div v-else class="space-y-5">
      <div class="rounded-xl border bg-card p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <div class="flex items-center gap-2">
              <h2 class="text-lg font-semibold">实体同步实验盒一物一码批量制码</h2>
              <span
                class="rounded-full px-2.5 py-0.5 text-xs font-medium"
                :class="featureFlags.physical_kit_redeem_enabled ? 'bg-emerald-100 text-emerald-800' : 'bg-amber-100 text-amber-800'"
              >
                {{ featureFlags.physical_kit_redeem_enabled ? '核销已开启' : '默认关闭 · 暂缓上线' }}
              </span>
            </div>
            <p class="text-xs text-muted-foreground mt-0.5">
              提前建批并导出含 <code>?kit=BKKIT-...</code> 二维码直达链接的工厂印刷 CSV；前台核销入口需在「激励券与功能开关」打开总控开关后对外生效。
            </p>
          </div>
          <Button size="sm" :disabled="kitCreating" @click="createKitBatch">
            {{ kitCreating ? '制码中…' : '+ 批量生成盒码' }}
          </Button>
        </div>

        <div class="grid gap-3 md:grid-cols-4">
          <div class="space-y-1 md:col-span-2">
            <label class="text-xs font-medium text-muted-foreground">批次 / 实验盒名称</label>
            <Input v-model="kitForm.title" placeholder="例如：四年级上册电学同步实验盒（首批）" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">实验盒 SKU 编号</label>
            <Input v-model="kitForm.kit_sku" placeholder="KIT-4UP-CIRCUIT" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">适用年级范围</label>
            <Input v-model="kitForm.grade_term" placeholder="全年级上册 / 四年级上册" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">制码数量（1~5000）</label>
            <Input v-model.number="kitForm.total_count" type="number" min="1" max="5000" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">激活有效天数</label>
            <Input v-model.number="kitForm.validity_days" type="number" min="30" max="3650" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">单码家庭设备上限</label>
            <Input v-model.number="kitForm.max_devices" type="number" min="1" max="10" />
          </div>
          <div class="space-y-1">
            <label class="text-xs font-medium text-muted-foreground">供应商 / 印刷备注</label>
            <Input v-model="kitForm.note" placeholder="选填" />
          </div>
        </div>
      </div>

      <div class="rounded-xl border bg-card overflow-x-auto">
        <TableSkeleton v-if="kitsLoading" :rows="4" :columns="7" />
        <Table v-else>
          <TableHeader>
            <TableRow>
              <TableHead>批次号</TableHead>
              <TableHead>实验盒名称 / SKU</TableHead>
              <TableHead>适用范围</TableHead>
              <TableHead>已核销 / 总数</TableHead>
              <TableHead>状态</TableHead>
              <TableHead>创建时间</TableHead>
              <TableHead class="text-right">操作</TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            <TableRow v-if="kitBatches.length === 0">
              <TableCell colspan="7" class="py-10 text-center text-muted-foreground">
                暂无实体实验盒制码批次
              </TableCell>
            </TableRow>
            <TableRow v-for="b in kitBatches" :key="b.id">
              <TableCell class="font-mono text-sm font-bold text-emerald-700">{{ b.batch_no }}</TableCell>
              <TableCell>
                <div class="font-medium">{{ b.title }}</div>
                <div class="font-mono text-xs text-muted-foreground">{{ b.kit_sku || '-' }}</div>
              </TableCell>
              <TableCell class="text-sm">{{ b.grade_term || '全年级' }} · {{ b.validity_days }}天</TableCell>
              <TableCell class="font-mono text-sm">{{ b.redeemed_count }} / {{ b.total_count }}</TableCell>
              <TableCell>
                <span
                  class="rounded-full px-2.5 py-0.5 text-xs font-medium"
                  :class="b.status === 'active' ? 'bg-emerald-100 text-emerald-800' : 'bg-red-100 text-red-700'"
                >
                  {{ b.status === 'active' ? '有效' : '已作废' }}
                </span>
              </TableCell>
              <TableCell class="text-xs text-muted-foreground">{{ formatDate(b.created_at) }}</TableCell>
              <TableCell class="text-right">
                <div class="flex justify-end gap-2">
                  <Button variant="outline" size="sm" @click="downloadKitBatchCSV(b)">导出印刷 CSV</Button>
                  <Button v-if="b.status === 'active'" variant="destructive" size="sm" @click="handleVoidKitBatch(b)">
                    作废未用码
                  </Button>
                </div>
              </TableCell>
            </TableRow>
          </TableBody>
        </Table>
      </div>
    </div>

    <!-- 手动发码弹窗 -->
    <Dialog v-model:open="grantOpen">
      <DialogContent class="sm:max-w-lg">
        <DialogHeader>
          <DialogTitle>手动签发实验室激活码</DialogTitle>
        </DialogHeader>
        <div class="space-y-3 py-2">
          <div v-if="grantError" class="rounded bg-red-50 px-3 py-2 text-xs text-red-700">{{ grantError }}</div>
          <div>
            <label class="mb-1 block text-xs font-medium">选择套餐模板</label>
            <Select v-model="grantForm.plan_slug">
              <SelectTrigger><SelectValue /></SelectTrigger>
              <SelectContent>
                <SelectItem v-for="rule in planRules" :key="rule.sku_code" :value="rule.sku_code">
                  {{ rule.title }} ({{ rule.sku_code }})
                </SelectItem>
              </SelectContent>
            </Select>
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="mb-1 block text-xs font-medium">授权主体类型</label>
              <Select v-model="grantForm.license_type">
                <SelectTrigger><SelectValue /></SelectTrigger>
                <SelectContent>
                  <SelectItem value="family">家庭 / 个人激活码（≤20 台）</SelectItem>
                  <SelectItem value="school">校级授权预埋码（≤500 台 · 默认关）</SelectItem>
                </SelectContent>
              </Select>
            </div>
            <div v-if="grantForm.license_type === 'school'">
              <label class="mb-1 block text-xs font-medium">授权学校 / 教研组名称</label>
              <Input v-model="grantForm.school_name" placeholder="例如：XX 实验小学科学组" />
            </div>
          </div>
          <div>
            <label class="mb-1 block text-xs font-medium">受赠/用户邮箱（选填，用于邮件发码与自助找回）</label>
            <Input v-model="grantForm.email" type="email" placeholder="parent@example.com" />
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="mb-1 block text-xs font-medium">有效期覆盖</label>
              <Select v-model="grantForm.validity_mode">
                <SelectTrigger><SelectValue /></SelectTrigger>
                <SelectContent>
                  <SelectItem value="__plan__">沿用套餐默认</SelectItem>
                  <SelectItem value="permanent">永久有效</SelectItem>
                  <SelectItem value="fixed_date">指定截止日期</SelectItem>
                  <SelectItem value="duration_days">按天数计算</SelectItem>
                </SelectContent>
              </Select>
            </div>
            <div>
              <label class="mb-1 block text-xs font-medium">
                {{ grantForm.license_type === 'school' ? '校级设备白名单上限（≤500）' : '家庭设备上限（≤20）' }}
              </label>
              <Input
                v-model.number="grantForm.max_devices"
                type="number"
                min="1"
                :max="grantForm.license_type === 'school' ? 500 : 20"
              />
            </div>
          </div>
          <div v-if="grantForm.validity_mode === 'fixed_date'">
            <label class="mb-1 block text-xs font-medium">截止日期</label>
            <Input v-model="grantForm.fixed_expires_at" type="date" />
          </div>
          <div v-if="grantForm.validity_mode === 'duration_days'">
            <label class="mb-1 block text-xs font-medium">有效天数</label>
            <Input v-model.number="grantForm.duration_days" type="number" min="1" max="3650" />
          </div>
          <div>
            <label class="mb-1 block text-xs font-medium">后台备注（如线下收款 / 种子老师赠课）</label>
            <Input v-model="grantForm.note" placeholder="选填" />
          </div>
          <label class="flex items-center gap-2 text-sm">
            <input v-model="grantForm.send_email" type="checkbox" class="h-4 w-4" />
            签发后立即向该邮箱发送激活码邮件
          </label>
        </div>
        <DialogFooter>
          <Button variant="outline" @click="grantOpen = false">取消</Button>
          <Button :disabled="grantSubmitting" @click="submitGrant">
            {{ grantSubmitting ? '生成中…' : '立即生成激活码' }}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>

    <!-- 编辑/改期弹窗 -->
    <Dialog v-model:open="editOpen">
      <DialogContent class="sm:max-w-lg">
        <DialogHeader>
          <DialogTitle>编辑激活码：{{ editingRow?.code }}</DialogTitle>
        </DialogHeader>
        <div class="space-y-3 py-2">
          <div v-if="editError" class="rounded bg-red-50 px-3 py-2 text-xs text-red-700">{{ editError }}</div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="mb-1 block text-xs font-medium">状态</label>
              <Select v-model="editForm.status">
                <SelectTrigger><SelectValue /></SelectTrigger>
                <SelectContent>
                  <SelectItem value="active">正常有效</SelectItem>
                  <SelectItem value="revoked">已停用</SelectItem>
                </SelectContent>
              </Select>
            </div>
            <div>
              <label class="mb-1 block text-xs font-medium">家庭设备上限</label>
              <Input v-model.number="editForm.max_devices" type="number" min="1" max="20" />
            </div>
          </div>
          <label class="flex items-center gap-2 text-sm font-medium">
            <input v-model="editForm.is_permanent" type="checkbox" class="h-4 w-4" />
            设为永久有效（不过期）
          </label>
          <div v-if="!editForm.is_permanent">
            <label class="mb-1 block text-xs font-medium">指定到期日期（YYYY-MM-DD）</label>
            <Input v-model="editForm.expires_date" type="date" />
          </div>
          <div>
            <label class="mb-1 block text-xs font-medium">绑定邮箱</label>
            <Input v-model="editForm.email" type="email" placeholder="parent@example.com" />
          </div>
          <div>
            <label class="mb-1 block text-xs font-medium">备注</label>
            <Input v-model="editForm.note" />
          </div>
          <label v-if="editingRow?.has_wechat_bound" class="flex items-center gap-2 text-xs text-amber-700">
            <input v-model="editForm.clear_wechat_bind" type="checkbox" class="h-4 w-4" />
            解除当前已绑定的微信（允许其他微信号重新绑定）
          </label>
        </div>
        <DialogFooter>
          <Button variant="outline" @click="editOpen = false">取消</Button>
          <Button :disabled="editSubmitting" @click="submitEdit">
            {{ editSubmitting ? '保存中…' : '保存修改' }}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>

    <!-- 重发邮件弹窗 -->
    <Dialog v-model:open="resendOpen">
      <DialogContent class="sm:max-w-md">
        <DialogHeader>
          <DialogTitle>重发激活码邮件（{{ resendTarget?.code }}）</DialogTitle>
        </DialogHeader>
        <div class="space-y-3 py-2">
          <div v-if="resendError" class="rounded bg-red-50 px-3 py-2 text-xs text-red-700">{{ resendError }}</div>
          <div>
            <label class="mb-1 block text-xs font-medium">收件人邮箱</label>
            <Input v-model="resendEmail" type="email" placeholder="请输入收件邮箱" />
          </div>
        </div>
        <DialogFooter>
          <Button variant="outline" @click="resendOpen = false">取消</Button>
          <Button :disabled="resendSubmitting" @click="submitResendEmail">
            {{ resendSubmitting ? '发送中…' : '立即发送' }}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  </div>
</template>
