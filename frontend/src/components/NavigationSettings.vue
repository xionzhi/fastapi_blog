<script setup lang="ts">
import { nextTick, onBeforeUnmount, ref } from 'vue'
import { GripVertical, Plus, Trash2 } from 'lucide-vue-next'
import type { Site } from '../types'

type NavigationItem = Site['navigation'][number]

const items = defineModel<NavigationItem[]>({ required: true })
const maxItems = 10
const list = ref<HTMLDivElement>()
const announcement = ref('')
const draggedIndex = ref<number>()
const dropGap = ref<number>()
const itemKeys = new WeakMap<NavigationItem, number>()
let nextKey = 0
let pointer: { id: number; index: number; startY: number; handle: HTMLButtonElement } | undefined
let pointerY = 0
let scrollFrame = 0

function keyFor(item: NavigationItem): number {
  const existing = itemKeys.get(item)
  if (existing !== undefined) return existing
  const key = nextKey++
  itemKeys.set(item, key)
  return key
}

async function insert(index: number): Promise<void> {
  if (items.value.length >= maxItems) return
  const updated = [...items.value]
  updated.splice(index, 0, { label: '', url: '' })
  items.value = updated
  await nextTick()
  list.value?.querySelectorAll<HTMLInputElement>('.navigation-label')[index]?.focus()
}

function remove(index: number): void {
  items.value = items.value.filter((_, position) => position !== index)
}

async function move(from: number, to: number, handle: HTMLButtonElement): Promise<void> {
  const item = items.value[from]
  if (!item || to === from || to < 0 || to >= items.value.length) return

  const restoreFocus = document.activeElement === handle
  const updated = [...items.value]
  updated.splice(from, 1)
  updated.splice(to, 0, item)
  items.value = updated
  announcement.value = `${item.label.trim() || 'Link'} moved to position ${to + 1} of ${updated.length}.`
  if (restoreFocus) {
    await nextTick()
    handle.focus()
  }
}

function startDrag(index: number, event: PointerEvent): void {
  if (pointer || !event.isPrimary || event.button !== 0 || items.value.length < 2) return
  const handle = event.currentTarget as HTMLButtonElement
  pointer = { id: event.pointerId, index, startY: event.clientY, handle }
  list.value?.setPointerCapture(event.pointerId)
}

function updateDropGap(): void {
  if (!list.value || !pointer) return
  const rows = Array.from(list.value.children)
  const next = rows.findIndex((row) => {
    const bounds = row.getBoundingClientRect()
    return pointerY < bounds.top + bounds.height / 2
  })
  const gap = next < 0 ? rows.length : next
  dropGap.value = gap === pointer.index || gap === pointer.index + 1 ? undefined : gap
}

function autoScroll(): void {
  const edge = 56
  const top = Math.max(0, edge - pointerY)
  const bottom = Math.max(0, pointerY - (window.innerHeight - edge))
  if (top || bottom) {
    window.scrollBy(0, Math.max(-14, Math.min(14, (bottom - top) / 4)))
    updateDropGap()
  }
  scrollFrame = requestAnimationFrame(autoScroll)
}

function drag(event: PointerEvent): void {
  if (!pointer || event.pointerId !== pointer.id) return
  pointerY = event.clientY
  if (draggedIndex.value === undefined) {
    if (Math.abs(pointerY - pointer.startY) < 5) return
    draggedIndex.value = pointer.index
    scrollFrame = requestAnimationFrame(autoScroll)
  }
  updateDropGap()
}

function cancelDrag(): void {
  const id = pointer?.id
  pointer = undefined
  draggedIndex.value = undefined
  dropGap.value = undefined
  cancelAnimationFrame(scrollFrame)
  if (id !== undefined && list.value?.hasPointerCapture(id)) list.value.releasePointerCapture(id)
}

function finishDrag(event: PointerEvent): void {
  if (!pointer || event.pointerId !== pointer.id) return
  const { index, handle } = pointer
  const gap = dropGap.value
  cancelDrag()
  if (event.type === 'pointerup' && gap !== undefined)
    void move(index, gap > index ? gap - 1 : gap, handle)
}

