<template>
  <GoTop></GoTop>
  <SocialIcon></SocialIcon>

  <!-- ScroolDown -->
  <!-- <div class="position-absolute bottom-10 end-50" style="z-index:1000; margin-right:-30px" @click="scroll()"
    @keydown="enter">
    <span id="scrollArrow" class="btn fs-3 text-light ">
      <i class="bi bi-chevron-double-down"></i>
    </span>
  </div> -->

  <div class="section1 container-fluid g-0 position-relative" >
    <div class="scroll cursor-pointer bottom-10" @click="scroll()" style="z-index:2000">
      <span class="scrollText">Scroll</span>
    </div>
    <!-- hero banner -->
    <BannerSwiper></BannerSwiper>
  </div>

  <div class="container-fluid">
    <div class="row justify-content-center align-items-center bg-light">
      <div class="col-8 py-18">
        <p class="text-center fs-2 fw-bold mb-5"> 🌞 清晨一點甜，讓你的一天好開始 🌞</p>
        <p class="text-center fs-6 lh-lg">清晨一點甜 Some Sweet Bakery
          甜點店，是一家獨特且美味的甜點店，提供各種經典及創新的甜點與茶點。<br>我們的手工製作精緻烘焙品，以最新鮮的配料和細膩的製作工藝製作，令您的味蕾得到最完美的享受。<br>邀請您與朋友在清晨一點甜 Some Sweet
          Bakery 甜點店，享受美味的甜點和舒適的氛圍。</p>
      </div>
    </div>
  </div>
  <!-- 熱門商品 -->
  <div class="banner bg-cover">
    <div class="container top-section mb-10 ">
      <div class="section-title  p-10">
        <h3 class="text-center fs-6 fw-light mb-1">TOP POPULAR</h3>
        <h4 class="text-center mb-4  pb-3">熱門商品</h4>
      </div>
      <div class="row row-cols-1  row-cols-md-3 g-4">
        <div class="col">
          <div class="card card-hover h-100 rounded-5 border bg-light ">
            <img
              src="https://storage.googleapis.com/vue-course-api.appspot.com/jiangs2023/1677468903602.jpg"
              class="card-img-top rounded-5 p-5" alt="...">
            <div class="card-body ">
              <h5 class="card-title">法式經典</h5>
              <RouterLink to="/products" class="stretched-link float-end btn-link fs-6 fw-medium">立即前往 <i
                  class="bi bi-chevron-right"></i></RouterLink>
            </div>
          </div>
        </div>
        <div class="col">
          <div class="card card-hover h-100 rounded-5 border bg-light">
            <img
              src="https://storage.googleapis.com/vue-course-api.appspot.com/jiangs2023/1677469053444.jpg"
              class="card-img-top rounded-5 p-5" alt="...">
            <div class="card-body ">
              <h5 class="card-title">派皮系列</h5>
              <RouterLink to="/products" class="stretched-link float-end btn-link fs-6 fw-medium">立即前往<i
                  class="bi bi-chevron-right"></i></RouterLink>
            </div>
          </div>
        </div>
        <div class="col">
          <div class="card card-hover h-100 rounded-5 border bg-light">
            <img
              src="https://storage.googleapis.com/vue-course-api.appspot.com/jiangs2023/1678512069480.jpg"
              class="card-img-top rounded-5 p-5" alt="...">
            <div class="card-body ">
              <h5 class="card-title">常溫點心</h5>
              <RouterLink to="/products" class=" stretched-link float-end btn-link fs-6 fw-medium">立即前往<i
                  class="bi bi-chevron-right"></i></RouterLink>
            </div>
          </div>
        </div>
      </div>
    </div>

  </div>

  <!-- 最新文章 -->
  <div class="bg-light">
    <div class="container  pb-10">
      <div class="section-title mb-10 pt-10">
        <h3 class="text-center fs-6 fw-light mb-1">NEW ARTICLES</h3>
        <h4 class="text-center mb-4 pb-3 m">最新文章</h4>
      </div>
      <div class="row">
        <div class="col-md-6">
          <div class="card mb-3 rounded-4 card-hover border rounded-5">
            <div class="row g-0">
              <div class="col-md-6 p-5 ">
                <img :src="article[0]?.imageUrl" class="img-fluid rounded-4 position-relative" alt="...">
              </div>
              <div class="col-md-6">
                <div class="card-body h-100 d-flex flex-column ">
                  <h5 class="card-title">{{ article[0]?.title }}</h5>
                  <p class="card-text">{{ dateTranslate(article[0]?.create_at) }}</p>
                  <p class="card-text"><small class="text-muted">作者 : {{ article[0]?.author }}</small></p>
                  <RouterLink :to="`/blog/${article[0]?.id}`" class="stretched-link ">查看文章</RouterLink>
                  <div
                    class="position-absolute top-0 start-0  p-2 bg-danger border border-3 border-light text-white rounded-0">
                    NEW</div>
                </div>
              </div>
            </div>
          </div>
        </div>
        <div class="col-md-6">
          <div class="card mb-3 rounded-4 card-hover border rounded-5">
            <!-- d-flex flex-column flex-column-reverse flex-md-row -->
            <div class="row  g-0">
              <div class="col-md-6 p-5">
                <img :src="article[1]?.imageUrl" class="img-fluid rounded-4" alt="...">
              </div>
              <div class="col-md-6 ">
                <div class="card-body h-100 d-flex flex-column">
                  <h5 class="card-title">{{ article[1]?.title }}</h5>
                  <p class="card-text">{{ dateTranslate(article[1]?.create_at) }}</p>
                  <p class="card-text"><small class="text-muted">作者 : {{ article[1]?.author }}</small></p>
                  <RouterLink :to="`/blog/${article[1]?.id}`" class="stretched-link">查看文章</RouterLink>
                  <!-- <a href="#" >Go somewhere</a> -->
                </div>
              </div>

            </div>
          </div>
        </div>
      </div>

    </div>
  </div>
  <!-- 好評推薦 -->
  <div class="bg-light p-10 mb-10">
    <div class="container">
      <div class="section-title mb-10">
        <h3 class="text-center fs-6 fw-light mb-1">RECOMMENDATION</h3>
        <h4 class="text-center mb-4 pb-3">好評推薦</h4>
      </div>
      <RecommendSwiper></RecommendSwiper>
    </div>
  </div>
  <!-- 推薦商品 -->
  <div class="recommend banner recommend-bg-cover">
    <div class="container ">
      <div class="section-title mb-10 ">
        <h3 class="text-center fs-6 fw-light mb-1">WE RECOMMEND</h3>
        <h4 class="text-center mb-4 pb-3">推薦商品</h4>
      </div>
      <RecommendProductsSwiper></RecommendProductsSwiper>
    </div>
  </div>

  <CouponCopy ref="coupon"></CouponCopy>
  <div
    class="bg-bk-bread position-absolute position-fixed bottom-20 left-10 writing-mode rounded-4 p-4 border border-light border-2"
    style="margin-left:-10px;z-index:100"><a href="" @click.prevent="showToast()" class="text-white p-5">領 取 優 惠 碼</a>
  </div>
