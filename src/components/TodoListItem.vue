<template>
  <li
    class="list-group-item"
    :class="{ 'list-group-item-success': todoItem.completed }"
  >
    <!-- :class="{클래스명 : 조건}" : 조건이 true면 클래스 추가 -->

    <!-- <input type="checkbox" class="pointer me-3" v-model="todoitem.completed"/> -->
    <input
      type="checkbox"
      class="pointer me-3"
      @click="$emit('checkbox-completed', todoItem.id)"
      :checked="todoItem.completed"
    />

    <!-- 수정버튼 만들기  -->
    <!-- 수정중일 때 -->
    <template v-if="editing">
      <input
        :key="todoItem.id + '-edit'"
        v-model="editText"
        class="form-control form-control-sm d-inline w-auto"
        @blur="saveEdit"
        @keyup.enter="saveEdit"
      />
    </template>

    <!-- 수정전일 때 -->
    <template v-else>
      <span
        :key="todoItem.id + '-view'"
        class="pointer"
        :class="{ 'todo-done': todoItem.completed }"
        @dblclick="startEdit"
      >
        {{ todoItem.todo }}
        {{ todoItem.completed ? '(완료)' : '' }}
        <!-- 삼항연산자 : 조건식 ? true : false -->
      </span>
    </template>

    <!-- 객체 props에 v-model을 쓰면 부모 데이터도 같이 바뀐다. 
       -> 하지만 props 는 읽기 전용이 원칙이라서 권장 X 
       ->해결: 자식 컴포넌트에서 $emit으로 부모에게 알려서 바꾸자 !!!!! -->

    <!-- 삭제버튼 만들기  -->
    <span
      class="float-end badge bg-secondary pointer"
      @click="$emit('delete-todo', todoItem.id)"
      ><i class="bi bi-trash-fill"></i
    ></span>
  </li>
</template>

<script setup>
import { ref } from 'vue';

const props = defineProps({ todoItem: { type: Object, required: true } });
const emit = defineEmits(['delete-todo', 'toggle-completed', 'update-todo']);

//기본값은 수정 전
const editing = ref(false);
const editText = ref('');

// 수정시작
const startEdit = () => {
  editing.value = true;
  editText.value = props.todoItem.todo;
};

// 수정완료
const saveEdit = () => {
  editing.value = false;
  const trimmed = editText.value.trim();
  if (trimmed.length > 0) {
    emit('update-todo', { id: props.todoItem.id, todo: trimmed });
  } else {
    editText.value = props.todoItem.todo; // 빈 값이면 원래 값 복원
  }
};
</script>
