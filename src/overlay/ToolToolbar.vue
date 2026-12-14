<script setup lang="ts">
/**
 * 页内悬浮工具栏（竖条方案）：绝对定位于 overlay 容器内。
 *
 * 布局：
 * - 竖直窄条，pinned（always 常驻）默认停靠屏幕右侧并垂直居中，可拖动、位置持久化；
 * - 弹出（Space 呼出）以 anchorX/anchorY（指针位置）为中心，clamp 在视口内；
 * - 分组：模式 / 工具 / 属性（颜色·线宽·描边）/ 操作 / 退出，组间用圆点分隔；
 * - 颜色、线宽、文字描边常驻只显示「当前值」，点击向左弹出浮层选择；
 * - 清空 / 退出用危险色，降低误触风险；工具图标右下角带快捷键角标。
 *
 * 行为契约与父组件保持一致：所有 props / emits、panelHover、panelDrag、
 * syncPanelHover 暴露方法均保留，绘制/键盘逻辑不在此组件。
 */
import { ref, nextTick, onMounted, onUnmounted, computed, watch } from 'vue'
import { Undo2, Redo2, Trash2, Layout, Copy, MousePointer2, Pin, X, Pen, Type } from '@lucide/vue'
import type { Tool } from '../core/composables/useDrawing'
import { useI18n } from '../i18n'
import { DRAWING_TOOL_DEFS, SELECT_TOOL_DEF, WIDTH_PRESETS } from '../core/constants/tools'
import { COLOR_ROWS } from '../core/constants/colors'
import {
  TEXT_OUTLINE_WIDTH_PRESETS,
  normalizeTextOutline,
  resolveTextOutlineColor,
  resolveAutoTextOutlineColor,
} from '../core/constants/textOutline'
import { loadToolbarPosition, saveToolbarPosition } from '../core/utils/toolbarPosition'
import type { TextOutlineStyle } from '../core/composables/drawingTypes'

const { t } = useI18n()

const props = defineProps<{
  pinned: boolean
  currentTool: Tool
  currentColor: string
  lineWidth: number
  textOutline: TextOutlineStyle
  whiteboardMode: boolean
  penetrationMode?: boolean
  canUndo: boolean
  canRedo: boolean
  canClear: boolean
  anchorX: number
  anchorY: number
  pointerX: number
  pointerY: number
}>()

const emit = defineEmits<{
  selectTool: [tool: Tool]
  selectColor: [color: string]
  updateLineWidth: [width: number]
  updateTextOutline: [textOutline: TextOutlineStyle]
  close: []
  undo: []
  redo: []
  clearAll: []
  toggleWhiteboard: []
  copy: []
  togglePenetration: []
  togglePin: []
  exitDrawing: []
  panelHover: [hovering: boolean]
  panelDrag: [dragging: boolean]
}>()

/** 竖条宽度（clamp 与默认停靠用；实际宽度由 CSS 决定）。 */
const PANEL_WIDTH = 60
const EDGE_MARGIN = 12

const tools = computed(() => [
  { ...SELECT_TOOL_DEF, label: t(`tools.${SELECT_TOOL_DEF.id}`) },
  ...DRAWING_TOOL_DEFS.map((d) => ({ ...d, label: t(`tools.${d.id}`) })),
])
const colors = COLOR_ROWS
const allColors = computed(() => colors[0] ?? [])
const widths = computed(() => WIDTH_PRESETS.map((v) => ({ value: v, label: t(`widths.${v}`) })))
const outlineWidths = computed(() => TEXT_OUTLINE_WIDTH_PRESETS.map((v) => ({ value: v, label: t(`widths.${v}`) })))
const outlinePreviewColor = computed(() => resolveTextOutlineColor(props.textOutline, props.currentColor))
const customOutlineColor = computed(() => normalizeTextOutline(props.textOutline).color)
const showOutline = computed(() => props.currentTool === 'text')

/** White ✓ on dark swatches; black ✓ on light ones. */
function needsWhiteCheck(color: string): boolean {
  return resolveAutoTextOutlineColor(color) === '#FFFFFF'
}

