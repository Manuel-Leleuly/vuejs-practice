<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import Layout from './components/layouts/Layout.vue'
import Dashboard from './components/pages/Dashboard.vue'
import Welcome from './components/pages/Welcome.vue'
import Workout from './components/pages/Workout.vue'
import { workoutProgram } from './utils'
import { ObjectUtils } from './utils/objectUtils'

const defaultData: { [workoutIdx: string]: { [name: string]: string } } = {}
for (const workoutIdx of ObjectUtils.keys(workoutProgram)) {
  // create a for loop where we iterate over every workout
  const workoutData = workoutProgram[workoutIdx]

  // initialize the workout data obj
  defaultData[workoutIdx] = {}

  // nested loop to loop over every exercise within a workout,
  // and initialize its input value to an empty string
  for (const e of workoutData.workout) {
    defaultData[workoutIdx][e.name] = ''
  }
}

const selectedDisplay = ref(1)
const data = ref(defaultData)
const selectedWorkout = ref<number>(-1)

const isWorkoutComplete = computed(() => {
  const currWorkout = data.value?.[selectedWorkout.value]
  if (!currWorkout) return false

  const isCompleteCheck = Object.values(currWorkout).every((ex) => !!ex)
  console.log('ISCOMPLETE: ', isCompleteCheck)
  return isCompleteCheck
})

const firstIncompleteWorkoutIndex = computed(() => {
  const allWorkouts = data.value
  if (!allWorkouts) return -1

  // loop over every key value pair,
  // and check if the workout is complete or not
  for (const [index, workout] of Object.entries(allWorkouts)) {
    const isComplete = Object.values(workout).every((ex) => !!ex)
    if (!isComplete) return parseInt(index)
  }

  return -1
})

const handleChangeDisplay = (idx: number) => {
  selectedDisplay.value = idx
}

const handleSelectWorkout = (idx: number) => {
  selectedDisplay.value = 3
  selectedWorkout.value = idx as keyof typeof workoutProgram
}

const handleSaveWorkout = () => {
  // save the current data snapshot to localStorage
  // so that we can retrieve it next time
  localStorage.setItem('workouts', JSON.stringify(data.value))

  // show the dashboard
  selectedDisplay.value = 2

  // deselect a workout
  selectedWorkout.value = -1
}

const handleResetPlan = () => {
  selectedDisplay.value = 2
  selectedWorkout.value = -1
  data.value = defaultData
  localStorage.removeItem('workouts')
}

onMounted(() => {
  if (!localStorage) return

  const workoutsFromLocal = localStorage.getItem('workouts')
  if (workoutsFromLocal) {
    // only enter the if block if we find some data
    // saved to the key workouts in localstorage database
    const savedData = JSON.parse(workoutsFromLocal)
    data.value = savedData

    // if they have data, then we don't want them landing
    // on the welcome screen every time they enter the app
    selectedDisplay.value = 2
  }
})
</script>

<template>
  <Layout>
    <!-- PAGE 1 -->
    <Welcome :handle-change-display="handleChangeDisplay" v-if="selectedDisplay === 1" />
    <!-- PAGE 2 -->
    <Dashboard
      :handle-reset-plan="handleResetPlan"
      :first-incomplete-workout-index="firstIncompleteWorkoutIndex"
      :handle-select-workout="handleSelectWorkout"
      v-if="selectedDisplay === 2"
    />
    <!-- PAGE 3 -->
    <Workout
      :handle-save-workout="handleSaveWorkout"
      :is-workout-complete="isWorkoutComplete"
      :data="data"
      :selected-workout="selectedWorkout"
      v-if="workoutProgram?.[selectedWorkout as keyof typeof workoutProgram]"
    />
  </Layout>
</template>

<style scoped></style>
