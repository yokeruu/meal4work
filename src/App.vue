<script setup>
import { computed, onMounted, reactive, ref, watch } from 'vue'

const STORAGE_KEYS = {
  member: 'family-order-member',
  orders: 'family-order-orders',
  menus: 'family-order-menus',
}

const mealPeriods = [
  { key: 'breakfast', label: '早餐', time: '07:00 - 09:00', accent: '暖胃轻食' },
  { key: 'lunch', label: '午餐', time: '11:30 - 13:30', accent: '家常硬菜' },
  { key: 'dinner', label: '晚餐', time: '17:30 - 19:30', accent: '清淡好消化' },
]

const defaultDishMenus = {
  breakfast: [
    {
      id: 'b1',
      name: '玉米鸡蛋套餐',
      category: '营养早餐',
      desc: '甜玉米、白煮蛋，搭配一杯温豆浆更舒服',
      tag: '热卖',
      image: 'https://commons.wikimedia.org/wiki/Special:FilePath/Corncobs.jpg',
    },
    {
      id: 'b2',
      name: '皮蛋瘦肉粥',
      category: '粥品',
      desc: '米香浓稠，早上吃不压胃',
      tag: '暖胃',
      image: 'https://commons.wikimedia.org/wiki/Special:FilePath/RiceCongee.jpg',
    },
    {
      id: 'b3',
      name: '小笼包',
      category: '点心',
      desc: '一笼六只，汤汁充足，适合全家分着吃',
      tag: '点心',
      image: 'https://commons.wikimedia.org/wiki/Special:FilePath/Xiaolongbao.jpeg',
    },
    {
      id: 'b4',
      name: '葱油拌面',
      category: '主食',
      desc: '葱香浓郁，早上赶时间也能吃得踏实',
      tag: '主食',
      image: 'https://commons.wikimedia.org/wiki/Special:FilePath/Ban_mian.jpg',
    },
  ],
  lunch: [
    {
      id: 'l1',
      name: '油焖大虾',
      category: '鲁菜',
      desc: '咸甜鲜香，适合中午做主菜',
      tag: '推荐',
      image: 'https://commons.wikimedia.org/wiki/Special:FilePath/Shandong-Style_Braised_Prawns.jpg',
    },
    {
      id: 'l2',
      name: '番茄炒蛋',
      category: '家常',
      desc: '酸甜开胃，汤汁拌饭很稳',
      tag: '家常',
      image: 'https://commons.wikimedia.org/wiki/Special:FilePath/TOMATOANDEGG_GGSLDWT.jpg',
    },
    {
      id: 'l3',
      name: '青椒肉丝',
      category: '热炒',
      desc: '肉丝滑嫩，午餐下饭担当',
      tag: '下饭',
      image:
        'https://commons.wikimedia.org/wiki/Special:FilePath/Chinjao_Rosu_%28%E9%9D%92%E6%A4%92%E8%82%89%E7%B5%B2%29_%286805698268%29.jpg',
    },
    {
      id: 'l4',
      name: '麻婆豆腐',
      category: '川味',
      desc: '微辣鲜香，适合配米饭',
      tag: '微辣',
      image: 'https://commons.wikimedia.org/wiki/Special:FilePath/Mapo_tofu.JPG',
    },
    {
      id: 'l5',
      name: '红烧排骨',
      category: '硬菜',
      desc: '咸甜酱香，肉香更足',
      tag: '硬菜',
      image: 'https://commons.wikimedia.org/wiki/Special:FilePath/Spare_ribs_%284627859406%29.jpg',
    },
  ],
  dinner: [
    {
      id: 'd1',
      name: '清炒时蔬',
      category: '素菜',
      desc: '按当天蔬菜灵活搭配，清爽不腻',
      tag: '清淡',
      image: 'https://commons.wikimedia.org/wiki/Special:FilePath/Stir_fried_vegetables.jpg',
    },
    {
      id: 'd2',
      name: '蒜蓉西兰花',
      category: '素菜',
      desc: '蒜香脆嫩，晚餐负担小',
      tag: '轻食',
      image: 'https://commons.wikimedia.org/wiki/Special:FilePath/Broccoli_bunches.jpg',
    },
    {
      id: 'd3',
      name: '紫菜蛋花汤',
      category: '汤羹',
      desc: '热汤收尾，适合搭配素菜和主食',
      tag: '汤',
      image: 'https://commons.wikimedia.org/wiki/Special:FilePath/Egg%20drop%20soup.jpg',
    },
    {
      id: 'd4',
      name: '鱼香茄子',
      category: '热炒',
      desc: '酱香软糯，晚餐少量更合适',
      tag: '下饭',
      image:
        'https://commons.wikimedia.org/wiki/Special:FilePath/Fish-flavored_eggplant_rice_set%2Csold_at_Laoniangjiu_restaurant.jpg',
    },
  ],
}

