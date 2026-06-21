<script setup lang="ts">
import { ref, watch } from 'vue'
import DiceDemo from '@/components/DiceDemo.vue'

const menuOpen = ref(false)

function closeMenu() {
  menuOpen.value = false
}

watch(menuOpen, (open) => {
  document.body.style.overflow = open ? 'hidden' : ''
})
</script>

<template>
  <div class="landing">

    <!-- ========== HERO ========== -->
    <section class="hero">
      <div class="hero-dots" aria-hidden="true"></div>

      <!-- Nav -->
      <div class="wrap nav-wrap">
        <a href="/" class="logo">
          <div class="logo-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" aria-hidden="true">
              <path d="M12 2 L21 7 V17 L12 22 L3 17 V7 Z" stroke="#c9a23f" stroke-width="1.3" stroke-linejoin="round"/>
              <path d="M12 7 L16.5 9.5 V14.5 L12 17 L7.5 14.5 V9.5 Z" fill="#c9a23f" fill-opacity="0.18" stroke="#c9a23f" stroke-width="1"/>
            </svg>
          </div>
          <span class="logo-text">TTRPG Assistant</span>
        </a>
        <nav class="nav-links" aria-label="Основная навигация">
          <a href="#features">Возможности</a>
          <a href="#systems">Системы</a>
          <a href="#how-it-works">Как это работает</a>
        </nav>
        <div class="nav-auth">
          <a href="/login" class="nav-login">Войти</a>
          <a href="/register" class="btn-primary">Регистрация</a>
        </div>
        <!-- Mobile hamburger -->
        <button class="hamburger" :aria-expanded="menuOpen" aria-label="Меню" @click="menuOpen = true">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M4 7h16M4 12h16M4 17h16" stroke="#9a8f7c" stroke-width="1.6" stroke-linecap="round"/>
          </svg>
        </button>
      </div>

      <!-- Hero body -->
      <div class="wrap hero-body">
        <!-- Left: text -->
        <div class="hero-text">
          <div class="hero-badge">✦ для игроков · мастеров · новичков</div>
          <h1 class="hero-headline">
            Создавайте героев.<br>
            Ведите кампании.<br>
            <span class="hero-accent">Бросайте кости.</span>
          </h1>
          <p class="hero-sub">
            Менеджер персонажей настольных ролевых игр: гибкие листы под любую систему,
            кампании для всей группы и кубы — прямо в браузере.
          </p>
          <div class="hero-buttons">
            <button class="btn-primary btn-lg">
              Начать бесплатно
              <svg width="17" height="17" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path d="M5 12h14M13 6l6 6-6 6" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </button>
            <button class="btn-ghost btn-lg">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path d="M7 5l11 7-11 7V5Z" fill="#c9a23f" fill-opacity="0.2" stroke="#c9a23f" stroke-width="1.4" stroke-linejoin="round"/>
              </svg>
              Смотреть демо
            </button>
          </div>
          <div class="hero-trust">
            <span class="trust-item"><span class="trust-star">★</span> бесплатный старт</span>
            <span class="trust-sep">·</span>
            <span class="trust-item">без установки</span>
            <span class="trust-sep">·</span>
            <span class="trust-item">D&amp;D 5e &amp; Fate</span>
          </div>
        </div>

        <!-- Right: character sheet preview -->
        <div class="sheet-wrap">
          <div class="sheet-glow" aria-hidden="true"></div>
          <div class="sheet-card">
            <div class="sheet-header">
              <div class="sheet-avatar">Т</div>
              <div class="sheet-info">
                <div class="sheet-name">Талиэль Ночесвет</div>
                <div class="sheet-class">D&amp;D 5e · Следопыт · ур. 6</div>
              </div>
              <div class="sheet-level-badge">ур. 6</div>
            </div>
            <div class="sheet-abilities">
              <div class="ability">
                <div class="ability-label">СИЛ</div>
                <div class="ability-score">12</div>
                <div class="ability-mod">+1</div>
              </div>
              <div class="ability ability--highlight">
                <div class="ability-label">ЛОВ</div>
                <div class="ability-score">18</div>
                <div class="ability-mod">+4</div>
              </div>
              <div class="ability">
                <div class="ability-label">ТЕЛ</div>
                <div class="ability-score">14</div>
                <div class="ability-mod">+2</div>
              </div>
              <div class="ability">
                <div class="ability-label">ИНТ</div>
                <div class="ability-score">10</div>
                <div class="ability-mod ability-mod--neutral">+0</div>
              </div>
              <div class="ability">
                <div class="ability-label">МУД</div>
                <div class="ability-score">15</div>
                <div class="ability-mod">+2</div>
              </div>
              <div class="ability">
                <div class="ability-label">ХАР</div>
                <div class="ability-score">13</div>
                <div class="ability-mod">+1</div>
              </div>
            </div>
            <div class="sheet-stats">
              <div class="stat">
                <div class="stat-label">КЗ</div>
                <div class="stat-value">16</div>
              </div>
              <div class="stat">
                <div class="stat-label">Хиты</div>
                <div class="stat-value">44</div>
              </div>
              <div class="stat">
                <div class="stat-label">Иниц.</div>
                <div class="stat-value stat-value--accent">+4</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========== FEATURES (parchment) ========== -->
    <section id="features" class="features">
      <div class="wrap">
        <div class="section-label">01 — Возможности</div>
        <h2 class="section-heading section-heading--dark">Всё для вашего стола</h2>
        <p class="section-sub section-sub--dark">От первого персонажа до многолетней кампании — в одном инструменте.</p>
        <div class="feature-grid">
          <div class="feature-card">
            <div class="feature-icon feature-icon--purple">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <circle cx="9" cy="8" r="3.2" stroke="#6647bc" stroke-width="1.5"/>
                <path d="M3.5 19c0-3 2.5-5 5.5-5s5.5 2 5.5 5" stroke="#6647bc" stroke-width="1.5" stroke-linecap="round"/>
                <path d="M15.5 6.2A3 3 0 0 1 18 11m2.5 8c0-2.4-1.4-4.2-3.3-4.8" stroke="#6647bc" stroke-width="1.5" stroke-linecap="round"/>
              </svg>
            </div>
            <div class="feature-content">
              <h3 class="feature-title">Персонажи</h3>
              <p class="feature-desc">Живые листы с характеристиками, навыками, инвентарём и заклинаниями. История изменений в комплекте.</p>
            </div>
          </div>
          <div class="feature-card">
            <div class="feature-icon feature-icon--gold">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <rect x="4" y="4" width="16" height="16" rx="2.5" stroke="#b9892f" stroke-width="1.5"/>
                <path d="M4 9h16M9 9v11" stroke="#b9892f" stroke-width="1.5"/>
              </svg>
            </div>
            <div class="feature-content">
              <h3 class="feature-title">Шаблоны систем</h3>
              <p class="feature-desc">Готовые правила популярных НРИ или собственный шаблон с нужными блоками и полями.</p>
            </div>
          </div>
          <div class="feature-card">
            <div class="feature-icon feature-icon--green">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path d="M5 3v18" stroke="#5a7d4f" stroke-width="1.5" stroke-linecap="round"/>
                <path d="M5 4h11l-2 3 2 3H5" stroke="#5a7d4f" stroke-width="1.5" stroke-linejoin="round"/>
              </svg>
            </div>
            <div class="feature-content">
              <h3 class="feature-title">Кампании</h3>
              <p class="feature-desc">Соберите группу, приглашайте игроков, привязывайте персонажей и управляйте доступом как мастер.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========== GAME SYSTEMS (dark) ========== -->
    <section id="systems" class="game-systems">
      <div class="systems-glow" aria-hidden="true"></div>
      <div class="wrap wrap--rel">
        <div class="section-label section-label--light">02 — Игровые системы</div>
        <h2 class="section-heading section-heading--light">Играйте в свою систему</h2>
        <p class="section-sub section-sub--light">Готовые движки правил — или принесите собственный homebrew-шаблон.</p>
        <div class="systems-grid">
          <div class="system-card">
            <div class="system-icon system-icon--red">
              <svg width="26" height="26" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path d="M12 3 21 8v8l-9 5-9-5V8z" stroke="#e7b5ae" stroke-width="1.3" stroke-linejoin="round"/>
                <path d="M12 8v8M8 10l8 4M16 10l-8 4" stroke="#e7b5ae" stroke-width="1" stroke-opacity="0.6"/>
              </svg>
            </div>
            <div>
              <div class="system-name">D&amp;D 5e</div>
              <div class="system-sub">классы · заклинания</div>
            </div>
          </div>
          <div class="system-card">
            <div class="system-icon system-icon--purple">
              <svg width="26" height="26" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <rect x="5" y="5" width="14" height="14" rx="3" stroke="#cdbcf2" stroke-width="1.3"/>
                <path d="M9 12h6M12 9v6" stroke="#cdbcf2" stroke-width="1.3" stroke-linecap="round"/>
              </svg>
            </div>
            <div>
              <div class="system-name">Fate Core</div>
              <div class="system-sub">аспекты · трюки</div>
            </div>
          </div>
          <div class="system-card">
            <div class="system-icon system-icon--teal">
              <svg width="26" height="26" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <circle cx="12" cy="12" r="8" stroke="#a9dce6" stroke-width="1.3"/>
                <path d="M12 7v5l3 2" stroke="#a9dce6" stroke-width="1.3" stroke-linecap="round"/>
              </svg>
            </div>
            <div>
              <div class="system-name">PbtA</div>
              <div class="system-sub">скоро</div>
            </div>
          </div>
          <div class="system-card system-card--homebrew">
            <div class="system-icon system-icon--dashed">
              <svg width="26" height="26" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path d="M12 5v14M5 12h14" stroke="#b9a3ec" stroke-width="1.6" stroke-linecap="round"/>
              </svg>
            </div>
            <div>
              <div class="system-name system-name--purple">Свой homebrew</div>
              <div class="system-sub">конструктор</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ========== HOW IT WORKS (parchment) ========== -->
    <section id="how-it-works" class="how-it-works">
      <div class="wrap">
        <div class="section-label">03 — Как это работает</div>
        <h2 class="section-heading section-heading--dark">Три шага до стола</h2>
        <div class="steps-grid">
          <div class="step">
            <div class="step-header">
              <div class="step-circle">1</div>
              <div class="step-line"></div>
            </div>
            <h3 class="step-title">Выберите систему</h3>
            <p class="step-desc">D&amp;D 5e, Fate Core или собственный шаблон — он задаёт структуру листа.</p>
          </div>
          <div class="step">
            <div class="step-header">
              <div class="step-circle">2</div>
              <div class="step-line"></div>
            </div>
            <h3 class="step-title">Соберите героя</h3>
            <p class="step-desc">Мастер создания проведёт по характеристикам, навыкам и снаряжению.</p>
          </div>
          <div class="step">
            <div class="step-header">
              <div class="step-circle">3</div>
            </div>
            <h3 class="step-title">Присоединитесь к кампании</h3>
            <p class="step-desc">Примите приглашение мастера или создайте собственную игру.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ========== DICE DEMO (dark) ========== -->
    <section class="dice-section">
      <div class="dice-glow" aria-hidden="true"></div>
      <div class="wrap wrap--rel dice-wrap">
        <div class="section-label section-label--light">04 — Живое демо</div>
        <h2 class="section-heading section-heading--light">Бросьте кости прямо сейчас</h2>
        <p class="section-sub section-sub--light">Аккаунт не нужен — попробуйте дайс-движок.</p>
        <DiceDemo />
      </div>
    </section>

    <!-- ========== CTA ========== -->
    <section class="cta-section">
      <h2 class="cta-heading">Готовы бросить кости?</h2>
      <p class="cta-sub">Создайте бесплатный аккаунт и соберите первого персонажа за пару минут.</p>
      <button class="btn-primary btn-cta">
        Создать аккаунт
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" aria-hidden="true">
          <path d="M5 12h14M13 6l6 6-6 6" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </button>
    </section>

    <!-- ========== FOOTER ========== -->
    <footer class="footer">
      <div class="wrap footer-grid">
        <div class="footer-brand">
          <div class="footer-logo">
            <div class="footer-logo-icon">
              <svg width="17" height="17" viewBox="0 0 24 24" fill="none" aria-hidden="true">
                <path d="M12 2 L21 7 V17 L12 22 L3 17 V7 Z" stroke="#c9a23f" stroke-width="1.3" stroke-linejoin="round"/>
              </svg>
            </div>
            <span class="footer-logo-text">TTRPG Assistant</span>
          </div>
          <p class="footer-desc">Менеджер персонажей и кампаний для настольных ролевых игр.</p>
        </div>
        <div class="footer-col">
          <div class="footer-col-title">Продукт</div>
          <a href="#features" class="footer-link">Возможности</a>
          <a href="#systems" class="footer-link">Системы</a>
          <a href="#dice" class="footer-link">Демо</a>
        </div>
        <div class="footer-col">
          <div class="footer-col-title">Системы</div>
          <span class="footer-link">D&amp;D 5e</span>
          <span class="footer-link">Fate Core</span>
          <span class="footer-link">Homebrew</span>
        </div>
        <div class="footer-col">
          <div class="footer-col-title">Компания</div>
          <span class="footer-link">О проекте</span>
          <span class="footer-link">Контакты</span>
        </div>
      </div>
      <div class="wrap footer-copyright">
        © 2026 TTRPG Assistant
      </div>
    </footer>

    <!-- ========== MOBILE MENU OVERLAY ========== -->
    <div class="mobile-menu" :class="{ 'mobile-menu--open': menuOpen }" role="dialog" aria-modal="true" aria-label="Навигация">
      <div class="mobile-menu-glow" aria-hidden="true"></div>

      <!-- Header row -->
      <div class="mobile-menu-header">
        <a href="/" class="logo mobile-logo" @click="closeMenu">
          <div class="logo-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" aria-hidden="true">
              <path d="M12 2 L21 7 V17 L12 22 L3 17 V7 Z" stroke="#c9a23f" stroke-width="1.3" stroke-linejoin="round"/>
              <path d="M12 7 L16.5 9.5 V14.5 L12 17 L7.5 14.5 V9.5 Z" fill="#c9a23f" fill-opacity="0.18" stroke="#c9a23f" stroke-width="1"/>
            </svg>
          </div>
          <span class="logo-text">TTRPG Assistant</span>
        </a>
        <button class="menu-close" aria-label="Закрыть меню" @click="closeMenu">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M6 6l12 12M18 6L6 18" stroke="#9a8f7c" stroke-width="1.8" stroke-linecap="round"/>
          </svg>
        </button>
      </div>

      <!-- Navigation links -->
      <nav class="mobile-menu-nav" aria-label="Меню навигации">
        <a href="#features" class="mobile-nav-link" @click="closeMenu">Возможности</a>
        <a href="#systems" class="mobile-nav-link" @click="closeMenu">Системы</a>
        <a href="#how-it-works" class="mobile-nav-link" @click="closeMenu">Как это работает</a>
      </nav>

      <div class="mobile-menu-divider"></div>

      <!-- Auth -->
      <div class="mobile-menu-auth">
        <a href="/register" class="btn-primary btn-menu-btn" @click="closeMenu">
          Регистрация
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" aria-hidden="true">
            <path d="M5 12h14M13 6l6 6-6 6" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </a>
        <a href="/login" class="btn-menu-btn btn-menu-ghost" @click="closeMenu">Войти</a>
      </div>
    </div>

  </div>
