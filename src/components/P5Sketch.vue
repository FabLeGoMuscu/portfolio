<template>
  <div class="fullstack-profile">
    <h2>Fullstack Development Skills</h2>

    <!-- Diagram -->
    <img 
      src="https://ellow.io/wp-content/uploads/2024/03/Frontend-vs-Backend-edited.png" 
      alt="Frontend vs Backend" 
      class="diagram"
    />

    <p>
      I develop complete applications using a wide range of technologies:
    </p>

    <ul>
      <!-- Backend -->
      <li>
        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRHT1wQgutE-GNxVyxgUKDvFtHTy00D302mhw&s" alt="Backend Icon" />
        Backend: Java, Java Spring Boot, Python (FastAPI), .NET Core / Razor
      </li>

      <!-- Frontend -->
      <li>
        <img src="https://kinsta.com/fr/wp-content/uploads/sites/4/2021/12/front-end-developer.png" alt="Frontend Icon" />
        Frontend: Angular, React, Vue.js, p5.js
      </li>

      <!-- Mobile -->
      <li>
        <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/24/Ionic-logo-landscape.svg/1200px-Ionic-logo-landscape.svg.png" alt="Mobile Icon" />
        Mobile & Cross-Platform: Ionic
      </li>

      <!-- Databases -->
      <li>
        <img src="https://img.icons8.com/color/48/000000/database.png" alt="Database Icon" />
        Databases: SQL Server, Teradata
      </li>

      <!-- DevOps & Deployment -->
      <li>
        <img src="https://img.icons8.com/color/48/000000/cloud.png" alt="DevOps Icon" />
        DevOps & Deployment: Containers (Artifactory), CI/CD, Cloud Functions (Firebase)
      </li>

      <!-- Microservices & Kubernetes -->
      <li>
        <img src="https://upload.wikimedia.org/wikipedia/commons/3/39/Kubernetes_logo_without_workmark.svg" alt="Kubernetes Icon" />
        Microservices & Orchestration: Kubernetes, Docker, Microservice Architecture
      </li>

      <!-- 3D & Simulation -->
      <li>
        <img src="https://img.icons8.com/color/48/000000/3d-printer.png" alt="3D Icon" />
        3D & Simulation: THREE.js, cannon-es
      </li>

      <!-- Other -->
      <li>
        <img src="https://img.icons8.com/color/48/000000/code.png" alt="Code Icon" />
        Other Skills: Web APIs, Node.js, Visualization, Game Mechanics
      </li>
    </ul>

    <!-- Microservice Architecture Illustration -->
    <h3>Microservice Architecture Example</h3>
    <img 
      src="https://miro.medium.com/v2/resize:fit:1400/1*zvkLyJov3oZ5nESdb-khlg.png" 
      alt="Microservices Architecture" 
      class="architecture-img"
    />

    <!-- Algorithm Illustration -->
    <h3>Algorithm Example: QuickSort Visualization (p5.js)</h3>
    <button @click="startAnimation">Start QuickSort Animation</button>
    <div id="p5-container"></div>
  </div>
</template>

<script>
import p5 from "p5";

export default {
  name: "FullstackProfile",
  data() {
    return {
      p5Instance: null,
      values: [],
      w: 10,
    };
  },
  methods: {
    startAnimation() {
      if (this.p5Instance) return; // prevent multiple instances

      const sketch = (p) => {
        let values = [];
        let sorting = false;

        p.setup = () => {
          p.createCanvas(700, 200).parent("p5-container");
          for (let i = 0; i < p.width / 10; i++) {
            values.push(p.random(p.height));
          }
        };

        p.draw = () => {
          p.background(240);
          for (let i = 0; i < values.length; i++) {
            p.fill(100, 150, 255);
            p.rect(i * 10, p.height - values[i], 10, values[i]);
          }
        };

        async function quickSort(arr, start, end) {
          if (start >= end) return;
          let index = await partition(arr, start, end);
          await Promise.all([quickSort(arr, start, index - 1), quickSort(arr, index + 1, end)]);
        }

        async function partition(arr, start, end) {
          let pivot = arr[end];
          let i = start;
          for (let j = start; j < end; j++) {
            if (arr[j] < pivot) {
              [arr[i], arr[j]] = [arr[j], arr[i]];
              i++;
              await sleep(50);
            }
          }
          [arr[i], arr[end]] = [arr[end], arr[i]];
          await sleep(50);
          return i;
        }

        function sleep(ms) {
          return new Promise(resolve => setTimeout(resolve, ms));
        }

        // Start sorting on button click
        p.startSorting = () => {
          if (!sorting) {
            sorting = true;
            quickSort(values, 0, values.length - 1);
          }
        };
      };

      this.p5Instance = new p5(sketch);
      // Call the method to start sorting
      this.p5Instance.startSorting();
    },
  }
};
</script>

<style scoped>
.fullstack-profile {
  max-width: 950px;
  margin: auto;
  text-align: center;
  font-family: sans-serif;
  color: #111;
}

.diagram {
  width: 100%;
  max-width: 700px;
  margin: 1rem 0;
}

ul {
  list-style: none;
  padding: 0;
  text-align: left;
  display: inline-block;
}

li {
  margin: 0.5rem 0;
  display: flex;
  align-items: center;
  gap: 10px;
}

li img {
  width: 80px;
  height: 80px;
}

.architecture-img {
  width: 100%;
  max-width: 700px;
  margin: 1rem 0;
}

#p5-container {
  margin-top: 1rem;
  display: flex;
  justify-content: center;
}
</style>