const today = new Date().toISOString().slice(0, 10)
const memberName = ref('')
const memberDraft = ref('')
const activeTab = ref('reserve')
const selectedDate = ref(today)
const selectedPeriod = ref('lunch')
const configPeriod = ref('lunch')
const selectedDishIds = ref([])
const note = ref('')
const orders = ref([])
const menus = ref(cloneMenus(defaultDishMenus))
const selectedOrderId = ref('')
const editingDishId = ref('')
const toast = ref('')

const orderForm = reactive({
  guestCount: 1,
})

const dishForm = reactive({
  name: '',
  category: '',
  tag: '',
  desc: '',
  image: '',
})

onMounted(() => {
  memberName.value = localStorage.getItem(STORAGE_KEYS.member) || ''
  memberDraft.value = memberName.value

  try {
    orders.value = JSON.parse(localStorage.getItem(STORAGE_KEYS.orders) || '[]')
  } catch {
    orders.value = []
  }

  try {
    const savedMenus = JSON.parse(localStorage.getItem(STORAGE_KEYS.menus) || 'null')
    menus.value = normalizeMenus(savedMenus)
  } catch {
    menus.value = cloneMenus(defaultDishMenus)
  }
})

watch(
  orders,
  (value) => {
    localStorage.setItem(STORAGE_KEYS.orders, JSON.stringify(value))
  },
  { deep: true }
)

watch(
  menus,
  (value) => {
    localStorage.setItem(STORAGE_KEYS.menus, JSON.stringify(value))
  },
  { deep: true }
)

watch(selectedPeriod, () => {
  selectedDishIds.value = []
})

watch(configPeriod, () => {
  resetDishForm()
})

const selectedPeriodMeta = computed(() => mealPeriods.find((item) => item.key === selectedPeriod.value))
const configPeriodMeta = computed(() => mealPeriods.find((item) => item.key === configPeriod.value))
const currentDishes = computed(() => menus.value[selectedPeriod.value] || [])
const configDishes = computed(() => menus.value[configPeriod.value] || [])
const selectedDishes = computed(() => currentDishes.value.filter((dish) => selectedDishIds.value.includes(dish.id)))

const sortedOrders = computed(() => {
  const periodRank = { breakfast: 1, lunch: 2, dinner: 3 }
  return [...orders.value].sort((a, b) => {
    if (a.date !== b.date) return b.date.localeCompare(a.date)
    return periodRank[a.period] - periodRank[b.period]
  })
})

const selectedOrder = computed(() => {
  return orders.value.find((order) => order.id === selectedOrderId.value) || sortedOrders.value[0] || null
})

const summaryCards = computed(() => {
  const upcoming = orders.value.filter((order) => order.date >= today).length
  const todayOrders = orders.value.filter((order) => order.date === today).length
  return [
    { label: '全部预约单', value: orders.value.length },
    { label: '今日预约', value: todayOrders },
    { label: '菜单菜品', value: Object.values(menus.value).flat().length },
  ]
})

function cloneMenus(source) {
  return JSON.parse(JSON.stringify(source))
}

function normalizeMenus(source) {
  const base = cloneMenus(defaultDishMenus)
  if (!source || typeof source !== 'object') return base
  return mealPeriods.reduce((result, period) => {
    result[period.key] = Array.isArray(source[period.key]) ? source[period.key] : base[period.key]
    return result
  }, {})
}

function showToast(message) {
  toast.value = message
  window.clearTimeout(showToast.timer)
  showToast.timer = window.setTimeout(() => {
    toast.value = ''
  }, 2200)
}

function saveMember() {
  const name = memberDraft.value.trim()
  if (!name) {
    showToast('先填一个家人名称')
    return
  }
  memberName.value = name
  localStorage.setItem(STORAGE_KEYS.member, name)
  showToast('名称已保存')
}

function toggleDish(id) {
  selectedDishIds.value = selectedDishIds.value.includes(id)
    ? selectedDishIds.value.filter((dishId) => dishId !== id)
    : [...selectedDishIds.value, id]
}

