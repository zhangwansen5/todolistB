<script setup>
import { ref, computed } from 'vue'

// 初始待办数据(完成状态仍为静态展示,仅实现"添加"功能)
const todos = ref([
  { id: 1, text: '早上 8 点起床晨跑', done: false },
  { id: 2, text: '完成项目周报并提交', done: true },
  { id: 3, text: '阅读《代码整洁之道》第三章', done: false },
  { id: 4, text: '下午 3 点参加团队评审会议', done: false },
  { id: 5, text: '给家人打电话', done: true },
  { id: 6, text: '整理下周工作计划', done: false },
])

// 输入框内容
const newTodoText = ref('')
let nextId = todos.value.length + 1

// 统计信息(随新增自动更新)
const totalCount = computed(() => todos.value.length)
const pendingCount = computed(() => todos.value.filter((item) => !item.done).length)
const doneCount = computed(() => todos.value.filter((item) => item.done).length)

// 添加一条待办(置顶到列表第一位)
function addTodo() {
  const text = newTodoText.value.trim()
  if (!text) return
  todos.value.unshift({ id: nextId++, text, done: false })
  newTodoText.value = ''
}

// 回车触发添加(输入法选词的回车不触发)
function onEnterKey(event) {
  if (event.isComposing) return
  addTodo()
}
</script>

<template>
  <div class="todo-app">
    <!-- 头部标题 -->
    <header class="todo-header">
      <h1 class="todo-title">📝 待办清单</h1>
      <p class="todo-subtitle">今日任务 · 从这一刻开始</p>
    </header>

    <!-- 输入区域 -->
    <div class="todo-input-bar">
      <input
        v-model="newTodoText"
        class="todo-input"
        type="text"
        placeholder="请输入新的待办事项..."
        @keydown.enter="onEnterKey"
      />
      <button class="todo-add-btn" type="button" @click="addTodo">添加</button>
    </div>

    <!-- 筛选标签(静态展示,仅计数联动) -->
    <div class="todo-filters">
      <span class="filter-item active">全部 ({{ totalCount }})</span>
      <span class="filter-item">未完成 ({{ pendingCount }})</span>
      <span class="filter-item">已完成 ({{ doneCount }})</span>
    </div>

    <!-- 列表区域(新增项置顶,带入场动画) -->
    <TransitionGroup name="todo" tag="ul" class="todo-list">
      <li
        v-for="todo in todos"
        :key="todo.id"
        class="todo-item"
        :class="{ 'todo-item--done': todo.done }"
      >
        <span class="todo-check">
          <span v-if="todo.done" class="todo-check-mark">✓</span>
        </span>
        <span class="todo-text">{{ todo.text }}</span>
        <span class="todo-delete">✕</span>
      </li>
    </TransitionGroup>

    <!-- 底部统计 -->
    <footer class="todo-footer">
      <span class="footer-stat">共 <strong>{{ totalCount }}</strong> 项</span>
      <span class="footer-stat footer-stat--pending">未完成 <strong>{{ pendingCount }}</strong> 项</span>
      <span class="footer-stat footer-stat--done">已完成 <strong>{{ doneCount }}</strong> 项</span>
    </footer>
  </div>
</template>

<style scoped>
.todo-app {
  position: relative;
  width: 100%;
  max-width: 520px;
  background: rgba(255, 255, 255, 0.045);
  backdrop-filter: blur(28px);
  -webkit-backdrop-filter: blur(28px);
  border: 1px solid rgba(255, 255, 255, 0.09);
  border-radius: 24px;
  box-shadow: 0 32px 90px rgba(0, 0, 0, 0.5);
  padding: 36px 30px;
}

/* 玻璃卡片顶部高光描边 */
.todo-app::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 24px;
  padding: 1px;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.22), rgba(255, 255, 255, 0) 45%);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
}

/* ===== 头部 ===== */
.todo-header {
  text-align: center;
  margin-bottom: 28px;
}

