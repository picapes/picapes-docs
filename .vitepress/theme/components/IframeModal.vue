<script setup>
import { ref, watch, onBeforeUnmount } from 'vue'

const props = defineProps({
  url: { type: String, required: true },
  title: { type: String, default: '' },
  buttonLabel: { type: String, default: 'Open' },
  showNewTab: { type: Boolean, default: true },
  newTabLabel: { type: String, default: 'Open in new tab' },
  allow: { type: String, default: 'clipboard-write; fullscreen' },
  sandbox: { type: String, default: undefined },
  closeOnBackdrop: { type: Boolean, default: true },
})
const emit = defineEmits(['open', 'close'])
const model = defineModel('open', { type: Boolean, default: false })

const dialogEl = ref(null)
const frameSrc = ref('')
const loaded = ref(false)

const unlockScroll = () => { document.documentElement.style.overflow = '' }

function open() {
  const dlg = dialogEl.value
  if (!dlg || dlg.open) return
  frameSrc.value ||= props.url
  dlg.showModal()
  document.documentElement.style.overflow = 'hidden'
  model.value = true
  emit('open')
}

const close = () => dialogEl.value?.close()

function onClose() {
  unlockScroll()
  model.value = false
  emit('close')
}

function onDialogClick(e) {
  if (props.closeOnBackdrop && e.target === dialogEl.value) close()
}

watch(model, (isOpen) => {
  if (isOpen) open()
  else if (dialogEl.value?.open) close()
})

watch(() => props.url, () => {
  frameSrc.value = ''
  loaded.value = false
})

onBeforeUnmount(unlockScroll)
defineExpose({ open, close })
</script>

<template>
  <slot :open="open">
    <button type="button" class="im-open" aria-haspopup="dialog" @click="open">{{ buttonLabel }}</button>
  </slot>

  <dialog ref="dialogEl" class="im-modal" :aria-label="title || buttonLabel" @close="onClose" @click="onDialogClick">
    <header class="im-bar">
      <span class="im-title">{{ title }}</span>
      <a v-if="showNewTab" class="im-ext" :href="url" target="_blank" rel="noopener">{{ newTabLabel }}</a>
      <button type="button" class="im-close" aria-label="Close" @click="close">×</button>
    </header>
    <div class="im-body">
      <div v-if="!loaded" class="im-spinner" role="status" aria-label="Loading" />
      <iframe v-if="frameSrc" :src="frameSrc" :title="title || buttonLabel" :allow="allow" :sandbox="sandbox" :class="{ loaded }" @load="loaded = true" />
    </div>
  </dialog>
</template>

<style scoped>
.im-open{background:#e53945;color:#fff;border:0;padding:8px 14px;border-radius:6px;font:600 15px/1.2 system-ui,sans-serif;cursor:pointer;transition:filter .15s,transform .15s}
.im-open:hover{filter:brightness(1.1)}
.im-open:active{transform:scale(.97)}
.im-open:focus-visible,.im-close:focus-visible,.im-ext:focus-visible{outline:2px solid #fff;outline-offset:2px}

.im-modal{width:min(1280px,calc(100vw - 40px));height:calc(100dvh - 40px);max-width:none;max-height:none;margin:auto;padding:0;border:0;border-radius:12px;background:#1e1e2e;color:#fff;overflow:hidden;box-shadow:0 24px 80px #000a;font-family:system-ui,sans-serif}
.im-modal[open]{display:flex;flex-direction:column;animation:im-in .2s ease-out}
.im-modal::backdrop{background:#000b;backdrop-filter:blur(3px);animation:im-fade .2s ease-out}

.im-bar{display:flex;align-items:center;gap:12px;padding:8px 8px 8px 16px;background:#181825;border-bottom:1px solid #ffffff14;flex:none}
.im-title{font-weight:600;font-size:14px;margin-right:auto}
.im-ext{color:#b9b9d0;font-size:13px;text-decoration:none}
.im-ext:hover{color:#fff;text-decoration:underline}
.im-close{background:transparent;color:#fff;border:0;width:32px;height:32px;border-radius:6px;font-size:22px;line-height:1;cursor:pointer}

.im-body{position:relative;flex:1;min-height:0}
.im-body iframe{width:100%;height:100%;border:0;background:transparent;opacity:0;transition:opacity .25s}
.im-body iframe.loaded{opacity:1}
.im-spinner{position:absolute;top:50%;left:50%;width:32px;height:32px;margin:-16px 0 0 -16px;border:3px solid #ffffff2a;border-top-color:#e53945;border-radius:50%;animation:im-spin .8s linear infinite}

@keyframes im-in{from{opacity:0;transform:translateY(12px) scale(.98)}to{opacity:1;transform:none}}
@keyframes im-fade{from{opacity:0}to{opacity:1}}
@keyframes im-spin{to{transform:rotate(360deg)}}

@media (max-width:600px){
  .im-modal{width:100vw;height:100dvh;border-radius:0}
  .im-ext{display:none}
}
@media (prefers-reduced-motion:reduce){
  .im-modal[open],.im-modal::backdrop,.im-spinner{animation-duration:.01ms}
}
</style>