function createOrder() {
  if (!memberName.value) {
    showToast('首次访问需要先注册名称')
    return
  }
  if (!selectedDishes.value.length) {
    showToast('至少选择一道菜')
    return
  }

  const period = selectedPeriodMeta.value
  const order = {
    id: `FO-${Date.now()}`,
    memberName: memberName.value,
    date: selectedDate.value,
    period: selectedPeriod.value,
    periodLabel: period.label,
    periodTime: period.time,
    guestCount: Number(orderForm.guestCount) || 1,
    dishes: selectedDishes.value.map((dish) => ({ ...dish })),
    note: note.value.trim(),
    createdAt: new Date().toISOString(),
  }

  orders.value = [order, ...orders.value]
  selectedOrderId.value = order.id
  selectedDishIds.value = []
  note.value = ''
  orderForm.guestCount = 1
  activeTab.value = 'orders'
  showToast('预约单已生成')
}

function deleteOrder(id) {
  orders.value = orders.value.filter((order) => order.id !== id)
  if (selectedOrderId.value === id) selectedOrderId.value = ''
  showToast('预约单已删除')
}

function resetDishForm() {
  editingDishId.value = ''
  dishForm.name = ''
  dishForm.category = ''
  dishForm.tag = ''
  dishForm.desc = ''
  dishForm.image = ''
}

function editDish(dish) {
  editingDishId.value = dish.id
  dishForm.name = dish.name
  dishForm.category = dish.category
  dishForm.tag = dish.tag
  dishForm.desc = dish.desc
  dishForm.image = dish.image
}

function saveDish() {
  const name = dishForm.name.trim()
  if (!name) {
    showToast('菜品名称不能为空')
    return
  }

  const wasEditing = Boolean(editingDishId.value)
  const dish = {
    id: editingDishId.value || `dish-${Date.now()}`,
    name,
    category: dishForm.category.trim() || '家常',
    tag: dishForm.tag.trim() || '可选',
    desc: dishForm.desc.trim() || '暂无描述',
    image: dishForm.image || 'https://commons.wikimedia.org/wiki/Special:FilePath/Food%20placeholder.png',
  }

  const list = menus.value[configPeriod.value] || []
  menus.value = {
    ...menus.value,
    [configPeriod.value]: editingDishId.value
      ? list.map((item) => (item.id === editingDishId.value ? dish : item))
      : [dish, ...list],
  }
  resetDishForm()
  showToast(wasEditing ? '菜品已更新' : '菜品已新增')
}

function deleteDish(id) {
  menus.value = {
    ...menus.value,
    [configPeriod.value]: (menus.value[configPeriod.value] || []).filter((dish) => dish.id !== id),
  }
  selectedDishIds.value = selectedDishIds.value.filter((dishId) => dishId !== id)
  if (editingDishId.value === id) resetDishForm()
  showToast('菜品已删除')
}

function handleImageUpload(event) {
  const file = event.target.files?.[0]
  if (!file) return
  if (!file.type.startsWith('image/')) {
    showToast('请上传图片文件')
    event.target.value = ''
    return
  }
  const reader = new FileReader()
  reader.onload = () => {
    dishForm.image = reader.result
  }
  reader.readAsDataURL(file)
}

function restoreDefaultMenus() {
  menus.value = cloneMenus(defaultDishMenus)
  selectedDishIds.value = []
  resetDishForm()
  showToast('菜单已恢复默认')
}

function formatDate(date) {
  return new Intl.DateTimeFormat('zh-CN', {
    month: 'long',
    day: 'numeric',
    weekday: 'short',
  }).format(new Date(`${date}T00:00:00`))
}

function formatCreatedAt(value) {
  return new Intl.DateTimeFormat('zh-CN', {
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit',
  }).format(new Date(value))
}
</script>

