<script setup>
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'

const sectionEl = ref(null)
const imgEl = ref(null)
const cardEl = ref(null) // ← ref til den hvide boks
const spacerH = ref(0) // ← dynamisk afstand under den sticky del

const imgScale = ref(1)
const imgTranslateY = ref(0)
const cardScaleY = ref(0)
const cardVisible = ref(false)

// justér frit
const MAX_SCALE = 3
const SHIFT_FACTOR = 0.3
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

// mål kortets højde og sæt spacer, så siden kan scrolle hele vejen
function updateSpacer() {
  const card = cardEl.value
  const sec = sectionEl.value
  if (!card || !sec) return
  const vh = window.innerHeight
  const stickyVisibleH = vh * 0.6 // fordi din sticky container er h-[60vh]
  // hvor meget af kortet der stikker ud over den synlige sticky højde
  const needed = Math.max(card.scrollHeight - stickyVisibleH, 0)
  spacerH.value = needed
}

function recalc() {
  const el = sectionEl.value
  if (!el) return
  const vh = window.innerHeight
  start = el.offsetTop
  end = start + el.offsetHeight - vh
  measureBase()
  onScroll()
  updateSpacer()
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

onMounted(async () => {
  const init = async () => {
    measureBase()
    await nextTick()
    updateSpacer()
    recalc()
    last = performance.now()
    tick()
  }
  if (imgEl.value?.complete) init()
  else imgEl.value?.addEventListener('load', init, { once: true })
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', () => {
    recalc()
    updateSpacer()
  })
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', () => {
    recalc()
    updateSpacer()
  })
  if (tickId) cancelAnimationFrame(tickId)
})
</script>

<template>
  <h1 class="text-beige font-brand text-4xl text-center mt-60">Sensory Artefact</h1>
  <p class="text-beige font-plex text-center text-xs px-10">
    A relic that senses its surroundings and translates what it feels.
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

        <!-- den hvide boks: ingen height eller maxHeight, den følger indholdet -->
        <div
          ref="cardEl"
          class="absolute left-1/2 top-[10%] z-10 w-[24rem] shadow origin-top"
          :style="{
            transform: `translateX(-50%) scaleY(${cardScaleY}) translateZ(0)`,
            willChange: 'transform',
            backgroundColor: cardScaleY ? 'white' : 'transparent',
            opacity: cardVisible ? 1 : 0,
          }"
        >
          <p class="text-center mt-8">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4">
            It listens to light, sound, humidity, air quality, and temperature. <br /><br />
            turning data into small printed traces.
          </h1>
          <p class="text-center mt-8">-----------------------------------------</p>

          <h1 class="font-plex text-center text-dark mt-8 px-4">
            It asks what it means to feel for a nonhuman thing, and how we understand emotion when
            it is expressed by a machine.
          </h1>
          <p class="text-center mt-8">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4">
            The artefact externalizes sensory input that we often ignore subtle changes in the room,
            quiet movements of air, the invisible layers of the environment we inhabit. <br /><br />
            By giving these sensations a physical form, the work reflects on our relationship to
            technology, our constant flow of input, and the human need to find meaning in what we
            sense.
          </h1>
          <p class="text-center mt-8">-----------------------------------------</p>
          <p class="text-center">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4 font-bold">
            Process · Materials · Intent
          </h1>
          <p class="text-center mt-8">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4 font-bold">Body</h1>
          <h1 class="font-plex text-center text-dark px-4">
            Foam, carved by hand and coated with megafiller to form a rock like surface.
          </h1>
          <p class="text-center mt-8">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4 font-bold">Podium</h1>
          <h1 class="font-plex text-center text-dark px-4">
            Wood construction. <br />
            Purpose: to hold and present the artefact.
          </h1>
          <p class="text-center mt-8">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4 font-bold">Electronics</h1>
          <h1 class="font-plex text-center text-dark px-4">
 Arduino microcontroller. <br> Sensors read light, sound, humidity, air quality, and temperature.          </h1>
          <p class="text-center mt-8">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4 font-bold">Mapping</h1>
          <h1 class="font-plex text-center text-dark px-4">
 Sensor data is simplified into readable “states” that reflect the local environment. </h1>
          <p class="text-center mt-8">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4 font-bold">Output</h1>
          <h1 class="font-plex text-center text-dark px-4">
A thermal printer produces small paper traces of the current state <br> a physical record you can take with you. </h1>
          <p class="text-center mt-8">-----------------------------------------</p>
          <h1 class="font-plex text-center text-dark mt-8 px-4 font-bold">Intent</h1>
          <h1 class="font-plex text-center text-dark px-4">
 To turn ambient sensory input into tangible feedback, making perception visible and shareable.</h1>
          <p class="text-center mt-8">-----------------------------------------</p>

          <p class="text-dark font-plex text-center text-xs mt-10 mb-10">
            Sine Munch: munchsine@gmail.com <br />
            Sebastian Worrell: sebastianworrell@gmail.com <br />
            Anna Ellegaard: annaeskytte@gmail.com
          </p>
        </div>
      </div>
    </div>

    <!-- usynlig spacer som gør siden lang nok til at scrolle forbi hele kortet -->
    <div :style="{ height: spacerH + 'px' }"></div>
  </section>

  <div class="h-[1000vh]"></div>
</template>

<style scoped></style>
