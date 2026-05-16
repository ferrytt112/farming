<template>
    <div class="register-container">
        <div class="register-header">
            <div class="logo-section">
                <div class="logo-icon">
                    <i class="fas fa-seedling"></i>
                </div>
                <h2 class="register-title">创建新账户</h2>
                <p class="subtitle">请填写注册信息</p>
            </div>
        </div>

        <el-form ref="registerForm" :model="registerForm" :rules="rules" class="register-form">
            <div class="form-content">
                <div class="form-row">
                    <el-form-item prop="username">
                        <el-input 
                            v-model="registerForm.username" 
                            placeholder="请输入用户名"
                            prefix-icon="el-icon-user">
                        </el-input>
                    </el-form-item>
                </div>

                <div class="form-row">
                    <el-form-item prop="password">
                        <el-input 
                            type="password" 
                            v-model="registerForm.password" 
                            placeholder="请设置密码"
                            prefix-icon="el-icon-lock"
                            show-password>
                        </el-input>
                    </el-form-item>
                </div>

                <div class="form-row">
                    <el-form-item prop="name">
                        <el-input 
                            v-model="registerForm.name" 
                            placeholder="请输入真实姓名"
                            prefix-icon="el-icon-user-solid">
                        </el-input>
                    </el-form-item>
                </div>

                <div class="form-row">
                    <el-form-item prop="email">
                        <el-input 
                            v-model="registerForm.email" 
                            placeholder="请输入邮箱地址"
                            prefix-icon="el-icon-message">
                        </el-input>
                    </el-form-item>
                </div>

                <div class="form-row">
                    <el-form-item prop="code">
                        <div class="validate-container">
                            <el-input 
                                v-model="registerForm.code" 
                                placeholder="请输入验证码"
                                prefix-icon="el-icon-chat-line-round">
                            </el-input>
                            <el-button 
                                type="success" 
                                :disabled="disabled"
                                class="validate-btn"
                                @click="sendVerificationCode">
                                {{ buttonContent }}
                            </el-button>
                        </div>
                    </el-form-item>
                </div>

                <div class="form-row">
                    <el-form-item prop="role">
                        <el-select 
                            v-model="registerForm.role" 
                            placeholder="请选择用户角色"
                            class="role-select">
                            <el-option value="USER">
                                <div class="role-option">
                                    <i class="fas fa-user-circle role-icon"></i>
                                    <span>普通用户</span>
                                </div>
                            </el-option>
                            <el-option value="MERCHANT">
                                <div class="role-option">
                                    <i class="fas fa-store role-icon"></i>
                                    <span>商户</span>
                                </div>
                            </el-option>
                            <el-option value="ADMIN">
                                <div class="role-option">
                                    <i class="fas fa-user-shield role-icon"></i>
                                    <span>管理员</span>
                                </div>
                            </el-option>
                        </el-select>
                    </el-form-item>
                </div>

                <div class="form-row" v-if="registerForm.role === 'ADMIN'">
                    <el-form-item prop="invitationCode">
                        <el-input 
                            v-model="registerForm.invitationCode" 
                            placeholder="请输入管理员邀请码"
                            prefix-icon="el-icon-key">
                        </el-input>
                    </el-form-item>
                </div>

                <div class="button-group">
                    <el-button type="success" class="submit-button" @click="onRegister">
                        创建账户
                    </el-button>
                </div>

                <div class="form-footer">
                    <el-link type="success" @click="$router.push('/login')">
                        <i class="el-icon-arrow-left"></i> 返回登录
                    </el-link>
                </div>
            </div>
        </el-form>

        <div class="register-footer">
            <p class="terms-text">
                注册即表示您同意我们的
                <a href="#" class="terms-link">用户协议</a>
                和
                <a href="#" class="terms-link">隐私政策</a>
            </p>
        </div>
    </div>
</template>

<script>
import request from "@/utils/request";

