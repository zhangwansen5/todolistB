<script setup>
import TodoList from './components/TodoList.vue'
</script>

<template>
  <div class="page">
    <TodoList />
  </div>
</template>

<style scoped>
.page {
  position: relative;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 56px 16px;
  overflow: hidden;
  background: #0b0b14;
  background-image:
    radial-gradient(ellipse 80% 50% at 50% -10%, rgba(99, 102, 241, 0.18), transparent),
    radial-gradient(ellipse 60% 40% at 90% 100%, rgba(217, 70, 239, 0.1), transparent);
  font-family: 'PingFang SC', 'Microsoft YaHei', -apple-system, sans-serif;
  box-sizing: border-box;
}

/* 氛围光斑装饰 */
.page::before,
.page::after {
  content: '';
  position: absolute;
  border-radius: 50%;
  filter: blur(90px);
  pointer-events: none;
}

.page::before {
  width: 420px;
  height: 420px;
  top: -140px;
  left: -100px;
  background: rgba(124, 58, 237, 0.28);
}

.page::after {
  width: 380px;
  height: 380px;
  right: -120px;
  bottom: -100px;
  background: rgba(56, 189, 248, 0.16);
}
</style>
