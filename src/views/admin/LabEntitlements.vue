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
  expires_at: string
  created_at: string
}

const activeTab = ref<'codes' | 'plans' | 'tasks'>('codes')
const loading = ref(true)
const notice = ref('')
const errorMsg = ref('')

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

// 手动发码弹窗
const grantOpen = ref(false)
const grantSubmitting = ref(false)
const grantError = ref('')
const grantForm = reactive({
  plan_slug: 'xiaobei_term_2026f',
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
      email: grantForm.email.trim(),
      max_devices: Number(grantForm.max_devices) || 3,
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

function switchTab(tab: 'codes' | 'plans' | 'tasks') {
  activeTab.value = tab
  if (tab === 'tasks' && taskRows.value.length === 0 && !tasksLoading.value) {
    void fetchClassTasks(1)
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
                  <span class="rounded bg-muted px-1.5 py-0.5">{{ row.source === 'manual' ? '后台手动' : '商城订单' }}</span>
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
    <div v-else class="space-y-4">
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
              <TableHead>创建 / 截止时间</TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            <TableRow v-if="taskRows.length === 0">
              <TableCell colspan="8" class="py-10 text-center text-muted-foreground">暂无班级任务码记录</TableCell>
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
              <label class="mb-1 block text-xs font-medium">家庭设备上限</label>
              <Input v-model.number="grantForm.max_devices" type="number" min="1" max="20" />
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
