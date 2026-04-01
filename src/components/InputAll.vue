<template>
  <div class="content">
    <i class="bi bi-archive-fill"></i>Do
    <span class="remaining">{{ remaining }} </span>개

    <i class="bi bi-archive"></i>Complete
    <span class="doing">{{ doing }} </span>개
  </div>
  <div v-if="remaining === 0" class="alert alert-success" role="alert">
    🎉 모든 할 일을 완료했어요!
  </div>
</template>
<script setup>
import { computed } from 'vue';
const props = defineProps({
  todoList: { type: Array, required: true },
});
const remaining = computed(() => {
  return props.todoList.filter((todo) => !todo.completed).length;
});
const doing = computed(() => {
  return props.todoList.filter((todo) => todo.completed).length;
});
</script>

<style scoped>
.content {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 1rem;
}

.remaining {
  color: red;
  font-weight: bold;
}
.doing {
  color: green;
  font-weight: bold;
}

.alert-success {
  text-align: center;
  font-size: large;
}
</style>
