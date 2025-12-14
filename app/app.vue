<template>
  <div>
    <NuxtRouteAnnouncer />
    <el-container>
      <el-header>
        <el-menu
          mode="horizontal"
          :default-active="activeIndex"
          class="header-menu"
          router
        >
          <el-menu-item index="/">
            <el-icon><HomeFilled /></el-icon>
            <span>Главная</span>
          </el-menu-item>
          <el-menu-item index="/catalog">
            <el-icon><ShoppingBag /></el-icon>
            <span>Каталог</span>
          </el-menu-item>
        </el-menu>
      </el-header>
      <el-main>
        <NuxtPage />
      </el-main>
    </el-container>
  </div>
</template>

<script setup lang="ts">
import { HomeFilled, ShoppingBag } from '@element-plus/icons-vue'

const route = useRoute()
const activeIndex = computed(() => route.path)
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen,
    Ubuntu, Cantarell, 'Helvetica Neue', sans-serif;
}

.header-menu {
  border-bottom: 1px solid #e6e6e6;
}

.el-header {
  padding: 0;
  height: 60px !important;
}

.el-main {
  padding: 0;
  min-height: calc(100vh - 60px);
}
</style>