function selectTool(tool: Tool) {
  closeFlyout()
  emit('selectTool', tool)
}

function selectColor(color: string) {
  emit('selectColor', color)
}

function updateWidth(width: number) {
  emit('updateLineWidth', width)
}

function updateTextOutline(patch: Partial<TextOutlineStyle>) {
  emit('updateTextOutline', normalizeTextOutline({ ...props.textOutline, ...patch }))
}

function updateCustomTextOutlineColor(color: string) {
  updateTextOutline({ enabled: true, colorMode: 'fixed', color })
}

function onDrawingModeClick() {
  if (props.whiteboardMode || !props.penetrationMode) return
  emit('togglePenetration')
}

function onPenetrationModeClick() {
  if (props.whiteboardMode || props.penetrationMode) return
  emit('togglePenetration')
}

// ---------------------------------------------------------------------------
// 属性浮层（颜色 / 线宽 / 文字描边）：常驻只显示当前值，点开向左弹出
// ---------------------------------------------------------------------------
type FlyoutKind = 'color' | 'width' | 'outline' | null
const FLYOUT_WIDTH = 214
const FLYOUT_MAX_H = 240
const activeFlyout = ref<FlyoutKind>(null)
const flyoutTop = ref(0)

/** 浮层位置：向左弹出并与触发 pill 对齐，clamp 在视口内（script 内计算，模板不直接访问 window）。 */
const flyoutStyle = computed(() => ({
  width: FLYOUT_WIDTH + 'px',
  left: Math.max(8, panelLeft.value - FLYOUT_WIDTH - 8) + 'px',
  top: Math.max(8, Math.min(panelTop.value + flyoutTop.value, window.innerHeight - FLYOUT_MAX_H)) + 'px',
}))

function closeFlyout() {
  activeFlyout.value = null
}

/** 打开浮层：记录触发 pill 相对面板的纵向位置，供浮层对齐。 */
function openFlyout(kind: Exclude<FlyoutKind, null>, e: MouseEvent) {
  if (activeFlyout.value === kind) {
    closeFlyout()
    return
  }
  const pill = e.currentTarget as HTMLElement | null
  flyoutTop.value = pill ? pill.offsetTop : 0
  activeFlyout.value = kind
  emitPanelHover(true)
  nextTick(() => {
    syncPanelHover()
  })
}

function onDocPointerDown(e: PointerEvent) {
  if (!activeFlyout.value) return
  const target = e.target as HTMLElement | null
  if (target?.closest('.tb-flyout, .tb-pill')) return
  closeFlyout()
}

// ---------------------------------------------------------------------------
// 定位 / 拖动
// ---------------------------------------------------------------------------
const panelRef = ref<HTMLDivElement | null>(null)
const panelLeft = ref(0)
const panelTop = ref(0)
const positioned = ref(false)
const isDragging = ref(false)
const dragOffset = ref({ x: 0, y: 0 })

function panelSize(): { w: number; h: number } {
  return {
    w: panelRef.value?.offsetWidth || PANEL_WIDTH,
    h: panelRef.value?.offsetHeight || 420,
  }
}

/** Clamp the panel fully inside the overlay viewport (page CSS px). */
function clampPosition(left: number, top: number, panelH: number, panelW = PANEL_WIDTH) {
  return {
    left: Math.max(EDGE_MARGIN, Math.min(left, window.innerWidth - panelW - EDGE_MARGIN)),
    top: Math.max(EDGE_MARGIN, Math.min(top, window.innerHeight - panelH - EDGE_MARGIN)),
  }
}

let lastPanelHoverEmitted: boolean | null = null

/** Avoid redundant hover events that flicker the overlay pen cursor. */
function emitPanelHover(hovering: boolean) {
  if (lastPanelHoverEmitted === hovering) return
  lastPanelHoverEmitted = hovering
  emit('panelHover', hovering)
}