export default {
    name: 'Register',
    data() {
        // 验证邀请码
        const validateInvitationCode = (rule, value, callback) => {
            if (this.registerForm.role === 'ADMIN') {
                if (!value) {
                    callback(new Error('请输入管理员邀请码'));
                } else if (value !== 'ADMIN666') { // 邀请码写死为ADMIN666
                    callback(new Error('邀请码不正确'));
                } else {
                    callback();
                }
            } else {
                callback();
            }
        };

        return {
            countdown: 0,
            disabled: false,
            timer: null,
            emailCode: '',
            buttonContent: '发送验证码',
            registerForm: {
                username: '',
                password: '',
                name: '',
                email: '',
                code: '',
                role: 'USER',
                status: 1,
                invitationCode: '' // 添加邀请码字段
            },
            rules: {
                username: [
                    { required: true, message: '请输入用户名', trigger: 'blur' },
                    { min: 3, max: 20, message: '长度在 3 到 20 个字符', trigger: 'blur' }
                ],
                password: [
                    { required: true, message: '请输入密码', trigger: 'blur' },
                    { min: 6, max: 20, message: '长度在 6 到 20 个字符', trigger: 'blur' }
                ],
                name: [
                    { required: true, message: '请输入真实姓名', trigger: 'blur' }
                ],
                email: [
                    { required: true, message: '请输入邮箱', trigger: 'blur' },
                    { type: 'email', message: '请输入正确的邮箱格式', trigger: 'blur' }
                ],
                code: [
                    { required: true, message: '请输入验证码', trigger: 'blur' }
                ],
                role: [
                    { required: true, message: '请选择用户角色', trigger: 'change' }
                ],
                invitationCode: [
                    { validator: validateInvitationCode, trigger: 'blur' }
                ]
            }
        };
    },
    methods: {
        goToHome() {
            this.$router.push('/');
        },
        sendVerificationCode() {
            if (this.disabled) return;
            
            if (!this.registerForm.email) {
                this.$message.error('请先输入邮箱地址');
                return;
            }

            request.get(`/email/sendEmail/${this.registerForm.email}`).then(res => {
                if (res.code === '0') {
                    this.$message({
                        type: 'success',
                        message: "验证码已发送到您的邮箱,请查收"
                    });
                    console.log(res.data);
                    this.emailCode = res.data;
                    this.startCountdown();
                } else {
                    this.$message({
                        type: 'error',
                        message: res.msg
                    });
                }
            });
        },
        
        startCountdown() {
            this.countdown = 60;
            this.disabled = true;
            this.buttonContent = `${this.countdown}秒后重试`;

            this.timer = setInterval(() => {
                if (this.countdown > 0) {
                    this.countdown--;
                    this.buttonContent = `${this.countdown}秒后重试`;
                } else {
                    clearInterval(this.timer);
                    this.disabled = false;
                    this.buttonContent = '发送验证码';
                }
            }, 1000);
        },

        onRegister() {
            this.$refs.registerForm.validate((valid) => {
                if (valid) {
                    // 将验证码转换为字符串后再比较
                    if (String(this.registerForm.code) !== String(this.emailCode)) {
                        console.log('Input code:', this.registerForm.code, 'Expected code:', this.emailCode);
                        this.$message({
                            type: 'error',
                            message: '验证码不正确'
                        });
                        return;
                    }

                    // 如果是管理员注册，验证邀请码
                    if (this.registerForm.role === 'ADMIN' && 
                        this.registerForm.invitationCode !== 'ADMIN666') {
                        this.$message({
                            type: 'error',
                            message: '管理员邀请码不正确'
                        });
                        return;
                    }

                    request.post("/user/add", this.registerForm).then(res => {
                        if (res.code === '0') {
                            this.$message({
                                type: 'success',
                                message: "注册成功，请登录"
                            });
                            this.$router.push('/login');
                        } else {
                            this.$message({
                                type: 'error',
                                message: res.msg
                            });
                        }
                    });
                }
            });
        }
    },
    beforeDestroy() {
        clearInterval(this.timer);
    }
};
</script>

