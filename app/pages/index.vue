<template>
  <div class="home-page">
    <el-container>
      <el-header>
        <h1>Добро пожаловать в наш магазин!</h1>
      </el-header>
      <el-main>
        <el-card class="welcome-card">
          <template #header>
            <div class="card-header">
              <span>Главная страница</span>
            </div>
          </template>
          <el-row :gutter="20">
            <el-col :span="24">
              <el-result
                icon="success"
                title="Добро пожаловать!"
                sub-title="Изучите наш каталог товаров"
              >
                <template #extra>
                  <el-button type="primary" @click="goToCatalog">
                    Перейти в каталог
                  </el-button>
                </template>
              </el-result>
            </el-col>
          </el-row>
        </el-card>
      </el-main>
    </el-container>
  </div>
</template>

<script setup lang="ts">
const router = useRouter()

const goToCatalog = () => {
  router.push('/catalog')
}
</script>

<style scoped>
.home-page {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.el-header {
  background-color: rgba(255, 255, 255, 0.1);
  color: white;
  text-align: center;
  line-height: 60px;
  backdrop-filter: blur(10px);
}

.welcome-card {
  max-width: 800px;
  margin: 0 auto;
  margin-top: 50px;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 18px;
  font-weight: bold;
}
</style>

