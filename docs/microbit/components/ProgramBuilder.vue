<template>
  <div
    class="program-builder"
    ref="builder"
  >

    <!-- hidden metadata -->

    <div
      ref="stepSource"
      class="hidden-source"
    >
      <slot name="steps" />
    </div>

    <div class="header">

      <div class="header-left">

        <span class="building-label">
          Building:
        </span>

        <div class="title-display">
          {{ displayedTitle }}
        </div>

      </div>

      <div class="header-right">
        <div
          :key="pulseCounter"
          class="run-light"
          :class="lightColor"
          aria-hidden="true"
        />

        <div class="brand">
          ProgramBuilder
        </div>

      </div>

    </div>

    <div class="controls">

      <button
        @click="prev"
        :disabled="currentStep === 0"
      >
        ◀ Prev
      </button>

      <button
        v-if="!playing"
        @click="play"
        :disabled="
          currentStep >= playableSteps &&
          mode === 'tasks'
      "
      >
        ▶ Play
      </button>

      <button
        v-else
        @click="pause"
      >
        ⏸ Pause
      </button>

      <button
        @click="next"
        :disabled="
          currentStep >= playableSteps &&
          mode === 'tasks'
        "
      >
        Next ▶
      </button>

      <button
        @click="reset"
      >
        ↺ Reset
      </button>

    </div>


    <div class="status">

      <div class="status-info">

        <template v-if="currentStep === 0">
          <div class="status-label">
            SYSTEM READY
          </div>

          <div class="status-text">
            Awaiting build command
          </div>
        </template>

        <template v-else>
          <div class="status-label">
            TASK
            {{ String(currentStep).padStart(2, '0') }}
            /
            {{ String(playableSteps).padStart(2, '0') }}
          </div>

          <div class="status-text">
            {{ descriptions[currentStep - 1] }}
          </div>
        </template>

      </div>

      <div class="status-actions">

        <button
          v-if="currentStep > 0 && details[currentStep - 1]"
          type="button"
          class="more-button"
          :aria-expanded="showDetails"
          @click="showDetails = !showDetails"
        >
          {{ showDetails ? 'Less ▲' : 'More ▼' }}
        </button>

      </div>

    </div>


    <div
      v-if="showDetails && currentStep > 0"
      class="annotation-panel"
      role="note"
    >
      <div class="annotation-heading">
        About this operation
      </div>

      <p>
        {{ details[currentStep - 1] }}
      </p>
    </div>
    
    <div
      class="machine-viewport"
      :style="{
        height: `${viewportHeight}px`
      }"
    >
      <!-- TASK LIST -->

      <div
        v-show="mode === 'tasks'"
        ref="taskScroller"
        class="task-viewport"
      >
        <div
          v-if="!listExpanded"
          class="collapsed-list"
        >
          Task queue ready
        </div>

        <div v-else class="task-list">
          <div
            v-for="(desc, index) in descriptions"
            :key="index"
            class="task-row"
            :class="{
              current: index === currentStep
            }"
          >
            <div class="task-check">
              <template v-if="index < currentStep">
                ✔️
              </template>

              <template v-else-if="index < playableSteps">
                🔲
              </template>

              <template v-else>
                🚧
              </template>
            </div>

            <div class="task-text">
              {{ desc }}
            </div>
          </div>
        </div>
      </div>

      <!-- CODE VIEW -->

      <div
      v-show="mode === 'code'"  
        ref="codeScroller"
        class="code-viewport"
      >
        <div class="output-label">
          PROGRAM OUTPUT
        </div>

        <slot :name="'step' + currentStep" />
      </div>
    </div>
  </div>
</template>

<script setup>
import {
  computed,
  nextTick,
  onMounted,
  onUnmounted,
  ref,
  useSlots,
  watch
} from 'vue'

const props = defineProps({

  title: {
    type: String,
    default: ''
  },

  codeDuration: {
    type: Number,
    default: 2500
  },

  taskDuration: {
    type: Number,
    default: 1500
  },

  visibleRows: {
    type: Number,
    default: 5
  }
})

const slots = useSlots()

const stepSource = ref(null)

const descriptions = ref([])
const details = ref([])
const showDetails = ref(false)

const currentStep = ref(0)

const mode = ref('tasks')

