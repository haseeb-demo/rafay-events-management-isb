<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const business = {
  title: "RAFAY EVENTS MANAGEMENT ISB",
  category: "Event management company",
  categories: ["Event management company"],
  address: "H, RAFAY EVENTS MANAGEMENT ISB, Karam elahi Town isb, 13, opp. Street Number 3, H-13, Islamabad, 44000, Pakistan",
  complete_address: {
    street: "H, Karam elahi Town isb, 13, opp. Street Number 3",
    borough: "H-13",
    city: "Islamabad",
    postal_code: "44000",
    state: "",
    country: "PK"
  },
  latitude: 33.6351109,
  longitude: 72.9825675,
  phone: "+92 343 5858086",
  place_id: "ChIJA2LahBGX3zgR1_Uf_xCjR0E",
  link: "https://www.google.com/maps/place/RAFAY+EVENTS+MANAGEMENT+ISB/data=!4m7!3m6!1s0x38df971184da6203:0x4147a310ff1ff5d7!8m2!3d33.6351109!4d72.9825675!16s%2Fg%2F11zxst1570!19sChIJA2LahBGX3zgR1_Uf_xCjR0E?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  review_count: 18,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 18
  },
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdU9M4XFTEd_zpQNZJ0DeuTy4rvgKG-XZzhB8Ul-U7zGX1lDH5Hn7OgSML5W6s2uNXsjnSn4OI7-VGTH_5DfurY88RuWBemNGWNNaUYBVMR2bVG7S-KVWbZ6YQ1cRujT5HOeUWA6cqENIY=w1200-k-no",
  timezone: "Asia/Karachi",
  open_hours: {
    "Monday": ["9 AM–9 PM"],
    "Tuesday": ["9 AM–9 PM"],
    "Wednesday": ["9 AM–9 PM"],
    "Thursday": ["9 AM–9 PM"],
    "Friday": ["9 AM–9 PM"],
    "Saturday": ["Open 24 hours"],
    "Sunday": ["9 AM–9 PM"]
  },
  user_reviews: [
    {
      Name: "Danish Raja",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXY26xm3c0KH0mdGqHMPRHBEw5AOvG-eLgY1VHuIIxvQiTuyY0o=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I have received excellent and highly professional services. The entire experience was smooth, efficient and satisfactory with outstanding customer service throughout. I would highly recommend their services to everyone. If you are looking for reliable, professional and quality service, I strongly encourage you to avail yourself of their services and benefit from their exceptional standards. Their commitment, professionalism and attention to detail truly deserve appreciation. Thank you for providing such an outstanding service and a wonderful experience.",
      published_at: "2026-09-26T22:31:48.195699Z",
      text_original: "I have received excellent and highly professional services. The entire experience was smooth, efficient and satisfactory with outstanding customer service throughout. I would highly recommend their services to everyone. If you are looking for reliable, professional and quality service, I strongly encourage you to avail yourself of their services and benefit from their exceptional standards. Their commitment, professionalism and attention to detail truly deserve appreciation. Thank you for providing such an outstanding service and a wonderful experience."
    },
    {
      Name: "M Bilawal shahzad",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJQVPM8jJlLKfvB8o0AcwMUElsNNIjuFOp4hjmmut0aYqIFFg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "\"Completely satisfied with every part of the service. They delivered exactly what they promised on time, Highly recommended\" 💯",
      published_at: "2026-09-26T18:16:32.564769Z",
      text_original: "\"Completely satisfied with every part of the service. They delivered exactly what they promised on time, Highly recommended\" 💯"
    },
    {
      Name: "Ammara Qadri",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXRvvOihBD3WjPvPix3iWcXPXMElPCiCbxewOVOSLEjvufIPIs=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "\"Exceptional service and stunning decoration by Rafay Events Management ISB! The team is highly professional, paying attention to every detail to make the event memorable. Highly recommended for any event planning in Islamabad/Rawalpindi",
      published_at: "2026-09-27T15:57:46.877239Z",
      text_original: "\"Exceptional service and stunning decoration by Rafay Events Management ISB! The team is highly professional, paying attention to every detail to make the event memorable. Highly recommended for any event planning in Islamabad/Rawalpindi"
    },
    {
      Name: "kashif minhas",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUIUphyhhTBclDiXu4E5Pn4NG1Pzbd5cfTh8hHV6rDUvJC1R-0cNQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Appreciated for excellent decore management that made the event more attractive and welcoming",
      published_at: "2026-09-26T18:28:51.988182Z",
      text_original: "Appreciated for excellent decore management that made the event more attractive and welcoming"
    },
    {
      Name: "Muneeb Rehman",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLM6_0Fzs1f9yVjiEw7fjlxw-IxBj-Hu8P34MqUDWasBF6wPQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "decore to was outstanding very nice decore management r best.❤️",
      published_at: "2026-09-27T05:40:41.996554Z",
      text_original: "decore to was outstanding very nice decore management r best.❤️"
    }
  ]
}

