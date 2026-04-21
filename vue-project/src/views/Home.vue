<template>
  <div class="home">
    <h1>在线考试系统</h1>
    <div class="menu">
      <router-link to="/admin/questions" class="menu-item">题目管理</router-link>
      <router-link to="/exam" class="menu-item">开始考试</router-link>
    </div>
  </div>
</template>

<style scoped>
.home {
  max-width: 100%;
  margin: 0 auto;
  padding: 2rem;
  text-align: center;
}

h1 {
  font-size: 2.5rem;
  margin-bottom: 2rem;
  color: #333;
}

.menu {
  display: flex;
  justify-content: center;
  gap: 2rem;
}

.menu-item {
  padding: 1rem 2rem;
  background-color: #4CAF50;
  color: white;
  text-decoration: none;
  border-radius: 5px;
  font-size: 1.1rem;
  transition: background-color 0.3s;
}

.menu-item:hover {
  background-color: #45a049;
}
</style>