const playing = ref(false)

const flashRunLight = ref(false)
const pulseCounter = ref(0)
const displayedTitle = ref('')

const listExpanded = ref(false)
const lightColor = ref('off')

const rowHeight = 52

const viewportHeight = computed(() => {
  if (!listExpanded.value) {
    return rowHeight
  }

  const rows = Math.min(
    descriptions.value.length,
    props.visibleRows
  )

  return Math.max(1, rows) * rowHeight
})

const taskScroller = ref(null)
const codeScroller = ref(null)


let lightTimer = null

let timer = null

let titleTimer = null

function animateTitle() {

  if (titleTimer) {

    clearInterval(titleTimer)

    titleTimer = null

  }

  displayedTitle.value = ''

  let index = 0

  titleTimer = setInterval(() => {

    displayedTitle.value =
      props.title.slice(
        0,
        index + 1
      ) + ".".repeat(props.title.length-index -1)

    index++

    if (
      index >= props.title.length
    ) {

      clearInterval(
        titleTimer
      )

      titleTimer = null

    }

  }, 40)

}

function countImplementedSteps() {

  let count = 0

  while (
    slots[`step${count + 1}`]
  ) {
    count++
  }

  return count
}

const implementedSteps =
  computed(
    countImplementedSteps
  )

const playableSteps =
  computed(() =>
    Math.min(
      descriptions.value.length,
      implementedSteps.value
    )
  )

async function extractTable() {
  await nextTick()

  const table = stepSource.value?.querySelector('table')

  if (!table) {
    console.warn(
      'ProgramBuilder: no step table found.'
    )
    return
  }

  const rows = Array.from(
    table.querySelectorAll('tr')
  )

  const entries = rows
    .slice(1)
    .map(row => {
      const cells = Array.from(
        row.querySelectorAll('td')
      )

      return {
        description:
          cells[1]?.textContent?.trim() ?? '',

        detail:
          cells[2]?.textContent?.trim() ?? ''
      }
    })
    .filter(entry => entry.description)

  descriptions.value = entries.map(
    entry => entry.description
  )

  details.value = entries.map(
    entry => entry.detail
  )

  console.log(
    'ProgramBuilder extracted:',
    entries
  )
}

function pulseRunLight(color = 'green') {
  if (lightTimer) {
    clearTimeout(lightTimer)
  }

  lightColor.value = color
  pulseCounter.value++

  lightTimer = setTimeout(() => {
    lightColor.value = 'off'
    lightTimer = null
  }, 500)
}

function next() {
  if (!listExpanded.value) {
    listExpanded.value = true
    mode.value = 'tasks'

    pulseRunLight('orange')
    return
  }

  if (mode.value === 'tasks') {
    if (currentStep.value >= playableSteps.value) {
      return
    }

    currentStep.value++
    mode.value = 'code'

    pulseRunLight('green')
    return
  }

  mode.value = 'tasks'

  if (currentStep.value < playableSteps.value) {
    pulseRunLight('orange')
  }
}

function prev() {

  if (mode.value === 'code') {

    mode.value = 'tasks'

    return
  }

  if (
    currentStep.value > 0
  ) {
    currentStep.value--
  }

}

function play() {
  if (playing.value) return
  if (
    currentStep.value >= playableSteps.value &&
    mode.value === 'tasks'
    ) {
    return
  }
  playing.value = true

  if (!listExpanded.value) {
    listExpanded.value = true
    mode.value = 'tasks'

    pulseRunLight('orange')

    timer = setTimeout(
      runStep,
      props.taskDuration
    )

    return
  }

  runStep()
}


function runStep() {
  if (!playing.value) return

  if (currentStep.value >= playableSteps.value) {
    pause()
    return
  }

  currentStep.value++
  mode.value = 'code'

  pulseRunLight('green')

  timer = setTimeout(() => {
    if (!playing.value) return

    mode.value = 'tasks'

    if (currentStep.value < playableSteps.value) {
      pulseRunLight('orange')
    }

    timer = setTimeout(
      runStep,
      props.taskDuration
    )

  }, props.codeDuration)
}

function pause() {

  playing.value = false

  if (timer) {

    clearTimeout(timer)

    timer = null

  }
}

