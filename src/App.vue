<script setup>
import { computed, nextTick, onBeforeUnmount, onMounted, reactive, ref, watch } from 'vue'
import { inject } from '@vercel/analytics'
import { api } from './services/api'

const AUTH_KEY = 'husm-auth'
const RECENT_KEY = 'husm-recent-searches'
const REPO_URL = 'https://github.com/TiagoSteffler/CalculadoraHUSM'
const BASE_URL = import.meta.env.BASE_URL || './'
const LOGO_DESKTOP_URL = `${BASE_URL}images/marca/Marca%20horizontal%20slogan%20png.png`
const LOGO_MOBILE_URL = `${BASE_URL}images/marca/Marca%20horizontal%20png.png`

const loginUser = ref('')
const loginPassword = ref('')
const loginError = ref('')
const loginLoading = ref(false)
const isAdminLoginOpen = ref(false)
const adminDialogRef = ref(null)
const isAboutOpen = ref(false)
const authUser = ref('')
const authRole = ref('')
const authToken = ref('')
const isAuthenticated = ref(false)
const activeView = ref('calculator')
const installPromptEvent = ref(null)
const isIosDevice = ref(false)
const isStandaloneMode = ref(false)
const canInstallApp = computed(() => Boolean(installPromptEvent.value))
const showInstallCard = computed(() => !isStandaloneMode.value)
let displayModeQuery = null
let adminLayoutQuery = null
let adminFormResizeObserver = null
let cleanupDialogLightDismiss = null

const searchTerm = ref('')
const selectedMedication = ref(null)
const detailPanelRef = ref(null)
const recentSearches = ref([])
const medications = ref([])
const medicationsLoading = ref(false)
const medicationsError = ref('')

const prescribedMg = ref('')
const resultMl = ref('')
const redilutionResultMl = ref('')
const redilutionIntervalLabel = ref('')
const redilutionResults = ref([])
const calcError = ref('')

const adminError = ref('')
const adminSuccess = ref('')
const adminLoading = ref(false)
const adminSearchTerm = ref('')
const editingMedicationId = ref('')
const isAdminFormCollapsed = ref(false)
const isAdminListCollapsed = ref(false)
const adminFormRef = ref(null)
const adminListRef = ref(null)
const isSettingVariation = ref(false)
const variationAutoEnabled = ref(true)
const lastAutoVariation = ref('')
const createRedilutionInterval = () => ({
  operator: 'upTo',
  amountMg: '',
  volumeMl: ''
})

const createRedilutionConfig = (disabled = true) => ({
  disabled,
  notApplicable: false,
  customText: '',
  hasObservations: false,
  observations: '',
  intervals: [createRedilutionInterval()]
})

const detectIosDevice = () => {
  const ua = String(navigator?.userAgent ?? '').toLowerCase()
  const isApple = /iphone|ipad|ipod/.test(ua)
  const isTouchMac = ua.includes('mac') && 'ontouchend' in document
  return isApple || isTouchMac
}

const updateStandaloneMode = () => {
  const displayMode = window.matchMedia
    ? window.matchMedia('(display-mode: standalone)').matches
    : false
  const iosStandalone = window.navigator?.standalone === true
  isStandaloneMode.value = Boolean(displayMode || iosStandalone)
}

const handleBeforeInstallPrompt = (event) => {
  event.preventDefault()
  installPromptEvent.value = event
}

const handleAppInstalled = () => {
  installPromptEvent.value = null
  updateStandaloneMode()
}

const openAbout = () => {
  isAboutOpen.value = true
}

const closeAbout = () => {
  isAboutOpen.value = false
}

const triggerInstall = async () => {
  const promptEvent = installPromptEvent.value
  if (!promptEvent) {
    return
  }

  promptEvent.prompt()
  await promptEvent.userChoice
  installPromptEvent.value = null
}

const isReloading = ref(false)

const handleHardReload = async () => {
  try {
    isReloading.value = true

    // 1. Limpar caches do CacheStorage (Workbox / PWA)
    if ('caches' in window) {
      const keys = await caches.keys()
      await Promise.all(keys.map((key) => caches.delete(key)))
    }

    // 2. Desregistrar Service Workers para forçar obtenção da versão mais recente
    if ('serviceWorker' in navigator) {
      const registrations = await navigator.serviceWorker.getRegistrations()
      await Promise.all(registrations.map((registration) => registration.unregister()))
    }

    // 3. Recarregar a página
    window.location.reload()
  } catch (error) {
    console.error('Erro ao limpar cache e recarregar:', error)
    window.location.reload()
  }
}

const showScrollTop = ref(false)

const handleScroll = () => {
  if (typeof window !== 'undefined') {
    showScrollTop.value = window.scrollY > 200
  }
}

const scrollToTop = () => {
  if (typeof window !== 'undefined') {
    window.scrollTo({ top: 0, behavior: 'smooth' })
  }
}

const resetAdminListSizing = () => {
  if (!adminListRef.value) {
    return
  }

  adminListRef.value.style.height = ''
  adminListRef.value.style.maxHeight = ''
  adminListRef.value.style.overflow = ''
}

const syncAdminListHeight = () => {
  if (!adminFormRef.value || !adminListRef.value || typeof window === 'undefined') {
    return
  }

  const isDesktop = window.matchMedia?.('(min-width: 1025px)').matches

  if (!isDesktop) {
    resetAdminListSizing()
    return
  }

  const height = Math.max(0, Math.round(adminFormRef.value.getBoundingClientRect().height))
  adminListRef.value.style.height = `${height}px`
  adminListRef.value.style.maxHeight = `${height}px`
  adminListRef.value.style.overflow = 'hidden'
}

const setupAdminListSync = () => {
  if (!canManage.value || activeView.value !== 'admin') {
    resetAdminListSizing()
    if (adminFormResizeObserver) {
      adminFormResizeObserver.disconnect()
      adminFormResizeObserver = null
    }
    return
  }

  if (!adminFormRef.value || !adminListRef.value || typeof window === 'undefined') {
    return
  }

  if ('ResizeObserver' in window) {
    if (adminFormResizeObserver) {
      adminFormResizeObserver.disconnect()
    }

    adminFormResizeObserver = new ResizeObserver(() => {
      syncAdminListHeight()
    })
    adminFormResizeObserver.observe(adminFormRef.value)
  }

  syncAdminListHeight()
}

const handleAdminLayoutChange = () => {
  syncAdminListHeight()
}

const PRESENTATION_TYPES = [
  { id: 'ampola', label: 'Ampola' },
  { id: 'frasco-ampola', label: 'Frasco-Ampola' },
  { id: 'bolsa-sistema-fechado', label: 'Bolsa Sistema Fechado' }
]

const presentationVolumeLabel = computed(() => {
  const type = newMedication.presentationType
  if (type === 'frasco-ampola') return 'Volume do Frasco-Ampola (mL)'
  if (type === 'bolsa-sistema-fechado') return 'Volume da Bolsa Sistema Fechado (mL)'
  return 'Volume da Ampola (mL)'
})

const presentationAmountLabel = computed(() => {
  const type = newMedication.presentationType
  if (type === 'frasco-ampola') return 'Quantidade no Frasco-Ampola (mg)'
  if (type === 'bolsa-sistema-fechado') return 'Quantidade na Bolsa Sistema Fechado (mg)'
  return 'Quantidade na Ampola (mg)'
})

const selectedMedicationPresentationLabel = computed(() => {
  const type = selectedMedication.value?.presentationType
  if (type === 'frasco-ampola') return 'Frasco-Ampola'
  if (type === 'bolsa-sistema-fechado') return 'Bolsa Sistema Fechado'
  return 'Ampola'
})

const selectedMedicationVolumeLabel = computed(() => {
  const type = selectedMedication.value?.presentationType
  if (type === 'frasco-ampola') return 'Volume do Frasco-Ampola (mL)'
  if (type === 'bolsa-sistema-fechado') return 'Volume da Bolsa Sistema Fechado (mL)'
  return 'Volume da Ampola (mL)'
})

const selectedMedicationAmountLabel = computed(() => {
  const type = selectedMedication.value?.presentationType
  if (type === 'frasco-ampola') return 'Quantidade no Frasco-Ampola (mg)'
  if (type === 'bolsa-sistema-fechado') return 'Quantidade na Bolsa Sistema Fechado (mg)'
  return 'Quantidade na Ampola (mg)'
})

const newMedication = reactive({
  name: '',
  presentationType: 'ampola',
  variation: '',
  volumeMl: '',
  amountMg: '',
  hasDescription: false,
  description: '',
  classes: '',
  reconstituition: '',
  redilutionModes: ['single'],
  redilutionStandard: createRedilutionConfig(),
  redilutionEVDireto: createRedilutionConfig(),
  redilutionEVIntermitente: createRedilutionConfig(),
  redilutionPediatria: createRedilutionConfig(),
  redilutionAdulto: createRedilutionConfig(),
  redilutionAcessoPeriferico: createRedilutionConfig(),
  redilutionAcessoCentral: createRedilutionConfig(),
  redilutionNotApplicable: false,
  redilutionCustomText: '',
  redilutionIntervals: [createRedilutionInterval()],
  infusionTime: ''
})