/** In-page fallback: seed hover from the latest pointer position. */
function syncPanelHover() {
  if (!panelRef.value || !positioned.value) {
    emitPanelHover(false)
    return
  }
  const r = panelRef.value.getBoundingClientRect()
  const inside =
    props.pointerX >= r.left && props.pointerX <= r.right && props.pointerY >= r.top && props.pointerY <= r.bottom
  emitPanelHover(inside || activeFlyout.value !== null)
}

// 指针坐标驱动的 hover 探测按帧节流（绘制中的 pointermove 不必每次读布局）。
let panelHoverRafId: number | null = null

function scheduleSyncPanelHover() {
  if (panelHoverRafId !== null) return
  panelHoverRafId = requestAnimationFrame(() => {
    panelHoverRafId = null
    syncPanelHover()
  })
}

function initPosition() {
  nextTick(() => {
    const { w, h } = panelSize()
    let left: number
    let top: number
    if (props.pinned) {
      const saved = loadToolbarPosition()
      if (saved) {
        left = saved.left
        top = saved.top
      } else {
        // 竖条默认停靠屏幕右侧、垂直居中。
        left = window.innerWidth - w - EDGE_MARGIN
        top = (window.innerHeight - h) / 2
      }
    } else {
      left = props.anchorX - w / 2
      top = props.anchorY - h / 2
    }
    const clamped = clampPosition(left, top, h, w)
    panelLeft.value = clamped.left
    panelTop.value = clamped.top
    positioned.value = true
    syncPanelHover()
  })
}

let cachedPanelH = 420
let cachedPanelW = PANEL_WIDTH
let lastDragX = 0
let lastDragY = 0
let dragRafId: number | null = null
let dragPointerId: number | null = null
let captureTarget: HTMLElement | null = null

function scheduleDragUpdate() {
  if (dragRafId !== null) return
  dragRafId = requestAnimationFrame(() => {
    dragRafId = null
    if (!isDragging.value) return
    panelLeft.value = Math.max(
      EDGE_MARGIN,
      Math.min(lastDragX - dragOffset.value.x, window.innerWidth - cachedPanelW - EDGE_MARGIN),
    )
    panelTop.value = Math.max(
      EDGE_MARGIN,
      Math.min(lastDragY - dragOffset.value.y, window.innerHeight - cachedPanelH - EDGE_MARGIN),
    )
  })
}

function startDrag(e: PointerEvent) {
  if (e.button !== 0) return
  isDragging.value = true
  closeFlyout()
  emitPanelHover(true)
  emit('panelDrag', true)
  dragPointerId = e.pointerId
  captureTarget = e.currentTarget as HTMLElement
  captureTarget.setPointerCapture(e.pointerId)
  e.preventDefault()
  lastDragX = e.clientX
  lastDragY = e.clientY
  const size = panelSize()
  cachedPanelH = size.h
  cachedPanelW = size.w
  dragOffset.value = {
    x: e.clientX - panelLeft.value,
    y: e.clientY - panelTop.value,
  }
}

function onPointerMove(e: PointerEvent) {
  if (!isDragging.value) return
  if (dragPointerId !== null && e.pointerId !== dragPointerId) return
  lastDragX = e.clientX
  lastDragY = e.clientY
  scheduleDragUpdate()
}

function releaseDragCapture() {
  if (captureTarget && dragPointerId !== null) {
    try {
      captureTarget.releasePointerCapture(dragPointerId)
    } catch {
      // pointer already released
    }
  }
  captureTarget = null
  dragPointerId = null
}

function stopDrag(e?: PointerEvent) {
  if (!isDragging.value) return
  if (e && dragPointerId !== null && e.pointerId !== dragPointerId) return
  isDragging.value = false
  if (dragRafId !== null) {
    cancelAnimationFrame(dragRafId)
    dragRafId = null
  }
  releaseDragCapture()
  emit('panelDrag', false)
  if (props.pinned) {
    saveToolbarPosition(panelLeft.value, panelTop.value)
  }
  syncPanelHover()
}

function onPanelPointerLeave() {
  if (isDragging.value) return
  if (activeFlyout.value) return
  emitPanelHover(false)
}

function stopDragOnBlur() {
  stopDrag()
}

defineExpose({ syncPanelHover })

