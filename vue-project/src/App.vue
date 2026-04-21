<script setup>

</script>

<template>
  <div class="app">
    <header>
      <img alt="Vue logo" class="logo" src="./assets/logo2.png" width="125" height="125" />
      <h1>在线考试系统</h1>
    </header>

    <main>
      <router-view></router-view>
    </main>

    <footer>
      <p>&copy; 2026 在线考试系统</p>
    </footer>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

header {
  background-color: #4c7faf;
  color: white;
  padding: 1rem;
  text-align: center;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.logo {
  display: block;
  margin: 0 auto 1rem;
}

header h1 {
  margin: 0;
  font-size: 1.8rem;
}

main {
  flex: 1;
  padding: 2rem;
}

footer {
  background-color: #f1f1f1;
  text-align: center;
  padding: 1rem;
  margin-top: auto;
  color: #555;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 1rem;
  }

  .logo {
    margin: 0;
  }

  header h1 {
    font-size: 2rem;
  }
}
</style>
