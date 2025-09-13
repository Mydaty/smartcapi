<template>
  <div>
    <Button :type="isRecording ? 'danger' : 'primary'" @click="toggle">
      {{ isRecording ? 'Stop Recording' : 'Start Recording' }}
    </Button>
  </div>
</template>

<script setup>
import { useInterview } from '../composables/useInterview';
import Button from './Button.vue';

const { isRecording, startInterview, stopInterview } = useInterview();

function toggle() {
  if (isRecording.value) stopInterview();
  else startInterview();
}
</script>