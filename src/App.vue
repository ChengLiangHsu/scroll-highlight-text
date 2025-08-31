<script setup>
import { ref, onMounted, onBeforeUnmount, computed } from "vue";

const text =
  "單車上坡靠的是穩定的踏頻與節奏；寫程式也是，掌握節拍，持續前進。";

const chars = text.split("");
const progress = ref(0);
let raf = 0;

function updateProgress() {
  raf = requestAnimationFrame(() => {
    const total = 200;
    const p =
      total > 0 ? Math.min(1, Math.max(0, window.scrollY / total)) : 0;
    progress.value = p;
  });
}

onMounted(() => {
  updateProgress();
  window.addEventListener("scroll", updateProgress, { passive: true });
  window.addEventListener("resize", updateProgress);
});

onBeforeUnmount(() => {
  window.removeEventListener("scroll", updateProgress);
  window.removeEventListener("resize", updateProgress);
});

const passedIndex = computed(() =>
  Math.floor(progress.value * Math.max(1, chars.length - 1))
);
</script>
<template>
  <main class="min-h-[300vh] bg-white text-gray-400 px-6 py-20">
    <section class="max-w-3xl mx-auto text-2xl leading-9 font-medium mt-20">
      <span v-for="(c, i) in chars" :key="i" :style="{
        color: i <= passedIndex ? '#f97316' : '#9ca3af', // 橘色 or 灰色
        transition: 'color 150ms linear',
      }">
        {{ c === ' ' ? '\u00A0' : c }}
      </span>
    </section>
  </main>
</template>
<style lang="css" scoped>
@import "tailwindcss";
</style>
