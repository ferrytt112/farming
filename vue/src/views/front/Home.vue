<template>
  <div class="home" v-if="refresh" :key="refresh">
    <front-header></front-header>
    <div class="main-content">
      <!-- 加载动画 -->
      <div class="loading-container" v-if="loading">
        <div class="loading-wrapper">
          <div class="loading-spinner">
            <div class="spinner-ring"></div>
            <div class="spinner-icon">
              <i class="el-icon-goods"></i>
            </div>
          </div>
          <div class="loading-text">
            <span>正在为您精选优质农产品</span>
            <div class="loading-dots">
              <span></span>
              <span></span>
              <span></span>
            </div>
          </div>
        </div>
      </div>

      <!-- 轮播图和公告区域 -->
      <div v-else>
        <div class="carousel-notice-section">
          <div class="carousel-wrapper">
            <front-carousel></front-carousel>
          </div>
          <div class="notice-wrapper">
            <front-notice></front-notice>
          </div>
        </div>
        
        <front-category></front-category>

        <!-- 推荐商品区域 -->
        <div class="section recommend-section">
          <div class="section-header">
            <div class="title-wrapper">
              <div class="title-icon-wrapper">
                <i class="el-icon-star-on"></i>
                <div class="icon-glow"></div>
              </div>
              <div class="title-content">
                <h2 class="section-title">
                  <span>为您推荐</span>
                  <div class="title-accent"></div>
                </h2>
                <div class="subtitle">精选优质好物，专属于您的个性化推荐</div>
              </div>
            </div>
            <div class="more-btn" @click="$router.push('/products')">
              <span>查看更多</span>
              <i class="el-icon-arrow-right"></i>
              <div class="btn-ripple"></div>
            </div>
          </div>
          
          <div class="product-grid">
            <div class="product-item" v-for="product in recommendProducts" :key="product.id">
              <product-card :product="product" @add-to-cart="handleAddToCart" @toggle-favorite="handleToggleFavorite"></product-card>
            </div>
          </div>
        </div>

        <!-- 新品上市区域 -->
        <div class="section new-products-section">
          <div class="section-header">
            <div class="title-wrapper">
              <div class="title-icon-wrapper new-icon">
                <i class="el-icon-goods"></i>
                <div class="icon-glow new-glow"></div>
                <div class="new-badge">NEW</div>
              </div>
              <div class="title-content">
                <h2 class="section-title">
                  <span>新品尝鲜</span>
                  <div class="title-accent new-accent"></div>
                </h2>
                <div class="subtitle">甄选时令新品，每日新鲜送达您家</div>
              </div>
            </div>
            <div class="more-btn new-more-btn" @click="$router.push('/products?type=new')">
              <span>查看更多</span>
              <i class="el-icon-arrow-right"></i>
              <div class="btn-ripple"></div>
            </div>
          </div>
          
          <div class="product-grid">
            <div class="product-item" v-for="product in newProducts" :key="product.id">
              <product-card :product="product" @add-to-cart="handleAddToCart" @toggle-favorite="handleToggleFavorite"></product-card>
            </div>
          </div>
        </div>
      </div>
    </div>
    <front-footer></front-footer>
  </div>
</template>

<script>
import FrontHeader from '@/components/front/FrontHeader.vue'
import FrontFooter from '@/components/front/FrontFooter.vue'
import FrontCarousel from '@/components/front/FrontCarousel.vue'
import FrontCategory from '@/components/front/FrontCategory.vue'
import ProductCard from '@/components/front/ProductCard.vue'
import FrontNotice from '@/components/front/FrontNotice.vue'
import Request from '@/utils/request'

