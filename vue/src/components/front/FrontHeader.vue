<template>
  <div class="front-header">
    <!-- 动态背景装饰 -->
    <div class="header-bg-decoration">
      <div class="bg-particles">
        <div v-for="n in 12" :key="n" class="particle" :style="getParticleStyle()"></div>
      </div>
    </div>

    <div class="header-container">
      <!-- Logo区域 -->
      <div class="logo-area" @click="$router.push('/')">
        <div class="logo-wrapper">
          <div class="logo-icon">
            <i class="fas fa-leaf"></i>
            <div class="logo-accent"></div>
          </div>
          <div class="logo-text">
            <span class="brand-name">农产品销售平台</span>
            <span class="brand-subtitle">Fresh & Natural</span>
          </div>
        </div>
      </div>

      <!-- 导航菜单 -->
      <div class="nav-section">
        <nav class="nav-menu">
          <div 
            v-for="item in navItems" 
            :key="item.path"
            :class="['nav-item', { 'active': isActiveRoute(item.path) }]"
            @click.stop="navigateTo(item.path)"
          >
            <div class="nav-content" @click.stop="navigateTo(item.path)">
              <i :class="item.icon"></i>
              <span class="nav-text">{{ item.name }}</span>
              <div class="nav-indicator"></div>
            </div>
          </div>
        </nav>
      </div>

      <!-- 移动端导航按钮 -->
      <div class="mobile-nav-btn" @click="toggleMobileNav">
        <i class="fas fa-bars"></i>
      </div>

      <!-- 移动端导航菜单 -->
      <div v-if="showMobileNav" class="mobile-nav-overlay" @click="closeMobileNav">
        <div class="mobile-nav-menu" @click.stop>
          <div class="mobile-nav-header">
            <span>导航菜单</span>
            <i class="fas fa-times" @click="closeMobileNav"></i>
          </div>
          <div class="mobile-nav-items">
            <div 
              v-for="item in navItems" 
              :key="item.path"
              :class="['mobile-nav-item', { 'active': isActiveRoute(item.path) }]"
              @click="navigateToMobile(item.path)"
            >
              <i :class="item.icon"></i>
              <span>{{ item.name }}</span>
              <i class="fas fa-chevron-right"></i>
            </div>
          </div>
        </div>
      </div>

      <!-- 右侧功能区 -->
      <div class="right-section">
        <!-- 搜索框 -->
        <div class="search-container">
          <div class="search-box">
            <input 
              v-model="searchKey" 
              @keyup.enter="handleSearch"
              @focus="searchFocused = true"
              @blur="hideSuggestions"
              placeholder="搜索商品、资讯..."
              class="search-input"
            />
            <i class="fas fa-search search-icon"></i>
            <div class="search-effects">
              <div class="search-glow"></div>
            </div>
          </div>
          
          <!-- 搜索建议 -->
          <div v-if="searchFocused && searchSuggestions.length > 0" class="search-suggestions">
            <div class="suggestions-header">
              <i class="fas fa-clock"></i>
              <span>热门搜索</span>
            </div>
            <div 
              v-for="suggestion in searchSuggestions" 
              :key="suggestion"
              @click="selectSearchSuggestion(suggestion)"
              class="suggestion-item"
            >
              <i class="fas fa-search"></i>
              <span>{{ suggestion }}</span>
            </div>
          </div>
        </div>

        <!-- 快捷操作 -->
        <div class="quick-actions">
          <!-- 购物车快捷入口 -->
          <div class="cart-quick" @click="$router.push('/cart')" v-if="cartCount > 0">
            <div class="cart-icon">
              <i class="fas fa-shopping-cart"></i>
              <span class="cart-badge">{{ cartCount }}</span>
            </div>
          </div>

          <!-- 收藏快捷入口 -->
          <div class="favorite-quick" @click="goToFavorite" v-if="isLoggedIn">
            <i class="fas fa-heart"></i>
          </div>
        </div>

        <!-- 用户操作区 -->
        <div class="user-actions">
          <!-- 未登录状态 -->
          <template v-if="!isLoggedIn">
            <el-button class="login-btn" @click="goToLogin">
              <i class="fas fa-user"></i>
              <span>登录</span>
              <div class="btn-glow"></div>
            </el-button>
          </template>
          
          <!-- 已登录状态 -->
          <template v-else>
            <el-dropdown trigger="click" class="user-dropdown">
              <div class="user-profile">
                <div class="avatar-wrapper">
                  <div class="user-avatar">
                    <i class="fas fa-user"></i>
                  </div>
                  <div class="online-indicator"></div>
                </div>
                <div class="user-details">
                  <span class="username">{{ userInfo.username }}</span>
                  <span class="user-role">用户</span>
                </div>
                <i class="fas fa-chevron-down dropdown-arrow"></i>
              </div>
              
              <el-dropdown-menu slot="dropdown" class="user-menu">
                <el-dropdown-item @click.native="goToUserCenter" class="menu-item">
                  <div class="item-content">
                    <i class="fas fa-user-circle"></i>
                    <span>个人中心</span>
                    <i class="fas fa-arrow-right item-arrow"></i>
                  </div>
                </el-dropdown-item>
                
                <el-dropdown-item @click.native="goToFavorite" class="menu-item">
                  <div class="item-content">
                    <i class="fas fa-heart"></i>
                    <span>我的收藏</span>
                    <i class="fas fa-arrow-right item-arrow"></i>
                  </div>
                </el-dropdown-item>
                
                <el-dropdown-item @click.native="$router.push('/order')" class="menu-item">
                  <div class="item-content">
                    <i class="fas fa-file-invoice"></i>
                    <span>我的订单</span>
                    <i class="fas fa-arrow-right item-arrow"></i>
                  </div>
                </el-dropdown-item>
                
                <div class="menu-divider"></div>
                
                <el-dropdown-item @click.native="logout" class="menu-item logout-item">
                  <div class="item-content">
                    <i class="fas fa-sign-out-alt"></i>
                    <span>退出登录</span>
                    <i class="fas fa-arrow-right item-arrow"></i>
                  </div>
                </el-dropdown-item>
              </el-dropdown-menu>
            </el-dropdown>
          </template>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import router from '@/router';

