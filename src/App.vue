<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const sectionEl = ref(null)
const imgEl = ref(null)

const imgScale = ref(1)
const imgTranslateY = ref(0)
const cardScaleY = ref(0)
const cardVisible = ref(false)

// justér frit
const MAX_SCALE = 3
const SHIFT_FACTOR = 0.3
const CARD_MAX_H = 1100
const SMOOTHNESS = 0.14
const SHOW_AT = 0.03 // hvornår boksen begynder at være synlig (0..1)

let baseH = 0,
  start = 0,
  end = 0
let tickId,
  tTarget = 0,
  t = 0,
  last = 0

const clamp = (n, min, max) => Math.min(Math.max(n, min), max)
const easeOutCubic = (x) => 1 - Math.pow(1 - x, 3)

function measureBase() {
  if (!imgEl.value) return
  baseH = imgEl.value.clientHeight || 0
}

function recalc() {
  const el = sectionEl.value
  if (!el) return
  const vh = window.innerHeight
  start = el.offsetTop
  end = start + el.offsetHeight - vh
  measureBase()
  onScroll()
}

function onScroll() {
  const y = window.scrollY
  const denom = Math.max(end - start, 1)
  tTarget = clamp((y - start) / denom, 0, 1)
}

function tick(now = performance.now()) {
  const dt = Math.min((now - last) / 1000, 0.1)
  last = now

  const alpha = 1 - Math.pow(1 - SMOOTHNESS, dt * 60)
  t += (tTarget - t) * alpha

  // sten
  const te = easeOutCubic(t)
  const s = 1 + (MAX_SCALE - 1) * te
  const extraH = baseH * (s - 1)
  imgScale.value = Math.round(s * 1000) / 1000
  imgTranslateY.value = Math.round(-(extraH * SHIFT_FACTOR))

  // boks: skjul helt indtil SHOW_AT, derefter skalér 0..1
  const raw = clamp((t - 0.45) / 0.4, 0, 1)
  const unorm = raw <= SHOW_AT ? 0 : (raw - SHOW_AT) / (1 - SHOW_AT)
  cardVisible.value = raw > SHOW_AT
  cardScaleY.value = Math.round(easeOutCubic(unorm) * 1000) / 1000

  tickId = requestAnimationFrame(tick)
}

onMounted(() => {
  const init = () => {
    measureBase()
    recalc()
    last = performance.now()
    tick()
  }
  if (imgEl.value?.complete) init()
  else imgEl.value?.addEventListener('load', init, { once: true })
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', recalc)
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', recalc)
  if (tickId) cancelAnimationFrame(tickId)
})
</script>

<template>
  <h1 class="text-beige font-brand text-4xl text-center mt-60">Sensory Artefact</h1>
  <p class="text-beige font-plex text-center text-xs px-10">
    Signals surround us. Sensory Artefact stands as a relic that decodes the moment. With five
    senses it listens to the world and gives feeling a form you can hold.
  </p>

  <section ref="sectionEl" class="h-[260vh]">
    <div class="sticky top-1/3 h-[60vh]">
      <div class="relative w-2/3 mx-auto h-full">
        <img
          ref="imgEl"
          class="block w-full origin-top"
          src="/rock.webp"
          alt="Stone"
          :style="{
            transform: `translate3d(0, ${imgTranslateY}px, 0) scale(${imgScale})`,
            willChange: 'transform',
            backfaceVisibility: 'hidden',
          }"
        />

        <div
          class="absolute left-1/2 top-[10%] z-10 w-[24rem] pointer-events-none shadow origin-top"
          :style="{
            height: `${CARD_MAX_H}px`,
            transform: `translateX(-50%) scaleY(${cardScaleY}) translateZ(0)`,
            willChange: 'transform',
            overflow: 'hidden',
            backgroundColor: cardScaleY ? 'white' : 'transparent',
          }"
        >
          <p class="text-center mt-8">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4">
            A <em>relic</em> with five senses feels the world and decodes what it feels. It is a
            witness that externalizes inner noise, turns passing moments into tangible traces, and
            asks what it means to feel for a nonhuman thing and for us.
          </h1>
          <p class="text-center mt-8">-----------------------------------------</p>

          <h1 class="font-plex text-center text-dark mt-8 px-4">
            What does constant input do to us when we never translate it into meaning?
          </h1>
          <p class="text-center mt-8">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4">
            Perception without reflection becomes anxiety and forgetting.
          </h1>
          <p class="text-center mt-8">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4">
            A relic with five senses maps light sound touch motion and temperature to simple
            emotional states and decodes them into traces.
          </h1>
          <p class="text-center mt-8">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4">
            You approach. The relic notices. A decoded trace appears. You hold a trace of your
            impact.
          </h1>
          <p class="text-center mt-8">-----------------------------------------</p>

          <p class="text-dark font-plex text-center text-xs mt-10">
            Sine Munch: munchsine@gmail.com <br />
            Sebastian Worrell: sebastianworrell@gmail.com <br />
            Anna Ellegaard: annaeskytte@gmail.com
          </p>
        </div>
      </div>
    </div>
  </section>

  <div class="h-[100vh]"></div>
</template>

<style scoped></style>
