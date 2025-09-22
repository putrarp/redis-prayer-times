<template>
  <div class="main-container">
    <div class="left-panel">
      <div class="logo">
        <img class="mosque-logo" src="@/assets/mosque-logo.png" alt="Mosque Logo" />
      </div>
      <div class="title">PRAYER TIMES</div>
      <div class="next-prayer-row" v-if="upcomingPrayer">
        <!--<img :src="prayers.find(p => p.name === upcomingPrayer).icon" class="next-prayer-icon" :alt="`${upcomingPrayer} icon`" />-->
        <div class="next-prayer-text">
          <div class="name">{{ upcomingPrayer }} begins in</div>
          <div class="time">{{ countdown }}</div>
        </div>
      </div>

      <div
        v-for="(prayer, index) in prayers"
        :key="index"
        :class="['prayer-row', { upcoming: prayer.name === upcomingPrayer }]"
      >
        <img :src="prayer.icon" class="icon" :alt="`${prayer.name} icon`" />
        <div class="prayer-text">
          <div class="name">{{ prayer.name }}</div>
          <div class="time">{{ prayer.time }}</div>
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
      countdown: "",
      nextPrayerTime: null,
      timerId: null,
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

      for (let i = 0; i < this.prayers.length; i++) {
        const prayerTime = this.parsePrayerTime(this.prayers[i].time);
        if (prayerTime && prayerTime > now) {
          upcomingIndex = i;
          upcomingTime = prayerTime;
          break;
        }
      }

      if (upcomingIndex === -1) {
        const fallbackIndex = this.prayers.findIndex((prayer) => prayer.name === "FAJR");
        upcomingIndex = fallbackIndex !== -1 ? fallbackIndex : 0;
        upcomingTime = this.parsePrayerTime(this.prayers[upcomingIndex].time);
        if (upcomingTime) {
          upcomingTime.setDate(upcomingTime.getDate() + 1);
        }
      }

      if (!upcomingTime) {
        this.countdown = "";
        return;
      }

      this.upcomingPrayer = this.prayers[upcomingIndex].name;
      this.nextPrayerTime = upcomingTime;
      this.startCountdown();
    },
    startCountdown() {
      if (!this.nextPrayerTime) {
        this.countdown = "";
        return;
      }

      if (this.timerId) {
        clearInterval(this.timerId);
      }

      const updateCountdown = () => {
        const now = new Date();
        const diff = this.nextPrayerTime - now;

        if (diff <= 0) {
          this.countdown = "00:00:00";
          clearInterval(this.timerId);
          this.timerId = null;
          this.determineUpcomingPrayer();
          return;
        }

        const totalSeconds = Math.floor(diff / 1000);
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
    parsePrayerTime(timeStr) {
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

.logo {
  margin-bottom: 20px;
}

.mosque-logo {
  width: 60px;
  height: auto;
  filter: drop-shadow(1px 1px 2px #0a5f2e);
}

.title {
  font-size: 28px;
  font-weight: bold;
  color: #0a5f2e;
  margin-bottom: 30px;
}

.next-prayer-row {
  display: flex;
  align-items: center;
  background: linear-gradient(to right, #1a5200, #a0d468);
  padding: 12px 16px;
  border-radius: 10px;
  width: 100%;
  box-sizing: border-box;
  margin-bottom: 15px;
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
  font-size: 36px; /* Adjusted for better visibility 16*/
  line-height: 1.1;
}

.next-prayer-text .time {
  font-weight: bold;
  font-size: 31px; /* Adjusted for better visibility 14*/
  line-height: 1.1;
}

.prayer-row {
  display: flex;
  align-items: center;
  background: linear-gradient(to right, #a0d468, #7cc242);
  padding: 12px 16px;
  border-radius: 10px;
  width: 100%;
  box-sizing: border-box;
  margin-bottom: 15px;
}

.upcoming {
  border: 3px solid #0a5f2e;
  box-shadow: 0 0 10px #0a5f2e;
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

