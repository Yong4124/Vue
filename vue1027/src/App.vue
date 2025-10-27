<template>
  <div id="app">
    <h1>🌐 Vue Router + Pinia 예제</h1>
    <nav>
      <RouterLink to = "/">홈</RouterLink>
      <RouterLink to="/about">소개</RouterLink>
      <RouterLink to="/products">상품</RouterLink>
    </nav>

    <hr />

    <RouterView />
  </div>
</template>

<style scoped>
nav{
  display: flex;
  gap:1rem;
}
nav a.router-link-active {
  font-weight:bold;
  color:#42b983;
}
</style>