const redilutionConfigSections = [
  { key: 'redilutionStandard', label: 'Rediluição padrão', mode: 'single' },
  { key: 'redilutionEVDireto', label: 'EV Direto', mode: 'ev' },
  { key: 'redilutionEVIntermitente', label: 'EV Intermitente', mode: 'ev' },
  { key: 'redilutionPediatria', label: 'Pediatria', mode: 'age' },
  { key: 'redilutionAdulto', label: 'Adulto', mode: 'age' },
  { key: 'redilutionAcessoPeriferico', label: 'Acesso Periférico', mode: 'access' },
  { key: 'redilutionAcessoCentral', label: 'Acesso Central', mode: 'access' }
]

const buildVariationLabel = (amount, volume) => {
  const amountText = String(amount ?? '').trim()
  const volumeText = String(volume ?? '').trim()

  if (!amountText || !volumeText) {
    return ''
  }

  return `${amountText} mg / ${volumeText} mL`
}

const syncVariationAutoState = () => {
  const label = buildVariationLabel(newMedication.amountMg, newMedication.volumeMl)
  lastAutoVariation.value = label
  const current = String(newMedication.variation ?? '').trim()
  variationAutoEnabled.value = !current || current === label
}

const toStringArray = (value) => {
  if (!Array.isArray(value)) {
    return []
  }

  return value
    .map((item) => String(item ?? '').trim())
    .filter(Boolean)
}

const parseListInput = (value) =>
  String(value ?? '')
    .split(/[,;\n]/)
    .map((item) => item.trim())
    .filter(Boolean)

const parseMultilineInput = (value) => {
  const raw = String(value ?? '').trim()

  if (!raw) {
    return []
  }

  if (raw.includes('\n')) {
    return raw
      .split(/\n/)
      .map((item) => item.trim())
      .filter(Boolean)
  }

  return raw
    .split(',')
    .map((item) => item.trim())
    .filter(Boolean)
}

const normalizeRedilutionIntervals = (value) => {
  if (!Array.isArray(value)) {
    return []
  }

  return value
    .map((item) => {
      const operator = item?.operator === 'above' ? 'above' : 'upTo'
      const amountMg = Number(item?.amountMg ?? item?.mg ?? 0)
      const volumeMl = Number(item?.volumeMl ?? item?.ml ?? 0)

      return {
        operator,
        amountMg,
        volumeMl
      }
    })
    .filter((interval) => interval.amountMg > 0 && interval.volumeMl > 0)
}

const sortRedilutionIntervals = (intervals) => {
  const sorted = [...intervals].sort((a, b) => a.amountMg - b.amountMg)
  const upTo = sorted.filter((interval) => interval.operator !== 'above')
  const above = sorted.filter((interval) => interval.operator === 'above')
  return [...upTo, ...above]
}

const formatRedilutionIntervals = (intervals) => {
  const sorted = sortRedilutionIntervals(intervals)
  const lines = []
  let previousUpper = null

  sorted.forEach((interval) => {
    const amount = interval.amountMg
    const volume = interval.volumeMl

    if (interval.operator === 'above') {
      lines.push(`acima de ${amount}mg: ${volume}ml`)
      return
    }

    if (previousUpper) {
      lines.push(`de ${previousUpper}mg até ${amount}mg: ${volume}ml`)
    } else {
      lines.push(`até ${amount}mg: ${volume}ml`)
    }

    previousUpper = amount
  })

  return lines
}

const resolveRedilutionInterval = (doseMg, intervals) => {
  const sorted = sortRedilutionIntervals(intervals)
  let previousUpper = null

  for (const interval of sorted) {
    const amount = interval.amountMg
    const volume = interval.volumeMl
    let label = ''

    if (interval.operator === 'above') {
      label = `acima de ${amount}mg: ${volume}ml`

      if (doseMg > amount) {
        return { interval, label }
      }

      continue
    }

    label = previousUpper
      ? `de ${previousUpper}mg até ${amount}mg: ${volume}ml`
      : `até ${amount}mg: ${volume}ml`

    if (doseMg <= amount) {
      return { interval, label }
    }

    previousUpper = amount
  }

  // Fallback to the largest 'upTo' interval if doseMg exceeds all defined intervals
  const upToIntervals = sorted.filter(i => i.operator !== 'above')
  if (upToIntervals.length > 0) {
    const lastInterval = upToIntervals[upToIntervals.length - 1]
    if (doseMg > lastInterval.amountMg) {
      return { 
        interval: lastInterval, 
        label: `acima de ${lastInterval.amountMg}mg (utilizando o último intervalo): ${lastInterval.volumeMl}ml` 
      }
    }
  }

  return null
}

const normalizeMedication = (medication) => {
  if (!medication || typeof medication !== 'object') {
    return null
  }

  const normalized = { ...medication }

  normalized.id = String(medication.id ?? '')
  normalized.name = String(medication.name ?? '')
  const rawType = String(medication.presentationType ?? '')
  normalized.presentationType = ['ampola', 'frasco-ampola', 'bolsa-sistema-fechado'].includes(rawType)
    ? rawType
    : 'ampola'
  normalized.variation = String(medication.variation ?? '')
  normalized.volumeMl = Number(medication.volumeMl ?? 0)
  normalized.amountMg = Number(medication.amountMg ?? 0)
  normalized.description = String(medication.description ?? '')

  normalized.classes = toStringArray(medication.classes ?? medication.indications)
  normalized.reconstituition = toStringArray(
    medication.reconstituition ?? medication.reconstitution
  )
  normalized.diluition = toStringArray(medication.diluition ?? medication.dilution)

  const normalizeRedilutionConfig = (config, legacyNotApplicable = false, legacyCustomText = '', legacyIntervals = []) => ({
    disabled: Boolean(config?.disabled),
    notApplicable: config !== undefined && config !== null ? Boolean(config.notApplicable) : Boolean(legacyNotApplicable),
    customText: String(config?.customText ?? legacyCustomText ?? ''),
    hasObservations: Boolean(config?.hasObservations || config?.observations),
    observations: String(config?.observations ?? ''),
    intervals: normalizeRedilutionIntervals(config?.intervals ?? legacyIntervals)
  })

  let modes = []
  if (Array.isArray(medication.redilutionModes) && medication.redilutionModes.length > 0) {
    modes = medication.redilutionModes.filter((m) => ['single', 'ev', 'age', 'access'].includes(m))
  } else if (medication.redilutionMode) {
    modes = [medication.redilutionMode]
  }
  if (modes.length === 0) {
    modes = ['single']
  }
  normalized.redilutionModes = modes
  normalized.redilutionMode = modes[0] || 'single'

  normalized.redilutionStandard = normalizeRedilutionConfig(
    medication.redilutionStandard,
    medication.redilutionNotApplicable,
    medication.redilutionCustomText,
    medication.redilutionIntervals
  )
  normalized.redilutionEVDireto = normalizeRedilutionConfig(medication.redilutionEVDireto)
  normalized.redilutionEVIntermitente = normalizeRedilutionConfig(medication.redilutionEVIntermitente)
  normalized.redilutionPediatria = normalizeRedilutionConfig(medication.redilutionPediatria)
  normalized.redilutionAdulto = normalizeRedilutionConfig(medication.redilutionAdulto)
  normalized.redilutionAcessoPeriferico = normalizeRedilutionConfig(
    medication.redilutionAcessoPeriferico || medication.redilutionPeriferico
  )
  normalized.redilutionAcessoCentral = normalizeRedilutionConfig(
    medication.redilutionAcessoCentral || medication.redilutionCentral
  )

  normalized.redilutionNotApplicable = normalized.redilutionStandard.notApplicable
  normalized.redilutionCustomText = normalized.redilutionStandard.customText
  normalized.redilutionIntervals = normalized.redilutionStandard.intervals
  normalized.infusionTime = toStringArray(medication.infusionTime)

  return normalized
}

const normalizeText = (value) =>
  String(value)
    .toLowerCase()
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')

const slugify = (value) =>
  normalizeText(value)
    .replace(/[^a-z0-9]+/g, '-')
    .replace(/^-+|-+$/g, '')
    .slice(0, 60) || 'medicamento'

const medicationLabel = (medication) =>
  `${medication.name} ${medication.variation}`

const sortMedications = (items) =>
  [...items].sort((a, b) => {
    const labelA = normalizeText(medicationLabel(a))
    const labelB = normalizeText(medicationLabel(b))
    return labelA.localeCompare(labelB, 'pt-BR')
  })

const canManage = computed(() => authRole.value === 'ADMIN')
const isEditingMedication = computed(() => Boolean(editingMedicationId.value))

