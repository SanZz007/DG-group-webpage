<template>
  <main class="container mx-auto p-4 bg-white shadow-lg rounded-lg my-4">
    <section>
      <div class="flex justify-between items-center mb-4">
        <h2 class="text-2xl font-bold text-gray-800">SECTION_Thumbnails</h2>
        <button
            @click="isExpanded = !isExpanded"
            class="text-blue-500 hover:underline flex items-center"
            aria-label="Toggle view"
        >
          {{ isExpanded ? 'Thu gọn' : 'Xem tất cả' }}
          <svg
              xmlns="http://www.w3.org/2000/svg"
              class="h-4 w-4 ml-1 transition-transform duration-300"
              :class="{ 'rotate-180': isExpanded }"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
          >
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
          </svg>
        </button>
      </div>

      <div v-if="!isExpanded" class="relative flex items-center">
        <button
            @click="scrollLeft"
            class="absolute left-0 z-10 p-2 bg-white rounded-full shadow-md hover:bg-gray-100 hidden sm:block"
            aria-label="Scroll left"
        >
          <svg class="h-6 w-6 text-gray-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
          </svg>
        </button>

        <div
            ref="scrollContainer"
            class="flex space-x-2 overflow-x-scroll w-full px-2 scroll-smooth"
        >
          <article
              v-for="(card, index) in cards"
              :key="index"
              class="card-container flex-none relative overflow-hidden shadow-md scrollable-card"
          >
            <img
                :src="card.image"
                :alt="`${card.title1} vs ${card.title2}`"
                class="w-full h-full object-cover rounded-t-lg"
            />

            <div
                class="card absolute bottom-0 left-0 right-0 bg-[#F0E68C] text-gray-800 p-2 rounded-b-lg flex items-center justify-between"
            >
              <div>
                <div class=" title-container text-sm font-semibold truncate flex items-center gap-2">
                  <h3 class="title">{{ card.title1 }}</h3>
                  <span>vs</span>
                  <h3 class="title">{{ card.title2 }}</h3>
                </div>
                <p class="subTitle ml-12 text-xs mt-2">{{ card.subtitle }}</p>
              </div>

              <div
                  v-if="card.isLive"
                  class="bg-red-500 text-white text-xs font-bold px-2 py-1 rounded live-card"
              >
                LIVE
              </div>
            </div>

            <div v-if="card.isHot" class="hot-badge" aria-label="Hot match">
              <img :src="fire" alt="fire" class="fire-gif" />
              <span class="hot-text">HOT</span>
            </div>
          </article>
        </div>

        <button
            @click="scrollRight"
            class="absolute right-0 z-10 p-2 bg-white rounded-full shadow-md hover:bg-gray-100 hidden sm:block"
            aria-label="Scroll right"
        >
          <svg class="h-6 w-6 text-gray-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
          </svg>
        </button>
      </div>

      <div
          v-else
          class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2"
      >
        <article
            v-for="(card, index) in cards"
            :key="index"
            class="card-container relative overflow-hidden shadow-md"
        >
          <img
              :src="card.image"
              :alt="`${card.title1} vs ${card.title2}`"
              class="w-full h-full object-cover rounded-t-lg"
          />

          <div
              class="card absolute bottom-0 left-0 right-0 bg-[#F0E68C] text-gray-800 p-2 rounded-b-lg flex items-center justify-between"
          >
            <div>
              <div class="ml-10 text-sm font-semibold truncate flex items-center gap-2">
                <h3 class="title">{{ card.title1 }}</h3>
                <span>vs</span>
                <h3 class="title">{{ card.title2 }}</h3>
              </div>
              <p class="subTitle text-xs mt-2">{{ card.subtitle }}</p>
            </div>

            <div
                v-if="card.isLive"
                class="bg-red-500 text-white text-xs font-bold px-2 py-1 rounded live-card"
            >
              LIVE
            </div>
          </div>

          <div v-if="card.isHot" class="hot-badge" aria-label="Hot match">
            <img :src="fire" alt="fire" class="fire-gif" />
            <span class="hot-text">HOT</span>
          </div>
        </article>
      </div>
    </section>
  </main>
</template>

<script setup>
import {ref, onMounted, onUnmounted} from 'vue';
import image1 from './image/image1.jpg';
import image2 from './image/image2.jpg';
import image3 from './image/image3.jpg';
import fire from './image/fire.png';

const cards = ref([
  {title1: 'Team A', title2: 'Team B', subtitle: 'BLV NONAME', isLive: true, isHot: true, image: image1},
  {title1: 'Team C', title2: 'Team D', subtitle: 'BLV NONAME', isLive: false, isHot: false, image: image2},
  {title1: 'Team A', title2: 'Team B', subtitle: 'BLV NONAME', isLive: true, isHot: false, image: image3},
  {title1: 'Team A', title2: 'Team B', subtitle: 'BLV NONAME', isLive: false, isHot: true, image: image1},
  {title1: 'Team A', title2: 'Team B', subtitle: 'BLV NONAME', isLive: false, isHot: false, image: image2},
  {title1: 'Team A', title2: 'Team B', subtitle: 'BLV NONAME', isLive: false, isHot: true, image: image3},
  {title1: 'Team A', title2: 'Team B', subtitle: 'BLV NONAME', isLive: true, isHot: false, image: image1},
  {title1: 'Team A', title2: 'Team B', subtitle: 'BLV NONAME', isLive: false, isHot: false, image: image2},
  {title1: 'Team A', title2: 'Team B', subtitle: 'BLV NONAME', isLive: false, isHot: true, image: image3},
  {title1: 'Team A', title2: 'Team B', subtitle: 'BLV NONAME', isLive: true, isHot: false, image: image1},
]);