function moveWithKey(index: number, offset: -1 | 1, event: KeyboardEvent): void {
  if (!pointer) void move(index, index + offset, event.currentTarget as HTMLButtonElement)
}

onBeforeUnmount(cancelDrag)
</script>

<template>
  <section class="content-panel settings-section">
    <h2>Navigation</h2>
    <div
      ref="list"
      @pointermove="drag"
      @pointerup="finishDrag"
      @pointercancel="finishDrag"
      @lostpointercapture="finishDrag"
      @keydown.esc="cancelDrag"
    >
      <div
        v-for="(item, i) in items"
        :key="keyFor(item)"
        class="navigation-row"
        :class="{
          'is-dragging': draggedIndex === i,
          'drop-before': dropGap === i,
          'drop-after': i === items.length - 1 && dropGap === items.length,
        }"
      >
        <button
          type="button"
          class="icon-button navigation-handle"
          :aria-label="`Reorder navigation item ${i + 1}`"
          aria-keyshortcuts="ArrowUp ArrowDown"
          title="Drag to reorder or use the arrow keys"
          :disabled="items.length < 2"
          @pointerdown="startDrag(i, $event)"
          @keydown.up.prevent="moveWithKey(i, -1, $event)"
          @keydown.down.prevent="moveWithKey(i, 1, $event)"
        >
          <GripVertical :size="18" />
        </button>
        <input
          v-model="item.label"
          class="navigation-label"
          placeholder="Name"
          :aria-label="`Navigation ${i + 1} label`"
          required
        />
        <input
          v-model="item.url"
          class="navigation-url"
          placeholder="URL"
          :aria-label="`Navigation ${i + 1} URL`"
          required
        />
        <div class="navigation-actions">
          <button
            type="button"
            class="icon-button"
            :aria-label="`Insert link above navigation item ${i + 1}`"
            title="Insert link above"
            :disabled="items.length >= maxItems"
            @click="insert(i)"
          >
            <Plus :size="16" />
          </button>
          <button
            type="button"
            class="icon-button danger-hover"
            :aria-label="`Remove navigation item ${i + 1}`"
            title="Remove link"
            @click="remove(i)"
          >
            <Trash2 :size="16" />
          </button>
        </div>
      </div>
    </div>
    <button
      v-if="items.length < maxItems"
      type="button"
      class="text-button"
      @click="insert(items.length)"
    >
      <Plus :size="16" />
      Add navigation item
    </button>
    <span
      class="navigation-announcement"
      role="status"
    >
      {{ announcement }}
    </span>
  </section>
</template>

<style scoped>
.navigation-row {
  position: relative;
  display: grid;
  grid-template-columns: 34px minmax(0, 1fr) minmax(0, 2fr) auto;
  grid-template-areas: 'handle label url actions';
  align-items: center;
  gap: 8px;
  margin-bottom: 14px;
}
.navigation-handle {
  grid-area: handle;
  color: var(--muted);
  cursor: grab;
  touch-action: none;
  user-select: none;
}
.navigation-row.is-dragging {
  opacity: 0.5;
}
.navigation-row.is-dragging .navigation-handle {
  cursor: grabbing;
}
.navigation-row.drop-before::before,
.navigation-row.drop-after::after {
  content: '';
  position: absolute;
  inset-inline: 0;
  height: 2px;
  border-radius: 2px;
  background: var(--green);
  pointer-events: none;
}
.navigation-row.drop-before::before {
  top: -8px;
}
.navigation-row.drop-after::after {
  bottom: -8px;
}
.navigation-label {
  grid-area: label;
}
.navigation-url {
  grid-area: url;
}
.navigation-actions {
  grid-area: actions;
  display: flex;
  gap: 2px;
}
.navigation-row .icon-button {
  width: 34px;
  min-height: 36px;
  padding: 0;
}
.navigation-row .icon-button:disabled {
  background: transparent;
}
.navigation-announcement {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}
@media (max-width: 600px) {
  .navigation-row {
    grid-template-columns: 34px minmax(0, 1fr) auto;
    grid-template-areas:
      'handle label actions'
      '. url url';
    gap: 6px 8px;
  }
}
</style>
