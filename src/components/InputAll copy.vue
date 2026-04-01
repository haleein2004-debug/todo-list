<template>
  <div class="mt-3">남은 할 일: {{ remaining }}개</div>
</template>

<script setup>
import { computed } from 'vue';
const remaining = computed(() => {
  return state.todoList.filter((todo) => !todo.completed).length;
});
</script>