const getActiveRedilutionConfigurations = (medication) => {
  if (!medication) return []

  const modes = Array.isArray(medication.redilutionModes) && medication.redilutionModes.length > 0
    ? medication.redilutionModes
    : [medication.redilutionMode || 'single']

  const configs = []

  if (modes.includes('single')) {
    const cfg = medication.redilutionStandard || {
      disabled: false,
      notApplicable: medication.redilutionNotApplicable,
      customText: medication.redilutionCustomText,
      hasObservations: false,
      observations: '',
      intervals: medication.redilutionIntervals || []
    }
    if (!cfg.disabled) {
      configs.push({ label: 'Padrão', config: cfg })
    }
  }

  if (modes.includes('ev')) {
    if (medication.redilutionEVDireto && !medication.redilutionEVDireto.disabled) {
      configs.push({ label: 'EV Direto', config: medication.redilutionEVDireto })
    }
    if (medication.redilutionEVIntermitente && !medication.redilutionEVIntermitente.disabled) {
      configs.push({ label: 'EV Intermitente', config: medication.redilutionEVIntermitente })
    }
  }

  if (modes.includes('age')) {
    if (medication.redilutionPediatria && !medication.redilutionPediatria.disabled) {
      configs.push({ label: 'Pediatria', config: medication.redilutionPediatria })
    }
    if (medication.redilutionAdulto && !medication.redilutionAdulto.disabled) {
      configs.push({ label: 'Adulto', config: medication.redilutionAdulto })
    }
  }

  if (modes.includes('access')) {
    const periferico = medication.redilutionAcessoPeriferico || medication.redilutionPeriferico
    if (periferico && !periferico.disabled) {
      configs.push({ label: 'Acesso Periférico', config: periferico })
    }
    const central = medication.redilutionAcessoCentral || medication.redilutionCentral
    if (central && !central.disabled) {
      configs.push({ label: 'Acesso Central', config: central })
    }
  }

  return configs
}

const redilutionConfigDisplayLines = (config, legacyDiluition = []) => {
  if (!config || config.disabled) {
    return []
  }

  if (config.notApplicable) {
    const custom = config.customText?.trim()
    return custom ? parseMultilineInput(custom) : legacyDiluition?.length > 0 ? legacyDiluition : ['Não necessita rediluição.']
  }

  return formatRedilutionIntervals(config.intervals || [])
}

const redilutionDisplayGroups = computed(() => {
  const medication = selectedMedication.value
  if (!medication) {
    return []
  }

  const activeConfigs = getActiveRedilutionConfigurations(medication)
  if (activeConfigs.length === 0) {
    return [{ label: '', lines: ['Não necessita rediluição.'], observations: '' }]
  }

  return activeConfigs.map(({ label, config }) => ({
    label: activeConfigs.length === 1 && label === 'Padrão' ? '' : label,
    lines: redilutionConfigDisplayLines(config, medication.diluition),
    observations: (config.hasObservations || config.observations) ? String(config.observations ?? '').trim() : ''
  }))
})

const filteredMedications = computed(() => {
  const query = normalizeText(searchTerm.value.trim())

  if (!query) {
    return sortMedications(medications.value)
  }

  const filtered = medications.value.filter((medication) => {
    const searchableText = normalizeText(
      [
        medication.name,
        medication.variation,
        medication.description,
        medication.classes.join(' ')
      ].join(' ')
    )

    return searchableText.includes(query)
  })

  return sortMedications(filtered)
})

const adminFilteredMedications = computed(() => {
  const query = normalizeText(adminSearchTerm.value.trim())

  if (!query) {
    return sortMedications(medications.value)
  }

  const filtered = medications.value.filter((medication) => {
    const searchableText = normalizeText(
      [
        medication.name,
        medication.variation,
        medication.description,
        medication.classes.join(' ')
      ].join(' ')
    )

    return searchableText.includes(query)
  })

  return sortMedications(filtered)
})

const roleLabel = computed(() =>
  authRole.value === 'ADMIN' ? 'Administrador' : 'Profissional'
)

const loadRecentSearches = () => {
  const rawHistory = localStorage.getItem(RECENT_KEY)

  if (!rawHistory) {
    recentSearches.value = []
    return
  }

  try {
    const parsed = JSON.parse(rawHistory)
    recentSearches.value = Array.isArray(parsed) ? parsed.slice(0, 8) : []
  } catch {
    recentSearches.value = []
  }
}

const loadMedications = async () => {
  try {
    medicationsLoading.value = true
    medicationsError.value = ''
    const response = await api.getMedications()
    medications.value = Array.isArray(response)
      ? response.map(normalizeMedication).filter(Boolean)
      : []
  } catch (error) {
    medicationsError.value = 'Erro ao carregar medicamentos. Tente recarregar a página.'
    console.error('Erro ao carregar medicamentos:', error)
    medications.value = []
  } finally {
    medicationsLoading.value = false
  }
}

const loadSession = () => {
  const rawAuth = sessionStorage.getItem(AUTH_KEY)

  if (!rawAuth) {
    isAuthenticated.value = false
    authUser.value = ''
    authRole.value = ''
    authToken.value = ''
    return
  }

  try {
    const session = JSON.parse(rawAuth)
    const isRoleValid = session?.role === 'ADMIN' || session?.role === 'USER'

    if (!isRoleValid || !session?.token) {
      sessionStorage.removeItem(AUTH_KEY)
      isAuthenticated.value = false
      authUser.value = ''
      authRole.value = ''
      authToken.value = ''
      return
    }

    isAuthenticated.value = true
    authUser.value = session.username
    authRole.value = session.role
    authToken.value = session.token
    api.setToken(session.token)
  } catch {
    sessionStorage.removeItem(AUTH_KEY)
    isAuthenticated.value = false
    authUser.value = ''
    authRole.value = ''
    authToken.value = ''
  }
}

const saveRecentSearch = (term) => {
  const cleaned = term.trim()

  if (!cleaned) {
    return
  }

  const deduplicated = [
    cleaned,
    ...recentSearches.value.filter(
      (item) => normalizeText(item) !== normalizeText(cleaned)
    )
  ].slice(0, 8)

  recentSearches.value = deduplicated
  localStorage.setItem(RECENT_KEY, JSON.stringify(deduplicated))
}



const clearCalculator = () => {
  prescribedMg.value = ''
  resultMl.value = ''
  redilutionResultMl.value = ''
  redilutionIntervalLabel.value = ''
  redilutionResults.value = []
  calcError.value = ''
}

const resetNewMedication = () => {
  newMedication.name = ''
  newMedication.presentationType = 'ampola'
  newMedication.variation = ''
  newMedication.volumeMl = ''
  newMedication.amountMg = ''
  newMedication.hasDescription = false
  newMedication.description = ''
  newMedication.classes = ''
  newMedication.reconstituition = ''
  newMedication.redilutionModes = ['single']
  Object.assign(newMedication.redilutionStandard, createRedilutionConfig())
  Object.assign(newMedication.redilutionEVDireto, createRedilutionConfig())
  Object.assign(newMedication.redilutionEVIntermitente, createRedilutionConfig())
  Object.assign(newMedication.redilutionPediatria, createRedilutionConfig())
  Object.assign(newMedication.redilutionAdulto, createRedilutionConfig())
  Object.assign(newMedication.redilutionAcessoPeriferico, createRedilutionConfig())
  Object.assign(newMedication.redilutionAcessoCentral, createRedilutionConfig())
  newMedication.redilutionNotApplicable = false
  newMedication.redilutionCustomText = ''
  newMedication.redilutionIntervals = [createRedilutionInterval()]
  newMedication.infusionTime = ''
  lastAutoVariation.value = ''
  variationAutoEnabled.value = true
}

const populateMedicationForm = (medication) => {
  newMedication.name = medication.name
  const rawType = String(medication.presentationType ?? '')
  newMedication.presentationType = ['ampola', 'frasco-ampola', 'bolsa-sistema-fechado'].includes(rawType)
    ? rawType
    : 'ampola'
  newMedication.variation = medication.variation
  newMedication.volumeMl = String(medication.volumeMl)
  newMedication.amountMg = String(medication.amountMg)
  const desc = String(medication.description ?? '').trim()
  newMedication.hasDescription = Boolean(desc)
  newMedication.description = desc
  newMedication.classes = medication.classes.join(', ')
  newMedication.reconstituition = medication.reconstituition.join('\n')

  const activeModes = Array.isArray(medication.redilutionModes) && medication.redilutionModes.length > 0
    ? medication.redilutionModes
    : [medication.redilutionMode || 'single']
  newMedication.redilutionModes = [...activeModes]

  const populateRedilutionConfig = (target, source, isModeActive) => {
    target.disabled = isModeActive ? Boolean(source?.disabled) : true
    target.notApplicable = Boolean(source?.notApplicable)
    target.customText = String(source?.customText ?? '')
    target.hasObservations = Boolean(source?.hasObservations || source?.observations)
    target.observations = String(source?.observations ?? '')
    target.intervals = source?.intervals?.length > 0
      ? source.intervals.map((interval) => ({
          operator: interval.operator,
          amountMg: String(interval.amountMg),
          volumeMl: String(interval.volumeMl)
        }))
      : [createRedilutionInterval()]
  }

  populateRedilutionConfig(newMedication.redilutionStandard, medication.redilutionStandard || {
    notApplicable: medication.redilutionNotApplicable,
    customText: medication.redilutionCustomText,
    intervals: medication.redilutionIntervals
  }, activeModes.includes('single'))
  populateRedilutionConfig(newMedication.redilutionEVDireto, medication.redilutionEVDireto, activeModes.includes('ev'))
  populateRedilutionConfig(newMedication.redilutionEVIntermitente, medication.redilutionEVIntermitente, activeModes.includes('ev'))
  populateRedilutionConfig(newMedication.redilutionPediatria, medication.redilutionPediatria, activeModes.includes('age'))
  populateRedilutionConfig(newMedication.redilutionAdulto, medication.redilutionAdulto, activeModes.includes('age'))
  populateRedilutionConfig(newMedication.redilutionAcessoPeriferico, medication.redilutionAcessoPeriferico || medication.redilutionPeriferico, activeModes.includes('access'))
  populateRedilutionConfig(newMedication.redilutionAcessoCentral, medication.redilutionAcessoCentral || medication.redilutionCentral, activeModes.includes('access'))

  newMedication.redilutionNotApplicable = Boolean(newMedication.redilutionStandard.notApplicable)
  newMedication.redilutionCustomText = String(newMedication.redilutionStandard.customText ?? '')
  newMedication.redilutionIntervals = [...newMedication.redilutionStandard.intervals]

  newMedication.infusionTime = medication.infusionTime.join('\n')
  syncVariationAutoState()
}

