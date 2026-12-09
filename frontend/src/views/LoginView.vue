
<script setup lang="ts">
import { ref } from 'vue'

const employeeId = ref('')
const password = ref('')
const passwordVisible = ref(false)

const errorMessage = ref('')
const infoMessage = ref('')

function clearMessages() {
  errorMessage.value = ''
  infoMessage.value = ''
}

function handleLogin() {
  clearMessages()

  if (!employeeId.value.trim()) {
    errorMessage.value = '请输入员工工号'
    return
  }

  if (!password.value) {
    errorMessage.value = '请输入登录密码'
    return
  }

  // 当前仅验证前端表单，不执行真实身份认证
  infoMessage.value =
    '表单验证通过。目前尚未连接后端认证服务，请勿使用真实密码。'
}
</script>

<template>
  <main class="login-page">
    <section class="login-shell">

      <!-- 左侧品牌展示区 -->
      <section class="brand-panel">

        <div class="brand-logo">
          <div class="logo-icon">
            <svg viewBox="0 0 24 24" fill="none">
              <rect x="3" y="5" width="18" height="16" rx="3"
                stroke="currentColor" stroke-width="1.8"/>
              <path d="M7 3V7M17 3V7M3 10H21"
                stroke="currentColor" stroke-width="1.8"
                stroke-linecap="round"/>
              <path d="M8 14H11M8 17H15"
                stroke="currentColor" stroke-width="1.8"
                stroke-linecap="round"/>
            </svg>
          </div>

          <div>
            <h2>MeetingHub</h2>
            <span>MEETING ROOM MANAGEMENT</span>
          </div>
        </div>

        <div class="brand-content">
          <p class="eyebrow">INTERNAL MEETING SPACE</p>

          <h1>
            让每一次会议，
            <span>都有序发生。</span>
          </h1>

          <p class="brand-description">
            统一管理会议室资源，实时掌握预约情况，
            让企业内部协作更加高效、有序。
          </p>

          <div class="feature-list">

            <div class="feature-item">
              <div class="feature-number">01</div>
              <div>
                <strong>会议室资源统一管理</strong>
                <p>快速查看会议室状态与可用时间</p>
              </div>
            </div>

            <div class="feature-item">
              <div class="feature-number">02</div>
              <div>
                <strong>在线预约与时间管理</strong>
                <p>灵活安排会议，减少时间冲突</p>
              </div>
            </div>

            <div class="feature-item">
              <div class="feature-number">03</div>
              <div>
                <strong>员工账号统一认证</strong>
                <p>通过企业账号安全访问系统</p>
              </div>
            </div>

          </div>
        </div>

        <div class="brand-footer">
          ENTERPRISE MEETING MANAGEMENT SYSTEM
        </div>

        <div class="decorative-circle circle-one"></div>
        <div class="decorative-circle circle-two"></div>
      </section>

      <!-- 右侧登录区 -->
      <section class="form-panel">

        <div class="login-card">

          <div class="form-heading">
            <span class="welcome-label">WELCOME BACK</span>
            <h2>员工登录</h2>
            <p>请输入管理员分配的员工账号和密码</p>
          </div>

          <form @submit.prevent="handleLogin">

            <!-- 员工工号 -->
            <div class="form-group">
              <label for="employee-id">
                员工工号
              </label>

              <div class="input-wrapper">
                <svg viewBox="0 0 24 24" fill="none">
                  <circle cx="12" cy="8" r="4"
                    stroke="currentColor" stroke-width="1.7"/>
                  <path d="M4 21C4 16.8 7.6 14 12 14
                    C16.4 14 20 16.8 20 21"
                    stroke="currentColor" stroke-width="1.7"
                    stroke-linecap="round"/>
                </svg>

                <input
                  id="employee-id"
                  v-model="employeeId"
                  type="text"
                  placeholder="请输入员工工号"
                  autocomplete="username"
                  maxlength="64"
                  required
                  @input="clearMessages"
                />
              </div>
            </div>

            <!-- 登录密码 -->
            <div class="form-group">
              <label for="employee-password">
                登录密码
              </label>

              <div class="input-wrapper">
                <svg viewBox="0 0 24 24" fill="none">
                  <rect x="4" y="10" width="16" height="11"
                    rx="2" stroke="currentColor" stroke-width="1.7"/>
                  <path d="M8 10V7a4 4 0 0 1 8 0v3"
                    stroke="currentColor" stroke-width="1.7"
                    stroke-linecap="round"/>
                  <circle cx="12" cy="15" r="1"
                    fill="currentColor"/>
                </svg>

                <input
                  id="employee-password"
                  v-model="password"
                  :type="passwordVisible ? 'text' : 'password'"
                  placeholder="请输入登录密码"
                  autocomplete="current-password"
                  required
                  @input="clearMessages"
                />

                <button
                  type="button"
                  class="password-toggle"
                  :aria-label="passwordVisible ? '隐藏密码' : '显示密码'"
                  @click="passwordVisible = !passwordVisible"
                >
                  <svg v-if="!passwordVisible"
                    viewBox="0 0 24 24" fill="none">
                    <path d="M2 12S5.5 5 12 5s10 7 10 7-3.5 7-10 7S2 12 2 12Z"
                      stroke="currentColor" stroke-width="1.7"/>
                    <circle cx="12" cy="12" r="3"
                      stroke="currentColor" stroke-width="1.7"/>
                  </svg>

                  <svg v-else viewBox="0 0 24 24" fill="none">
                    <path d="M3 3L21 21M10.6 10.6
                      A2 2 0 0 0 13.4 13.4"
                      stroke="currentColor" stroke-width="1.7"
                      stroke-linecap="round"/>
                    <path d="M9.9 5.3C10.6 5.1
                      11.3 5 12 5c6.5 0 10 7 10 7
                      a15 15 0 0 1-3.2 3.9M6.2 6.2
                      C3.5 8.1 2 12 2 12
                      s3.5 7 10 7c1.1 0 2.1-.2
                      3-.5"
                      stroke="currentColor" stroke-width="1.7"
                      stroke-linecap="round"/>
                  </svg>
                </button>
              </div>
            </div>

            <!-- 错误信息 -->
            <div
              v-if="errorMessage"
              class="message message-error"
              role="alert"
            >
              {{ errorMessage }}
            </div>

            <!-- 演示信息 -->
            <div
              v-if="infoMessage"
              class="message message-info"
              role="status"
            >
              {{ infoMessage }}
            </div>

            <button type="submit" class="login-button">
              登录系统
              <span>→</span>
            </button>

          </form>

          <div class="login-notice">
            <svg viewBox="0 0 24 24" fill="none">
              <path d="M12 3L20 6V11
                C20 16 16.5 19.5 12 21
                C7.5 19.5 4 16 4 11V6L12 3Z"
                stroke="currentColor" stroke-width="1.6"/>
              <path d="M9 12L11 14L15.5 9.5"
                stroke="currentColor" stroke-width="1.6"
                stroke-linecap="round"
                stroke-linejoin="round"/>
            </svg>

            <span>
              账号由系统管理员统一分配
            </span>
          </div>

        </div>

        <div class="form-footer">
          © 2026 MeetingHub · Enterprise Internal System
        </div>

      </section>

    </section>
  </main>
