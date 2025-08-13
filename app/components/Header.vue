<!--<template>-->
<!--  <header class="bg-gray-900 text-white font-sans relative">-->
<!--    &lt;!&ndash; Combined Logo Background (spans both bars) &ndash;&gt;-->
<!--    <div class="logo-bg absolute left-0 z-10">-->
<!--      <a href="#" class="logo absolute right-4 top-1/2 -translate-y-1/2">LOGO</a>-->
<!--    </div>-->

<!--    &lt;!&ndash; Top Gradient Bar &ndash;&gt;-->
<!--    <div class="bg-gradient-to-r from-[#F8E889] to-[#E4B764] relative">-->
<!--      <div class="right-top-nav relative  pl-0 lg:pl-[488px] flex items-center justify-between px-4">-->

<!--        &lt;!&ndash; Desktop Navigation Links &ndash;&gt;-->
<!--        <nav-->
<!--            class="hidden lg:flex h-full items-center space-x-[40px]"-->
<!--        >-->
<!--          <a href="#" class="text-black duration-200 whitespace-nowrap">LỊCH TRỰC TIẾP</a>-->
<!--          <a href="#" class="text-black duration-200 whitespace-nowrap">LỊCH THI ĐẤU</a>-->
<!--          <a href="#" class="text-black duration-200 whitespace-nowrap">TỶ LỆ KÈO</a>-->
<!--          <a href="#" class="text-black duration-200 whitespace-nowrap">KẾT QUẢ</a>-->
<!--          <a href="#" class="text-black duration-200 whitespace-nowrap">PHÒNG CHAT</a>-->
<!--          <a href="#" class="text-black duration-200 whitespace-nowrap">TIN TỨC</a>-->
<!--        </nav>-->

<!--        &lt;!&ndash; Buttons (Desktop only) &ndash;&gt;-->
<!--        <div class="hidden lg:flex items-center space-x-4 hide-on-small">-->
<!--          <button-->
<!--              class="register-button text-gray-900 font-semibold px-6 py-2 rounded-full border border-white/20"-->
<!--          >-->
<!--            ĐĂNG KÝ-->
<!--          </button>-->
<!--          <button-->
<!--              class="login-button font-semibold px-6 py-2 rounded-full border border-white/20"-->
<!--          >-->
<!--            <span class="login-text">ĐĂNG NHẬP</span>-->
<!--          </button>-->
<!--        </div>-->

<!--        &lt;!&ndash; Mobile Hamburger Button &ndash;&gt;-->
<!--        <button-->
<!--            @click="isMobileMenuOpen = !isMobileMenuOpen"-->
<!--            class="lg:hidden focus:outline-none"-->
<!--            aria-label="Toggle navigation menu"-->
<!--        >-->
<!--          <svg-->
<!--              v-if="!isMobileMenuOpen"-->
<!--              class="h-8 w-8 text-black"-->
<!--              fill="none"-->
<!--              stroke="currentColor"-->
<!--              stroke-width="2"-->
<!--              viewBox="0 0 24 24"-->
<!--              stroke-linecap="round"-->
<!--              stroke-linejoin="round"-->
<!--          >-->
<!--            <line x1="3" y1="6" x2="21" y2="6" />-->
<!--            <line x1="3" y1="12" x2="21" y2="12" />-->
<!--            <line x1="3" y1="18" x2="21" y2="18" />-->
<!--          </svg>-->
<!--          <svg-->
<!--              v-else-->
<!--              class="h-8 w-8 text-black"-->
<!--              fill="none"-->
<!--              stroke="currentColor"-->
<!--              stroke-width="2"-->
<!--              viewBox="0 0 24 24"-->
<!--              stroke-linecap="round"-->
<!--              stroke-linejoin="round"-->
<!--          >-->
<!--            <line x1="18" y1="6" x2="6" y2="18" />-->
<!--            <line x1="6" y1="6" x2="18" y2="18" />-->
<!--          </svg>-->
<!--        </button>-->
<!--      </div>-->

