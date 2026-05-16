<template>
  <div class="login-container">
    <div class="login-header">
      <div class="logo-section">
        <div class="logo-icon">
          <i class="fas fa-leaf"></i>
        </div>
        <h2 class="login-title">用户登录</h2>
      </div>
    </div>

    <el-form ref="loginForm" :model="loginForm" :rules="rules" class="login-form">
      <el-form-item prop="username">
        <el-input
            v-model="loginForm.username"
            placeholder="用户名"
            prefix-icon="el-icon-user">
        </el-input>
      </el-form-item>

      <el-form-item prop="password">
        <el-input
            type="password"
            v-model="loginForm.password"
            placeholder="密码"
            prefix-icon="el-icon-lock"
            show-password>
        </el-input>
      </el-form-item>

      <el-form-item>
        <div class="validate-container">
          <el-input
              v-model="loginForm.validCode"
              placeholder="验证码"
              prefix-icon="el-icon-key">
          </el-input>
          <ValidCode @input="createValidCode" class="validate-code" />
        </div>
      </el-form-item>

      <div class="login-options">
        <div class="checkbox-wrapper">
          <el-checkbox v-model="rememberMe" class="remember-checkbox">
            <span>记住密码</span>
          </el-checkbox>
        </div>
        <el-link type="primary" @click="$router.push('/forget')" class="forget-link">
          忘记密码
        </el-link>
      </div>

      <div class="button-group">
        <el-button type="success" class="submit-button" @click="onLogin">
          登录
        </el-button>
      </div>

      <div class="form-footer">
        <span>没有账号？</span>
        <el-link type="success" @click="toRegister">
          注册
        </el-link>
      </div>
    </el-form>
  </div>
</template>

<script>
import ValidCode from "../components/Validate";
import request from "@/utils/request";
import { setRoutes } from "@/router";

export default {
  name: 'Login',
  components: {
    ValidCode
  },
  data() {
    return {
      validCode: '',
      loginForm: {
        username: '',
        password: '',
        validCode: ''
      },
      rules: {
        username: [
          { required: true, message: '请输入用户名', trigger: 'blur' },
          { min: 3, max: 20, message: '长度在3-20个字符', trigger: 'blur' }
        ],
        password: [
          { required: true, message: '请输入密码', trigger: 'blur' },
          { min: 6, max: 20, message: '长度在6-20个字符', trigger: 'blur' }
        ]
      },
      rememberMe: false
    };
  },
  mounted() {
    this.loadRememberedCredentials();
  },
  methods: {
    toRegister() {
      this.$router.push("/register");
    },
    createValidCode(data) {
      this.validCode = data
    },
    loadRememberedCredentials() {
      const remember = localStorage.getItem('rememberMe') === 'true';
      if (remember) {
        this.rememberMe = true;
        this.loginForm.username = localStorage.getItem('username') || '';
        this.loginForm.password = localStorage.getItem('password') || '';
      }
    },
    onLogin() {
      this.$refs.loginForm.validate((valid) => {
        if (valid) {
          if (this.loginForm.validCode.toLowerCase() !== this.validCode.toLowerCase()) {
            this.$message.error("验证码错误");
            return;
          }
          request.post("/user/login", this.loginForm)
              .then(res => {
                if (res.code === "0") {
                  this.$message.success("登录成功");
                  if (res.data.token) {
                    localStorage.setItem("token", res.data.token);
                  }
                  if (res.data) {
                    if (res.data.role === 'USER') {
                      localStorage.setItem("frontUser", JSON.stringify(res.data));
                    } else {
                      localStorage.setItem("backUser", JSON.stringify(res.data));
                    }
                  }

                  if (res.data.role !== 'USER') {
                    if (res.data.menuList) {
                      localStorage.setItem("userMenuList", JSON.stringify(res.data.menuList));
                    }
                    setRoutes();
                    this.$router.push('/showView');
                  } else {
                    this.$router.push('/');
                  }

                  if (this.rememberMe) {
                    localStorage.setItem('rememberMe', 'true');
                    localStorage.setItem('username', this.loginForm.username);
                    localStorage.setItem('password', this.loginForm.password);
                  } else {
                    localStorage.removeItem('rememberMe');
                    localStorage.removeItem('username');
                    localStorage.removeItem('password');
                  }
                } else {
                  this.$message.error(res.msg);
                }
              })
              .catch(error => {
                console.error("登录失败:", error);
              });
        }
      });
    }
  }
};
</script>

<style scoped>
.login-container {
  width: 100%;
  max-width: 400px;
  margin: 0 auto;
  padding: 40px 20px;
}

.login-header {
  text-align: center;
  margin-bottom: 30px;
}

.logo-section {
  position: relative;
}

.logo-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #E5EB94 0%, #85ce61 100%);
  border-radius: 16px;
  margin-bottom: 16px;
  box-shadow: 0 4px 12px rgba(103, 194, 58, 0.2);
}

.logo-icon i {
  color: white;
  font-size: 24px;
}

.login-title {
  font-size: 24px;
  font-weight: 600;
  color: #1a202c;
  margin: 0;
}

.login-form {
  margin-top: 0;
}

.validate-container {
  display: flex;
  gap: 12px;
}

.validate-code {
  flex-shrink: 0;
  width: 100px;
  height: 40px;
  border-radius: 8px;
  overflow: hidden;
  border: 1px solid #dcdfe6;
}

.el-form-item {
  margin-bottom: 20px;
}

.login-options {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 20px 0 24px;
}

.button-group {
  margin-top: 24px;
}

.submit-button {
  width: 100%;
  height: 40px;
  font-size: 16px;
  font-weight: 500;
  border-radius: 8px;
}

.form-footer {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 8px;
  margin-top: 20px;
  font-size: 14px;
  color: #64748b;
}

/* 响应式调整 */
@media (max-width: 480px) {
  .login-container {
    padding: 30px 16px;
    max-width: 100%;
  }

  .validate-container {
    gap: 8px;
  }

  .validate-code {
    width: 90px;
  }
}

.login-container {
  animation: slideUp 0.4s ease-out;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>