<script setup>
import { inject } from 'vue';
const notificationState = inject('notificationState');
</script>

<template>
  <div class="position-fixed top-0 end-0 p-3" style="z-index: 1050" v-if="notificationState.isShow">
    <div class="toast show align-items-center text-white  border-0"
      :class="notificationState.type === 'success' ? 'bg-success ' : 'bg-danger'">
      <div class="d-flex">
        <div class="toast-body">{{ notificationState.message }}</div>
        <button type="button" class="btn-close btn-close-white me-2 m-auto"></button>
      </div>
    </div>
  </div>
</template>