export default {
  name: 'Home',
  components: {
    FrontHeader,
    FrontFooter,
    FrontCarousel,
    FrontCategory,
    ProductCard,
    FrontNotice
  },
  data() {
    return {
      recommendProducts: [],
      newProducts: [],
      isLoggedIn: false,
      refresh: true,
      loading: true
    }
  },
  computed: {
   
  },
  methods: {
    // 修改 checkLoginStatus 方法
    checkLoginStatus() {
      const token = localStorage.getItem('token');
      const userStr = localStorage.getItem('frontUser');
      
      if (token && userStr) {
        try {
          const user = JSON.parse(userStr);
       
          // 检查用户角色，如果不是 USER 则注销
          if (user.role !== 'USER') {
            this.logout();
            this.$message.warning('请使用普通用户账号访问');
            return;
          }
          this.isLoggedIn = true;
        } catch (error) {
          this.logout();
        }
      } else {
        this.isLoggedIn = false;
      }
    },

    // 修改 logout 方法
    logout() {
      localStorage.removeItem('token');
      localStorage.removeItem('frontUser');
      this.isLoggedIn = false;
      // 强制刷新整个页面
      window.location.reload()
   
    },

    // 获取推荐商品
    async getRecommendProducts() {
      try {
        this.loading = true; // 开始加载
        // 重新检查登录状态
        this.checkLoginStatus();
        
        let products = [];
        
        if (!this.isLoggedIn) {
          // 未登录状态 - 获取随机排序的前8条商品
          const res = await Request.get('/product/page?status=1&size=8');
          if (res.code === '0') {
            products = res.data.records || res.data;
            // 随机排序
            products = products.sort(() => Math.random() - 0.5);
          }
        } else {
          // 登录状态 - 获取个性化推荐
          const userStr = localStorage.getItem('frontUser');
          if (!userStr) {
            throw new Error('User info not found');
          }
          const userId = JSON.parse(userStr).id;
          const res = await Request.get(`/recommend/user/${userId}`);
          if (res.code === '0') {
            products = res.data.records || res.data;
          }
          
          // 获取收藏状态
          try {
            const favRes = await Request.get(`/favorite/user/${userId}`);
            if (favRes.code === '0') {
              const favorites = favRes.data;
              products = products.map(product => ({
                ...product,
                isFavorite: favorites.some(f => f.productId === product.id && f.status === 1)
              }));
            }
          } catch (error) {
            console.error('获取收藏状态失败:', error);
            products = products.map(product => ({
              ...product,
              isFavorite: false
            }));
          }
        }

        // 设置推荐商品
        this.recommendProducts = products.map(product => ({
          ...product,
          isFavorite: product.isFavorite || false
        }));

      } catch (error) {
        console.error('获取推荐商品失败:', error);
        // 如果获取失败，回退到未登录状态的推荐
        this.isLoggedIn = false;
        this.getRecommendProducts();
      } finally {
        // 结束加载
        setTimeout(() => {
          this.loading = false;
        }, 500);
      }
    },
    // 获取新品
    async getNewProducts() {
      try {
        const res = await Request.get('/product/page?status=1&sort=updatedAt,desc&size=4')
        if (res.code === '0') {
          this.newProducts = res.data.records.map(product => ({
            ...product,
            isFavorite: false
          }))
        }
      } catch (error) {
        console.error('获取新品失败:', error)
      }
    },
    // 添加到购物车
    handleAddToCart(product) {
      this.$message({
        type: 'success',
        message: '已添加到购物车'
      })
    },
    // 切换收藏状态
    async handleToggleFavorite({ product, status }) {
      // 更新本地数据
      const targetProduct = this.recommendProducts.find(p => p.id === product.id)
      if (targetProduct) {
        targetProduct.isFavorite = status === 1
      }
      
      // 同时更新新品列表中的收藏状态
      const newProduct = this.newProducts.find(p => p.id === product.id)
      if (newProduct) {
        newProduct.isFavorite = status === 1
      }
    },
    
    // 添加性能优化方法
    preloadCriticalResources() {
      // 预加载产品图片
      this.recommendProducts.concat(this.newProducts).forEach(product => {
        if (product.imageUrl) {
          const img = new Image();
          const src = product.imageUrl.startsWith('http') 
            ? product.imageUrl 
            : `/api${product.imageUrl}`;
          img.src = src;
        }
      });
    }
  },
  created() {
    // 添加登录状态检查
    this.checkLoginStatus();
    this.getRecommendProducts();
    this.getNewProducts();
  },
  mounted() {
    const userStr = localStorage.getItem('frontUser');
    if (userStr) {
      this.isLoggedIn = true;
    }
    
    // 性能优化：预加载关键资源
    this.$nextTick(() => {
      this.preloadCriticalResources();
    });
  }
}
</script>

