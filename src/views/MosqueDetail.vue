<template>
  <div class="main-container">
    <div class="left-panel">
      <div class="header">
        <img class="mosque-logo" src="@/assets/mosque-logo.png" alt="Mosque Logo" />
        <div class="clock">{{ new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' }) }}</div>
      </div>
      
      <div class="next-prayer-row" v-if="upcomingPrayer">
        <div class="next-prayer-text">
          <div class="name">It is now time for {{ currentPrayer.charAt(0) + String(currentPrayer).slice(1).toLowerCase() }}</div>
        </div>
      </div>

      <div class="next-prayer-row" v-if="upcomingPrayer" :class="{ 'alert-anim': isNextPrayerInAlertWindow }" :style="nextPrayerBackgroundStyle">
        <div class="next-prayer-text">
          <div class="name">{{ upcomingPrayer.charAt(0) + String(upcomingPrayer).slice(1).toLowerCase() }} begins in</div>
          <div class="time">{{ countdown }}</div>
        </div>
      </div>

      <div class="title">PRAYER TIMES</div>
      <div
        v-for="(prayer, index) in prayers"
        :key="index"
        :class="['prayer-row', { upcoming: prayer.name === currentPrayer, changing: prayer.name === animatedPrayer, resetting: prayer.name === resettingPrayer }]"
      >
        <img :src="prayer.icon" :class="['icon', {changing: prayer.name === animatedPrayer, resetting: prayer.name === resettingPrayer}]" :alt="`${prayer.name} icon`" />
        <div class="prayer-text">
          <div :class="['name', {changing: prayer.name === animatedPrayer, resetting: prayer.name === resettingPrayer}]">{{ prayer.name }}</div>
          <div :class="['time', {changing: prayer.name === animatedPrayer, resetting: prayer.name === resettingPrayer}]">{{ prayer.time }}</div>
        </div>
      </div>
    </div>

    <div class="right-panel" :style="{ backgroundImage: `url(${mosqueData.image_url})`, backgroundRepeat: 'no-repeat', backgroundPosition: 'center center', backgroundSize: 'cover' }">
      <div class="header-info">
        <div class="city">{{ mosqueData.mosque_name }}</div>
        <div class="address">{{ mosqueData.address }}</div>
        <div class="date-row">
          <div class="date">{{ currentDate }}</div>
          <div class="hijri">{{ hijriDate }}</div>
        </div>
      </div>

      <div class="mihrab-container">
        <div class="mihrab mihrab-left"></div>
        <div class="mihrab mihrab-center"></div>
        <div class="mihrab mihrab-right"></div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "MosquePrayerTimes",
  data() {
    return {
      currentDate: "",
      hijriDate: "",
      prayers: [],
      upcomingPrayer: "",
      currentPrayer: "",
      countdown: "",
      nextPrayerTime: null,
      timeUntilNextPrayerMs: null,
      prayerWindowMs: null,
      timerId: null,
      animatedPrayer: null,
      animationTimeoutId: null,
      resettingPrayer: null,
      animationResetTimeoutId: null,
      mosqueData: {
        mosque_name: "Loading...",
        address: "",
        latitude: null,
        longitude: null,
      },
    };
  },
  mounted() {
    const mosqueId = this.$route.params.mosque_id;
    fetch(`/.netlify/functions/mosque-get?mosque_id=${mosqueId}`)
      .then((res) => res.json())
      .then((data) => {
        this.mosqueData = data;
        this.fetchPrayerTimes(data.latitude, data.longitude);
        this.fetchHijriDate();
      });

    this.currentDate = new Date().toLocaleDateString("en-US", {
      weekday: "long",
      year: "numeric",
      month: "long",
      day: "numeric",
    });
  },
  beforeUnmount() {
    if (this.timerId) {
      clearInterval(this.timerId);
    }
    if (this.animationTimeoutId) {
      clearTimeout(this.animationTimeoutId);
    }
    if (this.animationResetTimeoutId) {
      clearTimeout(this.animationResetTimeoutId);
    }
  },
  computed: {
    nextPrayerBackgroundStyle() {
      
      // background: linear-gradient(to right, #00aa00, #008000,#a0d468, #7cc242);
      const BASE_START = { r: 0x00, g: 0xaa, b: 0x00 };
      const BASE_END = { r: 0x00, g: 0x80, b: 0x00 };
      const ALERT = { r: 0xff, g: 0x00, b: 0x00 };
      const ALERT_WINDOW_MS = 5 * 60 * 1000;

      if (this.timeUntilNextPrayerMs == null) {
        return { background: "linear-gradient(to right, #1a5200, #a0d468)" };
      }

      const remaining = Math.max(this.timeUntilNextPrayerMs, 0);
      const windowMs = 1800000; // Default to 30 minutes if prayerWindowMs is null
      let progress = 0;

      if (!windowMs || windowMs <= 0) {
        progress = remaining <= ALERT_WINDOW_MS ? 1 : 0;
      } else if (windowMs <= ALERT_WINDOW_MS) {
        progress = 1 - remaining / windowMs;
      } else if (remaining <= ALERT_WINDOW_MS) {
        progress = 1;
      } else {
        progress = 1 - (remaining - ALERT_WINDOW_MS) / (windowMs - ALERT_WINDOW_MS);
      }

      if (!Number.isFinite(progress)) {
        progress = 0;
      }

      progress = Math.min(Math.max(progress, 0), 1);

      const mixColors = (from, to, amount) => ({
        r: Math.round(from.r + (to.r - from.r) * amount),
        g: Math.round(from.g + (to.g - from.g) * amount),
        b: Math.round(from.b + (to.b - from.b) * amount),
      });

      const clamp = (value) => Math.min(255, Math.max(0, value));

      const toHex = ({ r, g, b }) =>
        `#${r.toString(16).padStart(2, "0")}${g.toString(16).padStart(2, "0")}${b.toString(16).padStart(2, "0")}`;

      const startColor = mixColors(BASE_START, ALERT, progress);
      const gradientDelta = {
        r: BASE_END.r - BASE_START.r,
        g: BASE_END.g - BASE_START.g,
        b: BASE_END.b - BASE_START.b,
      };
      const endColor = {
        r: clamp(startColor.r + gradientDelta.r),
        g: clamp(startColor.g + gradientDelta.g),
        b: clamp(startColor.b + gradientDelta.b),
      };

      return {
        background: `linear-gradient(to right, ${toHex(startColor)}, ${toHex(endColor)})`,
      };
    },
    isNextPrayerInAlertWindow() {
      if (this.timeUntilNextPrayerMs == null) {
        return false;
      }

      const ALERT_WINDOW_MS = 5 * 60 * 1000;
      return this.timeUntilNextPrayerMs > 0 && this.timeUntilNextPrayerMs <= ALERT_WINDOW_MS;
    },
  },
  watch: {
    currentPrayer(newVal, oldVal) {
      if (newVal && newVal !== oldVal) {
        this.triggerPrayerRowAnimation(newVal);
        if (oldVal) {
          this.triggerPrayerRowReset(oldVal);
        }
      }
    },
  },
  methods: {
    fetchPrayerTimes(lat, lon) {
      fetch(`https://api.aladhan.com/v1/timings?latitude=${lat}&longitude=${lon}&method=20`)
        .then((res) => res.json())
        .then((prayerData) => {
          const t = prayerData.data.timings;
          const hijri = prayerData.data.date.hijri;
          this.hijriDate = `${hijri.weekday.en}, ${hijri.day} ${hijri.month.en} ${hijri.year} H`;
          this.prayers = [
            { name: "IMSAK", time: t.Imsak, icon: "https://img.icons8.com/ios/50/crescent-moon.png" },
            { name: "FAJR", time: t.Fajr, icon: "https://img.icons8.com/ios/50/sunrise.png" },
            { name: "DHUHR", time: t.Dhuhr, icon: "https://img.icons8.com/ios/50/sun--v1.png" },
            { name: "ASR", time: t.Asr, icon: "https://img.icons8.com/ios/50/sunrise--v2.png" },
            { name: "MAGHRIB", time: t.Maghrib, icon: "https://img.icons8.com/ios/50/sunset--v1.png" },
            { name: "ISHA", time: t.Isha, icon: "https://img.icons8.com/ios/50/bright-moon.png" },
          ];
          console.log("Fetched prayer times:", prayerData);
          this.determineUpcomingPrayer();
        });
    },
    determineUpcomingPrayer() {
      if (!this.prayers.length) {
        return;
      }

      const now = new Date();
      let upcomingIndex = -1;
      let upcomingTime = null;
      let lastPrayerTime = null;
      let lastPrayerIndex = null;

      for (let i = 0; i < this.prayers.length; i++) {
        const parsedPrayerTime = this.parsePrayerTime(this.prayers[i].time, lastPrayerTime);
        if (!parsedPrayerTime) {
          continue;
        }

        if (parsedPrayerTime > now) {
          upcomingIndex = i;
          upcomingTime = parsedPrayerTime;
          break;
        }

        lastPrayerTime = parsedPrayerTime;
        lastPrayerIndex = i;
      }

      let usedFallback = false;

      if (upcomingIndex === -1) {
        const fallbackIndex = this.prayers.findIndex((prayer) => prayer.name === "FAJR");
        upcomingIndex = fallbackIndex !== -1 ? fallbackIndex : 0;
        upcomingTime = this.parsePrayerTime(
          this.prayers[upcomingIndex].time,
          lastPrayerTime || now
        );
        usedFallback = true;
      }

      if (!upcomingTime) {
        this.countdown = "";
        this.timeUntilNextPrayerMs = null;
        this.prayerWindowMs = null;
        return;
      }

      const previousIndex =
        usedFallback && lastPrayerIndex !== null
          ? lastPrayerIndex
          : (upcomingIndex - 1 + this.prayers.length) % this.prayers.length;

      const currentPrayerEntry = this.prayers[previousIndex];
      this.currentPrayer = currentPrayerEntry ? currentPrayerEntry.name : "";
      this.upcomingPrayer = this.prayers[upcomingIndex].name;
      this.nextPrayerTime = upcomingTime;
      this.prayerWindowMs = this.calculatePrayerWindow(upcomingIndex, upcomingTime);
      this.timeUntilNextPrayerMs = Math.max(upcomingTime - now, 0);
      this.startCountdown();
    },
    startCountdown() {
      if (!this.nextPrayerTime) {
        this.countdown = "";
        this.timeUntilNextPrayerMs = null;
        return;
      }

      if (this.timerId) {
        clearInterval(this.timerId);
      }

      const updateCountdown = () => {
        const now = new Date();
        const diff = this.nextPrayerTime - now;
        this.timeUntilNextPrayerMs = Math.max(diff, 0);

        if (diff <= 0) {
          this.countdown = "00:00:00";
          clearInterval(this.timerId);
          this.timerId = null;
          this.determineUpcomingPrayer();
          return;
        }

        const totalSeconds = Math.ceil(diff / 1000);
        const hours = Math.floor(totalSeconds / 3600);
        const minutes = Math.floor((totalSeconds % 3600) / 60);
        const seconds = totalSeconds % 60;

        const hourText = hours === 1 ? "Hour" : "Hours";
        const minuteText = minutes === 1 ? "Minute" : "Minutes";
        const secondText = seconds === 1 ? "Second" : "Seconds";
        this.countdown = `${hours.toString().padStart(2, "0")} ${hourText} ${minutes.toString().padStart(2, "0")} ${minuteText} ${seconds.toString().padStart(2, "0")} ${secondText}`;
      };

      updateCountdown();
      this.timerId = setInterval(updateCountdown, 1000);
    },
    triggerPrayerRowAnimation(prayerName) {
      if (!prayerName) {
        return;
      }

      if (this.animationTimeoutId) {
        clearTimeout(this.animationTimeoutId);
        this.animationTimeoutId = null;
      }

      this.animatedPrayer = prayerName;

      this.animationTimeoutId = setTimeout(() => {
        this.animatedPrayer = null;
        this.animationTimeoutId = null;
      }, 10000);
    },

    triggerPrayerRowReset(prayerName) {
      if (!prayerName) {
        return;
      }

      if (this.animationResetTimeoutId) {
        clearTimeout(this.animationResetTimeoutId);
        this.animationResetTimeoutId = null;
      }

      this.resettingPrayer = prayerName;

      this.animationResetTimeoutId = setTimeout(() => {
        this.resettingPrayer = null;
        this.animationResetTimeoutId = null;
      }, 10000);
    },
    calculatePrayerWindow(upcomingIndex, upcomingTime) {
      if (!upcomingTime || !this.prayers.length) {
        return null;
      }

      const previousIndex = (upcomingIndex - 1 + this.prayers.length) % this.prayers.length;
      const previousPrayer = this.prayers[previousIndex];

      if (!previousPrayer) {
        return null;
      }

      let previousTime = this.parsePrayerTime(previousPrayer.time);

      if (!previousTime) {
        return null;
      }

      if (previousTime >= upcomingTime) {
        previousTime.setDate(previousTime.getDate() - 1);
      }

      const windowMs = upcomingTime - previousTime;
      return windowMs > 0 ? windowMs : null;
    },
    parsePrayerTime(timeStr, previousTime = null) {
      if (!timeStr) {
        return null;
      }

      const match = timeStr.match(/(\d{1,2})\s*:\s*(\d{2})/);
      if (!match) {
        return null;
      }

      const [, hours, minutes] = match;
      const date = new Date();
      date.setHours(parseInt(hours, 10), parseInt(minutes, 10), 0, 0);

      if (previousTime instanceof Date && !Number.isNaN(previousTime.getTime())) {
        date.setFullYear(previousTime.getFullYear(), previousTime.getMonth(), previousTime.getDate());
        if (date <= previousTime) {
          date.setDate(date.getDate() + 1);
        }
      }

      return date;
    },
    fetchHijriDate() {
      // Already handled inside fetchPrayerTimes
    }
  }
};
</script>

<style scoped>
/* CSS same as before or modularized */
.main-container {
  display: flex;
  height: 100vh;
  width: 100vw;
  overflow: hidden;
  font-family: 'Segoe UI', sans-serif;
}

/* ---------- Left Panel ---------- */
.left-panel {
  width: 30%;
  min-width: 300px;
  background: linear-gradient(to bottom, #e6ffe6, #c3f5c3);
  padding: 30px 20px;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  border-radius: 0 10px 10px 0;
  z-index: 2;
}

.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  width: 100%;
  margin-bottom: 20px;
}

.mosque-logo {
  width: 60px;
  height: auto;
  filter: drop-shadow(1px 1px 2px #0a5f2e);
}

.header .clock {
  font-weight: bold;
  font-size: 55px;
  line-height: 1.1;
  white-space: nowrap;
  text-align: right;
  color: #0a5f2e
}

.title {
  font-size: 28px;
  font-weight: bold;
  color: #0a5f2e;
  margin-bottom: 15px;
}

.next-prayer-row {
  display: flex;
  align-items: center;
  background: linear-gradient(to right, #00aa00, #008000,#a0d468, #7cc242);
  background-size: 400% 400%;
  padding: 12px 16px;
  border-radius: 10px;
  width: 100%;
  box-sizing: border-box;
  margin-bottom: 20px;
}

.next-prayer-row.alert-anim {
  animation: nextPrayerPulse 1s ease-in-out infinite;
}

.next-prayer-icon {
  width: 48px;
  height: 48px;
  margin-right: 12px;
}

.next-prayer-text {
  color: #fff;
}

.next-prayer-text .name {
  font-weight: bold;
  font-size: 36px;
  line-height: 1.1;
}

.next-prayer-text .time {
  font-weight: bold;
  font-size: 31px;
  line-height: 1.1;
}

.prayer-row {
  display: flex;
  align-items: center;
  background: linear-gradient(to right, #a0d468, #7cc242,#00aa00, #008000);
  background-size: 400% 400%;
  padding: 12px 16px;
  border-radius: 10px;
  width: 100%;
  box-sizing: border-box;
  margin-bottom: 15px;
}

.upcoming.prayer-row {
  background: linear-gradient(to right, #00aa00, #008000,#a0d468, #7cc242);
  background-size: 400% 400%;
}

.prayer-row.changing {
  animation: prayerRowPulse 5s ease;
}

.prayer-row.resetting {
  animation: prayerRowReset 5s ease forwards;
}

.prayer-row .icon.changing {
  animation: prayerIconGrow 5s ease;
}

.prayer-row .icon.resetting {
  animation: prayerIconShrink 5s ease;
}

.prayer-row .prayer-text .name.changing {
  animation: prayerRowNameGrow 5s ease;
}

.prayer-row .prayer-text .name.resetting {
  animation: prayerRowNameShrink 5s ease forwards;
}

.prayer-row .prayer-text .time.changing {
  animation: prayerRowTimeGrow 5s ease;
}

.prayer-row .prayer-text .time.resetting {
  animation: prayerRowTimeShrink 5s ease forwards;
}

.icon {
  width: 24px;
  height: 24px;
  margin-right: 12px;
}

.prayer-text {
  color: #fff;
}

.prayer-text .name {
  font-weight: bold;
  font-size: 16px;
  line-height: 1.1;
}

.prayer-text .time {
  font-size: 14px;
  line-height: 1.1;
}

.prayer-row.upcoming .prayer-text .name {
  font-weight: bold;
  font-size: 28px;
  line-height: 1.1;
}

.prayer-row.upcoming .prayer-text .time {
  font-size: 23px;
  line-height: 1.1;
}

.prayer-row.upcoming .icon {
  width: 50px;
  height: 50px;
  margin-right: 12px;
}

/* ---------- Left Panel Animation ---------- */

@keyframes prayerRowPulse {
  0% {
    background-position: 100% ;
  }
  100% {
    background-position: 0% ;
  }
}

@keyframes prayerIconGrow {
  0% {
    width: 24px;
    height: 24px;
  }
  100% {
    width: 50px;
    height: 50px;
  }
}

@keyframes prayerIconShrink {
  0% {
    width: 50px;
    height: 50px;
  }
  100% {
    width: 24px;
    height: 24px;
  }
}

@keyframes prayerRowNameGrow {
  0% {
    font-size: 16px;
  }
  100% {
    font-size: 28px;
  }
}

@keyframes prayerRowTimeGrow {
  0% {
    font-size: 14px;
  }
  100% {
    font-size: 23px;
  }
}

@keyframes prayerRowReset {
  0% {
    background-position: 100% ;
  }
  100% {
    background-position: 0% ;
  }
}

@keyframes prayerRowNameShrink {
  0% {
    font-size: 28px;
  }
  100% {
    font-size: 16px;
  }
}

@keyframes prayerRowTimeShrink {
  0% {
    font-size: 23px;
  }
  100% {
    font-size: 14px;
  }
}

@keyframes nextPrayerPulse {
  0% {
    transform: scale(1);
    filter: brightness(1);
    /* box-shadow: 0 0 10px rgba(255, 0, 0, 0.25); */
  }
  50% {
    transform: scale(1.05);
    filter: brightness(1.15);
    /* box-shadow: 0 0 24px rgba(255, 0, 0, 0.45); */
  }
  100% {
    transform: scale(1);
    filter: brightness(1);
    box-shadow: 0 0 10px rgba(255, 0, 0, 0.25);
  }
}

/* ---------- Right Panel ---------- */
.right-panel {
  flex: 1;
  background: #f9f9f9;
  position: relative;
  /* padding kept small; header/mihrabs are absolutely positioned */
  padding: 0;
  z-index: 1;
  margin-left: -10px; /* Overlap slightly with left panel */
}

/* Top-right city/date */
.header-info {
  position: absolute;
  top: 30px;
  right: 40px;
  text-align: right;
  z-index: 2;
}

.date-row {
  display: flex;
  flex-direction: column;
  font-size: 14px;
  color: #555;
  margin-top: 4px;
}

.date, .hijri {
  white-space: nowrap;
}

.city {
  font-size: 24px;
  font-weight: bold;
  color: #0a5f2e;
}

.date {
  font-size: 16px;
  color: #555;
  margin-top: 4px;
}

/* Bottom-right domes */
.mihrab-container {
  position: absolute;
  bottom: 30px;
  right: 40px;
  display: flex;
  gap: 30px;
  align-items: flex-end;
  z-index: 1;
}

.mihrab {
  border-radius: 50% 50% 0 0;
  background: linear-gradient(to top, #008000, #c0ffc0);
  border: 5px solid #fff;
}

.mihrab-center {
  height: 100px;
  width: 44px;
}

.mihrab-left {
  height: 80px;
  width: 36px;
}

.mihrab-right {
  height: 68px;
  width: 30px;
}
</style>