<!--      &lt;!&ndash; Mobile Navigation Menu &ndash;&gt;-->
<!--      <nav-->
<!--          v-show="isMobileMenuOpen"-->
<!--          class="lg:hidden bg-gradient-to-r from-[#F8E889] to-[#E4B764] px-4 pb-4"-->
<!--      >-->
<!--        <a-->
<!--            href="#"-->
<!--            class="block py-2 text-black border-b border-black/10 last:border-none"-->
<!--        >LỊCH TRỰC TIẾP</a-->
<!--        >-->
<!--        <a-->
<!--            href="#"-->
<!--            class="block py-2 text-black border-b border-black/10 last:border-none"-->
<!--        >LỊCH THI ĐẤU</a-->
<!--        >-->
<!--        <a-->
<!--            href="#"-->
<!--            class="block py-2 text-black border-b border-black/10 last:border-none"-->
<!--        >TỶ LỆ KÈO</a-->
<!--        >-->
<!--        <a-->
<!--            href="#"-->
<!--            class="block py-2 text-black border-b border-black/10 last:border-none"-->
<!--        >KẾT QUẢ</a-->
<!--        >-->
<!--        <a-->
<!--            href="#"-->
<!--            class="block py-2 text-black border-b border-black/10 last:border-none"-->
<!--        >PHÒNG CHAT</a-->
<!--        >-->
<!--        <a-->
<!--            href="#"-->
<!--            class="block py-2 text-black border-b border-black/10 last:border-none"-->
<!--        >TIN TỨC</a-->
<!--        >-->
<!--      </nav>-->
<!--    </div>-->