function reset() {
  pause()

  currentStep.value = 0
  mode.value = 'tasks'
  listExpanded.value = false

  if (lightTimer) {
    clearTimeout(lightTimer)
    lightTimer = null
  }

  lightColor.value = 'off'

  animateTitle()
  nextTick(() => {
    if (taskScroller.value) {
      taskScroller.value.scrollTop = 0
    }
  })
}


async function scrollToCurrentTask() {
  await nextTick()

  const scroller = taskScroller.value
  if (!scroller) return

  const visibleRows = Math.max(1, props.visibleRows)

  // Index of the next task to process.
  const activeIndex = currentStep.value

  // Keep the first five tasks visible.
  // After that, advance one row per task.
  const firstVisibleIndex = Math.max(
    0,
    activeIndex - visibleRows + 1
  )

  const rows = scroller.querySelectorAll('.task-row')
  if (!rows.length) return

  const rowHeight = rows[0].getBoundingClientRect().height

  const targetScroll = firstVisibleIndex * rowHeight

  scroller.scrollTo({
    top: targetScroll,
    behavior: 'smooth'
  })
}


async function scrollCodeToBottom() {
  await nextTick()

  const scroller = codeScroller.value

  if (!scroller) return

  scroller.scrollTo({
    top: scroller.scrollHeight,
    behavior: 'instant'
  })
}

watch(
  [mode, currentStep, listExpanded],
  async () => {
    await nextTick()

    if (mode.value === 'code') {
      scrollCodeToBottom()
    } else if (listExpanded.value) {
      scrollToCurrentTask()
    }
  },
  { flush: 'post' }
)

watch(currentStep, () => {
  showDetails.value = false
})

onMounted(() => {
  extractTable()
  animateTitle()
})

onUnmounted(() => {
  pause()

  if (lightTimer) clearTimeout(lightTimer)
  if (titleTimer) clearInterval(titleTimer)
})

</script>

<style scoped>

.program-builder {
  margin: 1rem 0;

  border: 2px solid #73777b;
  border-radius: 10px;
  overflow: hidden;

  background:
    /* Fine horizontal brushed-metal grain */
    repeating-linear-gradient(
      0deg,
      rgba(255,255,255,0.045) 0px,
      rgba(255,255,255,0.045) 1px,
      rgba(0,0,0,0.035) 2px,
      transparent 3px
    ),

    /* Gunmetal base */
    linear-gradient(
      135deg,
      #a8adb2 0%,
      #d2d5d8 28%,
      #969ba0 55%,
      #b8bdc1 78%,
      #858b90 100%
    );

  box-shadow:
    inset 0 2px 1px rgba(255,255,255,0.65),
    inset 0 -2px 3px rgba(0,0,0,0.22),
    0 4px 12px rgba(0,0,0,0.18);
}

.hidden-source {
  display: none;
}


.header {
  display: flex;
  justify-content: space-between;
  align-items: center;

  gap: 1rem;
  padding: 1rem;

  /* Brushed steel finish */
  background:
    repeating-linear-gradient(
      0deg,
      rgba(255,255,255,0.055) 0px,
      rgba(0,0,0,0.025) 1px,
      transparent 2px
    ),
    linear-gradient(
      180deg,
      #c4c8cc,
      #999fa4
    );

  border-bottom: 1px solid #8b8b8b;

  box-shadow:
    inset 0 1px 0 rgba(255,255,255,0.5);
}

.header-left {

  display: flex;

  align-items: center;

  gap: 0.75rem;

  flex: 1;
}

.building-label {

  font-weight: 700;

  color: #444;
}

.title-display {

  flex: 1;

  padding:
    0.45rem 0.75rem;

  border:
    1px solid #666;

  border-radius: 4px;

  background:
    linear-gradient(
      180deg,
      #1a1a1a,
      #0f0f0f
    );

  color:
    #98ff98;

  font-size: 0.9rem;

  font-family:
    Consolas,
    Monaco,
    monospace;

  box-shadow:
    inset 0 0 8px
      rgba(
        0,
        255,
        0,
        0.08
      );
}

.header-right {

  display: flex;

  align-items: center;

  gap: 0.75rem;
}