<style scoped>
.home {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #ffffff 0%, #f8faf5 50%, #f0f9f0 100%);
  position: relative;
  overflow-x: hidden;
}

.home::before {
  content: '';
  position: fixed;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle at 30% 20%, rgba(103, 194, 58, 0.03) 0%, transparent 50%),
              radial-gradient(circle at 70% 80%, rgba(255, 107, 129, 0.02) 0%, transparent 50%);
  z-index: -1;
  animation: backgroundFloat 20s ease-in-out infinite;
}

@keyframes backgroundFloat {
  0%, 100% { transform: translate(0, 0) rotate(0deg); }
  33% { transform: translate(-20px, -10px) rotate(1deg); }
  66% { transform: translate(10px, -20px) rotate(-1deg); }
}
.main-content {
  flex: 1;
  padding: 20px;
  max-width: 1400px;
  margin: 0 auto;
  width: 100%;
  box-sizing: border-box;
  position: relative;
  z-index: 1;
}
.section {
  margin: 32px 0;
  position: relative;
}

.recommend-section {
  padding: 30px 20px;
  background: linear-gradient(135deg, #f8faf5 0%, #ffffff 50%, #f0f9f0 100%);
  border-radius: 24px;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.06);
  position: relative;
  overflow: hidden;
  animation: slideInFromLeft 0.8s ease-out 0.3s both;
  border: 1px solid rgba(103, 194, 58, 0.1);
}

