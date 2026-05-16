<template>
    <div class="auth-container">
        <div class="modern-background">
            <div class="bg-gradient"></div>
            <div class="bg-pattern"></div>
            <div class="floating-elements">
                <div class="circle circle-1"></div>
                <div class="circle circle-2"></div>
                <div class="circle circle-3"></div>
                <div class="leaf leaf-1"></div>
                <div class="leaf leaf-2"></div>
                <div class="leaf leaf-3"></div>
            </div>
        </div>
        
        <div class="auth-content">
            <!-- 农产品装饰元素 -->
            <div class="agricultural-elements">
                <div class="wheat wheat-1"></div>
                <div class="wheat wheat-2"></div>
                <div class="wheat wheat-3"></div>
                <div class="carrot carrot-1"></div>
                <div class="carrot carrot-2"></div>
                <div class="apple apple-1"></div>
                <div class="apple apple-2"></div>
                <div class="corn corn-1"></div>
                <div class="tomato tomato-1"></div>
                <div class="rice-grain grain-1"></div>
                <div class="rice-grain grain-2"></div>
                <div class="rice-grain grain-3"></div>
            </div>
            
            <div class="auth-layout">
                <!-- 左侧介绍区域 -->
                <div class="intro-section">
                    <div class="intro-content">
                        <div class="brand-area">
                            <div class="brand-logo">
                                <div class="logo-circle">
                                    <i class="fas fa-leaf"></i>
                                </div>
                            </div>
                            <h1 class="brand-title">农产品销售系统</h1>
                            <p class="brand-subtitle">新鲜直达，品质保证</p>
                        </div>

                        <div class="features-grid">
                            <div class="feature-card">
                                <div class="feature-icon">
                                    <i class="fas fa-seedling"></i>
                                </div>
                                <h3>绿色有机</h3>
                                <p>精选优质农产品，绿色无污染，健康生活首选</p>
                            </div>
                            
                            <div class="feature-card">
                                <div class="feature-icon">
                                    <i class="fas fa-shipping-fast"></i>
                                </div>
                                <h3>新鲜直达</h3>
                                <p>从田间到餐桌，全程冷链保鲜，确保新鲜品质</p>
                            </div>
                            
                            <div class="feature-card">
                                <div class="feature-icon">
                                    <i class="fas fa-award"></i>
                                </div>
                                <h3>品质保障</h3>
                                <p>严格质量把控，每一份产品都经过精心筛选</p>
                            </div>
                            
                            <div class="feature-card">
                                <div class="feature-icon">
                                    <i class="fas fa-users"></i>
                                </div>
                                <h3>用户至上</h3>
                                <p>贴心服务，专业客服团队随时为您答疑解惑</p>
                            </div>
                        </div>

                        <div class="stats-section">
                            <div class="stat-item">
                                <div class="stat-number">10000+</div>
                                <div class="stat-label">用户信赖</div>
                            </div>
                            <div class="stat-item">
                                <div class="stat-number">500+</div>
                                <div class="stat-label">优质商品</div>
                            </div>
                            <div class="stat-item">
                                <div class="stat-number">99%</div>
                                <div class="stat-label">好评率</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 右侧表单区域 -->
                <div class="form-section">
                    <div class="form-container">
                        <div class="form-card">
                            <router-view />
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
export default {
    name: 'LRLayout'
}
</script>