</template>

<script>
import SocialIcon from '../../components/UserHome/SocialIcon.vue'
import BannerSwiper from '../../components/UserHome/BannerSwiper.vue'
import RecommendSwiper from '../../components/UserHome/RecommendSwiper.vue'
import GoTop from '../../components/GoTop.vue'
import CouponCopy from '../../components/UserHome/CouponCopy.vue'
import RecommendProductsSwiper from '../../components/UserHome/RecommendProductsSwiper.vue'

const { VITE_APP_URL, VITE_APP_PATH } = import.meta.env

export default {
  data () {
    return {
      article: []
    }
  },
  methods: {
    getArticles () {
      this.$http.get(`${VITE_APP_URL}api/${VITE_APP_PATH}/articles`)
        .then(res => {
          const { articles } = res.data
          this.article = articles
          console.log(this.article)
        })
    },
    scroll () {
      window.scrollBy({
        top: window.innerHeight - window.pageYOffset,
        behavior: 'smooth'
      })
    },
    dateTranslate (time) {
      const localDate = new Date(time * 1000)
      return localDate.toLocaleDateString()
    },
    showToast () {
      this.$refs.coupon.showCoupon()
    }
  },
  components: {
    BannerSwiper,
    RecommendSwiper,
    GoTop,
    CouponCopy,
    RecommendProductsSwiper,
    SocialIcon
  },
  mounted () {
    this.getArticles()
  }
}
</script>

