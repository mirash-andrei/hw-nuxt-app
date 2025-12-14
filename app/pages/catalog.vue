<template>
  <div class="catalog-page">
    <el-container>
      <el-header>
        <h1>Каталог товаров</h1>
      </el-header>
      <el-main>
        <div v-if="pending" class="loading-container">
          <el-skeleton :rows="8" animated />
        </div>
        
        <div v-else-if="error" class="error-container">
          <el-alert
            title="Ошибка загрузки"
            :description="error.message"
            type="error"
            show-icon
            :closable="false"
          />
        </div>

        <div v-else>
          <el-row :gutter="20">
            <el-col
              v-for="product in products"
              :key="product.id"
              :xs="24"
              :sm="12"
              :md="8"
              :lg="6"
              style="margin-bottom: 20px"
            >
              <el-card
                :body-style="{ padding: '0px' }"
                shadow="hover"
                class="product-card"
                @click="goToProduct(product.id)"
              >
                <div class="product-image">
                  <el-image
                    :src="product.image"
                    :alt="product.title"
                    fit="cover"
                    style="width: 100%; height: 250px"
                    lazy
                  />
                </div>
                <div style="padding: 14px">
                  <el-tag type="info" size="small" style="margin-bottom: 8px">
                    {{ product.category }}
                  </el-tag>
                  <h3 class="product-title">{{ product.title }}</h3>
                  <div class="product-price">
                    <el-text type="primary" size="large" tag="strong">
                      ${{ product.price }}
                    </el-text>
                  </div>
                  <div class="product-rating">
                    <el-rate
                      v-model="product.rating.rate"
                      disabled
                      show-score
                      text-color="#ff9900"
                      score-template="{value}"
                    />
                    <span class="rating-count">({{ product.rating.count }})</span>
                  </div>
                  <el-button
                    type="primary"
                    style="width: 100%; margin-top: 10px"
                    @click.stop="goToProduct(product.id)"
                  >
                    Подробнее
                  </el-button>
                </div>
              </el-card>
            </el-col>
          </el-row>
        </div>
      </el-main>
    </el-container>
  </div>
</template>

<script setup lang="ts">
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

const router = useRouter()

const { data: products, pending, error } = await useFetch<Product[]>(
  'https://fakestoreapi.com/products'
)

const goToProduct = (id: number) => {
  router.push(`/products/${id}`)
}
</script>

<style scoped>
.catalog-page {
  min-height: 100vh;
  background-color: #f5f7fa;
}

.el-header {
  background-color: #409eff;
  color: white;
  text-align: center;
  line-height: 60px;
}

.loading-container,
.error-container {
  padding: 40px;
}

.product-card {
  cursor: pointer;
  transition: transform 0.3s;
  height: 100%;
}

.product-card:hover {
  transform: translateY(-5px);
}

.product-image {
  overflow: hidden;
  background-color: #f0f0f0;
}

.product-title {
  font-size: 16px;
  font-weight: 600;
  margin: 8px 0;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  min-height: 48px;
}

.product-price {
  margin: 10px 0;
}

.product-rating {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 8px;
}

.rating-count {
  font-size: 12px;
  color: #909399;
}
</style>