<style scoped>
.auth-container {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    position: relative;
    overflow: hidden;
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.modern-background {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    z-index: 0;
}

.bg-gradient {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(135deg, 
        #f0fdf4 0%,
        #dcfce7 15%,
        #bbf7d0 30%,
        #86efac 45%,
        #dcfce7 60%,
        #f0fdf4 75%,
        #f7fee7 90%,
        #ecfccb 100%);
    animation: gradientShift 25s ease-in-out infinite;
}

@keyframes gradientShift {
    0%, 100% {
        background: linear-gradient(135deg, 
            #f0fdf4 0%,
            #dcfce7 15%,
            #bbf7d0 30%,
            #86efac 45%,
            #dcfce7 60%,
            #f0fdf4 75%,
            #f7fee7 90%,
            #ecfccb 100%);
    }
    33% {
        background: linear-gradient(135deg, 
            #f7fee7 0%,
            #ecfccb 15%,
            #d9f99d 30%,
            #bef264 45%,
            #dcfce7 60%,
            #bbf7d0 75%,
            #f0fdf4 90%,
            #f0fdf4 100%);
    }
    66% {
        background: linear-gradient(135deg, 
            #ecfccb 0%,
            #f7fee7 15%,
            #f0fdf4 30%,
            #dcfce7 45%,
            #bbf7d0 60%,
            #86efac 75%,
            #dcfce7 90%,
            #f0fdf4 100%);
    }
}

.bg-pattern {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    opacity: 0.08;
    background-image: 
        radial-gradient(circle at 25% 25%, #16a34a 3px, transparent 3px),
        radial-gradient(circle at 75% 75%, #15803d 2px, transparent 2px),
        radial-gradient(circle at 50% 100%, #84cc16 2px, transparent 2px),
        radial-gradient(ellipse at 20% 60%, #22c55e 1px, transparent 1px),
        radial-gradient(ellipse at 80% 40%, #65a30d 1px, transparent 1px);
    background-size: 80px 80px, 60px 60px, 70px 70px, 45px 45px, 55px 55px;
    background-position: 0 0, 25px 25px, 15px 15px, 35px 35px, 45px 10px;
    animation: patternMove 35s linear infinite;
}

@keyframes patternMove {
    0% {
        transform: translate(0, 0);
    }
    100% {
        transform: translate(60px, 60px);
    }
}

.floating-elements {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    pointer-events: none;
}

.circle {
    position: absolute;
    border-radius: 50%;
    background: linear-gradient(135deg, rgba(34, 197, 94, 0.12), rgba(34, 197, 94, 0.06));
    animation: float 6s ease-in-out infinite;
}

.circle-1 {
    width: 120px;
    height: 120px;
    top: 10%;
    left: 5%;
    animation-delay: 0s;
}

.circle-2 {
    width: 80px;
    height: 80px;
    top: 70%;
    right: 10%;
    background: linear-gradient(135deg, rgba(132, 204, 22, 0.12), rgba(132, 204, 22, 0.06));
    animation-delay: 2s;
}

.circle-3 {
    width: 60px;
    height: 60px;
    top: 30%;
    right: 20%;
    background: linear-gradient(135deg, rgba(101, 163, 13, 0.12), rgba(101, 163, 13, 0.06));
    animation-delay: 4s;
}

.leaf {
    position: absolute;
    width: 20px;
    height: 20px;
    background: rgba(22, 163, 74, 0.15);
    border-radius: 0 100% 0 100%;
    transform: rotate(45deg);
    animation: leafFloat 8s ease-in-out infinite;
}

.leaf-1 {
    top: 20%;
    left: 80%;
    animation-delay: 1s;
}

.leaf-2 {
    top: 60%;
    left: 15%;
    animation-delay: 3s;
}

.leaf-3 {
    top: 80%;
    left: 70%;
    animation-delay: 5s;
}

/* 农产品装饰元素 */
.agricultural-elements {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    pointer-events: none;
    z-index: 0;
}

/* 小麦装饰 */
.wheat {
    position: absolute;
    width: 8px;
    height: 35px;
    background: linear-gradient(180deg, #eab308 0%, #f59e0b 50%, #d97706 100%);
    border-radius: 4px 4px 0 0;
    animation: wheatSway 12s ease-in-out infinite;
}

.wheat::before {
    content: '';
    position: absolute;
    top: -3px;
    left: -2px;
    width: 12px;
    height: 8px;
    background: #fbbf24;
    border-radius: 50%;
    opacity: 0.8;
}

.wheat-1 {
    top: 15%;
    left: 8%;
    animation-delay: 0s;
    transform: rotate(15deg);
}

.wheat-2 {
    top: 35%;
    right: 15%;
    animation-delay: 3s;
    transform: rotate(-10deg);
}

.wheat-3 {
    top: 75%;
    left: 12%;
    animation-delay: 6s;
    transform: rotate(8deg);
}

/* 胡萝卜装饰 */
.carrot {
    position: absolute;
    width: 18px;
    height: 8px;
    background: #ea580c;
    border-radius: 0 50% 50% 0;
    transform: rotate(45deg);
    animation: carrotBounce 10s ease-in-out infinite;
}

.carrot::after {
    content: '';
    position: absolute;
    top: -4px;
    right: -2px;
    width: 8px;
    height: 12px;
    background: #16a34a;
    border-radius: 2px;
    transform: rotate(-20deg);
}

.carrot-1 {
    top: 25%;
    left: 20%;
    animation-delay: 2s;
}

.carrot-2 {
    top: 65%;
    right: 25%;
    animation-delay: 7s;
    transform: rotate(-45deg);
}

/* 苹果装饰 */
.apple {
    position: absolute;
    width: 20px;
    height: 20px;
    background: linear-gradient(135deg, #dc2626 0%, #ef4444 100%);
    border-radius: 50% 50% 45% 55%;
    animation: appleBob 8s ease-in-out infinite;
}

.apple::before {
    content: '';
    position: absolute;
    top: -2px;
    right: 8px;
    width: 4px;
    height: 6px;
    background: #16a34a;
    border-radius: 2px;
}

.apple-1 {
    top: 45%;
    left: 25%;
    animation-delay: 1s;
}

.apple-2 {
    top: 85%;
    right: 30%;
    animation-delay: 5s;
}

/* 玉米装饰 */
.corn {
    position: absolute;
    width: 12px;
    height: 25px;
    background: linear-gradient(180deg, #fbbf24 0%, #f59e0b 100%);
    border-radius: 6px;
    animation: cornSway 15s ease-in-out infinite;
}

.corn::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: repeating-linear-gradient(
        90deg,
        transparent 0px,
        rgba(245, 158, 11, 0.3) 2px,
        transparent 4px
    );
    border-radius: inherit;
}

.corn-1 {
    top: 55%;
    left: 18%;
    animation-delay: 4s;
}

/* 番茄装饰 */
.tomato {
    position: absolute;
    width: 16px;
    height: 16px;
    background: #dc2626;
    border-radius: 45% 55% 50% 50%;
    animation: tomatoRotate 9s ease-in-out infinite;
}

.tomato::after {
    content: '';
    position: absolute;
    top: -2px;
    left: 6px;
    width: 4px;
    height: 4px;
    background: #16a34a;
    border-radius: 50%;
}

.tomato-1 {
    top: 40%;
    right: 18%;
    animation-delay: 6s;
}

/* 米粒装饰 */
.rice-grain {
    position: absolute;
    width: 4px;
    height: 8px;
    background: #fef3c7;
    border-radius: 2px;
    animation: grainFloat 11s ease-in-out infinite;
}

.grain-1 {
    top: 30%;
    left: 30%;
    animation-delay: 1s;
}

.grain-2 {
    top: 60%;
    left: 35%;
    animation-delay: 4s;
}

.grain-3 {
    top: 50%;
    right: 35%;
    animation-delay: 8s;
}

/* 动画定义 */
@keyframes wheatSway {
    0%, 100% { transform: rotate(15deg) translateX(0); }
    50% { transform: rotate(15deg) translateX(3px); }
}

@keyframes carrotBounce {
    0%, 100% { transform: rotate(45deg) translateY(0); }
    50% { transform: rotate(45deg) translateY(-5px); }
}

@keyframes appleBob {
    0%, 100% { transform: translateY(0) rotate(0deg); }
    50% { transform: translateY(-3px) rotate(5deg); }
}

@keyframes cornSway {
    0%, 100% { transform: rotate(0deg); }
    25% { transform: rotate(2deg); }
    75% { transform: rotate(-2deg); }
}

@keyframes tomatoRotate {
    0%, 100% { transform: rotate(0deg) scale(1); }
    50% { transform: rotate(10deg) scale(1.1); }
}

@keyframes grainFloat {
    0%, 100% { 
        transform: translateY(0) rotate(0deg); 
        opacity: 0.6; 
    }
    50% { 
        transform: translateY(-8px) rotate(180deg); 
        opacity: 0.9; 
    }
}

@keyframes float {
    0%, 100% {
        transform: translateY(0px) scale(1);
        opacity: 0.7;
    }
    50% {
        transform: translateY(-20px) scale(1.1);
        opacity: 0.9;
    }
}

@keyframes leafFloat {
    0%, 100% {
        transform: rotate(45deg) translateY(0px);
        opacity: 0.6;
    }
    25% {
        transform: rotate(50deg) translateY(-10px);
        opacity: 0.8;
    }
    75% {
        transform: rotate(40deg) translateY(-5px);
        opacity: 0.7;
    }
}

/* 新的左右分栏布局 */
.auth-content {
    flex: 1;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 40px;
    position: relative;
    z-index: 1;
}

.auth-layout {
    display: flex;
    width: 100%;
    max-width: 1200px;
    min-height: 700px;
    border-radius: 24px;
    overflow: hidden;
    background: rgba(255, 255, 255, 0.95);
    backdrop-filter: blur(20px);
    border: 1px solid rgba(255, 255, 255, 0.2);
    box-shadow: 
        0 20px 40px rgba(0, 0, 0, 0.1),
        0 8px 16px rgba(0, 0, 0, 0.05),
        inset 0 1px 0 rgba(255, 255, 255, 0.6);
    transition: all 0.3s ease;
}

.auth-layout:hover {
    transform: translateY(-2px);
    box-shadow: 
        0 24px 48px rgba(0, 0, 0, 0.12),
        0 12px 24px rgba(0, 0, 0, 0.08),
        inset 0 1px 0 rgba(255, 255, 255, 0.8);
}

/* 左侧介绍区域 */
.intro-section {
    flex: 1;
    background: linear-gradient(135deg, #E5EB94 0%, #85ce61 100%);
    color: white;
    padding: 60px 50px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    position: relative;
    overflow: hidden;
}

.intro-section::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.1'%3E%3Ccircle cx='30' cy='30' r='2'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E") repeat;
    opacity: 0.3;
}

.intro-content {
    position: relative;
    z-index: 1;
}

.brand-area {
    text-align: center;
    margin-bottom: 50px;
}

.brand-logo {
    margin-bottom: 30px;
}

.logo-circle {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 80px;
    height: 80px;
    background: rgba(255, 255, 255, 0.2);
    border-radius: 50%;
    backdrop-filter: blur(10px);
    border: 2px solid rgba(255, 255, 255, 0.3);
    animation: logoFloat 4s ease-in-out infinite;
}

.logo-circle i {
    font-size: 36px;
    color: white;
}

@keyframes logoFloat {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-8px); }
}

.brand-title {
    font-size: 36px;
    font-weight: 700;
    margin: 0 0 16px 0;
    letter-spacing: -1px;
    line-height: 1.2;
}

.brand-subtitle {
    font-size: 18px;
    opacity: 0.9;
    margin: 0;
    font-weight: 400;
}

.features-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
    margin-bottom: 50px;
}

.feature-card {
    text-align: center;
    padding: 20px;
    background: rgba(255, 255, 255, 0.1);
    border-radius: 16px;
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.2);
    transition: all 0.3s ease;
}

.feature-card:hover {
    transform: translateY(-4px);
    background: rgba(255, 255, 255, 0.15);
}

.feature-icon {
    width: 50px;
    height: 50px;
    background: rgba(255, 255, 255, 0.2);
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 16px;
}

.feature-icon i {
    font-size: 24px;
    color: white;
}

.feature-card h3 {
    font-size: 16px;
    font-weight: 600;
    margin: 0 0 8px 0;
    color: white;
}

.feature-card p {
    font-size: 14px;
    opacity: 0.9;
    margin: 0;
    line-height: 1.5;
}

.stats-section {
    display: flex;
    justify-content: space-around;
    text-align: center;
}

.stat-item {
    padding: 0 20px;
}

.stat-number {
    font-size: 28px;
    font-weight: 700;
    color: white;
    margin-bottom: 8px;
}

.stat-label {
    font-size: 14px;
    opacity: 0.9;
    color: white;
    font-weight: 500;
}

/* 右侧表单区域 */
.form-section {
    flex: 0 0 480px;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 60px 50px;
    background: rgba(255, 255, 255, 0.98);
}

.form-container {
    width: 100%;
    max-width: 380px;
}

.form-card {
    width: 100%;
}

/* 响应式设计 */
@media (max-width: 1024px) {
    .auth-layout {
        flex-direction: column;
        max-width: 500px;
        min-height: auto;
    }
    
    .intro-section {
        flex: none;
        padding: 40px 30px;
    }
    
    .brand-title {
        font-size: 28px;
    }
    
    .features-grid {
        grid-template-columns: 1fr;
        gap: 20px;
        margin-bottom: 30px;
    }
    
    .form-section {
        flex: none;
        padding: 40px 30px;
    }
}

@media (max-width: 768px) {
    .auth-content {
        padding: 20px;
    }
    
    .auth-layout {
        border-radius: 20px;
        min-height: auto;
    }
    
    .intro-section {
        padding: 30px 20px;
    }
    
    .brand-area {
        margin-bottom: 30px;
    }
    
    .logo-circle {
        width: 60px;
        height: 60px;
    }
    
    .logo-circle i {
        font-size: 28px;
    }
    
    .brand-title {
        font-size: 24px;
    }
    
    .brand-subtitle {
        font-size: 16px;
    }
    
    .features-grid {
        margin-bottom: 30px;
    }
    
    .form-section {
        padding: 30px 20px;
    }
    
    .circle-1 {
        width: 80px;
        height: 80px;
    }
    
    .circle-2 {
        width: 60px;
        height: 60px;
    }
    
    .circle-3 {
        width: 40px;
        height: 40px;
    }
    
    .leaf {
        width: 15px;
        height: 15px;
    }
    
    /* 农产品元素移动端优化 */
    .wheat {
        width: 6px;
        height: 25px;
    }
    
    .carrot {
        width: 14px;
        height: 6px;
    }
    
    .apple {
        width: 16px;
        height: 16px;
    }
    
    .corn {
        width: 10px;
        height: 20px;
    }
    
    .tomato {
        width: 12px;
        height: 12px;
    }
    
    .rice-grain {
        width: 3px;
        height: 6px;
    }
}

@media (max-width: 480px) {
    .auth-content {
        padding: 16px;
    }
    
    .intro-section {
        padding: 20px 16px;
    }
    
    .form-section {
        padding: 20px 16px;
    }
    
    .stats-section {
        flex-direction: column;
        gap: 20px;
    }
    
    .stat-item {
        padding: 0;
    }
}

/* 优化深色模式 */
@media (prefers-color-scheme: dark) {
    .bg-gradient {
        background: linear-gradient(135deg, 
            #0f172a 0%,
            #1e293b 25%,
            #334155 50%,
            #475569 75%,
            #64748b 100%);
    }
    
    .auth-layout {
        background: rgba(30, 41, 59, 0.95);
        border: 1px solid rgba(255, 255, 255, 0.1);
    }
    
    .form-section {
        background: rgba(30, 41, 59, 0.98);
    }
}

/* 减少动画以提高性能 */
@media (prefers-reduced-motion: reduce) {
    .bg-gradient,
    .bg-pattern,
    .circle,
    .leaf,
    .logo-circle,
    .wheat,
    .carrot,
    .apple,
    .corn,
    .tomato,
    .rice-grain {
        animation: none;
    }
    
    .auth-layout,
    .feature-card {
        transition: none;
    }
}
</style>