<!--    &lt;!&ndash; Bottom Black Bar &ndash;&gt;-->
<!--    <div class="bg-black right-buttom-nav relative">-->
<!--      <div-->
<!--          class="ml-0 lg:ml-[488px] h-full flex items-center justify-between px-4 overflow-x-auto scrollbar-hide"-->
<!--      >-->
<!--        <nav-->
<!--            class="hidden lg:flex space-x-4 lg:space-x-8 whitespace-nowrap min-w-max"-->
<!--        >-->
<!--          <a-->
<!--              href="#"-->
<!--              class="flex items-center text-white hover:text-white/80 transition-colors duration-200"-->
<!--          >-->
<!--            <svg-->
<!--                class="h-5 w-5 mr-1"-->
<!--                fill="currentColor"-->
<!--                viewBox="0 0 24 24"-->
<!--            >-->
<!--              <path-->
<!--                  d="M21 3.5c0-.82-.68-1.5-1.5-1.5H4.5C3.68 2 3 2.68 3 3.5v13c0 .82.68 1.5 1.5 1.5h1.5v4l4-4h11c.82 0 1.5-.68 1.5-1.5v-13z"-->
<!--              />-->
<!--            </svg>-->
<!--            <span>Bóng Tin</span>-->
<!--          </a>-->
<!--          <a-->
<!--              href="#"-->
<!--              class="flex items-center text-white hover:text-white/80 transition-colors duration-200"-->
<!--          >-->
<!--            <svg-->
<!--                class="h-5 w-5 mr-1"-->
<!--                fill="currentColor"-->
<!--                viewBox="0 0 24 24"-->
<!--            >-->
<!--              <path-->
<!--                  d="M21 6.5l-8-5v13l8-5V6.5zM11 2v11l-8 5V7l8-5z"-->
<!--              />-->
<!--            </svg>-->
<!--            <span>Reels</span>-->
<!--          </a>-->
<!--          <a-->
<!--              href="#"-->
<!--              class="flex items-center text-white hover:text-white/80 transition-colors duration-200"-->
<!--          >-->
<!--            <svg-->
<!--                class="h-5 w-5 mr-1"-->
<!--                fill="currentColor"-->
<!--                viewBox="0 0 24 24"-->
<!--            >-->
<!--              <path-->
<!--                  d="M12 2l-2 6H4l5 4-2 6 5-4 5 4-2-6 5-4h-7z"-->
<!--              />-->
<!--            </svg>-->
<!--            <span>Highlight</span>-->
<!--          </a>-->
<!--          <a-->
<!--              href="#"-->
<!--              class="flex items-center text-white hover:text-white/80 transition-colors duration-200"-->
<!--          >-->
<!--            <svg-->
<!--                class="h-5 w-5 mr-1"-->
<!--                fill="currentColor"-->
<!--                viewBox="0 0 24 24"-->
<!--            >-->
<!--              <path-->
<!--                  d="M12 2c-3.31 0-6 2.69-6 6v3c0 2.21-1.79 4-4 4v1h16v-1c-2.21 0-4-1.79-4-4V8c0-3.31-2.69-6-6-6zM10 8c0 1.1-.9 2-2 2s-2-.9-2-2 .9-2 2-2 2 .9 2 2zM16 11c0-1.1-.9-2-2-2s-2 .9-2 2-.9 2-2 2zM12 18h2c1.1 0 2-.9 2-2v-4c0-1.1-.9-2-2-2h-2c-1.1 0-2 .9-2 2v4c0 1.1.9 2 2 2z"-->
<!--              />-->
<!--            </svg>-->
<!--            <span>Tin Kèo</span>-->
<!--          </a>-->
<!--          <a-->
<!--              href="#"-->
<!--              class="flex items-center text-white hover:text-white/80 transition-colors duration-200"-->
<!--          >-->
<!--            <svg-->
<!--                class="h-5 w-5 mr-1"-->
<!--                fill="currentColor"-->
<!--                viewBox="0 0 24 24"-->
<!--            >-->
<!--              <path-->
<!--                  d="M21 3.5c0-.82-.68-1.5-1.5-1.5H4.5C3.68 2 3 2.68 3 3.5v13c0 .82.68 1.5 1.5 1.5h1.5v4l4-4h11c.82 0 1.5-.68 1.5-1.5v-13zM15.5 11.5L12 8l-3.5 3.5-1.5-1.5L12 5l5 5z"-->
<!--              />-->
<!--            </svg>-->
<!--            <span>Phim Ảnh</span>-->
<!--          </a>-->
<!--          <a-->
<!--              href="#"-->
<!--              class="flex items-center text-white hover:text-white/80 transition-colors duration-200"-->
<!--          >-->
<!--            <svg-->
<!--                class="h-5 w-5 mr-1"-->
<!--                fill="currentColor"-->
<!--                viewBox="0 0 24 24"-->
<!--            >-->
<!--              <path-->
<!--                  d="M12 2c-1.1 0-2 .9-2 2v16c0 1.1.9 2 2 2s2-.9 2-2V4c0-1.1-.9-2-2-2zM4 6v14c0 1.1.9 2 2 2s2-.9 2-2V6c0-1.1-.9-2-2-2s-2 .9-2 2zM20 6v14c0 1.1-.9 2-2 2s-2-.9-2-2V6c0-1.1.9-2 2-2s2 .9 2 2z"-->
<!--              />-->
<!--            </svg>-->
<!--            <span>Truyện Tranh</span>-->
<!--          </a>-->
<!--        </nav>-->
<!--        <div class="flex items-center space-x-4 flex-shrink-0 ml-4">-->
<!--          <div class="flex items-center text-sm font-semibold whitespace-nowrap">-->
<!--            <span>VN</span>-->
<!--            <span class="ml-1">TIẾNG VIỆT</span>-->
<!--          </div>-->
<!--          <label class="switch">-->
<!--            <input type="checkbox" />-->
<!--            <span class="slider"></span>-->
<!--          </label>-->
<!--        </div>-->
<!--      </div>-->
<!--    </div>-->
<!--  </header>-->
<!--</template>-->

<!--<script setup>-->
<!--import { ref } from "vue";-->
<!--const isMobileMenuOpen = ref(false);-->
<!--</script>-->

<!--<style scoped>-->
<!--.logo-bg {-->
<!--  width: 195px; /* Smaller width for mobile */-->
<!--  height: 81px; /* Smaller height for mobile */-->
<!--  border-top-right-radius: 40px;-->
<!--  background: #000000;-->
<!--}-->

<!--.logo {-->
<!--  font-family: Inter, sans-serif;-->
<!--  font-weight: 400;-->
<!--  font-size: 40px; /* Smaller font size for mobile */-->
<!--  color: white;-->
<!--}-->
<!--.right-top-nav{-->
<!--  height: 40.5px;-->
<!--}-->
<!--.right-buttom-nav{-->
<!--  height: 40.5px;-->
<!--}-->
<!--/* Add this to your style section */-->
<!--@media (max-width: 1499px) {-->
<!--  .hide-on-small {-->
<!--    display: none;-->
<!--  }-->
<!--}-->
<!--@media (min-width: 1024px) {-->
<!--  .logo-bg {-->
<!--    width: 488px; /* Larger width for desktop */-->
<!--    height: 107px; /* Larger height for desktop */-->
<!--    border-top-right-radius: 60px;-->
<!--    background: #000000;-->
<!--  }-->

<!--  .logo {-->
<!--    font-family: Inter, sans-serif;-->
<!--    font-weight: 400;-->
<!--    font-size: 96px; /* Larger font size for desktop */-->
<!--  }-->
<!--  .right-top-nav{-->
<!--    height: 53.5px;-->
<!--  }-->
<!--  .right-buttom-nav{-->
<!--    height: 53.5px;-->
<!--  }-->
<!--}-->

