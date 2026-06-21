<script setup lang="ts">
import { computed, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

const isLogin = computed(() => route.path === '/login')

const email = ref('')
const password = ref('')
const username = ref('')
const rememberMe = ref(true)
const acceptTerms = ref(true)
const showPassword = ref(false)

function toggleScreen() {
  router.push(isLogin.value ? '/register' : '/login')
}

function handleSubmit() {
  /* wire up backend here */
}

const strengthLevel = computed(() => {
  const len = password.value.length
  if (len === 0) return 0
  if (len < 4) return 1
  if (len < 8) return 2
  if (len < 12) return 3
  return 4
})

const strengthBars = computed(() => {
  const s = strengthLevel.value
  const g = '#5a7d4f',
    au = '#c9a23f',
    em = '#e0d8c4',
    r = '#b84040'
  if (s === 0) return [em, em, em, em]
  if (s === 1) return [r, em, em, em]
  if (s === 2) return [g, g, em, em]
  if (s === 3) return [g, g, au, em]
  return [g, g, g, g]
})

const strengthLabel = computed(() => {
  const s = strengthLevel.value
  if (s === 0) return ''
  if (s === 1) return 'Слабый пароль — добавьте длины'
  if (s === 2) return 'Средний пароль — добавьте символ'
  if (s === 3) return 'Надёжный пароль — добавьте символ для максимума'
  return 'Отличный пароль!'
})

const artKicker = computed(() => (isLogin.value ? 'снова в игру' : 'присоединяйтесь к столу'))
const artTitle = computed(() =>
  isLogin.value ? 'С возвращением, искатель приключений.' : 'Соберите первого героя бесплатно.',
)
const artText = computed(() =>
  isLogin.value
    ? 'Ваши персонажи и кампании ждут. Войдите, чтобы продолжить историю.'
    : 'Аккаунт открывает гибкие листы персонажей, кампании для группы и дайс-движок.',
)
const formTitle = computed(() => (isLogin.value ? 'Вход' : 'Создать аккаунт'))
const formSub = computed(() =>
  isLogin.value ? 'Введите данные, чтобы продолжить' : 'Пара полей — и вы за столом',
)
const submitLabel = computed(() => (isLogin.value ? 'Войти' : 'Создать аккаунт'))
const switchText = computed(() => (isLogin.value ? 'Ещё нет аккаунта?' : 'Уже есть аккаунт?'))
const switchAction = computed(() => (isLogin.value ? 'Зарегистрироваться' : 'Войти'))
</script>

<template>
  <div class="auth-page">
    <div class="auth-card">
      <!-- ===== ART PANEL ===== -->
      <div class="art-panel">
        <div class="art-dots" aria-hidden="true"></div>
        <div class="art-glow" aria-hidden="true"></div>

        <div class="art-top">
          <a href="/" class="back-link">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" aria-hidden="true">
              <path
                d="M19 12H5M5 12l7-7M5 12l7 7"
                stroke="currentColor"
                stroke-width="1.7"
                stroke-linecap="round"
                stroke-linejoin="round"
              />
            </svg>
            На главную
          </a>

          <div class="art-logo">
            <div class="logo-icon">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path
                  d="M12 2 L21 7 V17 L12 22 L3 17 V7 Z"
                  stroke="#c9a23f"
                  stroke-width="1.3"
                  stroke-linejoin="round"
                />
                <path
                  d="M12 7 L16.5 9.5 V14.5 L12 17 L7.5 14.5 V9.5 Z"
                  fill="#c9a23f"
                  fill-opacity="0.18"
                  stroke="#c9a23f"
                  stroke-width="1"
                />
              </svg>
            </div>
            <span class="logo-text">TTRPG Assistant</span>
          </div>
        </div>

        <div class="art-content">
          <div class="art-kicker">✦ {{ artKicker }}</div>
          <h2 class="art-title">{{ artTitle }}</h2>
          <p class="art-text">{{ artText }}</p>
        </div>

        <div class="art-trust">
          <span class="trust-star">★</span>
          D&amp;D 5e &amp; Fate · бесплатный старт · без установки
        </div>
      </div>

      <!-- ===== FORM PANEL ===== -->
      <div class="form-panel">
        <!--
          .form-card is unstyled on desktop (form-panel is the visual container).
          On mobile it becomes the floating parchment card.
        -->
        <div class="form-card">
          <h1 class="form-title">{{ formTitle }}</h1>
          <p class="form-sub">{{ formSub }}</p>

          <form @submit.prevent="handleSubmit" novalidate>
            <div class="fields">
              <!-- LOGIN FIELDS -->
              <template v-if="isLogin">
                <div class="field">
                  <label class="field-label" for="auth-email">Эл. почта</label>
                  <div class="input-wrap">
                    <svg
                      class="input-icon"
                      width="17"
                      height="17"
                      viewBox="0 0 24 24"
                      fill="none"
                      aria-hidden="true"
                    >
                      <rect
                        x="3"
                        y="5"
                        width="18"
                        height="14"
                        rx="2.5"
                        stroke="#a89a7d"
                        stroke-width="1.5"
                      />
                      <path d="m4 7 8 6 8-6" stroke="#a89a7d" stroke-width="1.5" />
                    </svg>
                    <input
                      id="auth-email"
                      v-model="email"
                      type="email"
                      class="input"
                      placeholder="you@example.com"
                      autocomplete="email"
                    />
                  </div>
                </div>

                <div class="field">
                  <div class="field-header">
                    <label class="field-label" for="auth-password">Пароль</label>
                    <a href="/forgot" class="field-link">Забыли?</a>
                  </div>
                  <div class="input-wrap">
                    <svg
                      class="input-icon"
                      width="17"
                      height="17"
                      viewBox="0 0 24 24"
                      fill="none"
                      aria-hidden="true"
                    >
                      <rect
                        x="5"
                        y="11"
                        width="14"
                        height="9"
                        rx="2"
                        stroke="#a89a7d"
                        stroke-width="1.5"
                      />
                      <path d="M8 11V8a4 4 0 0 1 8 0v3" stroke="#a89a7d" stroke-width="1.5" />
                    </svg>
                    <input
                      id="auth-password"
                      v-model="password"
                      :type="showPassword ? 'text' : 'password'"
                      class="input"
                      placeholder="••••••••"
                      autocomplete="current-password"
                    />
                    <button
                      type="button"
                      class="eye-btn"
                      :aria-label="showPassword ? 'Скрыть пароль' : 'Показать пароль'"
                      @click="showPassword = !showPassword"
                    >
                      <svg
                        width="18"
                        height="18"
                        viewBox="0 0 24 24"
                        fill="none"
                        aria-hidden="true"
                      >
                        <path
                          d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7-10-7-10-7Z"
                          stroke="#a89a7d"
                          stroke-width="1.5"
                        />
                        <circle cx="12" cy="12" r="2.5" stroke="#a89a7d" stroke-width="1.5" />
                        <path
                          v-if="showPassword"
                          d="M3 3l18 18"
                          stroke="#a89a7d"
                          stroke-width="1.5"
                          stroke-linecap="round"
                        />
                      </svg>
                    </button>
                  </div>
                </div>

                <label class="checkbox-label">
                  <input v-model="rememberMe" type="checkbox" class="sr-only" />
                  <span class="checkbox" :class="{ 'checkbox--on': rememberMe }" aria-hidden="true">
                    <svg v-if="rememberMe" width="11" height="11" viewBox="0 0 24 24" fill="none">
                      <path
                        d="M5 12l4 4 10-10"
                        stroke="#fff"
                        stroke-width="2.4"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                      />
                    </svg>
                  </span>
                  Запомнить меня
                </label>
              </template>

              <!-- REGISTER FIELDS -->
              <template v-else>
                <div class="field">
                  <label class="field-label" for="auth-username">Имя пользователя</label>
                  <div class="input-wrap">
                    <svg
                      class="input-icon"
                      width="17"
                      height="17"
                      viewBox="0 0 24 24"
                      fill="none"
                      aria-hidden="true"
                    >
                      <circle cx="12" cy="8" r="3.4" stroke="#a89a7d" stroke-width="1.5" />
                      <path
                        d="M5 20c0-3.5 3-6 7-6s7 2.5 7 6"
                        stroke="#a89a7d"
                        stroke-width="1.5"
                        stroke-linecap="round"
                      />
                    </svg>
                    <input
                      id="auth-username"
                      v-model="username"
                      type="text"
                      class="input"
                      placeholder="Ваш_ник"
                      autocomplete="username"
                    />
                  </div>
                </div>

                <div class="field">
                  <label class="field-label" for="auth-email-reg">Эл. почта</label>
                  <div class="input-wrap">
                    <svg
                      class="input-icon"
                      width="17"
                      height="17"
                      viewBox="0 0 24 24"
                      fill="none"
                      aria-hidden="true"
                    >
                      <rect
                        x="3"
                        y="5"
                        width="18"
                        height="14"
                        rx="2.5"
                        stroke="#a89a7d"
                        stroke-width="1.5"
                      />
                      <path d="m4 7 8 6 8-6" stroke="#a89a7d" stroke-width="1.5" />
                    </svg>
                    <input
                      id="auth-email-reg"
                      v-model="email"
                      type="email"
                      class="input"
                      placeholder="you@example.com"
                      autocomplete="email"
                    />
                  </div>
                </div>

                <div class="field">
                  <label class="field-label" for="auth-password-reg">Пароль</label>
                  <div class="input-wrap">
                    <svg
                      class="input-icon"
                      width="17"
                      height="17"
                      viewBox="0 0 24 24"
                      fill="none"
                      aria-hidden="true"
                    >
                      <rect
                        x="5"
                        y="11"
                        width="14"
                        height="9"
                        rx="2"
                        stroke="#a89a7d"
                        stroke-width="1.5"
                      />
                      <path d="M8 11V8a4 4 0 0 1 8 0v3" stroke="#a89a7d" stroke-width="1.5" />
                    </svg>
                    <input
                      id="auth-password-reg"
                      v-model="password"
                      type="password"
                      class="input"
                      placeholder="••••••••"
                      autocomplete="new-password"
                    />
                  </div>
                  <div class="strength-bars" aria-hidden="true">
                    <span
                      v-for="(color, i) in strengthBars"
                      :key="i"
                      class="strength-bar"
                      :style="{ background: color }"
                    ></span>
                  </div>
                  <div v-if="strengthLabel" class="strength-label">{{ strengthLabel }}</div>
                </div>

                <label class="checkbox-label checkbox-label--tall">
                  <input v-model="acceptTerms" type="checkbox" class="sr-only" />
                  <span
                    class="checkbox checkbox--top"
                    :class="{ 'checkbox--on': acceptTerms }"
                    aria-hidden="true"
                  >
                    <svg v-if="acceptTerms" width="11" height="11" viewBox="0 0 24 24" fill="none">
                      <path
                        d="M5 12l4 4 10-10"
                        stroke="#fff"
                        stroke-width="2.4"
                        stroke-linecap="round"
                        stroke-linejoin="round"
                      />
                    </svg>
                  </span>
                  Я принимаю условия использования и политику конфиденциальности
                </label>
              </template>
            </div>

            <button type="submit" class="submit-btn">
              {{ submitLabel }}
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path
                  d="M5 12h14M13 6l6 6-6 6"
                  stroke="currentColor"
                  stroke-width="1.8"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                />
              </svg>
            </button>
          </form>

          <div class="divider">
            <span class="divider-line"></span>
            <span class="divider-text">или</span>
            <span class="divider-line"></span>
          </div>

          <div class="social-row">
            <button class="social-btn" type="button">
              <span class="google-icon" aria-hidden="true"></span>
              Google
            </button>
            <button class="social-btn" type="button">
              <svg width="15" height="15" viewBox="0 0 24 24" fill="#5865F2" aria-hidden="true">
                <path
                  d="M20 5a18 18 0 0 0-4.5-1.4l-.3.5A16 16 0 0 1 18 5.5 16 16 0 0 0 6 5.5a16 16 0 0 1 2.8-1.4l-.3-.5A18 18 0 0 0 4 5C1.5 8.7.9 12.4 1.2 16a18 18 0 0 0 5.4 2.7l.4-.6c-.6-.2-1.2-.5-1.8-.9l.4-.3a13 13 0 0 0 11 0l.4.3c-.6.4-1.2.7-1.8.9l.4.6A18 18 0 0 0 22.8 16c.4-4.2-.6-7.9-2.8-11ZM8.5 13.8c-.9 0-1.6-.8-1.6-1.8s.7-1.8 1.6-1.8 1.6.8 1.6 1.8-.7 1.8-1.6 1.8Zm7 0c-.9 0-1.6-.8-1.6-1.8s.7-1.8 1.6-1.8 1.6.8 1.6 1.8-.7 1.8-1.6 1.8Z"
                />
              </svg>
              Discord
            </button>
          </div>
        </div>
        <!-- /.form-card -->

        <div class="form-switch">
          {{ switchText }}
          <button type="button" class="switch-link" @click="toggleScreen">
            {{ switchAction }}
          </button>
        </div>
      </div>
      <!-- /.form-panel -->
    </div>
  </div>
</template>

<style scoped>
/* ===== PAGE ===== */
.auth-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 24px;
  background:
    radial-gradient(120% 90% at 80% -10%, rgba(124, 92, 214, 0.16), transparent 55%),
    radial-gradient(70% 60% at 0% 110%, rgba(201, 162, 63, 0.07), transparent 60%), #0f0b08;
}