const cancelMedicationEdition = () => {
  editingMedicationId.value = ''
  resetNewMedication()
  adminError.value = ''
  adminSuccess.value = ''
}

const startMedicationEdition = (medication) => {
  editingMedicationId.value = medication.id
  populateMedicationForm(medication)
  adminError.value = ''
  adminSuccess.value = 'Edição para o medicamento selecionado.'
}

const scrollToAdminForm = async () => {
  if (typeof window === 'undefined') {
    return
  }

  const shouldScroll = window.matchMedia?.('(max-width: 1024px)').matches

  if (!shouldScroll) {
    return
  }

  await nextTick()
  adminFormRef.value?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

const editMedicationFromAdminSearch = (medication) => {
  isAdminFormCollapsed.value = false
  startMedicationEdition(medication)
  void scrollToAdminForm()
}

const scrollToMedicationDetails = async () => {
  if (typeof window === 'undefined') {
    return
  }

  const shouldScroll = window.matchMedia?.('(max-width: 1024px)').matches

  if (!shouldScroll) {
    return
  }

  await nextTick()
  detailPanelRef.value?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

const clearSearch = () => {
  searchTerm.value = ''
}

const clearAdminSearch = () => {
  adminSearchTerm.value = ''
}

const selectMedication = (medication) => {
  selectedMedication.value = medication
  searchTerm.value = medicationLabel(medication)
  saveRecentSearch(medicationLabel(medication))
  clearCalculator()
  void scrollToMedicationDetails()
}

const commitAdminSearch = () => {
  const cleaned = adminSearchTerm.value.trim()

  if (!cleaned) {
    return
  }

  if (adminFilteredMedications.value.length > 0) {
    editMedicationFromAdminSearch(adminFilteredMedications.value[0])
  }
}

const openAdminLogin = () => {
  loginError.value = ''
  isAdminLoginOpen.value = true
  adminDialogRef.value?.showModal()
}

const closeAdminLogin = () => {
  isAdminLoginOpen.value = false
  if (adminDialogRef.value?.open) {
    adminDialogRef.value.close()
  }
}

const onAdminDialogClose = () => {
  isAdminLoginOpen.value = false
  if (adminDialogRef.value) {
    adminDialogRef.value.returnValue = ''
  }
}

const handleLogin = async () => {
  const username = loginUser.value.trim().toLowerCase()
  const senha = loginPassword.value

  if (!username || !senha) {
    loginError.value = 'Informe usuário e senha.'
    return
  }

  try {
    loginLoading.value = true
    loginError.value = ''
    
    const response = await api.login(username, senha)

    const role = String(response.role ?? '').toUpperCase()

    if (role !== 'ADMIN') {
      await api.logout?.()
      loginError.value = 'Acesso restrito ao perfil administrativo.'
      return
    }
    
    sessionStorage.setItem(
      AUTH_KEY,
      JSON.stringify({
        username,
        role,
        token: response.token
      })
    )

    authUser.value = username
    authRole.value = role
    authToken.value = response.token
    isAuthenticated.value = true
    activeView.value = 'admin'
    loginPassword.value = ''
    closeAdminLogin()
    
    await loadMedications()
  } catch (error) {
    if (error.message == "HTTP 401") {
      loginError.value = 'Falha ao fazer login. Verifique suas credenciais.';
    } else {
      loginError.value = error.message; 
    }
  } finally {
    loginLoading.value = false
  }
}

const handleLogout = () => {
  sessionStorage.removeItem(AUTH_KEY)
  api.setToken(null)
  api.logout?.()
  isAuthenticated.value = false
  authUser.value = ''
  authRole.value = ''
  authToken.value = ''
  activeView.value = 'calculator'
  cancelMedicationEdition()
}

const useRecentSearch = (term) => {
  searchTerm.value = term

  const exactMatch = medications.value.find(
    (medication) => normalizeText(medicationLabel(medication)) === normalizeText(term)
  )

  if (exactMatch) {
    selectMedication(exactMatch)
    return
  }

  if (filteredMedications.value.length > 0) {
    selectMedication(filteredMedications.value[0])
  }
}

const clearRecentSearches = () => {
  recentSearches.value = []
  localStorage.removeItem(RECENT_KEY)
}

const commitSearch = () => {
  const cleaned = searchTerm.value.trim()

  if (!cleaned) {
    return
  }

  if (filteredMedications.value.length > 0) {
    selectMedication(filteredMedications.value[0])
    return
  }

  saveRecentSearch(cleaned)
}

const addRedilutionInterval = (config) => {
  config.intervals.push(createRedilutionInterval())
}

const removeRedilutionInterval = (config, index) => {
  if (config.intervals.length === 1) {
    Object.assign(config.intervals[0], createRedilutionInterval())
    return
  }

  config.intervals.splice(index, 1)
}

const asRedilutionConfig = (config) => ({
  disabled: Boolean(config?.disabled),
  notApplicable: Boolean(config?.notApplicable),
  customText: String(config?.customText ?? '').trim(),
  hasObservations: Boolean(config?.hasObservations || config?.observations),
  observations: String(config?.observations ?? '').trim(),
  intervals: Boolean(config?.notApplicable) || Boolean(config?.disabled)
    ? []
    : parseRedilutionIntervals(config?.intervals || [])
})

const hasValidRedilutionConfig = (config) =>
  config.disabled || config.notApplicable || config.intervals.length > 0

const getRedilutionResult = (doseMg, config) => {
  const observations = (config.hasObservations || config.observations) ? String(config.observations ?? '').trim() : ''

  if (config.notApplicable) {
    return {
      notApplicable: true,
      customText: config.customText,
      value: '',
      intervalLabel: '',
      observations
    }
  }

  if (config.intervals.length === 0) {
    return { error: 'Nenhum intervalo de rediluição cadastrado.', observations }
  }

  const resolvedInterval = resolveRedilutionInterval(doseMg, config.intervals)

  if (!resolvedInterval) {
    return { error: 'Nenhum intervalo de rediluição compatível com a dose informada.', observations }
  }

  const diluentNeeded = (doseMg * resolvedInterval.interval.volumeMl) / resolvedInterval.interval.amountMg
  return {
    notApplicable: false,
    customText: '',
    value: `${diluentNeeded.toFixed(2)} mL`,
    intervalLabel: resolvedInterval.label,
    observations
  }
}

const parseRedilutionIntervals = (intervals) =>
  intervals
    .map((interval) => {
      const operator = interval.operator === 'above' ? 'above' : 'upTo'
      const amountMg = Number(interval.amountMg)
      const volumeMl = Number(interval.volumeMl)

      if (!Number.isFinite(amountMg) || amountMg <= 0) {
        return null
      }

      if (!Number.isFinite(volumeMl) || volumeMl <= 0) {
        return null
      }

      return {
        operator,
        amountMg,
        volumeMl
      }
    })
    .filter(Boolean)

const calculateDose = () => {
  const clearResults = () => {
    resultMl.value = ''
    redilutionResultMl.value = ''
    redilutionIntervalLabel.value = ''
    redilutionResults.value = []
  }

  if (!selectedMedication.value) {
    calcError.value = 'Selecione um medicamento antes de calcular.'
    clearResults()
    return
  }

  const ampouleVolume = Number(selectedMedication.value.volumeMl)
  const ampouleAmount = Number(selectedMedication.value.amountMg)

  if (ampouleVolume <= 0 || ampouleAmount <= 0) {
    calcError.value = 'Dados da ampola inválidos para cálculo.'
    clearResults()
    return
  }

  const prescribedValue = Number(prescribedMg.value)

  if (prescribedValue <= 0) {
    calcError.value = 'Informe a quantidade prescrita em mg com valor maior que zero.'
    clearResults()
    return
  }

  const medication = selectedMedication.value
  const volumeNeeded = (prescribedValue * ampouleVolume) / ampouleAmount
  resultMl.value = `${volumeNeeded.toFixed(2)} mL`

  const activeConfigurations = getActiveRedilutionConfigurations(medication)

  if (activeConfigurations.length === 0) {
    redilutionResults.value = [{
      label: '',
      notApplicable: true,
      customText: 'Não necessita rediluição.',
      value: '',
      intervalLabel: '',
      observations: ''
    }]
    redilutionResultMl.value = ''
    redilutionIntervalLabel.value = ''
    calcError.value = ''
    return
  }

  const results = activeConfigurations.map(({ label, config }) => ({
    label,
    ...getRedilutionResult(prescribedValue, config)
  }))

  const failedResult = results.find((result) => result.error)

  if (failedResult) {
    calcError.value = failedResult.label && failedResult.label !== 'Padrão'
      ? `${failedResult.label}: ${failedResult.error}`
      : failedResult.error
    redilutionResultMl.value = ''
    redilutionIntervalLabel.value = ''
    redilutionResults.value = []
    return
  }

  redilutionResults.value = results
  redilutionResultMl.value = results.length === 1 ? results[0].value : ''
  redilutionIntervalLabel.value = results.length === 1 ? results[0].intervalLabel : ''
  calcError.value = ''
}

const addMedication = async () => {
  adminError.value = ''
  adminSuccess.value = ''

  if (!canManage.value) {
    adminError.value = 'Apenas o perfil admin pode cadastrar medicamentos.'
    return
  }

  const name = newMedication.name.trim()
  const variation = newMedication.variation.trim()
  const description = newMedication.hasDescription ? newMedication.description.trim() : ''
  const volumeMl = Number(newMedication.volumeMl)
  const amountMg = Number(newMedication.amountMg)
  const classes = parseListInput(newMedication.classes)
  const reconstituition = parseMultilineInput(newMedication.reconstituition)
  const redilutionStandard = asRedilutionConfig(newMedication.redilutionStandard)
  const redilutionEVDireto = asRedilutionConfig(newMedication.redilutionEVDireto)
  const redilutionEVIntermitente = asRedilutionConfig(newMedication.redilutionEVIntermitente)
  const redilutionPediatria = asRedilutionConfig(newMedication.redilutionPediatria)
  const redilutionAdulto = asRedilutionConfig(newMedication.redilutionAdulto)
  const redilutionAcessoPeriferico = asRedilutionConfig(newMedication.redilutionAcessoPeriferico)
  const redilutionAcessoCentral = asRedilutionConfig(newMedication.redilutionAcessoCentral)
  const modes = []
  if (!redilutionStandard.disabled) modes.push('single')
  if (!redilutionEVDireto.disabled || !redilutionEVIntermitente.disabled) modes.push('ev')
  if (!redilutionPediatria.disabled || !redilutionAdulto.disabled) modes.push('age')
  if (!redilutionAcessoPeriferico.disabled || !redilutionAcessoCentral.disabled) modes.push('access')
  const infusionTime = parseMultilineInput(newMedication.infusionTime)

  if (!name || !variation) {
    adminError.value = 'Informe nome e variação do medicamento.'
    return
  }

  if (newMedication.hasDescription && !description) {
    adminError.value = 'Informe uma descrição breve do medicamento ou desative a opção.'
    return
  }

  if (volumeMl <= 0 || amountMg <= 0) {
    adminError.value = 'Volume e quantidade da ampola devem ser maiores que zero.'
    return
  }

  if (classes.length === 0) {
    adminError.value = 'Informe ao menos uma classe.'
    return
  }

  if (modes.length === 0) {
    adminError.value = 'Ative ao menos uma opção de rediluição.'
    return
  }

  const hasInvalidConfig =
    !hasValidRedilutionConfig(redilutionStandard) ||
    !hasValidRedilutionConfig(redilutionEVDireto) ||
    !hasValidRedilutionConfig(redilutionEVIntermitente) ||
    !hasValidRedilutionConfig(redilutionPediatria) ||
    !hasValidRedilutionConfig(redilutionAdulto) ||
    !hasValidRedilutionConfig(redilutionAcessoPeriferico) ||
    !hasValidRedilutionConfig(redilutionAcessoCentral)

  if (hasInvalidConfig) {
    adminError.value = 'Configure ao menos um intervalo válido ou marque "Não se aplica" para cada tipo de rediluição ativo.'
    return
  }

  const medicationData = {
    name,
    presentationType: newMedication.presentationType || 'ampola',
    variation,
    volumeMl,
    amountMg,
    description,
    classes,
    reconstituition,
    redilutionModes: modes,
    redilutionMode: modes[0] || 'single',
    redilutionStandard,
    redilutionEVDireto,
    redilutionEVIntermitente,
    redilutionPediatria,
    redilutionAdulto,
    redilutionAcessoPeriferico,
    redilutionAcessoCentral,
    redilutionNotApplicable: redilutionStandard.notApplicable,
    redilutionCustomText: redilutionStandard.customText,
    redilutionIntervals: redilutionStandard.intervals,
    infusionTime
  }

  try {
    adminLoading.value = true
    let newEntry

    if (isEditingMedication.value) {
      await api.updateMedication(editingMedicationId.value, medicationData)
      newEntry = normalizeMedication({
        id: editingMedicationId.value,
        ...medicationData
      })
    } else {
      const id = `${slugify(`${name}-${variation}`)}-${Date.now().toString(36)}`
      await api.createMedication({ id, ...medicationData })
      newEntry = normalizeMedication({ id, ...medicationData })
    }

    selectMedication(newEntry)
    resetNewMedication()
    adminSuccess.value = isEditingMedication.value
      ? 'Medicamento atualizado com sucesso.'
      : 'Medicamento cadastrado com sucesso.'
    editingMedicationId.value = ''

    await loadMedications()
  } catch (error) {
    adminError.value = error.message || 'Erro ao salvar medicamento. Tente novamente.'
  } finally {
    adminLoading.value = false
  }
}

const removeCustomMedication = async (id) => {
  try {
    adminError.value = ''
    adminSuccess.value = ''
    adminLoading.value = true
    
    await api.deleteMedication(id)

    if (selectedMedication.value?.id === id) {
      selectedMedication.value = null
      searchTerm.value = ''
      clearCalculator()
    }

    if (editingMedicationId.value === id) {
      cancelMedicationEdition()
    }

    adminSuccess.value = 'Medicamento removido com sucesso.'
    await loadMedications()
  } catch (error) {
    adminError.value = error.message || 'Erro ao remover medicamento.'
  } finally {
    adminLoading.value = false
  }
}

watch([prescribedMg], () => {
  resultMl.value = ''
  redilutionResultMl.value = ''
  redilutionIntervalLabel.value = ''
  redilutionResults.value = []
  calcError.value = ''
})

watch(() => newMedication.variation, (value) => {
  if (isSettingVariation.value) {
    return
  }

  const trimmed = String(value ?? '').trim()

  if (!trimmed) {
    variationAutoEnabled.value = true
    return
  }

  variationAutoEnabled.value = trimmed === lastAutoVariation.value
})

watch([() => newMedication.amountMg, () => newMedication.volumeMl], () => {
  const label = buildVariationLabel(newMedication.amountMg, newMedication.volumeMl)
  lastAutoVariation.value = label

  if (!variationAutoEnabled.value) {
    return
  }

  isSettingVariation.value = true
  newMedication.variation = label
  isSettingVariation.value = false
})

watch(authRole, (role) => {
  if (role !== 'ADMIN') {
    activeView.value = 'calculator'
    cancelMedicationEdition()
  }
})

watch([activeView, canManage, medications, adminSearchTerm], async () => {
  await nextTick()
  setupAdminListSync()
})

onMounted(() => {
  isIosDevice.value = detectIosDevice()
  updateStandaloneMode()

  // Initialize Vercel Analytics
  inject()

  window.addEventListener('beforeinstallprompt', handleBeforeInstallPrompt)
  window.addEventListener('appinstalled', handleAppInstalled)

  if (window.matchMedia) {
    displayModeQuery = window.matchMedia('(display-mode: standalone)')
    if (displayModeQuery.addEventListener) {
      displayModeQuery.addEventListener('change', updateStandaloneMode)
    } else if (displayModeQuery.addListener) {
      displayModeQuery.addListener(updateStandaloneMode)
    }
  }

  if (window.matchMedia) {
    adminLayoutQuery = window.matchMedia('(min-width: 1025px)')
    if (adminLayoutQuery.addEventListener) {
      adminLayoutQuery.addEventListener('change', handleAdminLayoutChange)
    } else if (adminLayoutQuery.addListener) {
      adminLayoutQuery.addListener(handleAdminLayoutChange)
    }
  }

  setupAdminListSync()
  window.addEventListener('scroll', handleScroll, { passive: true })
  handleScroll()

  if (adminDialogRef.value && !('closedBy' in HTMLDialogElement.prototype)) {
    const dialogEl = adminDialogRef.value
    const isOutside = (e) => {
      const r = dialogEl.getBoundingClientRect()
      return e.clientX < r.left || e.clientX > r.right || e.clientY < r.top || e.clientY > r.bottom
    }
    let pressedOutside = false
    const onPointerDown = (e) => {
      pressedOutside = isOutside(e)
    }
    const onPointerUp = (e) => {
      if (pressedOutside && isOutside(e)) {
        closeAdminLogin()
      }
      pressedOutside = false
    }
    dialogEl.addEventListener('pointerdown', onPointerDown)
    dialogEl.addEventListener('pointerup', onPointerUp)
    cleanupDialogLightDismiss = () => {
      dialogEl.removeEventListener('pointerdown', onPointerDown)
      dialogEl.removeEventListener('pointerup', onPointerUp)
    }
  }
})

onBeforeUnmount(() => {
  cleanupDialogLightDismiss?.()
  window.removeEventListener('scroll', handleScroll)
  window.removeEventListener('beforeinstallprompt', handleBeforeInstallPrompt)
  window.removeEventListener('appinstalled', handleAppInstalled)

  if (displayModeQuery?.removeEventListener) {
    displayModeQuery.removeEventListener('change', updateStandaloneMode)
  } else if (displayModeQuery?.removeListener) {
    displayModeQuery.removeListener(updateStandaloneMode)
  }

  if (adminLayoutQuery?.removeEventListener) {
    adminLayoutQuery.removeEventListener('change', handleAdminLayoutChange)
  } else if (adminLayoutQuery?.removeListener) {
    adminLayoutQuery.removeListener(handleAdminLayoutChange)
  }

  if (adminFormResizeObserver) {
    adminFormResizeObserver.disconnect()
    adminFormResizeObserver = null
  }
})

loadSession()
loadRecentSearches()
loadMedications()
</script>

<template>
  <main class="app-shell">
    <header class="card hero">
      <div class="hero-title">
        <h1 class="sr-only">PEDSAFE — Calculadora de Dosagem HUSM</h1>
        <picture class="hero-logo-picture">
          <source
            media="(max-width: 680px)"
            :srcset="LOGO_MOBILE_URL"
          />
          <img
            :src="LOGO_DESKTOP_URL"
            alt="PEDSAFE - Cuidado a cada dose. Hospital Universitário de Santa Maria"
            class="hero-logo"
          />
        </picture>
      </div>
      <div class="hero-controls">
        <div v-if="canManage" class="header-actions" style="width:100%">
          <span  class="badge" style="width:100%; text-align:center">Logado como {{ roleLabel }}</span>
        </div>

        <div class="header-nav">
          <template v-if="canManage">
            <button
              type="button"
              class="tab-btn"
              :class="{ active: activeView === 'calculator' }"
              aria-label="Calculadora"
              @click="activeView = 'calculator'"
            >
              <span class="tab-icon" aria-hidden="true"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-calculator-icon lucide-calculator"><rect width="16" height="20" x="4" y="2" rx="2"/><line x1="8" x2="16" y1="6" y2="6"/><line x1="16" x2="16" y1="14" y2="18"/><path d="M16 10h.01"/><path d="M12 10h.01"/><path d="M8 10h.01"/><path d="M12 14h.01"/><path d="M8 14h.01"/><path d="M12 18h.01"/><path d="M8 18h.01"/></svg></span>
              <span class="tab-text">Calculadora</span>
            </button>

            <button
              type="button"
              class="tab-btn"
              :class="{ active: activeView === 'admin' }"
              aria-label="Administração"
              @click="activeView = 'admin'"
            >
              <span class="tab-icon" aria-hidden="true"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-settings-icon lucide-settings"><path d="M9.671 4.136a2.34 2.34 0 0 1 4.659 0 2.34 2.34 0 0 0 3.319 1.915 2.34 2.34 0 0 1 2.33 4.033 2.34 2.34 0 0 0 0 3.831 2.34 2.34 0 0 1-2.33 4.033 2.34 2.34 0 0 0-3.319 1.915 2.34 2.34 0 0 1-4.659 0 2.34 2.34 0 0 0-3.32-1.915 2.34 2.34 0 0 1-2.33-4.033 2.34 2.34 0 0 0 0-3.831A2.34 2.34 0 0 1 6.35 6.051a2.34 2.34 0 0 0 3.319-1.915"/><circle cx="12" cy="12" r="3"/></svg></span>
              <span class="tab-text">Administração</span>
            </button>

            <button
              type="button"
              class="btn-secondary logout-btn"
              aria-label="Sair"
              @click="handleLogout"
            >
              <span class="tab-icon" aria-hidden="true"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-log-out-icon lucide-log-out"><path d="m16 17 5-5-5-5"/><path d="M21 12H9"/><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/></svg></span>
              <span class="tab-text">Sair</span>
            </button>
          </template>

          <button
            v-else
            type="button"
            class="btn-secondary admin-login-btn"
            aria-label="Acesso Administrativo"
            @click="openAdminLogin"
          >
            <span class="tab-icon" aria-hidden="true"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="18" height="11" x="3" y="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg></span>
            <span class="tab-text">Administrativo</span>
          </button>
        </div>
      </div>
    </header>

    <section class="dashboard-shell">
      <section v-if="activeView === 'calculator' || !canManage" class="dashboard-grid">
        <article class="card search-panel">
          <h2>Pesquisar medicamento</h2>
          <p class="muted">
            Digite nome, apresentação ou classe. Pressione Enter para selecionar o
            primeiro resultado.
          </p>

          <p v-if="medicationsError" class="error-msg">{{ medicationsError }}</p>
          <p v-if="medicationsLoading" class="muted">Carregando medicamentos...</p>

          <div class="search-box">
            <input
              v-model="searchTerm"
              class="input search-input"
              type="text"
              placeholder="Ex.: dipirona, morfina, ceftriaxona"
              @keyup.enter="commitSearch"
            />
            <button
              v-if="searchTerm"
              type="button"
              class="clear-btn"
              aria-label="Limpar busca"
              @click="clearSearch"
            >
              ×
            </button>
          </div>

          <ul v-if="filteredMedications.length > 0" class="result-list">
            <li v-for="medication in filteredMedications" :key="medication.id">
              <button
                type="button"
                class="result-btn"
                @click="selectMedication(medication)"
              >
                <strong>{{ medication.name }}</strong>
                <small>{{ medication.variation }}</small>
              </button>
            </li>
          </ul>
          <p v-else class="empty-text">Nenhum medicamento encontrado.</p>

          <div class="recent-wrap">
            <div class="recent-head">
              <h3>Pesquisas recentes</h3>
              <button
                type="button"
                class="text-btn"
                :disabled="recentSearches.length === 0"
                @click="clearRecentSearches"
              >
                Limpar
              </button>
            </div>

            <div class="chips">
              <button
                v-for="item in recentSearches"
                :key="item"
                type="button"
                class="chip"
                @click="useRecentSearch(item)"
              >
                {{ item }}
              </button>
              <p v-if="recentSearches.length === 0" class="empty-inline">
                Sem histórico de pesquisas.
              </p>
            </div>
          </div>
        </article>

        <article ref="detailPanelRef" class="card detail-panel">
          <div v-if="selectedMedication" class="detail-layout">
            <div class="detail-info">
              <div class="med-head">
                <div>
                  <h2>{{ selectedMedication.name }}</h2>
                  <p class="med-variation">
                    {{ selectedMedicationPresentationLabel }} <span class="variation-sep">|</span> {{ selectedMedication.variation }}
                  </p>
                </div>
              </div>

              <p v-if="selectedMedication.description?.trim()" class="med-description">
                {{ selectedMedication.description }}
              </p>

              <p class="subtitle">Classe</p>
              <ul class="indication-list" v-if="selectedMedication.classes.length > 0">
                <li v-for="item in selectedMedication.classes" :key="item">
                  {{ item }}
                </li>
              </ul>
              <p v-else class="empty-text">Não informado.</p>

              <p class="subtitle">Reconstituição</p>
              <ul
                class="indication-list"
                v-if="selectedMedication.reconstituition.length > 0"
              >
                <li
                  v-for="item in selectedMedication.reconstituition"
                  :key="item"
                >
                  {{ item }}
                </li>
              </ul>
              <p v-else class="empty-text">Não informado.</p>

              <p class="subtitle">Rediluição</p>
              <div
                v-for="group in redilutionDisplayGroups"
                :key="group.label || 'padrão'"
                class="redilution-detail-group"
              >
                <p v-if="group.label" class="redilution-detail-title">{{ group.label }}</p>
                <ul class="indication-list" v-if="group.lines.length > 0">
                  <li v-for="item in group.lines" :key="item">{{ item }}</li>
                </ul>
                <p v-else class="empty-text">Não informado.</p>
                <p v-if="group.observations" class="redilution-detail-obs">
                  <strong>Obs:</strong> {{ group.observations }}
                </p>
              </div>

              <p class="subtitle">Tempo de infusão</p>
              <ul
                class="indication-list"
                v-if="selectedMedication.infusionTime.length > 0"
              >
                <li v-for="item in selectedMedication.infusionTime" :key="item">
                  {{ item }}
                </li>
              </ul>
              <p v-else class="empty-text">Não informado.</p>
            </div>

            <div class="detail-calc">
              <section class="calc-card">
              <div class="calc-head">
                <h3>Calculadora</h3>
              </div>

              <div class="form-grid">
                <label class="field-group">
                  <span>{{ selectedMedicationVolumeLabel }}</span>
                  <input class="input" :value="selectedMedication.volumeMl" readonly />
                </label>

                <label class="field-group">
                  <span>{{ selectedMedicationAmountLabel }}</span>
                  <input class="input" :value="selectedMedication.amountMg" readonly />
                </label>

                <label class="field-group">
                  <span>Quantidade prescrita (mg)</span>
                  <input
                    v-model="prescribedMg"
                    class="input"
                    type="number"
                    min="0"
                    step="0.01"
                    placeholder="Ex.: 250"
                  />
                </label>

                <button type="button" class="btn-primary full" style="margin-top: 1rem; grid-column: 1 / -1;" @click="calculateDose">
                  Calcular
                </button>

                <label class="field-group full-row">
                  <span>Volume necessário (mL)</span>
                  <input
                    class="input result"
                    :value="resultMl"
                    readonly
                    placeholder="Resultado do cálculo"
                  />
                </label>

                <template v-if="redilutionResults.length === 1">
                  <div class="field-group full-row single-redilution-result">
                    <h4 v-if="redilutionResults[0].label && redilutionResults[0].label !== 'Padrão'">
                      {{ redilutionResults[0].label }}
                    </h4>
                    <template v-if="redilutionResults[0].notApplicable">
                      <div class="not-applicable-container">
                        <span>Rediluição</span>
                        <div class="not-applicable-box">
                          <div class="not-applicable-badge">Não necessita rediluição</div>
                          <div v-if="redilutionResults[0].customText" class="not-applicable-text">
                            {{ redilutionResults[0].customText }}
                          </div>
                          <div v-else-if="selectedMedication.diluition?.length > 0" class="not-applicable-text">
                            <p v-for="item in selectedMedication.diluition" :key="item">{{ item }}</p>
                          </div>
                        </div>
                      </div>
                    </template>
                    <template v-else>
                      <label class="field-group">
                        <span>Rediluir em (mL)</span>
                        <input
                          class="input result"
                          :value="redilutionResults[0].value"
                          readonly
                          placeholder="Resultado da rediluição"
                        />
                      </label>
                      <p v-if="redilutionResults[0].intervalLabel" class="hint">
                        Intervalo aplicado: {{ redilutionResults[0].intervalLabel }}
                      </p>
                    </template>
                    <p v-if="redilutionResults[0].observations" class="redilution-obs-badge">
                      <strong>Obs:</strong> {{ redilutionResults[0].observations }}
                    </p>
                  </div>
                </template>

                <div v-else-if="redilutionResults.length > 1" class="dual-redilution-results full-row">
                  <article
                    v-for="result in redilutionResults"
                    :key="result.label"
                    class="dual-redilution-card"
                  >
                    <h4>{{ result.label }}</h4>
                    <template v-if="result.notApplicable">
                      <p class="not-applicable-badge">Não necessita rediluição</p>
                      <p v-if="result.customText" class="not-applicable-text">{{ result.customText }}</p>
                    </template>
                    <template v-else>
                      <span class="result-caption">Rediluir em</span>
                      <strong class="dual-result-value">{{ result.value || '—' }}</strong>
                      <p v-if="result.intervalLabel" class="hint">Intervalo aplicado: {{ result.intervalLabel }}</p>
                    </template>
                    <p v-if="result.observations" class="redilution-obs-badge">
                      <strong>Obs:</strong> {{ result.observations }}
                    </p>
                  </article>
                </div>
              </div>

              <p v-if="calcError" class="error-msg">{{ calcError }}</p>
              </section>
            </div>
          </div>

          <div v-else class="placeholder">
            <h2>Selecione um medicamento</h2>
            <p>
              Ao escolher um item na busca, você verá a descrição, classe, reconstituição,
              rediluição, tempo de infusão e a calculadora com os campos preenchidos.
            </p>
          </div>
        </article>
      </section>

      <section v-if="canManage && activeView === 'admin'" class="admin-layout">
        <article ref="adminFormRef" class="card admin-form-card">
          <div class="admin-card-head">
            <h2>Cadastro</h2>
            <button
              type="button"
              class="collapse-toggle-btn"
              :aria-expanded="!isAdminFormCollapsed"
              aria-controls="admin-form-content"
              :aria-label="isAdminFormCollapsed ? 'Expandir cadastro' : 'Recolher cadastro'"
              @click="isAdminFormCollapsed = !isAdminFormCollapsed"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                width="20"
                height="20"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2.5"
                stroke-linecap="round"
                stroke-linejoin="round"
                :class="{ rotated: isAdminFormCollapsed }"
              >
                <path d="m18 15-6-6-6 6" />
              </svg>
            </button>
          </div>

          <div
            id="admin-form-content"
            class="admin-collapsible-body"
            :class="{ 'is-collapsed': isAdminFormCollapsed }"
          >
            <form class="admin-form" @submit.prevent="addMedication">
            <fieldset class="field-group presentation-type-fieldset">
              <legend class="field-label-text">Apresentação do medicamento</legend>
              <div class="presentation-type-grid">
                <label
                  v-for="type in PRESENTATION_TYPES"
                  :key="type.id"
                  class="radio-card-label"
                >
                  <input
                    v-model="newMedication.presentationType"
                    type="radio"
                    name="presentationType"
                    :value="type.id"
                  />
                  <span>{{ type.label }}</span>
                </label>
              </div>
            </fieldset>

            <label class="field-group">
              <span>Nome do medicamento</span>
              <input
                v-model="newMedication.name"
                class="input"
                type="text"
                placeholder="Ex.: Midazolam"
              />
            </label>

            <label class="field-group">
              <span>{{ presentationVolumeLabel }}</span>
              <input
                v-model="newMedication.volumeMl"
                class="input"
                type="number"
                min="0"
                step="0.01"
                placeholder="Ex.: 2"
              />
            </label>

            <label class="field-group">
              <span>{{ presentationAmountLabel }}</span>
              <input
                v-model="newMedication.amountMg"
                class="input"
                type="number"
                min="0"
                step="0.01"
                placeholder="Ex.: 100"
              />
            </label>

            <label class="field-group">
              <span>Variação (diluição)</span>
              <input
                v-model="newMedication.variation"
                class="input"
                type="text"
                placeholder="Ex.: 5 mg / 1 mL"
              />
            </label>

            <div class="field-group description-toggle-group">
              <div class="field-head-row">
                <span class="field-label-text">Descrição breve</span>
                <label class="switch-label" for="med-description-toggle">
                  <span>{{ newMedication.hasDescription ? 'Ativada' : 'Desativada' }}</span>
                  <input
                    id="med-description-toggle"
                    v-model="newMedication.hasDescription"
                    type="checkbox"
                    switch
                    role="switch"
                    class="toggle-switch"
                  />
                </label>
              </div>
              <textarea
                v-if="newMedication.hasDescription"
                v-model="newMedication.description"
                class="input textarea"
                placeholder="Descrição clínica resumida do medicamento"
              ></textarea>
            </div>

            <label class="field-group">
              <span>Classe (separar por vírgula para mais de um item)</span>
              <input
                v-model="newMedication.classes"
                class="input"
                type="text"
                placeholder="Ex.: Antiviral, Penicilina, ..."
              />
            </label>

            <label class="field-group">
              <span>Reconstituição (1 item por linha)</span>
              <textarea
                v-model="newMedication.reconstituition"
                class="input textarea"
                placeholder="Ex.: 1.000.000 UI: 2 mL"
              ></textarea>
            </label>

            <fieldset class="field-group redilution-mode-fieldset">
              <legend>Modo de Diluição</legend>
              <p class="hint">Ative uma ou mais formas de configurar a rediluição deste medicamento.</p>
            </fieldset>

            <div class="dual-redilution-configs">
              <section
                v-for="item in redilutionConfigSections"
                :key="item.key"
                class="redilution-config-section"
                :class="{ 'is-disabled': newMedication[item.key].disabled }"
              >
                <div class="field-head-row">
                  <div class="head-title-wrap">
                    <h3>{{ item.label }}</h3>
                  </div>

                  <div class="head-actions">
                    <input
                      :id="`redilution-toggle-${item.key}`"
                      type="checkbox"
                      switch
                      role="switch"
                      class="toggle-switch"
                      :checked="!newMedication[item.key].disabled"
                      :aria-label="`Ativar ou desativar ${item.label}`"
                      :title="newMedication[item.key].disabled ? `Ativar ${item.label}` : `Desativar ${item.label}`"
                      @change="newMedication[item.key].disabled = !$event.target.checked"
                    />
                  </div>
                </div>
                <div>
                  <label v-if="!newMedication[item.key].disabled" class="checkbox-inline-label">
                    <input v-model="newMedication[item.key].notApplicable" type="checkbox" />
                    <span>Não se aplica / Outras regras</span>
                  </label>
                </div>
                <div v-if="!newMedication[item.key].disabled">
                  <div v-if="!newMedication[item.key].notApplicable" class="redilution-intervals">
                    <button
                      type="button"
                      class="btn-secondary compact"
                      @click="addRedilutionInterval(newMedication[item.key])"
                    >
                      Adicionar intervalo
                    </button>
                    <div
                      v-for="(interval, index) in newMedication[item.key].intervals"
                      :key="`${item.key}-interval-${index}`"
                      class="redilution-row"
                    >
                      <select v-model="interval.operator" class="input">
                        <option value="upTo">até</option>
                        <option value="above">acima de</option>
                      </select>
                      <div class="input-unit-wrap">
                        <input
                          v-model="interval.amountMg"
                          class="input input-unit"
                          type="number"
                          min="0"
                          step="0.01"
                          placeholder="0"
                        />
                        <span class="input-unit-label">mg</span>
                      </div>
                      <div class="input-unit-wrap">
                        <input
                          v-model="interval.volumeMl"
                          class="input input-unit"
                          type="number"
                          min="0"
                          step="0.01"
                          placeholder="0"
                        />
                        <span class="input-unit-label">mL</span>
                      </div>
                      <button
                        type="button"
                        class="btn-danger compact"
                        @click="removeRedilutionInterval(newMedication[item.key], index)"
                      >
                        Remover
                      </button>
                    </div>
                  </div>
                  <div v-else class="redilution-custom-wrap">
                    <textarea
                      v-model="newMedication[item.key].customText"
                      class="input textarea"
                      placeholder="Descreva os detalhes ou regras de rediluição"
                      rows="3"
                    ></textarea>
                  </div>

                  <!-- Checkbox de observações abaixo dos intervalos -->
                  <div class="redilution-observations-wrap">
                    <label class="checkbox-inline-label obs-toggle">
                      <input v-model="newMedication[item.key].hasObservations" type="checkbox" />
                      <span>Adicionar observações:</span>
                    </label>
                    <div v-if="newMedication[item.key].hasObservations" class="obs-input-wrap">
                      <textarea
                        v-model="newMedication[item.key].observations"
                        class="input textarea obs-textarea"
                        placeholder="Observações clínicas adicionais (ex.: Infundir em no mínimo 60 min; risco de flebite...)"
                        rows="2"
                      ></textarea>
                    </div>
                  </div>
                </div>
                <div v-else class="disabled-placeholder">
                  <p class="muted">Este tipo de diluição está desativado e não será considerado na calculadora.</p>
                </div>
              </section>
            </div>

            <label class="field-group">
              <span>Tempo de infusão (1 item por linha)</span>
              <textarea
                v-model="newMedication.infusionTime"
                class="input textarea"
                placeholder="Ex.: Crianças: 60 min"
              ></textarea>
            </label>

            <div class="admin-actions">
              <button
                type="submit"
                class="btn-primary full"
                :disabled="adminLoading"
              >
                {{ adminLoading ? 'Salvando...' : isEditingMedication ? 'Salvar alterações' : 'Adicionar medicamento' }}
              </button>
              <button
                v-if="isEditingMedication"
                type="button"
                class="btn-secondary full"
                :disabled="adminLoading"
                @click="cancelMedicationEdition"
              >
                Cancelar edição
              </button>
            </div>
          </form>

            <p v-if="adminError" class="error-msg">{{ adminError }}</p>
            <p v-if="adminSuccess" class="success-msg">{{ adminSuccess }}</p>
          </div>
        </article>

        <article
          ref="adminListRef"
          class="card admin-list-card"
          :class="{ 'is-collapsed': isAdminListCollapsed }"
        >
          <div class="admin-card-head">
            <h2>Medicamentos cadastrados</h2>
            <button
              type="button"
              class="collapse-toggle-btn"
              :aria-expanded="!isAdminListCollapsed"
              aria-controls="admin-list-content"
              :aria-label="isAdminListCollapsed ? 'Expandir medicamentos cadastrados' : 'Recolher medicamentos cadastrados'"
              @click="isAdminListCollapsed = !isAdminListCollapsed"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                width="20"
                height="20"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2.5"
                stroke-linecap="round"
                stroke-linejoin="round"
                :class="{ rotated: isAdminListCollapsed }"
              >
                <path d="m18 15-6-6-6 6" />
              </svg>
            </button>
          </div>

          <div
            id="admin-list-content"
            class="admin-list-body admin-collapsible-body"
            :class="{ 'is-collapsed': isAdminListCollapsed }"
          >
            <p class="muted">Total de cadastros: {{ medications.length }}</p>

            <p class="muted">
              Pesquise por nome, apresentação ou classe. Pressione Enter para editar o
              primeiro resultado.
            </p>

            <div class="search-box">
              <input
                v-model="adminSearchTerm"
                class="input search-input"
                type="text"
                placeholder="Ex.: dipirona, ceftriaxona, antifúngico"
                @keyup.enter="commitAdminSearch"
              />
              <button
                v-if="adminSearchTerm"
                type="button"
                class="clear-btn"
                aria-label="Limpar busca"
                @click="clearAdminSearch"
              >
                ×
              </button>
            </div>

            <ul v-if="adminFilteredMedications.length > 0" class="admin-med-list">
              <li
                v-for="medication in adminFilteredMedications"
                :key="medication.id"
                class="admin-med-item"
                :class="{ editing: editingMedicationId === medication.id }"
              >
                <div>
                  <strong>{{ medication.name }}</strong>
                  <p class="admin-meta">{{ medication.variation }}</p>
                  <p class="admin-meta">
                    {{ medication.amountMg }} mg em {{ medication.volumeMl }} mL
                  </p>
                  <p v-if="editingMedicationId === medication.id" class="editing-tag">
                    Em edição
                  </p>
                </div>

                <div class="admin-item-actions">
                  <button
                    type="button"
                    class="btn-secondary compact"
                    :disabled="adminLoading"
                    @click="editMedicationFromAdminSearch(medication)"
                  >
                    Editar
                  </button>
                  <button
                    type="button"
                    class="btn-danger compact"
                    :disabled="adminLoading"
                    @click="removeCustomMedication(medication.id)"
                  >
                    Remover
                  </button>
                </div>
              </li>
            </ul>
            <p v-else class="empty-text">
              {{ adminSearchTerm ? 'Nenhum medicamento encontrado.' : 'Nenhum medicamento cadastrado.' }}
            </p>
          </div>
        </article>
      </section>
    </section>

    <article v-if="showInstallCard" class="card install-card">
      <div class="install-header">
        <h3>Instalar app</h3>
        <span class="badge">PWA</span>
      </div>
      <p class="muted">
        Tenha acesso rápido pela tela inicial do seu dispositivo.
      </p>

      <div class="install-actions">
        <button
          v-if="canInstallApp"
          type="button"
          class="btn-primary"
          @click="triggerInstall"
        >
          Instalar app
        </button>
        <p v-else class="install-hint">
          Se o botão não aparecer, siga os passos abaixo.
        </p>
      </div>

      <div class="install-steps">
        <p>
          <strong>Android (Chrome/Edge):</strong> Menu (três pontos) → Instalar
          app | Adicionar à tela inicial.
        </p>
        <p>
          <strong>iPhone (Safari):</strong> Compartilhar → Adicionar à Tela de Início.
        </p>
        <p>
          <strong>Chrome/Edge (Windows/MacOS):</strong> Menu (três pontos) → Transmitir, salvar e compartilhar → Instalar Calculadora HUSM | Criar atalho.
        </p>
        <p>
          <strong>Safari (MacOS):</strong> Compartilhar → Adicionar ao Dock.
        </p>
      </div>
    </article>

    <dialog
      ref="adminDialogRef"
      class="admin-login-dialog"
      closedby="any"
      aria-labelledby="admin-login-title"
      @close="onAdminDialogClose"
    >
      <div class="modal-card admin-dialog-card">
        <div class="modal-header">
          <h1 id="admin-login-title" class="dialog-title">Acesso administrativo</h1>
          <button
            type="button"
            class="modal-close"
            aria-label="Fechar"
            @click="closeAdminLogin"
          >
            ×
          </button>
        </div>
        <p class="muted">
          Entre com usuário e senha de administrador para gerenciar os medicamentos.
        </p>

        <form class="stack-form" @submit.prevent="handleLogin">
          <label class="field-group">
            <span>Usuário</span>
            <input
              v-model="loginUser"
              class="input"
              type="text"
              placeholder="Digite seu usuário"
              autocomplete="username"
              autofocus
            />
          </label>

          <label class="field-group">
            <span>Senha</span>
            <input
              v-model="loginPassword"
              class="input"
              type="password"
              placeholder="Digite sua senha"
              autocomplete="current-password"
            />
          </label>

          <button type="submit" class="btn-primary" :disabled="loginLoading">
            {{ loginLoading ? 'Entrando...' : 'Entrar' }}
          </button>
        </form>

        <p v-if="loginError" class="error-msg">{{ loginError }}</p>
      </div>
    </dialog>

    <footer class="app-footer">
      <button type="button" class="footer-link" @click="openAbout">
        Sobre o app
      </button>
      <span class="footer-sep">|</span>
      <button
        type="button"
        class="footer-link"
        :disabled="isReloading"
        title="Limpar cache do navegador e recarregar a página"
        @click="handleHardReload"
      >
        {{ isReloading ? 'Recarregando...' : 'Recarregar página' }}
      </button>
    </footer>

    <div
      v-if="isAboutOpen"
      class="modal-overlay"
      role="dialog"
      aria-modal="true"
      aria-label="Sobre o app"
      @click.self="closeAbout"
    >
      <div class="modal-card">
        <div class="modal-header">
          <h3>Sobre o app</h3>
          <button
            type="button"
            class="modal-close"
            aria-label="Fechar"
            @click="closeAbout"
          >
            ×
          </button>
        </div>
        <div class="modal-body">
          <p>
            Aplicativo desenvolvido por estudantes do PET-CC para o Hospital Universit&aacute;rio
            de Santa Maria (UFSM).
          </p>
          <p>
            Esta calculadora permite calcular, de forma r&aacute;pida e segura, a quantidade e
            a redilu&iacute;&ccedil;&atilde;o de um medicamento prescrito, apoiando o trabalho do profissional
            da sa&uacute;de.
          </p>
          <p>
            A aplica&ccedil;&atilde;o web pode ser acessada pelo navegador ou instalada em dispositivos
            m&oacute;veis e computadores.
          </p>
          <p>
            O reposit&oacute;rio do aplicativo est&aacute; dispon&iacute;vel
            <a :href="REPO_URL" target="_blank" rel="noreferrer">neste GitHub</a>.
          </p>
          <p class="modal-signature">PET-CC - 2026</p>
        </div>
      </div>
    </div>

    <button
      type="button"
      class="scroll-top-btn"
      :class="{ visible: showScrollTop }"
      aria-label="Rolar para o topo"
      title="Rolar para o topo da página"
      @click="scrollToTop"
    >
      <svg xmlns="http://www.w3.org/2000/svg" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
        <path d="m18 15-6-6-6 6"/>
      </svg>
    </button>
  </main>
</template>