<style scoped lang="scss">
.banner {
  background-image: url(../../assets/Group103.jpg);
}

.bg-cover {
  background-attachment: fixed;
}

.bg-cover {
  background-repeat: no-repeat;
  background-position: 50%;
  background-size: cover;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;

}

.recommend-bg-cover {
  background-attachment: fixed;
  background-repeat: no-repeat;
  background-position: bottom;
  background-size: cover;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;

}

.writing-mode {
  writing-mode: vertical-rl
}

.intro-img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.top-section .card-img-top {
  width: 100%;
  height: 300px;
  object-fit: cover;
}

.card-hover img {
  filter: brightness(1);
  overflow: hidden;
}

.card-hover:hover img {
  filter: brightness(0.9);
  // height: 100%;
  // transform: scale(1.1);
  transition: 0.5s;
}

.aboutBanner {
  // margin-top: 100px;
  height: 500px;
  background-color: #544c4a;
  position: relative;
}

.btn-link {
  padding-bottom: 10px;
  border-bottom: 3px solid transparent;
}

.btn-link:hover {
  border-bottom: 3px solid #034d83;
  transition: 0.4s;
}

/* Hero 頁尾 scrollDownArrow 動畫 */
#scrollArrow {
  animation: pulse 1.8s infinite;

}

@keyframes pulse {
  0% {
    transform: translateY(0px);
  }

  50% {
    transform: translateY(-20px);
  }

  100% {
    transform: translateY(0px);
  }
}

.card-hover {
  box-shadow: rgba(0, 0, 0, 0.01) 0px 15px 30px, rgba(0, 0, 0, 0.01) 0px 5px 10px;
}

.card-hover:hover {
  transition: 0.5s;
  box-shadow: rgba(0, 0, 0, 0.1) 0px 15px 30px, rgba(0, 0, 0, 0.1) 0px 5px 10px;
}

.scroll .scrollText {
  position: absolute;
  top: 0;
  color: #ffffff;
  font-size: 11px;
  animation-duration: 1.4s;
  animation-timing-function: ease;
  animation-delay: 0s;
  animation-iteration-count: infinite;
  animation-direction: normal;
  animation-fill-mode: none;
  animation-play-state: running;
  animation-name: custom01;
}

.scroll {
  position: absolute;
  width: 30px;
  height: 130px;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  opacity: 1;
  animation-duration: 2.1s;
  animation-timing-function: ease;
  animation-delay: 0s;
  animation-iteration-count: 1;
  animation-direction: normal;
  animation-fill-mode: none;
  animation-play-state: running;
  animation-name: custom02;
}

.scroll .scrollText:after {
  content: "";
  position: absolute;
  display: inline-block;
  width: 1px;
  height: 80px;
  background-color: #ffffff;
  left: 14px;
  bottom: -130px;
  animation-duration: 0.9s;
  animation-timing-function: ease-in-out;
  animation-delay: 0s;
  animation-iteration-count: infinite;
  animation-direction: normal;
  animation-fill-mode: none;
  animation-play-state: running;
  animation-name: custom03;
}

@keyframes custom02 {
  0% {
    opacity: 0;
  }

  93% {
    opacity: 0;
  }

  95% {
    opacity: 1;
  }

  to {
    opacity: 1;
  }
}

@keyframes custom01 {
  0% {
    top: 0;
  }

  50% {
    top: 5px;
  }

  to {
    top: 0;
  }
}

@keyframes custom03 {
  0% {
    height: 0;
    bottom: -12px;
  }

  15% {
    height: 12px;
    bottom: -24px;
  }

  50% {
    height: 80px;
    bottom: -92px;
  }

  85% {
    height: 12px;
    bottom: -118px;
  }

  to {
    height: 0;
    bottom: -130px;
  }
}
</style>
