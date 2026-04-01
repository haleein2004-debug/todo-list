<template>
  <div id="app" class="container">
    <div class="card card-body bg-light">
      <div class="title"><i class="bi bi-clipboard-fill"></i> TodoList App</div>
    </div>
    <div class="card card-default panel-borderless">
      <div class="card-body">
        <InputAll :todoList="state.todoList" />
        <InputTodo @add-Todo="addTodo" />

        <!-- 목록 컴포넌트
             props를 이용해서 todoList를 자식 컴포넌트로 전달 
        -->
        <TodoList
          :todoList="state.todoList"
          @delete-todo="deleteTodo"
          @toggle-completed="toggleCompleted"
          @update-todo="updateTodo"
        />
        <!-- :todolist -> 자식에게 todolist라는 속성으로 todoList(데이터) 전달 -->
        <!-- @delete-todo : 자식으로부터 delete-todo라는 이벤트가 감지되면 
            "deleteTodo" : 해당 메소드를 호출한다.
        -->
        <!-- deleteTodo ==  deleteTodo($event) 
         -> 미작성 시 Vue 내부적으로 추가-->
      </div>
    </div>
    <DeleteAll :todoList="state.todoList" />
  </div>
</template>

<script setup>
import { reactive, onMounted } from 'vue';
import InputTodo from './components/InputTodo.vue';
import TodoList from './components/TodoList.vue';
import InputAll from './components/InputAll.vue';
import DeleteAll from './components/DeleteAll.vue';

const ts = new Date().getTime();
const state = reactive({ todoList: [] });
onMounted(() => {
  state.todoList.push({ id: ts, todo: '자전거 타기', completed: false });
  state.todoList.push({ id: ts + 1, todo: '딸과 공원 산책', completed: true });
  state.todoList.push({
    id: ts + 2,
    todo: '일요일 애견 카페',
    completed: false,
  });
  state.todoList.push({ id: ts + 3, todo: 'Vue 원고 집필', completed: false });
});

const addTodo = (todo) => {
  if (todo.length >= 2) {
    state.todoList.push({
      id: new Date().getTime(),
      todo: todo,
      completed: false,
    });
  }
};
const deleteTodo = (id) => {
  let index = state.todoList.findIndex((item) => id === item.id);
  state.todoList.splice(index, 1);
};
const toggleCompleted = (id) => {
  let index = state.todoList.findIndex((item) => id === item.id);
  state.todoList[index].completed = !state.todoList[index].completed;
};

const updateTodo = ({ id, todo }) => {
  const index = state.todoList.findIndex((item) => item.id === id);
  if (index !== -1) {
    state.todoList[index].todo = todo;
  }
};
</script>