<style scoped>
.register-container {
    width: 100%;
    max-width: 100%;
    margin: 0;
    padding: 0;
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
}

.register-header {
    text-align: center;
    margin-bottom: 24px;
}

.logo-section {
    position: relative;
}

.logo-icon {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 64px;
    height: 64px;
    background: linear-gradient(135deg, #E5EB94 0%, #85ce61 100%);
    border-radius: 20px;
    margin-bottom: 16px;
    box-shadow: 0 8px 32px rgba(103, 194, 58, 0.25);
    animation: float 3s ease-in-out infinite;
}

.logo-icon i {
    color: white;
    font-size: 28px;
}

@keyframes float {
    0%, 100% { transform: translateY(0px); }
    50% { transform: translateY(-8px); }
}

.register-title {
    font-size: 28px;
    font-weight: 700;
    color: #1a202c;
    margin: 0 0 8px 0;
    cursor: pointer;
    transition: all 0.3s ease;
    letter-spacing: -0.5px;
}

.register-title:hover {
    color: #E5EB94;
    transform: translateY(-2px);
}

.subtitle {
    font-size: 16px;
    color: #64748b;
    margin: 0;
    font-weight: 400;
}

.register-form {
    margin-top: 0;
}

.form-content {
    width: 100%;
    margin: 0 auto;
}

.form-row {
    margin-bottom: 20px;
}

/* Element UI 组件样式覆盖 */
:deep(.el-input__inner) {
    height: 42px;
    line-height: 42px;
    border-radius: 8px;
    border: 1px solid #dcdfe6;
    transition: all 0.3s ease;
    padding-left: 38px;
}

:deep(.el-input__inner:focus) {
    border-color: #E5EB94;
    box-shadow: 0 0 0 2px rgba(103, 194, 58, 0.2);
}

:deep(.el-input__prefix) {
    left: 12px;
    top: 0;
    height: 100%;
    display: flex;
    align-items: center;
}

:deep(.el-input__prefix i) {
    font-size: 16px;
    line-height: 1;
    display: flex;
    align-items: center;
}

:deep(.el-select .el-input__inner) {
    height: 42px;
    line-height: 42px;
    border-radius: 8px;
    border: 1px solid #dcdfe6;
    padding-left: 15px;
    padding-right: 30px;
}

:deep(.el-select .el-input__inner:focus) {
    border-color: #E5EB94;
    box-shadow: 0 0 0 2px rgba(103, 194, 58, 0.2);
}

.validate-container {
    display: flex;
    gap: 16px;
}

.validate-btn {
    flex-shrink: 0;
    width: 120px;
    height: 42px;
    font-size: 14px;
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0 15px;
}

.role-select {
    width: 100%;
}

/* Element UI 组件样式覆盖 - 验证码输入框 */
.validate-container :deep(.el-input__inner) {
    height: 42px;
    line-height: 42px;
    border-radius: 8px;
    border: 1px solid #dcdfe6;
    transition: all 0.3s ease;
    padding-left: 38px;
}

.validate-container :deep(.el-input__inner:focus) {
    border-color: #E5EB94;
    box-shadow: 0 0 0 2px rgba(103, 194, 58, 0.2);
}

/* 角色选项美化样式 */
.role-option {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 0;
}

.role-icon {
  width: 18px;
  text-align: center;
  font-size: 16px;
  transition: all 0.3s ease;
}

.role-option .fas.fa-user-circle {
  color: #409eff;
}

.role-option .fas.fa-store {
  color: #e6a23c;
}

.role-option .fas.fa-user-shield {
  color: #f56c6c;
}

.role-option span {
  flex: 1;
  font-weight: 500;
  color: #303133;
}

:deep(.el-select-dropdown__item:hover .role-option .role-icon) {
  transform: scale(1.1);
}

:deep(.el-select-dropdown__item.selected .role-option .role-icon) {
  animation: iconPulse 0.6s ease-in-out;
}

@keyframes iconPulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.2); }
  100% { transform: scale(1); }
}