watch(
  () => props.pinned,
  () => {
    closeFlyout()
    positioned.value = false
    initPosition()
  },
)

// Space 呼出弹出层：anchor 更新（= 指针位置变化）时重新定位；拖拽中不抢位置。
watch(
  () => [props.anchorX, props.anchorY] as const,
  () => {
    if (props.pinned || isDragging.value) return
    initPosition()
  },
)

watch(
  () => [props.pointerX, props.pointerY] as const,
  () => {
    scheduleSyncPanelHover()
  },
)

// 切到非文字工具时收起描边浮层。
watch(
  () => props.currentTool,
  (tool) => {
    if (tool !== 'text' && activeFlyout.value === 'outline') closeFlyout()
  },
)

onMounted(() => {
  initPosition()
  window.addEventListener('pointermove', onPointerMove)
  window.addEventListener('pointerup', stopDrag)
  window.addEventListener('pointercancel', stopDrag)
  window.addEventListener('blur', stopDragOnBlur)
  document.addEventListener('pointerdown', onDocPointerDown)
})

onUnmounted(() => {
  emitPanelHover(false)
  if (panelHoverRafId !== null) {
    cancelAnimationFrame(panelHoverRafId)
    panelHoverRafId = null
  }
  window.removeEventListener('pointermove', onPointerMove)
  window.removeEventListener('pointerup', stopDrag)
  window.removeEventListener('pointercancel', stopDrag)
  window.removeEventListener('blur', stopDragOnBlur)
  document.removeEventListener('pointerdown', onDocPointerDown)
  stopDrag()
  if (dragRafId !== null) {
    cancelAnimationFrame(dragRafId)
    dragRafId = null
  }
})
</script>