<!--/* Toggle switch styles */-->
<!--.switch {-->
<!--  position: relative;-->
<!--  display: inline-block;-->
<!--  width: 40px;-->
<!--  height: 20px;-->
<!--}-->

<!--.switch input {-->
<!--  opacity: 0;-->
<!--  width: 0;-->
<!--  height: 0;-->
<!--}-->

<!--.slider {-->
<!--  position: absolute;-->
<!--  cursor: pointer;-->
<!--  top: 0;-->
<!--  left: 0;-->
<!--  right: 0;-->
<!--  bottom: 0;-->
<!--  background-color: #4b5563;-->
<!--  transition: 0.4s;-->
<!--  border-radius: 20px;-->
<!--}-->

<!--.slider:before {-->
<!--  position: absolute;-->
<!--  content: "";-->
<!--  height: 16px;-->
<!--  width: 16px;-->
<!--  left: 2px;-->
<!--  bottom: 2px;-->
<!--  background-color: white;-->
<!--  transition: 0.4s;-->
<!--  border-radius: 50%;-->
<!--}-->

<!--input:checked + .slider {-->
<!--  background-color: #f8e889;-->
<!--}-->

<!--input:checked + .slider:before {-->
<!--  transform: translateX(20px);-->
<!--}-->

<!--/* Buttons styling */-->
<!--.register-button {-->
<!--  background: linear-gradient(180deg, #ffffff 0%, #f4f5f7 100%);-->
<!--  border: 1px solid var(&#45;&#45;Button-color-Button-stroke-1, #ffffff);-->
<!--  box-shadow: 0px 5px 11px 0px var(&#45;&#45;BlackalphaBlack10);-->
<!--  box-shadow: 0px 20px 20px 0px var(&#45;&#45;BlackalphaBlack9);-->
<!--  box-shadow: 0px 45px 27px 0px var(&#45;&#45;BlackalphaBlack5);-->
<!--  box-shadow: 0px 79px 32px 0px var(&#45;&#45;Color-sdsdColor-sd11);-->
<!--}-->

<!--.login-button {-->
<!--  background: linear-gradient(180deg, #5c5c5c 0%, #000000 100%);-->
<!--  border: 1px solid var(&#45;&#45;Color-3, #1a1a1a);-->
<!--  box-shadow: 0px 5px 11px 0px rgba(0, 0, 0, 0.1);-->
<!--}-->

<!--.login-text {-->
<!--  background-image: linear-gradient(180deg, #f8e889 0%, #e4b764 100%);-->
<!--  -webkit-background-clip: text;-->
<!--  background-clip: text;-->
<!--  color: transparent;-->
<!--  display: inline-block;-->
<!--}-->

<!--/* Hide scrollbar for Chrome, Safari and Opera */-->
<!--.scrollbar-hide::-webkit-scrollbar {-->
<!--  display: none;-->
<!--}-->
<!--/* Hide scrollbar for IE, Edge and Firefox */-->
<!--.scrollbar-hide {-->
<!--  -ms-overflow-style: none;-->
<!--  scrollbar-width: none;-->
<!--}-->
<!--</style>-->










<template>
  <header class="bg-gray-900 text-white font-sans relative">
    <!-- Logo Background -->
    <div class="logo-bg absolute left-0 z-10 flex items-center justify-end pr-4">
      <a href="#" class="logo">LOGO</a>
    </div>

    <!-- Top Gradient Bar -->
    <div class="bg-gradient-to-r from-[#F8E889] to-[#E4B764]">
      <div class="right-top-nav flex items-center justify-between px-4 lg:pl-[488px]">

        <!-- Desktop Navigation -->
        <nav
            class="hidden lg:flex h-full items-center space-x-[40px]"
        >
          <a href="#" class="text-black duration-200 whitespace-nowrap">LỊCH TRỰC TIẾP</a>
          <a href="#" class="text-black duration-200 whitespace-nowrap">LỊCH THI ĐẤU</a>
          <a href="#" class="text-black duration-200 whitespace-nowrap">TỶ LỆ KÈO</a>
          <a href="#" class="text-black duration-200 whitespace-nowrap">KẾT QUẢ</a>
          <a href="#" class="text-black duration-200 whitespace-nowrap">PHÒNG CHAT</a>
          <a href="#" class="text-black duration-200 whitespace-nowrap">TIN TỨC</a>
        </nav>

        <!-- Desktop Buttons -->
        <div class="hidden lg:flex items-center space-x-4 hide-on-small">
          <button class="register-button px-6 py-2 rounded-full font-semibold text-gray-900">ĐĂNG KÝ</button>
          <button class="login-button px-6 py-2 rounded-full font-semibold">
            <span class="login-text">ĐĂNG NHẬP</span>
          </button>
        </div>

        <!-- Mobile Menu Toggle -->
        <button @click="isMobileMenuOpen = !isMobileMenuOpen" class="lg:hidden">
          <MenuIcon v-if="!isMobileMenuOpen" />
          <CloseIcon v-else />
        </button>
      </div>

      <!-- Mobile Menu -->
      <nav v-show="isMobileMenuOpen" class="lg:hidden bg-gradient-to-r from-[#F8E889] to-[#E4B764] px-4 pb-4">
        <MobileLink v-for="link in topLinks" :key="link.text" :href="link.href" :text="link.text" />
      </nav>
    </div>

    <!-- Bottom Black Bar -->
        <div class="bg-black right-buttom-nav relative">
          <div
              class="ml-0 lg:ml-[488px] h-full flex items-center justify-between px-4 overflow-x-auto scrollbar-hide"
          >
        <nav
            class="hidden lg:flex space-x-4 lg:space-x-8 whitespace-nowrap min-w-max"
        >
          <a
              href="#"
              class="flex items-center text-white hover:text-white/80 transition-colors duration-200"
          >
            <svg
                class="h-5 w-5 mr-1"
                fill="currentColor"
                viewBox="0 0 24 24"
            >
              <path
                  d="M21 3.5c0-.82-.68-1.5-1.5-1.5H4.5C3.68 2 3 2.68 3 3.5v13c0 .82.68 1.5 1.5 1.5h1.5v4l4-4h11c.82 0 1.5-.68 1.5-1.5v-13z"
              />
            </svg>
            <span>Bóng Tin</span>
          </a>
          <a
              href="#"
              class="flex items-center text-white hover:text-white/80 transition-colors duration-200"
          >
            <svg
                class="h-5 w-5 mr-1"
                fill="currentColor"
                viewBox="0 0 24 24"
            >
              <path
                  d="M21 6.5l-8-5v13l8-5V6.5zM11 2v11l-8 5V7l8-5z"
              />
            </svg>
            <span>Reels</span>
          </a>
          <a
              href="#"
              class="flex items-center text-white hover:text-white/80 transition-colors duration-200"
          >
            <svg
                class="h-5 w-5 mr-1"
                fill="currentColor"
                viewBox="0 0 24 24"
            >
              <path
                  d="M12 2l-2 6H4l5 4-2 6 5-4 5 4-2-6 5-4h-7z"
              />
            </svg>
            <span>Highlight</span>
          </a>
          <a
              href="#"
              class="flex items-center text-white hover:text-white/80 transition-colors duration-200"
          >
            <svg
                class="h-5 w-5 mr-1"
                fill="currentColor"
                viewBox="0 0 24 24"
            >
              <path
                  d="M12 2c-3.31 0-6 2.69-6 6v3c0 2.21-1.79 4-4 4v1h16v-1c-2.21 0-4-1.79-4-4V8c0-3.31-2.69-6-6-6zM10 8c0 1.1-.9 2-2 2s-2-.9-2-2 .9-2 2-2 2 .9 2 2zM16 11c0-1.1-.9-2-2-2s-2 .9-2 2-.9 2-2 2zM12 18h2c1.1 0 2-.9 2-2v-4c0-1.1-.9-2-2-2h-2c-1.1 0-2 .9-2 2v4c0 1.1.9 2 2 2z"
              />
            </svg>
            <span>Tin Kèo</span>
          </a>
          <a
              href="#"
              class="flex items-center text-white hover:text-white/80 transition-colors duration-200"
          >
            <svg
                class="h-5 w-5 mr-1"
                fill="currentColor"
                viewBox="0 0 24 24"
            >
              <path
                  d="M21 3.5c0-.82-.68-1.5-1.5-1.5H4.5C3.68 2 3 2.68 3 3.5v13c0 .82.68 1.5 1.5 1.5h1.5v4l4-4h11c.82 0 1.5-.68 1.5-1.5v-13zM15.5 11.5L12 8l-3.5 3.5-1.5-1.5L12 5l5 5z"
              />
            </svg>
            <span>Phim Ảnh</span>
          </a>
          <a
              href="#"
              class="flex items-center text-white hover:text-white/80 transition-colors duration-200"
          >
            <svg
                class="h-5 w-5 mr-1"
                fill="currentColor"
                viewBox="0 0 24 24"
            >
              <path
                  d="M12 2c-1.1 0-2 .9-2 2v16c0 1.1.9 2 2 2s2-.9 2-2V4c0-1.1-.9-2-2-2zM4 6v14c0 1.1.9 2 2 2s2-.9 2-2V6c0-1.1-.9-2-2-2s-2 .9-2 2zM20 6v14c0 1.1-.9 2-2 2s-2-.9-2-2V6c0-1.1.9-2 2-2s2 .9 2 2z"
              />
            </svg>
            <span>Truyện Tranh</span>
          </a>
        </nav>
        <div class="flex items-center space-x-4 flex-shrink-0 ml-4">
          <span class="text-sm font-semibold whitespace-nowrap">VN <span class="ml-1">TIẾNG VIỆT</span></span>
          <label class="switch">
            <input type="checkbox" />
            <span class="slider"></span>
          </label>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref } from "vue";
const isMobileMenuOpen = ref(false);

// const topLinks = [
//   { text: "LỊCH TRỰC TIẾP", href: "#" },
//   { text: "LỊCH THI ĐẤU", href: "#" },
//   { text: "TỶ LỆ KÈO", href: "#" },
//   { text: "KẾT QUẢ", href: "#" },
//   { text: "PHÒNG CHAT", href: "#" },
//   { text: "TIN TỨC", href: "#" },
// ];
//
// const bottomLinks = [
//   { text: "Bóng Tin", icon: "chat" },
//   { text: "Reels", icon: "play" },
//   { text: "Highlight", icon: "star" },
//   { text: "Tin Kèo", icon: "bell" },
//   { text: "Phim Ảnh", icon: "tv" },
//   { text: "Truyện Tranh", icon: "bars" },
// ];
</script>

<style scoped>
.logo-bg {
  @apply w-[195px] h-[81px] lg:w-[488px] lg:h-[107px] bg-black rounded-tr-[40px] lg:rounded-tr-[60px];
}

.logo {
  @apply font-normal text-white text-[40px] lg:text-[96px];
}

.right-top-nav, .right-buttom-nav {
  @apply h-[40.5px] lg:h-[53.5px];
}

.switch {
  @apply relative inline-block w-10 h-5;
}
.switch input {
  @apply opacity-0 w-0 h-0;
}
.slider {
  @apply absolute cursor-pointer top-0 left-0 right-0 bottom-0 bg-gray-600 rounded-full transition-all;
}
.slider:before {
  @apply absolute content-[""] h-4 w-4 left-[2px] bottom-[2px] bg-white rounded-full transition-all;
}
input:checked + .slider {
  background-color: #f8e889;
}
input:checked + .slider:before {
  transform: translateX(20px);
}

.register-button {
  background: linear-gradient(180deg, #ffffff 0%, #f4f5f7 100%);
  border: 1px solid #ffffff;
}
.login-button {
  background: linear-gradient(180deg, #5c5c5c 0%, #000000 100%);
  border: 1px solid #1a1a1a;
}
.login-text {
  background-image: linear-gradient(180deg, #f8e889 0%, #e4b764 100%);
  -webkit-background-clip: text;
  color: transparent;
}
.scrollbar-hide::-webkit-scrollbar {
  display: none;
}
.scrollbar-hide {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
