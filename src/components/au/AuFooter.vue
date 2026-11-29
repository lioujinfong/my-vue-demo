<template>
  <div class="au-footer">
    <div class="footer-inner">
      <!-- 品牌區：校徽 + 校名 -->
      <div class="brand-col">
        <div class="brand">
          <img :src="auLogo" :alt="$t('navbar_au.auTitle')" class="brand-logo" />
          <div class="brand-text">
            <div class="brand-name">真理大學</div>
            <div class="brand-en">Aletheia University</div>
          </div>
        </div>

        <div class="view-count">
          <i class="bi bi-eye"></i>
          <span class="label">{{ $t('footer.viewCountTitle') }}</span>
          <span class="count">1,234,567</span>
        </div>

        <div class="social-icons">
          <a href="https://www.au.edu.tw/" target="_blank" rel="noopener" :title="$t('footer_au.website')">
            <i class="bi bi-globe2"></i>
          </a>
          <a v-for="campus in campuses" :key="campus.key" :href="campus.map" target="_blank" rel="noopener"
             :title="`${$t(`footer_au.${campus.key}`)} ${$t('footer_au.googleMap')}`">
            <i class="bi bi-geo-alt-fill"></i>
          </a>
          <a href="tel:0226212121" :title="$t('footer_au.phone')">
            <i class="bi bi-telephone-fill"></i>
          </a>
        </div>
      </div>

      <!-- 校區資訊（資料來源：au.edu.tw 官網頁尾） -->
      <div class="campus-col">
        <h3>{{ $t('footer_au.locationInfoTitle') }}</h3>
        <div class="campus-list">
          <div v-for="campus in campuses" :key="campus.key" class="campus">
            <div class="campus-head">
              <strong>{{ $t(`footer_au.${campus.key}`) }}</strong>
              <a :href="campus.map" target="_blank" rel="noopener" class="map-link">
                <i class="bi bi-geo-alt-fill"></i> {{ $t('footer_au.googleMap') }}
              </a>
            </div>
            <p><i class="bi bi-house-door-fill"></i><span>{{ $t(`footer_au.${campus.key}Address`) }}</span></p>
            <p>
              <i class="bi bi-telephone-fill"></i>
              <span>
                <template v-for="(tel, i) in campus.tels" :key="tel">
                  <span v-if="i > 0" class="sep">｜</span>
                  <a :href="`tel:${tel.replace(/[^\d]/g, '')}`">{{ tel }}</a>
                </template>
              </span>
            </p>
          </div>
        </div>
      </div>
    </div>

    <div class="copyright">Copyright © Aletheia University｜{{ $t('footer_au.copyright') }}</div>
  </div>
</template>

<script>
import auLogo from '@/assets/au_logo.png'

export default {
  name: 'AuFooter',
  data() {
    return {
      auLogo,
      campuses: [
        {
          key: 'taipei',
          map: 'https://maps.app.goo.gl/bHF9ARypgRnxzaox7',
          tels: ['(02) 2621-2121', '(02) 6604-5099']
        },
        {
          key: 'tainan',
          map: 'https://maps.app.goo.gl/v918XRoq1pE5SFFZ8',
          tels: ['(06) 570-3100', '(06) 602-0355']
        }
      ]
    }
  }
}
</script>

<style scoped>
.au-footer {
  margin: 2.5rem 1.5rem 1.5rem;
  background-color: var(--theme-footer, #BF5640);
  border-radius: 1.25rem;
  color: #fff;
  overflow: hidden;
}

.au-footer a {
  color: #fff;
  text-decoration: none;
}

.au-footer a:hover {
  text-decoration: underline;
}

.footer-inner {
  display: grid;
  grid-template-columns: minmax(260px, 1fr) 2fr;
  gap: 2.5rem;
  padding: 2rem 2.5rem 1.75rem;
}

/* ---- 品牌區 ---- */
.brand {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.brand-logo {
  width: 72px;
  height: 72px;
  object-fit: contain;
  background: #fff;
  border-radius: 50%;
  padding: 6px;
  flex-shrink: 0;
}

.brand-name {
  font-size: 1.75rem;
  font-weight: 700;
  letter-spacing: 0.15em;
  line-height: 1.2;
}

.brand-en {
  font-size: 0.95rem;
  opacity: 0.9;
  letter-spacing: 0.03em;
}

.view-count {
  margin-top: 1.5rem;
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  background: #fff;
  color: #333;
  border-radius: 999px;
  padding: 0.45rem 1.1rem;
}

.view-count i {
  font-size: 1.25rem;
  color: var(--theme-footer, #BF5640);
}

.view-count .label {
  font-size: 0.9rem;
}

.view-count .count {
  font-size: 1.15rem;
  font-weight: 700;
}

.social-icons {
  display: flex;
  gap: 0.6rem;
  margin-top: 1.25rem;
}

.social-icons a {
  width: 2.5rem;
  height: 2.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.18);
  font-size: 1.15rem;
  transition: background 0.2s;
}

.social-icons a:hover {
  background: rgba(255, 255, 255, 0.35);
  text-decoration: none;
}

/* ---- 校區資訊 ---- */
.campus-col h3 {
  font-size: 1.25rem;
  font-weight: 700;
  margin: 0 0 1rem;
  padding-left: 0.75rem;
  border-left: 4px solid #fff;
}

.campus-list {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.25rem;
}

.campus {
  background: rgba(255, 255, 255, 0.12);
  border-radius: 0.75rem;
  padding: 1rem 1.25rem;
}

.campus-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  margin-bottom: 0.6rem;
}

.campus-head strong {
  font-size: 1.1rem;
}

.map-link {
  font-size: 0.8rem;
  padding: 0.15rem 0.6rem;
  border: 1px solid rgba(255, 255, 255, 0.7);
  border-radius: 999px;
  white-space: nowrap;
}

.campus p {
  display: flex;
  gap: 0.5rem;
  margin: 0.35rem 0;
  font-size: 0.95rem;
  line-height: 1.5;
}

.campus p > i {
  opacity: 0.85;
}

.sep {
  opacity: 0.6;
}

.copyright {
  border-top: 1px solid rgba(255, 255, 255, 0.25);
  padding: 0.85rem 1rem;
  text-align: center;
  font-size: 0.85rem;
  background: rgba(0, 0, 0, 0.08);
}

/* ---- RWD ---- */
@media (max-width: 1100px) {
  .campus-list {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .au-footer {
    margin: 1.5rem 1rem 1rem;
  }

  .footer-inner {
    grid-template-columns: 1fr;
    gap: 1.75rem;
    padding: 1.5rem 1.25rem;
  }

  .brand-col {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
  }

  .brand-logo {
    width: 60px;
    height: 60px;
  }

  .brand-name {
    font-size: 1.4rem;
  }

  .campus p {
    font-size: 0.875rem;
  }
}
</style>