.brand {
  font-family: "Trebuchet MS", sans-serif;
  font-size: 1.2rem;
  font-style: italic;
  font-weight: 900;
  letter-spacing: -0.03em;

  color: #747474;

  text-shadow:
    0 1px 1px rgba(255,255,255,0.85),
    0 -1px 1px rgba(0,0,0,0.3);
}

.run-light.green {
  animation: pulse-green 0.5s ease-out;
}

.run-light.orange {
  animation: pulse-orange 0.5s ease-out;
}

@keyframes pulse-green {
  0% {
    background: #34d058;
    box-shadow: 0 0 2px #34d058;
    transform: scale(1);
  }

  50% {
    background: #3df56a;
    box-shadow: 0 0 14px #3df56a;
    transform: scale(1.25);
  }

  100% {
    background: #888;
    box-shadow: none;
    transform: scale(1);
  }
}

@keyframes pulse-orange {
  0% {
    background: #f59e0b;
    box-shadow: 0 0 2px #f59e0b;
    transform: scale(1);
  }

  50% {
    background: #ffbf47;
    box-shadow: 0 0 14px #f59e0b;
    transform: scale(1.25);
  }

  100% {
    background: #888;
    box-shadow: none;
    transform: scale(1);
  }
}


.run-light {

  width: 12px;

  height: 12px;

  border-radius: 50%;

  border:
    1px solid #555;

  background:
    #888;

  box-shadow:
    inset 0 1px 2px
      rgba(
        0,
        0,
        0,
        0.35
      );
}

.run-light.active {

  animation:
    pulse-build-light
    0.45s ease-out;
}

@keyframes pulse-build-light {

  0% {

    background:
      #3df56a;

    box-shadow:
      0 0 2px #3df56a;

    transform:
      scale(1);
  }

  50% {

    background:
      #3df56a;

    box-shadow:
      0 0 14px #3df56a;

    transform:
      scale(1.25);
  }

  100% {

    background:
      #888;

    box-shadow:
      none;

    transform:
      scale(1);
  }

}

.controls {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;

  padding: 1rem;

  background:
    repeating-linear-gradient(
      0deg,
      rgba(255,255,255,0.04) 0px,
      rgba(0,0,0,0.025) 1px,
      transparent 2px
    ),
    linear-gradient(
      180deg,
      #b5babe,
      #969ca1
    );

  border-bottom: 1px solid #777d82;
}


.controls button {
  min-width: 6rem;
  min-height: 2.3rem;

  padding: 0.6rem 1.1rem;

  border: 1px solid #656b70;
  border-bottom: 3px solid #555b60;
  border-radius: 6px;

  background:
    linear-gradient(
      180deg,
      #ffffff 0%,
      #eceeef 35%,
      #c3c7ca 100%
    );

  color: #303438;

  font-size: 0.85rem;
  font-weight: 700;

  cursor: pointer;

  box-shadow:
    inset 0 1px 0 rgba(255,255,255,0.95),
    0 3px 4px rgba(0,0,0,0.22);

  transition:
    transform 0.1s ease,
    box-shadow 0.1s ease,
    border-color 0.15s ease;
}

.controls button:hover:not(:disabled) {
  border-color: #4f7f9c;

  transform: translateY(-1px);

  box-shadow:
    inset 0 1px 0 #fff,
    0 4px 7px rgba(0,0,0,0.25);
}

.controls button:active:not(:disabled) {
  transform: translateY(2px);

  border-bottom-width: 1px;

  box-shadow:
    inset 0 2px 5px rgba(0,0,0,0.25);
}

.controls button:disabled {
  opacity: 0.45;
  cursor: default;
  box-shadow: none;
}


.status {
  display: flex;
  align-items: center;
  justify-content: space-between;

  gap: 1rem;
  padding: 0.85rem 1rem;

  background: linear-gradient(
    180deg,
    #2f2f2f,
    #1a1a1a
  );

  color: #f0f0f0;

  border-bottom: 1px solid #4f4f4f;
}

.status-info {
  flex: 1;
  min-width: 0;
}

.status-actions {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  flex-shrink: 0;
}

.status-label {
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  opacity: 0.85;
}

.status-text {
  margin-top: 0.35rem;

  font-family: Consolas, Monaco, monospace;
  font-size: 0.95rem;
  line-height: 1.4;
}