export default {
  name: 'FrontHeader',
  data() {
    return {
      searchKey: '',
      isLoggedIn: false,
      userInfo: {},
      searchFocused: false,
      cartCount: 0,
      showMobileNav: false,
      searchSuggestions: [
        '新鲜蔬菜', '有机水果', '农业技术', '种植方法', '病虫害防治'
      ],
      navItems: [
        { path: '/', name: '首页', icon: 'fas fa-home' },
        { path: '/products', name: '全部商品', icon: 'fas fa-shopping-bag' },
        { path: '/cart', name: '购物车', icon: 'fas fa-shopping-cart' },
        { path: '/order', name: '我的订单', icon: 'fas fa-file-invoice' },
        { path: '/articles', name: '农业资讯', icon: 'fas fa-newspaper' }
      ]
    }
  },
  created() {
    this.checkLoginStatus();
    this.updateCartCount();
  },
  mounted() {
    // 监听购物车变化
    window.addEventListener('cartUpdated', this.updateCartCount);
  },
  beforeDestroy() {
    window.removeEventListener('cartUpdated', this.updateCartCount);
  },
  methods: {
    // 生成粒子样式
    getParticleStyle() {
      return {
        left: Math.random() * 100 + '%',
        animationDelay: Math.random() * 20 + 's',
        animationDuration: (10 + Math.random() * 20) + 's',
        width: (2 + Math.random() * 4) + 'px',
        height: (2 + Math.random() * 4) + 'px'
      }
    },

    // 检查登录状态
    checkLoginStatus() {
      const userInfo = localStorage.getItem('frontUser');
      if (userInfo) {
        this.isLoggedIn = true;
        this.userInfo = JSON.parse(userInfo);
      }
    },

    // 更新购物车数量
    async updateCartCount() {
      if (!this.isLoggedIn || !this.userInfo.id) {
        this.cartCount = 0;
        return;
      }
      
      try {
        // 这里需要根据实际API调用
        const cartItems = JSON.parse(localStorage.getItem('cartItems') || '[]');
        this.cartCount = cartItems.length;
      } catch (error) {
        console.error('获取购物车数量失败:', error);
        this.cartCount = 0;
      }
    },

    // 导航到指定路径
    navigateTo(path) {
      try {
        if (this.$route.path !== path) {
          this.$router.push(path);
        }
      } catch (error) {
        console.error('路由跳转失败:', error);
        this.$message.error('页面跳转失败');
      }
    },

    // 检查路由是否活跃
    isActiveRoute(path) {
      if (path === '/') {
        return this.$route.path === '/';
      }
      return this.$route.path.startsWith(path);
    },

    // 选择搜索建议
    selectSearchSuggestion(suggestion) {
      this.searchKey = suggestion;
      this.searchFocused = false;
      this.handleSearch();
    },

    // 隐藏搜索建议（延迟执行以允许点击）
    hideSuggestions() {
      setTimeout(() => {
        this.searchFocused = false;
      }, 200);
    },

    // 切换移动端导航显示状态
    toggleMobileNav() {
      this.showMobileNav = !this.showMobileNav;
    },

    // 关闭移动端导航
    closeMobileNav() {
      this.showMobileNav = false;
    },

    // 移动端导航跳转
    navigateToMobile(path) {
      this.closeMobileNav();
      this.navigateTo(path);
    },
    goToLogin() {
      this.$router.push('/login')
    },
    goToUserCenter() {
      this.$router.push('/user-center')
    },
    goToFavorite() {
      if (!this.isLoggedIn) {
        this.$message.warning('请先登录')
        this.$router.push('/login')
        return
      }
      this.$router.push('/favorite')
    },
    logout() {
      localStorage.removeItem('token');
      localStorage.removeItem('frontUser');
      this.isLoggedIn = false;
      this.userInfo = {};
      this.$message.success('已退出登录');
      this.$router.push('/');
      window.location.reload()
    },
    handleSearch() {
      if (!this.searchKey.trim()) {
        this.$message({
          type: 'warning',
          message: '请输入搜索关键词'
        })
        return
      }

      this.$router.push({
        path: '/search',
        query: {
          keyword: this.searchKey.trim()
        }
      })

      this.searchKey = ''
    },
    goToAdmin() {
      // 检查是否已登录
      const userMenuList = localStorage.getItem('userMenuList');
      const backUser = localStorage.getItem('backUser');
      if (!userMenuList || !backUser) {
        this.$message.warning('请先登录');
        this.$router.push('/login');
        return;
      }
      
      this.$router.push('/showView');
    }
  },
  computed: {
    activePath() {
      return this.$router.currentRoute.fullPath;
    }
  }
}
</script>

