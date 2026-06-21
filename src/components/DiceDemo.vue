<script setup lang="ts">
import { ref, computed } from 'vue'

const d1 = ref(4)
const d2 = ref(5)
const total = computed(() => d1.value + d2.value + 3)

function roll() {
  d1.value = 1 + Math.floor(Math.random() * 6)
  d2.value = 1 + Math.floor(Math.random() * 6)
}
</script>

<template>
  <div class="dice-demo">
    <div class="input-row">
      <div class="formula">2d6 + 3</div>
      <button class="btn-roll" @click="roll">Бросить</button>
    </div>
    <div class="result-row">
      <div class="total-box">
        <span class="total">{{ total }}</span>
      </div>
      <div class="breakdown">
        <div class="result-label">Результат</div>
        <div class="dice-values">
          <span class="die">{{ d1 }}</span>
          <span class="die">{{ d2 }}</span>
          <span class="modifier">+ 3</span>
        </div>
        <div class="dice-note">d4–d100 · модификаторы · преимущество</div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.dice-demo {
  background: #16110b;
  border: 1px solid #2a2218;
  border-radius: 22px;
  padding: 30px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.4);
  max-width: 600px;
  margin: 0 auto;
}

.input-row {
  display: flex;
  gap: 13px;
  align-items: center;
  margin-bottom: 26px;
}

.formula {
  flex: 1;
  background: #0f0b08;
  border: 1px solid #322a1e;
  border-radius: 13px;
  padding: 14px 18px;
  font-family: 'Spectral', Georgia, serif;
  font-size: 19px;
  color: #f0eadb;
  letter-spacing: 0.04em;
}

.btn-roll {
  font-family: 'Spectral', Georgia, serif;
  font-size: 17px;
  font-weight: 500;
  color: #fff;
  background: linear-gradient(180deg, #7c5cd6, #6647bc);
  border: 1px solid #5a3da8;
  border-radius: 13px;
  padding: 14px 34px;
  cursor: pointer;
  box-shadow:
    0 6px 18px rgba(124, 92, 214, 0.4),
    inset 0 1px 0 rgba(255, 255, 255, 0.2);
  white-space: nowrap;
  transition: background 0.15s;
}

.btn-roll:hover {
  background: linear-gradient(180deg, #8a6ae0, #7456cb);
}

.btn-roll:active {
  transform: scale(0.98);
}

.result-row {
  display: flex;
  align-items: center;
  gap: 26px;
  justify-content: center;
}

.total-box {
  width: 128px;
  height: 128px;
  border-radius: 24px;
  background: linear-gradient(160deg, #2a2114, #171109);
  border: 1px solid #4a3c22;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow:
    inset 0 2px 0 rgba(201, 154, 47, 0.2),
    0 8px 24px rgba(0, 0, 0, 0.4);
  flex-shrink: 0;
}

.total {
  font-family: 'Marcellus', serif;
  font-size: 66px;
  color: #f4eddd;
  line-height: 1;
}

.breakdown {
  text-align: left;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.result-label {
  font-family: 'Spectral', Georgia, serif;
  font-size: 12px;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: #8a7f6c;
}

.dice-values {
  display: flex;
  gap: 9px;
  align-items: center;
}

.die {
  width: 38px;
  height: 38px;
  border-radius: 9px;
  background: #0f0b08;
  border: 1px solid #322a1e;
  display: flex;
  align-items: center;
  justify-content: center;
  font-family: 'Marcellus', serif;
  font-size: 18px;
  color: #c9a23f;
}

.modifier {
  font-family: 'Spectral', Georgia, serif;
  font-size: 18px;
  color: #8a7f6c;
}

.dice-note {
  font-family: 'Spectral', Georgia, serif;
  font-size: 13px;
  color: #6b6253;
}

@media (max-width: 768px) {
  .dice-demo {
    border-radius: 18px;
    padding: 22px;
  }

  .formula {
    font-size: 16px;
    padding: 12px 14px;
    border-radius: 11px;
  }

  .btn-roll {
    font-size: 15px;
    padding: 12px 22px;
    border-radius: 11px;
  }

  .total-box {
    width: 96px;
    height: 96px;
    border-radius: 20px;
  }

  .total {
    font-size: 48px;
  }

  .result-row {
    gap: 18px;
  }

  .die {
    width: 32px;
    height: 32px;
    font-size: 15px;
  }

  .modifier {
    font-size: 15px;
  }

  .dice-note {
    font-size: 11px;
  }
}
</style>
