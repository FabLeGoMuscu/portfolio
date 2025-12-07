<template>
  <div class="timeline">
    <div
      v-for="(exp, idx) in experiences"
      :key="idx"
      class="timeline-item"
      :class="{ right: idx % 2 === 0, left: idx % 2 !== 0 }"
      :style="{ animationDelay: idx * 0.2 + 's' }"
    >
      <div class="circle"></div>
      <div class="line"></div>

      <div class="content">
        <img :src="exp.icon" alt="icon" class="icon" />
        <h3>{{ exp.year }}</h3>
        <p>{{ exp.title }}</p>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Timeline',
  data() {
    return {
      experiences: [
        { year: 2020, title: "ESILV engineering degree / computer science", icon: "https://upload.wikimedia.org/wikipedia/commons/d/d1/Logo_esilv_png_blanc.png" },
        { year: "2020-2023", title: "Associate software engineer for SRS Fresh intern project finance / Risk", icon: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRKlGxPs0Clz0R3H35Vi21Fkgt_crgRqAxaDw&s" },
        { year: 2024, title: "Capgemini / Airbus Helicopters – alarm fleet monitoring", icon: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR_KdnqkqBUq2Wks9x2O3voHucmaDgB9kLcMw&s" },
        { year: 2025, title: "Capgemini / ESA Thales – Galileo European GPS", icon: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR_KdnqkqBUq2Wks9x2O3voHucmaDgB9kLcMw&s" },
        { year: 2025, title: "Node.js, p5.js, simulations & visualisations", icon: "https://cdn.jsdelivr.net/npm/simple-icons@v9/icons/nodedotjs.svg" },
      ]
    }
  }
}
</script>

<style scoped>
/* --- Ligne centrale --- */
/* --- Ligne centrale --- */
.timeline {
  position: relative;
  margin: 2rem auto;
  max-width: 900px;
  padding: 2rem 0;
}

.timeline::before {
  content: "";
  position: absolute;
  top: 0;
  left: 50%;
  width: 4px;
  height: 100%;
  transform: translateX(-50%);
  background: linear-gradient(180deg, #66b6ff, #1e6fff, #66b6ff);
  filter: drop-shadow(0 0 10px rgba(0, 119, 255, 0.7));
  border-radius: 10px;
}

/* --- Items --- */
.timeline-item {
  position: relative;
  margin: 3rem 0;
  width: 50%;
  display: flex;
  flex-direction: column;
  opacity: 0;
  animation: fadeUp 0.8s forwards cubic-bezier(0.16, 1, 0.3, 1);
}

/* Zigzag */
.timeline-item.right {
  left: 50%;
  padding-left: 2rem;
}

.timeline-item.left {
  left: 0;
  padding-right: 2rem;
  align-items: flex-end;
}

/* --- Point --- */
.circle {
  width: 26px;
  height: 26px;
  background: #1e6fff;
  border-radius: 50%;
  position: absolute;
  top: 0;
  left: -13px;
  border: 3px solid white;
  box-shadow: 0 0 14px rgba(0, 119, 255, 0.7);
}

.timeline-item.left .circle {
  right: -13px;
  left: auto;
}

/* --- Card améliorée --- */
.content {
  background: rgba(255, 255, 255, 0.18);
  padding: 2rem;
  border-radius: 22px;
  border: 1px solid rgba(255,255,255,0.35);
  backdrop-filter: blur(18px);
  box-shadow:
    0 18px 50px rgba(0,0,0,0.18),
    inset 0 0 25px rgba(255,255,255,0.18);

  max-width: 360px;
  transition: 0.25s ease;
}

/* Effet hover premium */
.content:hover {
  transform: translateY(-6px) scale(1.025);
  box-shadow:
    0 25px 60px rgba(0,0,0,0.25),
    inset 0 0 30px rgba(255,255,255,0.22);
}

/* --- Icon améliorée --- */
.content img {
  width: 85px;
  height: 85px;
  object-fit: contain;
  margin-bottom: 0.8rem;
  filter: drop-shadow(0 4px 8px rgba(0,0,0,0.25));
  border-radius: 12px;
  background: rgba(255,255,255,0.65);
  padding: 6px;
}

/* --- Typographie améliorée --- */
.content h3 {
  font-family: "Poppins", sans-serif;
  font-size: 1.65rem;
  font-weight: 700;
  letter-spacing: 0.3px;
  color: #0f172a;
  margin-bottom: 0.3rem;
  line-height: 1.2;
  text-shadow: 0 1px 2px rgba(0,0,0,0.15);
}

.content p {
  font-family: "Inter", sans-serif;
  font-size: 1.05rem;
  font-weight: 400;
  line-height: 1.65;
  color: #1e293b;
  opacity: 0.95;
}


/* Animation */
@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(25px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Responsive */
@media (max-width: 850px) {
  .timeline::before {
    left: 12px;
  }

  .timeline-item {
    width: 100%;
    padding-left: 3rem !important;
  }

  .timeline-item.left,
  .timeline-item.right {
    left: 0;
    align-items: flex-start;
  }

  .timeline-item.left .content,
  .timeline-item.right .content {
    text-align: left;
  }

  .timeline-item.left .circle,
  .timeline-item.right .circle {
    left: 0;
    right: auto;
  }
}
</style>
