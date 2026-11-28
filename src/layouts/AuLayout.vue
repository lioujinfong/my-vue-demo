<template>
  <div class="au-layout">
    <CNavbar title-key="navbar_au.title" :logo="auLogo" />

    <div class="main-body">
      <div class="sidebar">
        <CSidebar :items="sidebarItems" />
      </div>
      <div class="content">
        <slot />
      </div>
    </div>
    <!-- 頁尾暫時隱藏（僅真理大學）；要恢復時把 showFooter 改成 true -->
    <footer v-if="showFooter">
      <CFooter />
    </footer>
  </div>
</template>

<script>
import CNavbar from '@/components/isp/CNavbar.vue'
import CSidebar from '@/components/isp/CSidebar.vue'
import CFooter from '@/components/isp/CFooter.vue'
import auLogo from '@/assets/au_logo.png'

export default {
  name: 'AuLayout',
  components: {
    CNavbar,
    CSidebar,
    CFooter
  },
  data() {
    return {
      auLogo,
      showFooter: false,
      // 真理大學只顯示：首頁、學生主頁、收入分布（顏色參考 au.edu.tw 官網）
      sidebarItems: [
        { titleKey: 'sidebar_isp.partAll', path: '/au/all', icon: 'bi-house-fill', color: '#BF5640' },
        { titleKey: 'sidebar_isp.home', path: '/au/home', icon: 'bi-person-fill', color: '#A96842' },
        { titleKey: 'sidebar_isp.analysis', path: '/au/analysis', icon: 'bi-layout-text-window-reverse', color: '#8C3A2B' }
      ]
    }
  }
}
</script>

<style scoped>
.au-layout {
  /* 真理大學色系（參考 au.edu.tw 官網：主色 #BF5640 磚紅、輔色 #A96842 棕） */
  --theme-primary: #BF5640;
  --theme-primary-light: #F4DDD7;
  --theme-accent: #A96842;
  --theme-footer: #BF5640;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.main-body {
  display: flex;
  flex-direction: row;
  flex: 1;
  min-height: calc(100vh - 60px); /* 預留 header 高度 */
  overflow: hidden;
}

.sidebar {
  width: 220px;
  flex-shrink: 0;
  background-color: #f8f9fa;
  padding: 1rem;
  overflow-y: auto;
}

/* 手機版 Sidebar 跑到上面 */
@media (max-width: 768px) {
  .main-body {
    flex-direction: column;
  }

  .sidebar {
    width: 100%;
  }

  .content {
    flex: none;
    padding: 1rem;
    min-height: auto;
  }
}

.content {
  flex: 1;
  padding: 1.5rem;
  overflow-y: auto;
  min-height: 0;
}
</style>