<style scoped>
/* 基础样式 */
.front-header {
  position: sticky;
  top: 0;
  z-index: 1000;
  height: 80px;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.06);
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  overflow: hidden;
  position: relative;
}

/* 动态背景装饰 */
.header-bg-decoration {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    90deg,
    rgba(103, 194, 58, 0.02) 0%,
    rgba(133, 206, 97, 0.03) 25%,
    rgba(170, 213, 134, 0.02) 50%,
    rgba(103, 194, 58, 0.03) 75%,
    rgba(76, 175, 80, 0.02) 100%
  );
  animation: headerGradient 15s ease-in-out infinite;
  z-index: -1;
}

.bg-particles {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  overflow: hidden;
}

.particle {
  position: absolute;
  background: rgba(103, 194, 58, 0.1);
  border-radius: 50%;
  animation: particleFloat infinite linear;
}

/* 主容器 */
.header-container {
  max-width: 1500px;
  margin: 0 auto;
  padding: 0 32px;
  height: 100%;
  display: flex;
  align-items: center;
  gap: 40px;
  position: relative;
  z-index: 1;
}

/* Logo区域 */
.logo-area {
  cursor: pointer;
  transition: all 0.4s ease;
}

.logo-area:hover {
  transform: translateY(-2px);
}

.logo-wrapper {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 8px 16px;
  border-radius: 20px;
  background: rgba(103, 194, 58, 0.08);
  border: 1px solid rgba(103, 194, 58, 0.1);
  transition: all 0.4s ease;
  position: relative;
  overflow: hidden;
}