@keyframes slideInFromLeft {
  from {
    opacity: 0;
    transform: translateX(-30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.recommend-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 6px;
  background: linear-gradient(to right, #E5EB94, #85ce61);
  border-radius: 3px 3px 0 0;
}

.recommend-section::after {
  content: '';
  position: absolute;
  inset: 0;
  background-image: 
    radial-gradient(circle at 10% 10%, rgba(103, 194, 58, 0.05) 0%, transparent 50%),
    radial-gradient(circle at 90% 90%, rgba(103, 194, 58, 0.05) 0%, transparent 50%);
  z-index: 0;
}

.section::before {
  content: '';
  position: absolute;
  inset: -16px;
  background: 
    radial-gradient(circle at 0% 0%, rgba(103, 194, 58, 0.03) 0%, transparent 50%),
    radial-gradient(circle at 100% 100%, rgba(103, 194, 58, 0.03) 0%, transparent 50%);
  z-index: -1;
  border-radius: 24px;
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
  position: relative;
  z-index: 1;
}

.title-wrapper {
  position: relative;
  display: flex;
  align-items: center;
  gap: 16px;
}

.title-icon-wrapper {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: linear-gradient(135deg, #E5EB94, #85ce61);
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 12px rgba(103, 194, 58, 0.2);
  position: relative;
  transition: all 0.3s ease;
  animation: iconPulse 3s ease-in-out infinite;
}

.title-icon-wrapper:hover {
  transform: translateY(-2px) scale(1.05);
  box-shadow: 0 8px 20px rgba(103, 194, 58, 0.3);
}

@keyframes iconPulse {
  0%, 100% { box-shadow: 0 4px 12px rgba(103, 194, 58, 0.2); }
  50% { box-shadow: 0 4px 12px rgba(103, 194, 58, 0.4), 0 0 20px rgba(103, 194, 58, 0.1); }
}

.icon-glow {
  position: absolute;
  top: -2px;
  left: -2px;
  right: -2px;
  bottom: -2px;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(103, 194, 58, 0.3), rgba(133, 206, 97, 0.3));
  opacity: 0;
  transition: opacity 0.3s ease;
  z-index: -1;
}

.title-icon-wrapper:hover .icon-glow {
  opacity: 1;
  animation: glowPulse 1.5s ease-in-out infinite;
}

@keyframes glowPulse {
  0%, 100% { transform: scale(1); opacity: 0.3; }
  50% { transform: scale(1.2); opacity: 0.6; }
}

.title-icon-wrapper i {
  color: white;
  font-size: 24px;
}

.title-content {
  display: flex;
  flex-direction: column;
}

.section-title {
  margin: 0;
  font-size: 24px;
  font-weight: 600;
  color: #333;
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  gap: 12px;
}

.section-title span {
  position: relative;
  display: inline-block;
}

.title-accent {
  position: absolute;
  bottom: -4px;
  left: 0;
  height: 3px;
  width: 0;
  background: linear-gradient(90deg, #E5EB94, #85ce61);
  border-radius: 2px;
  transition: width 0.8s ease;
  animation: accentGrow 2s ease-in-out 0.5s forwards;
}

.new-accent {
  background: linear-gradient(90deg, #ff4757, #ff6b81);
}

@keyframes accentGrow {
  from { width: 0; }
  to { width: 100%; }
}

.section-title i {
  color: #E5EB94;
  font-size: 22px;
}

.title-line {
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 100%;
  height: 8px;
  background: rgba(103, 194, 58, 0.2);
  border-radius: 4px;
  z-index: 0;
}

.subtitle {
  font-size: 14px;
  color: #909399;
  margin-top: 4px;
}

.more-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  border-radius: 20px;
  background: linear-gradient(135deg,
    rgba(103, 194, 58, 0.1),
    rgba(103, 194, 58, 0.15)
  );
  color: #E5EB94;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  border: 1px solid rgba(103, 194, 58, 0.2);
}

.new-more-btn {
  background: linear-gradient(135deg,
    rgba(255, 71, 87, 0.1),
    rgba(255, 107, 129, 0.15)
  );
  color: #ff4757;
  border: 1px solid rgba(255, 71, 87, 0.2);
}

.btn-ripple {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 0;
  height: 0;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.4);
  transform: translate(-50%, -50%);
  transition: width 0.3s ease, height 0.3s ease;
}

.more-btn:active .btn-ripple {
  width: 120px;
  height: 120px;
}

.more-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(135deg,
    rgba(103, 194, 58, 0.15),
    rgba(103, 194, 58, 0.2)
  );
  opacity: 0;
  transition: opacity 0.3s ease;
}

.more-btn:hover {
  transform: translateX(4px);
}

.more-btn:hover::before {
  opacity: 1;
}

.more-btn i {
  font-size: 14px;
  transition: transform 0.3s ease;
  position: relative;
  z-index: 1;
}

.more-btn span {
  position: relative;
  z-index: 1;
}

.more-btn:hover i {
  transform: translateX(2px);
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24px;
  position: relative;
  z-index: 1;
}

.product-item {
  animation: fadeInUp 0.8s ease forwards;
  opacity: 0;
  transform: translateY(30px);
  transition: transform 0.3s ease;
}

.product-item:hover {
  transform: translateY(-5px);
}

.product-item:nth-child(1) { animation-delay: 0.1s; }
.product-item:nth-child(2) { animation-delay: 0.2s; }
.product-item:nth-child(3) { animation-delay: 0.3s; }
.product-item:nth-child(4) { animation-delay: 0.4s; }
.product-item:nth-child(5) { animation-delay: 0.5s; }
.product-item:nth-child(6) { animation-delay: 0.6s; }
.product-item:nth-child(7) { animation-delay: 0.7s; }
.product-item:nth-child(8) { animation-delay: 0.8s; }

@keyframes fadeInUp {
  0% {
    opacity: 0;
    transform: translateY(30px) scale(0.95);
  }
  50% {
    opacity: 0.8;
    transform: translateY(-5px) scale(1.02);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

@media (max-width: 1200px) {
  .main-content {
    padding: 16px;
  }
  
  .section-title {
    font-size: 20px;
  }
  
  .section-title i {
    font-size: 20px;
  }
  
  .product-grid {
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
  }
}

@media (max-width: 768px) {
  .section {
    margin: 24px 0;
  }
  
  .recommend-section, .new-products-section {
    padding: 24px 16px;
    border-radius: 20px;
  }
  
  .section-title {
    font-size: 18px;
  }
  
  .title-icon-wrapper {
    width: 40px;
    height: 40px;
  }
  
  .title-icon-wrapper i {
    font-size: 20px;
  }
  
  .title-wrapper {
    gap: 12px;
  }
  
  .subtitle {
    font-size: 13px;
  }
  
  .product-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 16px;
  }
  
  .new-badge {
    font-size: 7px;
    padding: 1px 3px;
    top: -6px;
    right: -6px;
  }
  
  .loading-container {
    margin: 16px 0;
    min-height: 300px;
  }
  
  .loading-spinner {
    width: 60px;
    height: 60px;
  }
  
  .spinner-icon {
    font-size: 24px;
  }
}

@media (max-width: 480px) {
  .home::before {
    animation: none; /* 禁用复杂动画以提高性能 */
  }
  
  .product-grid {
    grid-template-columns: 1fr;
    gap: 16px;
  }
  
  .title-content {
    max-width: 160px;
  }
  
  .section-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 16px;
  }
  
  .more-btn {
    align-self: flex-end;
  }
  
  .loading-text span {
    font-size: 14px;
  }
  
  .main-content {
    padding: 16px;
  }
}

.carousel-notice-section {
  display: flex;
  gap: 24px;
  margin: 20px 0 40px;
  height: 380px;
  animation: slideInFromTop 0.8s ease-out;
}

.carousel-wrapper {
  flex: 3;
  min-width: 0;
  height: 100%;
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 12px 32px rgba(0, 0, 0, 0.1);
  transition: all 0.3s ease;
  position: relative;
}

.carousel-wrapper::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  border-radius: 16px;
  background: linear-gradient(45deg, transparent 48%, rgba(255, 255, 255, 0.1) 50%, transparent 52%);
  z-index: 1;
  pointer-events: none;
}

.carousel-wrapper:hover {
  transform: translateY(-4px);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
}

.notice-wrapper {
  flex: 1;
  min-width: 320px;
  max-width: 380px;
  height: 100%;
  animation: slideInFromRight 0.8s ease-out 0.2s both;
}

@keyframes slideInFromTop {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideInFromRight {
  from {
    opacity: 0;
    transform: translateX(20px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@media (max-width: 1200px) {
  .carousel-notice-section {
    flex-direction: column;
    gap: 20px;
    height: auto;
    margin-bottom: 30px;
  }
  
  .carousel-wrapper {
    height: 320px;
  }
  
  .notice-wrapper {
    max-width: none;
    height: 320px;
  }
}

@media (max-width: 768px) {
  .carousel-notice-section {
    gap: 16px;
    margin-bottom: 24px;
  }
  
  .carousel-wrapper {
    height: 240px;
  }
  
  .notice-wrapper {
    height: 280px;
  }
}

/* 加载动画样式 */
.loading-container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  min-height: 500px;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.9), rgba(248, 250, 245, 0.9));
  border-radius: 20px;
  margin: 20px 0;
  position: relative;
  overflow: hidden;
}

.loading-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  z-index: 2;
}

.loading-spinner {
  position: relative;
  width: 80px;
  height: 80px;
  margin-bottom: 24px;
}

.spinner-ring {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border: 3px solid rgba(103, 194, 58, 0.1);
  border-top: 3px solid #E5EB94;
  border-radius: 50%;
  animation: spinRotate 1s linear infinite;
}

.spinner-icon {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 32px;
  color: #E5EB94;
  animation: iconFloat 2s ease-in-out infinite;
}

@keyframes spinRotate {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

@keyframes iconFloat {
  0%, 100% { transform: translate(-50%, -50%) scale(1); }
  50% { transform: translate(-50%, -50%) scale(1.1); }
}

.loading-text {
  text-align: center;
  color: #606266;
}

.loading-text span {
  font-size: 16px;
  font-weight: 500;
  display: block;
  margin-bottom: 8px;
}

.loading-dots {
  display: flex;
  gap: 4px;
  justify-content: center;
}

.loading-dots span {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #E5EB94;
  animation: dotPulse 1.4s ease-in-out infinite;
  margin: 0;
}

.loading-dots span:nth-child(1) { animation-delay: 0s; }
.loading-dots span:nth-child(2) { animation-delay: 0.2s; }
.loading-dots span:nth-child(3) { animation-delay: 0.4s; }

@keyframes dotPulse {
  0%, 80%, 100% { opacity: 0.3; transform: scale(0.8); }
  40% { opacity: 1; transform: scale(1.2); }
}

.new-products-section {
  padding: 30px 20px;
  background: linear-gradient(135deg, #ffffff 0%, #fff5f5 50%, #f8faf5 100%);
  border-radius: 24px;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.06);
  position: relative;
  overflow: hidden;
  margin-top: 40px;
  animation: slideInFromRight 0.8s ease-out 0.5s both;
  border: 1px solid rgba(255, 71, 87, 0.1);
}

@keyframes slideInFromRight {
  from {
    opacity: 0;
    transform: translateX(30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.new-products-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 6px;
  background: linear-gradient(to right, #ff6b81, #ff4757);
  border-radius: 3px 3px 0 0;
}

.new-products-section::after {
  content: '';
  position: absolute;
  inset: 0;
  background-image: 
    radial-gradient(circle at 90% 10%, rgba(255, 107, 129, 0.05) 0%, transparent 50%),
    radial-gradient(circle at 10% 90%, rgba(255, 107, 129, 0.05) 0%, transparent 50%);
  z-index: 0;
}

.new-icon {
  background: linear-gradient(135deg, #ff4757, #ff6b81);
  box-shadow: 0 4px 12px rgba(255, 71, 87, 0.2);
  position: relative;
}

.new-glow {
  background: linear-gradient(135deg, rgba(255, 71, 87, 0.3), rgba(255, 107, 129, 0.3));
}

.new-badge {
  position: absolute;
  top: -8px;
  right: -8px;
  background: linear-gradient(45deg, #ff4757, #ff6b81);
  color: white;
  font-size: 8px;
  font-weight: 700;
  padding: 2px 4px;
  border-radius: 6px;
  line-height: 1;
  box-shadow: 0 2px 6px rgba(255, 71, 87, 0.3);
  animation: badgePulse 2s ease-in-out infinite;
}

@keyframes badgePulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.1); box-shadow: 0 2px 12px rgba(255, 71, 87, 0.5); }
}

@media (max-width: 768px) {
  .new-products-section {
    padding: 24px 16px;
    margin-top: 30px;
  }
}

/* 无障碍性优化 */
@media (prefers-reduced-motion: reduce) {
  .home::before,
  .title-icon-wrapper,
  .icon-glow,
  .product-item,
  .carousel-wrapper,
  .recommend-section,
  .new-products-section,
  .loading-spinner,
  .spinner-ring,
  .spinner-icon,
  .loading-dots span {
    animation: none !important;
    transition: opacity 0.2s ease !important;
  }
  
  .product-item {
    opacity: 1;
    transform: none;
  }
}

/* 高对比度模式支持 */
@media (prefers-contrast: high) {
  .section-title {
    color: #000;
  }
  
  .subtitle {
    color: #333;
  }
  
  .more-btn {
    border: 2px solid currentColor;
  }
}

/* 深色主题支持 */
@media (prefers-color-scheme: dark) {
  .home {
    background: linear-gradient(135deg, #1a1a1a 0%, #2d2d2d 50%, #1e2d1e 100%);
  }
  
  .recommend-section,
  .new-products-section {
    background: linear-gradient(135deg, #2d2d2d 0%, #3a3a3a 50%, #2d3a2d 100%);
    color: #e0e0e0;
  }
  
  .section-title {
    color: #e0e0e0;
  }
  
  .subtitle {
    color: #b0b0b0;
  }
}

/* 性能优化 - 使用 transform 替代其他属性 */
.optimized-animation {
  will-change: transform, opacity;
}

.product-item,
.carousel-wrapper,
.recommend-section,
.new-products-section {
  will-change: transform;
}
</style> 