.validate-container :deep(.el-input__prefix) {
    left: 12px;
    top: 0;
    height: 100%;
    display: flex;
    align-items: center;
}

.validate-container :deep(.el-input__prefix i) {
    font-size: 16px;
    line-height: 1;
    display: flex;
    align-items: center;
}

:deep(.el-form-item) {
    margin-bottom: 20px;
}

.button-group {
    display: flex;
    flex-direction: column;
    gap: 12px;
    margin-top: 32px;
}

.submit-button {
    width: 100%;
    height: 42px;
    font-size: 16px;
    font-weight: 500;
    letter-spacing: 1px;
    border-radius: 8px;
    transition: all 0.3s ease;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0;
}

.submit-button:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(103, 194, 58, 0.3);
}

.form-footer {
    display: flex;
    justify-content: center;
    margin-top: 24px;
    font-size: 14px;
}

.form-footer .el-link {
    display: flex;
    align-items: center;
    gap: 4px;
}

.register-footer {
    margin-top: 32px;
    text-align: center;
    padding-top: 24px;
    border-top: 1px solid #e2e8f0;
}

.terms-text {
    font-size: 14px;
    color: #64748b;
    margin: 0;
    line-height: 1.5;
}

.terms-link {
    color: #E5EB94;
    text-decoration: none;
    font-weight: 500;
    transition: color 0.3s ease;
}

.terms-link:hover {
    color: #5aad32;
    text-decoration: underline;
}

/* 响应式调整 */
@media (max-width: 1024px) {
    .register-container {
        padding: 0;
    }
    
    .register-header {
        margin-bottom: 20px;
    }
    
    .logo-icon {
        width: 56px;
        height: 56px;
    }
    
    .logo-icon i {
        font-size: 24px;
    }
    
    .register-title {
        font-size: 24px;
    }
    
    .subtitle {
        font-size: 14px;
    }
    
    .form-row {
        margin-bottom: 18px;
    }
}

@media (max-width: 480px) {
    .register-container {
        padding: 0;
        max-width: 100%;
    }
    
    .register-header {
        margin-bottom: 16px;
    }
    
    .logo-icon {
        width: 48px;
        height: 48px;
    }
    
    .logo-icon i {
        font-size: 22px;
    }
    
    .register-title {
        font-size: 22px;
    }
    
    .subtitle {
        font-size: 13px;
    }
    
    .validate-container {
        gap: 8px;
    }
    
    .validate-btn {
        width: 110px;
        font-size: 13px;
    }
    
    .submit-button {
        height: 38px;
        font-size: 15px;
    }
    
    .form-row {
        margin-bottom: 16px;
    }
    
    .register-footer {
        margin-top: 20px;
        padding-top: 16px;
    }
    
    .terms-text {
        font-size: 12px;
    }
}

/* 进入动画 */
.register-container {
    animation: slideUp 0.6s ease-out;
}

@keyframes slideUp {
    from {
        opacity: 0;
        transform: translateY(30px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* 加载状态 */
.modern-button:disabled {
    opacity: 0.7;
    cursor: not-allowed;
    transform: none !important;
}

/* 焦点管理 */
.modern-button:focus {
    outline: none;
    box-shadow: 0 0 0 4px rgba(103, 194, 58, 0.2);
}

/* Select 下拉框的特殊样式 */
:deep(.el-select-dropdown) {
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.12);
}

:deep(.el-option) {
    padding: 12px 20px;
    font-size: 15px;
    transition: all 0.3s ease;
}

:deep(.el-option:hover) {
    background-color: #f0fdf4;
    color: #E5EB94;
}

:deep(.el-option.selected) {
    background-color: #E5EB94;
    color: white;
    font-weight: 600;
}
</style>