// Custom theme variable styling
const brandStyle = {
  '--brand': '#047857',
  '--brand-dark': '#065f46',
  '--brand-soft': '#ecfdf5',
  '--brand-ink': '#064e3b'
}

// Phone normalization
const cleanPhone = computed(() => business.phone.replace(/[^\d+]/g, ''))
const telLink = computed(() => `tel:${cleanPhone.value}`)

// Clean Address Formatting
const formattedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
    'Pakistan'
  ].filter(Boolean)
  return parts.join(', ')
})

// Google Maps Directions link
const directionsLink = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}&destination_place_id=${business.place_id}`
})

// Map Embed URL
const mapEmbedUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

// Navigation anchors
const navItems = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Why Us', href: '#why-us' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Hours', href: '#hours' },
  { label: 'Location', href: '#location' }
]

// Mobile Menu State & Handlers
const isMobileMenuOpen = ref(false)

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// Hydration Safe Time Handling
const currentDayName = ref<string | null>(null)

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
  try {
    currentDayName.value = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
  } catch {
    currentDayName.value = null
  }
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Image Broken Fallback state
const isThumbnailBroken = ref(false)
function onThumbnailError() {
  isThumbnailBroken.value = true
}

// Expanded reviews state
const expandedReviews = ref<Record<number, boolean>>({})
function toggleReviewExpand(index: number) {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

// Date Formatter helper
function formatDate(isoString: string) {
  if (!isoString) return ''
  try {
    const date = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(date)
  } catch {
    return ''
  }
}

// Weekday ordered list
const weekDaysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

// SEO Configuration
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${business.title} | Event Management in Islamabad`,
  description: 'Top-rated event management and decor company in H-13, Islamabad. Specializing in stunning event decoration, planning, and professional execution.',
  ogTitle: `${business.title} | Event Management in Islamabad`,
  ogDescription: 'Top-rated event management and decor company in H-13, Islamabad. Specializing in stunning event decoration, planning, and professional execution.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | Event Management in Islamabad`,
  twitterDescription: 'Top-rated event management and decor company in H-13, Islamabad. Specializing in stunning event decoration, planning, and professional execution.'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased">
    <!-- Accessibility Skip Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Title -->
        <a href="#" class="flex items-center gap-2 text-lg sm:text-xl font-bold tracking-tight text-slate-900 hover:text-(--brand-ink) transition-colors">
          <div class="size-9 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
            <UIcon name="i-lucide-sparkles" class="size-5 text-(--brand)" />
          </div>
          <span class="truncate max-w-[220px] sm:max-w-md">{{ business.title }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8">
          <a
            v-for="item in navItems"
            :key="item.href"
            :href="item.href"
            class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) rounded-xs py-1 px-2"
          >
            {{ item.label }}
          </a>
        </nav>

        <!-- CTA Action & Mobile Menu Toggle -->
        <div class="flex items-center gap-3">
          <a
            :href="telLink"
            class="hidden sm:inline-flex items-center gap-2 px-4 py-2.5 rounded-lg text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-xs focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) motion-reduce:transition-none"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Now</span>
          </a>

          <!-- Mobile menu button -->
          <button
            type="button"
            class="md:hidden p-2.5 rounded-lg text-slate-700 hover:bg-slate-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-navigation"
            aria-label="Toggle navigation menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div
          v-if="isMobileMenuOpen"
          id="mobile-navigation"
          class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg"
        >
          <a
            v-for="item in navItems"
            :key="item.href"
            :href="item.href"
            class="block px-3 py-2.5 rounded-md text-base font-medium text-slate-700 hover:bg-(--brand-soft) hover:text-(--brand-ink) transition-colors"
            @click="closeMobileMenu"
          >
            {{ item.label }}
          </a>
          <div class="pt-2">
            <a
              :href="telLink"
              class="flex items-center justify-center gap-2 w-full py-3 px-4 rounded-lg text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors"
              @click="closeMobileMenu"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ business.phone }}</span>
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-white pt-12 pb-16 lg:py-24 border-b border-slate-200/60 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <!-- Left Text Content -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-semibold border border-emerald-200/60">
                <UIcon name="i-lucide-star" class="size-4 text-amber-500 fill-amber-500" />
                <span>5.0 Rating on Google</span>
                <span class="text-slate-300">·</span>
                <span>{{ business.review_count }} Verified Customer Reviews</span>
              </div>

              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-slate-900 text-balance leading-tight sm:leading-tight">
                {{ business.title }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed max-w-2xl text-pretty">
                Professional event management and decor service in {{ business.complete_address.borough }}, {{ business.complete_address.city }}. We craft memorable events with stunning decorations, meticulous planning, and timely execution.
              </p>

              <!-- CTA Buttons -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-md hover:shadow-lg transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) motion-reduce:transition-none"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Call {{ business.phone }}</span>
                </a>

                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl text-base font-semibold text-slate-800 bg-slate-100 hover:bg-slate-200 border border-slate-200/80 transition-all focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-slate-400 motion-reduce:transition-none"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Today's Hours Highlight (Hydration Safe) -->
              <div v-if="currentDayName && business.open_hours[currentDayName]" class="flex items-center gap-2 text-sm text-slate-600 pt-1">
                <UIcon name="i-lucide-clock" class="size-4 text-(--brand-ink)" />
                <span>Today ({{ currentDayName }}): <strong class="font-semibold text-slate-900">{{ business.open_hours[currentDayName].join(', ') }}</strong></span>
              </div>
            </div>

            <!-- Right Visual / Thumbnail -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md lg:max-w-none">
                <div class="absolute -inset-2 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-600 opacity-20 blur-xl"></div>
                <div class="relative bg-white p-3 rounded-2xl shadow-xl border border-slate-200/80 overflow-hidden">
                  <img
                    v-if="!isThumbnailBroken && business.thumbnail"
                    :src="business.thumbnail"
                    :alt="`${business.title} - ${business.category}`"
                    width="600"
                    height="600"
                    fetchpriority="high"
                    loading="eager"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-72 sm:h-96 object-cover rounded-xl"
                    @error="onThumbnailError"
                  />
                  <!-- Fallback Card if image breaks or missing -->
                  <div
                    v-else
                    class="w-full h-72 sm:h-96 rounded-xl bg-gradient-to-br from-emerald-800 to-teal-900 p-8 text-white flex flex-col justify-between"
                  >
                    <div class="space-y-3">
                      <div class="size-12 rounded-xl bg-white/10 backdrop-blur-xs flex items-center justify-center">
                        <UIcon name="i-lucide-sparkles" class="size-6 text-emerald-300" />
                      </div>
                      <span class="inline-block px-3 py-1 rounded-full bg-white/20 text-xs font-medium tracking-wide uppercase">
                        {{ business.category }}
                      </span>
                      <h2 class="text-2xl font-bold tracking-tight">
                        {{ business.title }}
                      </h2>
                    </div>
                    <div class="space-y-2 border-t border-white/20 pt-4">
                      <p class="text-xs text-emerald-100 flex items-center gap-1.5">
                        <UIcon name="i-lucide-map-pin" class="size-4 shrink-0" />
                        <span>{{ formattedAddress }}</span>
                      </p>
                      <p class="text-xs text-emerald-100 flex items-center gap-1.5">
                        <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
                        <span>{{ business.phone }}</span>
                      </p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-slate-900 text-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-6 text-center sm:text-left divide-y sm:divide-y-0 sm:divide-x divide-slate-800">
            <div class="pt-4 sm:pt-0 sm:px-4 first:pt-0 first:px-0">
              <div class="text-3xl font-extrabold text-emerald-400 flex items-center justify-center sm:justify-start gap-1">
                <span>5.0</span>
                <UIcon name="i-lucide-star" class="size-6 fill-amber-400 text-amber-400" />
              </div>
              <p class="text-sm font-medium text-slate-300 mt-1">100% 5-Star Reviews</p>
            </div>

            <div class="pt-4 sm:pt-0 sm:px-4">
              <div class="text-3xl font-extrabold text-white">
                18+
              </div>
              <p class="text-sm font-medium text-slate-300 mt-1">Verified Client Ratings</p>
            </div>

            <div class="pt-4 sm:pt-0 sm:px-4">
              <div class="text-xl font-bold text-white flex items-center justify-center sm:justify-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-5 text-emerald-400 shrink-0" />
                <span>Islamabad / Pindi</span>
              </div>
              <p class="text-sm font-medium text-slate-300 mt-1">H-13 & Sister Cities</p>
            </div>

            <div class="pt-4 sm:pt-0 sm:px-4">
              <div class="text-xl font-bold text-white flex items-center justify-center sm:justify-start gap-2">
                <UIcon name="i-lucide-check-circle-2" class="size-5 text-emerald-400 shrink-0" />
                <span>On-Time Guarantee</span>
              </div>
              <p class="text-sm font-medium text-slate-300 mt-1">Promised Delivery & Setup</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider text-(--brand-ink) uppercase bg-(--brand-soft) px-3 py-1 rounded-full border border-emerald-200/80">
                <span>About Our Service</span>
              </div>

              <h2 class="text-2xl sm:text-3xl font-bold tracking-tight text-slate-900">
                Dedicated Event Planning & Decor Management in Islamabad
              </h2>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                RAFAY EVENTS MANAGEMENT ISB provides comprehensive event planning, decoration management, and execution services tailored to your special occasions. Operating out of H-13, Islamabad, our focus is on providing reliable, high-quality, and visually impressive event decor.
              </p>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                Clients highlight our commitment to detail, smooth execution, and delivering exactly what is promised on schedule. Whether you are hosting an intimate gathering or a large celebratory event in Islamabad or Rawalpindi, we handle the setup with utmost professionalism.
              </p>

              <!-- Attribute Chips -->
              <div class="pt-2 grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div class="flex items-center gap-3 p-3 rounded-lg bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-sparkles" class="size-5 text-(--brand)" />
                  <span class="text-sm font-semibold text-slate-800">Stunning Event Decor</span>
                </div>
                <div class="flex items-center gap-3 p-3 rounded-lg bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                  <span class="text-sm font-semibold text-slate-800">Punctual & On-Time Setup</span>
                </div>
                <div class="flex items-center gap-3 p-3 rounded-lg bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand)" />
                  <span class="text-sm font-semibold text-slate-800">Complete Coordination</span>
                </div>
                <div class="flex items-center gap-3 p-3 rounded-lg bg-slate-50 border border-slate-200/80">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span class="text-sm font-semibold text-slate-800">Direct Owner Contact</span>
                </div>
              </div>
            </div>

            <!-- Right Infographic Box -->
            <div class="lg:col-span-6">
              <div class="bg-slate-50 rounded-2xl p-8 border border-slate-200 shadow-xs space-y-6">
                <h3 class="text-xl font-bold text-slate-900 border-b border-slate-200 pb-4">
                  Why Clients Trust Us
                </h3>
                <ul class="space-y-4">
                  <li class="flex items-start gap-4">
                    <div class="size-8 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 font-bold text-sm">
                      1
                    </div>
                    <div>
                      <h4 class="text-base font-semibold text-slate-900">Attention to Detail</h4>
                      <p class="text-sm text-slate-600 mt-0.5">Every element of decoration is carefully planned to make events attractive and welcoming.</p>
                    </div>
                  </li>
                  <li class="flex items-start gap-4">
                    <div class="size-8 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 font-bold text-sm">
                      2
                    </div>
                    <div>
                      <h4 class="text-base font-semibold text-slate-900">On-Time Execution</h4>
                      <p class="text-sm text-slate-600 mt-0.5">We value your timeline and ensure all arrangements are ready well before your guests arrive.</p>
                    </div>
                  </li>
                  <li class="flex items-start gap-4">
                    <div class="size-8 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 font-bold text-sm">
                      3
                    </div>
                    <div>
                      <h4 class="text-base font-semibold text-slate-900">Professional Service</h4>
                      <p class="text-sm text-slate-600 mt-0.5">Outstanding customer service throughout the process for a smooth and stress-free experience.</p>
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-16 sm:py-24 bg-slate-50 border-t border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider text-(--brand-ink) uppercase bg-(--brand-soft) px-3 py-1 rounded-full border border-emerald-200">
              <span>What We Provide</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Our Core Services & Solutions
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              Tailored event planning and decor management services for celebrations across Islamabad and Rawalpindi.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1 -->
            <div class="bg-white rounded-xl p-6 border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-5">
                <UIcon name="i-lucide-sparkles" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">Stage & Event Decor</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Stunning thematic decoration management for events. Beautiful floral, lighting, and stage arrangements designed to make your venue welcoming and impressive.
              </p>
            </div>

            <!-- Service 2 -->
            <div class="bg-white rounded-xl p-6 border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-5">
                <UIcon name="i-lucide-calendar" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">Complete Event Management</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                End-to-end planning and coordination for smooth event execution. We oversee setup logistics so every part of the service runs seamlessly.
              </p>
            </div>

            <!-- Service 3 -->
            <div class="bg-white rounded-xl p-6 border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-5">
                <UIcon name="i-lucide-clock" class="size-6 text-(--brand)" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-2">On-Time Execution</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Timely setup and reliable delivery as promised. We adhere strictly to agreed event schedules to ensure everything is ready on time.
              </p>
            </div>
          </div>

          <!-- Direct Phone CTA Banner -->
          <div class="mt-12 bg-white rounded-2xl p-8 border border-slate-200 shadow-xs text-center sm:text-left flex flex-col sm:flex-row items-center justify-between gap-6">
            <div>
              <h3 class="text-xl font-bold text-slate-900">Planning an upcoming event in Islamabad or Rawalpindi?</h3>
              <p class="text-slate-600 text-sm mt-1">Contact us directly to discuss your venue, decoration preferences, and dates.</p>
            </div>
            <a
              :href="telLink"
              class="shrink-0 px-6 py-3 rounded-lg text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
            >
              Call {{ business.phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section id="why-us" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider text-(--brand-ink) uppercase bg-(--brand-soft) px-3 py-1 rounded-full border border-emerald-200">
              <span>Client Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Why Customers Recommend Us
            </h2>
            <p class="text-base text-slate-600">
              Real statements from client reviews highlighting our commitment to quality.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <!-- Point 1 -->
            <div class="bg-slate-50 rounded-xl p-6 border border-slate-200 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-10 rounded-full bg-emerald-100 text-(--brand-ink) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-sparkles" class="size-5 text-(--brand)" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Stunning Decoration</h3>
                <p class="text-sm text-slate-600 italic">
                  "Exceptional service and stunning decoration by Rafay Events Management ISB! The team is highly professional, paying attention to every detail..."
                </p>
              </div>
              <p class="text-xs font-semibold text-slate-800 pt-4 border-t border-slate-200 mt-4">— Ammara Qadri</p>
            </div>

            <!-- Point 2 -->
            <div class="bg-slate-50 rounded-xl p-6 border border-slate-200 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-10 rounded-full bg-emerald-100 text-(--brand-ink) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Punctual & Reliable</h3>
                <p class="text-sm text-slate-600 italic">
                  "Completely satisfied with every part of the service. They delivered exactly what they promised on time, Highly recommended"
                </p>
              </div>
              <p class="text-xs font-semibold text-slate-800 pt-4 border-t border-slate-200 mt-4">— M Bilawal shahzad</p>
            </div>

            <!-- Point 3 -->
            <div class="bg-slate-50 rounded-xl p-6 border border-slate-200 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="size-10 rounded-full bg-emerald-100 text-(--brand-ink) flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-(--brand)" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Smooth Experience</h3>
                <p class="text-sm text-slate-600 italic">
                  "The entire experience was smooth, efficient and satisfactory with outstanding customer service throughout. I would highly recommend their services..."
                </p>
              </div>
              <p class="text-xs font-semibold text-slate-800 pt-4 border-t border-slate-200 mt-4">— Danish Raja</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-16 sm:py-24 bg-slate-50 border-t border-b border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <!-- Ratings Breakdown -->
            <div class="lg:col-span-4 space-y-6">
              <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs space-y-6">
                <div>
                  <h2 class="text-2xl font-bold text-slate-900">Selected Reviews</h2>
                  <p class="text-sm text-slate-600 mt-1">Verified Google Reviews</p>
                </div>

                <div class="flex items-baseline gap-3">
                  <span class="text-5xl font-extrabold text-slate-900">5.0</span>
                  <div>
                    <div class="flex items-center text-amber-400">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
                    </div>
                    <p class="text-xs text-slate-500 mt-1">Based on {{ business.review_count }} Google reviews</p>
                  </div>
                </div>

                <!-- Star Rating Distribution Bar -->
                <div class="space-y-2 border-t border-slate-100 pt-4">
                  <div v-for="rating in [5, 4, 3, 2, 1]" :key="rating" class="flex items-center gap-3 text-xs text-slate-600">
                    <span class="w-3 font-semibold">{{ rating }}</span>
                    <UIcon name="i-lucide-star" class="size-3 text-amber-400 fill-amber-400 shrink-0" />
                    <div class="grow h-2 rounded-full bg-slate-100 overflow-hidden">
                      <div
                        class="h-full bg-amber-400 rounded-full"
                        :style="{ width: rating === 5 ? '100%' : '0%' }"
                      ></div>
                    </div>
                    <span class="w-6 text-right font-mono text-slate-400">
                      {{ rating === 5 ? business.review_count : 0 }}
                    </span>
                  </div>
                </div>

                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 w-full py-2.5 px-4 rounded-lg text-sm font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 transition-colors"
                >
                  <span>View all on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <!-- Review Cards Grid -->
            <div class="lg:col-span-8 grid sm:grid-cols-2 gap-6">
              <div
                v-for="(review, index) in business.user_reviews"
                :key="index"
                class="bg-white p-6 rounded-xl border border-slate-200 shadow-xs flex flex-col justify-between space-y-4"
              >
                <div class="space-y-3">
                  <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <UAvatar
                        :src="review.ProfilePicture"
                        :alt="review.Name"
                        size="md"
                      />
                      <div>
                        <h3 class="text-sm font-bold text-slate-900">{{ review.Name }}</h3>
                        <p class="text-xs text-slate-400">{{ formatDate(review.published_at) }}</p>
                      </div>
                    </div>
                  </div>

                  <!-- Stars -->
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="s in review.Rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>

                  <!-- Review Text -->
                  <p
                    class="text-sm text-slate-700 leading-relaxed whitespace-pre-line"
                    :class="{ 'line-clamp-4': !expandedReviews[index] }"
                  >
                    {{ review.text_original || review.Description }}
                  </p>

                  <button
                    v-if="(review.text_original || review.Description).length > 180"
                    type="button"
                    class="text-xs font-semibold text-(--brand-ink) hover:underline"
                    @click="toggleReviewExpand(index)"
                  >
                    {{ expandedReviews[index] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>

                <div class="pt-3 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                  <span class="flex items-center gap-1">
                    <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-emerald-600" />
                    Verified Reviewer
                  </span>
                  <span>Google</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-xl mx-auto mb-12 space-y-2">
            <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider text-(--brand-ink) uppercase bg-(--brand-soft) px-3 py-1 rounded-full border border-emerald-200">
              <span>Business Schedule</span>
            </div>
            <h2 class="text-3xl font-bold tracking-tight text-slate-900">
              Opening Hours
            </h2>
            <p class="text-slate-600 text-sm">
              Our availability for consultations and event operations throughout the week.
            </p>
          </div>

          <div class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-xs max-w-2xl mx-auto">
            <div class="divide-y divide-slate-200/80">
              <div
                v-for="day in weekDaysOrder"
                :key="day"
                class="py-3.5 flex items-center justify-between text-sm sm:text-base px-2 rounded-lg transition-colors"
                :class="{ 'bg-(--brand-soft) font-semibold text-(--brand-ink)': currentDayName === day }"
              >
                <div class="flex items-center gap-2">
                  <span class="w-28 text-slate-900 font-medium">{{ day }}</span>
                  <span v-if="currentDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-semibold">
                    Today
                  </span>
                </div>
                <div class="text-right text-slate-700 font-mono text-sm">
                  <span v-if="business.open_hours[day] && business.open_hours[day].length">
                    {{ business.open_hours[day].join(', ') }}
                  </span>
                  <span v-else class="text-slate-400">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Location Section -->
      <section id="location" class="py-16 sm:py-24 bg-slate-50 border-t border-slate-200/80 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <!-- Contact details -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold tracking-wider text-(--brand-ink) uppercase bg-(--brand-soft) px-3 py-1 rounded-full border border-emerald-200">
                <span>Find Us</span>
              </div>

              <h2 class="text-3xl font-bold tracking-tight text-slate-900">
                Our Location
              </h2>

              <p class="text-slate-600 text-base leading-relaxed">
                We are based in H-13, Islamabad, serving clients across Islamabad and Rawalpindi.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-white border border-slate-200 text-(--brand-ink) flex items-center justify-center shrink-0 shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Address</h3>
                    <p class="text-sm text-slate-600 mt-0.5 leading-relaxed">{{ formattedAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-lg bg-white border border-slate-200 text-(--brand-ink) flex items-center justify-center shrink-0 shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900">Phone</h3>
                    <a :href="telLink" class="text-sm text-(--brand-ink) font-semibold hover:underline mt-0.5 block">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7">
              <div class="bg-white p-2 rounded-2xl border border-slate-200 shadow-md overflow-hidden">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="400"
                  style="border: 0;"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title}`"
                  class="rounded-xl w-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Banner Section -->
      <section class="py-16 bg-slate-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">
            Ready to Plan Your Next Event?
          </h2>
          <p class="text-slate-300 text-base sm:text-lg max-w-2xl mx-auto">
            Get in touch with RAFAY EVENTS MANAGEMENT ISB to ensure your event decoration and management is executed to perfection.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-4">
            <a
              :href="telLink"
              class="inline-flex items-center gap-2.5 px-8 py-3.5 rounded-xl text-base font-semibold text-slate-900 bg-white hover:bg-slate-100 transition-colors shadow-lg"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
              <span>Call {{ business.phone }}</span>
            </a>

            <a
              :href="directionsLink"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-8 py-3.5 rounded-xl text-base font-semibold text-white bg-slate-800 hover:bg-slate-700 border border-slate-700 transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="size-5 text-emerald-400" />
              <span>Visit Location</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-200 text-slate-600 text-sm py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <!-- Col 1: Brand -->
          <div class="md:col-span-2 space-y-3">
            <h3 class="text-lg font-bold text-slate-900">{{ business.title }}</h3>
            <p class="text-xs text-slate-500 max-w-md leading-relaxed">
              Professional event management and decor company operating in H-13, Islamabad. Delivering exceptional event setup, planning, and execution.
            </p>
            <p class="text-xs text-slate-400">
              Category: {{ business.category }}
            </p>
          </div>

          <!-- Col 2: Navigation -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold text-slate-900 uppercase tracking-wider">Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li v-for="item in navItems" :key="item.href">
                <a :href="item.href" class="hover:text-(--brand-ink) transition-colors">
                  {{ item.label }}
                </a>
              </li>
            </ul>
          </div>

          <!-- Col 3: Contact Info -->
          <div class="space-y-3">
            <h4 class="text-xs font-bold text-slate-900 uppercase tracking-wider">Contact</h4>
            <ul class="space-y-2 text-xs">
              <li class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-3.5 text-(--brand)" />
                <a :href="telLink" class="hover:underline">{{ business.phone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-3.5 text-(--brand) shrink-0 mt-0.5" />
                <span>{{ formattedAddress }}</span>
              </li>
              <li class="pt-1">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-(--brand-ink) font-semibold hover:underline inline-flex items-center gap-1"
                >
                  <span>Google Maps Listing</span>
                  <UIcon name="i-lucide-external-link" class="size-3" />
                </a>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-100 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-400 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Islamabad & Rawalpindi, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>