<template>
  <!-- 全屏穿透包装层：面板与浮层可交互，其余区域事件直达下层画布。 -->
  <div class="absolute top-0 left-0 w-screen h-screen pointer-events-none z-100001">
    <div
      ref="panelRef"
      class="absolute left-0 top-0 pointer-events-auto overlay-panel-surface overlay-panel tb-panel"
      :style="{
        width: PANEL_WIDTH + 'px',
        transform: `translate3d(${panelLeft}px,${panelTop}px,0)`,
        willChange: isDragging ? 'transform' : 'auto',
        opacity: positioned ? 1 : 0,
      }"
      @mousedown.stop
      @pointerenter="emitPanelHover(true)"
      @pointerleave="onPanelPointerLeave"
    >
      <!-- 拖拽手柄 -->
      <div class="tb-grip" @pointerdown="startDrag" :title="t('panel.drag')">
        <span></span><span></span><span></span><span></span><span></span><span></span>
      </div>

      <!-- 模式：绘制 / 穿透 -->
      <div class="tb-group">
        <button
          type="button"
          class="tb-btn"
          :class="!penetrationMode && !whiteboardMode ? 'tb-btn--active' : ''"
          :title="t('toolbar.drawingMode')"
          :aria-label="t('toolbar.drawingMode')"
          :aria-pressed="!penetrationMode && !whiteboardMode"
          :disabled="whiteboardMode"
          @click="onDrawingModeClick"
        >
          <Pen :size="16" />
        </button>
        <button
          type="button"
          class="tb-btn"
          :class="penetrationMode && !whiteboardMode ? 'tb-btn--active' : ''"
          :title="t('toolbar.penetrationMode')"
          :aria-label="t('toolbar.penetrationMode')"
          :aria-pressed="!!penetrationMode"
          :disabled="whiteboardMode"
          @click="onPenetrationModeClick"
        >
          <MousePointer2 :size="16" />
        </button>
      </div>

      <div class="tb-sep"><i></i><i></i><i></i></div>

      <!-- 工具：选择 + 10 绘制工具，单列，带快捷键角标 -->
      <div class="tb-group tb-group--tools">
        <button
          v-for="tool in tools"
          :key="tool.id"
          type="button"
          class="tb-btn tb-btn--tool"
          :class="currentTool === tool.id ? 'tb-btn--active' : ''"
          :title="`${tool.label} (${tool.key})`"
          :aria-label="`${tool.label} (${tool.key})`"
          :aria-pressed="currentTool === tool.id"
          @click="selectTool(tool.id)"
        >
          <component :is="tool.icon" :size="17" />
          <span class="tb-key">{{ tool.key }}</span>
        </button>
      </div>

      <div class="tb-sep"><i></i><i></i><i></i></div>

      <!-- 属性：当前颜色 / 线宽 / 文字描边（仅文字工具） -->
      <div class="tb-group tb-group--props">
        <button
          type="button"
          class="tb-pill tb-pill--color"
          :class="activeFlyout === 'color' ? 'tb-pill--open' : ''"
          :title="t('panel.colors')"
          :aria-label="t('panel.colors')"
          @click="openFlyout('color', $event)"
        >
          <span class="tb-swatch" :style="{ backgroundColor: currentColor }"></span>
        </button>
        <button
          type="button"
          class="tb-pill"
          :class="activeFlyout === 'width' ? 'tb-pill--open' : ''"
          :title="t('panel.strokeWidth')"
          :aria-label="t('panel.strokeWidth')"
          @click="openFlyout('width', $event)"
        >
          <span class="tb-widthbar" :style="{ height: Math.max(2, Math.min(6, lineWidth * 0.85)) + 'px' }"></span>
        </button>
        <button
          v-if="showOutline"
          type="button"
          class="tb-pill tb-pill--outline"
          :class="[activeFlyout === 'outline' ? 'tb-pill--open' : '', textOutline.enabled ? 'tb-pill--enabled' : '']"
          :title="t('panel.textOutline')"
          :aria-label="t('panel.textOutline')"
          @click="openFlyout('outline', $event)"
        >
          <Type :size="15" />
        </button>
      </div>

      <div class="tb-sep"><i></i><i></i><i></i></div>

      <!-- 操作：撤销 / 重做 / 清空 -->
      <div class="tb-group tb-group--actions">
        <button type="button" class="tb-btn" :disabled="!canUndo" :title="t('toolbar.undo')" :aria-label="t('toolbar.undo')" @click="emit('undo')">
          <Undo2 :size="16" />
        </button>
        <button type="button" class="tb-btn" :disabled="!canRedo" :title="t('toolbar.redo')" :aria-label="t('toolbar.redo')" @click="emit('redo')">
          <Redo2 :size="16" />
        </button>
        <button type="button" class="tb-btn tb-btn--danger" :disabled="!canClear" :title="t('toolbar.clear')" :aria-label="t('toolbar.clear')" @click="emit('clearAll')">
          <Trash2 :size="16" />
        </button>
      </div>
      <!-- 操作：白板 / 复制 / 固定 -->
      <div class="tb-group tb-group--actions">
        <button
          type="button"
          class="tb-btn"
          :class="whiteboardMode ? 'tb-btn--active' : ''"
          :title="whiteboardMode ? t('toolbar.exitWhiteboard') : t('toolbar.whiteboard')"
          :aria-label="whiteboardMode ? t('toolbar.exitWhiteboard') : t('toolbar.whiteboard')"
          @click="emit('toggleWhiteboard')"
        >
          <Layout :size="16" />
        </button>
        <button type="button" class="tb-btn" :title="t('toolbar.copy')" :aria-label="t('toolbar.copy')" @click="emit('copy')">
          <Copy :size="16" />
        </button>
        <button
          type="button"
          class="tb-btn"
          :class="pinned ? 'tb-btn--active' : ''"
          :title="pinned ? t('toolbar.unpin') : t('toolbar.pin')"
          :aria-label="pinned ? t('toolbar.unpin') : t('toolbar.pin')"
          :aria-pressed="pinned"
          @click="emit('togglePin')"
        >
          <Pin :size="16" />
        </button>
      </div>

      <div class="tb-sep"><i></i><i></i><i></i></div>

      <!-- 退出：危险色 -->
      <div class="tb-group">
        <button type="button" class="tb-btn tb-btn--danger tb-btn--exit" :title="t('toolbar.exit')" :aria-label="t('toolbar.exit')" @click="emit('exitDrawing')">
          <X :size="17" />
        </button>
      </div>
    </div>

    <!-- 属性浮层：向左弹出，与触发 pill 对齐 -->
    <div
      v-if="activeFlyout"
      class="absolute pointer-events-auto tb-flyout"
      :style="flyoutStyle"
      @pointerenter="emitPanelHover(true)"
      @pointerleave="emitPanelHover(false)"
      @mousedown.stop
    >
      <!-- 颜色 -->
      <template v-if="activeFlyout === 'color'">
        <p class="tb-fly-title">{{ t('panel.colors') }}</p>
        <div class="tb-swatches">
          <button
            v-for="color in allColors"
            :key="color"
            type="button"
            class="tb-swatch-btn"
            :class="currentColor === color ? 'tb-swatch-btn--sel' : ''"
            :style="{ backgroundColor: color }"
            :title="t(`colors.${color}`)"
            @click="selectColor(color)"
          >
            <span v-if="currentColor === color" class="tb-check" :class="needsWhiteCheck(color) ? 'tb-check--light' : ''">✓</span>
          </button>
        </div>
        <label class="tb-custom" :title="t('panel.customColor')">
          <input type="color" :value="currentColor" @input="selectColor(($event.target as HTMLInputElement).value)" />
          <span class="tb-swatch tb-swatch--picker"></span>
          <span>{{ t('panel.customColor') }}</span>
        </label>
      </template>

      <!-- 线宽 -->
      <template v-else-if="activeFlyout === 'width'">
        <p class="tb-fly-title">{{ t('panel.strokeWidth') }}</p>
        <div class="tb-widths">
          <button
            v-for="w in widths"
            :key="w.value"
            type="button"
            class="tb-width-btn"
            :class="lineWidth === w.value ? 'tb-width-btn--sel' : ''"
            :title="w.label"
            @click="updateWidth(w.value)"
          >
            <span class="tb-width-line" :style="{ height: Math.max(2, Math.min(7, w.value * 0.9)) + 'px' }"></span>
          </button>
        </div>
      </template>

      <!-- 文字描边 -->
      <template v-else-if="activeFlyout === 'outline'">
        <div class="tb-fly-head">
          <span class="tb-fly-title">{{ t('panel.textOutline') }}</span>
          <button
            type="button"
            class="tb-toggle"
            :class="textOutline.enabled ? 'tb-toggle--on' : ''"
            :aria-pressed="textOutline.enabled"
            @click="updateTextOutline({ enabled: !textOutline.enabled })"
          >
            {{ textOutline.enabled ? t('panel.textOutlineOn') : t('panel.textOutlineOff') }}
          </button>
        </div>
        <div class="tb-outline-modes">
          <button
            type="button"
            class="tb-segment"
            :class="textOutline.enabled && textOutline.colorMode === 'auto' ? 'tb-segment--active' : ''"
            @click="updateTextOutline({ enabled: true, colorMode: 'auto' })"
          >
            {{ t('panel.textOutlineAuto') }}
          </button>
          <label
            class="tb-segment tb-segment--label"
            :class="textOutline.enabled && textOutline.colorMode === 'fixed' ? 'tb-segment--active' : ''"
            :title="t('panel.textOutlineCustom')"
          >
            <input type="color" :value="customOutlineColor" @input="updateCustomTextOutlineColor(($event.target as HTMLInputElement).value)" />
            <span class="tb-swatch tb-swatch--compact" :style="{ backgroundColor: customOutlineColor }"></span>
            {{ t('panel.textOutlineCustom') }}
          </label>
        </div>
        <div class="tb-widths tb-widths--outline">
          <button
            v-for="w in outlineWidths"
            :key="w.value"
            type="button"
            class="tb-width-btn"
            :class="textOutline.enabled && textOutline.width === w.value ? 'tb-width-btn--sel' : ''"
            :title="w.label"
            @click="updateTextOutline({ enabled: true, width: w.value })"
          >
            <span
              class="tb-width-line"
              :style="{
                height: Math.max(2, Math.min(7, w.value * 0.9)) + 'px',
                backgroundColor: textOutline.enabled ? outlinePreviewColor : undefined,
              }"
            ></span>
          </button>
        </div>
      </template>
    </div>
  </div>