.todo-title {
  margin: 0;
  font-size: 30px;
  font-weight: 700;
  letter-spacing: 2px;
  background: linear-gradient(120deg, #c4b5fd 0%, #818cf8 50%, #67e8f9 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.todo-subtitle {
  margin: 10px 0 0;
  font-size: 13px;
  color: rgba(255, 255, 255, 0.4);
  letter-spacing: 3px;
}

/* ===== 输入区域 ===== */
.todo-input-bar {
  display: flex;
  gap: 12px;
  margin-bottom: 22px;
}

.todo-input {
  flex: 1;
  height: 48px;
  padding: 0 18px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 14px;
  font-size: 14px;
  color: #eef0f6;
  outline: none;
  transition: border-color 0.25s, box-shadow 0.25s, background 0.25s;
  box-sizing: border-box;
}

.todo-input::placeholder {
  color: rgba(255, 255, 255, 0.3);
}

.todo-input:focus {
  border-color: rgba(139, 92, 246, 0.7);
  background: rgba(255, 255, 255, 0.07);
  box-shadow: 0 0 0 4px rgba(124, 58, 237, 0.15);
}

.todo-add-btn {
  height: 48px;
  padding: 0 26px;
  border: none;
  border-radius: 14px;
  background: linear-gradient(135deg, #8b5cf6 0%, #6366f1 100%);
  color: #fff;
  font-size: 15px;
  font-weight: 600;
  letter-spacing: 2px;
  cursor: pointer;
  box-shadow: 0 8px 24px rgba(124, 58, 237, 0.35);
  transition: transform 0.2s, box-shadow 0.2s, filter 0.2s;
}

.todo-add-btn:hover {
  transform: translateY(-1px);
  box-shadow: 0 12px 32px rgba(124, 58, 237, 0.5);
  filter: brightness(1.08);
}

.todo-add-btn:active {
  transform: translateY(0);
}

/* ===== 筛选标签 ===== */
.todo-filters {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.filter-item {
  padding: 7px 16px;
  border-radius: 999px;
  font-size: 13px;
  color: rgba(255, 255, 255, 0.55);
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.08);
  cursor: pointer;
  transition: color 0.2s, background 0.2s;
}

.filter-item:hover {
  color: rgba(255, 255, 255, 0.85);
  background: rgba(255, 255, 255, 0.1);
}

.filter-item.active {
  background: linear-gradient(135deg, #8b5cf6 0%, #6366f1 100%);
  border-color: transparent;
  color: #fff;
  font-weight: 600;
  box-shadow: 0 4px 14px rgba(124, 58, 237, 0.35);
}

/* ===== 列表 ===== */
.todo-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 15px 16px;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.06);
  margin-bottom: 10px;
  transition: background 0.25s, transform 0.25s, border-color 0.25s;
}

.todo-item:hover {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(255, 255, 255, 0.12);
  transform: translateY(-1px);
}

.todo-item--done .todo-text {
  color: rgba(255, 255, 255, 0.32);
  text-decoration: line-through;
  text-decoration-color: rgba(255, 255, 255, 0.3);
}

/* 自定义复选框 */
.todo-check {
  width: 22px;
  height: 22px;
  flex-shrink: 0;
  border: 1.5px solid rgba(255, 255, 255, 0.25);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  color: #fff;
  box-sizing: border-box;
}

.todo-item--done .todo-check {
  background: linear-gradient(135deg, #8b5cf6 0%, #6366f1 100%);
  border-color: transparent;
  box-shadow: 0 2px 10px rgba(124, 58, 237, 0.4);
}

.todo-text {
  flex: 1;
  font-size: 15px;
  color: #e8eaf2;
  word-break: break-all;
  line-height: 1.5;
}

.todo-delete {
  flex-shrink: 0;
  width: 26px;
  height: 26px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  color: rgba(255, 255, 255, 0.28);
  font-size: 13px;
  cursor: pointer;
  transition: color 0.2s, background 0.2s;
}

.todo-delete:hover {
  color: #fb7185;
  background: rgba(251, 113, 133, 0.12);
}

/* ===== 新增项入场动画 ===== */
.todo-enter-active {
  transition: all 0.4s cubic-bezier(0.22, 1, 0.36, 1);
}

.todo-enter-from {
  opacity: 0;
  transform: translateY(-14px) scale(0.98);
}

.todo-move {
  transition: transform 0.4s cubic-bezier(0.22, 1, 0.36, 1);
}

/* ===== 底部统计 ===== */
.todo-footer {
  display: flex;
  justify-content: space-between;
  margin-top: 22px;
  padding-top: 18px;
  border-top: 1px solid rgba(255, 255, 255, 0.08);
  font-size: 13px;
  color: rgba(255, 255, 255, 0.45);
}

.footer-stat strong {
  color: rgba(255, 255, 255, 0.85);
  font-weight: 700;
}

.footer-stat--pending strong {
  color: #fbbf24;
}

.footer-stat--done strong {
  color: #34d399;
}
</style>
