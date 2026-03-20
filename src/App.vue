<template>
  <div class="todo">
    <h2>Vue Todo 管理系统</h2>
    <div class="input-box">
      <input v-model="title" placeholder="请输入任务" />
      <button @click="add">添加</button>
    </div>
    <input v-model="kw" placeholder="搜索" class="search" />
    <ul class="list">
      <li v-for="(item, idx) in showList" :key="item.id">
        <span>{{ item.title }}</span>
        <div>
          <button @click="edit(idx)">编辑</button>
          <button @click="del(idx)">删除</button>
        </div>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const title = ref('')
const kw = ref('')
const list = ref(JSON.parse(localStorage.getItem('list')) || [])

const add = () => {
  if (!title.value.trim()) return
  list.value.push({ id: Date.now(), title: title.value })
  title.value = ''
  localStorage.setItem('list', JSON.stringify(list.value))
}

const del = (idx) => {
  list.value.splice(idx, 1)
  localStorage.setItem('list', JSON.stringify(list.value))
}

const edit = (idx) => {
  const val = prompt('修改内容', list.value[idx].title)
  if (val && val.trim()) {
    list.value[idx].title = val
    localStorage.setItem('list', JSON.stringify(list.value))
  }
}

const showList = computed(() =>
  list.value.filter(i => i.title.includes(kw.value))
)
</script>

<style scoped>
.todo {
  width: 500px;
  margin: 50px auto;
  font-family: Arial, sans-serif;
}
.input-box {
  display: flex;
  gap: 10px;
  margin-bottom: 10px;
}
input {
  padding: 8px;
  flex: 1;
  border: 1px solid #ddd;
  border-radius: 4px;
}
.search {
  width: 100%;
  margin-bottom: 10px;
  box-sizing: border-box;
}
button {
  padding: 8px 12px;
  background: #42b983;
  color: #fff;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
button:hover {
  opacity: 0.9;
}
.list {
  padding: 0;
  list-style: none;
}
li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  background: #f5f5f5;
  margin-bottom: 8px;
  border-radius: 4px;
}
li button {
  margin-left: 5px;
  background: #ff6b6b;
}
li button:first-of-type {
  background: #4a90e2;
}
</style>