</template>

<style scoped>
/* 竖条外壳 */
.tb-panel {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 3px;
  padding: 6px 4px 7px;
  border-radius: 18px;
  max-height: calc(100vh - 24px);
  overflow-y: auto;
  overflow-x: hidden;
  scrollbar-width: none;
}
.tb-panel::-webkit-scrollbar {
  display: none;
}

/* 拖拽手柄 */
.tb-grip {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  align-content: center;
  gap: 3px;
  width: 26px;
  height: 12px;
  flex-shrink: 0;
  border-radius: 6px;
  cursor: grab;
}
.tb-grip:active {
  cursor: grabbing;
}
.tb-grip span {
  width: 3px;
  height: 3px;
  border-radius: 50%;
  background: var(--ui-text-faint);
}

/* 分组 */
.tb-group {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 3px;
  flex-shrink: 0;
}
.tb-group--tools {
  flex-direction: column;
  gap: 2px;
}

/* 圆点分隔（替代分割线） */
.tb-sep {
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: center;
  gap: 3px;
  height: 10px;
  width: 100%;
  flex-shrink: 0;
}
.tb-sep i {
  width: 3px;
  height: 3px;
  border-radius: 50%;
  background: var(--ui-text-faint);
}

/* 图标按钮 */
.tb-btn {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  width: 34px;
  height: 32px;
  border: 1px solid transparent;
  border-radius: 9px;
  cursor: pointer;
  color: var(--ui-tool-text);
  background: var(--ui-control-bg-soft);
  transition:
    background 0.12s,
    color 0.12s,
    border-color 0.12s;
}
.tb-btn:hover:not(:disabled) {
  background: var(--ui-control-bg-hover);
  color: var(--ui-tool-text-hover);
}
.tb-btn:disabled {
  opacity: 0.3;
  cursor: default;
}
.tb-btn--active {
  background: var(--ui-accent-bg-active);
  color: var(--ui-tool-text-active);
  border-color: var(--ui-accent-border);
}
.tb-btn--active:hover:not(:disabled) {
  background: var(--ui-accent-bg-active);
  color: var(--ui-tool-text-active);
}
.tb-btn--tool {
  height: 30px;
}
/* 快捷键角标 */
.tb-key {
  position: absolute;
  right: 2px;
  bottom: 0px;
  font-size: 8px;
  line-height: 1;
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  color: var(--ui-text-overlay-key);
  pointer-events: none;
}
.tb-btn--active .tb-key {
  color: var(--ui-text-overlay-key-active);
}
/* 危险操作：清空 / 退出 */
.tb-btn--danger {
  color: var(--ui-msg-error-text);
}
.tb-btn--danger:hover:not(:disabled) {
  background: var(--ui-msg-error-bg);
  color: var(--ui-msg-error-text);
}
.tb-btn--exit {
  width: 34px;
  height: 34px;
}