.logo-wrapper::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(255, 255, 255, 0.4) 0%, transparent 70%);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.logo-area:hover .logo-wrapper {
  background: rgba(103, 194, 58, 0.15);
  box-shadow: 0 8px 25px rgba(103, 194, 58, 0.2);
}

.logo-area:hover .logo-wrapper::before {
  opacity: 1;
}

.logo-icon {
  position: relative;
  width: 45px;
  height: 45px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #E5EB94, #85ce61);
  border-radius: 12px;
  color: white;
  font-size: 20px;
  animation: logoFloat 6s ease-in-out infinite;
}

.logo-accent {
  position: absolute;
  top: -2px;
  right: -2px;
  width: 12px;
  height: 12px;
  background: linear-gradient(45deg, #ffd700, #ffed4e);
  border-radius: 50%;
  animation: accentPulse 2s ease-in-out infinite;
}

.logo-text {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.brand-name {
  font-size: 20px;
  font-weight: 700;
  color: #2c3e50;
  background: linear-gradient(135deg, #2c3e50, #E5EB94);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.brand-subtitle {
  font-size: 12px;
  color: #E5EB94;
  font-weight: 500;
  opacity: 0.8;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* 导航区域 */
.nav-section {
  flex: 1;
  display: flex;
  justify-content: center;
}

.nav-menu {
  display: flex;
  align-items: center;
  gap: 8px;
  background: rgba(255, 255, 255, 0.5);
  padding: 8px;
  border-radius: 50px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.nav-item {
  position: relative;
  cursor: pointer;
  transition: all 0.3s ease;
  pointer-events: auto;
  z-index: 10;
}

.nav-content {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 20px;
  border-radius: 25px;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  pointer-events: auto;
  cursor: pointer;
}

.nav-item:hover .nav-content {
  background: rgba(103, 194, 58, 0.1);
  transform: translateY(-2px);
}

.nav-item.active .nav-content {
  background: linear-gradient(135deg, #E5EB94, #85ce61);
  color: white;
  box-shadow: 0 4px 15px rgba(103, 194, 58, 0.3);
}

.nav-content i {
  font-size: 16px;
  transition: all 0.3s ease;
}

.nav-text {
  font-size: 14px;
  font-weight: 500;
  transition: all 0.3s ease;
}

.nav-item:hover .nav-content i,
.nav-item:hover .nav-text {
  color: #E5EB94;
}

.nav-item.active .nav-content i,
.nav-item.active .nav-text {
  color: white;
}

.nav-indicator {
  position: absolute;
  bottom: -2px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 3px;
  background: linear-gradient(90deg, #E5EB94, #85ce61);
  border-radius: 3px;
  transition: width 0.3s ease;
}

.nav-item.active .nav-indicator {
  width: 60%;
}

/* 右侧功能区 */
.right-section {
  display: flex;
  align-items: center;
  gap: 20px;
}

/* 搜索区域 */
.search-container {
  position: relative;
  width: 280px;
}

.search-box {
  position: relative;
  width: 100%;
}

.search-input {
  width: 100%;
  height: 42px;
  padding: 0 20px 0 50px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-radius: 25px;
  background: rgba(255, 255, 255, 0.8);
  backdrop-filter: blur(10px);
  font-size: 14px;
  transition: all 0.3s ease;
  outline: none;
}

.search-input:focus {
  border-color: #E5EB94;
  background: rgba(255, 255, 255, 0.95);
  box-shadow: 0 0 0 4px rgba(103, 194, 58, 0.1);
}

.search-icon {
  position: absolute;
  left: 18px;
  top: 50%;
  transform: translateY(-50%);
  color: #909399;
  font-size: 16px;
  transition: color 0.3s ease;
  z-index: 2;
}

.search-input:focus + .search-icon {
  color: #E5EB94;
}

.search-effects {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  pointer-events: none;
  border-radius: 25px;
  overflow: hidden;
}

.search-glow {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(103, 194, 58, 0.3), transparent);
  transition: left 0.6s ease;
}

.search-input:focus ~ .search-effects .search-glow {
  left: 100%;
}

/* 搜索建议 */
.search-suggestions {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  border-radius: 16px;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
  border: 1px solid rgba(255, 255, 255, 0.2);
  margin-top: 8px;
  overflow: hidden;
  z-index: 1000;
}

.suggestions-header {
  padding: 12px 20px;
  background: rgba(103, 194, 58, 0.08);
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  color: #E5EB94;
  font-weight: 500;
}

.suggestion-item {
  padding: 12px 20px;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  gap: 12px;
  color: #606266;
  font-size: 14px;
}

.suggestion-item:hover {
  background: rgba(103, 194, 58, 0.08);
  color: #E5EB94;
}

/* 快捷操作 */
.quick-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.cart-quick, .favorite-quick {
  width: 42px;
  height: 42px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
}

.cart-quick {
  background: rgba(255, 107, 107, 0.1);
  color: #ff6b6b;
}

.cart-quick:hover {
  background: rgba(255, 107, 107, 0.2);
  transform: translateY(-2px);
}

.favorite-quick {
  background: rgba(255, 107, 107, 0.1);
  color: #ff6b6b;
}

.favorite-quick:hover {
  background: rgba(255, 107, 107, 0.2);
  transform: translateY(-2px);
}

.cart-icon {
  position: relative;
}

.cart-badge {
  position: absolute;
  top: -8px;
  right: -8px;
  background: #ff4757;
  color: white;
  font-size: 10px;
  padding: 2px 6px;
  border-radius: 10px;
  min-width: 16px;
  text-align: center;
  font-weight: 600;
}

/* 用户操作区 */
.user-actions {
  display: flex;
  align-items: center;
}

/* 登录按钮 */
.login-btn {
  position: relative;
  height: 42px;
  padding: 0 24px;
  border-radius: 25px;
  border: none;
  background: linear-gradient(135deg, #E5EB94, #85ce61);
  color: white;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  gap: 8px;
  overflow: hidden;
}

.login-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(103, 194, 58, 0.3);
  background: linear-gradient(135deg, #5daf34, #79c152);
}

.login-btn:active {
  transform: translateY(0);
}

.btn-glow {
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.4), transparent);
  transition: left 0.6s ease;
}

.login-btn:hover .btn-glow {
  left: 100%;
}

/* 用户资料 */
.user-profile {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 16px;
  border-radius: 25px;
  background: rgba(103, 194, 58, 0.08);
  cursor: pointer;
  transition: all 0.3s ease;
  border: 1px solid rgba(103, 194, 58, 0.1);
}

.user-profile:hover {
  background: rgba(103, 194, 58, 0.15);
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(103, 194, 58, 0.2);
}

.avatar-wrapper {
  position: relative;
}

.user-avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: linear-gradient(135deg, #E5EB94, #85ce61);
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 14px;
}

.online-indicator {
  position: absolute;
  bottom: -2px;
  right: -2px;
  width: 10px;
  height: 10px;
  background: #52c41a;
  border-radius: 50%;
  border: 2px solid white;
  animation: onlinePulse 2s ease-in-out infinite;
}

.user-details {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.username {
  font-size: 14px;
  font-weight: 600;
  color: #2c3e50;
}

.user-role {
  font-size: 12px;
  color: #E5EB94;
  opacity: 0.8;
}

.dropdown-arrow {
  font-size: 12px;
  color: #909399;
  transition: transform 0.3s ease;
}

.user-profile:hover .dropdown-arrow {
  transform: rotate(180deg);
}

/* 用户菜单 */
:deep(.user-menu) {
  min-width: 200px;
  padding: 12px;
  border-radius: 16px;
  border: none;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
}

:deep(.menu-item) {
  border-radius: 12px;
  margin: 4px 0;
  transition: all 0.2s ease;
  border: none;
}

:deep(.menu-item:hover) {
  background: rgba(103, 194, 58, 0.08);
}

:deep(.logout-item:hover) {
  background: rgba(255, 107, 107, 0.08);
}

.item-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 16px;
  width: 100%;
}

.item-content i:first-child {
  font-size: 16px;
  color: #606266;
  width: 20px;
}

.item-content span {
  flex: 1;
  margin-left: 12px;
  font-size: 14px;
  color: #2c3e50;
}

.item-arrow {
  font-size: 12px;
  color: #c0c4cc;
  opacity: 0;
  transition: all 0.2s ease;
}

:deep(.menu-item:hover) .item-content i:first-child {
  color: #E5EB94;
}

:deep(.logout-item:hover) .item-content i:first-child {
  color: #ff6b6b;
}

:deep(.menu-item:hover) .item-arrow {
  opacity: 1;
  transform: translateX(4px);
}

.menu-divider {
  height: 1px;
  background: rgba(0, 0, 0, 0.06);
  margin: 8px 0;
}

/* 移动端导航按钮 */
.mobile-nav-btn {
  display: none;
  align-items: center;
  justify-content: center;
  width: 42px;
  height: 42px;
  border-radius: 50%;
  background: rgba(103, 194, 58, 0.08);
  color: #E5EB94;
  cursor: pointer;
  transition: all 0.3s ease;
  border: 1px solid rgba(103, 194, 58, 0.1);
}

.mobile-nav-btn:hover {
  background: rgba(103, 194, 58, 0.15);
  transform: translateY(-2px);
}

.mobile-nav-btn i {
  font-size: 18px;
}

/* 移动端导航覆盖层 */
.mobile-nav-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 9999;
  animation: fadeIn 0.3s ease;
}

/* 移动端导航菜单 */
.mobile-nav-menu {
  position: absolute;
  top: 0;
  right: 0;
  width: 280px;
  height: 100vh;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(20px);
  box-shadow: -4px 0 20px rgba(0, 0, 0, 0.1);
  animation: slideInRight 0.3s ease;
  overflow-y: auto;
}

.mobile-nav-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 24px;
  border-bottom: 1px solid rgba(0, 0, 0, 0.06);
  background: rgba(103, 194, 58, 0.08);
}

.mobile-nav-header span {
  font-size: 18px;
  font-weight: 600;
  color: #2c3e50;
}

.mobile-nav-header i {
  font-size: 20px;
  color: #909399;
  cursor: pointer;
  padding: 8px;
  border-radius: 50%;
  transition: all 0.2s ease;
}

.mobile-nav-header i:hover {
  background: rgba(0, 0, 0, 0.06);
  color: #E5EB94;
}

.mobile-nav-items {
  padding: 20px 0;
}

.mobile-nav-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 24px;
  cursor: pointer;
  transition: all 0.2s ease;
  border-left: 4px solid transparent;
}

.mobile-nav-item:hover {
  background: rgba(103, 194, 58, 0.08);
  border-left-color: #E5EB94;
}

.mobile-nav-item.active {
  background: rgba(103, 194, 58, 0.12);
  border-left-color: #E5EB94;
  color: #E5EB94;
}

.mobile-nav-item i:first-child {
  font-size: 18px;
  color: #606266;
  width: 24px;
  margin-right: 16px;
}

.mobile-nav-item.active i:first-child {
  color: #E5EB94;
}

.mobile-nav-item span {
  flex: 1;
  font-size: 16px;
  font-weight: 500;
}

.mobile-nav-item i:last-child {
  font-size: 14px;
  color: #c0c4cc;
  opacity: 0;
  transition: all 0.2s ease;
}

.mobile-nav-item:hover i:last-child {
  opacity: 1;
  transform: translateX(4px);
  color: #E5EB94;
}

/* 移动端导航动画 */
@keyframes slideInRight {
  from {
    transform: translateX(100%);
  }
  to {
    transform: translateX(0);
  }
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

/* 动画 */
@keyframes headerGradient {
  0%, 100% { 
    background-position: 0% 50%; 
  }
  50% { 
    background-position: 100% 50%; 
  }
}

@keyframes particleFloat {
  0% { 
    transform: translateY(100vh) rotate(0deg); 
    opacity: 0; 
  }
  10% { 
    opacity: 1; 
  }
  90% { 
    opacity: 1; 
  }
  100% { 
    transform: translateY(-100vh) rotate(360deg); 
    opacity: 0; 
  }
}

@keyframes logoFloat {
  0%, 100% { 
    transform: translateY(0px) rotate(0deg); 
  }
  50% { 
    transform: translateY(-3px) rotate(2deg); 
  }
}

@keyframes accentPulse {
  0%, 100% { 
    transform: scale(1); 
    opacity: 1; 
  }
  50% { 
    transform: scale(1.2); 
    opacity: 0.8; 
  }
}

@keyframes onlinePulse {
  0%, 100% { 
    transform: scale(1); 
    opacity: 1; 
  }
  50% { 
    transform: scale(1.1); 
    opacity: 0.8; 
  }
}

/* 响应式设计 */
@media (max-width: 1400px) {
  .header-container {
    max-width: 1200px;
    padding: 0 24px;
    gap: 32px;
  }
  
  .search-container {
    width: 240px;
  }
}

@media (max-width: 1200px) {
  .header-container {
    padding: 0 20px;
    gap: 24px;
  }
  
  .brand-subtitle {
    display: none;
  }
  
  .search-container {
    width: 200px;
  }
  
  .nav-content {
    padding: 10px 16px;
  }
  
  .nav-text {
    font-size: 13px;
  }
}

@media (max-width: 992px) {
  .front-header {
    height: 70px;
  }
  
  .nav-section {
    display: none;
  }

  .mobile-nav-btn {
    display: flex;
  }
  
  .logo-text {
    display: none;
  }
  
  .search-container {
    width: 180px;
  }
  
  .user-details {
    display: none;
  }
  
  .login-btn span {
    display: none;
  }
  
  .login-btn {
    width: 42px;
    height: 42px;
    padding: 0;
    justify-content: center;
  }
}

@media (max-width: 768px) {
  .header-container {
    padding: 0 16px;
    gap: 16px;
  }
  
  .search-container {
    width: 150px;
  }
  
  .quick-actions {
    display: none;
  }
  
  .search-input {
    font-size: 13px;
    height: 38px;
  }
}

/* 可访问性支持 */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}

/* 深色模式支持 */
@media (prefers-color-scheme: dark) {
  .front-header {
    background: rgba(30, 30, 30, 0.95);
    border-bottom-color: rgba(255, 255, 255, 0.1);
  }
  
  .logo-wrapper {
    background: rgba(103, 194, 58, 0.15);
  }
  
  .brand-name {
    color: #e0e0e0;
  }
  
  .nav-menu {
    background: rgba(40, 40, 40, 0.5);
    border-color: rgba(255, 255, 255, 0.1);
  }
  
  .search-input {
    background: rgba(40, 40, 40, 0.8);
    border-color: rgba(255, 255, 255, 0.1);
    color: #e0e0e0;
  }
  
  .search-suggestions {
    background: rgba(40, 40, 40, 0.95);
  }
  
  .user-profile {
    background: rgba(103, 194, 58, 0.15);
  }
  
  .username {
    color: #e0e0e0;
  }
}
</style> 