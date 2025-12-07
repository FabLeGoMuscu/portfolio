<template>
  <div>
    <Header />
    <Timeline />
    <div style="text-align:center; margin-top:3rem;">
      <P5Sketch />
    </div>
  </div>
</template>

<script>
import Header from './components/Header.vue'
import Timeline from './components/Timeline.vue'
import P5Sketch from './components/P5Sketch.vue'

export default {
  name: 'App',
  components: {
    Header,
    Timeline,
    P5Sketch
  }
}
</script>

<style>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  background-color: #f5f5f5;
  color: #333;
}
</style>