</template>

<style scoped>
/* ===== LAYOUT HELPERS ===== */
.landing {
  min-height: 100vh;
  background: #0c0907;
}

.wrap {
  max-width: 1180px;
  margin: 0 auto;
  padding: 0 40px;
}

.wrap--rel {
  position: relative;
}

/* ===== BUTTONS ===== */
.btn-primary {
  font-family: 'Spectral', Georgia, serif;
  font-weight: 500;
  color: #fff;
  text-decoration: none;
  background: linear-gradient(180deg, #7c5cd6, #6647bc);
  border: 1px solid #5a3da8;
  border-radius: 11px;
  padding: 10px 22px;
  cursor: pointer;
  box-shadow:
    0 4px 14px rgba(124, 92, 214, 0.35),
    inset 0 1px 0 rgba(255, 255, 255, 0.2);
  font-size: 14.5px;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  transition: background 0.15s;
}

.btn-primary:hover {
  background: linear-gradient(180deg, #8a6ae0, #7456cb);
}

.btn-lg {
  font-size: 16px;
  padding: 15px 30px;
  border-radius: 13px;
  box-shadow:
    0 8px 24px rgba(124, 92, 214, 0.4),
    inset 0 1px 0 rgba(255, 255, 255, 0.2);
}

.btn-ghost {
  font-family: 'Spectral', Georgia, serif;
  font-size: 16px;
  color: #e7ddc9;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid #3a3022;
  border-radius: 13px;
  padding: 15px 26px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 9px;
}

/* ===== HERO ===== */
.hero {
  position: relative;
  background:
    radial-gradient(120% 90% at 70% -10%, rgba(124, 92, 214, 0.22), transparent 55%),
    radial-gradient(80% 70% at 0% 100%, rgba(201, 162, 63, 0.08), transparent 60%),
    linear-gradient(180deg, #0f0b08, #0c0907);
  overflow: hidden;
}

.hero-dots {
  position: absolute;
  inset: 0;
  background-image:
    radial-gradient(circle at 20% 30%, rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    radial-gradient(circle at 70% 60%, rgba(255, 255, 255, 0.025) 1px, transparent 1px);
  background-size: 90px 90px, 140px 140px;
  pointer-events: none;
}

/* Nav */
.nav-wrap {
  display: flex;
  align-items: center;
  gap: 28px;
  padding-top: 24px;
  padding-bottom: 24px;
  position: relative;
}

.logo {
  display: flex;
  align-items: center;
  gap: 11px;
  text-decoration: none;
  flex-shrink: 0;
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
}

.logo-text {
  font-family: 'Marcellus', serif;
  font-size: 21px;
  color: #efe7d6;
  letter-spacing: 0.03em;
}

.nav-links {
  display: flex;
  gap: 26px;
  margin-left: 18px;
}

.nav-links a {
  font-family: 'Spectral', Georgia, serif;
  font-size: 15px;
  color: #9a8f7c;
  text-decoration: none;
  transition: color 0.15s;
}

.nav-links a:hover {
  color: #e7ddc9;
}

.nav-auth {
  margin-left: auto;
  display: flex;
  align-items: center;
  gap: 16px;
}

.nav-login {
  font-family: 'Spectral', Georgia, serif;
  font-size: 15px;
  color: #efe7d6;
  text-decoration: none;
}

.hamburger {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  margin-left: auto;
}

/* Hero body */
.hero-body {
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  gap: 48px;
  align-items: center;
  padding-top: 64px;
  padding-bottom: 88px;
  position: relative;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-family: 'Spectral', Georgia, serif;
  font-size: 12px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: #c2aef0;
  border: 1px solid rgba(124, 92, 214, 0.4);
  background: rgba(124, 92, 214, 0.1);
  border-radius: 30px;
  padding: 6px 14px;
  margin-bottom: 26px;
}

.hero-headline {
  font-family: 'Marcellus', serif;
  font-size: 62px;
  line-height: 1.04;
  color: #f4eddd;
  margin: 0;
  letter-spacing: 0.005em;
}

.hero-accent {
  color: #b9a3ec;
}

.hero-sub {
  font-family: 'Spectral', Georgia, serif;
  font-size: 18px;
  line-height: 1.55;
  color: #a59a86;
  margin: 24px 0 0;
  max-width: 460px;
}

.hero-buttons {
  display: flex;
  gap: 14px;
  align-items: center;
  margin-top: 34px;
  flex-wrap: wrap;
}

.hero-trust {
  display: flex;
  align-items: center;
  gap: 18px;
  margin-top: 24px;
  font-family: 'Spectral', Georgia, serif;
  font-size: 13.5px;
  flex-wrap: wrap;
}

.trust-item {
  color: #8a7f6c;
}

.trust-star {
  color: #c9a23f;
}

.trust-sep {
  color: #4a4234;
}

/* Character sheet preview */
.sheet-wrap {
  position: relative;
}

.sheet-glow {
  position: absolute;
  inset: -20px;
  background: radial-gradient(60% 60% at 60% 30%, rgba(124, 92, 214, 0.35), transparent 70%);
  filter: blur(10px);
  pointer-events: none;
}

.sheet-card {
  position: relative;
  background: linear-gradient(165deg, #f6f0e2, #ece3cf);
  border: 1px solid #d6c9aa;
  border-radius: 20px;
  padding: 22px;
  box-shadow:
    0 30px 70px rgba(0, 0, 0, 0.5),
    inset 0 1px 0 rgba(255, 255, 255, 0.6);
  transform: rotate(1.4deg);
}

.sheet-header {
  display: flex;
  align-items: center;
  gap: 13px;
  margin-bottom: 16px;
}

.sheet-avatar {
  width: 52px;
  height: 52px;
  border-radius: 13px;
  background: linear-gradient(140deg, #3a5a4a, #1d2e25);
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Marcellus', serif;
  font-size: 22px;
  color: #d6efe2;
  border: 1px solid #4d7561;
  flex-shrink: 0;
}

.sheet-info {
  flex: 1;
  min-width: 0;
}

.sheet-name {
  font-family: 'Marcellus', serif;
  font-size: 21px;
  color: #241d14;
  line-height: 1;
}

.sheet-class {
  font-family: 'Spectral', Georgia, serif;
  font-size: 12.5px;
  color: #7a7060;
  margin-top: 4px;
}

.sheet-level-badge {
  font-family: 'Marcellus', serif;
  font-size: 12px;
  color: #3a2e10;
  background: #c9a23f;
  border-radius: 7px;
  padding: 3px 10px;
  white-space: nowrap;
  flex-shrink: 0;
}

.sheet-abilities {
  display: grid;
  grid-template-columns: repeat(6, 1fr);
  gap: 7px;
  margin-bottom: 14px;
}

.ability {
  border: 1px solid #d6c9aa;
  border-radius: 9px;
  background: #fbf7ec;
  padding: 7px 2px;
  text-align: center;
}

.ability--highlight {
  border-color: #c9a23f;
  background: #fbf3df;
}

.ability-label {
  font-family: 'Spectral', Georgia, serif;
  font-size: 9px;
  color: #9a8d72;
  letter-spacing: 0.04em;
}

.ability-score {
  font-family: 'Marcellus', serif;
  font-size: 21px;
  color: #241d14;
  line-height: 1;
}

.ability-mod {
  font-family: 'Spectral', Georgia, serif;
  font-size: 10px;
  color: #6647bc;
}

.ability-mod--neutral {
  color: #a89a7d;
}

.sheet-stats {
  display: flex;
  gap: 9px;
}

.stat {
  flex: 1;
  border: 1px solid #d6c9aa;
  border-radius: 9px;
  background: #fbf7ec;
  padding: 8px;
  text-align: center;
}

.stat-label {
  font-family: 'Spectral', Georgia, serif;
  font-size: 10px;
  color: #9a8d72;
}

.stat-value {
  font-family: 'Marcellus', serif;
  font-size: 19px;
  color: #241d14;
}

.stat-value--accent {
  color: #6647bc;
}

/* ===== FEATURES ===== */
.features {
  background: radial-gradient(120% 80% at 100% 0%, #f3eee1, #e6dfce 70%);
  padding: 78px 0;
}

.section-label {
  font-family: 'Spectral', Georgia, serif;
  font-size: 12px;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: #9a8d72;
  margin-bottom: 10px;
}

.section-label--light {
  color: #8a7f6c;
}

.section-heading {
  font-family: 'Marcellus', serif;
  font-size: 42px;
  margin: 0 0 8px;
}

.section-heading--dark {
  color: #241d14;
}

.section-heading--light {
  color: #f4eddd;
}

.section-sub {
  font-family: 'Spectral', Georgia, serif;
  font-size: 16px;
  margin: 0 0 38px;
  max-width: 520px;
}

.section-sub--dark {
  color: #6f6657;
}

.section-sub--light {
  color: #a59a86;
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.feature-card {
  background: #fbf8f0;
  border: 1px solid #e3dbc7;
  border-radius: 18px;
  padding: 26px;
  box-shadow: 0 2px 14px rgba(120, 95, 40, 0.06);
}

.feature-icon {
  width: 50px;
  height: 50px;
  border-radius: 13px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 18px;
  flex-shrink: 0;
}

.feature-icon--purple {
  background: #f0ecfb;
  border: 1px solid #ddd1f5;
}

.feature-icon--gold {
  background: #f6efdf;
  border: 1px solid #ecdcb8;
}

.feature-icon--green {
  background: #ecf1e6;
  border: 1px solid #d2e0c6;
}

.feature-title {
  font-family: 'Marcellus', serif;
  font-size: 24px;
  color: #241d14;
  margin: 0 0 8px;
}

.feature-desc {
  font-family: 'Spectral', Georgia, serif;
  font-size: 14.5px;
  line-height: 1.55;
  color: #6f6657;
  margin: 0;
}

/* ===== GAME SYSTEMS ===== */
.game-systems {
  background: linear-gradient(180deg, #0f0b08, #120d09);
  padding: 78px 0;
  position: relative;
  overflow: hidden;
}

.systems-glow {
  position: absolute;
  inset: 0;
  background: radial-gradient(60% 80% at 100% 50%, rgba(124, 92, 214, 0.1), transparent 60%);
  pointer-events: none;
}

.systems-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}

.system-card {
  background: #16110b;
  border: 1px solid #2a2218;
  border-radius: 16px;
  padding: 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 14px;
  text-align: center;
}

.system-card--homebrew {
  background: rgba(124, 92, 214, 0.08);
  border: 1px dashed rgba(124, 92, 214, 0.45);
}

.system-icon {
  width: 58px;
  height: 58px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.system-icon--red {
  background: linear-gradient(140deg, #6e3a3a, #341c1c);
  border: 1px solid #7a4242;
}

.system-icon--purple {
  background: linear-gradient(140deg, #4a3a6e, #241a34);
  border: 1px solid #5a4a82;
}

.system-icon--teal {
  background: linear-gradient(140deg, #2f4a52, #162a30);
  border: 1px solid #3a5a62;
}

.system-icon--dashed {
  border: 1px dashed rgba(124, 92, 214, 0.5);
}

.system-name {
  font-family: 'Marcellus', serif;
  font-size: 21px;
  color: #f0eadb;
}

.system-name--purple {
  color: #cdbcf2;
}

.system-sub {
  font-family: 'Spectral', Georgia, serif;
  font-size: 12px;
  color: #8a7f6c;
  margin-top: 3px;
}

/* ===== HOW IT WORKS ===== */
.how-it-works {
  background: radial-gradient(120% 80% at 0% 0%, #f3eee1, #e6dfce 70%);
  padding: 78px 0;
}

.steps-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.step {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.step-header {
  display: flex;
  align-items: center;
  gap: 14px;
}

.step-circle {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: linear-gradient(180deg, #7c5cd6, #6647bc);
  border: 1px solid #5a3da8;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Marcellus', serif;
  font-size: 22px;
  color: #fff;
  box-shadow: 0 4px 14px rgba(124, 92, 214, 0.3);
  flex-shrink: 0;
}

.step-line {
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, #cdbf9f, transparent);
}

.step-title {
  font-family: 'Marcellus', serif;
  font-size: 23px;
  color: #241d14;
  margin: 0;
}

.step-desc {
  font-family: 'Spectral', Georgia, serif;
  font-size: 14.5px;
  line-height: 1.55;
  color: #6f6657;
  margin: 0;
}

/* ===== DICE DEMO ===== */
.dice-section {
  background: linear-gradient(180deg, #120d09, #0c0907);
  padding: 78px 0;
  position: relative;
  overflow: hidden;
}

.dice-glow {
  position: absolute;
  inset: 0;
  background: radial-gradient(50% 70% at 50% 40%, rgba(124, 92, 214, 0.14), transparent 60%);
  pointer-events: none;
}

.dice-wrap {
  text-align: center;
  max-width: 760px;
}

/* ===== CTA ===== */
.cta-section {
  background:
    radial-gradient(80% 140% at 50% 0%, rgba(124, 92, 214, 0.25), transparent 60%),
    linear-gradient(180deg, #0f0b08, #0c0907);
  padding: 90px 40px;
  text-align: center;
}

.cta-heading {
  font-family: 'Marcellus', serif;
  font-size: 48px;
  color: #f4eddd;
  margin: 0 0 14px;
}

.cta-sub {
  font-family: 'Spectral', Georgia, serif;
  font-size: 17px;
  color: #a59a86;
  margin: 0 auto 30px;
  max-width: 440px;
}

.btn-cta {
  font-size: 17px;
  padding: 16px 38px;
  border-radius: 14px;
  box-shadow:
    0 10px 30px rgba(124, 92, 214, 0.45),
    inset 0 1px 0 rgba(255, 255, 255, 0.2);
}

/* ===== FOOTER ===== */
.footer {
  background: #0a0805;
  border-top: 1px solid #1f1812;
  padding: 48px 0 36px;
}

.footer-grid {
  display: grid;
  grid-template-columns: 1.6fr 1fr 1fr 1fr;
  gap: 30px;
}

.footer-brand {
  /* intentionally empty — layout handled by grid */
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 14px;
}

.footer-logo-icon {
  width: 32px;
  height: 32px;
  border-radius: 9px;
  background: linear-gradient(150deg, #2a2114, #171109);
  border: 1px solid #4a3c22;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.footer-logo-text {
  font-family: 'Marcellus', serif;
  font-size: 18px;
  color: #efe7d6;
}

.footer-desc {
  font-family: 'Spectral', Georgia, serif;
  font-size: 13.5px;
  color: #7c7164;
  margin: 0;
  max-width: 260px;
  line-height: 1.5;
}

.footer-col {
  display: flex;
  flex-direction: column;
  gap: 11px;
}

.footer-col-title {
  font-family: 'Spectral', Georgia, serif;
  font-size: 11px;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: #5f574a;
}

.footer-link {
  font-family: 'Spectral', Georgia, serif;
  font-size: 14px;
  color: #9a8f7c;
  text-decoration: none;
  cursor: pointer;
  transition: color 0.15s;
}

.footer-link:hover {
  color: #e7ddc9;
}

.footer-copyright {
  margin-top: 32px;
  padding-top: 22px;
  border-top: 1px solid #1f1812;
  font-family: 'Spectral', Georgia, serif;
  font-size: 12.5px;
  color: #5f574a;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 768px) {
  .wrap {
    padding: 0 22px;
  }

  /* Nav */
  .nav-wrap {
    padding-top: 14px;
    padding-bottom: 14px;
  }

  .logo-text {
    font-size: 16px;
  }

  .nav-links,
  .nav-auth {
    display: none;
  }

  .hamburger {
    display: block;
  }

  /* Hero */
  .hero-body {
    grid-template-columns: 1fr;
    padding-top: 40px;
    padding-bottom: 44px;
    gap: 28px;
  }

  .hero-badge {
    font-size: 10.5px;
  }

  .hero-headline {
    font-size: 38px;
  }

  .hero-sub {
    font-size: 15px;
    max-width: 100%;
  }

  .hero-buttons {
    flex-direction: column;
    gap: 11px;
  }

  .hero-buttons .btn-primary,
  .hero-buttons .btn-ghost {
    width: 100%;
    justify-content: center;
  }

  .sheet-card {
    transform: none;
  }

  .sheet-avatar {
    width: 44px;
    height: 44px;
    font-size: 19px;
  }

  .sheet-name {
    font-size: 18px;
  }

  .sheet-class {
    font-size: 11.5px;
  }

  .ability-score {
    font-size: 16px;
  }

  .ability {
    padding: 5px 1px;
  }

  .ability-label {
    font-size: 8px;
  }

  /* Features */
  .features {
    padding: 44px 0;
  }

  .section-heading {
    font-size: 30px;
  }

  .feature-grid {
    grid-template-columns: 1fr;
    gap: 12px;
  }

  .feature-card {
    display: flex;
    flex-direction: row;
    gap: 14px;
    align-items: flex-start;
    padding: 18px;
    border-radius: 15px;
  }

  .feature-icon {
    width: 42px;
    height: 42px;
    border-radius: 11px;
    margin-bottom: 0;
    flex-shrink: 0;
  }

  .feature-content {
    flex: 1;
    min-width: 0;
    display: flex;
    flex-direction: column;
    gap: 4px;
  }

  .feature-title {
    font-size: 18px;
    margin: 0;
  }

  .feature-desc {
    font-size: 13px;
    margin: 0;
  }

  /* Systems */
  .game-systems {
    padding: 40px 0;
  }

  .systems-grid {
    display: flex;
    flex-wrap: nowrap;
    overflow-x: auto;
    gap: 10px;
    scrollbar-width: none;
    -ms-overflow-style: none;
    padding-bottom: 4px;
  }

  .systems-grid::-webkit-scrollbar {
    display: none;
  }

  .system-card {
    flex-shrink: 0;
    min-width: 130px;
    border-radius: 14px;
    padding: 18px;
  }

  .system-icon {
    width: 46px;
    height: 46px;
  }

  .system-name {
    font-size: 17px;
  }

  /* How it works */
  .how-it-works {
    padding: 44px 0;
  }

  .steps-grid {
    grid-template-columns: 1fr;
    gap: 24px;
  }

  .step-title {
    font-size: 21px;
  }

  /* Dice */
  .dice-section {
    padding: 40px 0;
  }

  .dice-wrap {
    text-align: center;
    max-width: 100%;
  }

  /* CTA */
  .cta-section {
    padding: 48px 22px;
  }

  .cta-heading {
    font-size: 30px;
  }

  .cta-sub {
    font-size: 14px;
  }

  .btn-cta {
    width: 100%;
    justify-content: center;
    max-width: 360px;
  }

  /* Footer */
  .footer {
    padding: 32px 0 24px;
  }

  .footer-grid {
    grid-template-columns: 1fr 1fr;
    gap: 24px;
  }

  .footer-brand {
    grid-column: 1 / -1;
  }

  .footer-copyright {
    text-align: center;
  }
}

/* ===== MOBILE MENU OVERLAY ===== */
.mobile-menu {
  position: fixed;
  inset: 0;
  z-index: 900;
  background: #0c0907;
  display: flex;
  flex-direction: column;
  padding: 0 22px 48px;
  overflow-y: auto;
  /* hidden by default — slides up off-screen */
  transform: translateY(-100%);
  transition: transform 0.32s cubic-bezier(0.4, 0, 0.2, 1);
  /* desktop: never visible */
  visibility: hidden;
}

.mobile-menu--open {
  transform: translateY(0);
}

@media (max-width: 768px) {
  .mobile-menu {
    visibility: visible;
  }
}

.mobile-menu-glow {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(60% 55% at 100% 0%, rgba(124, 92, 214, 0.18), transparent 60%),
    radial-gradient(40% 40% at 0% 100%, rgba(201, 162, 63, 0.06), transparent 55%);
  pointer-events: none;
}

.mobile-menu-header {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 14px;
  padding-bottom: 14px;
  border-bottom: 1px solid #1f1812;
}

.mobile-logo {
  /* inherits .logo styles */
}

.menu-close {
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  transition: background 0.15s;
}

.menu-close:hover {
  background: #1a1410;
}

.mobile-menu-nav {
  position: relative;
  display: flex;
  flex-direction: column;
  padding-top: 36px;
  gap: 4px;
  flex: 1;
}

.mobile-nav-link {
  font-family: 'Marcellus', serif;
  font-size: 32px;
  color: #efe7d6;
  text-decoration: none;
  padding: 10px 0;
  border-bottom: 1px solid #1a1410;
  transition: color 0.15s;
  line-height: 1.15;
}

.mobile-nav-link:last-child {
  border-bottom: none;
}

.mobile-nav-link:hover {
  color: #c9a23f;
}

.mobile-menu-divider {
  position: relative;
  height: 1px;
  background: #1f1812;
  margin: 24px 0 20px;
}

.mobile-menu-auth {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.btn-menu-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 9px;
  font-family: 'Spectral', Georgia, serif;
  font-size: 16px;
  font-weight: 500;
  padding: 15px;
  border-radius: 13px;
  text-decoration: none;
  cursor: pointer;
  transition: background 0.15s, border-color 0.15s;
}

.btn-menu-ghost {
  color: #c8bfae;
  background: transparent;
  border: 1px solid #2e2620;
}

.btn-menu-ghost:hover {
  background: #1a1410;
  border-color: #3a3027;
  color: #efe7d6;
}
</style>
