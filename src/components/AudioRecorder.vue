<template>
  <div>
    <Button @click="startRecording" :disabled="recording">Mulai Rekam</Button>
    <Button @click="stopRecording" :disabled="!recording">Stop Rekam</Button>
  </div>
</template>
<script setup>
import Button from './Button.vue'
import { useAudioRecorder } from '../composables/useAudioRecorder'
const { recording, startRecording, stopRecording } = useAudioRecorder()
</script>