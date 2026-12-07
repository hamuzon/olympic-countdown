<script setup>
import { computed, onMounted, onUnmounted, ref } from "vue";

const props = defineProps({
  statusText: String,
  dayText: String,
  timeText: String,
  lang: {
    type: String,
    default: "ja"
  }
});

const currentTimeParts = ref([]);
const isTimeSynced = ref(false);
let timeOffsetMs = 0;
let clockIntervalId;
let syncIntervalId;
let syncTimeoutId;
let isActive = false;

const currentTimeLabel = computed(() => {
  if (!currentTimeParts.value.length) {
    return props.lang === "ja" ? "現在時刻を取得中..." : "Loading current time...";
  }

  const label = props.lang === "ja"
    ? `現在時刻${isTimeSynced.value ? "" : "（API未同期）"}`
    : `Current time${isTimeSynced.value ? "" : " (API not synced)"}`;

  return `${label}: `;
});

function updateCurrentTime() {
  const time = new Date(Date.now() + timeOffsetMs);
  currentTimeParts.value = new Intl.DateTimeFormat(
    props.lang === "ja" ? "ja-JP" : "en-GB",
    {
      timeZone: "Asia/Tokyo",
      year: "numeric",
      month: "2-digit",
      day: "2-digit",
      hour: "2-digit",
      minute: "2-digit",
      second: "2-digit",
      timeZoneName: "short",
      hourCycle: "h23"
    }
  ).formatToParts(time);
}

async function syncCurrentTime() {
  const hostname = window.location.hostname.toLowerCase();
  const apiHost = hostname === "hamuzon-jp.f5.si" ||
    hostname.endsWith(".hamuzon-jp.f5.si")
    ? "https://api-time.hamuzon-jp.f5.si"
    : "https://api-time.hamusata.f5.si";
  const requestStartedAt = Date.now();

  try {
    const response = await fetch(`${apiHost}/api/time`, { cache: "no-store" });
    if (!response.ok) {
      throw new Error(`Time API request failed with status ${response.status}`);
    }

    const data = await response.json();
    const responseReceivedAt = Date.now();
    if (typeof data.unix_ms !== "number" || !Number.isFinite(data.unix_ms)) {
      throw new Error("Time API response did not contain a valid unix_ms value");
    }

    timeOffsetMs =
      data.unix_ms - (requestStartedAt + responseReceivedAt) / 2;
    isTimeSynced.value = true;
    updateCurrentTime();
  } catch (error) {
    timeOffsetMs = 0;
    isTimeSynced.value = false;
    console.error("Failed to synchronize the current time.", error);
    updateCurrentTime();
  }
}

async function syncAtQuarterHourBoundaries() {
  await syncCurrentTime();
  if (!isActive) return;

  const intervalMs = 15 * 60 * 1000;
  const timeMs = Date.now() + timeOffsetMs;
  const delayMs = intervalMs - (timeMs % intervalMs);

  syncTimeoutId = setTimeout(() => {
    void syncCurrentTime();
    syncIntervalId = setInterval(() => void syncCurrentTime(), intervalMs);
  }, delayMs);
}

onMounted(() => {
  isActive = true;
  updateCurrentTime();
  clockIntervalId = setInterval(updateCurrentTime, 1000);
  void syncAtQuarterHourBoundaries();
});

onUnmounted(() => {
  isActive = false;
  clearInterval(clockIntervalId);
  clearInterval(syncIntervalId);
  clearTimeout(syncTimeoutId);
});
</script>

<template>
  <div class="countdown-box">
    <div id="statusDisplay">{{ statusText }}</div>
    <div id="dayDisplay">{{ dayText }}</div>
    <div id="timeDisplay">{{ timeText }}</div>
    <div class="current-time" aria-live="off">
      {{ currentTimeLabel }}
      <span
        v-for="(part, index) in currentTimeParts"
        :key="index"
        :class="{ 'blinking-colon': part.type === 'literal' && part.value.includes(':') }"
      >{{ part.value }}</span>
    </div>
  </div>
</template>

<style scoped>
.countdown-box {
  margin-bottom: 2rem;
}

#statusDisplay {
  font-size: 1.2rem;
  color: #a0e0ff;
  margin-bottom: 0.5rem;
  font-weight: 500;
}

#dayDisplay {
  font-size: 3rem;
  font-weight: 700;
  background: linear-gradient(90deg, #ffd54f, #ffca28, #ffecb3);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  text-shadow: 0 0 10px rgba(255, 255, 255, 0.3);
  line-height: 1.1;
  margin: 0.5rem 0;
}

#timeDisplay {
  font-family: Arial, sans-serif;
  font-size: 1.4rem;
  background: linear-gradient(90deg, #80d8ff, #40c4ff);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  letter-spacing: 0.05em;
  margin-top: 0.5rem;
}

.current-time {
  color: #80d8ff;
  font-size: 1rem;
  line-height: 1.4;
  margin-top: 1rem;
}

@keyframes colon-blink {
  50% { opacity: 0; }
}

.blinking-colon {
  animation: colon-blink 1s steps(2, start) infinite;
}

@media (max-width: 480px) {
  #dayDisplay { font-size: 1.8rem; }
  #timeDisplay { font-size: 1rem; }
  .current-time { font-size: 0.9rem; }
}

@media (prefers-reduced-motion: reduce) {
  .blinking-colon { animation: none; }
}
</style>