.more-button {
  padding: 0.35rem 0.75rem;

  border: 1px solid #777;
  border-radius: 5px;

  background: linear-gradient(
    180deg,
    #606060,
    #383838
  );

  color: #fff;
  font-size: 0.8rem;
  font-weight: 600;

  cursor: pointer;

  box-shadow:
    inset 0 1px 0 rgba(255,255,255,0.15),
    0 1px 2px rgba(0,0,0,0.25);

  transition:
    background 0.15s ease,
    transform 0.1s ease;
}

.more-button:hover {
  background: #686868;
}

.more-button:active {
  transform: translateY(1px);
  box-shadow: inset 0 2px 4px rgba(0,0,0,0.3);
}

.more-button:focus-visible {
  outline: 2px solid #9ecbff;
  outline-offset: 2px;
}
.annotation-panel {
  padding: 1rem 1.25rem;

  background: #fff8e6;
  color: #45370f;

  border-bottom: 1px solid #d6b76b;
  border-left: 4px solid #e5a526;

  box-shadow: inset 0 2px 5px rgba(0,0,0,0.06);
}

.annotation-heading {
  font-weight: 700;
  margin-bottom: 0.4rem;
}

.annotation-panel p {
  margin: 0;
  line-height: 1.6;
}

/* Shared machine viewport */

.machine-viewport {
  width: 100%;
  overflow: hidden;

  background: var(--vp-c-bg);

  transition: height 0.3s ease;
}

/* Task list */

.task-viewport {
  height: 100%;
  overflow-y: auto;
  overflow-x: hidden;

  scrollbar-gutter: stable;
}

.task-list {
  width: 100%;
}

.task-row {
  display: flex;
  align-items: center;

  height: 52px;
  min-height: 52px;

  box-sizing: border-box;
  flex-shrink: 0;
  border-bottom:
    1px solid var(--vp-c-divider);

  background: var(--vp-c-bg);
}

.task-check {
  width: 3rem;
  height: 100%;

  flex-shrink: 0;

  display: flex;
  align-items: center;
  justify-content: center;

  border-right:
    1px solid var(--vp-c-divider);
}

.task-text {
  flex: 1;
  min-width: 0;

  padding: 0.5rem 0.75rem;

  font-size: 0.9rem;
  line-height: 1.25;
}

.task-row.current {
  font-weight: 700;

  background:
    rgba(0, 120, 212, 0.08);

  border-left:
    4px solid var(--vp-c-brand-1);
}

/* Collapsed state */

.collapsed-list {
  height: 52px;

  display: flex;
  align-items: center;

  padding: 0 1rem;

  font-weight: 600;
  color: var(--vp-c-text-2);
}

/* Code output */

.code-viewport {
  height: 100%;

  overflow-y: auto;
  overflow-x: auto;

  padding: 0.75rem;
  box-sizing: border-box;
}

.output-label {
  margin-bottom: 0.5rem;

  font-size: 0.75rem;
  font-weight: 700;

  letter-spacing: 0.12em;
  color: var(--vp-c-text-2);
}

.code-viewport :deep(.vp-code-group),
.code-viewport :deep(div[class*="language-"]) {
  margin: 0;
}



.task-check {

  width: 3rem;

  padding: 0.75rem;

  text-align: center;

  border-right:
    1px solid
    var(--vp-c-divider);
}

.task-text {

  flex: 1;

  padding: 0.75rem;
}

.collapsed-list {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;

  padding: 1.25rem;
  border: 1px solid var(--vp-c-divider);
  border-radius: 6px;

  background: var(--vp-c-bg-soft);
  font-weight: 600;
}

.queue-count {
  font-size: 0.85rem;
  color: var(--vp-c-text-2);
  font-weight: 400;
}

.current {

  font-weight: 700;

  background:
    rgba(
      0,
      120,
      212,
      0.08
    );

  border-left:
    5px solid
    var(--vp-c-brand-1);
}

.code-panel {

  border-top:
    1px solid #c1c1c1;
}

.output-label {

  margin-bottom: 0.75rem;

  font-size: 0.75rem;

  font-weight: 700;

  letter-spacing: 0.12em;

  color:
    #666;
}

@media (max-width: 768px) {

  .header {

    flex-direction: column;

    align-items: stretch;
  }

  .header-right {

    justify-content: flex-end;
  }

}
</style>