/* 属性 pill */
.tb-group--props {
  flex-direction: column;
  gap: 4px;
}
.tb-pill {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  width: 34px;
  height: 30px;
  padding: 0;
  border: 1px solid var(--ui-control-border);
  border-radius: 9px;
  background: var(--ui-control-bg-soft);
  color: var(--ui-tool-text);
  cursor: pointer;
  transition:
    background 0.12s,
    border-color 0.12s,
    color 0.12s;
}
.tb-pill:hover,
.tb-pill--open {
  background: var(--ui-control-bg-hover);
  border-color: var(--ui-control-border-hover);
}
.tb-pill--enabled {
  color: var(--ui-tool-text-active);
  border-color: var(--ui-accent-border);
}
.tb-swatch {
  display: block;
  width: 17px;
  height: 17px;
  border-radius: 50%;
  box-shadow: 0 0 0 2px var(--ui-swatch-ring);
}
.tb-widthbar {
  display: block;
  width: 18px;
  border-radius: 3px;
  background: var(--ui-width-line);
}

/* 属性浮层 */
.tb-flyout {
  background: var(--ui-bg-elevated);
  border: 1px solid var(--ui-border-panel);
  border-radius: 13px;
  box-shadow: var(--ui-shadow-popover);
  padding: 10px 11px 11px;
  user-select: none;
}
.tb-fly-title {
  margin: 0 0 8px;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.3px;
  color: var(--ui-text-label);
}
.tb-fly-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
}
.tb-fly-head .tb-fly-title {
  margin: 0;
}
.tb-swatches {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 5px;
  margin-bottom: 9px;
}
.tb-swatch-btn {
  position: relative;
  width: 20px;
  height: 20px;
  padding: 0;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  box-shadow: 0 0 0 2px var(--ui-swatch-ring);
}
.tb-swatch-btn--sel {
  box-shadow: 0 0 0 2px var(--ui-swatch-ring-active);
}
.tb-check {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  font-weight: 700;
  color: #000;
  text-shadow: 0 0 2px rgba(255, 255, 255, 0.6);
}
.tb-check--light {
  color: #fff;
  text-shadow: 0 0 2px rgba(0, 0, 0, 0.6);
}
.tb-custom {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 30px;
  padding: 0 9px;
  border: 1px dashed var(--ui-border-strong);
  border-radius: 8px;
  background: var(--ui-bg-subtle);
  font-size: 11px;
  color: var(--ui-text-label);
  cursor: pointer;
}
.tb-custom input,
.tb-segment--label input {
  position: absolute;
  width: 0;
  height: 0;
  opacity: 0;
  pointer-events: none;
}
.tb-swatch--picker {
  width: 16px;
  height: 16px;
  background: conic-gradient(
    from 90deg,
    #ff0000,
    #ff8000,
    #ffff00,
    #80ff00,
    #00ff00,
    #00ff80,
    #00ffff,
    #0080ff,
    #0000ff,
    #8000ff,
    #ff00ff,
    #ff0080,
    #ff0000
  );
  box-shadow: inset 0 0 2px rgba(0, 0, 0, 0.5);
}
.tb-widths {
  display: flex;
  align-items: center;
  gap: 5px;
}
.tb-width-btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  height: 32px;
  border: 1px solid transparent;
  border-radius: 8px;
  background: var(--ui-control-bg-soft);
  cursor: pointer;
  transition:
    background 0.12s,
    border-color 0.12s;
}
.tb-width-btn:hover {
  background: var(--ui-control-bg-hover);
}
.tb-width-btn--sel {
  background: var(--ui-accent-bg-active);
  border-color: var(--ui-accent-border);
}
.tb-width-line {
  display: block;
  width: 60%;
  border-radius: 4px;
  background: var(--ui-width-line);
}
.tb-width-btn--sel .tb-width-line {
  background: var(--ui-width-line-active);
}
.tb-widths--outline {
  margin-top: 8px;
}
.tb-outline-modes {
  display: flex;
  gap: 6px;
}
.tb-toggle {
  padding: 4px 9px;
  border: 1px solid var(--ui-control-border);
  border-radius: 7px;
  background: var(--ui-control-bg-soft);
  font-size: 10.5px;
  line-height: 1;
  color: var(--ui-text-label);
  cursor: pointer;
}
.tb-toggle--on {
  background: var(--ui-accent-bg-active);
  border-color: var(--ui-accent-border);
  color: var(--ui-tool-text-active);
}
.tb-segment {
  flex: 1;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  height: 32px;
  border: 1px solid transparent;
  border-radius: 8px;
  background: var(--ui-control-bg-soft);
  font-size: 10.5px;
  color: var(--ui-text-label);
  cursor: pointer;
}
.tb-segment:hover {
  background: var(--ui-control-bg-hover);
}
.tb-segment--active {
  background: var(--ui-accent-bg-active);
  border-color: var(--ui-accent-border);
  color: var(--ui-tool-text-active);
}
.tb-segment--label {
  cursor: pointer;
}
.tb-swatch--compact {
  width: 12px;
  height: 12px;
  box-shadow: 0 0 0 1px var(--ui-swatch-ring);
}
</style>