/* ===== CARD ===== */
.auth-card {
  width: 920px;
  max-width: 100%;
  display: grid;
  grid-template-columns: 0.85fr 1fr;
  border: 1px solid #2a2218;
  border-radius: 24px;
  overflow: hidden;
  box-shadow: 0 40px 90px rgba(0, 0, 0, 0.6);
}

/* ===== ART PANEL ===== */
.art-panel {
  position: relative;
  background: linear-gradient(165deg, #1c1530, #120d1f 60%, #0e0a14);
  padding: 34px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-height: 540px;
  overflow: hidden;
}

.art-dots {
  position: absolute;
  inset: 0;
  background-image:
    radial-gradient(circle at 25% 20%, rgba(255, 255, 255, 0.05) 1px, transparent 1px),
    radial-gradient(circle at 70% 55%, rgba(201, 162, 63, 0.06) 1.5px, transparent 1.5px);
  background-size:
    80px 80px,
    120px 120px;
  pointer-events: none;
}

.art-glow {
  position: absolute;
  width: 340px;
  height: 340px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(124, 92, 214, 0.22), transparent 70%);
  top: -80px;
  right: -120px;
  filter: blur(8px);
  pointer-events: none;
}

.art-top {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.back-link {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-family: 'Spectral', Georgia, serif;
  font-size: 12.5px;
  color: #6b5f7a;
  text-decoration: none;
  transition: color 0.15s;
  width: fit-content;
}

.back-link:hover {
  color: #c2aef0;
}

.art-logo {
  display: flex;
  align-items: center;
  gap: 11px;
}

.logo-icon {
  width: 38px;
  height: 38px;
  border-radius: 11px;
  background: linear-gradient(150deg, #2a2114, #171109);
  border: 1px solid #4a3c22;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: inset 0 1px 0 rgba(201, 154, 47, 0.25);
  flex-shrink: 0;
}

.logo-text {
  font-family: 'Marcellus', serif;
  font-size: 19px;
  color: #efe7d6;
  letter-spacing: 0.03em;
}

.art-content {
  position: relative;
}

.art-kicker {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  font-family: 'Spectral', Georgia, serif;
  font-size: 11px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #c2aef0;
  border: 1px solid rgba(124, 92, 214, 0.4);
  background: rgba(124, 92, 214, 0.1);
  border-radius: 30px;
  padding: 5px 12px;
  margin-bottom: 18px;
}

.art-title {
  font-family: 'Marcellus', serif;
  font-size: 34px;
  line-height: 1.12;
  color: #f4eddd;
  margin: 0;
}

.art-text {
  font-family: 'Spectral', Georgia, serif;
  font-size: 14.5px;
  line-height: 1.55;
  color: #a59a86;
  margin: 14px 0 0;
  max-width: 300px;
}

.art-trust {
  position: relative;
  display: flex;
  align-items: center;
  gap: 9px;
  font-family: 'Spectral', Georgia, serif;
  font-size: 12.5px;
  color: #8a7f6c;
}

.trust-star {
  color: #c9a23f;
}

/* ===== FORM PANEL ===== */
.form-panel {
  background: radial-gradient(120% 80% at 100% 0%, #f6f1e6, #ece4d2 80%);
  padding: 42px 44px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.form-card {
  /* transparent on desktop — form-panel provides the visual container */
}

.form-title {
  font-family: 'Marcellus', serif;
  font-size: 30px;
  color: #241d14;
  margin: 0 0 6px;
}

.form-sub {
  font-family: 'Spectral', Georgia, serif;
  font-size: 14px;
  color: #6f6657;
  margin: 0 0 26px;
}

/* ===== FIELDS ===== */
.fields {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.field-label {
  font-family: 'Spectral', Georgia, serif;
  font-size: 12.5px;
  color: #7a7060;
}

.field-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.field-link {
  font-family: 'Spectral', Georgia, serif;
  font-size: 12.5px;
  color: #7c5cd6;
  text-decoration: none;
}

.field-link:hover {
  text-decoration: underline;
}

.input-wrap {
  height: 48px;
  border: 1px solid #d8cfb9;
  border-radius: 12px;
  background: #fff;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 0 14px;
  transition:
    border-color 0.15s,
    box-shadow 0.15s;
}

.input-wrap:focus-within {
  border-color: #7c5cd6;
  box-shadow: 0 0 0 3px rgba(124, 92, 214, 0.12);
}

.input-icon {
  flex-shrink: 0;
}

.input {
  flex: 1;
  font-family: 'Spectral', Georgia, serif;
  font-size: 15px;
  color: #241d14;
  border: none;
  outline: none;
  background: transparent;
  min-width: 0;
}

.input::placeholder {
  color: #c0b49e;
  letter-spacing: 0;
}

.eye-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  display: flex;
  align-items: center;
  flex-shrink: 0;
}

/* ===== CHECKBOX ===== */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 9px;
  font-family: 'Spectral', Georgia, serif;
  font-size: 13.5px;
  color: #6f6657;
  cursor: pointer;
  user-select: none;
}

.checkbox-label--tall {
  align-items: flex-start;
  font-size: 13px;
  line-height: 1.4;
}

.checkbox {
  width: 18px;
  height: 18px;
  border-radius: 5px;
  border: 1.5px solid #c0b49e;
  background: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition:
    background 0.15s,
    border-color 0.15s;
}

.checkbox--top {
  margin-top: 1px;
}

.checkbox--on {
  background: #7c5cd6;
  border-color: #7c5cd6;
}

/* ===== STRENGTH METER ===== */
.strength-bars {
  display: flex;
  gap: 5px;
  margin-top: 8px;
}

.strength-bar {
  flex: 1;
  height: 4px;
  border-radius: 3px;
  transition: background 0.2s;
}

.strength-label {
  font-family: 'Spectral', Georgia, serif;
  font-size: 11.5px;
  color: #9a8d72;
  margin-top: 5px;
}

/* ===== SUBMIT ===== */
.submit-btn {
  margin-top: 24px;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 9px;
  font-family: 'Spectral', Georgia, serif;
  font-size: 16px;
  font-weight: 500;
  color: #fff;
  background: linear-gradient(180deg, #7c5cd6, #6647bc);
  border: 1px solid #5a3da8;
  border-radius: 13px;
  padding: 15px;
  cursor: pointer;
  box-shadow:
    0 8px 22px rgba(124, 92, 214, 0.4),
    inset 0 1px 0 rgba(255, 255, 255, 0.2);
  transition: background 0.15s;
}

.submit-btn:hover {
  background: linear-gradient(180deg, #8a6ae0, #7456cb);
}

/* ===== DIVIDER ===== */
.divider {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 22px 0;
}

.divider-line {
  flex: 1;
  height: 1px;
  background: #d8cfb9;
}

.divider-text {
  font-family: 'Spectral', Georgia, serif;
  font-size: 12px;
  color: #9a8d72;
}

/* ===== SOCIAL ===== */
.social-row {
  display: flex;
  gap: 11px;
}

.social-btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  font-family: 'Spectral', Georgia, serif;
  font-size: 13.5px;
  color: #332a1e;
  background: #fff;
  border: 1px solid #d8cfb9;
  border-radius: 11px;
  padding: 11px;
  cursor: pointer;
  transition:
    background 0.15s,
    border-color 0.15s;
}

.social-btn:hover {
  background: #faf7f0;
  border-color: #c0b49e;
}

.google-icon {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: conic-gradient(from -45deg, #ea4335, #fbbc05, #34a853, #4285f4, #ea4335);
  flex-shrink: 0;
}

/* ===== SWITCH ===== */
.form-switch {
  text-align: center;
  margin-top: 22px;
  font-family: 'Spectral', Georgia, serif;
  font-size: 13.5px;
  color: #6f6657;
}

.switch-link {
  background: none;
  border: none;
  padding: 0;
  font-family: 'Spectral', Georgia, serif;
  font-size: 13.5px;
  color: #7c5cd6;
  font-weight: 500;
  cursor: pointer;
}

.switch-link:hover {
  text-decoration: underline;
}

/* ===== MOBILE ===== */
@media (max-width: 680px) {
  .auth-page {
    align-items: flex-start;
    padding: 0;
    background: linear-gradient(180deg, #1c1530 0%, #150f24 34%, #e6dfce 34%, #e6dfce 100%);
    min-height: 100dvh;
  }

  .auth-card {
    display: block;
    width: 100%;
    border: none;
    border-radius: 0;
    box-shadow: none;
  }

  /* Art panel becomes dark header */
  .art-panel {
    background: transparent;
    min-height: auto;
    padding: 20px 24px 30px;
    gap: 20px;
    justify-content: flex-start;
  }

  .art-dots,
  .art-glow,
  .art-kicker,
  .art-trust {
    display: none;
  }

  .art-title {
    font-size: 27px;
  }

  .art-text {
    font-size: 13.5px;
    color: #b6a8c4;
    max-width: 100%;
    margin-top: 10px;
  }

  /* Form panel becomes transparent, card gets visual styles */
  .form-panel {
    background: transparent;
    padding: 0 20px 36px;
    justify-content: flex-start;
  }

  .form-card {
    background: #fbf8f0;
    border: 1px solid #e3dbc7;
    border-radius: 20px;
    padding: 22px;
    box-shadow: 0 12px 30px rgba(0, 0, 0, 0.25);
  }

  .form-title {
    font-size: 23px;
    margin-bottom: 4px;
  }

  .form-sub {
    font-size: 12.5px;
    margin-bottom: 18px;
  }

  .fields {
    gap: 13px;
  }

  .input-wrap {
    height: 46px;
    border-radius: 11px;
  }

  .input {
    font-size: 14px;
  }

  .field-label {
    font-size: 11.5px;
  }

  .submit-btn {
    margin-top: 18px;
    font-size: 15px;
    padding: 14px;
    border-radius: 12px;
    box-shadow: 0 6px 18px rgba(124, 92, 214, 0.4);
  }

  .divider {
    margin: 16px 0;
  }

  .social-row {
    gap: 9px;
  }

  .social-btn {
    font-size: 12.5px;
    padding: 10px;
    border-radius: 10px;
    gap: 7px;
  }

  .form-switch {
    margin-top: 18px;
    font-size: 13px;
  }
}
</style>