</template>

<style scoped>
.login-page {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 36px;
  background:
    radial-gradient(circle at 10% 15%, #dce9fa 0, transparent 35%),
    radial-gradient(circle at 90% 85%, #e2eaf6 0, transparent 35%),
    #f2f5fa;
}

.login-shell {
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  width: min(1120px, 100%);
  min-height: 680px;
  overflow: hidden;
  background: #ffffff;
  border: 1px solid #e7ebf1;
  border-radius: 24px;
  box-shadow: 0 24px 70px rgba(31, 51, 79, 0.12);
}

.brand-panel {
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  overflow: hidden;
  padding: 52px;
  color: #ffffff;
  background: linear-gradient(145deg, #142a48, #203f65 70%, #28547d);
}

.brand-panel > * {
  position: relative;
  z-index: 1;
}

.brand-logo {
  display: flex;
  align-items: center;
  gap: 13px;
}

.logo-icon {
  display: grid;
  width: 46px;
  height: 46px;
  place-items: center;
  color: #ffffff;
  background: rgba(255, 255, 255, 0.13);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 13px;
}

.logo-icon svg {
  width: 25px;
  height: 25px;
}

.brand-logo h2 {
  margin: 0;
  font-size: 21px;
  font-weight: 700;
  letter-spacing: 0.3px;
}

.brand-logo span {
  display: block;
  margin-top: 4px;
  color: #a9bfd9;
  font-size: 9px;
  letter-spacing: 1.5px;
}

.brand-content {
  max-width: 440px;
  margin: 55px 0;
}

.eyebrow,
.welcome-label {
  color: #86b7ef;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
}

.brand-content h1 {
  margin: 24px 0 18px;
  font-size: clamp(34px, 4vw, 49px);
  line-height: 1.35;
  letter-spacing: 1px;
}

.brand-content h1 span {
  color: #8fc1fa;
}

.brand-description {
  max-width: 365px;
  color: #c1d0e2;
  font-size: 14px;
  line-height: 2;
}

.feature-list {
  display: grid;
  gap: 25px;
  margin-top: 48px;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 16px;
}

.feature-number {
  display: grid;
  width: 39px;
  height: 39px;
  flex-shrink: 0;
  place-items: center;
  color: #a9cefa;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 11px;
  font-size: 11px;
  font-weight: 700;
}

.feature-item strong {
  display: block;
  font-size: 13px;
}

.feature-item p {
  margin: 6px 0 0;
  color: #a9bfd9;
  font-size: 11px;
}

.brand-footer {
  color: #829bb8;
  font-size: 9px;
  letter-spacing: 1.4px;
}

.decorative-circle {
  position: absolute;
  z-index: 0;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 50%;
}

.circle-one {
  right: -180px;
  top: 15%;
  width: 450px;
  height: 450px;
}

.circle-two {
  right: -100px;
  top: 23%;
  width: 290px;
  height: 290px;
}

.form-panel {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 55px;
}

.login-card {
  width: 100%;
  max-width: 360px;
}

.form-heading {
  margin-bottom: 38px;
}

.form-heading h2 {
  margin: 14px 0 9px;
  color: #192a40;
  font-size: 28px;
}

.form-heading p {
  margin: 0;
  color: #8994a4;
  font-size: 13px;
}

.form-group {
  margin-bottom: 23px;
}

.form-group label {
  display: block;
  margin-bottom: 10px;
  color: #344255;
  font-size: 13px;
  font-weight: 600;
}

.input-wrapper {
  display: flex;
  align-items: center;
  gap: 11px;
  height: 51px;
  padding: 0 14px;
  border: 1px solid #dce3ec;
  border-radius: 9px;
  background: #ffffff;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.input-wrapper:focus-within {
  border-color: #4b82c3;
  box-shadow: 0 0 0 3px rgba(75, 130, 195, 0.11);
}

.input-wrapper > svg {
  width: 19px;
  height: 19px;
  flex-shrink: 0;
  color: #8a9aad;
}

.input-wrapper input {
  width: 100%;
  min-width: 0;
  height: 100%;
  padding: 0;
  color: #253449;
  background: transparent;
  border: none;
  outline: none;
  font-size: 13px;
}

.input-wrapper input::placeholder {
  color: #b0bac7;
}

.password-toggle {
  display: grid;
  width: 30px;
  height: 30px;
  flex-shrink: 0;
  place-items: center;
  color: #8a9aad;
  background: transparent;
  border: none;
  border-radius: 5px;
}

.password-toggle:hover {
  color: #356fb5;
  background: #f0f5fb;
}

.password-toggle svg {
  width: 19px;
  height: 19px;
}

.login-button {
  display: flex;
  width: 100%;
  height: 51px;
  align-items: center;
  justify-content: center;
  gap: 12px;
  margin-top: 29px;
  color: #ffffff;
  background: linear-gradient(100deg, #285b96, #397ec3);
  border: none;
  border-radius: 9px;
  font-size: 14px;
  font-weight: 600;
  box-shadow: 0 6px 16px rgba(43, 103, 168, 0.2);
  transition: transform 0.2s, box-shadow 0.2s;
}

.login-button:hover {
  transform: translateY(-1px);
  box-shadow: 0 9px 20px rgba(43, 103, 168, 0.28);
}

.login-button span {
  font-size: 19px;
}

.message {
  padding: 11px 13px;
  border-radius: 7px;
  font-size: 12px;
  line-height: 1.6;
}

.message-error {
  color: #b42318;
  background: #fff1f0;
}

.message-info {
  color: #24568a;
  background: #edf5ff;
}

.login-notice {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-top: 28px;
  color: #8996a6;
  font-size: 11px;
}

.login-notice svg {
  width: 17px;
  height: 17px;
  flex-shrink: 0;
}

.form-footer {
  margin-top: 65px;
  color: #a0a9b6;
  font-size: 10px;
  text-align: center;
}

@media (max-width: 850px) {
  .login-page {
    padding: 20px;
  }

  .login-shell {
    grid-template-columns: 1fr;
    max-width: 540px;
  }

  .brand-panel {
    min-height: 390px;
    padding: 35px;
  }

  .brand-content {
    margin: 35px 0;
  }

  .feature-list {
    display: none;
  }

  .brand-footer {
    display: none;
  }

  .form-panel {
    padding: 45px 35px;
  }

  .form-footer {
    margin-top: 35px;
  }
}

@media (max-width: 480px) {
  .login-page {
    padding: 0;
    background: #ffffff;
  }

  .login-shell {
    min-height: 100vh;
    border: none;
    border-radius: 0;
    box-shadow: none;
  }

  .brand-panel {
    min-height: 280px;
    padding: 27px;
  }

  .brand-content {
    margin: 28px 0 0;
  }

  .brand-content h1 {
    margin-top: 15px;
    font-size: 34px;
  }

  .brand-description {
    font-size: 12px;
  }

  .form-panel {
    padding: 38px 27px;
  }

  .form-footer {
    font-size: 9px;
  }
}
</style>