const isExpanded = ref(false);
const scrollContainer = ref(null);
const scrollAmount = ref(0);

const calculateScrollAmount = () => {
  if (scrollContainer.value) {
    const cardElement = scrollContainer.value.querySelector('.card-container');
    if (cardElement) {
      const cardWidth = cardElement.offsetWidth;
      scrollAmount.value = cardWidth + 16;
    }
  }
};

const scrollLeft = () => {
  if (scrollContainer.value) {
    scrollContainer.value.scrollLeft -= scrollAmount.value;
  }
};

const scrollRight = () => {
  if (scrollContainer.value) {
    scrollContainer.value.scrollLeft += scrollAmount.value;
  }
};

onMounted(() => {
  window.addEventListener('resize', calculateScrollAmount);
  calculateScrollAmount();
});

onUnmounted(() => {
  window.removeEventListener('resize', calculateScrollAmount);
});
</script>

<style scoped>
/* --- The rest of your existing CSS code (non-media query styles) --- */
.overflow-x-scroll::-webkit-scrollbar {
  display: none;
}

.overflow-x-scroll {
  -ms-overflow-style: none; /* IE and Edge */
  scrollbar-width: none; /* Firefox */
}

.card-container {
  /* Common styles for both views */
  border-radius: 15px;
  border: 1px solid #e4b764;
}

.scrollable-card {
  /* Styles for the non-expanded (horizontal scroll) view */
  width: calc(50% - 8px); /* 8px is half of the 16px gap (space-x-4) */
}

.card {
  border-radius: 15px;
  background: linear-gradient(#e4b764, #f8e889);
  border: 1px solid #e4b764;
}

.live-card {
  background: linear-gradient(180deg, #ff6761 0%, #ff1d1d 100%);
  border: 1px solid var(--Red-Color, #ff1d1d);
}

.hot-badge {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: linear-gradient(138.45deg, #8a5e3c 2.21%, #f7e788 63.67%, #e7b965 79.94%, #b98943 88.98%);
  border: 1px solid #e4b764;
  color: white;
  font-size: 14px;
  position: absolute;
  top: 0;
  right: 0;
  z-index: 10;
  text-transform: uppercase;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.5);
  width: 35px;
  height: 26px;
  padding-bottom: 1px;
  padding-left: 1px;
  border-bottom-left-radius: 30px;
  box-shadow: -2px 2px 4px 0px #1a1a1a80;
}

.fire-gif {
  position: absolute;
  bottom: 0;
  width: 41px;
  height: 29px;
  object-fit: cover;
  z-index: 1;
}

.hot-text {
  position: relative;
  z-index: 2;
  color: #ff0000;
  font-size: 14px;
  text-transform: uppercase;
  font-family: Roboto, sans-serif;
  font-weight: 900;
  line-height: 100%;
  text-align: center;
  transform: rotate(370deg);
  -webkit-text-stroke: 1px #f8e889;
  paint-order: stroke fill;
}

/* Base styles for .title and .subTitle (larger screens) */
.title {
  font-family: Roboto, sans-serif;
  color: var(--grey1, #5c5c5c);
  font-weight: 400;
  font-size: 16px;
}

.subTitle {
  font-family: Roboto, sans-serif;
  font-weight: 700;
  font-size: 16px;
  margin-left: 40px;
}

/* Media Queries */
@media (min-width: 640px) {
  .scrollable-card {
    width: 280px;
  }
}
.title-container{
  margin-left: 40px;
}
/* This is the key change. Put the max-width media query last. */
@media (max-width: 640px) {
  /* Yellow title/subtitle container height */
  .card {
    height: 34px;
    border-bottom-left-radius: 0px;
    border-bottom-right-radius: 0px;
    display: flex;                /* enable flexbox */
    align-items: center;          /* center vertically */
    justify-content: center;      /* center horizontally */
    padding: 0 6px;
    text-align: center;           /* center text */
    margin: 0 10px 0 10px;
  }

  /* Title font */
  .title {
    font-size: 10px;
    line-height: 1.2;
    margin: 0; /* remove default margins */
  }

  /* Subtitle font */
  .subTitle {
    font-size: 10px;
    margin: 0; /* remove all margins */
    line-height: 1.2;
  }

  /* Title container spacing */
  .title-container {
    margin: 0; /* remove left margin */
    gap: 4px;  /* small gap between title1, vs, title2 */
    justify-content: center; /* keep in center */
  }

  /* Live badge size */
  .live-card {
    font-size: 8px;
    padding: 1px 4px;
    margin-left: 10px;
  }
}


</style>