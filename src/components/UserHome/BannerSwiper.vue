<template>
  <!-- banner Swiper -->
  <div>
    <!-- :space-between="30" -->
    <swiper class="swiper-position " :slides-per-view="1" :modules="modules"
      :autoplay="{ delay: 2500, disableOnInteraction: false, }" :loop="true">
      <swiper-slide>
        <img
          src="https://storage.googleapis.com/vue-course-api.appspot.com/jiangs2023/1676615737276.jpg"
          alt="" class="">
        <div class="bannerText text-center">
          <p class="fs-3 fs-lg-1 fw-bold">法式烘焙 C'est la vie</p>
          <p class="fs-6 fs-lg-5 fw-light mb-5">生活就像一道道甜品，不品嚐怎麼知道哪道更適合</p>
          <RouterLink to="/products"><button type="button"
              class="callToActionBtn btn btn-outline-light rounded-pill  fs-5"> 前往購買 </button></RouterLink>
        </div>
      </swiper-slide>
      <swiper-slide>
        <img
          src="https://storage.googleapis.com/vue-course-api.appspot.com/jiangs2023/1678511321195.jpg"
          alt="" class="">
        <div class="bannerText text-center">
          <p class="fs-3 fs-lg-1 fw-bold">法式烘焙 C'est la vie</p>
          <p class="fs-6 fs-lg-5 fw-light mb-5">生活就像一道道甜品，不品嚐怎麼知道哪道更適合</p>
          <RouterLink to="/products"> <button type="button"
              class="callToActionBtn btn btn-outline-light rounded-pill  fs-5"> 前往購買 </button></RouterLink>
        </div>
      </swiper-slide>
      <swiper-slide>
        <img
          src="https://storage.googleapis.com/vue-course-api.appspot.com/jiangs2023/1678511907160.jpg"
          alt="">
        <div class="bannerText text-center">
          <p class="fs-3 fs-lg-1 fw-bold">法式烘焙 C'est la vie</p>
          <p class="fs-6 fs-lg-5 fw-light mb-5">生活就像一道道甜品，不品嚐怎麼知道哪道更適合</p>
          <RouterLink to="/products"> <button type="button"
              class="callToActionBtn btn btn-outline-light rounded-pill  fs-5"> 前往購買 </button></RouterLink>
        </div>
      </swiper-slide>

    </swiper>
  </div>
</template>

<script>
import { Swiper, SwiperSlide } from 'swiper/vue'
// import { Navigation, Pagination } from 'swiper'
import { Autoplay } from 'swiper'

// Import Swiper styles
import 'swiper/css'
import 'swiper/css/navigation'
import 'swiper/css/pagination'

export default {
  data () {
    return {
      // modules: [Navigation, Pagination]
      modules: [Autoplay]
    }
  },
  components: {
    Swiper,
    SwiperSlide
  }
}
</script>

<style scoped>
.callToActionBtn {
  margin-top: 30px;
  padding-left: 30px;
  padding-right: 30px;
  padding-top: 10px;
  padding-bottom: 10px;
}

/* .swiper-position {
  position: relative;
} */

.bannerText {
  color: white;
  z-index: 999;
  position: absolute;
  top: 50%;
  left: 50%;
  /* 以文字中心來跟 banner 做定位 */
  transform: translate(-50%, -50%);
}

.swiper {
  max-width: 100%;
  height: 80vh;
}

.swiper-slide img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}</style>
