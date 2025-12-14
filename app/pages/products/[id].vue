<template>
  <div class="product-detail-page">
    <el-container>
      <el-header>
        <el-page-header @back="goBack">
          <template #content>
            <span class="page-header-title">Детали товара</span>
          </template>
        </el-page-header>
      </el-header>
      <el-main>
        <div v-if="pending" class="loading-container">
          <el-skeleton :rows="5" animated />
        </div>

        <div v-else-if="error" class="error-container">
          <el-alert
            title="Ошибка загрузки"
            :description="error.message"
            type="error"
            show-icon
            :closable="false"
          />
          <el-button type="primary" style="margin-top: 20px" @click="goBack">
            Вернуться назад
          </el-button>
        </div>

        <el-row v-else :gutter="40" justify="center">
          <el-col :xs="24" :sm="24" :md="12" :lg="10">
            <el-card class="product-image-card">
              <el-image
                :src="product?.image"
                :alt="product?.title"
                fit="contain"
                style="width: 100%; height: 500px"
                :preview-src-list="[product?.image]"
              />
            </el-card>
          </el-col>
          <el-col :xs="24" :sm="24" :md="12" :lg="14">
            <el-card class="product-info-card">
              <template #header>
                <div class="card-header">
                  <el-tag type="info" size="large">{{ product?.category }}</el-tag>
                </div>
              </template>
              <h1 class="product-title">{{ product?.title }}</h1>
              
              <div class="product-rating-section">
                <el-rate
                  v-model="productRating"
                  disabled
                  show-score
                  text-color="#ff9900"
                  score-template="{value} из 5"
                />
                <span class="rating-count">({{ product?.rating.count }} отзывов)</span>
              </div>

              <div class="product-price-section">
                <el-text type="primary" size="xxl" tag="strong">
                  ${{ product?.price }}
                </el-text>
              </div>

              <el-divider />

              <div class="product-description">
                <h3>Описание</h3>
                <p>{{ product?.description }}</p>
              </div>

              <el-divider />

              <div class="product-actions">
                <el-button type="primary" size="large" style="width: 100%">
                  <el-icon><ShoppingCart /></el-icon>
                  Добавить в корзину
                </el-button>
                <el-button size="large" style="width: 100%; margin-top: 10px">
                  <el-icon><Star /></el-icon>
                  В избранное
                </el-button>
              </div>
            </el-card>
          </el-col>
        </el-row>
      </el-main>
    </el-container>
  </div>
</template>

<script setup lang="ts">
import { ShoppingCart, Star } from '@element-plus/icons-vue'

interface Product {
  id: number
  title: string
  price: number
  description: string
  category: string
  image: string
  rating: {
    rate: number
    count: number
  }
}

const route = useRoute()
const router = useRouter()
const productId = route.params.id as string

const { data: product, pending, error } = await useFetch<Product>(
  `https://fakestoreapi.com/products/${productId}`
)

const productRating = computed(() => product.value?.rating.rate || 0)

const goBack = () => {
  router.push('/catalog')
}
</script>

<style scoped>
.product-detail-page {
  min-height: 100vh;
  background-color: #f5f7fa;
}

.el-header {
  background-color: white;
  padding: 20px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.page-header-title {
  font-size: 18px;
  font-weight: 600;
}

.loading-container,
.error-container {
  padding: 40px;
  text-align: center;
}

.product-image-card {
  margin-bottom: 20px;
}

.product-info-card {
  margin-bottom: 20px;
}

.card-header {
  display: flex;
  justify-content: flex-start;
  align-items: center;
}

.product-title {
  font-size: 28px;
  font-weight: 700;
  margin: 20px 0;
  line-height: 1.4;
}

.product-rating-section {
  display: flex;
  align-items: center;
  gap: 15px;
  margin: 20px 0;
}

.rating-count {
  font-size: 14px;
  color: #909399;
}

.product-price-section {
  margin: 30px 0;
}

.product-price-section :deep(.el-text) {
  font-size: 36px;
}

.product-description {
  margin: 30px 0;
}

.product-description h3 {
  font-size: 20px;
  margin-bottom: 15px;
  color: #303133;
}

.product-description p {
  font-size: 16px;
  line-height: 1.8;
  color: #606266;
}

.product-actions {
  margin-top: 30px;
}
</style>

