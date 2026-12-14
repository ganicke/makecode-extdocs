<template>
  <div class="base26-to-bits">

    <div
      v-if="caption"
      class="caption"
    >
      {{ caption }}
    </div>

    <div class="controls">

      <button
        @click="previousStep"
        :disabled="currentStep === 0"
      >
        ◀ Prev
      </button>

      <button
        v-if="!isPlaying"
        @click="play"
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
        @click="nextStep"
        :disabled="currentStep >= steps.length"
      >
        Next ▶
      </button>

      <button
        @click="reset"
      >
        ↺ Reset
      </button>

    </div>

    <div class="step-indicator">
      Step {{ currentStep }} of {{ steps.length }}
    </div>

    <div class="calculation">

      <template v-if="currentStep === 0">

        <div class="equation">
          {{ value }}
        </div>

      </template>

      <template v-else>

        <div class="equation">
          {{ current.value }}
          ÷
          2
          =
          {{ current.half }}
        </div>

        <div class="remainder-line">
          remainder = {{ current.remainder }}
        </div>

      </template>

    </div>

    <div class="section">

      <h4>Current state of bitArray[]:</h4>

      <div
        class="array-container"
        ref="arrayContainer"
      >
        <ArrayDisplay
          :items="fullBitArray"

          show-indices
          placeholderValue="0"
          :highlight-indices="
            currentBitIndex >= 0
              ? [currentBitIndex]
              : []
          "

          :highlight-colors="
            currentBitIndex >= 0
              ? {
                  [currentBitIndex]: '#f59e0b'
                }
              : {}
          "
        />
      </div>

    </div>

  </div>
</template>

<script setup>
import {
  computed,
  ref,
  watch,
  nextTick,
  onUnmounted
} from 'vue'

//import ArrayDisplay from './ArrayDisplay.vue'

const props = defineProps({

  value: {
    type: Number,
    required: true
  },

  caption: {
    type: String,
    default: ''
  },

  bitCount: {
    type: Number,
    default: 25
  },

  playSpeed: {
    type: Number,
    default: 1000
  }

})

const currentStep = ref(0)

const isPlaying = ref(false)

const arrayContainer = ref(null)

let timer = null

const steps = computed(() => {

  const result = []

  let workingValue =
    props.value

  while (workingValue > 0) {

    const remainder =
      workingValue % 2

    const half =
      Math.floor(
        workingValue / 2
      )

    result.push({

      value: workingValue,

      half,

      remainder

    })

    workingValue = half

  }

  return result

})

const current = computed(() => {

  if (currentStep.value === 0) {

    return {

      value: props.value,

      half: null,

      remainder: null

    }

  }

  return steps.value[
    currentStep.value - 1
  ]

})

const generatedBits = computed(() => {

  if (
    currentStep.value === 0
  ) {
    return []
  }

  return steps.value
    .slice(
      0,
      currentStep.value
    )
    .map(step => step.remainder)

})

const currentBitIndex = computed(() => {

  if (
    generatedBits.value.length === 0
  ) {
    return -1
  }

  return (
    generatedBits.value.length - 1
  )

})

const fullBitArray = computed(() => {

  const bits =
    Array(props.bitCount)
      .fill('0')

  generatedBits.value.forEach(
    (bit, index) => {

      if (index < bits.length) {
        bits[index] = bit
      }

    }
  )

  return bits

})

watch(
  currentBitIndex,
  async () => {

    await nextTick()

    const container =
      arrayContainer.value

    if (!container)
      return

    const highlighted =
      container.querySelector(
        '.highlighted'
      )

    if (!highlighted)
      return

    highlighted.scrollIntoView({

      behavior: 'smooth',

      block: 'nearest',

      inline: 'center'

    })

  }
)

function nextStep() {

  if (
    currentStep.value <
    steps.value.length
  ) {

    currentStep.value++

  }

}

function previousStep() {

  if (
    currentStep.value > 0
  ) {

    currentStep.value--

  }

}

function play() {

  if (
    isPlaying.value
  ) {
    return
  }

  isPlaying.value = true

  timer = setInterval(() => {

    if (
      currentStep.value <
      steps.value.length
    ) {

      currentStep.value++

    }
    else {

      pause()

    }

  }, props.playSpeed)

}

function pause() {

  isPlaying.value = false

  if (timer) {

    clearInterval(timer)

    timer = null

  }

}

function reset() {

  pause()

  currentStep.value = 0

  nextTick(() => {

  const scroller =
    arrayContainer.value?.querySelector(
      '.array-display'
    )

    scroller?.scrollTo({
      left: 0,
      behavior: 'smooth'
    })

  })

}

onUnmounted(() => {
  pause()
})
</script>

<style scoped>

.base26-to-bits {

  margin: 1rem 0;

  padding: 1rem;

  border: 1px solid
    var(--vp-c-divider);

  border-radius: 8px;

  background:
    var(--vp-c-bg);
}

.caption {

  margin-bottom: 1rem;

  padding-bottom: 0.75rem;

  border-bottom:
    1px solid
    var(--vp-c-divider);

  font-size: 1.1rem;
  font-weight: 700;
}

.controls {

  display: flex;

  flex-wrap: wrap;

  gap: 0.5rem;

  margin-bottom: 1rem;
}

.controls button {

  padding: 0.5rem 1rem;

  border: 1px solid
    var(--vp-c-divider);

  border-radius: 6px;

  background:
    var(--vp-c-bg-soft);

  font-weight: 600;

  cursor: pointer;

  transition:
    transform 0.1s ease,
    border-color 0.15s ease,
    box-shadow 0.15s ease;
}

.controls button:hover:not(:disabled) {

  transform:
    translateY(-1px);

  border-color:
    var(--vp-c-brand-1);

  box-shadow:
    0 2px 6px
    rgba(0,0,0,0.12);
}

.controls button:active:not(:disabled) {

  transform:
    translateY(1px);

  box-shadow:
    inset 0 1px 3px
    rgba(0,0,0,0.15);
}

.controls button:disabled {

  opacity: 0.5;

  cursor: default;
}

.step-indicator {

  margin-bottom: 1rem;

  font-weight: 600;
}

.calculation {

  background:
    var(--vp-c-bg-soft);

  border-radius: 8px;

  padding: 1rem;

  margin-bottom: 1.5rem;
}

.equation {

  text-align: center;

  font-family:
    Consolas,
    Monaco,
    monospace;

  font-size: 2rem;
  font-weight: 700;
}

.remainder-line {

  margin-top: 0.75rem;

  text-align: center;

  font-size: 1.5rem;
  font-weight: 700;

  color:
    var(--vp-c-brand-1);
}

.section {

  margin-top: 1rem;
}

.section h4 {

  margin-top: 0;

  margin-bottom: 0.75rem;
}

.array-container {

  overflow-x: auto;
}

</style>