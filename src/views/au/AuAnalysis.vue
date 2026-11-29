<template>
  <div class="iframe-container">
    <iframe title="真理用-外籍生-收入概況"
      src="https://app.powerbi.com/view?r=eyJrIjoiMGYzYzdmZmQtYjhlNS00OWVjLTk0ZWUtMDc5MWNjNWY4YzQ4IiwidCI6IjFlZjg1NDQ4LTIwYzItNDQwYS04NzFkLTRmM2RlZjExMDQyZiIsImMiOjEwfQ%3D%3D"
      frameborder="0" allowFullScreen="true"></iframe>
  </div>
</template>

<script>
export default {
  name: 'AuAnalysis',
  components: {

  },
  data() {
    return {
    }
  }
}
</script>

<style scoped>
.iframe-container {
  position: relative;
  width: 100%;
  margin: 1.25rem; /* 20px */
  padding-bottom: 56.25%; /* 16:9 aspect ratio */
  height: 0;
  overflow: hidden;
}

.iframe-container iframe {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}
</style>