<template>
  <main class="app-shell">
    <section v-if="!memberName" class="register-screen">
      <div class="brand-mark">家</div>
      <h1>家庭点餐</h1>
      <p>首次访问先登记一个称呼，之后家里人可以直接按日期和早中晚餐段预约。</p>
      <form class="register-form" @submit.prevent="saveMember">
        <input v-model="memberDraft" type="text" placeholder="例如：妈妈、爸爸、小明" maxlength="12" autofocus />
        <button type="submit">开始点餐</button>
      </form>
    </section>

    <template v-else>
      <header class="topbar">
        <div>
          <span class="eyebrow">Family Meal</span>
          <h1>家庭点餐</h1>
        </div>
        <div class="member-box">
          <span>{{ memberName }}</span>
          <button type="button" class="ghost-button" @click="memberName = ''; memberDraft = ''">切换</button>
        </div>
      </header>

      <section class="dashboard">
        <article v-for="card in summaryCards" :key="card.label" class="metric-card">
          <span>{{ card.label }}</span>
          <strong>{{ card.value }}</strong>
        </article>
      </section>

      <nav class="tabs" aria-label="功能切换">
        <button type="button" :class="{ active: activeTab === 'reserve' }" @click="activeTab = 'reserve'">预约点餐</button>
        <button type="button" :class="{ active: activeTab === 'orders' }" @click="activeTab = 'orders'">预约单据</button>
        <button type="button" :class="{ active: activeTab === 'menu' }" @click="activeTab = 'menu'">菜单配置</button>
      </nav>

      <section v-if="activeTab === 'reserve'" class="ordering-shell">
        <form class="order-panel" @submit.prevent="createOrder">
          <aside class="period-rail">
            <button
              v-for="period in mealPeriods"
              :key="period.key"
              type="button"
              :class="{ active: selectedPeriod === period.key }"
              @click="selectedPeriod = period.key"
            >
              <strong>{{ period.label }}</strong>
              <small>{{ period.accent }}</small>
            </button>
          </aside>

          <section class="menu-panel">
            <div class="store-banner">
              <div>
                <span class="eyebrow">今日可预约</span>
                <h2>{{ selectedPeriodMeta.label }}菜单</h2>
                <p>{{ selectedPeriodMeta.time }} · {{ selectedPeriodMeta.accent }}</p>
              </div>
              <strong>{{ currentDishes.length }} 道菜</strong>
            </div>

            <div class="dish-list">
            <button
              v-for="dish in currentDishes"
              :key="dish.id"
              type="button"
              class="dish-card"
              :class="{ selected: selectedDishIds.includes(dish.id) }"
              @click="toggleDish(dish.id)"
            >
              <img :src="dish.image" :alt="dish.name" loading="lazy" />
              <span class="dish-tag">{{ dish.tag }}</span>
              <div class="dish-info">
                <small>{{ dish.category }}</small>
                <strong>{{ dish.name }}</strong>
                <p>{{ dish.desc }}</p>
                <div class="dish-footer">
                  <span>{{ selectedDishIds.includes(dish.id) ? '已选' : '+' }}</span>
                </div>
              </div>
            </button>
          </div>
          </section>

          <aside class="booking-panel">
            <div class="section-heading">
              <span>预约信息</span>
              <strong>{{ formatDate(selectedDate) }}</strong>
            </div>

            <label class="field">
              <span>用餐日期</span>
              <input v-model="selectedDate" type="date" />
            </label>

            <label class="field">
              <span>用餐人数</span>
              <input v-model="orderForm.guestCount" type="number" min="1" max="20" />
            </label>

            <label class="field">
              <span>备注</span>
              <textarea v-model="note" rows="4" placeholder="例如：少油、不要香菜、米饭多一点"></textarea>
            </label>

            <div class="cart-summary">
              <span>已选菜品</span>
              <strong>{{ selectedDishIds.length }} 道</strong>
            </div>

            <button type="submit" class="primary-button">生成预约单</button>
          </aside>
        </form>
      </section>

      <section v-else-if="activeTab === 'orders'" class="content-grid orders-view">
        <aside class="panel list-panel">
          <div class="section-heading">
            <span>预约单</span>
            <strong>{{ sortedOrders.length }} 单</strong>
          </div>

          <div v-if="!sortedOrders.length" class="empty-state">
            <strong>还没有预约单</strong>
            <span>生成一张单据后，会在这里按日期和餐段展示。</span>
          </div>

          <button
            v-for="order in sortedOrders"
            :key="order.id"
            type="button"
            class="order-row"
            :class="{ active: selectedOrder?.id === order.id }"
            @click="selectedOrderId = order.id"
          >
            <span>{{ formatDate(order.date) }} · {{ order.periodLabel }}</span>
            <strong>{{ order.dishes.map((dish) => dish.name).join('、') }}</strong>
            <small>{{ order.memberName }} · {{ order.guestCount }} 人</small>
          </button>
        </aside>

        <article class="panel detail-panel">
          <template v-if="selectedOrder">
            <div class="receipt-head">
              <div>
                <span class="eyebrow">预约单号 {{ selectedOrder.id }}</span>
                <h2>{{ formatDate(selectedOrder.date) }} {{ selectedOrder.periodLabel }}</h2>
              </div>
              <button type="button" class="danger-button" @click="deleteOrder(selectedOrder.id)">删除</button>
            </div>

            <dl class="receipt-meta">
              <div>
                <dt>预约人</dt>
                <dd>{{ selectedOrder.memberName }}</dd>
              </div>
              <div>
                <dt>餐段时间</dt>
                <dd>{{ selectedOrder.periodTime }}</dd>
              </div>
              <div>
                <dt>用餐人数</dt>
                <dd>{{ selectedOrder.guestCount }} 人</dd>
              </div>
              <div>
                <dt>菜品数量</dt>
                <dd>{{ selectedOrder.dishes.length }} 道</dd>
              </div>
            </dl>

            <div class="receipt-section">
              <span>预约菜品</span>
              <ul>
                <li v-for="dish in selectedOrder.dishes" :key="dish.id">
                  <img :src="dish.image" :alt="dish.name" loading="lazy" />
                  <div>
                    <strong>{{ dish.name }}</strong>
                    <small>{{ dish.category }} · {{ dish.desc }}</small>
                  </div>
                </li>
              </ul>
            </div>

            <div class="receipt-section">
              <span>备注</span>
              <p>{{ selectedOrder.note || '无特殊备注' }}</p>
            </div>

            <div class="receipt-foot">创建时间：{{ formatCreatedAt(selectedOrder.createdAt) }}</div>
          </template>
          <div v-else class="empty-state">
            <strong>请选择一张预约单</strong>
            <span>这里会展示对应日期、餐段和菜品明细。</span>
          </div>
        </article>
      </section>

      <section v-else class="content-grid admin-view">
        <form class="panel admin-form" @submit.prevent="saveDish">
          <div class="section-heading">
            <span>{{ editingDishId ? '编辑菜品' : '新增菜品' }}</span>
            <button type="button" class="ghost-button" @click="resetDishForm">清空</button>
          </div>

          <div class="field">
            <span>配置餐段</span>
            <div class="period-grid compact">
              <button
                v-for="period in mealPeriods"
                :key="period.key"
                type="button"
                :class="{ active: configPeriod === period.key }"
                @click="configPeriod = period.key"
              >
                <strong>{{ period.label }}</strong>
                <small>{{ period.accent }}</small>
              </button>
            </div>
          </div>

          <label class="field">
            <span>菜品名称</span>
            <input v-model="dishForm.name" type="text" placeholder="例如：油焖大虾" maxlength="20" />
          </label>

          <label class="field">
            <span>分类</span>
            <input v-model="dishForm.category" type="text" placeholder="例如：鲁菜、粥品、素菜" maxlength="16" />
          </label>

          <label class="field">
            <span>标签</span>
            <input v-model="dishForm.tag" type="text" placeholder="例如：推荐、清淡、热卖" maxlength="8" />
          </label>

          <label class="field">
            <span>描述</span>
            <textarea v-model="dishForm.desc" rows="4" placeholder="写一句给家里人看的菜品说明"></textarea>
          </label>

          <label class="field">
            <span>菜品图片</span>
            <input type="file" accept="image/*" @change="handleImageUpload" />
          </label>

          <img v-if="dishForm.image" class="image-preview" :src="dishForm.image" alt="菜品预览" />

          <button type="submit" class="primary-button">{{ editingDishId ? '保存修改' : '新增到菜单' }}</button>
          <button type="button" class="danger-button wide-button" @click="restoreDefaultMenus">恢复默认菜单</button>
        </form>

        <section class="panel admin-list">
          <div class="section-heading">
            <span>{{ configPeriodMeta.label }}菜单</span>
            <strong>{{ configDishes.length }} 道</strong>
          </div>

          <div v-if="!configDishes.length" class="empty-state">
            <strong>这个餐段还没有菜</strong>
            <span>从左侧新增一道菜，前台会立即可选。</span>
          </div>

          <article v-for="dish in configDishes" :key="dish.id" class="admin-dish-row">
            <img :src="dish.image" :alt="dish.name" loading="lazy" />
            <div>
              <span>{{ dish.tag }} · {{ dish.category }}</span>
              <strong>{{ dish.name }}</strong>
              <p>{{ dish.desc }}</p>
            </div>
            <div class="row-actions">
              <button type="button" class="ghost-button" @click="editDish(dish)">编辑</button>
              <button type="button" class="danger-button" @click="deleteDish(dish.id)">删除</button>
            </div>
          </article>
        </section>
      </section>
    </template>

    <div v-if="toast" class="toast">{{ toast }}</div>
  </main>
</template>
